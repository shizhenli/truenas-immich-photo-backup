---
title: "Immich App Container Restart Loop on TrueNAS: Diagnose Before It Repeats"
description: "Stop an Immich container from restarting repeatedly on TrueNAS. Check logs, storage, and memory, then verify recovery and roll back safely."
seo_title: "Fix Immich App Container Restart Loop on TrueNAS"
seo_description: "Stop an Immich container from restarting repeatedly on TrueNAS. Check logs, storage, and memory, then verify recovery and roll back safely."
keywords:
  - "immich app container restart"
date: 2026-12-14T11:11:25+08:00
publishDate: 2026-12-14T11:11:25+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your TrueNAS host runs Immich for a phone photo library, and the web UI has gone dark because the container keeps cycling.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Confirm the restart pattern

Open the TrueNAS Apps screen and watch the Immich container state for two minutes. If it flips between running and stopped, note the interval. A short, regular cycle points to a startup crash; a longer cycle often means a health check or resource limit. Do not change settings yet.

## Read the last exit reason

Open the container logs and scroll to the final lines before each restart. Look for a database connection refused message, an out-of-memory kill, or a permission denied error on the upload or config path. Interpret exactly: connection refused means PostgreSQL is not ready or reachable; an OOM kill means the container hit its memory limit; permission denied means the dataset mount is not writable by the Immich user. Each has a different fix, so record which one appears.

## Check storage and dependencies

Confirm the photo dataset has free space and that the database service is running. If the pool is full, free space before restarting. If PostgreSQL is stopped, start it and wait for it to report healthy.

## Verification test

Restart the Immich app once from the Apps screen. Wait five minutes without touching it. Success means the container stays running, the web UI loads, and a test photo uploads from the phone. If it restarts again, stop and capture fresh logs rather than restarting repeatedly.

## Rollback and recovery

If the loop began after an update, roll back to the previous app version and confirm the UI returns. Keep the database snapshot you took before changes so you can restore it if the rollback fails. For a controlled diagnosis of this **immich app container restart**, [Ask for help](/#consult).
