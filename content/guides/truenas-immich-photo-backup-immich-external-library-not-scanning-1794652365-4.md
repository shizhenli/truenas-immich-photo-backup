---
title: "Immich External Library Not Scanning: Why a Mounted Folder Shows No Assets"
description: "Diagnose why Immich lists an external library but imports no assets: container path mapping, read permissions, scan job state, and safe re-scan verification."
seo_title: "Immich External Library Not Scanning on TrueNAS: Mount Checks"
seo_description: "Diagnose why Immich lists an external library but imports no assets: container path mapping, read permissions, scan job state, and safe re-scan verification."
keywords:
  - "immich external library not scanning"
date: "2026-11-15T19:09:20+08:00"
publishDate: "2026-11-15T19:09:20+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

An external library that is added in Immich but stays empty usually means the path the server process can see is not the path you mounted, or the container user cannot read it. The library row exists, the scan finishes in seconds, and the asset count stays at zero. The fix is almost always a path-mapping or permission correction, not a reinstall.

If you are chasing **immich external library not scanning** on TrueNAS, treat it as a three-layer problem: host dataset, container mount, and Immich library configuration. Each layer can look correct on its own while the chain is broken.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Library added, scan completes instantly, 0 assets | Container path does not exist inside the app | `docker exec` into the container and `ls` the library path |
| Scan runs long, then reports errors or partial import | Read permission denied for the app user | Ownership and mode on the host dataset |
| Some folders import, others do not | Nested mount or subfolder not covered by the mount | Compare mount source with the library import path |
| Assets appear, then disappear after a rescan | Files moved or deleted outside the library root | Check the library's exclusion patterns and recent file moves |
| Library shows offline or missing | Dataset not mounted on the host after a reboot | TrueNAS storage pool and dataset status |
| Scan job stuck in running with no progress | Large tree, slow pool, or a hung job from a prior failure | Job queue in the Immich admin panel and container logs |

## Confirm what the container can actually see

Start inside the container. Immich runs as a specific UID, and that UID is the one that must read your photos. On TrueNAS SCALE with the official app, the container name is usually `immich_server`; confirm with `docker ps` or `sudo docker ps` depending on your setup.

```bash
# List running containers and find the Immich server
sudo docker ps --format '{{.Names}}\t{{.Image}}'

# Open a shell in the server container
sudo docker exec -it immich_server /bin/sh

# Inside the container: does the library path exist and is it readable?
ls -la /mnt/media
id
find /mnt/media -maxdepth 2 -type f | head
```

Three outcomes matter:

- `ls` returns No such file or directory: the mount is wrong. The host path exists, but the container does not have it at that location.
- `ls` works but `find` returns nothing: the mount points at an empty directory, or the photos live in a subfolder you did not include.
- `find` returns files but the Immich scan imports none: permissions or library configuration, covered below.

Compare the container path with the app's volume mapping in the TrueNAS UI under Apps, then the Immich app, then Edit. The host path and the container path are separate fields. A common mistake is mounting `/mnt/tank/photos` to `/photos` in the container but configuring the Immich library with `/mnt/tank/photos`. Inside the container that path does not exist.

## Check host-side ownership and read access

On the host, inspect the dataset that holds the photos.

```bash
# Ownership and mode of the library root
ls -ld /mnt/tank/photos
ls -la /mnt/tank/photos | head -20

# What UID does the container run as?
sudo docker exec immich_server id

# Can that UID traverse and read?
sudo -u '#1000' test -r /mnt/tank/photos && echo readable || echo denied
```

Replace `1000` with the UID reported by `id` inside the container. If the test says denied, the app user cannot read the tree. On TrueNAS, the usual causes are a dataset owned by `root` with mode `700`, or an ACL that grants access to a group the container user is not in.

For ACL-managed datasets, check with `getfacl /mnt/tank/photos`. You need read and execute on every directory in the path, and read on the files. Execute on directories is the one people forget; without it, `ls` on the root may work while traversal into subfolders fails.

If the permission model is unfamiliar, the dataset permission walkthrough in [Immich Storage Path Permission: Diagnosing Upload Denied by Dataset Permissions](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/) covers the same ownership logic from the write side, and the read side follows the same rules.

## Review the library configuration in Immich

In the Immich web UI, go to Administration, then External Libraries. Open the library and check the import paths. Each entry must be a path as the container sees it, not the host path. If your mount maps `/mnt/tank/photos` to `/mnt/media`, the import path is `/mnt/media`, or `/mnt/media/2023` for a subfolder.

Also check:

- Exclusion patterns. A pattern like `**/@eaDir/**` or a broad `*.tmp` is fine, but an accidental `**/*` excludes everything.
- Whether the library is enabled. A disabled library will not scan on schedule.
- The scan schedule. Manual scans work regardless, but scheduled scans need the library enabled and the schedule set.

Trigger a manual scan from the library's menu and watch the job. A scan that ends in under a second with zero assets is a path problem. A scan that runs and logs errors is a permission problem. A scan that never finishes points to a very large tree or a stalled job.

## Read the logs before changing anything

Container logs show the scan result and the exact error.

```bash
sudo docker logs --tail 200 immich_server 2>&1 | grep -i -E 'library|scan|import|error|EACCES'
```

Look for `EACCES` or `Permission denied` on specific paths. That tells you which directory to fix. If the logs show the scan completing with no file entries, the path is empty from the container's point of view and you are back to the mount check.

If the Immich app itself is restarting rather than scanning, stop here and work through [Immich App Container Restart Loop on TrueNAS: Diagnose and Recover](/guides/truenas-immich-photo-backup-immich-app-container-restart-1794660737-3/) first; a restarting server cannot hold a scan job.

## Safe repair sequence

Make one change at a time and re-test after each.

1. Back up the Immich database before touching library settings. In the TrueNAS app, use the app's backup option, or run a `pg_dump` against the database container if you manage it manually. Keep the dump off the pool you are editing.
2. Correct the mount. In the app's Edit screen, set the host path to the dataset that holds the photos and the container path to a short, simple location such as `/mnt/media`. Save and let the app restart.
3. Re-check inside the container with `ls` and `find` as shown above. Do not proceed until files are visible.
4. Fix ownership or ACL on the host so the container UID can read the tree. Prefer granting read access to the app user or its group over opening permissions to everyone.
5. Update the library import path in Immich to match the container path exactly.
6. Run a manual scan and watch the job to completion.

### Verification pass condition

The repair is complete when a manual scan finishes and the library's asset count increases to match the number of supported image and video files you counted on the host, and a second scan immediately afterward reports no new assets. Spot-check a few assets in the Immich UI to confirm thumbnails render and the original file path is correct.

### Rollback

If the scan imports the wrong tree or duplicates assets, disable the library, remove the incorrect import path, and restore the database dump you took in step 1. Re-enable the library only after the path is confirmed inside the container. Removing an external library does not delete the original files on disk, but it does remove the Immich records for them, so the database backup is your safety net.

## FAQ

### Why does the library scan finish instantly with zero assets?

Because the import path does not exist or is empty inside the container. The scanner walks the path, finds nothing, and exits. Run `ls` on that exact path inside the `immich_server` container to confirm.

### Do external library files get copied into Immich storage?

No. Immich indexes them in place and generates thumbnails and metadata, but the originals stay in your dataset. That is why read permission on the source tree is required and why deleting the library does not delete your photos.

### Can I use the host path in the Immich library settings?

Only if that exact path is also mounted into the container at the same location. Otherwise use the container path from your volume mapping. Mixing the two is the most common cause of an empty library.

### The scan runs but only some folders import. What is wrong?

Usually a nested mount or an exclusion pattern. Confirm each subfolder is reachable from the container with `find`, and review the library's exclusion patterns for a rule that matches more than intended.

## When the simple checks are not enough

Large libraries, ACL-heavy datasets, and multi-disk pools with slow scrubs can make scans behave unpredictably even when the configuration is correct. If you have already verified the mount, permissions, and library path and the scan still stalls or errors, the structured checks in the [diagnostic kit](/diagnostic-kit/) are built for that situation. For a hands-on review of your specific TrueNAS and Immich layout, you can [book a consultation](/#consult).

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the external library is fine but phone uploads are the problem, the client-side checks in [Immich Phone Photos Not Backing Up: Client, Permission, Server](/guides/truenas-immich-photo-backup/) cover the other half of the backup path.
