---
title: "Immich Upload Stuck on the First Batch: A TrueNAS Mobile Backup Check"
description: "Phone backup starts but stops after the first batch on TrueNAS Immich? Work through these checks to confirm whether the stall is network, storage, or the mobile job itself."
seo_title: "Immich Upload Stuck on the First Batch: A TrueNAS Mobile Backup Check"
seo_description: "Phone backup starts but stops after the first batch on TrueNAS Immich? Work through these checks to confirm whether the stall is network, storage, or the mobile job itself."
keywords:
  - "immich upload stuck"
date: 2026-12-05T09:11:34+08:00
publishDate: 2026-12-05T09:11:34+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone says the backup started, then the first batch of photos lands and everything stops, which is the classic **immich upload stuck** pattern on a TrueNAS host.

## Confirm the Stall Is Real

Open Immich on the phone and note the count shown for the current backup. Wait five minutes without touching the phone. If the count does not move, the job is stalled, not merely slow. Then open the TrueNAS web UI and check the Immich app logs. A healthy batch shows repeated upload entries; a stall shows the last entry ending without a follow-up.

## Check the Three Common Causes

First, storage. In TrueNAS, open the dataset used by Immich and confirm free space and that the pool is not in a degraded state. A full or read-only dataset stops new writes immediately after the current batch.

Second, network. Put the phone on the same LAN as the TrueNAS host and disable any VPN on the phone. Reopen Immich and watch whether the count advances past the previous number. If it does, the stall was connectivity, not the server.

Third, the mobile job. In the Immich app, stop the backup, clear the pending queue, and start it again. Watch the first batch complete and confirm the count continues into a second batch.

## Verification Test

Add one new photo to the phone gallery, then run backup again. Success means that photo uploads and the counter moves beyond the old stopping point. If it stops at the same count, the problem is server-side.

## Rollback Note

If you changed dataset permissions or app settings while testing, revert them before retrying so you do not stack a second fault on top of the first.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the stall persists after these checks, [ask for help](/#consult) with your logs and dataset details.
