---
title: "Immich Thumbnail Generation Stuck After New Phone Photos Arrive"
description: "New phone photos appear in Immich on TrueNAS, but thumbnails never finish. Check the job queue, worker logs, and storage access to clear the thumbnail generation stall."
seo_title: "Immich Thumbnail Generation Stuck on TrueNAS: Clear the Queue"
seo_description: "New phone photos appear in Immich on TrueNAS, but thumbnails never finish. Check the job queue, worker logs, and storage access to clear the thumbnail generation stall."
keywords:
  - "immich thumbnail generation stuck"
date: 2026-12-17T11:11:22+08:00
publishDate: 2026-12-17T11:11:22+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

## What the stall looks like

You upload new photos from your phone, the assets show up in Immich on your TrueNAS host, but the thumbnail job never reaches completion and the library stays full of placeholders.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check the job queue first

Open the Immich web UI and go to Administration, then Jobs. Look at the Thumbnail job. If it shows active or waiting with a count that does not move, the queue is stalled rather than simply slow. Note the exact waiting and active numbers, wait two minutes, and compare. No change confirms a stall.

## Inspect the worker logs

On the TrueNAS host, open the Immich app logs and filter for thumbnail or worker entries. A repeated error about reading a file, permission denied, or a missing encoder points to the cause. If the log shows the worker restarting in a loop, the job cannot progress.

## Verify storage access

The thumbnail worker writes into the Immich upload and library datasets. Confirm the app user can read the original asset and write to the thumbnail location. A dataset that is full or mounted read-only will leave the job waiting forever. Check free space on the pool as well.

## Run a verification test

Restart the Immich app from TrueNAS, then upload one new photo from your phone. Watch the Thumbnail job count. If that single asset produces a thumbnail within a few minutes, the queue is moving again. If it stays pending, the underlying access or space issue remains.

## Recovery note

If you changed dataset permissions or mounts during diagnosis, revert them to the previous working state before restarting, so you do not introduce a second fault. When the queue still will not move after these checks, [Ask for help](/#consult) with your log excerpt and job counts. This resolves the **immich thumbnail generation stuck** condition by confirming whether the block is the queue, the worker, or storage access.
