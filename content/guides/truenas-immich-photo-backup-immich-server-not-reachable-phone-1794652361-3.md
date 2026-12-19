---
title: "Immich Server Not Reachable on Phone While Web UI Loads"
description: "Diagnose why the Immich phone app cannot reach your server while the web UI works, then fix LAN routing, TLS, and app settings safely."
seo_title: "Immich Server Not Reachable Phone: LAN Access Fix"
seo_description: "Diagnose why the Immich phone app cannot reach your server while the web UI works, then fix LAN routing, TLS, and app settings safely."
keywords:
  - "immich server not reachable phone"
date: "2026-11-14T19:50:04+08:00"
publishDate: "2026-11-14T19:50:04+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Photo Backup"
category_slug: "photo-backup"
---

When the app reports **immich server not reachable phone** while the same address opens fine in a desktop browser, the phone is usually on a different network path than the browser, or the app is pointed at a hostname, port, or certificate the phone cannot validate. This guide walks the layers in order, from the phone's network to the reverse proxy, so you can isolate the break before changing anything.

## Quick triage: match the signal to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Web UI loads on desktop, app fails on phone | Phone on guest Wi-Fi, cellular, or a different VLAN | Compare the phone's IP subnet with the server's |
| App fails on Wi-Fi but works on cellular (or the reverse) | Client isolation, mDNS, or split-horizon DNS | Disable AP isolation; test by IP address |
| "Server not reachable" only over HTTPS | Self-signed or internal CA certificate | Check whether the phone trusts the CA |
| App connects, then drops during upload | Reverse proxy timeout or body size limit | Inspect proxy logs for 413 or 504 |
| Works by IP, fails by hostname | DNS resolution on the phone | Resolve the hostname from the phone's network |

## Confirm the server is actually listening

Before blaming the phone, verify the Immich server answers on the LAN from another machine. On TrueNAS SCALE, the app runs as a container behind a port mapping. Check the app state and the published port:

```bash
# TrueNAS SCALE shell
sudo docker ps --filter name=immich
sudo ss -tlnp | grep -E '2283|443|80'

# From a laptop on the same subnet
curl -vk https://192.168.1.50:2283/api/server/ping
curl -v  http://192.168.1.50:2283/api/server/ping
```

A healthy server returns a JSON ping response. If `curl` fails from the laptop too, the problem is server-side, not the phone. Check the container logs for startup errors:

```bash
sudo docker logs --tail 200 immich_server
```

If the container is restarting, treat that as a separate fault and follow the restart-loop guide before continuing. A server that never binds port 2283 will always look unreachable to the phone.

## Isolate the phone's network path

Most "unreachable" reports come from the phone being on a network that cannot route to the server. Work through these checks in order:

1. **Subnet match.** Compare the phone's Wi-Fi IP (Settings > Wi-Fi > network details) with the server's IP. A phone on 192.168.50.x cannot reach a server on 192.168.1.x unless routing exists.
2. **Guest network and AP isolation.** Guest SSIDs and many mesh systems block client-to-client traffic. Move the phone to the main SSID and retest.
3. **Cellular fallback.** If the app works on cellular but not Wi-Fi, the LAN path is the fault, not the app.
4. **VPN interference.** An always-on VPN on the phone can hijack LAN traffic. Disable it temporarily.
5. **DNS and mDNS.** If you configured the app with a hostname like `immich.local`, confirm the phone resolves it. Test by entering the raw IP and port instead.

If the phone can reach the server by IP but not by hostname, fix DNS on your router or use a static host entry. Do not change the Immich configuration until name resolution is confirmed.

## Check the app's server URL, port, and scheme

Open the Immich app, go to the server settings, and confirm the URL matches what the browser uses. Common mistakes:

- Using `https://` against a plain HTTP port, or the reverse.
- Omitting the port when the server is published on a non-standard one.
- Pointing at a public hostname that resolves to an internal-only address.
- Leaving a trailing path such as `/web` in the server URL.

The app expects the base URL only, for example `http://192.168.1.50:2283` or `https://photos.example.internal`. If the web UI works at `https://photos.example.internal`, the app must use the same scheme and host.

## Certificate trust on mobile

Android and iOS enforce certificate validation more strictly than desktop browsers, which often let you click through a warning. If your reverse proxy uses a self-signed certificate or an internal CA, the phone will reject the connection and the app will report the server as unreachable.

Options, in order of preference:

1. Use a publicly trusted certificate for the hostname the phone connects to.
2. Install your internal CA certificate on the phone's trust store.
3. For LAN-only testing, use plain HTTP on the internal port and keep HTTPS for external access.

After installing a CA, restart the app and clear its cache. On iOS, also confirm the certificate profile is marked as trusted in Settings > General > About > Certificate Trust Settings.

## Reverse proxy timeouts and body limits

If the app connects but uploads stall or fail, the proxy in front of Immich may be rejecting large requests. Check the proxy access log for `413 Request Entity Too Large` or `504 Gateway Timeout`. In nginx, raise the limits:

```nginx
client_max_body_size 500M;
proxy_read_timeout 600s;
proxy_send_timeout 600s;
```

Reload the proxy and retest a single photo upload from the phone. If uploads still stall after the first batch, the issue is likely client-side background upload rather than reachability; see the guide on [mobile backup stalling after the first batch](/guides/truenas-immich-photo-backup-immich-mobile-app-background-upload-1794660732-2/).

## Safe repair and verification

Make changes one at a time and record what you changed. Before editing proxy or app configuration, back up the files:

```bash
sudo cp /etc/nginx/conf.d/immich.conf /etc/nginx/conf.d/immich.conf.bak
sudo cp /path/to/immich/.env /path/to/immich/.env.bak
```

For TrueNAS apps, export the app configuration or take a snapshot of the app dataset before changing port mappings.

**Verification pass condition:** the phone app loads the server's photo library and completes one test upload, and `curl` from a laptop on the same subnet returns a valid ping response. If either fails, revert the last change and re-check the network layer.

**Rollback:** restore the `.bak` files, reload the proxy, and restart the Immich app. If the app fails to start after a config change, restore the dataset snapshot and confirm the container is running before retesting from the phone.

## FAQ

### Why does Immich work in the browser but not on my phone?

The browser and phone are usually on different network paths. The browser may be on the same subnet or use a hostname that resolves correctly, while the phone is on a guest network, cellular, or a VLAN that cannot route to the server. Compare subnets and test by IP first.

### Should I use HTTP or HTTPS for the Immich mobile app on LAN?

Use HTTPS if the phone trusts the certificate. If you use a self-signed certificate, the app will reject it unless the CA is installed on the phone. For LAN-only access, plain HTTP on the internal port is simpler and avoids certificate trust issues.

### The app says unreachable but the server is running. What else can block it?

Check AP isolation, VPN apps on the phone, firewall rules on TrueNAS, and whether the container is bound to the correct interface. Also confirm the app's server URL includes the right port and scheme.

### Can a reverse proxy cause the app to report the server as unreachable?

Yes. If the proxy returns a 502 or 504, or rejects the TLS handshake, the app treats the server as unreachable. Check proxy logs for errors and confirm the upstream points to the Immich container port.

![An Immich mobile backup screen and server photo library](/images/service-detail-960.webp "Immich mobile upload and read-back check")

If the phone reaches the server but photos still do not appear, move to the client and permission layers in [Immich phone photos not backing up](/guides/truenas-immich-photo-backup/) and the [storage path permission guide](/guides/truenas-immich-photo-backup-immich-storage-path-permission-1794660728-1/). For multi-VLAN or proxy-heavy setups, the [diagnostic kit](/diagnostic-kit/) collects the network and log evidence needed to pinpoint the break. If you want a second set of eyes on a stubborn configuration, you can [request a consultation](/#consult).
