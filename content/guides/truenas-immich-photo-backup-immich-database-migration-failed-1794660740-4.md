---
title: "Immich Database Migration Failed: Break the TrueNAS Restart Loop"
description: "Diagnose an Immich database migration failure on TrueNAS, read the real migration error, repair or roll back safely, and confirm the app stays up."
seo_title: "Immich Database Migration Failed on TrueNAS: Fix the Loop"
seo_description: "Diagnose an Immich database migration failure on TrueNAS, read the real migration error, repair or roll back safely, and confirm the app stays up."
keywords:
  - "immich database migration failed"
date: "2026-11-16T09:09:02+08:00"
publishDate: "2026-11-16T09:09:02+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

The Immich server container starts, the log shows a migration step, and then the container exits and restarts a few seconds later, over and over. In most TrueNAS deployments this is not a corrupt photo library; it is a failed or interrupted database migration in the `immich_postgres` container, usually caused by a version jump, a mismatched Postgres image, or a database that was never cleanly stopped before an update.

If you are seeing **immich database migration failed** in the container log, treat it as a database state problem first and a storage problem second. The photos are almost always intact. What is broken is the schema version recorded in Postgres versus the schema version the running Immich server expects.

## Quick triage: which failure are you actually looking at?

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Container exits within seconds, log ends at a migration name | Migration SQL failed or was interrupted mid-run | `docker logs immich_server` for the last migration line and the SQL error above it |
| Loop started right after an app update | Server image newer than the database schema, or Postgres image not updated with it | Compare the `immich_server` and `immich_postgres` image tags in the app config |
| `relation ... does not exist` or `column ... does not exist` | Partial migration: some steps committed, later ones did not | Check `migrations` table in Postgres for the highest applied timestamp |
| `password authentication failed` or `database ... does not exist` | Credentials or DB name changed, or the Postgres volume was recreated | Inspect the `DB_*` variables in the compose file and the Postgres data path |
| Migration runs for many minutes then times out | Long index build on a large library, or disk full | `df -h` on the pool and the Postgres data dataset |
| Loop with no migration text at all | Not a migration problem; the app itself is failing to start | See [Immich App Container Restart Loop on TrueNAS: Diagnose and Recover](/guides/truenas-immich-photo-backup-immich-app-container-restart-1794660737-3/) |

## Read the real error before touching anything

TrueNAS SCALE runs Immich as a Docker Compose app under `/mnt/<pool>/ix-applications`, or under the app's own dataset depending on how it was installed. The compose file and the container logs are the two things you need.

```bash
# List running and exited containers
docker ps -a --format '{{.Names}}\t{{.Status}}\t{{.Image}}'

# Follow the server log and capture the failure
docker logs --tail 200 immich_server 2>&1 | tee /tmp/immich-server.log

# Same for the database container
docker logs --tail 200 immich_postgres 2>&1 | tee /tmp/immich-postgres.log
```

In the server log, find the last line that mentions a migration, for example `Running migration 1700000000000-SomeName`. The SQL error is printed immediately above or below it. Copy that exact text; it tells you whether the failure is a missing relation, a duplicate key, a lock timeout, or a connection problem.

Next, confirm which database the server is actually talking to:

```bash
# Show the environment the server container was started with
docker inspect immich_server --format '{{range .Config.Env}}{{println .}}{{end}}' | grep -E 'DB_|IMMICH'

# Confirm the database is reachable and list applied migrations
docker exec -it immich_postgres psql -U postgres -d immich -c "SELECT name FROM migrations ORDER BY timestamp DESC LIMIT 5;"
```

If that `psql` command fails with an authentication or database error, you have a credentials or volume problem, not a schema problem. Fix that first; no amount of migration repair will help.

## Confirm the version mismatch

Compare the two image tags. A common cause is updating the Immich server while leaving Postgres on an older major version, or restoring an old database dump under a new server image.

```bash
docker inspect immich_server --format '{{.Config.Image}}'
docker inspect immich_postgres --format '{{.Config.Image}}'
```

Immich's release notes state the supported Postgres version for each release. If the server image is several minor versions ahead of the database, the migration chain may include steps that assume an intermediate schema. Jumping multiple major versions in one update is the single most common trigger for a migration that stops halfway.

Also check free space on the pool holding the Postgres data. A migration that adds an index or rewrites a table needs room to work; a full dataset produces errors that look like corruption but are just `No space left on device`.

```bash
df -h /mnt/<pool>/ix-applications
```

## Repair steps, in order of least risk

1. Stop the app from the TrueNAS UI (Apps > Installed > Immich > Stop) so the restart loop stops writing to the database.
2. Take a snapshot of the Postgres data dataset before any repair. In the TrueNAS UI: Datasets > the Postgres dataset > Snapshots > Add. Name it something like `pre-migration-fix`.
3. If the log shows a lock timeout or a migration that was killed mid-run, restart only the database container, wait for it to report ready, then start the server container and watch the log again. Many interrupted migrations complete cleanly on a second attempt.
4. If the error is a missing relation or column, the schema is partially applied. Do not hand-edit tables. Instead, restore the database from the most recent dump or snapshot taken before the failed update, then update Immich one minor version at a time.
5. If the error is a credentials or database-not-found message, correct the `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE_NAME` values in the compose file to match the existing Postgres volume, then start the stack.

If the database volume itself is gone or unreadable, you are restoring from backup rather than repairing. Confirm the backup is a real `pg_dump` or a consistent snapshot, not a copy of a live data directory taken while Postgres was running.

## Verification: what a clean start looks like

A successful recovery has three observable conditions, all of which you should check before calling it done:

- `docker ps` shows both `immich_server` and `immich_postgres` as `Up` with the same uptime, with no restart count climbing over a five-minute window.
- The server log ends with a listening message and no migration lines after it.
- The web UI loads, the asset count matches what you expect, and a single test upload from a phone completes and appears in the timeline.

If the container stays up but uploads fail, the problem has moved to permissions or storage; see [Immich Storage Path Permission: Diagnosing Upload Denied by Dataset Permissions](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/). If the UI loads but thumbnails never appear, that is a separate worker issue covered in [Immich Thumbnail Generation Stuck on TrueNAS: Diagnose and Recover](/guides/truenas-immich-photo-backup-immich-thumbnail-generation-stuck-1794652368-5/).

## Backup and rollback procedure

Before any migration repair, capture both layers:

```bash
# Logical dump of the database
docker exec immich_postgres pg_dump -U postgres -Fc immich > /mnt/<pool>/backups/immich-$(date +%F-%H%M).dump

# Confirm the dump is non-trivial in size
ls -lh /mnt/<pool>/backups/immich-*.dump
```

To roll back: stop the app, restore the dataset snapshot from the TrueNAS UI (Datasets > Snapshots > Rollback), then start the app. If you are restoring from a logical dump instead, recreate the database and load it with `pg_restore -U postgres -d immich --clean --if-exists /path/to/dump`. Roll back the server image to the version that matches the restored schema before starting it.

For environments with multiple apps, custom compose overrides, or a database on a separate host, the checks above are a starting point rather than a full procedure; the [diagnostic kit](/diagnostic-kit/) covers collecting logs and version state in one pass. If you would rather have the migration path reviewed before you update again, you can [book a session](/#consult).

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## FAQ

### Can I delete the Postgres volume and let Immich recreate the database?

Only if you accept losing all asset metadata, albums, faces, and share links. The photo files on disk survive, but Immich will not know about them until you run an external library scan or re-import. Treat volume deletion as a last resort, not a repair.

### The migration log shows no error, just a restart. What then?

A silent restart usually means the process was killed by the container runtime or the host, not by SQL. Check `docker inspect immich_server --format '{{.State.ExitCode}}'` and the TrueNAS system log for OOM kills. A server container with too little memory will die during a large migration and loop.

### How do I know which migration failed?

The last migration name printed in the server log is the one that did not complete. Cross-check it against the `migrations` table: the highest timestamp present there is the last one that committed. The gap between those two is your failure point.

### Is it safe to update Immich again after a failed migration?

Not until the current state is consistent. Confirm the server starts cleanly on the current version, take a fresh snapshot, and then update one minor version at a time, checking the log after each step. Skipping versions is what created the problem in the first place.
