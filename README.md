# vido — Local-First Android Smart Doorbell & Intercom App

**vido** is a local-first Android smart doorbell & intercom app by **FOXWAY Software** — currently in **free public beta (closed-source, testing only)** before launching commercially on the Google Play Store.

No mandatory vendor cloud. No monthly subscription. Connect directly to your **RTSP / go2rtc** streams, **Frigate NVR**, **MQTT**, **ntfy / UnifiedPush**, **WireGuard / Tailscale** 4G tunnels, **ONVIF PullPoint** cameras, **Shelly / Home Assistant** door relays, and **SIP / VoIP** intercoms.

> **Beta Notice:** Source code is proprietary and closed-source. Beta APKs are licensed strictly for personal evaluation and testing under the [VIDO Beta Evaluation License Agreement](LICENSE).

---

## Key Highlights

- **Local-first, zero vendor cloud:** Video, audio, credentials, and recordings stay on your phone and the servers you control.
- **Instant ring alerts without FCM:** Receive doorbell rings via **MQTT**, **ntfy / UnifiedPush**, **ONVIF PullPoint**, or **SIP**.
- **Built for 4G/5G remote access:** First-class **WireGuard**, **Tailscale**, **NetBird**, **ZeroTier**, and **OpenVPN** split-tunnel support (keep Android Auto outside the VPN) with automatic LAN/VPN/WAN switching.
- **Flexible recording & AI:** Choose **Frigate NVR (recommended)**, **Local on this device** (on-device AI), **Both (Frigate + Local)**, or **Off** per camera.
- **Two-step door unlock:** Confirm-to-open presets for **Shelly Gen1 / Gen2+**, **Home Assistant**, **ESPHome**, **ONVIF Relay**, **Dahua CGI**, **Hikvision ISAPI**, **SIP DTMF**, and **Custom HTTP**.
- **Household sharing:** Invite household members or guests via encrypted **QR invitation** in **Share Access**.
- **Encrypted backup & storage:** Store clips locally (configurable retention) or sync to **SMB/NAS**, **SFTP**, **WebDAV**, or **S3-compatible** storage; export **AES-256-GCM** encrypted config backups.
- **12 languages:** English, Dutch, German, French, Spanish, Italian, Portuguese, Polish, Turkish, Arabic, Japanese, and Simplified Chinese.

---

## Who Is vido For (and Who Is It Not For)?

**Great fit if you:**
- Own an RTSP, ONVIF, or SIP doorbell/intercom (or run **Frigate + go2rtc + Mosquitto**).
- Want full privacy without vendor clouds or monthly storage plans.
- Use **WireGuard**, **Tailscale**, or self-hosted **ntfy** for fast 4G/5G notifications.
- Unlock a gate or front door via **Shelly**, **Home Assistant**, **ESPHome**, or intercom relay.

**Probably not a fit if you:**
- Use a closed, battery-only cloud doorbell with no local RTSP/ONVIF/SIP interface.
- Prefer a zero-configuration consumer cloud app with vendor-hosted video history.

---

## Stable Core vs. Beta Matrix

| Feature Area | Status | Notes |
| :--- | :--- | :--- |
| **RTSP / go2rtc live view & pinch-to-zoom** | Stable Core | 4:3 view, hardware decoding, mute-safe audio handling |
| **On-device AI (`Local on this device`) vs. `Frigate NVR`** | Stable Core | Per-device selector: `Frigate NVR`, `Local`, `Both`, or `Off` |
| **MQTT ring triggers & auto-detect button press** | Stable Core | Read-only broker account supported; central ring deduplication |
| **`ntfy / UnifiedPush` 4G push (no FCM)** | Stable Core | Direct `ntfy` SSE stream or UnifiedPush distributor |
| **Remote Access (Tailscale / WireGuard / NetBird / ZeroTier / OpenVPN)** | Stable Core | One active VPN profile with isolated per-profile config |
| **2-step door unlock (Shelly Gen1/Gen2+, HA Webhook/Service, ESPHome, Custom HTTP)** | Stable Core | Two intentional taps (*Tap again to open*) prevent accidental unlocks |
| **Share Access (QR invitation)** | Stable Core | Pair additional phones on your LAN with role selection |
| **Storage & Backup (local retention, NAS/S3, AES-256-GCM backup)** | Stable Core | Protects favorites; encrypted full settings export/import |
| **Hardware audio loopback test (1800 Hz default)** | Stable Core | Configurable frequency with chime-detector guard (`728 Hz` / `1456 Hz`) |
| **ONVIF Profile S / PullPoint / ONVIF Relay (Reolink, Generic ONVIF)** | **Beta** | Community hardware feedback welcome |
| **Dahua CGI & Hikvision ISAPI door unlock** | **Beta** | HTTP Digest Auth verified against test suite; feedback welcome |
| **SIP / VoIP hybrid intercom + DTMF (DoorBird, Dahua VTO, Akuvox/2N, FRITZ!Box)** | **Beta** | Hybrid `SIP Audio • RTSP Video`, 40s ring-timeout guard |
| **Two-way Audio WebSocket (`16 kHz PCM`) bridge** | **Beta** | Generic self-hosted talkback bridge with pre-buffer & drain tail |

---

## Screenshots

| Live View (Demo Placeholder) | Settings & Management | Servers & Integrations | Remote Access (VPN) |
| :---: | :---: | :---: | :---: |
| ![vido Live View screen with anonymized empty video frame, push-to-talk bar, and English bottom navigation](docs/assets/screenshots/00-live-view-hero.webp) | ![vido Settings and Management menu showing Devices, Servers, Share Access, Appearance, Storage, and System Diagnostics](docs/assets/screenshots/01-settings-overview.webp) | ![vido Servers and Integrations hub with Remote Access VPN, Frigate NVR, MQTT Broker, ntfy UnifiedPush, and fallback toggle](docs/assets/screenshots/02-servers-integrations.webp) | ![vido Remote Access VPN screen with mutually exclusive WireGuard and Tailscale profiles and direct LAN routing](docs/assets/screenshots/03-vpn-remote-access.webp) |

*More setup screens:* [Audio Profile & 1800 Hz Test Tone](docs/recipes/two-way-audio-and-hardware-test.md) · [ONVIF & Brand Presets](docs/recipes/onvif-reolink-dahua-hikvision.md) · [SIP / VoIP Intercoms (Beta)](docs/recipes/sip-intercom.md) · [Two-Way Audio WebSocket & Door Opener](docs/recipes/door-unlock-smart-home.md)

---

## Documentation (User Guide & Recipes)

Browse the full documentation site (GitHub Pages): **https://foxway-nl.github.io/vido/**

- [Documentation Home](docs/index.md)
- [Core Concepts](docs/concepts.md)
- [10-Minute Quick Start (LAN + Android 14–16 Permissions)](docs/quickstart.md)
- [Recipe: Frigate + go2rtc + Mosquitto MQTT](docs/recipes/frigate-go2rtc-mqtt.md)
- [Recipe: 4G Remote Access (WireGuard, Tailscale & ntfy)](docs/recipes/remote-access-4g-vpn.md)
- [Recipe: 2-Step Door Unlock (Shelly, Home Assistant, ESPHome)](docs/recipes/door-unlock-smart-home.md)
- [Recipe: ONVIF, Reolink, Dahua & Hikvision](docs/recipes/onvif-reolink-dahua-hikvision.md)
- [Recipe: SIP / VoIP Hybrid Intercoms (Beta)](docs/recipes/sip-intercom.md)
- [Recipe: Two-Way Audio & Hardware Loopback Test](docs/recipes/two-way-audio-and-hardware-test.md)
- [Backup, Privacy & Security](docs/backup-privacy-security.md)
- [Troubleshooting & FAQ](docs/troubleshooting.md)
- [Community Hardware Compatibility Matrix](docs/hardware-compatibility.md)

---

## Download Beta (Testing Only)

Beta APKs are published by FOXWAY Software on **[GitHub Releases](https://github.com/foxway-nl/vido/releases)**.

1. Download the APK matching your phone (most modern phones use `arm64-v8a`).
2. Verify the SHA-256 checksum against the release notes before installing:
   ```bash
   sha256sum app-arm64-v8a-beta.apk
   ```
3. By downloading or installing any beta build, you agree to the [VIDO Beta Evaluation License Agreement](LICENSE) and acknowledge our [Privacy Policy](PRIVACY.md).

---

## Feedback & Hardware Reports

Found a bug or tested vido with your doorbell model? Please open an issue using our structured templates:

- [Report a Bug](.github/ISSUE_TEMPLATE/bug_report.yml)
- [Submit a Hardware Compatibility Report](.github/ISSUE_TEMPLATE/hardware_compatibility.yml)
- [Request a Feature](.github/ISSUE_TEMPLATE/feature_request.yml)

---

## License & Contact

Copyright © 2026 **FOXWAY Software**. All Rights Reserved.  
See [LICENSE](LICENSE), [PRIVACY.md](PRIVACY.md), and [SECURITY.md](SECURITY.md).  
Contact: info@foxway.nl — https://foxway.nl
