---
title: "Immich Mobile Backup Halts After First Batch: A Practical Diagnosis"
description: "Troubleshoot Immich mobile backup stopping after the first batch on TrueNAS. Check permissions, logs, and network to restore reliable photo uploads."
seo_title: "Immich Mobile Backup Not Working: Fix First-Batch Stall"
seo_description: "Troubleshoot Immich mobile backup stopping after the first batch on TrueNAS. Check permissions, logs, and network to restore reliable photo uploads."
keywords:
  - "immich mobile backup not working"
date: 2026-12-11T09:12:05+08:00
publishDate: 2026-12-11T09:12:05+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You start a mobile backup in Immich, the first batch uploads, then the phone stalls and no further photos transfer. This is a common **immich mobile backup not working** symptom on TrueNAS, and it usually points to a server-side interruption rather than a phone issue.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check server logs for the first failure
Open the Immich container logs on your TrueNAS host and look for errors immediately after the first batch completes. A permission denied or disk quota message on the upload directory is the most frequent cause. If you see EACCES or ENOSPC, the dataset is either read-only, full, or missing write access for the Immich user. Confirm the dataset mount path matches the container's upload volume and that the user ID has write permission.

## Verify network stability between phone and server
A dropped connection during the second batch can look like a stall. Test by disabling Wi-Fi on the phone and using mobile data, or move closer to the access point. If the backup resumes, the issue is local network reliability, not Immich.

## Run a controlled verification test
Stop the backup on the phone, clear the Immich app cache, and restart the backup. Watch the server logs in real time. If the second batch begins and completes, the fix worked. If it stalls again at the same point, note the last log entry before silence.

## Rollback and recovery
If a recent permission or dataset change caused the stall, revert that change and restart the Immich container. Do not delete the upload directory; existing assets remain intact. Re-run the backup after the rollback to confirm.

If the stall persists after these checks, [ask for help](/#consult) with your log excerpt and dataset configuration.
