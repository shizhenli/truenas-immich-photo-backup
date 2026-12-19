---
title: "Immich App Container Restart Loop on TrueNAS: Diagnose and Recover"
description: "Trace an Immich app container restart loop on TrueNAS: read app logs, isolate database, permission, and mount faults, then repair and verify safely."
seo_title: "Immich App Container Restart Loop on TrueNAS: Diagnose Checklist"
seo_description: "Trace an Immich app container restart loop on TrueNAS: read app logs, isolate database, permission, and mount faults, then repair and verify safely."
keywords:
  - "immich app container restart"
date: "2026-11-16T08:09:01+08:00"
publishDate: "2026-11-16T08:09:01+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

An **immich app container restart** every few seconds on TrueNAS is almost always a failed startup check — most often a database connection or migration error, a dataset permission problem, or a mount that is absent when the container starts. The container is not crashing at random; it exits, the app platform restarts it, and the cycle repeats. This guide shows how to read the real error, fix the cause, and confirm the loop has stopped.

## Quick triage: match the signal to the cause

Start by identifying which layer is failing. The restart count alone tells you little; the last lines of the container log tell you almost everything.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Log ends with `database system is starting up` or connection refused | PostgreSQL container not ready or stopped | State of the Immich database container and its dataset |
| Log shows migration errors or `relation ... does not exist` | Failed or interrupted schema migration | Migration lines in the app log; database version vs app version |
| Log shows `EACCES`, `permission denied`, or `read-only file system` | Dataset ownership or ACL on upload/library paths | Ownership and permissions on the media dataset |
| Log shows `ENOENT` on a path under `/usr/src/app/upload` | Host path missing, renamed, or not mounted | App storage configuration and host path existence |
| Container exits with code 137 shortly after start | Out-of-memory kill or host resource pressure | TrueNAS memory usage and app memory limits |
| Restart loop begins right after an app update | Version mismatch between server and database, or bad config | App version, image tag, and recent change history |

## Read the actual failure before changing anything

On TrueNAS SCALE, open **Apps**, select the Immich app, and use the **Logs** panel (or the container log icon) to watch the last 50–100 lines. If the UI log view is truncated or scrolls too fast, use a shell on the host.

```bash
# List running and restarting containers
sudo docker ps -a --filter "name=immich" --format "table {{.Names}}\t{{.Status}}\t{{.RestartCount}}"

# Follow the app container log (name may include an app prefix)
sudo docker logs -f --tail 100 immich_server

# Inspect why the container last exited
sudo docker inspect immich_server --format '{{.State.ExitCode}} {{.State.Error}} {{.State.FinishedAt}}'
```

Read the first error, not the last. A loop produces hundreds of repeated lines; the original fault is near the top of the first failed start. Common patterns:

- **Database connection errors** — the app cannot reach PostgreSQL. Check whether the database container is running and whether the database password or hostname in the app configuration still matches.
- **Migration errors** — the app started a schema migration and did not finish. This is covered in detail in [Immich Database Migration Failed: Stop the Restart Loop on TrueNAS](/guides/truenas-immich-photo-backup-immich-database-migration-failed-1794660740-4/).
- **Permission errors** — the container user cannot write to the upload or library path. See [Immich Storage Path Permission: Diagnosing Upload Denied by Dataset Permissions](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/) for the ownership and ACL checks.
- **Missing mount** — the host path configured for uploads does not exist or was renamed, so the container starts, fails to create its directories, and exits.

## Reproduce the failure in a controlled way

Before editing configuration, confirm the fault is reproducible and isolate the layer. Stop the app from the **Apps** screen so the restart loop does not interfere with inspection, then check the supporting pieces.

```bash
# Confirm the database container is healthy
sudo docker ps -a --filter "name=immich_postgres" --format "table {{.Names}}\t{{.Status}}"

# Check the host path used for uploads exists and is writable
ls -ld /mnt/tank/immich/upload

# Review recent app events for restart reasons
sudo journalctl -u docker --since "30 minutes ago" | grep -i immich | tail -40
```

If the database container is stopped, start it first and wait until it reports healthy before starting the app. If the host path is missing, recreate it with the expected ownership before starting the app again. If the log points to a specific file or directory, verify that exact path rather than assuming the whole dataset is fine.

For environments with multiple apps, custom compose files, or non-standard networking, the layered checks in the [diagnostic kit](/diagnostic-kit/) help separate host, container, and network faults without guessing.

## Repair steps and a clear pass condition

Apply one change at a time so you know which fix worked.

1. **Fix the database layer first.** Ensure the PostgreSQL container is running and healthy. If the app and database passwords diverged after an edit, restore the matching value in the app configuration and restart both.
2. **Correct dataset ownership.** Set the upload and library paths to the user the container runs as, then reapply permissions. Avoid broad `chmod 777`; use ownership and ACLs that match your existing dataset policy.
3. **Restore missing mounts.** Recreate any host path referenced in the app storage settings, or correct the path in the configuration if it was moved.
4. **Resolve version mismatch.** If the loop started after an update, confirm the app image tag and database are compatible. Do not downgrade the database schema without a backup.
5. **Start the app and watch the log.** The pass condition is specific: the container stays up for at least five minutes, the log shows the server listening message with no repeated exit lines, and the web UI loads the login page. A container that runs for thirty seconds and restarts has not passed.

If the app starts but photos do not upload afterward, check the client and server layers in [Immich Mobile Backup Stops After First Batch: Diagnose the Stall](/guides/truenas-immich-photo-backup-immich-mobile-backup-not-working-1794652349-1/).

## Backup and rollback before you change anything

Take a snapshot of the Immich app dataset and the database dataset before editing configuration or permissions. On TrueNAS, use **Datasets**, select the dataset, and create a snapshot, or run:

```bash
sudo zfs snapshot tank/immich@pre-restart-fix
sudo zfs snapshot tank/immich-db@pre-restart-fix
```

Record the current app configuration values — image tag, storage paths, and environment variables — so you can restore them exactly. If a repair makes things worse, stop the app, roll the datasets back to the snapshot, restore the saved configuration, and start the app again. Keep the snapshot until you have confirmed the container is stable and a test upload succeeds.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## FAQ

### Why does the Immich container restart every few seconds on TrueNAS?

The container exits because a startup dependency failed — usually the database is unreachable, a migration did not complete, or a required path is missing or not writable. The app platform restarts it automatically, which produces the loop. Read the first error in the container log to identify which dependency failed.

### How do I tell a database problem from a permission problem?

Database faults show connection refused, authentication, or migration errors in the log. Permission faults show `EACCES`, `permission denied`, or read-only file system messages tied to a specific path. If the log names a path under the upload directory, check ownership and ACLs on that dataset first.

### Can I stop the restart loop without fixing the cause?

You can stop the app in the Apps screen to halt the loop, but the container will fail again when started until the underlying fault is corrected. Stopping it is useful for inspection and for taking a clean snapshot; it is not a repair.

### Will rolling back a snapshot lose new photos?

A rollback returns the dataset to its state at snapshot time, so anything written after that snapshot is removed. Take the snapshot immediately before your repair attempt, and confirm no uploads are in progress, to keep the rollback window small. If the environment is complex or shared with other services, a short review through [consultation](/#consult) can help you plan the rollback order.
