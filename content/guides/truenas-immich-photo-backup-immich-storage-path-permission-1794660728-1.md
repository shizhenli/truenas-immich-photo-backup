---
title: "Immich Storage Path Permission: Fix Upload Denied on TrueNAS"
description: "Trace Immich storage path permission errors on TrueNAS: map the container path to the dataset, read the logs, repair ownership safely, and verify uploads."
seo_title: "Immich Storage Path Permission Denied: TrueNAS Upload Fix"
seo_description: "Trace Immich storage path permission errors on TrueNAS: map the container path to the dataset, read the logs, repair ownership safely, and verify uploads."
keywords:
  - "immich storage path permission"
date: "2026-11-15T19:09:20+08:00"
publishDate: "2026-11-15T19:09:20+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Uploads fail with a permission error even though the Immich web UI loads and the dataset looks writable in the shell. In most cases the cause is a mismatch between the **immich storage path permission** the container expects and the ownership or mode of the dataset actually mounted there. The path inside the container is not the path you see in the TrueNAS file browser, and that gap is where the denial originates.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Upload fails immediately, log shows `EACCES` or `permission denied` on `/usr/src/app/upload` | Container user UID/GID does not own the dataset | `ls -ln` on the host dataset mount point |
| Web UI works, mobile upload fails, no error in the app log | Storage path points at a directory the container cannot traverse | `docker exec` into the container and `ls` the path |
| Uploads work, then fail after a TrueNAS update or app reinstall | App config reset the user or the mount source changed | Compare current app config against your notes |
| Files appear with wrong owner or mode after upload | ACL on the dataset is overriding POSIX mode | `getfacl` on the dataset root |
| Error mentions `ENOSPC` or read-only filesystem | Not permissions; dataset full or snapshot-locked | `zfs list` and `zfs get readonly` |

## Map the container path to the real dataset

Immich runs as a container. The path it writes to, typically `/usr/src/app/upload`, is a bind mount. The permission check happens against the host dataset behind that mount, using the UID and GID the container process runs as. Confirm both sides before changing anything.

On the TrueNAS host, list the app's mount configuration. The exact location depends on your TrueNAS version; on SCALE it is under the app's settings in the UI, and the rendered compose file lives under the app's directory on the apps pool.

```bash
# Find the app directory and inspect the rendered compose file
ls /mnt/<pool>/ix-applications/releases/immich/
cat /mnt/<pool>/ix-applications/releases/immich/volumes/ix_volumes/*/docker-compose.yaml 2>/dev/null

# Or, if the app is running, inspect the live mount
 docker inspect immich-server --format '{{json .Mounts}}' | python3 -m json.tool
```

Look for the `Source` (host path) and `Destination` (container path) pair. The `Source` is the dataset you must fix. Then check ownership on that host path:

```bash
ls -ln /mnt/<pool>/<dataset>/upload
```

The numeric UID and GID in the output must match the user the container runs as. Immich images commonly run as UID 1000 or a dedicated app user; check the compose file for `user:` or the image's default. If the directory is owned by `root:root` with mode `755`, a non-root container user cannot create files there.

## Read the logs before touching permissions

The error message tells you which path failed and as which user. Pull the server log:

```bash
docker logs immich-server --tail 200 2>&1 | grep -i -E 'EACCES|permission|denied|upload'
```

On TrueNAS SCALE, the same output is available in the app's log viewer in the UI. Look for the full path in the error, not just the word "denied." A denial on `/usr/src/app/upload/thumbs` points at a subdirectory with different ownership than the parent, which is common after a partial restore.

If the log is clean but uploads still fail, the request may be rejected before it reaches the filesystem. Check the reverse proxy or the app's own request log for a 403. A 403 from the proxy is a different problem from a filesystem `EACCES`.

## Check ACLs, not just mode bits

TrueNAS datasets often carry ACLs. A POSIX mode of `770` can still deny a user if an ACL entry restricts them. Inspect the ACL on the dataset root and the upload subdirectory:

```bash
getfacl -p /mnt/<pool>/<dataset>/upload
```

If the ACL grants access only to a specific group and the container user is not in it, either add the container user to that group or simplify the ACL. Changing mode bits alone will not override an explicit deny entry.

Also confirm the dataset is not read-only and has free space:

```bash
zfs get readonly,used,available /mnt/<pool>/<dataset>
```

A read-only dataset or a full pool produces errors that look like permission failures in some clients. Rule those out first.

## Safe repair steps

1. Stop the Immich app so no process is writing during the change.
2. Record the current ownership and ACL so you can restore them:

```bash
ls -ln /mnt/<pool>/<dataset>/upload > /root/immich-perm-before.txt
getfacl -p /mnt/<pool>/<dataset>/upload >> /root/immich-perm-before.txt
```

3. Set ownership to the container user. Replace `1000:1000` with the UID/GID from your compose file:

```bash
chown -R 1000:1000 /mnt/<pool>/<dataset>/upload
```

4. If the dataset uses ACLs, either grant the container user access through the TrueNAS ACL editor or remove the restrictive entries. Do not mix a broad `chmod 777` with an existing ACL; that hides the real problem and weakens the dataset.

5. Start the app and watch the log during a test upload.

## Verification pass condition

The repair is complete when all of these hold:

- A test photo uploaded from the web UI appears in the library and the file exists on the host dataset with the expected owner.
- `docker logs immich-server` shows no `EACCES` or `permission denied` lines during the upload.
- A mobile upload succeeds and the asset is readable back in the app.
- `ls -ln` on the upload directory shows the container UID/GID, and `getfacl` shows no deny entry for that user.

If the web upload works but the mobile upload still fails, the problem is likely client-side or network-related rather than filesystem permissions. See [Immich mobile backup stalls after the first batch](/guides/truenas-immich-photo-backup-immich-mobile-app-background-upload-1794660732-2/) for that path.

## Rollback if the change makes things worse

If the app fails to start or uploads break after the ownership change, restore the recorded state:

```bash
chown -R $(stat -c '%u:%g' /root/immich-perm-before.txt 2>/dev/null || echo root:root) /mnt/<pool>/<dataset>/upload
```

More reliably, read the saved file and apply the original owner explicitly:

```bash
head -1 /root/immich-perm-before.txt
# then chown -R <uid>:<gid> /mnt/<pool>/<dataset>/upload
```

If you changed ACLs, restore them from the saved `getfacl` output with `setfacl --restore`. Keep a ZFS snapshot of the dataset before any recursive ownership change; a snapshot rollback is faster and safer than reversing a large `chown`.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Related failures worth checking

Permission denials on TrueNAS often appear alongside other Immich faults. If the app is restarting rather than running, the mount may never be established; see [Immich app container restart loop on TrueNAS](/guides/truenas-immich-photo-backup-immich-app-container-restart-1794660737-3/). If the library mounts but shows no assets, the path may be correct while the scan is failing; see [Immich external library not scanning](/guides/truenas-immich-photo-backup-immich-external-library-not-scanning-1794652365-4/). For a broader permission-denied walkthrough, the [TrueNAS dataset permission fix](/guides/truenas-immich-photo-backup-immich-truenas-permission-denied-1794645928-1/) covers the same ground from the dataset side.

If your setup involves multiple datasets, ACL inheritance, or a reverse proxy in front of Immich, the [diagnostic kit](/diagnostic-kit/) collects the logs and mount data needed to narrow it down. For hands-on help with a stubborn environment, you can [request a consultation](/#consult).

## FAQ

### Why does Immich say permission denied when the dataset is writable in the shell?

Because the shell user and the container user are different. Your SSH session may be root or an admin user, while the container process runs as UID 1000 or a dedicated app user. The filesystem checks the container's UID, not yours. Check ownership with `ls -ln` and compare against the `user:` value in the compose file.

### Where is the Immich storage path configured on TrueNAS?

The host path is set in the app's storage configuration, which renders into the compose file under the app's directory on the apps pool. The container path is usually `/usr/src/app/upload`. The permission check applies to the host path behind that mount, so fix ownership there, not inside the container.

### Can I just run chmod 777 on the upload directory?

It will often make uploads work, but it grants write access to every user on the system and can conflict with existing ACLs. Set ownership to the container UID/GID instead, and adjust ACLs through the TrueNAS ACL editor if the dataset uses them. A targeted fix is easier to audit and to roll back.

### Uploads worked before a TrueNAS update. What changed?

App updates and reinstalls can reset the configured user or remap the mount source. Compare the current compose file and mount list against your notes. If the source path changed, the new dataset may have different ownership. Reapply ownership to the current source and confirm the container user matches.
