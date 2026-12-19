---
title: "Immich Not Backing Up Photos: Isolate Phone, Permission, or Server"
description: "Find out why Immich stops uploading phone photos by checking the app queue, dataset permissions, and server logs in order, with a safe rollback path."
seo_title: "Immich Not Backing Up Photos: Phone, Permission, or Server Fault"
seo_description: "Find out why Immich stops uploading phone photos by checking the app queue, dataset permissions, and server logs in order, with a safe rollback path."
keywords:
  - "immich not backing up photos"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

When **immich not backing up photos** is the complaint, the phone usually shows a full library and no error, while the server has received nothing new since a specific date. In most cases the fault sits in one of three places: the mobile app's upload queue is paused or blocked by battery settings, the storage dataset rejects the write, or the server-side job queue is stuck behind a failing task.

Work top-down. Confirm what the phone thinks it has queued, then confirm the server can accept a write, then confirm the server is processing what it received. Guessing at the middle layer first wastes time because a healthy server will still look idle when the client never sent anything.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| App shows "Waiting" or a spinner that never advances | Upload queue paused, or background refresh disabled | Immich app > Backup > check the toggle and the pending count |
| Uploads fail with "Permission denied" or 403 in app logs | Dataset ownership or ACL on the upload path | `ls -ln` on the upload folder and compare UID/GID to the container user |
| Photos appear in the app as backed up but not in the web UI | Server job queue stalled, or wrong user account | Server logs for `microservices` and the job status page |
| Backup worked until a specific date, then stopped silently | Storage full, or a container restart loop | `df -h` on the pool and `docker ps` for restart counts |
| Only some albums or a single device missing | Asset exclusion rules or a second account | App > Backup > Excluded albums, and the account shown in the web UI |

## Step 1: Confirm what the client actually queued

Open the Immich app, go to the Backup tab, and read three values: the backup toggle state, the number of assets waiting, and the last successful upload time. If the toggle is off or the pending count is frozen, the server is not involved yet.

On Android, background upload depends on battery optimisation. Check Settings > Apps > Immich > Battery and set it to unrestricted, then confirm background data is allowed. On iOS, check Settings > Immich > Background App Refresh and confirm Low Power Mode is off during a test upload.

To force a clean test, put the phone on the same LAN as the server, disable any VPN, and upload a single new photo. Watch the app's own log view (Backup > Logs on recent builds) for the HTTP status of the request. A 401 or 403 points at credentials or permissions; a timeout points at network reachability. If the phone cannot reach the server at all while the web UI loads fine, the problem is LAN access rather than backup logic, which is covered in [Immich Server Not Reachable from Phone: Fix LAN Access When Web UI Works](/guides/truenas-immich-photo-backup-immich-server-not-reachable-phone-1794652361-3/).

If the first batch uploads and then everything stops, that is a distinct failure mode with its own causes; see [Immich Mobile Backup Stops After First Batch: Diagnose the Stall](/guides/truenas-immich-photo-backup-immich-mobile-backup-not-working-1794652349-1/).

## Step 2: Verify the server can accept a write

Before touching the app again, prove the storage path is writable by the account the container runs as. On TrueNAS SCALE, find the container user and the upload dataset, then test as that UID.

```bash
# Identify the Immich container and the user it runs as
docker ps --format '{{.Names}}\t{{.Status}}'
docker inspect immich_server --format '{{.Config.User}}'

# Check ownership and permissions on the upload path
ls -ln /mnt/tank/immich/library

# Test a write as the container UID (example: 1000)
docker exec -u 1000 immich_server sh -c 'touch /usr/src/app/upload/.write-test && rm /usr/src/app/upload/.write-test'
```

If the touch fails, the dataset permissions are the fault. Compare the numeric owner and group from `ls -ln` with the UID/GID the container uses, and check whether an ACL is denying the write even though the mode bits look permissive. The full procedure for reconciling ownership and ACLs is in [Immich Storage Path Permission: Diagnosing Upload Denied by Dataset Permissions](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/).

Also confirm free space and inode availability on the pool. A full dataset causes uploads to fail at the server after the phone has already marked them as sent in some app versions, which produces the confusing "backed up but missing" signal.

```bash
df -h /mnt/tank/immich
df -i /mnt/tank/immich
```

## Step 3: Check the server job queue and logs

If writes succeed and the phone reports success, the remaining suspect is server-side processing. Immich accepts an upload and then queues thumbnail generation, metadata extraction, and machine learning jobs. A stuck job makes the library appear incomplete even though the files exist on disk.

```bash
# Recent server and microservices output
docker logs --tail 200 immich_server 2>&1 | grep -iE 'error|warn|queue|job'
docker logs --tail 200 immich_microservices 2>&1 | grep -iE 'error|warn|job'

# Confirm the containers are stable, not restarting
docker ps --format '{{.Names}}\t{{.Status}}' | grep immich
```

A restart count that keeps climbing means the app is crash-looping rather than backing up; that path is documented in [Immich App Container Restart Loop on TrueNAS: Diagnose and Recover](/guides/truenas-immich-photo-backup-immich-app-container-restart-1794660737-3/). If the logs show thumbnail jobs failing repeatedly, the queue will not drain and new uploads will appear to hang.

In the web UI, open Administration > Jobs and read the status of each queue. A queue with a large waiting count and a stalled active count confirms the server-side bottleneck. Check that the Redis container is running, since the job queue depends on it; a stopped Redis instance leaves uploads accepted but never processed.

## Safe repair and verification

Repair in the smallest layer that failed, and change one thing at a time.

1. If the client queue is paused or blocked, re-enable the toggle and background permissions, then upload one test photo.
2. If the write test failed, correct dataset ownership or ACL for the container UID, then re-run the write test before touching the app.
3. If the job queue is stalled, restart the affected containers in order: Redis, then `immich_server`, then `immich_microservices`. Do not restart the database container unless the logs point there.
4. If the pool is full, free space or expand the dataset before retrying uploads.

Verification pass condition: a newly taken photo appears in the web UI within a few minutes, its thumbnail renders, and the app's pending count returns to zero. Confirm all three, not just the app's success message.

Rollback: before changing permissions or restarting containers, record the current state so you can return to it.

```bash
# Snapshot the dataset before permission changes
zfs snapshot tank/immich@before-perm-fix

# Record current ownership for reference
ls -ln /mnt/tank/immich/library > /root/immich-perm-before.txt
```

If a permission change makes things worse, restore the recorded ownership or roll back the snapshot. For container changes, note the image tag before restarting so you can pin back to the previous version.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## FAQ

### Why does Immich say backup complete but photos are missing on the server?

The app can mark an asset as uploaded once the server accepts the request, before thumbnail and metadata jobs finish. If the job queue is stalled or the storage write silently failed, the file may not be usable. Check the server logs and the Jobs page, and confirm the file exists on disk under the upload path.

### Do I need to reinstall the Immich app to fix a stuck backup?

Rarely. Reinstalling clears the local queue and forces a full rescan, which is slow and can duplicate entries if the server already has partial data. Fix the client permissions or the server-side fault first, and reinstall only if the app's local database is corrupt.

### Why did backup stop after a TrueNAS or Immich update?

Updates can change the container UID, reset dataset ACLs, or alter the upload path. Re-run the write test as the container user and compare ownership against your pre-update notes. Most post-update failures are permission mismatches rather than app bugs.

### Can a full pool cause silent backup failures?

Yes. When the dataset runs out of space, the server rejects writes, and depending on the app version the phone may not surface the error clearly. Check `df -h` and `df -i` on the pool before assuming the app is at fault.

If the fault spans multiple layers, such as a permission problem combined with a stalled queue and a flapping container, work through the checks in the [diagnostic kit](/diagnostic-kit/) before making further changes. For environments with several devices, external libraries, or custom storage layouts, a short scoping call via [consultation](/#consult) can save repeated trial-and-error.
