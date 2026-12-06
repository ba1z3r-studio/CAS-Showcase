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
  <strong>Full 14-screen tour of the Windows host control room: setup, roster authority, live gate monitoring, clearance exports, and encrypted local backups.</strong>
</p>

<p align="center">
  <img alt="Platform: Windows 10/11 x64" src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0A0A0A?style=for-the-badge">
  <img alt="Stack: .NET 10 WPF + PostgreSQL 16" src="https://img.shields.io/badge/Stack-.NET%2010%20WPF%20%2B%20PostgreSQL%2016-52525B?style=for-the-badge">
  <img alt="Status: Testing Phase (Pricing Not Final)" src="https://img.shields.io/badge/Status-Testing%20Phase%20(Pricing%20Not%20Final)-EA580C?style=for-the-badge">
</p>

> **Testing Phase Notice:** CAS is currently in pre-release testing ahead of campus pilot validation. Commercial pricing is **not final yet**. All screenshots below show the actual running WPF application window with synthetic sample data; source code and compiled installers are proprietary.

---

## Screen-by-Screen Tour (14 Real Application Views)

### 1. Guided First-Time Server Setup
Automatically detects the local PostgreSQL 16 service and walks IT staff or SSC officers through database and network configuration in two steps.

![CAS Server Setup Wizard](../assets/server/01-setup-wizard.png)

### 2. Role-Based Sign In & Windows Hello
Protects student rosters, attendance logs, and overrides behind Argon2id credentials with optional Windows Hello verification and scoped staff roles (`SuperAdmin`, `DepartmentDean`, `EventManager`, `Auditor`).

![CAS Server Admin Sign In](../assets/server/02-admin-login.png)

### 3. Live Recording Gate & Venue Muster Dashboard
Gives event leads full command during rush hour: manual Start/Stop (`F9`) gate controls, live inside-venue count, 6 status KPIs, department turnout percentages, 15-minute arrival surge bars, and real-time incoming scans.

![CAS Server Live Dashboard Dark Mode](../assets/server/03-dashboard-dark.png)

### 4. Events & Multi-Day Schedule Management
Organize single-day seminars or multi-day campus-wide assemblies, scope events to all students or selected departments, and lock one active event across every gate terminal.

![CAS Server Events and Schedule](../assets/server/04-events-schedule.png)

### 5. Attendance Calendar & Dynamic IN/OUT Slots
Define any number of daily check-in and dismissal gates (`2-Log`, `4-Log`, `5-Log` presets or custom windows), set grace minutes, and start or stop individual slots while synced recorders follow automatically.

![CAS Server Attendance Calendar](../assets/server/05-attendance-calendar.png)

### 6. Student Roster & Authoritative 13.56 MHz Card Binding
Import campus rosters via CSV, filter by year level or credential status, inspect records, and bind physical 13.56 MHz NFC ID cards exclusively from the Admin host so gate recorders can never silently swap student cards.

![CAS Server Students and Card Binding](../assets/server/06-students-binding.png)

### 7. Temporary Digital QR Pass Issuance
When a senior student loses or forgets a physical ID, lock the old card UID and issue an AES-256-GCM + HMAC signed Temporary QR pass with a strict expiry window, printable pass PDF, or PNG download.

![CAS Server Issue Temporary QR Pass](../assets/server/07-issue-temp-qr.png)

### 8. Edge Recorders, Pairing Keys & Dual-Uplink Control
Generate one-time 8-digit codes or `CAS_PAIR_V2` pairing QRs for Android phones and Windows laptops, enforce `NO LOCK` vs. `DEPT LOCK` scopes, ping terminals, and view live IP and last-seen heartbeats.

![CAS Server Recorders and Pairing](../assets/server/08-recorders-pairing.png)

### 9. Attendance Reports, Semester Clearance & Excuse Overrides
Compute `CLEARED`, `INCOMPLETE`, or `NO ATTENDANCE` across an entire semester, process student appeals or documented medical excuses into the immutable audit trail, and export formatted Excel `.xlsx`, PDF, or CSV reports.

![CAS Server Semester Clearance Reports](../assets/server/09-reports-clearance.png)

### 10. QR-Verified Event Certificates
Issue batch landscape A4 PDF participation certificates to eligible attendees and verify any certificate code offline via the built-in QR code lookup.

<p align="center">
  <img src="../assets/server/10-certificates-qr.png" alt="CAS Server Event Certificates Dialog" width="760">
</p>

### 11. Append-Only SHA-256 Audit & Scan Logs
Inspect every accepted, late, rejected, or overridden scan with device attribution, reason codes, CSV export, and one-click SHA-256 hash chain verification for transparent student council audits.

![CAS Server Audit and Scan Logs](../assets/server/11-audit-logs.png)

### 12. AES-256 Encrypted Backups & USB Mirroring
Create SHA-256 verified `pg_dump` or passphrase-protected `.casenc` backups and automatically mirror them to a removable USB flash drive before or after every assembly.

![CAS Server Backup and Recovery](../assets/server/12-backup-recovery.png)

### 13. Institution Settings, NFC Format & Staff RBAC
Configure Ethernet/Hotspot uplink mode, test 13.56 MHz UID byte order, manage school branding and signatories, configure staff role accounts, and toggle security policies from one structured sheet.

![CAS Server Settings and General Configuration](../assets/server/13-settings-branding.png)

### 14. Zero-Internet Mobile Hotspot Quick Connect
Start a built-in Windows Mobile Hotspot and display a single scannable Wi-Fi QR so paired recorders and optional local Student Portal (`/portal`) phones join with zero manual typing.

<p align="center">
  <img src="../assets/server/14-hotspot-qr.png" alt="CAS Server Hotspot Wi-Fi Quick Connect QR" width="350">
</p>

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
