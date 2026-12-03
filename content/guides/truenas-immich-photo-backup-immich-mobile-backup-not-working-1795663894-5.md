---
title: "Immich Mobile Backup Stops After First Batch: Fix the Stall"
description: "Troubleshoot Immich mobile backup stalling after the first batch on TrueNAS. Check storage, permissions, and network with clear steps and a verification test."
seo_title: "Immich Mobile Backup Stops After First Batch: Fix the Stall"
seo_description: "Troubleshoot Immich mobile backup stalling after the first batch on TrueNAS. Check storage, permissions, and network with clear steps and a verification test."
keywords:
  - "immich mobile backup not working"
date: 2026-11-30T09:11:05+08:00
publishDate: 2026-11-30T09:11:05+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

## Check storage and permissions first

You start a backup on your phone, the first batch uploads, and then everything stops—leaving you with an **immich mobile backup not working** situation. Before changing settings, confirm the server has room and the app can write.

On TrueNAS, open the Immich dataset and check available space. If it is above 90% full, free space or move the dataset; Immich may pause uploads when storage is tight. Next, verify the dataset permissions allow the Immich user to write. In the Immich web UI, go to Administration > Users and confirm your account is active and not over its storage quota. If the quota is reached, increase it or remove old assets.

## Check the phone’s backup settings

On the phone, open Immich and go to Backup. Confirm background backup is enabled and that the app has photo library access. If the first batch completed, the app may be waiting on a foreground service or battery optimization. Disable battery optimization for Immich and keep the app open during the next test.

## Run a verification test

Create a new album on the phone with five small photos. Start a manual backup and watch the Immich web UI’s upload activity. If all five appear, the stall was likely storage or permissions. If it stops again after the first photo, note the exact error in the app and check the server logs for upload or quota messages.

## Rollback and recovery

If a recent permission or quota change caused the stall, revert that change and restart the Immich container. Do not delete the existing upload folder; Immich will resume from the last completed asset. If the issue persists, [ask for help](/#consult) with your logs and storage details.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")
