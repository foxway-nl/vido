---
title: Recipe — 4G Remote Access (WireGuard, Tailscale & ntfy)
description: Configure fast, private 4G/5G doorbell alerts and live video using WireGuard or Tailscale split tunneling (Android Auto safe) plus self-hosted ntfy / UnifiedPush.
---

# Recipe: 4G Remote Access (WireGuard, Tailscale & `ntfy`)

You do **not** need to expose cameras, Frigate, or MQTT directly to the public internet. Choose one private VPN profile in **vido** — and optionally pair it with self-hosted **`ntfy`**.

---

## Option A: WireGuard (Recommended, Zero Separate VPN IP)

Standard WireGuard routes your home server LAN IP (`192.168.1.10`) directly through the tunnel.

### Avoid Breaking Android Auto & Other Apps
1. In the **WireGuard** Android app, open your tunnel → **Edit**.
2. Set **`AllowedIPs`** strictly to your VPN subnet and home server (avoid `0.0.0.0/0` unless you want all traffic routed home):
   ```ini
   AllowedIPs = 10.8.0.0/24, 192.168.1.10/32
   ```
3. Under **Applications** (per-app split tunneling), choose **Include only** and select **`vido` only**.
   - This keeps **Android Auto**, banking apps, and media apps completely outside the VPN.
4. Set **Battery → Unrestricted** in Android App Info for **both `vido` and `WireGuard`**.

### Configure in vido
1. Open **Settings & Management → Servers & Integrations → Remote Access (Tailscale / VPN)**.
2. Tap **Scan VPN on this device**.
3. Select **WireGuard** and keep **Direct via home server IP through tunnel (recommended)**.
4. Tap **Test tunnel** and **Apply & Save**.

![vido Remote Access VPN configuration screen showing WireGuard active with direct LAN routing through tunnel](../assets/screenshots/03-vpn-remote-access.webp){ width="320" }

---

## Option B: Tailscale / NetBird / ZeroTier / OpenVPN

vido uses **mutually exclusive VPN profiles** (only one active profile at a time, each with its own saved config):

1. Open **Remote Access (Tailscale / VPN)**.
2. Select your single active provider (**Tailscale**, **NetBird**, **ZeroTier**, or **OpenVPN**).
3. Enter your server VPN address (e.g., `100.x.y.z` or `home-server.ts.net`) if not using a subnet router.
4. Tap **Test tunnel** and **Apply & Save**.

---

## Option C: Self-Hosted `ntfy` / UnifiedPush (Instant 4G Push Without FCM)

If you want ultra-lightweight 4G wakeups alongside (or instead of) keeping MQTT open on mobile data:

```yaml
services:
  ntfy:
    image: binwiederhier/ntfy:latest
    command: serve
    restart: unless-stopped
    ports:
      - "192.168.1.10:18080:80"
    environment:
      - NTFY_AUTH_DEFAULT_ACCESS=deny-all
    volumes:
      - ./ntfy-cache:/var/cache/ntfy
      - ./ntfy-etc:/etc/ntfy
```

Pair it with a tiny **read-only** `mqtt-to-ntfy` forwarder that subscribes to your MQTT ring topic and POSTs to `http://192.168.1.10:18080/your-secret-topic` with a Bearer token.

In **vido**:
1. Open **Servers & Integrations → `ntfy / UnifiedPush`**.
2. Choose **Direct (ntfy server)** (or **UnifiedPush (shared distributor)** if you already use one).
3. Enter **Server URL**, **Topic**, select **Authentication → Token**, and paste your **Bearer token**.
4. Tap **Send test** to verify delivery.

!!! warning "Public WAN MQTT Note"
    If you point MQTT directly to a public domain without VPN, Android Doze may delay mobile-data keepalives. Use **WireGuard/Tailscale** or **`ntfy / UnifiedPush`** for reliable 4G delivery.
