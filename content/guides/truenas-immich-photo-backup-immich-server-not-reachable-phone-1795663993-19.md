---
title: "Phone Can't Reach Immich on TrueNAS: When the Web UI Works but the App Doesn't"
description: "Your phone can't reach Immich even though the web UI works on LAN. Follow these checks to diagnose the immich server not reachable phone issue and restore mobile access."
seo_title: "Immich Server Not Reachable Phone: Fix Mobile Access on TrueNAS"
seo_description: "Your phone can't reach Immich even though the web UI works on LAN. Follow these checks to diagnose the immich server not reachable phone issue and restore mobile access."
keywords:
  - "immich server not reachable phone"
date: 2026-12-05T11:11:07+08:00
publishDate: 2026-12-05T11:11:07+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You're running Immich on TrueNAS, the web UI loads fine on your LAN, but the mobile app says the server is unreachable. This points to a network path or app configuration issue, not a broken Immich install.

## Check the Server Address in the App

Open the Immich app on your phone and look at the server URL. It must match the TrueNAS host's LAN IP and Immich port exactly, for example `http://192.168.1.50:2283`. If it uses `localhost` or `127.0.0.1`, the phone is trying to reach itself. Correct the address and save.

## Confirm Phone and TrueNAS Are on the Same Subnet

On the phone, check the Wi-Fi settings and note the IP address. Compare its first three octets with the TrueNAS IP. If they differ, the phone is on a guest network or a different VLAN. Move the phone to the same LAN as the TrueNAS host.

## Test Direct Reachability

On the phone, open a browser and enter the same Immich URL. If the page loads, the network path is fine and the app settings need attention. If it times out, the phone cannot route to the server. In that case, check the TrueNAS firewall or router isolation settings that may block client-to-server traffic.

## Verify the Fix

After correcting the address or network, force-close the Immich app, reopen it, and sign in. The app should connect and begin syncing. If it still fails, the **immich server not reachable phone** symptom may stem from a port mismatch or a blocked port. Roll back any recent network changes on the TrueNAS host or router, then retest.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If these steps don't resolve it, [ask for help](/#consult) with your network details.
