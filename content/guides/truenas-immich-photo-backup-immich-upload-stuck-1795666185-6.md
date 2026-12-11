---
title: "Immich Upload Stuck on the First Batch: A Practical Mobile Backup Fix"
description: "Phone backup starts but stops after the first batch on TrueNAS Immich. Check server logs, permissions, and network, then verify with a small test album."
seo_title: "Immich Upload Stuck on First Batch: TrueNAS Mobile Backup Fix"
seo_description: "Phone backup starts but stops after the first batch on TrueNAS Immich. Check server logs, permissions, and network, then verify with a small test album."
keywords:
  - "immich upload stuck"
date: 2026-12-11T11:10:27+08:00
publishDate: 2026-12-11T11:10:27+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone says backup started, but after the first batch of photos the progress stops and never resumes, leaving you with an incomplete library.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Confirm where the batch stops

Open the Immich web UI on the TrueNAS host and go to Administration > Jobs. Find the most recent mobile backup job and note its status and timestamp. If it shows as running with no progress for more than ten minutes, the job is stalled. Next, check the Immich server logs for errors around that timestamp. Look for permission denied, connection reset, or timeout messages. A permission error points to the upload dataset; a timeout points to the network path between phone and server.

## Check the upload path and storage

On TrueNAS, verify the Immich dataset has free space and that the immich user owns the upload directory. Run a quick write test from the Immich container shell by creating a small file in the upload folder. If that fails, fix ownership or quota before retrying. Also confirm your phone is on the same LAN and not switching to cellular mid-batch, which can leave an **immich upload stuck** at the first checkpoint.

## Verification test

Create a new album on the phone with five photos and start a backup for that album only. Watch the job in Administration > Jobs. If all five complete, the original batch likely hit a single corrupt file or a brief network drop. Retry the full backup. If the test also stalls, capture the server log lines and note the exact file size and type that fails.

## Rollback and recovery

If a failed batch left partial assets, remove the incomplete job from the queue and restart the Immich service. Do not delete the original phone photos. If the stall returns after a configuration change, revert that change before retrying. For a guided diagnosis, [ask for help](/#consult).
