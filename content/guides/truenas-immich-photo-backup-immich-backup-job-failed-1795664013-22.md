---
title: "Immich Backup Job Failed: New Photos Arrive but Thumbnails Stay Stuck"
description: "New photos upload to Immich on TrueNAS but thumbnail generation never finishes. Diagnose the stalled job, confirm the cause, and recover cleanly."
seo_title: "Immich Backup Job Failed: Thumbnails Stuck on TrueNAS"
seo_description: "New photos upload to Immich on TrueNAS but thumbnail generation never finishes. Diagnose the stalled job, confirm the cause, and recover cleanly."
keywords:
  - "immich backup job failed"
date: 2026-12-06T11:11:17+08:00
publishDate: 2026-12-06T11:11:17+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You uploaded new photos from your phone, the assets appear in Immich, but the thumbnail generation stays stuck and never completes.

## Confirm what is actually stuck

Open the Immich web UI and check the job queue page. Find the thumbnail generation job and note whether it shows active, waiting, or failed. If it sits at active with no progress for more than a few minutes, the worker is stalled rather than busy. Next, check the TrueNAS shell for the Immich app logs and look for repeated errors around the thumbnail worker, such as permission denied or out of memory. A permission error means the upload dataset is not writable by the Immich user; an out of memory error means the container is being killed mid-job. Either one can surface as an **immich backup job failed** state even though the upload itself succeeded.

## Run the verification test

Upload one small test photo from your phone. Watch the queue page for two minutes. If the test photo also never produces a thumbnail, the worker is broken, not the original batch. If it completes, the earlier batch is simply queued behind a stuck entry.

## Recover the queue

In the job queue page, clear the stuck thumbnail job, then restart the Immich app from TrueNAS. After restart, confirm the worker starts cleanly in the logs. If the job fails again immediately, fix the underlying cause first: correct dataset ownership for permission errors, or raise the container memory limit for memory errors. Re-run thumbnail generation for the affected assets only after the worker stays healthy for several minutes. Keep a note of the original job settings so you can restore them if a change makes things worse.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the worker still stalls after these steps, [ask for help](/#consult) with your log excerpt and queue state.
