---
title: "Immich Container Restart Loop After a Database Migration Failure"
description: "Immich container keeps restarting after a failed database migration on TrueNAS. Diagnose the loop, read the logs, and recover without losing your photo library."
seo_title: "Fix Immich Database Migration Failed: Container Restart Loop"
seo_description: "Immich container keeps restarting after a failed database migration on TrueNAS. Diagnose the loop, read the logs, and recover without losing your photo library."
keywords:
  - "immich database migration failed"
date: 2026-12-09T11:11:22+08:00
publishDate: 2026-12-09T11:11:22+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your Immich container on TrueNAS keeps restarting after an interrupted upgrade, and the web UI never comes back.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Confirm the restart loop is migration-related

Open the TrueNAS shell and run `sudo docker ps -a --filter name=immich` to see the container status. If it shows `Restarting (1)` or a recent `Exited` code, the app is crashing before it can serve the UI. Next, pull the last 100 log lines with `sudo docker logs --tail 100 immich_server`. Look for a line containing `migration` or `QueryFailedError`. If you see a failed migration name followed by a stack trace, this is an **immich database migration failed** state, not a network or phone problem. Do not keep restarting the app; each loop risks partial writes.

## Check the database and disk

Run `sudo docker logs --tail 50 immich_postgres` and confirm PostgreSQL reports `database system is ready to accept connections`. Then check free space on the dataset holding your database with `df -h /mnt/your-pool`. If usage is above 95 percent, stop the stack and free space before retrying. A full disk is a common cause of a half-applied migration.

## Verification test

Stop the stack with `sudo docker compose down` in your Immich directory, then start only the database with `sudo docker compose up -d database`. Wait 30 seconds and run `sudo docker exec -it immich_postgres psql -U postgres -d immich -c "select * from migrations order by id desc limit 3;"`. If the newest row matches the migration named in the error, the schema is partially applied and you should restore from backup rather than force it.

## Rollback and recovery

Restore the most recent database dump and the matching Immich image tag, then bring the stack up. Keep the failing container logs before deleting anything. If the logs are unclear, [ask for help](/#consult) with the migration name and exit code.
