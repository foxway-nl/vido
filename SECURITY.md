# Security Policy — vido

FOXWAY Software takes the security and privacy of **vido** users seriously. Because vido connects directly to cameras, door locks, and private servers on your local network, we follow strict transport and credential-storage rules.

## Supported Versions

| Release Track | Security Updates |
| :--- | :--- |
| Latest public beta (`v1.x-beta`) | Supported |
| Older beta builds | Please update to the latest beta release |

## Reporting a Vulnerability

Please **do not** disclose security vulnerabilities in public GitHub issues.

Report vulnerabilities privately to:

- **Email:** info@foxway.nl
- **Subject:** `[Security] vido — <short summary>`
- **Include:** app version, Android version, steps to reproduce, and impact.

We aim to acknowledge reports within **5 business days**.

## Security Architecture Highlights

- **Local-first credential storage:** Camera passwords, MQTT credentials, `ntfy` tokens, SIP passwords, ONVIF credentials, and door-unlock secrets are stored locally on your device using **SecureVault** (Android Keystore-backed encrypted storage).
- **Encrypted configuration backups:** Optional backups exported from **Storage & Backup** are encrypted using **PBKDF2WithHmacSHA256 + AES-256-GCM** with a user-chosen password.
- **Transport security:**
  - Plaintext `http://` and `ws://` connections are permitted strictly for private LAN, loopback, and private VPN ranges (e.g., RFC 1918 subnets, `*.local`, `100.64.0.0/10`, `*.ts.net`).
  - External/public endpoints require encrypted **`https://`** or **`wss://`**.
- **Two-step door unlock:** Smart-home and relay unlock buttons require two intentional taps (*Tap again to open*) within a short window to prevent accidental unlocks.
- **Sanitized diagnostics:** Diagnostic reports generated via **System & Diagnostics → Diagnostic Log** pass through a sanitizer that masks IP addresses, tokens, passwords, and WebSocket/HTTP URLs before you choose to share them.
- **Minimal Android visibility:** Release builds do **not** declare `QUERY_ALL_PACKAGES` or `REQUEST_INSTALL_PACKAGES`.

## Contact

FOXWAY Software — info@foxway.nl — https://foxway.nl
