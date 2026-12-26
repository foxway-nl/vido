---
title: 10-Minute Quick Start (LAN & Android 14–16 Permissions)
description: Set up vido in 10 minutes on your local network and configure required Android 14–16 permissions for reliable lock-screen doorbell calls.
---

# 10-Minute Quick Start (LAN)

This guide gets your first camera or doorbell running in **vido** on home Wi-Fi in about 10 minutes.

---

## Step 1: Install the Beta APK

1. Download the APK matching your phone architecture from [GitHub Releases](https://github.com/foxway-nl/vido/releases) (most modern phones use `arm64-v8a`).
2. Verify the checksum before installing:
   ```bash
   sha256sum app-arm64-v8a-beta.apk
   ```
3. Install the APK and open **vido**.

---

## Step 2: Add Your First Camera or Doorbell

1. Open **Settings & Management → Devices & Cameras**.
2. Let local auto-discovery scan your network (mDNS, WS-Discovery/ONVIF, SSDP), or add a camera manually using dummy-style values like:
   - Host: `192.168.1.50` (or `doorbell.local`)
   - RTSP URL: `rtsp://192.168.1.50:554/stream1`
3. Open your device details and select your recording source:
   - **Frigate NVR (recommended)** if you already run Frigate.
   - **Local on this device** if you want on-device AI and local clip storage.
   - **Both (Frigate + Local)** to run both independently.
   - **Off** for live view and calls only.

---

## Step 3: Configure Your Ring Trigger

Go to **Settings & Management → Servers & Integrations** and connect at least one trigger:

- **MQTT broker** (recommended on LAN / VPN) — you can use **Auto-detect button press** to capture the topic automatically.
- **`ntfy / UnifiedPush`** — best for 4G/5G without VPN.
- Or enable **Ring detection via ONVIF PullPoint** *(Beta)* / **SIP / VoIP Intercom (Beta)** on the device page.

![vido Settings and Management overview screen](assets/screenshots/01-settings-overview.webp){ width="300" }
![vido Servers and Integrations hub showing Remote Access VPN, Frigate NVR, MQTT Broker, and ntfy UnifiedPush](assets/screenshots/02-servers-integrations.webp){ width="300" }

---

## Step 4: Mandatory Android 14–16 Permissions (Do Not Skip!)

Modern Android versions (especially **Samsung One UI**, **Xiaomi MIUI/HyperOS**, and **OnePlus OxygenOS**) aggressively sleep background apps. Configure all three settings for reliable incoming calls:

1. **Notifications (`POST_NOTIFICATIONS`):** Allow all notifications for **vido**.
2. **Full-Screen Alerts (`USE_FULL_SCREEN_INTENT`):** In Android *App Info → Notifications / Special App Access → Full-screen notifications*, set **vido** to **Allow** so incoming calls appear directly over the lock screen.
3. **Battery Optimization:** Set **vido** to **Unrestricted** (*App Info → Battery → Unrestricted*).

!!! tip "Using WireGuard for 4G?"
    Also set **WireGuard** to **Battery: Unrestricted** so Android Doze does not stall your VPN tunnel while the screen is off.

---

## Step 5: Verify Audio & Test a Call

1. Go to **Settings & Management → System & Diagnostics**.
2. Tap to run the **Hardware test** (safe **1800 Hz** default tone) to verify live video, microphone, and speaker loopback.
3. Trigger a test ring from your doorbell or MQTT/`ntfy` test button and confirm the call screen opens.
