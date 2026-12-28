---
title: Hardware Compatibility Matrix
description: Community hardware compatibility matrix for vido: doorbells, IP cameras, NVRs, smart relays, and SIP intercoms tested on real hardware or verified by protocol suite.
---

# Community Hardware Compatibility Matrix

Help expand this list by submitting a [Hardware Compatibility Report](https://github.com/foxway-nl/vido/issues/new?template=hardware_compatibility.yml).

---

## Legend

- **Tested on Hardware:** Verified end-to-end on physical hardware.
- **Protocol Verified (Beta):** Verified against automated protocol test servers; community hardware confirmation welcome.
- **Not Supported:** Closed cloud-only ecosystem with no open local interface.

---

## Doorbells, Cameras & Intercoms

| Model / Platform | Integration | Status | Notes |
| :--- | :--- | :--- | :--- |
| **EZVIZ DB1 Pro** (via `go2rtc` + MQTT + optional WS PCM bridge) | Video, MQTT ring, 2-way audio, 1800 Hz loopback | **Tested on Hardware** | Verified live over LAN and WireGuard 4G; clean co-existence with vendor app |
| **Frigate NVR + `go2rtc` + Mosquitto** | AI clips, restreaming, MQTT triggers | **Tested on Hardware** | Recommended low-battery architecture |
| **Reolink Video Doorbell (PoE / Wi-Fi)** | ONVIF Profile S / PullPoint / RTSP | **Protocol Verified (Beta)** | Enable ONVIF in Reolink app; battery models unsupported |
| **Generic ONVIF Cameras / Doorbells** | ONVIF Profile S / PullPoint / Relay | **Protocol Verified (Beta)** | WS-Security Digest + clock offset supported |
| **Dahua Cameras / VTO** | Dahua CGI Digest / SIP + RTSP | **Protocol Verified (Beta)** | Community hardware feedback welcome |
| **Hikvision Intercoms** | Hikvision ISAPI Digest / ONVIF | **Protocol Verified (Beta)** | Create dedicated ONVIF user |
| **DoorBird / Akuvox / 2N / FRITZ!Box** | SIP / VoIP Hybrid Intercom + DTMF | **Protocol Verified (Beta)** | 1-tap presets built in; hybrid RTSP video with audio-only fallback |
| **Closed battery cloud-only doorbells** (no RTSP/ONVIF/SIP) | N/A | **Not Supported** | No open local interface |

---

## Door Openers & Relays

| Hardware / Platform | Preset | Status |
| :--- | :--- | :--- |
| **Shelly Gen1** | `Shelly (Gen1)` | **Stable Core** |
| **Shelly Plus / Gen2+ / Gen3** | `Shelly Plus / Gen2+` | **Stable Core** |
| **Home Assistant (Webhook & Service)** | `HA Webhook` / `HA Service` | **Stable Core** |
| **ESPHome REST** | `ESPHome` | **Stable Core** |
| **Custom HTTP Endpoint** | `Custom HTTP` | **Stable Core** |
| **ONVIF DeviceIO Relay** | `ONVIF Relay` | **Protocol Verified (Beta)** |
| **Dahua CGI / Hikvision ISAPI** | `Dahua CGI (Beta)` / `Hikvision ISAPI (Beta)` | **Protocol Verified (Beta)** |
| **SIP DTMF Relay** | `SIP DTMF (Beta)` | **Protocol Verified (Beta)** |
