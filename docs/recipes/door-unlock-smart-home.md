---
title: Recipe — 2-Step Door Unlock (Shelly, Home Assistant, ESPHome)
description: Configure safe two-step door and gate unlock buttons in vido for Shelly Gen1, Shelly Plus/Gen2+, Home Assistant webhooks and services, ESPHome, ONVIF Relay, and Custom HTTP.
---

# Recipe: 2-Step Door Unlock (Smart Home Presets)

Every door opener in **vido** uses a **two-step safety button**: the first tap arms the button (*Tap again to open*), and only a second intentional tap within a short window triggers the HTTP/relay command.

Configure it per device under **Settings & Management → Devices & Cameras → *Your Device* → Door opener**.

---

## Supported Presets

| Preset | Status | Typical Endpoint | Auth |
| :--- | :--- | :--- | :--- |
| **Shelly (Gen1)** | Stable Core | `GET /relay/0?turn=on` | None / Basic Auth |
| **Shelly Plus / Gen2+ / Gen3** | Stable Core | `GET /rpc/Switch.Set?id=0&on=true` or `POST /rpc` | None / Basic / Digest |
| **HA Webhook** | Stable Core | `POST /api/webhook/<id>` | Webhook ID |
| **HA Service** | Stable Core | `POST /api/services/<domain>/<service>` | Bearer Token |
| **ESPHome** | Stable Core | `POST /switch/<id>/turn_on` or `/button/<id>/press` | None / Basic |
| **Custom HTTP** | Stable Core | Any custom `GET`/`POST` URL | Optional headers |
| **ONVIF Relay** | **Beta** | ONVIF DeviceIO `SetRelayOutputState` | Reuses saved ONVIF credentials |
| **Dahua CGI (Beta)** | **Beta** | `GET /cgi-bin/accessControl.cgi?action=openDoor...` | HTTP Digest Auth |
| **Hikvision ISAPI (Beta)** | **Beta** | ISAPI AccessControl remote open | HTTP Digest Auth |
| **SIP DTMF (Beta)** | **Beta** | RFC 4733 / SIP INFO DTMF code during active call | Active SIP call |

![vido Two-way Audio WebSocket and Door opener presets screen](../assets/screenshots/07-talk-ws-and-door-opener.webp){ width="320" }

---

## Example Setup: Home Assistant Service Call

1. Create a Long-Lived Access Token in Home Assistant (store it securely; never share it).
2. In **vido → Door opener**, select **HA Service**.
3. Set **IP address or base URL** to `http://192.168.1.20:8123` (or `https://ha.example.com` externally).
4. Set **Entity ID** (e.g., `lock.front_door` or `switch.gate_relay`).
5. Paste your Bearer token in the secret field (stored encrypted in `SecureVault`).
6. Tap **Test opener** to confirm the lock responds, then save.

---

## Example Setup: Shelly Plus / Gen2+

1. Select **Shelly Plus / Gen2+**.
2. Enter **IP address or base URL** (e.g., `http://192.168.1.60`).
3. Set **Relay channel (default 0)** and optional **Auto-off timer (seconds, optional)**.
4. Tap **Test opener** and save.

!!! tip "Optional Biometric Confirmation"
    You can enable local biometric confirmation for door unlocks under **Settings & Management → Appearance & App**.
