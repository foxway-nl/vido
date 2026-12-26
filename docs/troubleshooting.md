---
title: Troubleshooting & FAQ
description: Practical fixes for common vido issues: lock-screen calls, Samsung Doze on vido and WireGuard, Android Auto with VPN, two-way audio, ONVIF 401 errors, and SIP registration.
---

# Troubleshooting & FAQ

---

## Calls Do Not Appear on the Lock Screen

1. Open Android *App Info → vido → Notifications* and verify notifications are allowed.
2. Open *Special App Access → Full-screen notifications* (`USE_FULL_SCREEN_INTENT`) and set **vido** to **Allow**.
3. Set *Battery* to **Unrestricted**.

---

## Delayed or Missed Rings on 4G/5G (Samsung, Xiaomi, OnePlus)

- **Check both apps:** Set **Battery → Unrestricted** for **`vido`** **AND** for **`WireGuard`** (or your active VPN app). In real-world testing on Android 16 / One UI, `vido` alone was exempted while `WireGuard` sat in standby bucket `30` until added to the Doze whitelist.
- Consider pairing **WireGuard** with self-hosted **`ntfy / UnifiedPush`** for instant wakeups.

---

## Android Auto Stops Working When WireGuard Is Active

Enable per-app split tunneling in **WireGuard**:

1. Set `AllowedIPs` strictly to your VPN subnet and home server (e.g., `10.8.0.0/24, 192.168.1.10/32`).
2. Under **Applications**, choose **Include only** and select **`vido` only**.
3. Android Auto now bypasses the VPN completely.

---

## Hardware Test Reports Low SNR or Fails

- Make sure you configured your active talkback path (for example, **Two-way Audio WebSocket (16 kHz PCM)** if using a bridge).
- Check that your test tone frequency is set to **`1800 Hz`** (default) and not blocked near `728 Hz` / `1456 Hz`.
- Ensure no other app holds the intercom's voice session open at the same time.

---

## ONVIF Returns `401 Unauthorized` or Fails Handshake

- Verify that **ONVIF** is explicitly enabled on the camera and use a dedicated ONVIF user account.
- Check that the camera clock is reasonably close to UTC (vido already applies automatic clock-offset compensation during `GetSystemDateAndTime`).
- Remember: battery-only cameras generally do not support continuous ONVIF.

---

## SIP Registration Fails or Drops on 4G

- Verify host, port, username/extension, and optional **Auth username** / **Domain**.
- Over 4G/5G, use a private VPN (**WireGuard / Tailscale**) instead of raw public UDP.

---

## MQTT Shows "Protocol error: password without username"

Always fill in **both** username and password when your Mosquitto broker sets `allow_anonymous false`.
