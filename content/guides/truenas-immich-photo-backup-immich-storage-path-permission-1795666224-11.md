---
title: "Immich Upload Fails on TrueNAS: Diagnose Dataset Permission Denials"
description: "Mobile or web uploads fail with permission denied even though the dataset has free space. Follow these checks to diagnose and resolve the immich storage path permission issue on TrueNAS."
seo_title: "Immich Upload Denied by Dataset Permissions on TrueNAS — Fix"
seo_description: "Mobile or web uploads fail with permission denied even though the dataset has free space. Follow these checks to diagnose and resolve the immich storage path permission issue on TrueNAS."
keywords:
  - "immich storage path permission"
date: 2026-12-13T11:11:19+08:00
publishDate: 2026-12-13T11:11:19+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You're running Immich on TrueNAS with a phone photo library, and uploads fail with a permission error even though the dataset exists and shows free space. Before changing anything, complete a controlled diagnosis so you fix the right layer.

## Check the upload path and ownership

First, confirm the exact path Immich writes to. In the Immich app configuration, note the mapped upload location (often /usr/src/app/upload or a custom mount). On TrueNAS, open a shell and run `ls -ld /mnt/<pool>/<dataset>` and `ls -ln /mnt/<pool>/<dataset>`. The numeric owner and group must match the user ID the Immich container runs as. If the directory is owned by root with mode 755, a non-root Immich process cannot create files. That is your denial.

## Check dataset permissions and ACL type

In TrueNAS, open the dataset permissions panel. If the dataset uses POSIX permissions, verify the owner and group allow write. If it uses an ACL, confirm the Immich user or group has a modify or write entry. A common trap is an ACL that grants read and execute but not write. Also check that the dataset is not set to read-only.

## Verification test

From the TrueNAS shell, switch to the Immich user or use `sudo -u <immich-user> touch /mnt/<pool>/<dataset>/testfile`. If that fails with permission denied, the problem is the **immich storage path permission** configuration, not the app. If it succeeds, retry a small upload from the web UI and confirm the file appears.

## Rollback and recovery

Before editing ACLs, record the current owner, group, and ACL entries. If a change breaks access, restore those values exactly. Avoid recursive permission changes on a live library; apply them to the upload root only.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the checks are inconclusive, [ask for help](/#consult) with your path, owner IDs, and ACL output.
