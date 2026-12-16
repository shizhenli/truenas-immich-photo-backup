---
title: "Immich Mobile Backup Stalls After the First Batch on TrueNAS: A Practical Fix"
description: "Troubleshoot Immich mobile backup stopping after the first batch on TrueNAS. Check server logs, dataset permissions, and network stability to restore full photo backup."
seo_title: "Immich Upload Stuck After First Batch on TrueNAS: Fix Mobile Backup"
seo_description: "Troubleshoot Immich mobile backup stopping after the first batch on TrueNAS. Check server logs, dataset permissions, and network stability to restore full photo backup."
keywords:
  - "immich upload stuck"
date: 2026-12-16T11:11:22+08:00
publishDate: 2026-12-16T11:11:22+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone says backup started, but after the first batch of photos, the upload stops and never resumes—leaving your TrueNAS Immich library incomplete.

## Check the Immich server logs for the first error

On your TrueNAS host, open the Immich container logs (e.g., `docker logs immich-server` or the app's log viewer). Look for the first error after the initial batch completes. If you see `EACCES` or `permission denied` on the upload directory, the dataset permissions are blocking writes. If you see `ETIMEDOUT` or `ECONNRESET`, the connection dropped. Note the exact timestamp and filename to confirm it's the same photo where the phone stalled.

## Verify dataset permissions and free space

SSH into TrueNAS and run `ls -ld /mnt/your-pool/immich/upload` (adjust path). The user running Immich (often `root` or a dedicated user) must have write access. Also check free space with `df -h /mnt/your-pool`. If the dataset is full, the first batch may fill it, causing subsequent uploads to fail silently. Free at least 10% headroom.

## Test with a small, controlled upload

On the phone, go to Immich backup settings and disable "Background backup" temporarily. Then manually select 5 new photos and start backup. Watch the server logs in real time. If those 5 complete, the issue is likely a network timeout on larger batches. If they stall at the same point, permissions or storage are still suspect.

## Rollback and recovery note

If you changed permissions or freed space, restart the Immich containers (`docker restart immich-server immich-microservices`). Then on the phone, force-stop the Immich app and reopen it. The backup queue should resume from where it stopped. If it doesn't, clear the app cache (not data) and retry.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the **immich upload stuck** issue persists after these checks, [Ask for help](/#consult) with your logs and dataset details.
