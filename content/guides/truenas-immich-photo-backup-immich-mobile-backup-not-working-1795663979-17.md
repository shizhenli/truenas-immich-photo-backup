---
title: "Immich Mobile Backup Stalls After First Batch on TrueNAS: A Focused Fix"
description: "Troubleshoot Immich mobile backup stopping after the first batch on TrueNAS. Check server logs, permissions, and network to restore full photo backup."
seo_title: "Immich Mobile Backup Not Working: First-Batch Stall Fix on TrueNAS"
seo_description: "Troubleshoot Immich mobile backup stopping after the first batch on TrueNAS. Check server logs, permissions, and network to restore full photo backup."
keywords:
  - "immich mobile backup not working"
date: 2026-12-04T11:11:40+08:00
publishDate: 2026-12-04T11:11:40+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You start a backup on your phone, the first few photos upload, then everything stops—leaving your library incomplete.

## Check the server log for the first-batch cutoff

On your TrueNAS host, open the Immich container logs (e.g., `docker logs immich_server` or the app's log viewer). Look for entries around the time the first batch finished. If you see `ENOSPC`, the dataset is full—free space or expand it. If you see `EACCES` or `permission denied`, the upload user lacks write access to the upload folder. Note the exact error; that tells you which path to fix.

## Verify dataset permissions and free space

In TrueNAS, check the dataset used for Immich uploads. Confirm it has at least 10% free space. Then inspect permissions: the user running Immich (often `netdata` or a custom app user) must own or have write access to the upload directory. A common cause of **immich mobile backup not working** after the first batch is a permissions mismatch that only surfaces when the second batch tries to create new subfolders. Adjust the dataset ACL to grant write access to the correct user, then restart the Immich app.

## Run a verification test

On your phone, force-stop the Immich app, reopen it, and start backup again. Watch the server log in real time. You should see new upload entries continue past the first batch. If uploads still stop, check the phone's battery optimization settings—some Android devices kill background uploads after a short burst. Disable optimization for Immich and retry.

## Rollback note

If changes to permissions or dataset settings cause new errors, revert the ACL to its previous state and restart the app. Keep a note of the original permissions before editing.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the log shows no clear error and the stall persists, [ask for help](/#consult) with your log excerpt and dataset details.
