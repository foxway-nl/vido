---
title: Backup, Privacy & Security
description: How vido protects your credentials with SecureVault, encrypts configuration backups with AES-256-GCM, and sanitizes diagnostic reports before sharing.
---

# Backup, Privacy & Security

**vido** is designed so you stay the sole owner of your cameras, credentials, and recordings.

---

## 1. Local Credential Protection (`SecureVault`)

All sensitive fields are stored encrypted on-device using Android Keystore-backed storage (**SecureVault**):

- Camera RTSP usernames and passwords
- Frigate, MQTT, and `ntfy` Bearer tokens / passwords
- ONVIF and SIP passwords
- Door-opener tokens and credentials
- Two-way Audio WebSocket Bearer tokens

---

## 2. Encrypted Configuration Backups (`AES-256-GCM`)

Under **Settings & Management → Storage & Backup**, you can export and import a full encrypted backup of your setup:

- Protected with **PBKDF2WithHmacSHA256 + AES-256-GCM** using a password you choose.
- Includes devices, active VPN profile configs, MQTT/`ntfy` settings, door-opener configs, ONVIF/SIP configs, WebSocket talkback URLs/tokens, audio profile, and your configured hardware test tone frequency.
- Store exported backup files safely; FOXWAY Software cannot recover a forgotten backup password.

---

## 3. Storage & Retention

- Configure local clip retention limits in **Storage & Backup** — older clips are rotated automatically while **favorites are protected**.
- Optionally configure external self-hosted storage (**SMB/NAS**, **SFTP**, **WebDAV**, or **S3-compatible**).

---

## 4. Sanitized Diagnostic Reports

When troubleshooting, open **System & Diagnostics → Diagnostic Log**. Before you copy or share a report, vido's sanitizer automatically masks:

- Passwords, Bearer tokens, and API secrets
- `ws://` / `wss://` and `http://` / `https://` URLs with embedded credentials or private hosts
- Private IP addresses and internal hostnames

For full privacy details, see the [Privacy Policy](privacy.md).
