<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="assets/ba1z3r-logo-horizontal-light.svg" width="380">
  </picture>
</p>

<h1 align="center">CAS — College Attendance System</h1>

<p align="center">
  <strong>Offline-first, pay-once campus attendance software built for real-world operations.</strong>
</p>

<p align="center">
  <img alt="Status: Pre-Release / Campus Pilot" src="https://img.shields.io/badge/Status-Pre--Release%20%2F%20Campus%20Pilot-EA580C?style=for-the-badge">
  <img alt="Architecture: 100% Offline LAN" src="https://img.shields.io/badge/Architecture-100%25%20Offline%20LAN-0A0A0A?style=for-the-badge">
  <img alt="License: Proprietary One-Time Perpetual" src="https://img.shields.io/badge/License-Proprietary%20(One--Time%20Perpetual)-52525B?style=for-the-badge">
</p>

> **Public Showcase Only:** This repository presents the product overview, architecture, and verified UI previews of **CAS**. Source code and compiled installers are proprietary and are **not** publicly distributed.

---

## Overview

**CAS (College Attendance System)** is a multi-platform, zero-internet attendance platform engineered by **BA1Z3R Digital Studio** for colleges, universities, Student Councils (SSC/USG), and large campus assemblies.

Unlike cloud attendance portals that stall inside concrete campus gymnasiums and charge recurring per-student subscriptions every semester, CAS runs **100% offline on local school hardware**—and is licensed as **one-time perpetual software (`v1.x`)**.

---

## 3-App Offline Ecosystem

<p align="center">
  <img src="assets/cas-server-logo.png" alt="CAS Server Admin Panel Logo" width="84">&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="assets/cas-recorder-logo.png" alt="CAS Recorder Logo" width="84">
</p>

| Application | Platform | Role |
| :--- | :--- | :--- |
| **CAS Server Admin Panel** | Windows Desktop (WPF + Embedded Local Server + PostgreSQL) | Central campus host: roster management, multi-day events & dynamic log slots, real-time venue muster charts, SHA-256 tamper-evident audit ledger, semester clearance exports (`.xlsx` / PDF / CSV), and encrypted offline backups. |
| **CAS Android NFC Recorder** | Android (Kotlin + Jetpack Compose) | Mobile gate checkpoint: `13.56 MHz` NFC ID tap, Camera QR fallback, 3-Tier Manual Entry Guard, and instant Hotspot Wi-Fi QR pairing. |
| **CAS Laptop Recorder GUI** | Windows Desktop (WPF) | Desk checkpoint: USB PC/SC & HID NFC reader support, webcam QR scanning, mDNS auto-discovery, and fail-closed disconnected safety lock. |

---

## Key Capabilities

- **Zero-Internet Campus Reliability:** Operates over a local Ethernet router or Windows Mobile Hotspot—no cloud outage can halt a campus assembly.
- **Fast Multi-Gate Recording:** Concurrent Android NFC phones and Windows laptops sync scans in real time over local SignalR with atomic duplicate and policy validation.
- **Tamper-Evident Audit & Clearance:** Append-only SHA-256 audit log, structured excuse/appeal overrides, and one-click semester clearance spreadsheets and reports.
- **Privacy by Design (RA 10173 Aligned):** Student rosters and attendance records remain strictly on the institution's own machine—never uploaded to third-party cloud servers.
- **Zero Subscription Lock-In:** Planned as a **one-time perpetual campus license (`v1.x`)** with optional hardware-locked 7-day campus pilot evaluation.

---

## UI Previews

### Server Admin Panel — Live Recording Gate & Venue Muster (Dark Mode)
![CAS Server Admin Panel Dashboard](assets/cas-dashboard-dark.png)

### Attendance Reports & Semester Clearance (Light Mode)
![CAS Semester Clearance Reports](assets/cas-reports-clearance.png)

### Laptop Recorder Station — Server Link & Live Confirmed Feed
![CAS Laptop Recorder Station](assets/cas-laptop-recorder.png)

### Zero-Internet Hotspot Wi-Fi Quick Connect
<p align="center">
  <img src="assets/cas-hotspot-qr.png" alt="CAS Hotspot Wi-Fi QR Quick Connect" width="360">
</p>

*(All screenshots display synthetic test data.)*

---

## Commercial Status & Licensing

- **Current Stage:** Pre-Release — preparing for institutional **Campus Pilot** validation.
- **Licensing Model:** **One-Time Perpetual Campus License (`v1.x`)** — pay once, own your `v1.x` deployment with zero monthly or per-student fees.
- **Availability:** Software builds and licenses will be issued directly to institutions upon commercial release.

### Inquiries & Campus Pilot Requests
Interested in a campus demo, institutional pricing, or joining the upcoming **7-Day Campus Pilot**?
- Open an inquiry in [GitHub Issues](https://github.com/ba1z3r-studio/CAS-Showcase/issues) and we will respond directly.

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
