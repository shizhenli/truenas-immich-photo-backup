---
title: "Immich Mobile Backup Stops After the First Batch: A Practical Fix"
description: "Fix Immich mobile backup that stops after the first batch on TrueNAS. Step-by-step checks for background upload stalls, with verification and rollback."
seo_title: "Immich Mobile App Background Upload Stops After First Batch"
seo_description: "Fix Immich mobile backup that stops after the first batch on TrueNAS. Step-by-step checks for background upload stalls, with verification and rollback."
keywords:
  - "immich mobile app background upload"
date: 2026-12-07T11:11:17+08:00
publishDate: 2026-12-07T11:11:17+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone says backup started, but the progress freezes after the first batch of photos and never resumes. This usually means the app lost its background upload permission or the connection dropped between batches, not that your TrueNAS server is down. Here is how to isolate the cause.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check background app refresh and battery optimization
On the phone, open Settings and find Immich. Confirm background app refresh is enabled and battery optimization is set to unrestricted. If either is off, the system suspends the **immich mobile app background upload** after the first batch. Result to expect: with both enabled, the app should keep processing queued photos when you switch away.

## Check the upload queue and server reachability
Open Immich and go to the backup screen. Note the number of remaining items. Then open a browser on the phone and load your TrueNAS Immich address. If the page loads, the server is reachable; if not, fix LAN access first. Also confirm the phone is on the same network or VPN as the TrueNAS host.

## Check storage and permissions on TrueNAS
On the TrueNAS host, verify the Immich dataset has free space and that the upload user can write to it. A full dataset or denied write stops new batches silently. Expect the dataset to show free space and correct ownership before retrying.

## Verification test
Disable Wi-Fi, re-enable it, then start a small manual backup of five new photos while keeping the app open. If all five complete, background upload is the remaining issue; if it stalls again, capture the app log and server log timestamps.

## Rollback and recovery
If a recent permission or dataset change caused the stall, revert that change, restart the Immich containers, and re-run the five-photo test. If the queue is corrupted, clear the app cache and rescan; no photos are deleted from the server.

If the stall persists after these checks, [ask for help](/#consult) with your logs and dataset details.
