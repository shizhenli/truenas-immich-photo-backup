---
title: "Immich Upload Denied by Dataset Permissions: A Focused Fix"
description: "Mobile or web uploads fail with permission denied even though the dataset has free space. Follow these steps to diagnose and restore uploads."
seo_title: "Fix immich truenas permission denied on Upload"
seo_description: "Mobile or web uploads fail with permission denied even though the dataset has free space. Follow these steps to diagnose and restore uploads."
keywords:
  - "immich truenas permission denied"
date: 2026-12-10T11:06:49+08:00
publishDate: 2026-12-10T11:06:49+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You are running Immich on TrueNAS, and uploads from your phone or browser fail with a permission error while the dataset clearly has free space.

## Confirm the exact error

Check the Immich server logs for the upload attempt. A permission failure typically shows as EACCES or "permission denied" when writing to the upload folder. If you see that, the issue is filesystem ownership or mode, not storage capacity.

## Inspect dataset ownership and mode

From the TrueNAS shell, run:

`ls -ld /mnt/<pool>/<dataset>/immich/upload`

Interpret the result: the owner and group must match the user Immich runs as (often UID 1000 or the apps user). If the owner is root or another user, uploads will be denied. Also check that the mode allows writing (for example, 775 or 770 with the correct group).

## Apply the correct ownership

If ownership is wrong, set it with:

`chown -R <immich-user>:<immich-group> /mnt/<pool>/<dataset>/immich`

Then ensure the directory is writable by that user. Avoid broad chmod 777; use group write instead.

## Verification test

As the Immich user, create a test file in the upload directory:

`sudo -u <immich-user> touch /mnt/<pool>/<dataset>/immich/upload/testfile`

If this succeeds, retry a small upload from the web UI. If it still fails, recheck the container mount path and that the dataset is mounted read-write.

## Rollback note

Before changing ownership recursively, note the original owner and mode so you can restore them if another service depends on them. If the problem persists after these checks, it may be an ACL or container mapping issue;

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult) for a controlled diagnosis.

Resolving this **immich truenas permission denied** error restores expected upload behavior.
