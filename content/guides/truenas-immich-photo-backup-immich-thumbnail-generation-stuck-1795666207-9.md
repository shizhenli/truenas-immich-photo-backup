---
title: "Immich Thumbnail Generation Stuck: Diagnose the Job Queue Before It Blocks New Photos"
description: "New photos appear in Immich on TrueNAS but thumbnails never finish. Diagnose the stuck job queue, check worker health, and verify thumbnail generation safely."
seo_title: "Fix Immich Thumbnail Generation Stuck on TrueNAS"
seo_description: "New photos appear in Immich on TrueNAS but thumbnails never finish. Diagnose the stuck job queue, check worker health, and verify thumbnail generation safely."
keywords:
  - "immich thumbnail generation stuck"
date: 2026-12-12T11:16:42+08:00
publishDate: 2026-12-12T11:16:42+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You added new photos to Immich on your TrueNAS host, the assets show up, but the thumbnail generation stays stuck and the grid stays full of placeholders.

## Check the job queue first

Open Immich as an administrator and go to Administration > Jobs. Look at the thumbnail generation queue. If pending or active counts are not moving, the worker is blocked rather than slow. A healthy queue drains visibly over a few minutes; a stalled one holds the same numbers across two checks five minutes apart.

Next, confirm the worker container is running. On TrueNAS, open the Apps screen and inspect the Immich app. If the machine-learning or microservices container restarted recently, the thumbnail worker may have lost its connection to Redis. Restart the Immich app once, then recheck the queue counts. Do not restart repeatedly; one clean restart is the diagnostic.

## Verify with a single asset

Pick one newly uploaded photo, open its details, and use the regenerate thumbnail option for that asset only. If the thumbnail appears, the queue was stalled and the restart cleared it. If it fails again, the problem is the worker or storage path, not the phone upload.

## Recovery note

If regeneration still fails, note the exact time of the failure, then stop the Immich app before changing any dataset permissions or paths. Keep a copy of your current app configuration so you can restore it if a change makes things worse.

When the queue drains and the test asset renders, new photos should generate thumbnails normally. If the **immich thumbnail generation stuck** state returns after a restart, the worker logs will show the blocking error.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult) with those logs and the timestamps.
