<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="assets/brand/ba1z3r-logo-horizontal-light.svg" width="380">
  </picture>
</p>

<h1 align="center">CAS: College Attendance System</h1>

<p align="center">
  <strong>Run multi-day campus attendance with zero internet, zero rented kiosks, and zero monthly fees.</strong>
</p>

<p align="center">
  <img alt="Status: Testing Phase (Pricing Not Final)" src="https://img.shields.io/badge/Status-Testing%20Phase%20(Pricing%20Not%20Final)-EA580C?style=for-the-badge">
  <img alt="Architecture: 100% Offline LAN" src="https://img.shields.io/badge/Architecture-100%25%20Offline%20LAN-0A0A0A?style=for-the-badge">
  <img alt="Model: One-Time Perpetual (v1.x)" src="https://img.shields.io/badge/Model-One--Time%20Perpetual%20(v1.x)-52525B?style=for-the-badge">
</p>

> **Testing Phase & Showcase Notice:** CAS is currently in its **Testing Phase** ahead of campus pilot validation. **Commercial pricing is not final yet** and will be published under a one-time perpetual `v1.x` institutional license model once testing is complete. This repository is a public product showcase only: source code and compiled installers are proprietary and are not publicly distributed.

---

## Built for Real Campus Venues

School gyms, open fields, and multi-building assemblies routinely lose mobile signal right when thousands of students arrive at the gates. Cloud attendance apps stall, and dedicated turnstile kiosks cost hundreds of thousands of pesos.

**CAS** runs on the Windows laptops and NFC-enabled Android phones your school or student council already owns. One host PC manages the official roster, event gates, and reports over a local router or Windows Mobile Hotspot, while gate recorders sync every tap in real time.

---

## Explore by Platform

Click any platform below for a full screen-by-screen tour of the actual running software:

<table>
  <thead>
    <tr>
      <th width="33%" align="center">CAS Server Admin Panel</th>
      <th width="33%" align="center">CAS Laptop Recorder GUI</th>
      <th width="33%" align="center">CAS Android NFC Recorder</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">
        <img src="assets/server/cas-server-logo.png" alt="CAS Server Admin Panel Logo" width="84"><br><br>
        <strong>Windows Host Control Room</strong><br>
        <sub>.NET 10 WPF + Local Server + PostgreSQL 16<br>14 Real Screens Documented</sub>
      </td>
      <td align="center">
        <img src="assets/laptop/cas-recorder-logo.png" alt="CAS Laptop Recorder Logo" width="84"><br><br>
        <strong>Windows Desktop Gate Station</strong><br>
        <sub>.NET 10 WPF + USB NFC + Webcam QR<br>5 Real Screens Documented</sub>
      </td>
      <td align="center">
        <img src="assets/laptop/cas-recorder-logo.png" alt="CAS Android NFC Recorder Logo" width="84"><br><br>
        <strong>Mobile NFC Gate Checkpoint</strong><br>
        <sub>Kotlin + Jetpack Compose + 13.56 MHz NFC<br>7 Real Screens Documented</sub>
      </td>
    </tr>
    <tr>
      <td valign="top">
        Guided setup, role-based sign in, live venue muster dashboard, multi-day dynamic IN/OUT slots, CSV roster &amp; card binding, Temporary QR passes, semester clearance <code>.xlsx</code>, QR PDF certificates, SHA-256 audit chain, and AES-256 backups.
      </td>
      <td valign="top">
        Dedicated gate desk software supporting USB PC/SC and HID 13.56 MHz card readers, webcam Temporary QR scanning, F2 manual guard, mDNS auto-discovery, and fail-closed safety locks.
      </td>
      <td valign="top">
        Turn any NFC Android phone into a rapid gate scanner. Supports phone-back 13.56 MHz taps, CameraX Temp QR, Android Keystore pairing, Wi-Fi Hotspot pinning, and department officer locks.
      </td>
    </tr>
    <tr>
      <td align="center">
        <strong><a href="platforms/server-admin-panel.md">View All 14 Server Screens -></a></strong>
      </td>
      <td align="center">
        <strong><a href="platforms/laptop-recorder.md">View All 5 Laptop Screens -></a></strong>
      </td>
      <td align="center">
        <strong><a href="platforms/android-nfc-recorder.md">View All 7 Android Screens -></a></strong>
      </td>
    </tr>
  </tbody>
</table>

---

## 3-Platform Live UI Preview

Every screenshot below is captured directly from the actual application windows (no design mockups):

<table>
  <tr>
    <td align="center" width="39%">
      <a href="platforms/server-admin-panel.md">
        <img src="assets/server/03-dashboard-dark.png" alt="CAS Server Admin Panel Live Window" width="100%">
      </a><br>
      <sub><strong>Server Admin Panel</strong>: Live Gate, Turnout &amp; Scan Stream</sub>
    </td>
    <td align="center" width="39%">
      <a href="platforms/laptop-recorder.md">
        <img src="assets/laptop/01-scan-station.png" alt="CAS Laptop Recorder Live Window" width="100%">
      </a><br>
      <sub><strong>Laptop Recorder GUI</strong>: USB NFC, Webcam QR &amp; F2 Desk</sub>
    </td>
    <td align="center" width="22%">
      <a href="platforms/android-nfc-recorder.md">
        <img src="assets/android/02-scan-dark.png" alt="CAS Android NFC Recorder Live Phone Screen" width="150">
      </a><br>
      <sub><strong>Android NFC Recorder</strong>: Mobile 13.56 MHz Tap</sub>
    </td>
  </tr>
</table>

*(All screenshots display synthetic test data.)*

---

## Why Campuses Switch to CAS

| Capability | Cloud Per-Student SaaS | Proprietary Turnstiles / Kiosks | CAS (BA1Z3R Digital Studio) |
| :--- | :--- | :--- | :--- |
| **Offline Campus Gym Operation** | Fails without reliable internet | Local or vendor-locked | **100% offline over local LAN or Hotspot** |
| **Hardware Needed** | Internet + laptops/phones | Specialized vendor kiosks | **Standard Windows PCs + NFC Android phones** |
| **Billing Structure** | Recurring monthly or per-student fees | High hardware CapEx + maintenance contracts | **Planned One-Time Perpetual License (`v1.x`)** |
| **Data Ownership (RA 10173)** | Stored on third-party cloud servers | Often vendor-managed | **Stays strictly on school-owned hardware** |
| **Audit & Clearance Output** | Varies by portal tier | Raw tap logs only | **SHA-256 ledger, `.xlsx` clearance & QR PDFs** |

---

## How a Campus Event Runs

```mermaid
flowchart LR
    A["1. Server Admin Setup\nCSV Roster & Dynamic Slots"] --> B["2. One-Time Pairing QR\nLocal Router or Hotspot"]
    B --> C["3. Concurrent Gate Scans\nAndroid NFC + Laptop USB/QR"]
    C --> D["4. Verified Outputs\nClearance .xlsx & QR Certificates"]
```

1. **Setup:** The host PC imports the student roster via CSV, binds 13.56 MHz NFC IDs, and defines multi-day IN/OUT log slots with grace windows.
2. **Pair Recorders:** Gate officers scan a one-time cryptographic Pairing QR (or connect to the server's Hotspot QR) to bind each Android phone or laptop.
3. **Run Gates Live:** The Admin opens the Recording Gate manually. Connected recorders validate every NFC tap, Temporary QR, or tiered manual ID directly against the server in real time.
4. **Export Clearance:** Close the event to generate semester clearance `.xlsx` workbooks, process documented excuse overrides or appeals, issue QR-verifiable PDF certificates, and mirror AES-256 encrypted backups to USB.

---

## Testing Phase & Campus Pilot Inquiries

CAS is currently in its **Testing Phase**, and **commercial pricing is not final yet**.

Interested in testing CAS during your upcoming student assembly, department week, or campus pilot?
- Open a pilot inquiry in [GitHub Issues](https://github.com/ba1z3r-studio/CAS-Showcase/issues) and share your campus size and event schedule.

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
