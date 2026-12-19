---
title: "Immich App Container Restart Loop on TrueNAS: Diagnose Before It Recovers"
description: "Stop the Immich container restart loop on TrueNAS by checking logs, memory limits, and storage health, then verify with a controlled restart."
seo_title: "Immich App Container Restart Loop on TrueNAS: Diagnose Before It Recovers"
seo_description: "Stop the Immich container restart loop on TrueNAS by checking logs, memory limits, and storage health, then verify with a controlled restart."
keywords:
  - "immich app container restart"
date: 2026-12-19T09:12:13+08:00
publishDate: 2026-12-19T09:12:13+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your TrueNAS host runs Immich for a phone photo library, but the web UI keeps dropping because the container restarts before you can diagnose it.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Confirm the restart pattern

Open the TrueNAS shell and run `sudo docker ps -a --filter name=immich`. Look at the STATUS column: if it shows "Restarting" with an increasing count, the container is looping. A status of "Up" with a recent start time means it crashed once and recovered. Note the exact count, then run `sudo docker logs --tail 100 immich_server` (adjust the name to your container). Read the last lines before the restart. An "out of memory" or "Killed" message points to memory pressure; a database connection error points to PostgreSQL not being ready.

## Check the two common causes

First, verify available memory with `free -h`. If the available column is near zero, Immich is being killed by the kernel. Stop other services or add RAM before retrying. Second, confirm the storage pool is healthy: `zpool status`. A DEGRADED pool can cause slow I/O and timeouts that trigger the **immich app container restart** loop. If either check fails, fix that resource first; restarting Immich alone will not help.

## Verification test

After correcting the cause, stop the container with `sudo docker stop immich_server`, wait ten seconds, then start it with `sudo docker start immich_server`. Watch `sudo docker ps` for two minutes. A stable "Up" status with no restart count increase means the loop is resolved. Open the web UI and load the photo timeline to confirm.

## Rollback note

If the loop began after an update, restore the previous container image tag and redeploy. Keep the database volume untouched so your library remains intact. If the container still loops after these checks, [Ask for help](/#consult) with the log excerpt and `free -h` output.
