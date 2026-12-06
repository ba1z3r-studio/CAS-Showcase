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
  <strong>Full 7-screen smartphone tour: rapid 13.56 MHz NFC tapping, CameraX Temporary QR, fail-closed safety locks, and local Wi-Fi Hotspot pinning.</strong>
</p>

<p align="center">
  <img alt="Platform: Android 8.0+ (Kotlin + Compose)" src="https://img.shields.io/badge/Platform-Android%208.0%2B%20(Kotlin%20%2B%20Compose)-0A0A0A?style=for-the-badge">
  <img alt="Capture: 13.56 MHz NFC + CameraX QR" src="https://img.shields.io/badge/Capture-13.56%20MHz%20NFC%20%2B%20CameraX%20QR-52525B?style=for-the-badge">
  <img alt="Status: Testing Phase (Pricing Not Final)" src="https://img.shields.io/badge/Status-Testing%20Phase%20(Pricing%20Not%20Final)-EA580C?style=for-the-badge">
</p>

> **Testing Phase Notice:** CAS is currently in pre-release testing ahead of campus pilot validation. Commercial pricing is **not final yet**. All screenshots below are rendered directly from the actual Jetpack Compose mobile UI at smartphone dimensions with synthetic sample data; source code and APKs are proprietary.

---

## Screen-by-Screen Tour (7 Real Mobile UI Views)

### Part A: Gate Scanning & Fail-Closed Protection

<table>
  <thead>
    <tr>
      <th width="25%" align="center">1. Scan Main (Light)</th>
      <th width="25%" align="center">2. Scan Main (Dark)</th>
      <th width="25%" align="center">3. Disconnected Safety Lock</th>
      <th width="25%" align="center">4. Connection &amp; Live Feed</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <img src="../assets/android/01-scan-light.png" alt="CAS Android Scan Main Light Mode" width="215">
      </td>
      <td align="center" valign="top">
        <img src="../assets/android/02-scan-dark.png" alt="CAS Android Scan Main Dark Mode" width="215">
      </td>
      <td align="center" valign="top">
        <img src="../assets/android/03-safety-lock.png" alt="CAS Android Disconnected Safety Lock" width="215">
      </td>
      <td align="center" valign="top">
        <img src="../assets/android/04-connection-feed.png" alt="CAS Android Connection and Live Feed" width="215">
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong>Rapid 13.56 MHz Tap:</strong> Hold any Mifare Classic/Ultralight student ID to the back of the phone, launch CameraX Temp QR, or use the 3-Tier Manual Gate.
      </td>
      <td valign="top">
        <strong>Auditorium &amp; Evening Mode:</strong> High-contrast dark theme keeps gate status and tap feedback legible during night events and dim gyms.
      </td>
      <td valign="top">
        <strong>Fail-Closed Anti-Spoof Lock:</strong> If the server connection or clock heartbeat drops for over 10 seconds, scanning pauses immediately with one-tap Reconnect and Hotspot QR recovery.
      </td>
      <td valign="top">
        <strong>Live Telemetry &amp; Feed:</strong> Shows mDNS endpoint resolution, 14 ms server latency, authoritative clock sync, and filterable scans (<code>All</code>, <code>NFC Tap</code>, <code>Temp QR</code>, <code>Manual</code>).
      </td>
    </tr>
  </tbody>
</table>

### Part B: Schedules, Policy Governance & Cryptographic Pairing

<table>
  <thead>
    <tr>
      <th width="33%" align="center">5. Event &amp; Dynamic Log Slots</th>
      <th width="33%" align="center">6. Card Policy &amp; Roster Lookup</th>
      <th width="33%" align="center">7. Settings, Pairing &amp; Scope</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" valign="top">
        <img src="../assets/android/05-events-slots.png" alt="CAS Android Event and Dynamic Logs" width="225">
      </td>
      <td align="center" valign="top">
        <img src="../assets/android/06-card-policy.png" alt="CAS Android Card Policy and Lookup" width="225">
      </td>
      <td align="center" valign="top">
        <img src="../assets/android/07-settings-pairing.png" alt="CAS Android Settings and Pairing" width="225">
      </td>
    </tr>
    <tr>
      <td valign="top">
        <strong>Single-Active-Event Lock:</strong> Displays the active multi-day event, department audience, configured IN/OUT log slots, grace windows, and live tap count synced from the server.
      </td>
      <td valign="top">
        <strong>Non-Committal Verification:</strong> Let marshals tap an ID card or search a Student Number to verify <code>ID_PRESENT</code> status or lost-card alerts without logging an attendance entry.
      </td>
      <td valign="top">
        <strong>Keystore Pairing &amp; Wi-Fi Pinning:</strong> Scan a one-time <code>CAS_PAIR_V2</code> QR, seal bearer tokens inside AndroidKeyStore, view <code>NO LOCK</code> / <code>DEPARTMENT LOCK</code> scope, and pin traffic to local Wi-Fi.
      </td>
    </tr>
  </tbody>
</table>

*(All screenshots display synthetic test data. The UI also adapts automatically to 840dp+ tablets with a side navigation rail.)*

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
