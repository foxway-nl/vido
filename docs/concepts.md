---
title: Core Concepts — How vido Works
description: Understand the four building blocks of vido: Video, Ring Trigger, 2-Step Door Unlock, and Two-Way Audio — plus Local on this device vs. Frigate NVR.
---

# Core Concepts

Instead of locking you into one vendor cloud, **vido** splits every doorbell or intercom into **four clean building blocks**. You can mix and match them per device.

---

## The 4 Building Blocks

### 1. Video (`RTSP` / `go2rtc`)
Every camera or doorbell provides a live video stream (typically RTSP or restreamed through `go2rtc` to prevent single-session conflicts). vido displays live video, incoming calls, and clips in a consistent **4:3 view** with pinch-to-zoom (`1x–5x`).

### 2. Ring Trigger (How vido Knows Someone Pressed the Button)
A ring trigger wakes your phone and opens the incoming call screen:

- **MQTT** — instant push from a local broker (e.g., Mosquitto).
- **`ntfy / UnifiedPush`** — lightweight 4G/5G push without Firebase Cloud Messaging (FCM).
- **ONVIF PullPoint** *(Beta)* — direct event subscription from cameras that support ONVIF events.
- **SIP / VoIP** *(Beta)* — standard SIP `INVITE` from intercoms or PBXs.

A central **ring deduplicator** prevents duplicate rings when multiple triggers (for example, MQTT + `ntfy`) fire simultaneously.

### 3. Two-Step Door Unlock (`Door opener`)
Smart-home relays and intercom latches require **two intentional taps** (*Tap again to open*) so you never accidentally unlock your front door in your pocket.

### 4. Two-Way Audio & Recording Source
- **Talkback:** Supports ONVIF backchannel, vendor HTTP audio, SIP RTP *(Beta)*, or a generic **Two-way Audio WebSocket (16 kHz PCM)** bridge *(Beta)*.
- **Recording & AI source (per device):**
  - **Frigate NVR (recommended):** Server-side AI detection and recording — saves phone battery.
  - **Local on this device:** On-device AI detection and local clip storage (ideal for wall tablets or setups without Frigate).
  - **Both (Frigate + Local):** Run both independently side by side.
  - **Off:** Live view and incoming calls only.

---

## Household Access & Backups

- **Share Access:** Invite household members or guests on your local network using an encrypted **QR invitation** (`CAMERA` permission is only used for scanning).
- **Storage & Backup:** Configure local clip retention, optionally sync clips to **SMB/NAS**, **SFTP**, **WebDAV**, or **S3-compatible** storage, and export **AES-256-GCM** encrypted settings backups.
