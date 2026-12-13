---
title: "Thumbnail Generation Stuck: Recovering a Failed Immich Backup Job"
description: "New photos appear in Immich but thumbnails never finish generating. Follow these checks to diagnose and recover a failed backup job on TrueNAS."
seo_title: "Thumbnail Generation Stuck: Recovering a Failed Immich Backup Job"
seo_description: "New photos appear in Immich but thumbnails never finish generating. Follow these checks to diagnose and recover a failed backup job on TrueNAS."
keywords:
  - "immich backup job failed"
date: 2026-12-13T09:12:01+08:00
publishDate: 2026-12-13T09:12:01+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You've added new photos to Immich on TrueNAS, but the thumbnail generation stays stuck, and the backup job never completes. This usually means the job failed silently, leaving assets visible but without previews.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check the Job Status and Logs
First, open the Immich admin panel and look at the job queue. If the thumbnail job shows as failed or paused, note the error message. Then, on TrueNAS, check the container logs for the immich-server service. Look for lines containing "thumbnail" or "error". If you see "ENOENT" or "permission denied", the job cannot access the asset files. If you see "out of memory", the job ran out of resources.

## Verify Storage and Permissions
Ensure the dataset where Immich stores uploads has enough free space. A full dataset will cause thumbnail generation to fail. Also, confirm the immich user has read and write permissions on that dataset. You can test by creating a small file in the uploads folder from the TrueNAS shell as the immich user. If that fails, adjust the dataset permissions.

## Run a Verification Test
After fixing permissions or freeing space, restart the immich-server container. Then upload a single new photo from your phone. Watch the job queue: the thumbnail for that photo should appear within a minute. If it does, the issue is resolved. If not, the **immich backup job failed** again, and you may need to clear the job queue and retry.

## Rollback and Recovery
If the problem persists, stop the container and restore the Immich database from the most recent backup. Then restart and test again. This reverts any corrupted job state. For further assistance, [ask for help](/#consult).
