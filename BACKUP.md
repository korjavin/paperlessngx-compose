# Paperless-ngx Backup & Restore Guide

This guide covers multiple backup strategies for your Paperless-ngx deployment.

## What Needs to Be Backed Up

1. **Database** (PostgreSQL) - Document metadata, tags, correspondents, etc.
2. **Media files** - Original + archived documents
3. **Data directory** - Search index, application data
4. **Configuration** - `.env` file with secrets

## Backup Strategies

### Strategy 1: Built-in Document Exporter (RECOMMENDED)

Paperless has a built-in exporter that creates a complete, portable backup.

**Advantages:**
- ✅ Official Paperless method
- ✅ Includes documents, thumbnails, and metadata
- ✅ Can be imported to fresh Paperless instance
- ✅ Supports incremental backups with rsync

**Limitations:**
- ⚠️ Must use same Paperless version for restore
- ⚠️ API tokens not included (regenerate after restore)

#### Export Documents

```bash
# SSH to server
ssh your-server

# Create export directory
sudo mkdir -p /backup/paperless-export

# Run exporter
sudo podman exec paperless-webserver \
  document_exporter /usr/src/paperless/export

# Copy export to backup location
sudo rsync -avP /data/compose/101/export/ /backup/paperless-export/
```

#### Export with Options

```bash
# Full export with compression
sudo podman exec paperless-webserver \
  document_exporter /usr/src/paperless/export -z

# Incremental export (only changed files)
sudo podman exec paperless-webserver \
  document_exporter /usr/src/paperless/export -d

# Export without thumbnails (smaller backup)
sudo podman exec paperless-webserver \
  document_exporter /usr/src/paperless/export -nt

# Encrypted export (for sensitive documents)
sudo podman exec paperless-webserver \
  document_exporter /usr/src/paperless/export --passphrase "your-strong-passphrase"
```

### Strategy 2: Docker Volume Backup (FASTEST)

Backup the Docker volumes directly - fastest for full system restore.

```bash
#!/bin/bash
# backup-volumes.sh

BACKUP_DIR="/backup/paperless/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"

# Stop paperless to ensure consistency
sudo podman stop paperless-webserver

# Backup PostgreSQL database
sudo podman exec paperless-db pg_dump -U paperless paperless | gzip > "$BACKUP_DIR/database.sql.gz"

# Backup volumes
sudo tar -czf "$BACKUP_DIR/data.tar.gz" -C /data/compose/101 data
sudo tar -czf "$BACKUP_DIR/media.tar.gz" -C /data/compose/101 media
sudo tar -czf "$BACKUP_DIR/export.tar.gz" -C /data/compose/101 export

# Backup configuration
cp ~/.env "$BACKUP_DIR/env.backup" 2>/dev/null || echo "No .env file found"

# Start paperless
sudo podman start paperless-webserver

# Create checksum file
cd "$BACKUP_DIR"
sha256sum * > checksums.txt

echo "Backup completed: $BACKUP_DIR"
```

### Strategy 4: Continuous Off-Site Encrypted Backup (Recommended for Production)

Combines `document_exporter` + `rclone` with an **encrypted** cloud remote, scheduled via a
**systemd user timer** — so the backup runs unattended as your regular user, writes a
fully restorable paperless snapshot, and ends up encrypted at the provider.

**Why this shape:**
- `document_exporter` is version-safe and self-describing; restores via one `document_importer`
  call and brings back tags, correspondents, titles, users, permissions, everything.
- `rclone` with a `crypt` remote on top of any cloud provider (Google Drive, S3, B2, etc.)
  means the provider never sees cleartext.
- A systemd *user* timer keeps root out of the scheduling layer; only the `podman exec`
  needs `sudo -n`, which is gated by a narrow sudoers rule.
- `--backup-dir` with a dated subfolder on the remote keeps deletions recoverable.

> Placeholders used below:
> - `REMOTE:` — your rclone encrypted remote name (e.g. a `crypt` over your cloud remote)
> - `$PAPERLESS_EXPORT_DIR` — the host path bind-mounted into the container at `/usr/src/paperless/export`
> - `$PAPERLESS_MEDIA_DIR` — the host path bind-mounted at `/usr/src/paperless/media`

#### Prerequisites

1. **rclone** installed, with an **encrypted** remote configured. Typical layout: a base
   cloud remote (e.g. Google Drive) plus a `crypt` remote layered on top. See the
   [rclone crypt docs](https://rclone.org/crypt/). Keep a copy of the rclone config
   (`~/.config/rclone/rclone.conf`) — without the crypt passwords the remote is unreadable.

2. **User lingering** so user-level timers run even when no one is logged in:

   ```bash
   sudo loginctl enable-linger $(whoami)
   ```

3. **Narrow sudoers rule** for the single privileged call. Create
   `/etc/sudoers.d/paperless-backup`:

   ```
   youruser ALL=(root) NOPASSWD: /usr/bin/podman exec paperless-webserver document_exporter *
   ```

   Validate with `sudo visudo -c`.

#### Wrapper script

`~/bin/paperless-export-backup.sh`:

```bash
#!/bin/bash
set -euo pipefail

# Run paperless's native exporter inside the container.
# --delete removes stale files so the export mirrors current DB state.
sudo -n /usr/bin/podman exec paperless-webserver \
  document_exporter --delete --no-progress-bar /usr/src/paperless/export

# Mirror the export tree to the encrypted remote.
# --backup-dir keeps deletions recoverable in dated subfolders.
/usr/bin/rclone sync "$PAPERLESS_EXPORT_DIR" REMOTE:paperless-export/ \
  --backup-dir "REMOTE:paperless-export-trash/$(date +%F)" \
  --log-file "$HOME/logs/paperless-export-rclone.log" \
  --log-level INFO
```

```bash
chmod +x ~/bin/paperless-export-backup.sh
mkdir -p ~/logs
```

Export the two `$PAPERLESS_*_DIR` variables in the script or hard-code the paths — both work.

#### systemd user units

`~/.config/systemd/user/paperless-export.service`:

```ini
[Unit]
Description=paperless document_exporter + rclone sync
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
ExecStart=%h/bin/paperless-export-backup.sh
Nice=10
IOSchedulingClass=best-effort
IOSchedulingPriority=7
```

`~/.config/systemd/user/paperless-export.timer`:

```ini
[Unit]
Description=Daily paperless export + off-site backup

[Timer]
OnCalendar=*-*-* 02:00:00
RandomizedDelaySec=30m
Persistent=true

[Install]
WantedBy=timers.target
```

Enable and verify:

```bash
systemctl --user daemon-reload
systemctl --user enable --now paperless-export.timer
systemctl --user list-timers paperless-export.timer
```

#### Optional second timer: raw media mirror

The `document_exporter` output already contains every document, so a separate media sync
is **not required for restore**. It's only useful if you want to browse PDFs directly
in the cloud without triggering a full restore. If you want it, add a twin wrapper that
runs `rclone sync "$PAPERLESS_MEDIA_DIR" REMOTE:paperless-media/` on its own timer.

#### Operations

```bash
# See the next run
systemctl --user list-timers paperless-export.timer

# Trigger a manual run (returns after completion; can take minutes)
systemctl --user start paperless-export.service

# Watch progress
tail -f ~/logs/paperless-export-rclone.log

# systemd journal
journalctl --user -u paperless-export.service --since today
```

Sanity check after the first run: `rclone size REMOTE:paperless-export/` should report
non-zero if paperless has documents. An export of `manifest.json` + `metadata.json` only
(~50 KB) means the paperless database is empty — nothing to export yet.

### Strategy 3: Database + Documents Only (MINIMAL)

Smallest backup - just database and documents, no thumbnails or cache.

```bash
#!/bin/bash
# backup-minimal.sh

BACKUP_DIR="/backup/paperless-minimal/$(date +%Y%m%d)"
mkdir -p "$BACKUP_DIR"

# Backup database
sudo podman exec paperless-db pg_dump -U paperless paperless | gzip > "$BACKUP_DIR/db.sql.gz"

# Backup only media directory (original + archived documents)
sudo tar -czf "$BACKUP_DIR/media.tar.gz" -C /data/compose/101 media

# Backup configuration
cp ~/.env "$BACKUP_DIR/env.backup" 2>/dev/null

echo "Minimal backup completed: $BACKUP_DIR"
```

## Automated Backup Scripts

### Option A: Systemd Timer (Recommended for Linux)

**Create backup script:**

```bash
sudo nano /usr/local/bin/backup-paperless.sh
```

```bash
#!/bin/bash
set -e

BACKUP_BASE="/backup/paperless"
RETENTION_DAYS=30

# Create dated backup directory
BACKUP_DIR="$BACKUP_BASE/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$BACKUP_DIR"

# Log to file
exec > >(tee "$BACKUP_DIR/backup.log") 2>&1

echo "Starting Paperless backup at $(date)"

# Stop consuming to ensure consistency
sudo podman exec paperless-webserver touch /usr/src/paperless/consume/.noprocess

# Backup database
echo "Backing up database..."
sudo podman exec paperless-db pg_dump -U paperless paperless | gzip > "$BACKUP_DIR/database.sql.gz"

# Backup media (documents)
echo "Backing up media files..."
sudo tar -czf "$BACKUP_DIR/media.tar.gz" -C /data/compose/101 media

# Backup data (search index, etc.)
echo "Backing up data directory..."
sudo tar -czf "$BACKUP_DIR/data.tar.gz" -C /data/compose/101 data

# Re-enable consuming
sudo podman exec paperless-webserver rm -f /usr/src/paperless/consume/.noprocess

# Create checksums
cd "$BACKUP_DIR"
sha256sum *.gz > checksums.txt

# Cleanup old backups
echo "Cleaning up backups older than $RETENTION_DAYS days..."
find "$BACKUP_BASE" -type d -mtime +$RETENTION_DAYS -exec rm -rf {} + 2>/dev/null || true

# Create "latest" symlink
ln -sfn "$BACKUP_DIR" "$BACKUP_BASE/latest"

echo "Backup completed successfully at $(date)"
echo "Backup location: $BACKUP_DIR"
```

```bash
# Make executable
sudo chmod +x /usr/local/bin/backup-paperless.sh
```

**Create systemd service:**

```bash
sudo nano /etc/systemd/system/paperless-backup.service
```

```ini
[Unit]
Description=Paperless-ngx Backup
After=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup-paperless.sh
```

**Create systemd timer:**

```bash
sudo nano /etc/systemd/system/paperless-backup.timer
```

```ini
[Unit]
Description=Paperless-ngx Backup Timer
Requires=paperless-backup.service

[Timer]
# Run daily at 2 AM
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

**Enable and start timer:**

```bash
sudo systemctl daemon-reload
sudo systemctl enable paperless-backup.timer
sudo systemctl start paperless-backup.timer

# Check status
sudo systemctl status paperless-backup.timer
sudo systemctl list-timers
```

### Option B: Cron Job (Simple Alternative)

```bash
# Edit crontab
crontab -e

# Add daily backup at 2 AM
0 2 * * * /usr/local/bin/backup-paperless.sh
```

## Restoration Procedures

### Restore from Document Exporter

```bash
# Stop paperless
sudo podman stop paperless-webserver

# Clear existing data (CAREFUL!)
sudo rm -rf /data/compose/101/data/*
sudo rm -rf /data/compose/101/media/*

# Copy export to import location
sudo cp -r /backup/paperless-export/* /data/compose/101/consume/

# Start paperless
sudo podman start paperless-webserver

# Import documents
sudo podman exec paperless-webserver document_importer /usr/src/paperless/consume

# Watch logs
sudo podman logs -f paperless-webserver
```

### Restore from Volume Backup

```bash
# Stop all services
sudo podman stop paperless-webserver paperless-db paperless-redis

# Restore database
gunzip < /backup/paperless/20250102-020000/database.sql.gz | \
  sudo podman exec -i paperless-db psql -U paperless paperless

# Restore volumes
sudo tar -xzf /backup/paperless/20250102-020000/data.tar.gz -C /data/compose/101/
sudo tar -xzf /backup/paperless/20250102-020000/media.tar.gz -C /data/compose/101/

# Fix permissions
sudo chown -R 1000:1000 /data/compose/101/

# Start services
sudo podman start paperless-db paperless-redis paperless-webserver

# Verify
sudo podman logs paperless-webserver
```

### Restore from Off-Site rclone Backup (Strategy 4)

Use this when the host was lost entirely and the encrypted cloud remote is the only
surviving copy.

```bash
# 1. Install rclone on the new host and restore your rclone config.
#    Without the crypt passwords/salts the remote cannot be decrypted.
mkdir -p ~/.config/rclone
cp /path/to/saved/rclone.conf ~/.config/rclone/rclone.conf
chmod 600 ~/.config/rclone/rclone.conf

# 2. Deploy a fresh Paperless stack (do not ingest anything yet).
#    See the main README for deployment steps.

# 3. Pull the export tree from the remote.
mkdir -p ~/paperless-restore
rclone sync REMOTE:paperless-export/ ~/paperless-restore/

# 4. Copy it into the host path that is bind-mounted as /usr/src/paperless/export
#    inside the container. Fix ownership to the container's USERMAP_UID/GID
#    (default 1000:1000).
sudo cp -r ~/paperless-restore/* "$PAPERLESS_EXPORT_DIR"/
sudo chown -R 1000:1000 "$PAPERLESS_EXPORT_DIR"

# 5. Run the importer.
sudo podman exec paperless-webserver \
  document_importer /usr/src/paperless/export

# 6. Verify in the web UI — tags, correspondents, titles, users, and permissions
#    should all be present. The search index is rebuilt automatically on first use,
#    or force it:
sudo podman exec paperless-webserver document_index reindex
```

**API tokens are not part of the export** — regenerate them in the web UI after restore.

If you also kept the optional raw media mirror, skip it for restore; the export tree
already contains every file.

### Disaster Recovery (Fresh Installation)

```bash
# 1. Deploy fresh Paperless stack from git repo

# 2. Stop services
sudo podman stop paperless-webserver

# 3. Restore database
gunzip < backup/database.sql.gz | \
  sudo podman exec -i paperless-db psql -U paperless paperless

# 4. Restore media
sudo tar -xzf backup/media.tar.gz -C /data/compose/101/

# 5. Restore data
sudo tar -xzf backup/data.tar.gz -C /data/compose/101/

# 6. Fix permissions
sudo chown -R 1000:1000 /data/compose/101/

# 7. Start services
sudo podman start paperless-webserver

# 8. Rebuild search index (if needed)
sudo podman exec paperless-webserver document_index reindex
```

## Off-Site Backup Options

### Option 1: Rsync to Remote Server

```bash
# Add to backup script
rsync -avz --delete /backup/paperless/ backup-server:/backup/paperless/
```

### Option 2: Restic (Encrypted, Incremental)

```bash
# Install restic
sudo apt install restic

# Initialize repository (once)
restic init --repo /mnt/backup-drive/paperless-restic

# Backup
restic backup /backup/paperless/latest \
  --repo /mnt/backup-drive/paperless-restic \
  --tag daily

# List snapshots
restic snapshots --repo /mnt/backup-drive/paperless-restic

# Restore
restic restore latest --repo /mnt/backup-drive/paperless-restic --target /restore/
```

### Option 3: Cloud Storage (S3, B2, Google Drive, etc.)

```bash
# Using rclone
rclone sync /backup/paperless/ remote:paperless-backup/
```

For a full, automated, encrypted cloud-backup pipeline (wrapper script + systemd user
timer + encrypted rclone remote), see [Strategy 4](#strategy-4-continuous-off-site-encrypted-backup-recommended-for-production).

## Backup Best Practices

1. **3-2-1 Rule**: 3 copies, 2 different media, 1 off-site
2. **Test restores regularly** - Backups are useless if they don't restore
3. **Encrypt off-site backups** - Use GPG, Restic, or Paperless `--passphrase`
4. **Monitor backup success** - Alert if backups fail
5. **Document your process** - Write down restore steps
6. **Verify checksums** - Always check backup integrity

## Backup Size Estimates

- **Database**: Usually < 100MB (depends on document count)
- **Media**: ~2-5MB per document (depends on scan quality)
- **Data**: ~1-2% of media size (thumbnails, cache, index)
- **Export**: Similar to media + database combined

**Example:** 1000 documents
- Media: ~3GB
- Database: ~50MB
- Data: ~100MB
- **Total:** ~3.15GB

## Monitoring Backup Health

```bash
# Check last backup time
ls -lth /backup/paperless/ | head -5

# Verify backup integrity
cd /backup/paperless/latest
sha256sum -c checksums.txt

# Check backup size
du -sh /backup/paperless/latest/
```

## Quick Reference Commands

```bash
# Full backup now
sudo /usr/local/bin/backup-paperless.sh

# Export documents only
sudo podman exec paperless-webserver document_exporter /usr/src/paperless/export

# Database dump
sudo podman exec paperless-db pg_dump -U paperless paperless | gzip > backup.sql.gz

# Check backup timer
sudo systemctl status paperless-backup.timer

# Force run backup timer
sudo systemctl start paperless-backup.service

# View backup logs
journalctl -u paperless-backup.service -n 50
```

## Troubleshooting

**Backup fails with "database locked":**
- Stop paperless-webserver before database backup

**Restore fails with "permission denied":**
- Fix ownership: `sudo chown -R 1000:1000 /data/compose/101/`

**Import doesn't find documents:**
- Place exports in `/data/compose/101/consume/`
- Check paperless logs: `sudo podman logs paperless-webserver`

**Database restore fails:**
- Ensure database is empty or use `--clean` flag with pg_dump
- Or drop/recreate database: `sudo podman exec paperless-db dropdb -U paperless paperless && sudo podman exec paperless-db createdb -U paperless paperless`

## Security Notes

- Backups contain **unencrypted documents and credentials**
- Encrypt backups for off-site storage
- Restrict backup directory permissions: `chmod 700 /backup/paperless`
- Use Paperless export `--passphrase` for encrypted exports
- Never commit backup files to git
- Regularly rotate backup encryption keys

## Further Reading

- [Paperless-ngx Official Docs](https://docs.paperless-ngx.com/administration/#backup)
- [PostgreSQL Backup Documentation](https://www.postgresql.org/docs/current/backup.html)
- [Restic Documentation](https://restic.readthedocs.io/)
