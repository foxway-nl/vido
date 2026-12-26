# Privacy Policy — vido

**Effective Date:** December 26, 2026  
**Publisher:** FOXWAY Software  
**Contact:** info@foxway.nl — https://foxway.nl

This Privacy Policy explains how **vido** (Android package `app.opendoorbell`) handles data when you use our local-first smart doorbell and intercom app.

---

## 1. Local-First Design (No FOXWAY Cloud Servers)

vido is built to operate **directly on your phone and your own local network or self-hosted services**:

- **No FOXWAY video cloud:** Live video, audio, snapshots, and recordings go directly between your camera, NVR (such as Frigate / `go2rtc`), or personal NAS/cloud storage and your device. FOXWAY Software does not host, view, or store your camera streams or recordings.
- **No advertising or third-party analytics:** vido does not include ad SDKs, behavioral tracking, or third-party analytics libraries.
- **No Firebase Cloud Messaging (FCM):** vido does **not** require Google Firebase Cloud Messaging. Ring alerts work directly over MQTT, ONVIF PullPoint, SIP, or self-hosted `ntfy` / UnifiedPush.
- **Google Play Billing:** For future commercial releases on Google Play, vido includes the official Google Play Billing library (`com.android.billingclient`) to handle purchases and licenses directly through Google Play. Google's billing library may transitively bundle standard Google Play services libraries required for Play Store transactions.

---

## 2. Data Stored Locally on Your Device

- **Device & server settings:** Camera hostnames/IPs, RTSP paths, Frigate/MQTT/`ntfy`/VPN configuration, notification rules, and quiet hours stored in Android DataStore.
- **Credentials & secrets (`SecureVault`):** Camera, MQTT, ONVIF, SIP, door-opener, `ntfy`, and WebSocket talkback credentials are encrypted locally using Android Keystore-backed storage.
- **Local recordings & snapshots:** Stored only on your device (or the NAS/S3/WebDAV/SFTP/cloud target you explicitly configure in **Storage & Backup**).
- **Optional encrypted backups:** Exported only when you manually trigger a backup, protected with **PBKDF2WithHmacSHA256 + AES-256-GCM** using your own password.
- **Diagnostic logs:** Stored locally on your device. Before you share or copy a report from **System & Diagnostics → Diagnostic Log**, vido masks sensitive fields (passwords, tokens, WebSocket/HTTP URLs, and private addresses).

---

## 3. Permissions Used (Release Build)

vido requests only the Android permissions required for doorbell calling, local discovery, media, and security:

| Permission | Purpose |
| :--- | :--- |
| `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` | Connect to your cameras, NVR, MQTT broker, `ntfy` server, or VPN route and detect LAN/VPN/4G transitions. |
| `CHANGE_WIFI_MULTICAST_STATE` | Local network auto-discovery (mDNS, WS-Discovery/ONVIF, SSDP). |
| `CAMERA` | Scanning QR codes during **Share Access** pairing (no background camera capture). |
| `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS` | Two-way push-to-talk audio and SIP intercom calls with hardware echo cancellation. |
| `POST_NOTIFICATIONS` | Incoming doorbell ring alerts and foreground service status notification. |
| `USE_FULL_SCREEN_INTENT`, `MANAGE_OWN_CALLS`, `VIBRATE`, `SYSTEM_ALERT_WINDOW` | Show incoming doorbell calls over the lock screen and handle call actions reliably. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_DATA_SYNC`, `FOREGROUND_SERVICE_MICROPHONE`, `FOREGROUND_SERVICE_PHONE_CALL`, `FOREGROUND_SERVICE_SPECIAL_USE` | Keep local ring listeners (`MQTT` / `ntfy` / `ONVIF` / `SIP`), active calls, and microphone uplinks alive reliably in the background. |
| `RECEIVE_BOOT_COMPLETED`, `WAKE_LOCK`, `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Restart ring listeners after reboot and prevent OS Doze from delaying urgent doorbell calls. |
| `USE_BIOMETRIC`, `USE_FINGERPRINT` | Optional local biometric lock for the app and door-unlock action (processed strictly on-device by Android). |
| `com.android.vending.BILLING` | Future commercial license/purchase handling via Google Play. |

### Package Visibility (`<queries>`)

vido does **not** use `QUERY_ALL_PACKAGES` and does **not** use `REQUEST_INSTALL_PACKAGES` in Google Play release builds.  
It only queries these explicit VPN client packages and the UnifiedPush intent to help you detect installed VPNs and push distributors:

- `com.tailscale.ipn` (Tailscale)
- `com.wireguard.android`, `com.zaneschepke.wireguardautotunnel` (WireGuard)
- `io.netbird.client` (NetBird)
- `com.zerotier.one` (ZeroTier)
- `net.openvpn.openvpn`, `de.blinkt.openvpn` (OpenVPN)
- `org.unifiedpush.android.distributor.REGISTER` (UnifiedPush)

---

## 4. Third-Party Services You Choose to Connect

If you configure optional integrations — such as Frigate NVR, Mosquitto MQTT, a self-hosted `ntfy` server, a VPN app, Home Assistant, Shelly, ESPHome, or your own NAS/S3 storage — data flows directly between your device and those endpoints under the privacy terms of the services you control.

---

## 5. Data Retention & Deletion

Because FOXWAY Software does not store your personal data or camera media on its servers, you have full control at all times:

- Delete individual recordings or devices directly in vido.
- Erase all app data and local secrets via **Settings & Management → System & Diagnostics → Reset App (Erase All Settings)** or by uninstalling vido.

---

## 6. Children's Privacy

vido is a home-utility application not directed at children under 13 (or the applicable age of digital consent in your country).

---

## 7. Contact

For privacy questions or requests, contact:

**FOXWAY Software**  
Email: info@foxway.nl  
Website: https://foxway.nl
