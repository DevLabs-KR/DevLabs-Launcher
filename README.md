
<div align="center">

# DEVLABS LAUNCHER

**A new way to experience Minecraft.**

A custom desktop launcher for Minecraft: Java Edition.

![Status](https://img.shields.io/badge/Status-In_Development-9078D2?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Windows-202026?style=flat-square)
![Electron](https://img.shields.io/badge/Electron-202026?style=flat-square&logo=electron)
![React](https://img.shields.io/badge/React-202026?style=flat-square&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-202026?style=flat-square&logo=typescript)

</div>

---

![Launcher Home](screenshots/home.webp)

## Overview

DEVLABS Launcher is a custom desktop application
being developed for a Minecraft: Java Edition
modded multiplayer server.

Our goal is to provide a modern, minimal, and
user-friendly launcher that simplifies modpack
installation, game configuration, authentication,
and game launching.

The application is currently in pre-release
development and is not yet publicly distributed.

## Features

- Modern and minimal desktop interface
- Server selection and management
- Server-specific modpack installation (planned)
- Microsoft account authentication (in development)
- Minecraft profile and ownership verification (planned)
- Automatic Java runtime management (planned)
- Game file integrity verification (planned)
- Memory allocation and game configuration
- Download and update management (planned)

## Screenshots

### Server Selection

![Servers](screenshots/servers.webp)

### Account Authentication

![Account](screenshots/account.webp)

### Launcher Settings

![Settings](screenshots/settings.webp)

### Download Management

![Downloads](screenshots/downloads.webp)

## Development Status

- [x] Project initialization
- [x] Desktop application architecture
- [x] Design system
- [x] Launcher user interface
- [x] Server selection interface
- [x] Local settings management
- [x] System information detection
- [ ] Microsoft account authentication
- [ ] Minecraft ownership verification
- [ ] Secure authentication token storage
- [ ] Java runtime management
- [ ] Minecraft installation engine
- [ ] Mod loader integration
- [ ] Game launching
- [ ] Public release

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Electron | Desktop application |
| Node.js | Launcher engine |
| React | User interface |
| TypeScript | Type-safe development |
| SCSS | Design system |
| Zustand | State management |
| Motion | UI animations |

## Minecraft API Usage

The launcher requires access to Minecraft Services
APIs to authenticate legitimate Minecraft players
and support authenticated game launching.

The intended API usage includes:

- Microsoft OAuth authentication
- Xbox Live and XSTS authentication
- Minecraft access token acquisition
- Minecraft entitlement verification
- Minecraft profile retrieval

## Authentication & Security

The application is designed to use Microsoft OAuth
2.0 Authorization Code Flow with PKCE.

Microsoft account passwords will not be collected
by the launcher.

Sensitive authentication tokens will be managed
within the Electron main process using
operating-system-backed encryption.

The launcher will use its own registered Microsoft
Application Client ID.

## Privacy Policy

Please refer to our [Privacy Policy](PRIVACY.md)
for information about intended data handling
and authentication security.

## Contact

For project inquiries or API review requests,
please contact:

- Email: deblabs.kr@gmail.com

## Disclaimer

This project is an independent, unofficial
Minecraft launcher.

It is not affiliated with, endorsed by, or
associated with Mojang Studios or Microsoft.
