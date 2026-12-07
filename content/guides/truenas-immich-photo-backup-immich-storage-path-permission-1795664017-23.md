---
title: "Immich Storage Path Permission: Fix Upload Denied by Dataset Permissions"
description: "Mobile or web uploads fail with permission denied even though your TrueNAS dataset has free space. Follow these checks to fix the immich storage path permission and restore uploads."
seo_title: "Immich Storage Path Permission: Fix Upload Denied on TrueNAS"
seo_description: "Mobile or web uploads fail with permission denied even though your TrueNAS dataset has free space. Follow these checks to fix the immich storage path permission and restore uploads."
keywords:
  - "immich storage path permission"
date: 2026-12-07T09:12:00+08:00
publishDate: 2026-12-07T09:12:00+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You are running Immich on TrueNAS, your phone library is ready, but uploads fail with a permission denied error even though the dataset exists and has free space.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check the dataset ownership and mode

Open the TrueNAS shell and run `ls -ld /mnt/yourpool/immich`. The third and fourth columns show the owner user and group; the first column shows permissions. Immich's container runs as a specific user (often root or a dedicated UID). If the dataset is owned by a different user and the mode is `755`, the container cannot write. The expected result is that the owner matches the Immich runtime user and the mode allows write, for example `775` or `770` with a shared group. If you see `root:root` with `755` but Immich runs as a non-root UID, that is your failure.

## Check the parent path and mount

Run `namei -l /mnt/yourpool/immich/upload` to see every directory in the path. Any parent without execute permission for the Immich user blocks access. Also confirm the host path is mounted into the container at the expected location; a mismatch means Immich writes to an internal path that is not your dataset. Correct the mount or the ownership, not both at once.

## Verification test

From the host, switch to the Immich runtime user and create a test file: `sudo -u immich touch /mnt/yourpool/immich/upload/test.txt`. If it succeeds, delete it and retry a small upload from the web UI. If it fails, the **immich storage path permission** is still wrong; recheck the owner and mode.

## Rollback note

Before changing ownership or mode, record the current values with `ls -ld`. To revert, restore the original owner and mode with `chown` and `chmod`. If uploads still fail after these checks, [ask for help](/#consult) with the output of the commands above.
