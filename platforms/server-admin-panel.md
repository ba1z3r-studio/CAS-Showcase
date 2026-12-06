[<- Back to CAS Overview](../README.md) | **Server Admin Panel** | [Laptop Recorder GUI](laptop-recorder.md) | [Android NFC Recorder](android-nfc-recorder.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="340">
  </picture>
</p>

<p align="center">
  <img src="../assets/server/cas-server-logo.png" alt="CAS Server Admin Panel Logo" width="88">
</p>

<h1 align="center">CAS Server Admin Panel</h1>

<p align="center">
  <strong>The central Windows host control room for campus rosters, live gate orchestration, clearance exports, and encrypted local backups.</strong>
</p>

<p align="center">
  <img alt="Platform: Windows 10/11 x64" src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0A0A0A?style=for-the-badge">
  <img alt="Stack: .NET 10 WPF + PostgreSQL 16" src="https://img.shields.io/badge/Stack-.NET%2010%20WPF%20%2B%20PostgreSQL%2016-52525B?style=for-the-badge">
  <img alt="Status: Testing Phase (Pricing Not Final)" src="https://img.shields.io/badge/Status-Testing%20Phase%20(Pricing%20Not%20Final)-EA580C?style=for-the-badge">
</p>

> **Testing Phase Notice:** CAS is currently in pre-release testing ahead of campus pilot validation. Commercial pricing is **not final yet**. Source code and compiled binaries are proprietary and are not publicly distributed.

---

## What the Server Admin Panel Controls

The **CAS Server Admin Panel** runs directly on the organizer's host laptop or desktop. It embeds the local Kestrel HTTP API, SignalR real-time hub, mDNS broadcaster, and PostgreSQL 16 database manager, so your event stays self-contained inside the venue.

| Capability Area | Operational Features |
| :--- | :--- |
| **Live Recording Gate & Muster** | Manual Start/Stop gate controls (`F9` emergency stop), active recorder monitor, 15-minute arrival surge chart, department turnout breakdown, and live scan stream. |
| **Multi-Day Event Calendar** | Configure custom `N` daily IN/OUT log slots (or 2-log / 4-log / 5-log presets), grace windows, and single-active-event locking across all paired gates. |
| **Roster & Credential Authority** | CSV roster import with duplicate detection, physical 13.56 MHz NFC card binding (locked strictly to the Admin host), lost-card blacklisting (`LOCKED_LOST`), and Temporary Digital QR issuance. |
| **Clearance, Excuses & Appeals** | Automated semester clearance computation (`CLEARED`, `INCOMPLETE`, `NO ATTENDANCE`), documented excuse overrides, and student appeal handling. |
| **Verified Reports & Certificates** | One-click exports to formatted Semester Clearance `.xlsx`, PDF, and CSV, plus batch A4 PDF event certificates stamped with verifiable QR codes. |
| **Tamper-Evident Security & Backups** | Append-only SHA-256 scan and admin audit ledger, role-based staff accounts, Windows Hello support, Windows Mobile Hotspot QR connect, optional Student Portal (`/portal`), and AES-256 encrypted `.casenc` database backups with USB mirroring. |

---

## Screen Showcase

### 1. Live Recording Gate & Venue Muster Dashboard
Monitor gate status, department turnout percentages, 15-minute arrival surges, active connected recorders, and incoming scans in real time.

![CAS Server Live Recording Gate Dashboard](../assets/server/server-dashboard-dark.png)

### 2. Multi-Day Attendance Calendar & Dynamic Log Slots
Build multi-day event schedules with custom IN/OUT gates, grace periods, and live gate controls that synchronize instantly across every paired phone and laptop.

![CAS Server Attendance Calendar](../assets/server/server-calendar-dark.png)

### 3. Attendance Reports, Semester Clearance & Excuse Overrides
Track semester clearance status across events, review student appeals, record documented excuse overrides into the immutable audit ledger, and export `.xlsx`, PDF, or CSV reports.

![CAS Server Semester Clearance Reports](../assets/server/server-reports-clearance.png)

### 4. QR-Verified Event Certificates
Generate landscape A4 PDF participation certificates in batch, queue email dispatches when an outbox is configured, and verify any certificate code offline via the built-in QR verifier.

![CAS Server Event Certificates](../assets/server/server-certificates-dark.png)

### 5. Zero-Internet Hotspot Wi-Fi Quick Connect
Start a local Windows Mobile Hotspot directly from the server and let gate staff connect in one scan, with optional access to the embedded local Student Portal (`/portal`).

<p align="center">
  <img src="../assets/server/server-hotspot-qr.png" alt="CAS Server Hotspot Wi-Fi Quick Connect QR" width="340">
</p>

### 6. AES-256 Encrypted Backups & USB Mirroring
Protect campus attendance records against hardware mishaps with SHA-256 verified `pg_dump` archives, optional AES-256 `.casenc` passphrase encryption, and automatic USB drive mirroring.

![CAS Server Backup and Recovery](../assets/server/server-backups-recovery.png)

*(All screenshots display synthetic test data.)*

---

## Host Requirements (Target Environment)

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Runtime:** Self-contained `.NET 10` WPF desktop application + local PostgreSQL 16
- **Network:** Standard gigabit Ethernet router (for 10+ concurrent recorders) or built-in Windows Mobile Hotspot (for compact venues)
- **Optional Peripherals:** USB 13.56 MHz NFC reader (for card binding at the Admin desk), USB flash drive for mirrored backups

---

## Explore Other CAS Platforms

- [CAS Overview](../README.md)
- [CAS Laptop Recorder GUI ->](laptop-recorder.md)
- [CAS Android NFC Recorder ->](android-nfc-recorder.md)
- Interested in a campus pilot? Open an inquiry in [GitHub Issues](https://github.com/ba1z3r-studio/CAS-Showcase/issues).

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
