---
title: "Immich Thumbnail Generation Stuck: Diagnose the Queue Before It Stalls"
description: "New photos appear in Immich but thumbnails never finish generating on TrueNAS. Check the job queue, worker logs, and storage permissions to clear the stall."
seo_title: "Immich Thumbnail Generation Stuck: Diagnose the Queue Before It Stalls"
seo_description: "New photos appear in Immich but thumbnails never finish generating on TrueNAS. Check the job queue, worker logs, and storage permissions to clear the stall."
keywords:
  - "immich thumbnail generation stuck"
date: 2026-12-06T09:11:54+08:00
publishDate: 2026-12-06T09:11:54+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

## What the stall looks like

You upload new photos from your phone to Immich on TrueNAS, the assets show up in the timeline, but the thumbnail placeholders never resolve into images.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check the job queue first

Open the Immich web UI, go to Administration, then Jobs. Look at the Thumbnail Generation job. If the queue shows active jobs that never decrease, or a growing waiting count with no completions, the worker is stalled rather than slow. If the queue is empty but thumbnails are still missing, the job may be failing silently on each attempt.

## Inspect the worker logs

From the TrueNAS shell, check the Immich server container logs for repeated errors around thumbnail generation. Look for messages about missing files, permission denied, or sharp/libvips failures. A permission denied result means the container user cannot read the upload location or write to the thumbnail path. Confirm the dataset mount paths and ownership match what the Immich app expects.

## Restart the job worker

In Administration, Jobs, pause the thumbnail queue, wait for active jobs to drain or fail, then resume it. If jobs remain stuck, restart the Immich server container from the TrueNAS Apps screen. This clears hung worker processes without touching your library.

## Verification test

Upload one new photo from your phone. Watch the Jobs page: the thumbnail job should move from waiting to active to completed within a minute or two, and the thumbnail should appear in the timeline. If it completes, the **immich thumbnail generation stuck** condition is cleared.

## Rollback and recovery

If restarting makes things worse, stop the container and restore the previous app configuration from your TrueNAS snapshot before retrying. If the queue still will not clear after these checks, [ask for help](/#consult) with your log excerpt and job queue screenshot.
