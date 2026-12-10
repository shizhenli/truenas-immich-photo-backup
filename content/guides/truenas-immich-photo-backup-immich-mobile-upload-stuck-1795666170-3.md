---
title: "Immich Mobile Backup Halts After First Batch on TrueNAS: A Targeted Troubleshooting Guide"
description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Step-by-step checks for network, permissions, and server logs to restore full photo backup."
seo_title: "Immich Mobile Backup Halts After First Batch on TrueNAS: A Targeted Troubleshooting Guide"
seo_description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Step-by-step checks for network, permissions, and server logs to restore full photo backup."
keywords:
  - "immich mobile upload stuck"
date: 2026-12-10T09:08:07+08:00
publishDate: 2026-12-10T09:08:07+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone shows backup started, but after the first batch of photos, the upload stops and never resumes—leaving you with an incomplete backup on your TrueNAS Immich server.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check the Mobile App's Upload Status
Open Immich on your phone and go to the backup screen. Look for any error message or a spinner that never completes. If it says "uploading" but the progress bar hasn't moved in several minutes, the app is likely stuck waiting for a server response. Note the exact time the stall occurred.

## Verify Server Connectivity and Permissions
On your TrueNAS host, confirm the Immich container is running and reachable. From your phone's browser, try loading the Immich web interface using the same URL. If the web UI loads but the app stalls, the issue is likely with the mobile app's connection or the server's upload handling. Next, check the Immich server logs for errors around the time of the stall. Look for messages about timeouts, permission denied, or database locks. A common cause is the upload folder lacking write permissions for the Immich user. Ensure the dataset mount point has correct ownership (e.g., UID/GID matching the container).

## Run a Verification Test
Create a new album on your phone with 5–10 small photos and trigger a manual backup. Watch the server logs in real time. If the test batch completes, the original stall may have been a transient network issue. If it also stalls, the problem is persistent—likely permissions or a full storage pool.

## Rollback and Recovery
If you changed permissions or settings during diagnosis, revert them to the last known working state. Restart the Immich container and the mobile app. Then, clear the app's cache (not data) and retry the backup. This **immich mobile upload stuck** issue often resolves after a clean restart and permission fix.

If the stall persists, [ask for help](/#consult) for a guided diagnosis.
