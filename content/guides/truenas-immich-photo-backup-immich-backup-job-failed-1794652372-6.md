---
title: "Immich Backup Job Failed: Thumbnail Queue Blocking Uploads on TrueNAS"
description: "Diagnose an Immich backup job that fails while thumbnail generation is stuck on TrueNAS, with log checks, safe queue repair, and a rollback path."
seo_title: "Immich Backup Job Failed: Clear a Stuck Thumbnail Queue"
seo_description: "Diagnose an Immich backup job that fails while thumbnail generation is stuck on TrueNAS, with log checks, safe queue repair, and a rollback path."
keywords:
  - "immich backup job failed"
date: "2026-11-15T19:09:20+08:00"
publishDate: "2026-11-15T19:09:20+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

An Immich mobile backup job that fails partway through is usually not a network problem. On TrueNAS, the most common root cause is a thumbnail generation queue that has stalled: the upload worker finishes writing the original file, then waits on a job that never completes, and the client reports the backup as failed. Because the failure surfaces on the phone, it is easy to chase the wrong layer.

**immich backup job failed** errors on this stack almost always trace back to the server-side job queue, the storage dataset, or a container that restarted mid-job. The steps below separate those three before you change anything.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Backup fails at the same asset count every retry | Thumbnail or metadata job stuck in the queue | Immich Admin > Jobs, look for a job with a very old start time |
| Job list shows a job running for hours with no progress | Worker container restarted or lost the queue lock | `docker ps` uptime for `immich_server` and `immich_machine_learning` |
| Failure appears only for HEIC, RAW, or video files | Thumbnail or transcode step failing on that format | Server logs filtered for the asset ID |
| Upload fails with permission or EACCES messages | Dataset ownership or ACL on the upload folder | `ls -ln` on the upload location |
| Backup fails right after a TrueNAS or app update | Database migration incomplete or app in restart loop | Container restart count and migration logs |
| Phone shows failure but the asset exists in the web UI | Client-side retry after a server timeout | Compare asset count in web UI against the phone's pending list |

## Confirm the failure is server-side

Start by reading the server log, not the phone. On a TrueNAS SCALE app install, the container logs are the fastest source of truth:

```bash
# List the Immich containers and their uptime
docker ps --format 'table {{.Names}}\t{{.Status}}'

# Follow the server log while you retry a backup from the phone
docker logs -f --tail 200 immich_server

# Look for job and thumbnail errors specifically
docker logs --tail 2000 immich_server 2>&1 | grep -iE 'job|thumbnail|queue|error|EACCES'
```

If you installed Immich through the TrueNAS apps catalog rather than Compose, the container names may carry a prefix. Use `docker ps` output to get the exact name before running `docker logs`.

What you are looking for is a job that starts and never logs a completion line. A healthy thumbnail job logs a start and a finish within seconds per asset. A stuck one logs the start, then nothing, while the phone keeps retrying and eventually reports the backup as failed.

If the containers are cycling rather than idle, stop here and work through [Immich App Container Restart Loop on TrueNAS: Diagnose and Recover](/guides/truenas-immich-photo-backup-immich-app-container-restart-1794660737-3/) first. A restart loop will re-fail every backup regardless of queue state.

## Inspect the job queue and the storage path

Open the Immich web UI as an admin and go to Administration > Jobs. Check three things:

1. Whether any job shows a start time older than a few minutes with no completion.
2. Whether the failed job count is climbing each time you retry the phone backup.
3. Whether the queue is paused. A paused queue accepts uploads but never processes thumbnails, which produces exactly this symptom.

Then verify the upload location is writable by the container user. On TrueNAS, the library usually lives under a dataset such as `/mnt/tank/immich/library`. Check ownership and permissions from the shell:

```bash
ls -ln /mnt/tank/immich/library | head -20
# Confirm the container user can write
sudo -u apps touch /mnt/tank/immich/library/.write-test && echo WRITABLE
sudo -u apps rm /mnt/tank/immich/library/.write-test
```

If the write test fails, fix the dataset ACL before touching the queue. Permission faults are covered in detail in [Immich Storage Path Permission: Diagnosing Upload Denied by Dataset Permissions](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/).

Also confirm the database is healthy. A migration that did not finish leaves the job table in a state where new jobs are inserted but never picked up. If the log shows migration errors, follow [Immich Database Migration Failed: Stop the Restart Loop on TrueNAS](/guides/truenas-immich-photo-backup-immich-database-migration-failed-1794660740-4/) instead of continuing here.

## Reproduce the failure deliberately

Before repairing, reproduce it once so you can verify the fix later.

1. Note the current asset count in the web UI (Photos > your account, count shown at the bottom).
2. On the phone, open Immich and start a backup of a small batch, ideally including one HEIC or video file.
3. Watch `docker logs -f immich_server` during the upload.
4. Record the last log line before the phone reports failure.

That last line tells you which stage failed: upload, thumbnail, or metadata extraction. If the log stops right after the original file is written, the thumbnail worker is the blocker. If it stops before any write, the problem is upstream and you should check [Immich Mobile Backup Stops After First Batch: Diagnose the Stall](/guides/truenas-immich-photo-backup-immich-mobile-backup-not-working-1794652349-1/).

## Safe repair sequence

Work in this order. Each step is reversible and none of them delete originals.

### 1. Back up the database and the job state

Take a database dump before changing queue state. This is your rollback point.

```bash
# Dump the Immich Postgres database to a dated file
docker exec -t immich_postgres pg_dumpall --clean --if-exists --username=postgres \
  > /mnt/tank/immich/backup/immich-db-$(date +%Y%m%d-%H%M).sql
ls -lh /mnt/tank/immich/backup/ | tail -3
```

Confirm the dump file is non-zero and recent before proceeding. If the dump fails, stop and fix the database connection first.

### 2. Unpause and clear the stuck job

In Administration > Jobs, unpause the queue if it is paused. Then use the per-job action to clear or restart the failed job. Prefer the UI action over direct SQL; it keeps the queue bookkeeping consistent.

If the UI cannot clear the job because the worker holds a stale lock, restart the server container once, wait for it to become healthy, then clear the job:

```bash
docker restart immich_server
sleep 30
docker logs --tail 50 immich_server
```

### 3. Re-run the failed job from the UI

Use Administration > Jobs > Failed and re-run the specific failed job rather than triggering a full library rescan. A full rescan on a large library can take hours and makes it harder to tell whether the fix worked.

### 4. Retry the phone backup

Start the same small batch you used to reproduce the failure. Watch the log while it runs.

## Verification pass condition

The repair is complete only when all of the following are true:

- The phone backup finishes without an error banner and the pending count reaches zero.
- The web UI asset count increases by the number of files you uploaded.
- Administration > Jobs shows no job with a start time older than a few minutes and no growing failed count.
- The server log shows a thumbnail completion line for each new asset, not just a start line.
- A second backup run immediately after the first also completes, which confirms the queue is draining rather than accepting one batch and stalling.

If the first run passes but the second stalls, the queue is still partially blocked. Return to the job list and look for a job that is running but not progressing.

## Rollback procedure

If the repair makes things worse, restore the database dump you took in step 1. Stop the app first so no writes land during restore.

```bash
docker stop immich_server immich_machine_learning
docker exec -i immich_postgres psql --username=postgres < /mnt/tank/immich/backup/immich-db-YYYYMMDD-HHMM.sql
docker start immich_server immich_machine_learning
```

After restore, the library files on disk are untouched, so originals remain safe. Re-run the job list check to confirm the queue is back to its pre-repair state before retrying anything.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## FAQ

### Why does the phone say the backup failed when the photo is already in the library?

The upload succeeded but the server-side thumbnail or metadata job did not finish before the client timeout. The client marks the batch failed and retries, which can create duplicate job entries. Check the asset count in the web UI and the job list before assuming the file is missing.

### Can a stuck thumbnail queue block every future backup?

Yes. If the queue is paused or a worker holds a stale lock, new uploads are accepted but never processed. The phone keeps retrying the same batch and reports failure each time. Clearing the stuck job and confirming the queue drains fixes the symptom for subsequent backups.

### Should I delete the thumbnail cache to clear the stall?

Not as a first step. Deleting the cache forces regeneration of every thumbnail in the library, which is slow on large collections and can itself stall. Clear the specific failed job first, and only regenerate thumbnails if the job list shows repeated failures on the same assets.

### How do I know whether the problem is the queue or the dataset permissions?

Read the server log. Permission faults log EACCES or permission denied against a file path. Queue faults log a job start with no completion and no filesystem error. If you see both, fix permissions first, because a job that cannot write will fail again no matter how clean the queue is.

## When to escalate

If the queue clears, permissions are correct, and backups still fail on specific file types, capture the server log around one failed asset and the asset's file type. That combination is enough to narrow the problem without guesswork. For environments with multiple datasets, remote mounts, or a reverse proxy in front of Immich, the [diagnostic kit](/diagnostic-kit/) collects the log and configuration set needed to trace the failure end to end. If you would rather walk through it with someone, you can [book a session](/#consult) and bring the log excerpt from the reproduction step above.
