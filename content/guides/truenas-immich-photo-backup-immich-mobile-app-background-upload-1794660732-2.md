---
title: "Immich Mobile Background Upload Stalls After First Batch: Fix It"
description: "Diagnose why Immich mobile background upload stops after the first batch, check server logs and app settings, then repair and verify the queue drains."
seo_title: "Immich Mobile Background Upload Stalls After First Batch: Fix"
seo_description: "Diagnose why Immich mobile background upload stops after the first batch, check server logs and app settings, then repair and verify the queue drains."
keywords:
  - "immich mobile app background upload"
date: "2026-11-15T19:09:20+08:00"
publishDate: "2026-11-15T19:09:20+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

The Immich mobile app uploads the first batch of photos, then the queue goes quiet while the phone sits in your pocket. The most common root cause is the operating system suspending the app's background task, not a broken server: iOS and Android both throttle long-running network work unless the upload is allowed to run in the background and the queue is still valid on the server side. This guide walks through **immich mobile app background upload** failures on a TrueNAS-hosted Immich instance, from triage to a verified repair.

## Quick triage: which layer is stalling

Start by separating client suspension from server rejection. The symptom pattern tells you where to look first.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| First batch completes, then nothing until you open the app | OS background task suspended or expired | App background permission and battery optimization settings |
| Uploads resume only on Wi-Fi, never on cellular | Mobile data or background data restriction | App network settings and OS data saver |
| App shows "uploading" but server library count does not move | Server-side job stuck or queue not advancing | Immich server logs and job queue status |
| Uploads fail with 401 or 403 after a token refresh | Session or API key invalidated | App login state and server access logs |
| Uploads fail with 507 or disk errors | Storage full or dataset permission problem | TrueNAS dataset usage and Immich storage path |

If the server library count does move but the phone still shows a pending queue, the problem is almost always the client. If the count is frozen, treat it as a server job issue first.

## Reproduce the stall and collect evidence

Before changing anything, reproduce the failure once so you have a timestamp to search for. Put the phone on the same LAN as the TrueNAS host, open the Immich app, start a backup of a known folder, then lock the screen and wait ten minutes. Note the time you locked the screen.

On the TrueNAS side, confirm the container is healthy and find its logs. The app name depends on how you deployed it; with the official TrueNAS catalog app it is usually `immich`, and with a Compose stack it is the server service name.

```bash
# List running containers and confirm the server is up
sudo docker ps --format '{{.Names}}\t{{.Status}}'

# Follow server logs while the phone is locked
sudo docker logs -f --since 15m immich_server 2>&1 | grep -Ei 'upload|asset|job|error|warn'

# Check recent API requests for the phone's IP
sudo docker logs --since 15m immich_server 2>&1 | grep -E 'POST /api/assets|PUT /api/assets'
```

If you deployed through the TrueNAS apps UI rather than Docker directly, use the app's log viewer in the TrueNAS web interface and filter for the same terms. The request lines matter: a steady stream of `POST /api/assets` that stops the moment the screen locks points at client suspension. A single request that hangs or returns an error points at the server.

Also check the job queue in the Immich web UI under Administration, then Jobs. Look at the upload and thumbnail queues. A queue with a growing pending count and no active worker is a server-side stall, which is covered in more detail in [Immich Backup Job Failed: Thumbnail Generation Stuck on TrueNAS](/guides/truenas-immich-photo-backup-immich-backup-job-failed-1794652372-6/).

## Fix the client background permission first

Most stalls after the first batch are the operating system pausing the app. Fix this before touching the server.

On iOS, open Settings, then Immich, and confirm Background App Refresh is on. Then check Settings, General, Background App Refresh and make sure the global toggle is enabled. Low Power Mode disables background refresh entirely, so turn it off during a large initial backup. Keep the app in the foreground with the screen on for the first large batch if you need it to finish quickly.

On Android, open Settings, Apps, Immich, then Battery and set the app to Unrestricted. On Samsung and Xiaomi devices, also disable battery optimization for Immich and allow autostart. Check that background data is allowed under Settings, Apps, Immich, Mobile data. Data Saver can block background uploads even when the app has permission.

Inside the Immich app, open Settings, then Backup, and confirm background backup is enabled and the selected albums are correct. If the app was recently updated, re-toggle background backup off and on so the scheduled task is re-registered with the OS.

## Repair server-side stalls safely

If the logs show requests stopping with errors, or the job queue is stuck, repair the server side. Take a snapshot of the Immich dataset first so you can roll back.

```bash
# On TrueNAS, snapshot the dataset holding Immich data
sudo zfs snapshot tank/apps/immich@pre-upload-fix-$(date +%Y%m%d%H%M)

# Confirm the snapshot exists
sudo zfs list -t snapshot | grep immich
```

Then restart the Immich server container to clear a wedged worker. A restart is safe for queued uploads because the queue is persisted in the database.

```bash
sudo docker restart immich_server
sudo docker logs --tail 50 immich_server
```

If the container will not come back cleanly, treat it as a restart loop and follow [Immich App Container Restart Loop on TrueNAS: Diagnose and Recover](/guides/truenas-immich-photo-backup-immich-app-container-restart-1794660737-3/) before continuing. If uploads fail with permission errors, verify the storage path ownership and dataset permissions using [Immich Storage Path Permission: Diagnosing Upload Denied by Dataset Permissions](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/).

After the restart, open the Immich web UI, go to Administration, then Jobs, and confirm the upload and thumbnail queues are draining. If a job is stuck in active state, cancel it and let it requeue.

## Verification pass condition

The repair is complete when all of the following are true. Lock the phone screen, wait ten minutes, then check the server library count in the Immich web UI. The count should increase without you reopening the app. The job queue should show zero pending uploads once the batch finishes. The server logs should show successful `POST /api/assets` responses with no repeated 401, 403, or 507 errors. If the count still freezes after the screen locks, return to the client permission checks; if it freezes while the app is open, return to the server logs.

## Rollback procedure

If a server change makes things worse, stop the Immich containers, roll the dataset back to the snapshot you took, and start the containers again.

```bash
sudo docker stop immich_server immich_machine_learning
sudo zfs rollback tank/apps/immich@pre-upload-fix-YYYYMMDDHHMM
sudo docker start immich_server immich_machine_learning
```

Confirm the web UI loads and the library count matches the pre-change state before retrying the phone upload.

## FAQ

### Why does Immich upload the first batch and then stop on iPhone?

iOS suspends background network tasks after a short window unless Background App Refresh is enabled and Low Power Mode is off. The first batch runs while the app is active; the rest waits until the app is reopened. Enable background refresh and keep the app foregrounded for large initial backups.

### Does Immich background upload work on Android with battery optimization on?

Usually not reliably. Android battery optimization can kill the background task after the first batch. Set Immich to Unrestricted battery usage and allow background data, then re-enable background backup in the app.

### How do I know if the stall is the phone or the TrueNAS server?

Check the server logs for `POST /api/assets` requests while the phone screen is locked. If requests stop at lock time, the phone suspended the app. If requests arrive but fail or the job queue stays pending, the server is the problem.

### Can I force the queue to resume without reinstalling the app?

Yes. Toggle background backup off and on in the app settings, restart the Immich server container, and reopen the app on the same network. Reinstalling should be a last resort because it clears local upload state.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the stall persists across multiple devices and survives a server restart, the environment likely has a networking or storage layer issue that is easier to isolate with the checks in the [diagnostic kit](/diagnostic-kit/). For hands-on help with a stubborn deployment, you can [request a consultation](/#consult).
