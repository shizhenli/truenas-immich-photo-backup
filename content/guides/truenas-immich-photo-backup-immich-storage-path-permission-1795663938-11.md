---
title: "Immich Storage Path Permission: Diagnose Upload Denied on TrueNAS"
description: "Mobile or web uploads fail with permission denied even though the dataset has free space. Learn how to check Immich storage path permissions on TrueNAS and restore uploads."
seo_title: "Immich Storage Path Permission: Diagnose Upload Denied on TrueNAS"
seo_description: "Mobile or web uploads fail with permission denied even though the dataset has free space. Learn how to check Immich storage path permissions on TrueNAS and restore uploads."
keywords:
  - "immich storage path permission"
date: 2026-12-02T11:11:02+08:00
publishDate: 2026-12-02T11:11:02+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You're running Immich on TrueNAS and phone uploads suddenly fail with a permission denied error, even though the dataset exists and shows plenty of free space.

## Check the dataset mount and ownership

First, confirm where Immich actually writes. In the Immich app configuration, note the host path mapped to the upload location. Then open a TrueNAS shell and run `ls -ld /mnt/yourpool/yourdataset`. The output shows owner, group, and mode. If the owner is not the user or group Immich runs as, that is your first clue. Next, run `id` inside the Immich container or check the app's configured user. Compare the numeric UID and GID. A mismatch means Immich cannot create files in that directory.

## Check the parent path and ACLs

Permission problems often sit one level up. Run `ls -ld` on each parent directory in the path. If any parent lacks execute permission for the Immich user, the upload fails even when the final folder looks writable. On TrueNAS, also check ACLs with `getfacl /mnt/yourpool/yourdataset`. Look for an explicit deny entry or a missing entry for the Immich user. This is the most common cause of an **immich storage path permission** failure after a dataset move or app reinstall.

## Verification test

From the Immich container shell, run `touch /path/to/upload/testfile`. If it succeeds, delete the file and retry a small phone upload. If it fails with permission denied, the path or ACL still blocks writes.

## Rollback and recovery

Before changing ownership or ACLs, record the current values. If a change makes things worse, restore the previous owner and mode. Avoid recursive changes on shared datasets. If the checks are inconclusive, [ask for help](/#consult) with the exact `ls -ld` and `getfacl` output.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")
