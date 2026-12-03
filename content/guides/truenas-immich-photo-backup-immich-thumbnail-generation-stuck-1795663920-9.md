---
title: "Immich Thumbnail Generation Stuck on TrueNAS: Clear the Queue and Restart Workers"
description: "New photos appear in Immich but thumbnails never finish generating on TrueNAS. Diagnose the stuck job queue, check worker health, and safely restart thumbnail workers."
seo_title: "Immich Thumbnail Generation Stuck on TrueNAS: Clear the Queue and Restart Workers"
seo_description: "New photos appear in Immich but thumbnails never finish generating on TrueNAS. Diagnose the stuck job queue, check worker health, and safely restart thumbnail workers."
keywords:
  - "immich thumbnail generation stuck"
date: 2026-12-01T11:11:23+08:00
publishDate: 2026-12-01T11:11:23+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You uploaded new phone photos to Immich on TrueNAS, the assets show up in the timeline, but the thumbnails never finish generating. This is a job queue stall, not a lost upload, and you can diagnose it without reinstalling anything.

## Confirm the Queue Is Actually Stalled

Open the Immich web UI and go to Administration > Jobs. Select the Thumbnail Generation job and check the Active and Waiting counts. If Active stays above zero for more than 15 minutes while Waiting keeps growing, the worker is stuck rather than simply busy. Note the exact numbers before changing anything.

## Check Worker Health and Logs

On the TrueNAS host, inspect the Immich app logs for the microservices container. Look for repeated errors such as database connection timeouts, out-of-memory kills, or permission denied on the upload or thumbs folders. If the logs show OOM, stop here and increase the container memory limit before retrying. If they show permission errors, verify the dataset ownership matches the Immich user ID.

## Restart the Stuck Workers

In the Immich UI, pause the Thumbnail Generation job, wait for Active to drop to zero, then resume it. If Active does not clear, restart the Immich app from the TrueNAS Apps screen. This clears the in-memory queue without touching your photo library.

## Verification Test

Upload one new photo from your phone. Within a few minutes, confirm a thumbnail appears in the Immich timeline and that Active returns to zero in the Jobs panel. If it does, the **immich thumbnail generation stuck** condition is resolved.

## Rollback and Recovery

If thumbnails still fail after the restart, stop the app and take a snapshot of the Immich dataset before making further changes. You can then safely regenerate thumbnails from Administration > Jobs without risking original assets. For guided diagnosis, [ask for help](/#consult).

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")
