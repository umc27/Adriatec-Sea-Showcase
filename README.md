# Adriatec Control Center

<p align="center">
  <img src="assets/adriatec-logo.png" alt="Adriatec logo" width="180">
</p>

<h3 align="center">One Home. One Control Center.</h3>

<p align="center">
  The foundation of Adriatec Control Center — a cross-platform control ecosystem, with Android and Linux versions ready.
</p>

---

## Overview

**Adriatec Control Center** is the shared software foundation and control platform behind Adriatec's connected-home and device-management ecosystem. It brings supported smart-home devices, televisions, computers and local services together under one control experience.

The platform is not just a standalone mobile app. It is designed as a broader, modular control-center architecture: Android and Linux implementations are ready, while Windows, macOS and iOS versions are in progress.

**Adriatec Sea** is the Android application and user-facing control interface built on this foundation. The Linux implementation provides the companion desktop-side capabilities and local bridge services that connect the control experience to supported systems.

The long-term direction is a consistent control layer across operating systems, devices and locations — with local control as a foundation and secure remote services as a future expansion.

## Platform status

| Platform | Status | Role |
|---|---|---|
| Android | **Ready** | Adriatec Sea mobile control application |
| Linux | **Ready** | Desktop-side control capabilities and local bridge services |
| Windows | **In progress** | Desktop control implementation |
| macOS | **In progress** | Desktop control implementation |
| iOS | **In progress** | Mobile control application |

## Screenshots

<p align="center">
  <img src="assets/screenshots/Screenshot_20261209_222257.jpg" width="100" alt="Adriatec Sea screenshot 1">
  <img src="assets/screenshots/Screenshot_20261209_222302.jpg" width="100" alt="Adriatec Sea screenshot 2">
  
  <img src="assets/screenshots/Screenshot_20261209_222508.jpg" width="100" alt="Adriatec Sea screenshot 3">
  <img src="assets/screenshots/Screenshot_20261209_222516.jpg" width="100" alt="Adriatec Sea screenshot 4">
  <img src="assets/screenshots/Screenshot_20261209_222528.jpg" width="100" alt="Adriatec Sea screenshot 5">
</p>

## Current capabilities

- **VIDAA TV control:** Remote-control actions and quick controls for Hisense VIDAA televisions.
- **Linux desktop bridge:** Local desktop control and live system metrics through the companion bridge service.
- **Bilingual interface:** Turkish and English.
- **Unified control experience:** Device dashboards and remote-control screens designed as part of a wider control-center platform.

### Integration status

The Android application and Linux-side foundation are ready. VIDAA TV control and the Ubuntu/Linux bridge are implemented. Other dashboard areas — including lighting, curtains, door access, climate control and household appliances — are part of the platform's planned integration scope and are not yet connected to live device integrations.

## Adriatec Control Center architecture

| Component | Purpose | Status |
|---|---|---|
| Adriatec Control Center | Shared platform foundation and control architecture | **Core foundation ready** |
| Adriatec Sea | Android application and user-facing control interface | **Ready** |
| Adriatec Linux | Linux desktop-side capabilities and local bridge services | **Ready** |
| Adriatec Windows | Windows desktop implementation | **In progress** |
| Adriatec macOS | macOS desktop implementation | **In progress** |
| Adriatec iOS | iPhone application | **In progress** |
| Adriatec Cloud | Secure remote access, synchronization and account services | Planned |

## Roadmap

- Complete Windows, macOS and iOS implementations.
- Strengthen bridge authentication and device pairing.
- Add Tuya / Smart Life integration and real device-state reporting.
- Introduce scenes and automation rules.
- Expand energy monitoring, security and access-control integrations.
- Add multi-home support, customer accounts and installer onboarding.
- Explore an optional secure cloud relay for remote access.

## Important

This repository is a **public project showcase only**. It does not contain the application source code, bridge implementation, APKs, credentials, signing files or deployment configuration.

The project name, branding, artwork and product materials are presented for portfolio and informational purposes. No license is granted by this showcase to copy, modify, redistribute or commercially use proprietary project materials.

---

**Adriatec Control Center** · A platform by **Adriatec**

- **Adriatec Sea** — Android application.
- **Adriatec Linux** — Linux desktop-side implementation and local bridge services.
- **Adriatec Windows / macOS / iOS** — Implementations in progress.
- **Adriatec Cloud** — Planned secure remote access and account services.

## Android build

Requirements: JDK 21, Android SDK 36 and Gradle 8.11.1 / compatible Android Gradle Plugin.

```bash
gradle --no-daemon assembleDebug
```

## Local configuration

The bridge API key is not committed. Add it to the ignored `local.properties` file:

```properties
sdk.dir=/path/to/Android/Sdk
bridgeApiKey=YOUR_UNIQUE_BRIDGE_KEY
```

The Android build reads `bridgeApiKey` into a generated `BuildConfig` field. The bridge template reads `ADRIATEC_BRIDGE_API_KEY` from its environment.

Never commit API keys, passwords, access tokens, private IP addresses, device identifiers, local logs or signing material.

Configure the desktop user, command-runner location and runtime environment for each target host. Do not reuse development-machine paths.

## Security

The current prototype uses a shared bridge key over a local HTTP connection.

Before customer deployment, implement:

- Per-installation credentials.
- Authenticated pairing.
- TLS encryption.
- Least-privilege command execution.
- Rate limiting.
- A secure update process.

Do not expose the bridge port directly to the public internet.

## License

This repository is proprietary. No license is granted to use, copy, modify, distribute or commercially exploit its contents without prior written permission from Adriatec.
