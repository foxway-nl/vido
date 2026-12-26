---
title: vido — Local-First Android Smart Doorbell & Intercom Guide
description: Official documentation for vido by FOXWAY Software. Connect RTSP/go2rtc cameras, Frigate NVR, MQTT, ntfy, WireGuard, Tailscale, ONVIF, Shelly, Home Assistant, and SIP intercoms with no vendor cloud.
---

# Welcome to vido Documentation

**vido** is a local-first Android smart doorbell and intercom app by **FOXWAY Software**. It is currently in **free public beta (closed-source, testing only)** ahead of its commercial release on the Google Play Store.

Your video streams, recordings, credentials, and door-unlock actions stay strictly between your phone and the hardware or self-hosted servers you own.

---

## Choose Your Starting Point

| Your Setup | Recommended Guide |
| :--- | :--- |
| **New to vido / Single RTSP camera** | [Core Concepts](concepts.md) → [10-Minute Quick Start](quickstart.md) |
| **Frigate NVR + `go2rtc` + Mosquitto MQTT** | [Frigate + go2rtc + MQTT Recipe](recipes/frigate-go2rtc-mqtt.md) |
| **4G/5G remote access without vendor cloud** | [4G Remote Access (WireGuard, Tailscale & ntfy)](recipes/remote-access-4g-vpn.md) |
| **Reolink / Generic ONVIF / Dahua / Hikvision** | [ONVIF, Reolink, Dahua & Hikvision](recipes/onvif-reolink-dahua-hikvision.md) |
| **Smart door lock or gate relay** | [2-Step Door Unlock (Shelly, HA & ESPHome)](recipes/door-unlock-smart-home.md) |
| **DoorBird / Dahua VTO / Akuvox / 2N / FRITZ!Box** | [SIP / VoIP Hybrid Intercoms (Beta)](recipes/sip-intercom.md) |

---

## Quick Reference

- [Two-Way Audio & Hardware Loopback Test](recipes/two-way-audio-and-hardware-test.md)
- [Backup, Privacy & Security](backup-privacy-security.md)
- [Troubleshooting & FAQ](troubleshooting.md)
- [Community Hardware Compatibility Matrix](hardware-compatibility.md)
- [Privacy Policy](privacy.md)
