---
title: "Immich Mobile Backup Halts After First Batch: A Practical Fix"
description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Check background upload settings, server reachability, and storage permissions to restore reliable photo backup."
seo_title: "Immich Mobile Backup Stops After First Batch on TrueNAS"
seo_description: "Troubleshoot Immich mobile backup that stops after the first batch on TrueNAS. Check background upload settings, server reachability, and storage permissions to restore reliable photo backup."
keywords:
  - "immich mobile app background upload"
date: 2026-12-14T09:12:07+08:00
publishDate: 2026-12-14T09:12:07+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You set up Immich on TrueNAS and started a phone backup, but it stops after the first batch of photos and never finishes.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check Background Upload Settings

Open the Immich mobile app and go to Settings > Backup. Confirm that background backup is enabled and that the app has the necessary permissions. On Android, check that battery optimization is disabled for Immich; on iOS, ensure Background App Refresh is on. If background backup is off, the app may only upload while open, causing the first batch to complete and then stall.

## Verify Server Reachability

From your phone, open a browser and navigate to your TrueNAS Immich URL. If the page loads, the server is reachable. If not, check that your phone is on the same network and that the Immich service is running on TrueNAS. A common issue is the phone switching to cellular data, which may be blocked by your firewall.

## Inspect Storage Permissions

On TrueNAS, verify that the Immich dataset has write permissions for the user running the Immich service. Incorrect permissions can cause uploads to fail after the first batch. Use the TrueNAS shell to check ownership and permissions on the upload directory.

## Run a Verification Test

Disable Wi-Fi on your phone, then re-enable it and open Immich. Start a manual backup of a small album. Watch the progress; if it completes, background upload is working. If it stalls again, repeat the checks above.

## Rollback and Recovery

If changes cause issues, revert the app settings or TrueNAS permissions to their previous state. For persistent problems with **immich mobile app background upload**, [Ask for help](/#consult) to get a controlled diagnosis.
