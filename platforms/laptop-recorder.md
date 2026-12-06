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
  <strong>Full 5-screen tour of the Windows desktop gate station: USB 13.56 MHz NFC, webcam Temporary QR, F2 manual guard, and fail-closed server validation.</strong>
</p>

<p align="center">
  <img alt="Platform: Windows 10/11 x64" src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0A0A0A?style=for-the-badge">
  <img alt="Hardware: USB 13.56 MHz NFC + Webcam" src="https://img.shields.io/badge/Hardware-USB%2013.56%20MHz%20NFC%20%2B%20Webcam-52525B?style=for-the-badge">
  <img alt="Status: Testing Phase (Pricing Not Final)" src="https://img.shields.io/badge/Status-Testing%20Phase%20(Pricing%20Not%20Final)-EA580C?style=for-the-badge">
</p>

> **Testing Phase Notice:** CAS is currently in pre-release testing ahead of campus pilot validation. Commercial pricing is **not final yet**. All screenshots below show the actual running WPF application window with synthetic sample data; source code and compiled binaries are proprietary.

---

## Screen-by-Screen Tour (All 5 Desktop Gate Views)

### 1. Main Scan Station (USB NFC, Webcam QR & F2 Manual)
Built for high-speed table check-in. Officers switch cleanly between **13.56 MHz NFC**, **Webcam Temp QR**, and **Manual ID (F2)** while watching the active server gate banner, live latency, recent confirmed results, and today's status counters in the bottom bar.

![CAS Laptop Recorder Main Scan Station](../assets/laptop/01-scan-station.png)

### 2. Connection Telemetry & Live Confirmed Feed
Monitors server endpoint health, dual LAN/Hotspot uplink mode, heartbeat latency, and streams every server-confirmed scan at the gate with instant filters for `All`, `Present`, `Late`, and `Rejected`.

![CAS Laptop Recorder Connection and Live Feed](../assets/laptop/02-connection-feed.png)

### 3. Synchronized Event & Dynamic Log Calendar
Displays the active multi-day campus event schedule, IN/OUT slot windows, grace durations, live Admin gate status (`ACTIVE`, `STANDBY`, `STOPPED`), and tap counts synced directly from the host.

![CAS Laptop Recorder Event Calendar](../assets/laptop/03-event-calendar.png)

### 4. Read-Only Card Policy & Student Roster Lookup
Lets gate staff look up a Student Number or tap an NFC card to verify enrollment status, bound card mask, and `ID_PRESENT` / `NO_ID_YET` / `MISSING_ID` eligibility rules without granting permission to alter card bindings.

![CAS Laptop Recorder Card Policy and Lookup](../assets/laptop/04-card-policy-lookup.png)

### 5. Settings, One-Time Pairing & Hardware Diagnostics
Auto-discovers the local CAS Server over mDNS (`_cas-server._tcp.local.`), claims one-time pairing codes or pairing QRs via webcam/image, seals credentials with Windows DPAPI, and tests USB PC/SC readers, HID byte order, and webcams.

![CAS Laptop Recorder Settings and Diagnostics](../assets/laptop/05-settings-diagnostics.png)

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
