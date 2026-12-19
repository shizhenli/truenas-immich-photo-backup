---
title: "Immich Upload Denied on TrueNAS: Fix Dataset Permissions"
description: "Trace Immich upload denials on TrueNAS to dataset ownership, ACLs, and container UID mapping, then repair and verify with a controlled test upload."
seo_title: "Immich TrueNAS Permission Denied: Dataset Ownership Fix"
seo_description: "Trace Immich upload denials on TrueNAS to dataset ownership, ACLs, and container UID mapping, then repair and verify with a controlled test upload."
keywords:
  - "immich truenas permission denied"
date: "2026-11-14T19:50:04+08:00"
publishDate: "2026-11-14T19:50:04+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

An **immich truenas permission denied** error during upload means the container user cannot write to the dataset behind the upload folder. The most common root cause is an ownership or ACL mismatch: the dataset is owned by a TrueNAS user or group, while the Immich container runs as a different UID with no write entry on the path. The second most common cause is a mount path pointing at a parent dataset whose permissions were never inherited by the child folder.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Mobile app shows "permission denied" or upload fails instantly | Container UID lacks write on the upload dataset | `ls -ln` on the upload path and compare to the container user |
| Web UI upload fails but existing photos still display | Read works, write is blocked by ACL or read-only mount | Check the app's storage mount is not set to read-only |
| Uploads work for one user, fail for another | Per-user ACL entries or a group the container user is not in | Inspect `getfacl` output for named user entries |
| Error appears only after a dataset or pool change | Child dataset created without inheriting parent permissions | Compare ACLs on parent and child datasets |
| Container restarts and then uploads fail | Mount path changed or dataset remounted with different options | Review the app config and `docker`/`k3s` mount definitions |

## Reproduce the failure before changing anything

Confirm the failure is a write permission problem and not a network or client issue. Open the Immich web UI, attempt a single small upload, and note the exact message and timestamp. Then check the server logs for the matching entry.

On TrueNAS SCALE, app logs are available from the Apps screen or from the shell. For a Docker-based install, use:

```bash
# Find the Immich server container
docker ps --format '{{.Names}}' | grep -i immich

# Follow server logs while you retry an upload
docker logs -f --tail 100 immich_server
```

For a Kubernetes-based app on SCALE, the app logs are under the app's pod. Use the Apps UI log viewer, or from the shell:

```bash
k3s kubectl get pods -A | grep -i immich
k3s kubectl logs -n ix-immich <pod-name> --tail 100
```

Look for messages containing `EACCES`, `permission denied`, `EROFS`, or a path under `/usr/src/app/upload`. The path in the error tells you which dataset the container is actually writing to, which may differ from what you assumed.

Next, inspect the dataset from the TrueNAS shell. Replace the path with your actual upload dataset:

```bash
# Show numeric ownership and permissions
ls -ln /mnt/tank/immich/upload

# Show ACL entries if ACLs are enabled
getfacl /mnt/tank/immich/upload

# Confirm the mount is not read-only
mount | grep immich
```

Compare the owner UID and group GID on the dataset with the UID the Immich container runs as. If the dataset is owned by UID 1000 and the container runs as UID 1000 but the ACL grants write only to a named user, the container still cannot write. Numeric ownership alone is not enough when ACLs are active.

## Identify the container user and the real mount path

Immich containers typically run as a non-root user. Confirm the UID and GID from inside the running container:

```bash
docker exec -it immich_server id
```

For a Kubernetes app, exec into the pod:

```bash
k3s kubectl exec -n ix-immich <pod-name> -- id
```

The output shows the UID and GID the server process uses. That identity must have write access to the upload dataset and to any subfolders Immich creates, such as `thumbs`, `encoded-video`, and `library`.

Also confirm the mount path. In the TrueNAS app configuration, the host path mapped into the container is usually `/mnt/<pool>/<dataset>`. Inside the container it appears as `/usr/src/app/upload`. If the host path points to a parent dataset, Immich may create subfolders that inherit different permissions. A mismatch between the configured host path and the path in the error log is a frequent cause of denials that appear only after a configuration change.

If the error log shows a path you did not configure, the app is writing somewhere unexpected. Review the storage section of the app configuration and confirm every mount. For related path problems, see [Immich Storage Path Permission: Diagnosing Upload Denied by Dataset Permissions](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/).

## Safe repair steps

Back up the dataset ACL and ownership before changing anything. Record the current state so you can restore it:

```bash
# Save current ownership and ACL
getfacl -R /mnt/tank/immich/upload > /root/immich-acl-backup.txt
ls -lnR /mnt/tank/immich/upload > /root/immich-owner-backup.txt
```

If you use TrueNAS snapshots, take a snapshot of the dataset now. A snapshot is the fastest rollback if a permission change has side effects.

Apply the smallest change that grants the container user write access. Two common approaches:

1. **Match ownership to the container user.** Set the dataset owner to the UID and GID reported by `id` inside the container, and apply it recursively to the upload folder. This is the simplest fix when the dataset is dedicated to Immich.
2. **Grant an ACL entry.** If the dataset is shared with other services, add an ACL entry granting the container user or group modify access, and set inheritance so new subfolders inherit it.

Example ownership change for a dedicated dataset:

```bash
chown -R 1000:1000 /mnt/tank/immich/upload
```

Replace `1000:1000` with the UID and GID from the container. If ACLs are enabled on the dataset, also confirm the ACL does not override the ownership change. On TrueNAS, the dataset ACL editor is the authoritative place to set permissions when ACLs are active; changing ownership from the shell may not update ACL entries.

After the change, restart the Immich app so the container re-reads the mount. Then retry the upload.

## Verification pass condition

A repair is verified only when all of the following are true:

- A single test upload from the web UI completes and the photo appears in the library.
- The server log shows no `EACCES` or `permission denied` entries for the upload path after the test.
- A new subfolder created by Immich under the upload path is writable by the container user.
- A mobile upload from one device completes and the asset is visible after a page refresh.

If the web UI upload succeeds but mobile uploads still fail, the problem is likely client-side or network-related rather than dataset permissions. See [Immich Mobile Backup Stalls After the First Batch: Fix Background Upload](/guides/truenas-immich-photo-backup-immich-mobile-app-background-upload-1794660732-2/) for that path.

## Rollback procedure

If the permission change causes other services to lose access, restore the saved state:

```bash
# Restore ownership from the saved listing
# Review /root/immich-owner-backup.txt and apply the original UID:GID
chown -R <original-uid>:<original-gid> /mnt/tank/immich/upload

# Restore ACLs if they were changed
setfacl --restore=/root/immich-acl-backup.txt
```

If you took a snapshot, roll back to it from the TrueNAS snapshots screen. Confirm the app restarts cleanly and that existing photos still display before retrying uploads.

## FAQ

### Why does Immich say permission denied when the dataset looks writable?

Because the container user is not the same identity as the TrueNAS user you checked. The dataset may be writable by your admin account but not by the UID the container runs as. Compare `id` inside the container with `ls -ln` on the dataset.

### Do I need to change permissions on the whole pool?

No. Change only the upload dataset and its subfolders. Broad recursive changes on a pool can break other apps and shares. Keep the change scoped to the Immich upload path.

### Uploads fail only after I created a new dataset. Why?

New datasets do not always inherit the parent ACL. Check `getfacl` on both the parent and the child, and set inheritance on the child so new subfolders receive the correct entries.

### The web UI uploads fine but the phone fails. Is this still a permission issue?

The dataset permission is likely correct. Mobile failures usually involve network reachability or background upload behavior. Check [Immich Server Not Reachable from Phone: Fix LAN Access When Web UI Works](/guides/truenas-immich-photo-backup-immich-server-not-reachable-phone-1794652361-3/) before changing permissions again.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

For environments with multiple apps, shares, or ACL layers, the [diagnostic kit](/diagnostic-kit/) provides a structured way to capture ownership, ACL, and mount state before making changes. If you need help interpreting the output, you can [request a consultation](/#consult).
