---
title: "Immich Upload Denied by Dataset Permissions on TrueNAS: A Controlled Diagnosis"
description: "Mobile or web upload fails with permission denied even though the dataset has free space. Follow these checks to diagnose and fix Immich dataset permissions on TrueNAS."
seo_title: "Immich TrueNAS Permission Denied: Fix Upload Denied by Dataset Permissions"
seo_description: "Mobile or web upload fails with permission denied even though the dataset has free space. Follow these checks to diagnose and fix Immich dataset permissions on TrueNAS."
keywords:
  - "immich truenas permission denied"
date: 2026-11-29T11:09:20+08:00
publishDate: 2026-11-29T11:09:20+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

## Understand the symptom

You are running Immich on TrueNAS with a phone photo library, and uploads fail with a permission error while the dataset exists and has free space. This means the Immich service account cannot write to the dataset path, not that storage is full.

## Check ownership and mode

Open a TrueNAS shell and run `ls -ld /mnt/<pool>/<dataset>/immich`. The output shows owner, group, and permissions. Immich typically runs as a user such as `immich` or a configured UID. If the owner or group does not match that service account and the mode lacks write permission for others, uploads will be denied. Also run `id <immich-user>` to confirm the UID and GID the service uses. If the dataset owner is `root:root` with mode `755`, the Immich user cannot create files.

## Check ACLs

If the dataset uses TrueNAS ACLs, run `getfacl /mnt/<pool>/<dataset>/immich`. Look for an entry granting write to the Immich UID or group. A missing entry explains the denial even when basic mode looks correct. This is the most common cause of **immich truenas permission denied** on uploads.

## Apply the fix

Set ownership to the Immich service account: `chown -R <immich-user>:<immich-group> /mnt/<pool>/<dataset>/immich`. Then ensure the mode allows write, for example `chmod -R u+rwX` for the owner. If ACLs are in use, add a write ACL for the Immich UID instead of changing the mode. Do not open permissions to everyone unless you accept the risk.

## Verification test

As the Immich user, run `touch /mnt/<pool>/<dataset>/immich/testfile`. A successful command with no error confirms write access. Remove the test file, then retry a small upload from the mobile app. If it succeeds, the permission issue is resolved.

## Rollback note

If the change breaks other services, restore the previous owner and mode recorded from the first `ls -ld` output. For persistent ACL issues,

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult) before making broader changes.
