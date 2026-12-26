---
title: Recipe — Two-Way Audio & Hardware Loopback Test
description: Learn how vido handles echo-free two-way audio (including generic 16 kHz PCM WebSocket talkback bridges) and how to run the safe 1800 Hz acoustic hardware loopback test.
---

# Recipe: Two-Way Audio & Hardware Loopback Test

**vido** supports multiple open two-way audio protocols with hardware **Acoustic Echo Cancellation (`AEC`)** and **Noise Suppression (`NS`)**, pre-buffering (~480 ms so the first syllable is never clipped), and a gentle trailing drain on push-to-talk release.

---

## 1. Supported Talkback Paths

- **ONVIF Profile T Backchannel** (`a=sendonly` over RTSP)
- **Vendor HTTP Audio** (Hikvision ISAPI, Dahua HTTP, DoorBird HTTP, Axis VAPIX)
- **SIP / RTP Intercom Audio** *(Beta)* — active during SIP calls
- **Two-way Audio WebSocket (16 kHz PCM)** *(Beta)* — generic bridge for self-hosted backends accepting raw 16 kHz 16-bit little-endian mono PCM frames:
  - Configure under **Devices & Cameras → *Your Device* → Two-way Audio WebSocket (16 kHz PCM)**.
  - Use `ws://` only on private LAN/VPN hosts (e.g., `ws://192.168.1.10:8080/api/v1/ws/talk`) or **`wss://`** externally.
  - Optional **Bearer token** is encrypted locally in `SecureVault`.

---

## 2. Audio Profile (`Appearance & App`)

Under **Settings & Management → Appearance & App**, choose your preferred playback profile:

- **Raw (Default):** Unprocessed audio directly from your doorbell.
- **Mild Speech EQ:** Gentle `80 Hz` high-pass filter + `+2 dB` clarity boost around `3000 Hz`.

![vido audio profile and 1800 Hz hardware test tone frequency configuration screen](../assets/screenshots/04-audio-and-test-tone.webp){ width="320" }

---

## 3. Running the Hardware Loopback Test

Open **Settings & Management → System & Diagnostics** and launch the **Hardware Test**:

1. vido checks connectivity, opens the RTSP audio track, and waits for the **first decoded audio frame** (up to 4 seconds handshake timeout).
2. It measures **700 ms** of ambient baseline noise.
3. It transmits a short, moderate **1800 Hz** test tone (~650 ms) over your **active configured talkback path** (including **Two-way Audio WebSocket (16 kHz PCM)** if set).
4. It listens for the echo back through the doorbell microphone using **windowed Goertzel FFT analysis** (200 ms overlapping windows) and displays:
   - Received packet count
   - Detected peak frequency (within `±50 Hz` of your configured tone)
   - Measured **SNR in dB** (pass threshold: clear peak above noise floor)

### Custom Test Tone Frequency (`1800 Hz` Default)

Under **Appearance & App → Hardware test tone frequency**, you can pick `1200 Hz`, `1800 Hz`, `2400 Hz`, or enter a custom value (`400–3500 Hz`).

!!! warning "Chime Detector Safety"
    vido warns against and blocks frequencies within **`±60 Hz` of `728 Hz` and `1456 Hz`** so acoustic hardware tests never accidentally trigger FFT chime detectors.
