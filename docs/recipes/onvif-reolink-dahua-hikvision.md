---
title: Recipe — ONVIF Profile S, PullPoint, Reolink, Dahua & Hikvision (Beta)
description: Set up ONVIF Profile S discovery, PullPoint ring detection, ONVIF relay door unlock, Reolink PoE/WiFi doorbells, Dahua CGI, and Hikvision ISAPI in vido.
---

# Recipe: ONVIF, Reolink, Dahua & Hikvision *(Beta)*

> **Beta Status:** ONVIF PullPoint, ONVIF Relay, Dahua CGI, and Hikvision ISAPI are verified against protocol test suites. Community hardware feedback is welcome via the [Hardware Compatibility template](../hardware-compatibility.md).

---

## 1. Enable ONVIF on Your Camera or Doorbell

Open **Settings & Management → Devices & Cameras → *Your Device* → ONVIF & Brand Preset**.

- **Reolink (PoE / Wi-Fi):** Enable **ONVIF** in the Reolink app (*Settings → Network → Advanced → Server Settings*).  
  *Note: Battery-powered Reolink models do not support continuous ONVIF.*
- **Hikvision:** Create a dedicated **ONVIF user** in the camera/intercom web interface (*Network → Advanced Settings → Integration Protocol*).
- **Generic ONVIF / Dahua:** Confirm the ONVIF port (commonly `80`, `8000`, or `8899`).

![vido ONVIF and Brand Preset screen with Generic ONVIF, Reolink, Dahua, and Hikvision presets](../assets/screenshots/05-onvif-presets.webp){ width="320" }

---

## 2. Test & Configure PullPoint Ring Detection

1. Enter the **ONVIF port** and credentials.
2. Tap **Test ONVIF** to perform the WS-Security handshake (with automatic clock-offset compensation) and retrieve stream profiles and relay tokens.
3. Enable **Ring detection via ONVIF PullPoint**.
4. Leave **Custom PullPoint topic filter** empty for default visitor/ring topics, or supply a camera-specific topic filter if needed.

---

## 3. Door Unlock via ONVIF Relay, Dahua CGI, or Hikvision ISAPI

In **Door opener**:

- **ONVIF Relay:** Uses DeviceIO `SetRelayOutputState`. Saved ONVIF credentials are reused automatically when the separate credential fields are left blank.
- **Dahua CGI (Beta):** Uses HTTP Digest Auth against `/cgi-bin/accessControl.cgi?action=openDoor&channel=1&UserID=101&Type=Remote`.
- **Hikvision ISAPI (Beta):** Uses HTTP Digest Auth against the ISAPI remote door-open endpoint.
