---
title: "Immich App Container Restart Loop: Diagnose Before You Recreate"
description: "Immich container restarts repeatedly and the web UI is unavailable on TrueNAS? Follow these checks to isolate the crash before recreating the app."
seo_title: "Fix Immich App Container Restart on TrueNAS: Controlled Diagnosis"
seo_description: "Immich container restarts repeatedly and the web UI is unavailable on TrueNAS? Follow these checks to isolate the crash before recreating the app."
keywords:
  - "immich app container restart"
date: 2026-12-09T09:12:17+08:00
publishDate: 2026-12-09T09:12:17+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your TrueNAS host runs Immich for your phone photo library, and now the container keeps restarting while the web UI stays unreachable.

## Confirm the restart pattern

Open the TrueNAS apps screen and watch the Immich container state for two minutes. If it cycles between running and restarting, note the interval. A short, regular loop points to a startup crash; a long interval after minutes of use points to memory or storage pressure.

## Read the container log

Open the Immich container log and scroll to the last lines before each restart. Look for a database connection error, an out-of-memory kill, or a permission-denied message on a mounted path. If the log ends with a database connection refused, the database container is not ready or its dataset is full. If it ends abruptly with no error, suspect the host killing the process for memory.

## Check host resources and mounts

Check free space on the dataset holding Immich uploads and the database. Below roughly ten percent free, stop and free space first. Confirm the upload and database paths still exist and are writable by the app user. Then check host memory; a phone library import can spike usage and trigger an **immich app container restart** loop.

## Verification test

Stop the app, start it once, and leave it alone for ten minutes. Then load the web UI and upload one test photo from the phone. If the container stays up and the photo appears, the loop is resolved.

## Rollback and recovery

If the loop began after an update, roll back to the previous app version or restore the pre-change configuration snapshot. Keep the database dataset untouched until the app stays stable, and take a snapshot before any further change.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the log still shows no clear cause, [ask for help](/#consult) with the last log lines and your free-space figures.
