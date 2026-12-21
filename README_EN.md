<p align="center">
  <img src="https://aka.doubaocdn.com/s/4xYIehB2yv" width="150" alt="ENVX-102 App Icon">
</p>

<h1 align="center">ENVX-102 Location Environment Simulator</h1>

<p align="center">
  <b>Android Mock Location · GPS Simulator · WiFi Scan Simulator · Cell &amp; Carrier Simulator · Bluetooth Environment Simulator</b>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/Platform-Android%2010%2B-3DDC84?logo=android&logoColor=white">
  <img alt="Framework" src="https://img.shields.io/badge/Root-LSPosed%20API%20102-5B5BF5">
  <img alt="Language" src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white">
  <img alt="Version" src="https://img.shields.io/badge/Version-1.0.0-1F6FEB">
</p>

<p align="center">
  <b>English</b> | <a href="README.md">简体中文</a>
</p>

<p align="center">
  <a href="https://aka.doubaocdn.com/s/XOvZzzUBjb"><b>⬇️ Download ENVX-102 v1.0.0 APK (about 3.6 MB)</b></a>
</p>

> **Download note**: Click the button above to download the APK directly. If it cannot be opened inside GitHub, open the link in a new browser tab. This repository currently hosts the project introduction and APK download; the source code is not public yet.
>
> **Language note**: The app UI is currently Simplified Chinese; multi-language UI support is planned. This English README is provided for international users.

---

## Introduction

**ENVX-102 Location Environment Simulator** is an Android testing and debugging tool for simulating complete location environments on your own devices and apps, including latitude/longitude, accuracy, altitude, speed, GPS satellite status, WiFi scan results, cell tower and carrier information, and Bluetooth name / paired devices.

It uses a **Root + LSPosed (libxposed API 102)** system-level hook and also provides a **no-root basic mode** using Android mock location. With the environment library, map picker, route simulation, per-app policies, and location history snapshots, it helps reproduce app behavior across cities, networks, and moving routes.

> This project is intended only for lawful software testing, development, QA, demos, and testing on devices you own. Do not use it for impersonation, evading platform rules, fraud, or any illegal activity.

---

## Features

### Location / GPS simulation
- Covers **GPS, Network, and Fused Location** results
- Editable latitude/longitude, accuracy, altitude, speed, and bearing
- Simulated GNSS satellite status and NMEA data
- Mock-location trace hiding option
- System-level `system_server` hook and in-app process hook

### Environment library & map picker
- Manage saved locations and preset cities, switch environments in one tap
- Pick points on a map and auto-generate matching WiFi / cell data
- Switch map and geocoding providers: AMap / Mapbox / OSM
- Import and export environments as JSON
- Location history snapshots with one-tap rollback

### WiFi, cell tower & carrier simulation
- Deterministic WiFi scan list generation per location (SSID / BSSID / signal level)
- GSM / LTE / 5G cell information with editable MCC / MNC / LAC / CID
- Carrier switching (China Mobile / Unicom / Telecom / Broadnet)
- Self-hosted cell database lookup and automatic contribution

### Bluetooth environment simulation
- Generate Bluetooth local name and paired devices from the active location
- Switch together with location / WiFi / cell environments

### Route simulation
- Create multi-point routes with speed and loop settings
- Simulated coordinates move along the route at the configured speed
- Useful for running, commuting, delivery, and navigation test scenarios

### Per-app policies
- Set spoof / passthrough per app
- Cell passthrough option for third-party geolocation services
- Hide mock-location traces option
- Force-stop and reopen the target app after changing policies

### Virtual media & EXIF
- Batch-select recent photos
- Rewrite capture time and GPS EXIF according to the active environment
- Uses the Android 11+ system media confirmation dialog

### Licensing & security hardening
- Account login / license code / expiry reminder / single-device binding
- Single-session enforcement
- APK signature integrity verification
- AES-256-GCM encrypted local license tokens via AndroidKeyStore
- R8 obfuscation, resource shrinking, and APK v3 signing

---

## Requirements

| Item | Requirement |
| --- | --- |
| Android | Android 10 or later (API 29+) |
| Basic mode | No root; uses system mock location |
| Full mode | Root + LSPosed compatible with libxposed API 102 |
| Scope | Select `android`, `system`, and target apps in LSPosed |
| Permissions | Location, phone state, Bluetooth, media access as needed |
| Network | Required for map picking, geocoding, and cell database updates |

---

## Quick Start

1. Install and sign in to ENVX-102.
2. Pick a location on the map, or choose a saved location / preset city from the environment library.
3. On the home screen, enable Location (GPS / Fused), WiFi scan, Cell / Carrier, and Bluetooth as needed.
4. Tap **Start Simulation** and wait until the status pill shows **Simulating**.
5. Force-stop and reopen the target app after switching environments or changing per-app policies.

---

## FAQ

### Is root required?
No for the basic mock-location mode. Full WiFi, cell/carrier, Bluetooth, and deep environment simulation require Root + LSPosed.

### Which Android versions are supported?
Android 10 and later (API 29+). Full features require Root and an LSPosed version compatible with libxposed API 102.

### Why does the target app not see the new location?
Check that the target app is enabled in LSPosed scope, set to **Spoof** inside ENVX-102, then force-stop and reopen it. Some apps may also require **Cell passthrough** or adjusting the hidden Mock trace option.

### Can mock location be detected?
Results depend on Android version, ROM, and the target app's detection logic. No guarantee of universal success or undetectability. Use only in lawful testing scenarios.

---

## Keywords

Android location simulator, Android mock location, fake GPS, GPS spoofer, location spoofer, LSPosed module, Xposed module, libxposed API 102, rooted Android location spoofing, WiFi scan simulator, WiFi spoofer, cell tower simulator, telephony operator simulator, Bluetooth environment simulator, route simulation, per-app location mock, mock location hider, location history, environment library, Android LBS testing tool, ENVX-102

---

## Version

- Current version: `v1.0.0` (Android build number `407`)
- Package: `com.vmock.envx102`
- Module framework: libxposed API 102 (LSPosed)
- APK SHA-256: `D7D3CF373E739DF1B45AD320D474873346DD3BD6639B33E1BEC57943C33B7B56`

---

## Disclaimer

- Use this tool only for lawful software testing, debugging, demos, and testing on devices you own.
- Do not use it for impersonation, evading platform rules, fraud, privacy violations, or any illegal activity.
- Simulation results depend on Android version, ROM, and target app detection. No guarantee of effectiveness or undetectability; users are responsible for their own use.
- Android, LSPosed, Xposed, AMap, Mapbox, and OpenStreetMap are trademarks of their respective owners.