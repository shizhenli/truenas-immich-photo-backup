---
title: "Immich Mobile Backup Not Working After First Batch: Find the Stall"
description: "Trace why Immich mobile backup stops after the first batch: check server logs, job queue, dataset permissions, and app state, then verify with a read-back test."
seo_title: "Immich Mobile Backup Not Working After First Batch: Diagnose"
seo_description: "Trace why Immich mobile backup stops after the first batch: check server logs, job queue, dataset permissions, and app state, then verify with a read-back test."
keywords:
  - "immich mobile backup not working"
date: "2026-11-14T19:50:04+08:00"
publishDate: "2026-11-14T19:50:04+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

When **immich mobile backup not working** shows up as a stall after the first batch, the phone has already proven the network path and credentials; the usual culprit is a server-side job that never finishes or a dataset that accepts the first writes and then rejects the rest. This guide walks the layers in order so you can find the actual stopping point instead of reinstalling the app.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| First batch uploads, then progress freezes at a fixed count | Server job queue stuck (thumbnail or metadata job holding the asset) | `docker logs immich_server` for repeated job errors |
| App says "Backup complete" but server library count is lower | Upload acknowledged, asset rejected or deduplicated later | Compare phone album count with Immich web UI count |
| Uploads fail only on cellular or when screen is locked | Mobile background upload restricted by OS | App battery/background settings and "Background backup" toggle |
| Server returns 403 or "permission denied" in logs | Dataset or upload folder permissions | `ls -ln` on the upload and library paths |
| Phone cannot reach server after first batch | LAN address changed, VPN, or container restarted | Open the Immich URL from the phone browser |
| Container restarts during upload | Database migration or crash loop | `docker ps` uptime and restart count |

## Step 1: Confirm where the stall actually happens

Before touching configuration, establish whether the phone stopped sending or the server stopped accepting. The distinction determines which half of the stack you debug.

On the phone, open Immich, go to the backup screen, and note the number of pending assets. Then open the Immich web UI on a desktop browser and check the asset count for the same user. If the phone shows pending items and the server count is unchanged for several minutes, the upload path is blocked. If the phone shows nothing pending but the server count is short, the assets were sent and then dropped or hidden.

Check the server container state next. A restart loop will interrupt uploads mid-batch and look exactly like a stalled backup.

```bash
# TrueNAS SCALE, apps installed via the Apps UI
docker ps --filter name=immich --format "table {{.Names}}\t{{.Status}}\t{{.RunningFor}}"

# Follow the server log while you trigger a backup on the phone
docker logs -f --tail 200 immich_server
```

Look for repeated lines about jobs, thumbnails, or database connections. A steady stream of identical errors while the phone is uploading points to a server-side job problem rather than the client. If the container uptime resets during the upload, treat it as a crash loop and check the database migration state before anything else.

## Step 2: Inspect the job queue and server logs

Immich processes uploads through a job queue. The upload itself can succeed while the follow-up jobs (thumbnail generation, metadata extraction, face detection) fail repeatedly. When that happens, the mobile app often stops advancing because the server is still busy with the previous batch.

Open the Immich web UI as an administrator and go to **Administration > Jobs**. Look at the queue counts for Thumbnail, Metadata, and Smart Search. A large pending count that does not decrease over several minutes is the signal.

Then read the log for the specific failure:

```bash
docker logs immich_server 2>&1 | grep -iE "error|thumbnail|ENOENT|EACCES|SQLITE|connection" | tail -n 50
```

Common patterns and what they mean:

- `EACCES` or `permission denied` on a path under `/usr/src/app/upload` means the container user cannot write to the dataset. This is covered in detail in [Immich Storage Path Permission: Diagnosing Upload Denied by Dataset Permissions](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/).
- Repeated thumbnail errors with `ENOENT` mean the original file is missing or the library path is wrong. See [Immich Backup Job Failed: Thumbnail Generation Stuck on TrueNAS](/guides/truenas-immich-photo-backup-immich-backup-job-failed-1794652372-6/).
- Database connection errors or migration messages during startup mean the container is restarting before it can finish the batch. See [Immich Database Migration Failed: Stop the Restart Loop on TrueNAS](/guides/truenas-immich-photo-backup-immich-database-migration-failed-1794660740-4/).

If the queue is empty and the logs are clean, the problem is on the client side or in network reachability. Move to Step 3.

## Step 3: Check the mobile client and network path

The Immich mobile app pauses background uploads when the operating system restricts background activity. On iOS, check **Settings > Immich > Background App Refresh** and confirm it is enabled, and confirm Low Power Mode is off during a test. On Android, check **Settings > Apps > Immich > Battery** and set it to unrestricted, then confirm the app is not being optimized by a battery saver.

Inside the app, open **Settings > Backup** and verify:

- Backup is enabled and the correct album selection is active.
- "Only backup when charging" is off if you are testing on battery.
- "Require Wi-Fi" is off if you are testing on cellular.
- The server URL is reachable from the phone browser on the same network.

A quick reachability test: open the Immich URL in the phone's browser. If the web UI loads, the network path is fine and the stall is in the app or the server queue. If it does not load, fix connectivity first; [Immich Server Not Reachable from Phone: Fix LAN Access When Web UI Works](/guides/truenas-immich-photo-backup-immich-server-not-reachable-phone-1794652361-3/) covers the LAN address and firewall cases.

For background-specific stalls, the behavior differs from a hard failure: the app uploads while open and stops when the screen locks. That pattern is covered in [Immich Mobile Backup Stalls After the First Batch: Fix Background Upload](/guides/truenas-immich-photo-backup-immich-mobile-app-background-upload-1794660732-2/).

## Step 4: Verify dataset permissions and free space

A dataset that is full or mounted with restrictive permissions will accept a small first batch and then fail. Check both from the TrueNAS shell.

```bash
# Replace with your actual pool and dataset path
ls -ln /mnt/tank/immich/upload
ls -ln /mnt/tank/immich/library
df -h /mnt/tank/immich
```

Confirm the numeric UID and GID shown on the upload and library directories match the user the container runs as (commonly 1000:1000 for the default Immich app). If the directory is owned by root or another UID, the container can read but not write, which produces the first-batch-then-stop pattern. Also confirm `df -h` shows free space; a dataset at 100 percent will fail writes without an obvious client error.

If you need to change ownership, do it from the TrueNAS shell with the app stopped, then restart the app and retest. Do not change permissions while an upload is in progress.

## Safe repair, verification, and rollback

Apply fixes one at a time and retest after each, so you know which change resolved the stall.

1. Stop the Immich app from the TrueNAS Apps UI.
2. Take a snapshot of the Immich dataset (TrueNAS **Datasets > Snapshots > Add**). This is your rollback point.
3. Correct the specific fault found above: fix ownership, clear a stuck job queue from **Administration > Jobs**, or adjust the mobile background setting.
4. Start the app and wait for the health check to pass.
5. Trigger a backup on the phone with the screen unlocked and the app in the foreground.

**Verification pass condition:** the phone's pending count decreases steadily, the server asset count in the web UI increases by the same amount, and **Administration > Jobs** shows no growing pending queue after the batch completes. If all three hold for a full batch, the stall is resolved.

**Rollback:** if the change makes things worse, stop the app, restore the dataset snapshot from **Datasets > Snapshots**, and restart. Restoring the snapshot returns the library and database to the pre-change state; assets uploaded after the snapshot will need to be re-sent from the phone.

For environments with multiple datasets, external libraries, or a reverse proxy in front of Immich, the interaction between layers is harder to isolate by hand. The [diagnostic kit](/diagnostic-kit/) collects the logs and permission state in one pass, and if you want a second set of eyes you can [book a consultation](/#consult) rather than guessing at the next change.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## FAQ

### Why does Immich upload the first batch and then stop?

The first batch proves the network path and credentials work. The stop usually comes from a server-side job that fails on the new assets (thumbnail or metadata), a dataset that runs out of space or rejects writes after the initial set, or the mobile OS suspending the app once the screen locks. Check the server log during the stall to see which one applies.

### Does clearing the Immich app cache fix a stalled mobile backup?

It can help if the local upload queue is corrupted, but it does not fix server-side job failures or permission errors. Clear the cache only after you have confirmed the server logs are clean; otherwise the stall returns on the next batch.

### How do I know if the problem is the phone or the server?

Open the Immich web UI on a desktop while the phone shows pending items. If the server asset count is not moving and the logs show errors, the server is the problem. If the logs are clean and the queue is empty, the phone's background upload or network path is the problem.

### Can a full dataset cause Immich mobile backup to stop silently?

Yes. Writes fail at the storage layer and the client may not surface a clear error. Run `df -h` on the Immich dataset and confirm free space before debugging anything else.

### Is it safe to restore a snapshot after a failed fix?

Yes, provided you stop the app first. Restoring the snapshot rolls back the library and database together. Any photos uploaded after the snapshot was taken will not be in the restored library and must be re-uploaded from the phone.
