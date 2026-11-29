---
title: "Immich Mobile Backup Halts After First Batch: A TrueNAS Troubleshooting Walkthrough"
description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Step-by-step checks for permissions, network, and app settings to restore full uploads."
seo_title: "Immich Mobile Upload Stuck After First Batch on TrueNAS: Fix Guide"
seo_description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Step-by-step checks for permissions, network, and app settings to restore full uploads."
keywords:
  - "immich mobile upload stuck"
date: 2026-11-29T09:09:16+08:00
publishDate: 2026-11-29T09:09:16+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone shows backup started, but photos stop after the first batch, leaving you with a partially synced library on TrueNAS.

## Check the Immich mobile app's backup settings
Open the Immich app on your phone and go to Backup settings. Verify that "Background backup" is enabled and that the app has the necessary permissions (photos, background refresh). If the first batch completes but no further batches start, the app may be pausing due to battery optimization or a lost connection. Temporarily disable battery optimization for Immich and retry.

## Verify TrueNAS dataset permissions
On your TrueNAS host, navigate to the dataset used by Immich (e.g., /mnt/pool/immich). Check that the user running the Immich container (often www-data or a custom UID) has write permissions. A common cause of a stalled upload is that the first batch writes successfully, but subsequent files hit a permission error. Use `ls -l` to inspect ownership and adjust with `chown` or `chmod` if needed.

## Inspect network stability
A flaky Wi-Fi connection can cause the mobile app to stop after the first batch. Test by switching to a different network or using mobile data briefly. If the upload resumes, the issue is network-related. Also, confirm that your phone can reach the TrueNAS server's IP and port consistently.

## Verification test
After making changes, force-stop the Immich app, clear its cache, and restart the backup. Monitor the TrueNAS logs (e.g., `docker logs immich-server`) for errors. If the backup progresses beyond the first batch, the fix worked. If it still stalls, note the exact error in the logs.

## Rollback and recovery
If adjustments cause new issues, revert permission changes or re-enable battery optimization. Always back up your Immich database before modifying permissions. For persistent **immich mobile upload stuck** problems, consider resetting the app's backup state or reinstalling the app.

If you need personalized guidance,

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult).
