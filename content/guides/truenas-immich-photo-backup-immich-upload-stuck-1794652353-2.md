---
title: "Immich Upload Stuck on the First Batch: TrueNAS Triage and Repair"
description: "Find why Immich uploads stall after the first batch on TrueNAS, check logs and permissions, apply a safe fix, and verify with a read-back test."
seo_title: "Immich Upload Stuck on TrueNAS: Diagnose the First-Batch Stall"
seo_description: "Find why Immich uploads stall after the first batch on TrueNAS, check logs and permissions, apply a safe fix, and verify with a read-back test."
keywords:
  - "immich upload stuck"
date: "2026-11-14T19:50:04+08:00"
publishDate: "2026-11-14T19:50:04+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

When **immich upload stuck** happens right after the first batch, the phone usually has already handed off the files and the server has stopped acknowledging them. The most common root cause is not the phone at all: it is a stalled server-side job (thumbnail generation or metadata extraction) or a dataset permission problem that makes the upload endpoint reject or hang on new assets. Treat it as a server-side queue problem first, and only then look at the mobile client.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| First batch completes, then progress bar freezes at 0% or "Pending" | Server job queue blocked by thumbnail or metadata worker | `docker logs immich_server` and the job status in the web UI |
| Uploads fail with "denied" or 403 in the app | Dataset or mount permissions on the upload folder | `ls -ln` on the library path and the container user ID |
| App shows "uploading" but no files appear in the library | Mobile background upload killed by the OS | Battery optimization and background refresh settings |
| Server responds on the web UI but the phone cannot reach it | LAN access, DNS, or reverse proxy path issue | Test the server URL from the phone browser |
| Server container keeps restarting during upload | Database migration or volume mount failure | `docker ps -a` and the container restart count |

## Reproduce the stall and read the server logs

Before changing anything, confirm the stall is reproducible and capture evidence. On TrueNAS SCALE, open a shell and check the running containers:

```bash
docker ps -a --format 'table {{.Names}}\t{{.Status}}\t{{.RestartCount}}'
```

If `immich_server` shows a rising restart count, stop here and work through the restart-loop path instead of chasing uploads. If it is running, tail the server log while you trigger a small upload from the phone:

```bash
docker logs -f --tail 200 immich_server
```

Watch for repeated `thumbnail` or `metadata` job entries, `EACCES` or `permission denied` lines, and any `queue` warnings. A healthy upload produces a short burst of asset-created lines and then job completions. A stall typically shows the asset created but the follow-up job never finishing.

Next, confirm the upload path and ownership. The library path is set in your compose file or app configuration; check the actual directory:

```bash
ls -ln /mnt/tank/immich/library | head
id immich
```

Compare the numeric owner and group on the directory with the user the container runs as. A mismatch here is the second most common cause of a first-batch stall, because the first files may land in a subfolder that already has correct ownership while new subfolders do not.

Finally, check the job queue in the Immich web UI under Administration, then Jobs. Look at the Thumbnail and Metadata queues. If pending counts keep climbing while completed counts stay flat, the worker is blocked, not the phone.

## Safe repair steps

Work from least invasive to most invasive, and stop as soon as the queue drains.

1. **Clear the blocked queue.** In Administration, then Jobs, pause the Thumbnail and Metadata queues, wait for active jobs to finish or time out, then resume them. This clears a wedged worker without touching data.
2. **Fix ownership on the library path.** Set the directory owner to match the container user, then re-run the upload from the phone:

```bash
chown -R 1000:1000 /mnt/tank/immich/library
```

Adjust the IDs to match your compose file. Do not use `chmod 777` as a shortcut; it hides the real problem and weakens the share.
3. **Restart only the affected service.** Restart `immich_server` and `immich_machine_learning` if thumbnails are the blocker. Avoid restarting the database container unless you have confirmed it is unhealthy.
4. **Re-test with a small batch.** Upload five to ten photos from the phone, not the whole library. A small batch isolates the stall from a large-queue backlog.

### Verification pass condition

The repair is complete only when all of these are true: the phone shows the batch as completed, the new assets appear in the web UI with thumbnails rendered, the Thumbnail and Metadata queues show zero pending jobs for two consecutive checks, and `docker logs immich_server` shows no new permission or queue errors during the test upload. If any one of these fails, do not declare the fix; return to the triage table.

### Backup and rollback

Before changing ownership or restarting services, snapshot the dataset:

```bash
zfs snapshot tank/immich@pre-upload-fix
```

If the repair makes things worse, roll back with `zfs rollback tank/immich@pre-upload-fix`. Keep the snapshot until you have completed at least one full successful upload cycle. For the mobile side, export the app's current settings or note the server URL and backup settings so you can restore them if a client reset is needed.

## When the stall is on the phone, not the server

If the server logs show no new asset lines at all when you trigger an upload, the phone never sent the files. Check battery optimization, background app refresh, and whether the app has storage permission. The behavior often looks identical to a server stall, so confirm which side is silent before changing server settings. The guide on [Immich mobile backup stalls after the first batch](/guides/truenas-immich-photo-backup-immich-mobile-app-background-upload-1794660732-2/) covers the client-side settings in detail, and [Immich mobile backup stops after first batch](/guides/truenas-immich-photo-backup-immich-mobile-backup-not-working-1794652349-1/) walks through the diagnostic sequence.

If the server is reachable in the web UI but the phone cannot connect at all, that is a separate network problem; see [Immich server not reachable from phone](/guides/truenas-immich-photo-backup-immich-server-not-reachable-phone-1794652361-3/).

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## FAQ

### Why does Immich upload the first batch and then stop?

The first batch often succeeds because the phone and server are both healthy at that moment. The stall appears when the server's background workers fall behind or hit a permission error on newly created subfolders. Check the job queues and server logs before touching the phone.

### Is the stall caused by the phone or the TrueNAS server?

Check the server log while triggering an upload. If new asset lines appear, the phone sent the files and the server is stalling. If nothing appears, the phone never sent them and the client settings are the place to look.

### Can I fix it by restarting the Immich container?

A restart clears a wedged worker in many cases, but it does not fix an ownership mismatch. If the stall returns after a restart, check `ls -ln` on the library path and compare it with the container user ID.

### Will clearing the job queue delete my photos?

No. Pausing and resuming the Thumbnail and Metadata queues only affects background processing. Your original assets remain in the library path. Take a ZFS snapshot first if you want a rollback point.

## Escalation for complex environments

If you have multiple datasets, a reverse proxy, or a remote access layer, the stall may sit between layers rather than in Immich itself. The [diagnostic kit](/diagnostic-kit/) is built for that kind of environment and helps you capture the right evidence before changing configuration. If you would rather have the setup reviewed directly, you can [book a consultation](/#consult) and bring the logs and snapshot names with you.
