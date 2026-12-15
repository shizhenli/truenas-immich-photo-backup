---
title: "Immich Mobile Upload Stuck at the First Batch: Diagnose the Stall"
description: "Troubleshoot an Immich mobile backup that stops after the first batch on TrueNAS. Check server logs, storage, and app state to restore uploads."
seo_title: "Fix Immich Mobile Upload Stuck at First Batch on TrueNAS"
seo_description: "Troubleshoot an Immich mobile backup that stops after the first batch on TrueNAS. Check server logs, storage, and app state to restore uploads."
keywords:
  - "immich mobile upload stuck"
date: 2026-12-15T09:12:05+08:00
publishDate: 2026-12-15T09:12:05+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone says backup started, but the photos stop after the first batch, leaving the rest waiting.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check the server-side upload log

On the TrueNAS host, open the Immich container logs and look for the last upload entry. If you see a 413 or 507 error, the batch is being rejected for size or storage. A 500 error points to a server-side failure during processing. Note the exact timestamp and error code before changing anything.

## Verify storage and permissions

Confirm the dataset backing Immich has free space and that the upload user can write to it. A full pool or a read-only mount will accept the first small batch then fail silently on the next. Check the dataset quota and the container's mount path. If permissions were recently changed, that is the likely cause.

## Inspect the mobile app state

In the Immich app, open the backup status screen. If it shows a completed count that matches the first batch and no error, the app may be waiting on a server response. Force-stop the app, clear its cache, and reopen it. Do not clear app data unless you have confirmed the server has the originals.

## Run a verification test

Add one new photo to the phone's camera roll, then start backup manually. Watch the server log for that file. If it uploads, the stall was a transient batch failure. If it stalls again at the same point, the issue is server-side and repeatable.

## Rollback and recovery

If you changed permissions or mount settings, revert them to the last known working state before retrying. Keep the original files on the phone until the server confirms them. For a persistent **immich mobile upload stuck** condition, capture the log excerpt and [Ask for help](/#consult) with the timestamp and error code.
