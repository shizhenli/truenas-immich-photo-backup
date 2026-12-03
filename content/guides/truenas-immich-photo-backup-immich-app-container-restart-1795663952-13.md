---
title: "Immich App Container Restart Loop on TrueNAS: Diagnose Before You Rebuild"
description: "Stop an Immich container from restarting repeatedly on TrueNAS. Check logs, database health, and storage, then verify recovery and roll back safely."
seo_title: "Fix Immich Container Restart Loop on TrueNAS"
seo_description: "Stop an Immich container from restarting repeatedly on TrueNAS. Check logs, database health, and storage, then verify recovery and roll back safely."
keywords:
  - "immich app container restart"
date: 2026-12-03T09:11:33+08:00
publishDate: 2026-12-03T09:11:33+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your TrueNAS host runs Immich with a phone photo library, and the container keeps restarting while the web UI stays unavailable. Before changing anything, confirm why it exits so you do not rebuild a healthy app over a simple fault.

## Check the exit reason first

Open the Immich app in TrueNAS and inspect its container logs from the last restart. Look for the final lines before exit. A database connection refused message points to PostgreSQL not being ready or reachable. An out-of-memory kill shows as exit code 137. A permission denied error on the upload or library path points to dataset ownership. If the log ends cleanly with no error, check whether the container is being stopped by a health check or resource limit.

## Confirm dependencies and storage

Verify the PostgreSQL container is running and stable. If it restarts too, fix the database first; Immich cannot stay up without it. Check that the dataset backing your photo library has free space and is mounted at the expected path. Confirm the app's environment still points to the correct database host and credentials. If you recently changed a mount, revert that change before retrying.

## Run a controlled restart and verify

Stop the app, start it once, and watch the logs for two minutes without interacting with the UI. A successful start shows migrations complete and the server listening, with no restart. Then open the web UI and confirm the login page loads. From your phone, trigger one photo backup and confirm it appears in the timeline. If the container enters another **immich app container restart** cycle, capture the new log tail before making further changes.

## Roll back if the loop persists

If you changed configuration or upgraded recently, restore the previous app settings or snapshot and retest. Keep the failing logs so the cause is not lost. For a guided review of your specific setup,

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult).
