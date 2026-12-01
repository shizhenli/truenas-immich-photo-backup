---
title: "Immich Server Not Reachable from Phone: Fix Mobile Access When LAN Web UI Works"
description: "Phone can't reach Immich even though the web UI works on LAN? Follow these targeted checks to fix the immich server not reachable phone error on TrueNAS."
seo_title: "Immich Server Not Reachable from Phone: Diagnose Mobile Access on TrueNAS"
seo_description: "Phone can't reach Immich even though the web UI works on LAN? Follow these targeted checks to fix the immich server not reachable phone error on TrueNAS."
keywords:
  - "immich server not reachable phone"
date: 2026-12-01T09:11:36+08:00
publishDate: 2026-12-01T09:11:36+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You're running Immich on TrueNAS, the web UI loads fine on your LAN, but your phone says the server is unreachable. Let's walk through the likely culprits one by one.

## Check the phone's network and server URL

First, confirm your phone is on the same Wi-Fi network as the TrueNAS host. Open the Immich app and go to settings to verify the server URL. It should be the TrueNAS LAN IP and port, for example http://192.168.1.50:2283. If it shows a hostname like truenas.local, try the raw IP instead. A wrong URL or a phone on cellular data will cause the **immich server not reachable phone** error even when the web UI works.

## Verify the Immich container is listening on all interfaces

On TrueNAS, open the app's configuration and check the network settings. The Immich server must bind to 0.0.0.0, not 127.0.0.1. If it's bound to localhost, only the host machine can reach it. Also confirm the port mapping is correct: 2283:2283. If you changed anything, redeploy the app.

## Test connectivity from the phone

Open a browser on your phone and navigate to http://[TrueNAS-IP]:2283. If the Immich login page loads, the network path is fine and the issue is app-specific—try clearing the app cache or reinstalling. If the page times out, the problem is network or firewall. Check that TrueNAS firewall rules allow port 2283 from your LAN subnet.

## Rollback and recovery

If you recently changed network settings, revert to the previous working configuration and restart the Immich app. Keep a note of the original IP and port so you can restore them quickly.

Still stuck?

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

[Ask for help](/#consult) and we'll diagnose the exact block.
