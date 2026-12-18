---
title: "Immich Mobile App Background Upload Stalls After the First Batch"
description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Check background app refresh, battery optimization, and Immich settings to restore reliable uploads."
seo_title: "Fix Immich Mobile App Background Upload Stalling After First Batch"
seo_description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Check background app refresh, battery optimization, and Immich settings to restore reliable uploads."
keywords:
  - "immich mobile app background upload"
date: 2026-12-18T11:11:24+08:00
publishDate: 2026-12-18T11:11:24+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You set up Immich on your TrueNAS host, started a backup on your phone, and watched the first batch of photos upload, but then the progress simply stopped.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check Background App Refresh and Battery Optimization

On both iOS and Android, the operating system can pause background tasks to save power. Open your phone settings, find Immich in the app list, and confirm that background app refresh is enabled. On Android, also set Immich's battery usage to unrestricted. Return to Immich and start a backup. If the first batch completes and the next batch begins within a minute, the OS was pausing the app. If nothing changes, continue below.

## Verify Immich Mobile Settings

In the Immich app, go to Backup settings and confirm that background backup is turned on. Check that the selected albums still contain photos and that no upload limit is set too low. Look at the server address: it must be reachable from the phone's current network. A wrong address can let the first batch through if it was cached, then fail silently. After adjusting any setting, force-close Immich and reopen it. This helps if the **immich mobile app background upload** was interrupted by a stale session.

## Run a Verification Test

Disable Wi-Fi, use mobile data, and start a small backup of five new photos. Watch the Immich server logs on TrueNAS for upload requests. If the five photos appear, the original stall was likely a network or power-saving issue. If they do not, note the last log entry and the exact time the upload stopped.

## Rollback and Recovery

If changes make things worse, revert the battery and background settings to their previous values, then restart the Immich app. Do not delete uploaded photos from the server during troubleshooting. If the stall persists after these checks, [Ask for help](/#consult) with your log excerpt and phone model.
