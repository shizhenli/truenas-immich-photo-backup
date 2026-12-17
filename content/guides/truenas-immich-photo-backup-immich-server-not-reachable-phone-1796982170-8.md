---
title: "Immich Server Not Reachable from Phone: A Controlled LAN Diagnosis"
description: "Phone can't reach your Immich server on TrueNAS even though the web UI works on LAN? Run these controlled checks to isolate the cause and restore mobile access."
seo_title: "Immich Server Not Reachable from Phone: LAN Diagnosis Fix"
seo_description: "Phone can't reach your Immich server on TrueNAS even though the web UI works on LAN? Run these controlled checks to isolate the cause and restore mobile access."
keywords:
  - "immich server not reachable phone"
date: 2026-12-17T09:12:03+08:00
publishDate: 2026-12-17T09:12:03+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

Your phone shows the Immich app failing to connect while the same server loads fine in a browser on your LAN, and you want to confirm the cause before changing anything.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Confirm the phone is on the same network

Check the phone's Wi-Fi settings and note its IP address. Compare the first three octets with your TrueNAS host IP. If they differ, the phone is on a guest network, a mobile hotspot, or a different VLAN, and that alone explains why the app cannot reach the server. Move the phone to the same subnet and retry.

## Test raw reachability, not the app

On the phone, open a browser and enter the Immich URL using the TrueNAS IP and port, for example http://192.168.1.50:2283. If the login page loads, the network path is fine and the problem is app configuration. If it times out, the path is blocked.

## Check the app's server URL

In the Immich app, open the server settings and verify the URL uses the LAN IP, not localhost or a hostname the phone cannot resolve. A hostname that works on the desktop may fail on mobile DNS. Replace it with the numeric IP and save.

## Verify the fix

Force-close the app, reopen it, and confirm the photo library loads and a test upload completes. If it still fails, the **immich server not reachable phone** symptom points to firewall rules or Docker port mapping on the TrueNAS host.

## Rollback note

If a change makes things worse, revert the app's server URL to its previous value and restart the app. Keep a note of the working IP and port before further edits. For guided help, [Ask for help](/#consult).
