---
title: "Immich Mobile Upload Stuck at the First Batch: Diagnose the Stall Before Retrying"
description: "Troubleshoot an Immich mobile upload stuck after the first batch on TrueNAS: check server reachability, dataset free space, and job queue, then verify with a small test album."
seo_title: "Immich Mobile Upload Stuck at the First Batch on TrueNAS"
seo_description: "Troubleshoot an Immich mobile upload stuck after the first batch on TrueNAS: check server reachability, dataset free space, and job queue, then verify with a small test album."
keywords:
  - "immich mobile upload stuck"
date: 2026-12-03T11:11:28+08:00
publishDate: 2026-12-03T11:11:28+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You started a phone backup to Immich on your TrueNAS host, the app said it began, and then the count froze after the first batch of photos.

## Confirm the server is still answering

Open the Immich web UI from a browser on the same LAN. If it loads, the server process is alive and the problem is likely the upload path, not the whole service. If it does not load, stop here and check the app container state first.

## Check free space and dataset permissions

On TrueNAS, open the dataset that holds Immich uploads and read the available space. A dataset at or near full will accept the first small batch and then stall. Next, confirm the app user can write to that dataset; a permissions change after setup can block new files even though old ones remain visible.

## Inspect the job queue

In the Immich web UI, open the administration area and look at the job queue. If upload or thumbnail jobs sit in waiting with no progress, note the count. A queue that never drains points to a stuck worker, not a phone issue.

## Run a verification test

Create one small album on the phone with five photos and back up only that album. Watch the count for two minutes. If all five arrive, the original stall was likely a single large batch or a transient connection drop. If it freezes again at the first batch, the write path or queue is still blocked.

## Recover safely

Before changing permissions or restarting containers, note the current dataset settings so you can restore them. After any change, re-run the five-photo test. If the stall returns and you cannot isolate it,

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult) with the queue counts and dataset space readings. This **immich mobile upload stuck** pattern is usually resolved by freeing space, correcting write access, or clearing a stalled worker, then retesting with a small album.
