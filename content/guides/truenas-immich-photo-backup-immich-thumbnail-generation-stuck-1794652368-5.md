---
title: "Immich Thumbnail Generation Stuck: Clear the Queue on TrueNAS"
description: "Diagnose why Immich thumbnail jobs stall on TrueNAS, clear the stuck queue safely, and verify new photos generate thumbnails again."
seo_title: "Immich Thumbnail Generation Stuck on TrueNAS: Queue Recovery"
seo_description: "Diagnose why Immich thumbnail jobs stall on TrueNAS, clear the stuck queue safely, and verify new photos generate thumbnails again."
keywords:
  - "immich thumbnail generation stuck"
date: "2026-11-15T19:09:20+08:00"
publishDate: "2026-11-15T19:09:20+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

When **immich thumbnail generation stuck** shows up on TrueNAS, the job queue usually reports active work that never finishes, and newly imported photos show grey placeholders or no preview at all. The most common root cause is a worker that cannot read the original file or cannot write to the thumbnail directory, so the job retries or hangs instead of failing cleanly.

## Quick triage: which layer is actually stuck

Start by deciding whether the problem is the queue, the storage, or the container itself. Each signal points to a different first check.

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Job count stays flat, no progress for 30+ minutes | Worker crashed or queue paused | `docker logs immich_server` for worker errors |
| Thumbnails missing only for new uploads | Thumbnail path unwritable or full | `df -h` and ownership on the thumbs directory |
| Jobs fail then immediately requeue | Unreadable source file or bad mount | Confirm the upload path is mounted inside the container |
| Web UI loads but previews spin forever | Reverse proxy or API timeout | Test the API directly on the LAN IP and port |
| Container restarts during thumbnail work | Memory limit too low for large files | Check `docker inspect` memory limits and host RAM |

## Confirm the symptom before changing anything

Open the Immich web UI, go to **Administration > Jobs**, and look at the thumbnail job row. Note the active and waiting counts, then wait two minutes and check again. A count that does not move at all is different from a count that slowly climbs — the first suggests a dead worker, the second suggests a throughput problem.

Next, confirm the container is healthy and find where it stores data:

```bash
docker ps --filter name=immich
docker logs --tail 200 immich_server | grep -i -E "thumb|error|warn"
docker logs --tail 200 immich_machine_learning | grep -i -E "error|warn"
```

On TrueNAS SCALE, the app stack usually lives under `/mnt/<pool>/ix-applications` or a custom app dataset. Locate the upload and thumbnail paths from the compose file or the app's environment:

```bash
docker inspect immich_server --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'
```

Then check free space and ownership on the thumbnail directory. A full pool or a directory owned by the wrong UID will stall generation without an obvious UI error:

```bash
df -h /mnt/<pool>/immich/upload
ls -ld /mnt/<pool>/immich/upload/thumbs
```

If the thumbnail directory is missing entirely, Immich will keep retrying. Create it with the same owner as the upload directory before restarting anything.

## Reproduce the stall on a single file

Pick one recently uploaded photo that has no thumbnail and note its asset ID from the web UI URL. Then check whether the server can read the original file inside the container:

```bash
docker exec -it immich_server ls -l /usr/src/app/upload/library/<user-id>/<asset-path>
```

If that path is empty or permission denied, the problem is the mount or dataset permissions, not the thumbnail worker. If the file is readable, the worker is the suspect. Restart only the server container first, then watch the job count:

```bash
docker restart immich_server
docker logs -f --tail 50 immich_server
```

A restart that clears the queue and then stalls again on the same asset points to a specific corrupt or unsupported file. A restart that does nothing at all points to a paused queue or a database lock.

## Safe repair steps

Work through these in order and stop as soon as the queue moves.

1. **Resume or clear the queue.** In **Administration > Jobs**, use the pause/resume control on the thumbnail job. If jobs are stuck in active state, use the clear or reset option for that job type, then re-run it.
2. **Fix ownership and space.** Match the thumbnail directory owner to the upload directory owner, and free space if the pool is above 90% used.
3. **Raise the memory limit.** Large RAW or HEIC files can exhaust a small container limit. Increase the server memory limit in the app configuration and restart the stack.
4. **Restart the stack, not just one container.** Stop the app in TrueNAS, confirm all Immich containers are gone, then start it again.
5. **Re-run thumbnail generation** from **Administration > Jobs** and watch the active count for at least five minutes.

If the container keeps restarting during this work, follow the steps in [Immich App Container Restart Loop on TrueNAS: Diagnose and Recover](/guides/truenas-immich-photo-backup-immich-app-container-restart-1794660737-3/) before continuing. If the failure surfaces as a failed backup job rather than a stalled queue, see [Immich Backup Job Failed: Thumbnail Generation Stuck on TrueNAS](/guides/truenas-immich-photo-backup-immich-backup-job-failed-1794652372-6/).

## Verification pass condition

You are done when all three of these are true:

- The thumbnail job's active count returns to zero and stays there for ten minutes.
- A newly uploaded test photo shows a thumbnail in the web UI within two minutes.
- `docker logs immich_server` shows no repeating thumbnail errors after the queue clears.

If the queue clears but new uploads still lack thumbnails, the problem is upstream of the worker. Check the upload path and client behavior with [Immich Upload Stuck at the First Batch: A Step-by-Step Fix](/guides/truenas-immich-photo-backup-immich-upload-stuck-1794652353-2/).

## Backup and rollback before you change storage

Before editing permissions, paths, or compose settings, take a snapshot of the Immich dataset from the TrueNAS **Datasets** screen. If you are changing the database or upload paths, stop the app first so the snapshot is consistent. To roll back, stop the app, revert the dataset to the snapshot, restore the previous compose or app configuration, and start the app again. Keep the snapshot until thumbnails regenerate and a test upload succeeds.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## FAQ

### Why do thumbnails stay stuck only for videos?

Video thumbnails depend on ffmpeg inside the server container and on enough CPU and memory to decode the file. A container memory limit that is fine for photos can stall on video. Check the server logs for ffmpeg errors and raise the memory limit before assuming the file is corrupt.

### Can I delete the thumbnail directory and let Immich rebuild it?

Yes, but stop the app first, move the directory aside rather than deleting it, and restart. Immich will regenerate thumbnails from the originals. Keep the moved copy until regeneration completes so you can restore it if the rebuild stalls.

### Why does the queue clear but new photos still have no preview?

That usually means the worker is healthy but the upload path is not writable or the mobile client is not finishing the upload. Confirm the file exists on disk inside the container, then check the client side with [Immich Mobile Backup Stops After First Batch: Diagnose the Stall](/guides/truenas-immich-photo-backup-immich-mobile-backup-not-working-1794652349-1/).

### Is a reverse proxy timeout causing the stuck appearance?

The queue can look stuck in the UI if the API request times out behind a proxy. Test the Immich API directly on the LAN IP and port. If it responds there but not through the proxy, fix the proxy timeout rather than the worker.

If the queue, storage, and container all check out and the stall persists, the [diagnostic kit](/diagnostic-kit/) covers deeper log collection for complex TrueNAS setups. For hands-on help with a stubborn environment, you can [request a consultation](/#consult).
