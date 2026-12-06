[<- Back to CAS Overview](../README.md) | [Server Admin Panel](server-admin-panel.md) | [Laptop Recorder GUI](laptop-recorder.md) | **Android NFC Recorder**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="340">
  </picture>
</p>

<p align="center">
  <img src="../assets/laptop/cas-recorder-logo.png" alt="CAS Android NFC Recorder Logo" width="88">
</p>

<h1 align="center">CAS Android NFC Recorder</h1>

<p align="center">
  <strong>Turn NFC-enabled Android phones into rapid, tamper-resistant campus gate checkpoints with zero internet dependency.</strong>
</p>

<p align="center">
  <img alt="Platform: Android 8.0+ (Kotlin + Compose)" src="https://img.shields.io/badge/Platform-Android%208.0%2B%20(Kotlin%20%2B%20Compose)-0A0A0A?style=for-the-badge">
  <img alt="Capture: 13.56 MHz NFC + CameraX QR" src="https://img.shields.io/badge/Capture-13.56%20MHz%20NFC%20%2B%20CameraX%20QR-52525B?style=for-the-badge">
  <img alt="Status: Testing Phase (Pricing Not Final)" src="https://img.shields.io/badge/Status-Testing%20Phase%20(Pricing%20Not%20Final)-EA580C?style=for-the-badge">
</p>

> **Testing Phase Notice:** CAS is currently in pre-release testing ahead of campus pilot validation. Commercial pricing is **not final yet**. Source code and compiled APKs are proprietary and are not publicly distributed.

---

## Built for High-Speed Queues & Roaming Officers

Lines move fastest when marshals can walk the queue with a phone in hand. **CAS Android NFC Recorder** reads standard `13.56 MHz` Mifare student IDs straight against the back of the phone, scans Temporary QR passes via CameraX, and keeps every transaction locked to the local CAS Server.

| Capability Area | Operational Features |
| :--- | :--- |
| **Rapid 13.56 MHz NFC Capture** | Uses `NfcAdapter.enableReaderMode` for fast Mifare Classic and Ultralight card taps, updating the result card immediately for the next student in line. |
| **CameraX Temp Digital QR & Manual Guard** | Built-in CameraX + ZXing QR scanner for senior students carrying server-issued Temporary QRs, plus the 3-Tier Manual ID Override Gate. |
| **One-Time Cryptographic Pairing** | Pair a device in seconds by scanning the Admin's `CAS_PAIR_V2` QR or typing an 8-digit code. Device bearer tokens are sealed inside **AndroidKeyStore (AES-GCM)**. |
| **Process-Pinned Local Wi-Fi Lock** | Binds app sockets strictly to `TRANSPORT_WIFI` so Android never stalls or drops local server traffic even when mobile data is left turned on. |
| **Officer Scope & Biometric Gate** | Enforces `NO LOCK` (campus-wide SSC recorders) or `DEPARTMENT LOCK` (college-scoped officers), with optional biometric officer confirmation and Light/Dark themes. |
| **Fail-Closed Disconnected Lock** | Monitors real-time SignalR `/hubs/cas` and server clock pulses; if the host stops or disconnects, scanning locks cleanly with zero unverified local buffering. |

---

## Mobile Screen Showcase

<table>
  <thead>
    <tr>
      <th width="25%" align="center">Scan Main (Light)</th>
      <th width="25%" align="center">Scan Main (Dark)</th>
      <th width="25%" align="center">Event & Dynamic Logs</th>
      <th width="25%" align="center">Settings & Pairing</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <img src="../assets/android/android-scan-light.png" alt="CAS Android Scan Main Light Mode" width="215">
      </td>
      <td align="center" valign="top">
        <img src="../assets/android/android-scan-dark.png" alt="CAS Android Scan Main Dark Mode" width="215">
      </td>
      <td align="center" valign="top">
        <img src="../assets/android/android-events.png" alt="CAS Android Event and Dynamic Logs" width="215">
      </td>
      <td align="center" valign="top">
        <img src="../assets/android/android-settings-pairing.png" alt="CAS Android Settings and Pairing" width="215">
      </td>
    </tr>
    <tr>
      <td valign="top">
        <sub>Tap 13.56 MHz IDs, launch CameraX Temp QR, or use 3-Tier Manual Guard with live server status.</sub>
      </td>
      <td valign="top">
        <sub>High-contrast dark mode designed for shaded auditoriums and evening cultural assemblies.</sub>
      </td>
      <td valign="top">
        <sub>Inspect the active event, multi-day dynamic IN/OUT slots, grace windows, and live tap counters.</sub>
      </td>
      <td valign="top">
        <sub>Scan one-time pairing QR, enforce Wi-Fi Hotspot pinning, view officer scope, and test latency.</sub>
      </td>
    </tr>
  </tbody>
</table>

*(All screenshots display synthetic test data. Screens also adapt automatically to 840dp+ tablets with a navigation rail.)*

---

## Mobile Requirements (Target Environment)

- **Operating System:** Android 8.0 (API 26) or newer
- **Hardware:** Built-in `13.56 MHz` NFC chip (or USB CCID reader) + rear camera for QR pairing and Temporary QR scanning
- **Network:** Local Wi-Fi router or CAS Server Windows Mobile Hotspot (zero cellular internet required)

---

## Explore Other CAS Platforms

- [CAS Overview](../README.md)
- [<- CAS Server Admin Panel](server-admin-panel.md)
- [<- CAS Laptop Recorder GUI](laptop-recorder.md)
- Interested in a campus pilot? Open an inquiry in [GitHub Issues](https://github.com/ba1z3r-studio/CAS-Showcase/issues).

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
