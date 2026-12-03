---
title: "Immich Backup Job Failed: Thumbnails Stuck and New Assets Not Processing"
description: "New photos appear in Immich but thumbnails never finish generating. Diagnose the stuck job with specific checks and a verification test."
seo_title: "Immich Backup Job Failed: Thumbnails Stuck and New Assets Not Processing"
seo_description: "New photos appear in Immich but thumbnails never finish generating. Diagnose the stuck job with specific checks and a verification test."
keywords:
  - "immich backup job failed"
date: 2026-12-02T09:11:30+08:00
publishDate: 2026-12-02T09:11:30+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You notice new photos appearing in Immich, but thumbnail generation stays stuck and never completes, leaving your library full of gray placeholders. This is a common sign that an **immich backup job failed** mid-process, often due to a resource or permission issue on the TrueNAS host.

## Check the Job Status and Logs

First, open the Immich admin panel and go to Jobs. Look at the Thumbnail Generation job. If it shows as active but the progress bar hasn't moved in over 10 minutes, the job is likely hung. Next, check the container logs: run `docker logs immich-server` (or the equivalent for your setup) and look for repeated errors such as "ENOSPC" (disk full) or "EACCES" (permission denied). If you see ENOSPC, free up space on the dataset where Immich stores thumbnails. If you see EACCES, verify that the user running the Immich container has write access to the upload and thumbnail folders.

## Verify the Thumbnail Directory

SSH into your TrueNAS host and navigate to the Immich upload location. Check that the `thumbs` directory exists and is writable. Run `ls -ld /path/to/immich/thumbs` and confirm the owner matches the container's user ID. If it doesn't, correct the permissions with `chown -R` and restart the Immich container.

## Verification Test

After fixing permissions or freeing space, restart the Immich container. Then upload a single new photo from your phone. Wait two minutes and check if its thumbnail appears. If it does, the job is processing again. If not, the job may still be stuck; try manually triggering the Thumbnail Generation job from the admin panel.

## Rollback and Recovery

If the problem persists, stop the Immich container and restore the `thumbs` folder from a recent backup. Then restart and monitor the job. For further assistance, [ask for help](/#consult).

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")
