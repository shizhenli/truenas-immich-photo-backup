---
title: "Immich Upload Denied by Dataset Permissions: Confirm the Ownership Mismatch Before You Change Anything"
description: "Uploads fail on TrueNAS Immich even though the dataset exists and has free space. Confirm the ownership mismatch on the dataset path, test a write as the Immich user, and recover safely if the change was wrong."
seo_title: "Immich Upload Denied by Dataset Permissions: Confirm the Ownership Mismatch"
seo_description: "Uploads fail on TrueNAS Immich even though the dataset exists and has free space. Confirm the ownership mismatch on the dataset path, test a write as the Immich user, and recover safely if the change was wrong."
keywords:
  - "immich truenas permission denied"
date: 2026-12-15T11:11:20+08:00
publishDate: 2026-12-15T11:11:20+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You are running Immich on TrueNAS and your phone or web upload fails with a permission error even though the dataset is present and shows free space.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Confirm the Path and Ownership First

Before touching permissions, verify which dataset Immich actually writes to. In the Immich app settings, note the upload location path. In the TrueNAS shell, run `ls -ld` on that exact path and on its parent. Read the owner and group columns. If the owner is root and the group is not the one Immich runs as, that is your mismatch. Also run `id` inside the Immich container or app context to see its user and group IDs. Compare those numbers to the directory listing. A numeric mismatch, not a name mismatch, is what blocks writes.

## Test a Write as the Immich User

From the shell, attempt a write as the Immich user into the upload directory, for example with `sudo -u <immich-user> touch <path>/probe`. Success means ownership is fine and the problem lies elsewhere, such as a read-only mount. A permission denied result confirms the dataset permissions are the cause. Remove the probe file afterward.

## Fix and Verify

Set the dataset owner and group to match the Immich user, then reapply recursively only on the upload subtree. Retry a single small upload from the web UI first, then from the phone. If it succeeds, the **immich truenas permission denied** error is resolved.

## Rollback Note

Record the original owner and group before changing them. If uploads still fail or other apps lose access, restore those values and recheck the mount options. If the mismatch persists after a correct ownership change, [Ask for help](/#consult).
