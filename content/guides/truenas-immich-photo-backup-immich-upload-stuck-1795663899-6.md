---
title: "Immich Upload Stuck on the First Batch: A Practical Fix for TrueNAS Mobile Backup"
description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Check server reachability, dataset permissions, and app state, then verify with a test upload and roll back safely."
seo_title: "Immich Upload Stuck: Fix Mobile Backup Stopping After First Batch on TrueNAS"
seo_description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Check server reachability, dataset permissions, and app state, then verify with a test upload and roll back safely."
keywords:
  - "immich upload stuck"
date: 2026-11-30T11:11:08+08:00
publishDate: 2026-11-30T11:11:08+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone says backup started, but after the first batch of photos the progress freezes and no new items appear in Immich on your TrueNAS host.

## Check server reachability and the mobile job state

On the phone, open Immich and confirm the server URL still responds. If the app shows an offline or timeout banner, the first batch may have exhausted a weak Wi-Fi link. Switch to a stable LAN connection and retry. Next, check the backup job in the Immich web UI. A job stuck in active with no progress often means the server accepted the first batch but cannot write the next files. If the job shows failed, note the error text before clearing it. Do not clear the job until you have recorded the message.

## Inspect dataset permissions and free space

On TrueNAS, open the Immich app and locate the upload dataset. Confirm the dataset has free space; a full pool stops writes after the first batch. Check that the dataset owner and permissions allow the Immich container user to write. If permissions were recently changed, the first batch may have succeeded under an old mapping and later files fail. Also confirm the app's storage mount points still resolve; a moved or renamed dataset breaks writes mid-job. This is a common cause of an **immich upload stuck** at the first batch.

## Verification test

Create a new album on the phone with five small photos and start a manual backup of that album only. If all five upload and appear in the web UI, the path is healthy. If it stops again at the same count, the failure is server-side, not the phone.

## Rollback and recovery

If you changed permissions or mounts, restore the previous dataset settings before retrying. If the job remains wedged, restart the Immich app, then re-run the five-photo test. Keep the original error text for support. If the test still fails,

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult) with the job error and dataset details.
