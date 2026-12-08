# Backups with Litestream

**Date:** 2026-10-15 · **Updated:** 2026-12-09 · **Environment:** production

## What this covers

Continuous replication of the production SQLite file to S3, and how to prove a
restore works. Until this, `~/data/jtrax.db` had only the daily Lightsail
snapshot behind it and no restore had ever been tested (see
[[jtrax-on-lightsail]]). The snapshot loses up to a day of attendance and
payments; Litestream streams every change within seconds and keeps a daily
snapshot for 30 days. The Lightsail snapshot stays as a second, independent copy.

The repo side is `jtrax-backend` PR #117:

- `deploy/litestream.yml` — the config. Every location comes from the
  environment, so the public repo names no bucket.
- `deploy/restore-check.sh` — restores the latest replica to a scratch file,
  runs `integrity_check`, and checks that migrations and accounts are present.
  Exits non-zero on any failure.

Tested locally on 2026-10-15 with Litestream 0.5.17, replicating to a folder
against a running backend. An account created after replication started was in
the restored copy, and the script printed `ok — 84 migrations, 6 accounts`.
**Running on `jtrax-prod` since 2026-12-09.** The steps below were followed, with
three differences:

- **The config and restore check came from `main`.** The server's
  `~/apps/jtrax-backend` checkout is from September, because deploys copy only
  the binary. So `/etc/litestream.yml` and `~/bin/jtrax-restore-check.sh` were
  copied from `origin/main` rather than from that checkout. Run the check from
  `~/bin`, not from the path in step 8.
- **The keys never passed through a chat.** The IAM user is
  `jtrax-litestream`, limited to the bucket. Its access key went from the
  downloaded `.csv` straight into `/etc/litestream.env` (root, 600) through a
  pipe, never printed.
- **Replication began on an empty database.** It started right after the
  production database was cleared for go-live
  ([[production-reset-for-go-live]]), so no test data was ever replicated.

First run: `snapshot complete` within a second, and the restore check printed
`restore-check: ok — 86 migrations, 1 accounts`. Step 9 (the reboot test) was
done the same night. It was the box's first reboot since 2026-09-16. SSH was
back in about 15 seconds, all three pm2 apps came back on their own, Litestream
logged `replicating to` within 5 seconds of boot, and a fresh restore check
printed `ok — 86 migrations, 4 accounts`.

## Steps

AWS side (console):

1. **Bucket** in `ap-southeast-1`. Block all public access, keep default
   SSE-S3 encryption on, no versioning needed (Litestream manages retention).
2. **IAM user** for Litestream only, with an access key and a policy limited
   to that bucket:
   - `s3:ListBucket` and `s3:GetBucketLocation` on the bucket ARN
   - `s3:GetObject`, `s3:PutObject` and `s3:DeleteObject` on `<bucket-arn>/jtrax/*`

   This key must not be a root or admin key. If it leaks, it can only read or
   write backups.

On the box:

3. **Install.** Download `litestream-0.5.17-linux-x86_64.rpm` and
   `checksums.txt` from the GitHub release. Check the checksum with
   `sha256sum`, then run `sudo dnf install ./litestream-0.5.17-linux-x86_64.rpm`.
   This installs `/usr/bin/litestream` and a `litestream` systemd unit.
4. **Config.** Copy `deploy/litestream.yml` from the merged `main` to
   `/etc/litestream.yml`, replacing the sample the rpm installed.
5. **Environment.** Create `/etc/litestream.env` with owner root and mode 600.
   Write only plain `NAME=value` lines: no comments and no `export` (see
   [[jtrax-on-lightsail]]; a comment crash-looped the API once). It needs:
   - `JTRAX_DB_PATH`: the same absolute path that `DATABASE_URL` in the
     backend `.env` points at
   - `LITESTREAM_REPLICA_URL`: `s3://<bucket>/jtrax?region=ap-southeast-1`
   - `LITESTREAM_ACCESS_KEY_ID` and `LITESTREAM_SECRET_ACCESS_KEY`
6. **Unit override.** Run `sudo systemctl edit litestream` and add a
   `[Service]` section with `EnvironmentFile=/etc/litestream.env` and
   `User=ec2-user`. Litestream keeps its own metadata beside the database in
   `~/data/`, so it should run as the same user that owns that folder.
7. **Start.** Run `sudo systemctl enable --now litestream`, then
   `journalctl -u litestream -n 50` should show `snapshot complete` within
   a minute.
8. **Prove it.** Run:
   `sudo bash -c 'set -a; . /etc/litestream.env; set +a; /home/ec2-user/apps/jtrax-backend/deploy/restore-check.sh'`.
   The result counts only once it prints `restore-check: ok`. Record the date
   in the deploy log in [[jtrax-on-lightsail]].
9. **Reboot once** and check that `systemctl status litestream` is active.
   This follows the "verify a reboot, do not assume it" rule in
   [[jtrax-on-lightsail]].

**Restoring for real** (data loss or a bad migration):

1. `pm2 stop jtrax-api`.
2. Restore to a new file:
   `litestream restore -config /etc/litestream.yml -o ~/data/jtrax.restored.db "$JTRAX_DB_PATH"`.
   To go back to a moment before a bad write, add `-timestamp 2026-10-15T08:00:00Z`.
3. Run `sqlite3 ~/data/jtrax.restored.db 'PRAGMA integrity_check;'`. It must
   print `ok`.
4. Move the live file and its `-wal`/`-shm` aside. Do not delete them. Then
   move the restored file into place.
5. `sudo systemctl restart litestream`, then `pm2 start jtrax-api`. The
   `deploy.sh` smoke test should return 4/4.

## Gotchas

- **Never restore onto the live path while the API runs.** Always restore to a
  new file and swap with the API stopped.
- **`JTRAX_DB_PATH` must match the backend exactly.** If it points at a
  different file, Litestream happily replicates an empty database and the logs
  look healthy.
- **WAL is required.** `internal/db/db.go` opens with `journal_mode(WAL)` and
  `busy_timeout(5000)`. Don't change either without checking this.
- **Upgrading across Litestream 0.3 → 0.5 changes the replica format.** Pin a
  version, and run the restore check after any upgrade.
- **A green journal is not a backup.** Only `restore-check.sh` passing counts.

## Secrets

`LITESTREAM_ACCESS_KEY_ID` and `LITESTREAM_SECRET_ACCESS_KEY`, kept only in
`/etc/litestream.env` (mode 600). The bucket name lives in
`LITESTREAM_REPLICA_URL` in the same file and in `SERVER.md`, never in a repo.

## Follow-ups

- [ ] Do steps 1–9 on the box.
- [ ] Schedule `restore-check.sh` weekly (a systemd timer) and alert on failure.
- [ ] `jtrax-backend/docs/deployment.md` still describes Render + Turso; it
      should point at [[jtrax-on-lightsail]] and this note.

Related: [[jtrax-on-lightsail]], [[deploying-jtrax-backend]], [[sessions-slide-and-end-on-every-password-change]]

Tags: #ops #backups #lightsail #backend
