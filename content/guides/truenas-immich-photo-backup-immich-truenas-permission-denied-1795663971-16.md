---
title: "Immich on TrueNAS: Fix Permission Denied Uploads When the Dataset Has Space"
description: "Mobile or web uploads fail with permission denied even though the Immich dataset exists and has free space. Follow these checks to confirm ownership and ACLs, run a verification test, and recover safely."
seo_title: "Immich TrueNAS Permission Denied: Fix Uploads When Dataset Has Free Space"
seo_description: "Mobile or web uploads fail with permission denied even though the Immich dataset exists and has free space. Follow these checks to confirm ownership and ACLs, run a verification test, and recover safely."
keywords:
  - "immich truenas permission denied"
date: 2026-12-04T09:11:48+08:00
publishDate: 2026-12-04T09:11:48+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You are running Immich on TrueNAS and your phone or web upload fails with a permission error, even though the dataset exists and shows free space.

## Confirm the exact denial

Open the Immich container logs immediately after a failed upload. Look for `EACCES` or `permission denied` on a path under `/usr/src/app/upload` or your mapped upload folder. If the log shows a different error, stop here; this article targets dataset permission denials only. Next, in TrueNAS, open the dataset used for Immich uploads and check its owner and group. The Immich container typically runs as a non-root user (often UID 1000). If the dataset owner is root and the container user lacks write access, uploads will fail. Also inspect the dataset ACL: the container user needs write and execute on the upload directory and its parents.

## Run a verification test

From the TrueNAS shell, create a test file as the container user inside the upload directory, for example using `su` or `docker exec` to run `touch` in the mapped path. If that fails with permission denied, the dataset permissions are the cause. If it succeeds, recheck the container's volume mapping and restart Immich.

## Fix and roll back safely

Correct the dataset owner or add an ACL entry granting the container user write access, then restart the Immich container. Before changing ACLs, record the current settings so you can revert. If uploads still fail, restore the previous ACL and consult the logs again. For a guided review of your exact setup, [ask for help](/#consult).

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

A controlled check like this resolves most cases of **immich truenas permission denied** without touching unrelated services.
