# Adriatec Sea

<p align="center">
  <img src="assets/adriatec-logo.png" alt="Adriatec logo" width="180">
</p>

<h3 align="center">One Home. One Control Center.</h3>

<p align="center">
  An Android control-center application for the Adriatec smart-home ecosystem.
</p>

---

## Overview

**Adriatec Sea** is an Android application concept designed to bring supported home devices and desktop controls into one clear interface.

The project is being developed as part of the Adriatec smart-home ecosystem, with a focus on a consistent user experience across local devices and future connected services.

## Screenshots

<p align="center">
  <img src="assets/screenshots/Screenshot_20261209_222257.jpg" width="100" alt="Adriatec Sea screenshot 1">
  <img src="assets/screenshots/Screenshot_20261209_222302.jpg" width="100" alt="Adriatec Sea screenshot 2">
  <img src="assets/screenshots/Screenshot_20261209_222508.jpg" width="100" alt="Adriatec Sea screenshot 3">
  <img src="assets/screenshots/Screenshot_20261209_222516.jpg" width="100" alt="Adriatec Sea screenshot 4">
  <img src="assets/screenshots/Screenshot_20261209_222528.jpg" width="100" alt="Adriatec Sea screenshot 5">
</p>

## Current implementation

- **VIDAA TV control:** Remote-control actions and quick controls for Hisense VIDAA televisions.
- **Ubuntu desktop bridge:** Local desktop control and live system metrics through a companion bridge service.
- **Bilingual interface:** Turkish and English.
- **Interface:** Device dashboards and remote-control screens.

### Development status

The VIDAA TV controls and Ubuntu bridge are implemented. Other dashboard areas—including lighting, curtains, door access, climate control and household appliances—are currently interface concepts and are not yet connected to live device integrations.

## Product direction

| Component | Purpose | Status |
|---|---|---|
| Adriatec Sea | Android control-center app | In development |
| Adriatec Sea Bridge | Local service for supported devices and desktop services | In development |
| Adriatec Sea Cloud | Secure remote access and account services | Planned |
| Adriatec Sea Home | Customer-facing home dashboard | Planned |

## Roadmap

- Strengthen bridge authentication and device pairing.
- Add Tuya / Smart Life integration and real device-state reporting.
- Introduce scenes and automation rules.
- Expand energy monitoring and security integrations.
- Add multi-home support, customer accounts and installer onboarding.
- Explore an optional secure cloud relay.

## Important

This repository is a **public project showcase only**. It does not contain the application source code, bridge implementation, APKs, credentials, signing files or deployment configuration.

The project name, branding, artwork and product materials are presented for portfolio and informational purposes. No license is granted by this showcase to copy, modify, redistribute or commercially use proprietary project materials.

---

**Adriatec Sea** · A project by **Adriatec**

- **Adriatec Sea** — Android control-center app.
- **Adriatec Sea Bridge** — Local service connecting the app to supported devices and desktop services.
- **Adriatec Sea Cloud** — Planned secure remote access and account services.
- **Adriatec Sea Home** — Planned customer-facing home dashboard.

## Build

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

This prototype uses a shared bridge key over a local HTTP connection.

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
