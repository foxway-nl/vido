---
title: Recipe — SIP / VoIP Hybrid Intercoms (Beta)
description: Configure SIP/VoIP doorbell intercoms in vido with 1-tap brand presets (DoorBird, Dahua VTO, Akuvox/2N, FRITZ!Box), hybrid SIP Audio + RTSP Video, DTMF unlock, and 40s ring timeout.
---

# Recipe: SIP / VoIP Hybrid Intercoms *(Beta)*

> **Beta Status:** SIP/VoIP intercom support is tested against an isolated SIP server (REGISTER, INVITE, CANCEL, 40s timeout, G.711 audio, and DTMF). Community reports on physical intercom hardware are welcome.

vido includes a lightweight built-in SIP stack — no bloated external SDK required — supporting **hybrid calling** (**`SIP Audio • RTSP Video`**) with strict RTSP audio muting during active SIP calls to prevent echo.

---

## 1. Built-In Brand Presets

Open **Settings & Management → Devices & Cameras → *Your Device* → SIP / VoIP Intercom (Beta)** and choose a preset:

| Preset | Typical Setup Notes |
| :--- | :--- |
| **DoorBird** | Enable SIP permission in the DoorBird app. Typical RTSP path: `/mpeg/media.amp`. |
| **Dahua VTO** | Often acts as its own SIP server. Typical RTSP path: `/cam/realmonitor?channel=1&subtype=1`. |
| **Akuvox / 2N** | Use the relay DTMF code configured on the intercom (often `#` or `00#`). |
| **FRITZ!Box** | Use the IP phone username (min. 8 chars). Default DTMF unlock is `#9`. Optional external RTSP path. |
| **Generic SIP + RTSP** | Configure host, port, username/extension, password, domain, and optional RTSP path manually. |

![vido SIP and VoIP Intercom Beta configuration screen showing brand presets and registration toggle](../assets/screenshots/06-sip-intercom-presets.webp){ width="320" }

---

## 2. Configure Registration & Hybrid Video

1. Fill in **SIP server / Host**, **Port**, **Username / Extension**, and **Password** (stored encrypted in `SecureVault`).
2. Toggle **Enable SIP registration**.
3. Enable **Hybrid video (RTSP image during SIP call)** if your intercom exposes an RTSP stream.
   - If the RTSP stream is unavailable, vido automatically falls back cleanly to **`SIP Audio`**.
4. Tap **Test SIP** to verify registration.

---

## 3. DTMF Door Unlock & Ring Safety

- Set **DTMF unlock code** (e.g., `#`, `00#`, or `#9`) and select **SIP DTMF (Beta)** under **Door opener**.
- **Safety guard:** Incoming calls automatically stop ringing and vibrating after **40 seconds** if unanswered (returning SIP `480 Temporarily Unavailable`), and stop immediately if the caller sends `CANCEL`.

!!! warning "LAN / VPN vs. Raw 4G UDP"
    Over mobile data (4G/5G), SIP works most reliably through a **VPN (Tailscale / WireGuard)** rather than raw public UDP due to carrier NAT.
