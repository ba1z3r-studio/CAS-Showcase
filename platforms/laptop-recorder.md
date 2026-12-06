[<- Back to CAS Overview](../README.md) | [Server Admin Panel](server-admin-panel.md) | **Laptop Recorder GUI** | [Android NFC Recorder](android-nfc-recorder.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="340">
  </picture>
</p>

<p align="center">
  <img src="../assets/laptop/cas-recorder-logo.png" alt="CAS Laptop Recorder Logo" width="88">
</p>

<h1 align="center">CAS Laptop Recorder GUI</h1>

<p align="center">
  <strong>High-throughput Windows desktop gate station with USB NFC, webcam QR scanning, and fail-closed server validation.</strong>
</p>

<p align="center">
  <img alt="Platform: Windows 10/11 x64" src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0A0A0A?style=for-the-badge">
  <img alt="Hardware: USB 13.56 MHz NFC + Webcam" src="https://img.shields.io/badge/Hardware-USB%2013.56%20MHz%20NFC%20%2B%20Webcam-52525B?style=for-the-badge">
  <img alt="Status: Testing Phase (Pricing Not Final)" src="https://img.shields.io/badge/Status-Testing%20Phase%20(Pricing%20Not%20Final)-EA580C?style=for-the-badge">
</p>

> **Testing Phase Notice:** CAS is currently in pre-release testing ahead of campus pilot validation. Commercial pricing is **not final yet**. Source code and compiled binaries are proprietary and are not publicly distributed.

---

## Built for Seated Check-In Desks & Main Venue Gates

When a main auditorium or gymnasium table needs fast, continuous check-in on a larger screen, **CAS Laptop Recorder GUI** turns any Windows laptop into a locked-down gate terminal connected directly to the local CAS Server.

| Capability Area | Operational Features |
| :--- | :--- |
| **Dual USB 13.56 MHz NFC Modes** | Works natively with **PC/SC (`winscard.dll`)** smart-card readers and **USB HID Keyboard-Wedge** readers, normalizing raw Hex or 10-digit decimal UIDs automatically. |
| **Webcam & File Temporary QR** | Scans official `cas:v2:` Temporary Digital QR passes via any built-in or external USB webcam (DirectShow + ZXing.Net) or image file fallback. |
| **3-Tier Manual Guard (`F2`)** | Keyboard shortcut for rapid manual Student ID entry when permitted by policy: direct entry for 1st-year/transferee students, mandatory reason logging for 2nd-year+ damaged IDs, and Temporary QR enforcement for lost/missing IDs. |
| **Zero-Config Discovery & Pairing** | Finds the local host automatically via `_cas-server._tcp.local.` mDNS, pairs via 8-digit code or `CAS_PAIR_V2` QR, and seals device credentials inside **Windows DPAPI**. |
| **Fail-Closed Safety Lock** | Stores zero unverified offline scan queues locally. If the SignalR link or server heartbeat drops, the station locks cleanly into `STANDBY` so unvalidated scans are never accepted silently. |
| **Read-Only Policy Inspection** | Gate officers can verify a student's masked card UID and credential status without ever gaining permission to re-bind cards (card binding stays locked to the Server Admin Panel). |

---

## Screen Showcase

### 1. Main Scan Station (13.56 MHz NFC, Webcam QR & F2 Manual)
Switch between USB NFC tap capture, live webcam QR scanning, and F2 manual override while watching the live server gate state and recent confirmed scans side by side.

![CAS Laptop Recorder Main Scan Station](../assets/laptop/laptop-scan-station.png)

### 2. Server Link, Uplink Health & Live Confirmed Feed
Inspect active LAN/Hotspot endpoint latency, SignalR uplink state, and filter today's server-confirmed scans by `All`, `Present`, `Late`, or `Rejected`.

![CAS Laptop Recorder Connection and Live Feed](../assets/laptop/laptop-connection-feed.png)

### 3. Synchronized Event & Dynamic Log Schedule
View the active campus event's multi-day IN/OUT slots, grace windows, tapped counts, and Admin gate status in real time without manual schedule imports.

![CAS Laptop Recorder Event Calendar](../assets/laptop/laptop-event-calendar.png)

*(All screenshots display synthetic test data.)*

---

## Station Requirements (Target Environment)

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Runtime:** Self-contained `.NET 10` WPF desktop client
- **Supported Peripherals:** Standard `13.56 MHz` Mifare/ISO-14443 USB reader (PC/SC or HID wedge) and standard UVC/built-in webcam
- **Network:** Connected to the same local Ethernet router or Windows Mobile Hotspot as the CAS Server Admin Panel

---

## Explore Other CAS Platforms

- [CAS Overview](../README.md)
- [<- CAS Server Admin Panel](server-admin-panel.md)
- [CAS Android NFC Recorder ->](android-nfc-recorder.md)
- Interested in a campus pilot? Open an inquiry in [GitHub Issues](https://github.com/ba1z3r-studio/CAS-Showcase/issues).

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
