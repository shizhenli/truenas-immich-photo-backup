---
title: "Immich Backup Job Failed: Thumbnails Stuck After New Assets Appear"
description: "New photos upload but thumbnails never finish generating on TrueNAS? Diagnose the stuck Immich thumbnail job with concrete checks, a verification test, and a safe recovery path."
seo_title: "Immich Backup Job Failed: Fix Stuck Thumbnail Generation on TrueNAS"
seo_description: "New photos upload but thumbnails never finish generating on TrueNAS? Diagnose the stuck Immich thumbnail job with concrete checks, a verification test, and a safe recovery path."
keywords:
  - "immich backup job failed"
date: 2026-12-18T09:12:06+08:00
publishDate: 2026-12-18T09:12:06+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

## When new photos arrive but thumbnails never finish

You are running Immich on TrueNAS, new phone photos appear in the library, but thumbnail generation stays stuck and never completes.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check the job state and logs first

Open the Immich admin panel and look at the job queue for thumbnail generation. A healthy queue drains steadily; a stuck one shows the same count across two refreshes several minutes apart. Next, inspect the server logs from the TrueNAS shell, for example with `docker logs immich_server --tail 200` or the equivalent for your deployment. Look for repeated errors about the thumbnail worker, missing write access, or out-of-memory kills. If the worker restarts in a loop, that is your signal: the job is failing, not merely slow. Confirm the upload and thumbnail directories are writable by the Immich user, since a permissions regression after an update can cause exactly this symptom and surface as an **immich backup job failed** message in the queue.

## Verification test

Upload one small test photo from your phone. Watch the queue count and the log tail together. If the asset is recorded but the thumbnail job never advances, the worker is blocked. Restart only the thumbnail worker container, then repeat the single-photo test. A thumbnail appearing within a minute confirms recovery.

## Rollback and recovery

If the restart does not clear the stall, stop the stack, back up the database and upload folder, and roll back to the previous Immich image tag. Re-run the single-photo test before resuming your full library. If the queue still refuses to drain, [Ask for help](/#consult) with your log excerpt and job counts.
