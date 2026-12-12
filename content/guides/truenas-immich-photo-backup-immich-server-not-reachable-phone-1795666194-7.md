---
title: "Phone Can't Reach Immich on TrueNAS: A Focused LAN Diagnosis"
description: "Diagnose why the Immich mobile app cannot reach your TrueNAS server even though the web UI works on LAN. Step-by-step checks, result interpretation, and a verification test."
seo_title: "Fix Immich Server Not Reachable Phone on TrueNAS"
seo_description: "Diagnose why the Immich mobile app cannot reach your TrueNAS server even though the web UI works on LAN. Step-by-step checks, result interpretation, and a verification test."
keywords:
  - "immich server not reachable phone"
date: 2026-12-12T09:17:28+08:00
publishDate: 2026-12-12T09:17:28+08:00
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

You're running Immich on TrueNAS, the web UI opens fine on your LAN, but the phone app says the server is unreachable. Let's walk through a controlled diagnosis.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

## Confirm the phone is on the same LAN

On the phone, open Wi-Fi settings and note the IP address and subnet. It should match the TrueNAS host's subnet (for example, both 192.168.1.x). If the phone is on cellular or a guest network, switch to the main LAN Wi-Fi and retry. A mismatch here explains the failure immediately.

## Check the server URL in the Immich app

Open the Immich app, go to the login/server screen, and inspect the server URL. It must use the TrueNAS host's LAN IP and the correct port (default 2283), like http://192.168.1.50:2283. If it shows a hostname, localhost, or an external domain, replace it with the LAN IP. Save and retry.

## Test reachability from the phone

In the phone's browser, enter the same URL. If the Immich login page loads, the network path is fine and the app URL was the issue. If the browser times out, the phone cannot reach the port. On TrueNAS, verify the Immich app is running and its port mapping is correct. Also check that the TrueNAS firewall or router isn't isolating wireless clients (AP isolation).

## Verification test

After correcting the URL or network, force-close the Immich app, reopen it, and sign in. Then upload one photo. A successful upload confirms the fix. If the app still reports **immich server not reachable phone**, note the exact error and whether the browser test passed.

## Rollback and recovery

If changes to the app URL or network settings don't help, revert them to the previous values to avoid losing access. Restart the Immich app on TrueNAS, then retry the browser test. For deeper help, [ask for help](/#consult).
