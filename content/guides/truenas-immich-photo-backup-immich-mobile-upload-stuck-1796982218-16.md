---
title: "Immich Mobile Upload Stuck: Why Backup Halts After the First Batch on TrueNAS"
description: "Mobile backup starts but stops after the first batch on TrueNAS Immich. Learn to check server logs, storage, and network to diagnose and recover the stalled upload."
seo_title: "Immich Mobile Upload Stuck After First Batch on TrueNAS: Fix the Halt"
seo_description: "Mobile backup starts but stops after the first batch on TrueNAS Immich. Learn to check server logs, storage, and network to diagnose and recover the stalled upload."
keywords:
  - "immich mobile upload stuck"
date: 2026-12-19T11:11:18+08:00
publishDate: 2026-12-19T11:11:18+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone shows backup started, but after the first batch of photos, the upload halts and never resumes—leaving your library incomplete.

This is a common **immich mobile upload stuck** scenario on TrueNAS. The first batch often succeeds because the server accepts initial connections, but subsequent batches fail due to resource limits, permission issues, or network timeouts. Let’s diagnose methodically.

## Check server logs for upload errors

On your TrueNAS host, open the Immich container logs (e.g., `docker logs immich_server`). Look for entries around the time the upload stopped. Specifically, search for `ENOSPC`, `EACCES`, or `timeout`. If you see `ENOSPC`, the dataset is full—check `df -h` on the pool. If `EACCES`, permissions on the upload folder are wrong; ensure the user inside the container has write access. A `timeout` suggests network or reverse proxy limits.

## Verify storage and permissions

Run `df -h` on the dataset where Immich stores uploads. If usage is above 95%, free space or expand the pool. Next, confirm the upload directory ownership matches the container’s user (often `1000:1000`). Use `ls -l` on the upload folder. If ownership is incorrect, adjust with `chown -R 1000:1000 /path/to/uploads`. Also check that the dataset is not read-only.

## Test with a small batch

Disable backup on your phone, then re-enable it for a single new photo. Watch the server logs in real time. If that photo uploads, the issue is batch-related—likely a timeout or memory limit. Increase the container’s memory or adjust the reverse proxy timeout (e.g., `proxy_read_timeout 300s`). If it fails, the problem is persistent and likely permissions or storage.

## Rollback and recovery

If you changed permissions or container settings, revert them if the upload still fails. Restore the previous ownership or configuration to avoid breaking other services. Always keep a backup of your Immich database and uploads before making changes.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If these steps don’t resolve the stall, [Ask for help](/#consult) for a guided diagnosis.
