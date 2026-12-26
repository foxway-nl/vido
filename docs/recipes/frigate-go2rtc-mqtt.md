---
title: Recipe — Frigate NVR + go2rtc + Mosquitto MQTT
description: Connect vido to Frigate NVR, go2rtc restreaming, and Mosquitto MQTT with a read-only user, zero RTSP single-session conflicts, and central ring deduplication.
---

# Recipe: Frigate NVR + `go2rtc` + Mosquitto MQTT

Using **Frigate NVR** with **`go2rtc`** and **Mosquitto** is the cleanest, most battery-friendly setup for **vido**. Frigate handles continuous recording and AI object detection on your server while `go2rtc` prevents single-session camera locks (`SETUP 500`).

---

## 1. Example `go2rtc` & Frigate Configuration

Use your own camera IP and credentials (example values shown):

```yaml
go2rtc:
  streams:
    front_door:
      - rtsp://user:password@192.168.1.50:554/stream1

mqtt:
  enabled: true
  host: 192.168.1.10
  port: 1883
  user: frigate
  password: CHANGE_ME

cameras:
  front_door:
    ffmpeg:
      inputs:
        - path: rtsp://127.0.0.1:8554/front_door
          roles:
            - detect
            - record
    detect:
      enabled: true
```

---

## 2. Create a Read-Only MQTT User for vido

For least-privilege security, give **vido** a dedicated read-only account in Mosquitto (ACL example):

```text
user vido
topic read doorbell/ring
topic read frigate/#
```

Never reuse an admin MQTT account on mobile phones.

---

## 3. Configure vido

1. Open **Settings & Management → Servers & Integrations → Frigate NVR**.
2. Enter your Frigate URL (e.g., `http://192.168.1.10:5000` or `https://192.168.1.10:8971`) and credentials if auth is enabled.
3. Enable **Auto-configure from Frigate** and **Use Frigate for AI & recordings (keeps local AI off to save battery)**.
4. Open **MQTT broker** in **Servers & Integrations**:
   - Host: `192.168.1.10`, port `1883`.
   - Username/password: your read-only `vido` account.
   - Ring topic: e.g., `doorbell/ring` (or use **Auto-detect button press**).
5. On your device under **Devices & Cameras**, confirm the recording source is set to **Frigate NVR (recommended)** (or **Both (Frigate + Local)** if you also want local clips on a wall tablet).

!!! note "Optional WAN/VPN Broker Host"
    Leave **Broker host (WAN/VPN, optional)** empty when your VPN uses **Direct via home server IP through tunnel (recommended)** (such as standard WireGuard LAN routing). Fill it in only when your server uses a separate VPN IP (such as a Tailscale `100.x.y.z` address).
