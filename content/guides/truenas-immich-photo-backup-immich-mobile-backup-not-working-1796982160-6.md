---
title: "Immich Mobile Backup Stalls at First Batch: Check the Job Queue"
description: "Immich mobile backup stops after the first batch on TrueNAS? Check the job queue, confirm the worker is alive, and verify a clean second batch with a rollback note."
seo_title: "Immich Mobile Backup Stalls at First Batch: Queue Fix"
seo_description: "Immich mobile backup stops after the first batch on TrueNAS? Check the job queue, confirm the worker is alive, and verify a clean second batch with a rollback note."
keywords:
  - "immich mobile backup not working"
date: 2026-12-16T09:12:06+08:00
publishDate: 2026-12-16T09:12:06+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone says backup started, then the first batch of photos lands and nothing else moves, which is a classic sign the Immich job queue is not draining. This is a common form of **immich mobile backup not working** on a TrueNAS host, and it is usually a worker or queue issue rather than the phone.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Check the job queue first

Open the Immich web UI as an admin and go to Administration, then Jobs. Look at the queue named for thumbnail or metadata generation, since mobile uploads depend on it. Read the counts: if pending or active keeps climbing while completed stays flat for several minutes, the worker is not processing. If active is stuck at one and pending grows, a single job is wedged. If all counts are zero but the phone still stalls, the upload request never reached the server, so check the phone's server URL and that the phone is on the same LAN as the TrueNAS host.

## Confirm the worker is alive

On the TrueNAS host, check that the Immich containers are running, especially the machine learning and microservices containers. A stopped worker leaves the queue frozen. Restart the Immich stack from the TrueNAS apps screen, then return to Jobs and watch the pending count fall.

## Verification test

Take three new photos on the phone, open Immich, and start a manual backup. Watch the Jobs queue: pending should rise briefly and then drop as completed rises. Confirm all three appear in the web timeline. If they do, the second batch will follow.

## Rollback and recovery

If a restart does not clear the queue, stop the stack, back up the Immich database and upload folder, then restart. Restoring that backup returns you to the last known-good state if a job corrupts the queue. For deeper diagnosis, [Ask for help](/#consult).
