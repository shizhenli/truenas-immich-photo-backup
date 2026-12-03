---
title: "Immich Container Restart Loop After a Failed Database Migration"
description: "Fix an Immich container that restarts repeatedly after a failed database migration on TrueNAS. Check logs, verify the database, and restore the web UI."
seo_title: "Immich Database Migration Failed: Stop the Container Restart Loop"
seo_description: "Fix an Immich container that restarts repeatedly after a failed database migration on TrueNAS. Check logs, verify the database, and restore the web UI."
keywords:
  - "immich database migration failed"
date: 2026-11-28T22:25:08+08:00
lastmod: 2026-11-29T21:24:04+08:00
publishDate: 2026-11-28T22:25:08+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your Immich app container keeps restarting after a database migration failed, and the web UI is unreachable. The safe path is to preserve the database and photo files, identify the exact Immich version, and restore with the matching backup procedure — not to edit migration bookkeeping directly.

## Stop the restart loop and preserve the data

Record the exact Immich image tag and database image tag first. Stop the app container, but leave the Postgres data volume and the photo/upload volume in place. Copy the database volume or dump and the upload folder to separate backup storage before changing any configuration.

Do not run `UPDATE`, `DELETE`, or `INSERT` against `pg_migration`, `kysely_migrations`, or any other migration table. Current Immich releases use Kysely's migration table; older releases and third-party builds may differ. Editing migration state can make the schema look complete when tables are still missing, and it can destroy the evidence needed for a compatible restore.

## Read the failure from the logs

Open the TrueNAS shell and inspect the server log:

```bash
sudo docker logs --tail 200 immich_server
```

Look for the migration name, PostgreSQL error, and the Immich version in the same startup block. A message about a missing relation, a failed migration, or a container exit before the API starts is evidence of a schema mismatch, not a reason to force the migration table clean. Compare the app image tag with the database version and the release notes for that Immich version.

## Restore a compatible backup

Use Immich's documented backup-and-restore flow: stop the stack, restore the database dump and the upload/photo directory from the same backup set, and start the matching Immich version. The database and uploads are a pair; restoring only one can leave the library inconsistent. If you do not have a compatible backup, keep the current database and uploads untouched while you obtain the matching image or upstream guidance.

## Verification test

Start the stack with the matching image tags and follow the startup logs until migrations finish. Run:

```bash
curl -I http://localhost:2283/api/server/ping
```

A `200 OK` response, a reachable web UI, a library that lists photos, and no further migration errors in the log are the minimum verification. Check that a known photo thumbnail opens as well; an API-only check does not prove the upload volume is intact.

## Rollback note

Keep the old container image tag and the pre-change database/upload backup until the new stack has been stable through a restart. If the update worsens, stop the stack, restore the database and uploads from the same backup set, and return to the previous image tag. Do not delete the only database copy.

Official references: [Immich backup and restore](https://docs.immich.app/administration/backup-and-restore/) and [current migration repository](https://github.com/immich-app/immich/blob/main/server/src/repositories/database.repository.ts).

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult) with the exact image tags, migration log lines, and backup locations.
