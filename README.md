# AeroDash 8111 V2.0 — War Thunder Companion Utility

[![Download Free (Name Your Own Price) on itch.io](https://img.shields.io/badge/Download_on_itch.io-Free_%2F_Name_Your_Own_Price-FA5C5C?style=for-the-badge&logo=itchdotio&logoColor=white)](https://yjynkiaw.itch.io/aerodash-8111)

> **Official Download (Free / Name Your Own Price on itch.io):** [https://yjynkiaw.itch.io/aerodash-8111](https://yjynkiaw.itch.io/aerodash-8111)  
> Portable Windows build is hosted exclusively on **itch.io** ($0 or optional donation to support development). No GitHub binary attachments.

![AeroDash 8111 Banner](./banner.png)

> **V2.0 EAC-safe War Thunder localhost:8111 HUD: F8 click-through 4K HUD, SEP/AoA/G/overheat/fuel alerts, LAN mobile Canvas tactical radar & UserSights .blk generator.**

![Version 2.0](https://img.shields.io/badge/Release-V2.0%20Hardcore-7c3aed?style=for-the-badge)
![Windows 10/11](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078d4?style=for-the-badge)
![Zero Memory Read](https://img.shields.io/badge/Architecture-Zero%20Memory%20%7C%20Zero%20Hooks-2ea44f?style=for-the-badge)

---

## Official V2.0 Download — Free / Name Your Own Price on itch.io)

Get the standalone portable Windows `.exe` (9.54 MB, no installer, no subscription, no Overwolf) directly from the official itch.io store page at the **Free / Name Your Own Price on itch.io

**👉 [https://yjynkiaw.itch.io/aerodash-8111](https://yjynkiaw.itch.io/aerodash-8111)**

*(Note: This GitHub repository is the official English documentation & showcase hub. Official V2.0 builds and devlogs are distributed exclusively on itch.io.)*

---

## What's New in V2.0

- **F8 True Click-Through 4K HUD**: Hardware-friendly `WS_EX_TRANSPARENT` pass-through overlay that never steals mouse focus in Air RB or Ground RB.
- **SEP, AoA, G-Load, Overheat & Fuel Alerts**: Real-time Specific Excess Power (SEP) energy readouts plus visual alerts for critical AoA, high-G blackout, oil/water overheat, and low fuel.
- **LAN Mobile / Tablet Canvas Tactical Radar**: Built-in local HTTP server renders a smooth HTML5 Canvas tactical radar & instrument panel on any phone or iPad over Wi-Fi.
- **Ballistic `UserSights` `.blk` Generator**: Generate custom rangefinder tank sights by shell muzzle velocity and export directly to your `UserSights` folder.

---

## Core Features

- **Live Flight Telemetry (`localhost:8111`)**: Displays IAS/TAS, Altitude, Climb Rate, G-Load, AoA, Flap/Gear state, and Oil/Water temperatures directly from Gaijin's official local web interface.
- **Custom Sights & UserSkins Vault**: Browse, organize, and verify your `UserSights` and `UserSkins` directories in one panel.
- **4K 0-Idle-Redraw Native Win32 Engine**: ~9.5 MB portable `.exe`, zero Electron bloat, 100% EAC compliant.

---

## Quick Hotkeys

| Hotkey | Action |
| :--- | :--- |
| `F1` / `F4` | Switch telemetry layout / toggle compact HUD |
| `F5` | Reconnect `localhost:8111` telemetry stream |
| `F8` | Toggle true click-through Always-on-Top overlay lock |

---

## Architecture & Anti-Cheat Compliance

100% Easy Anti-Cheat (EAC) compliant. Consumes strictly Gaijin's official `http://127.0.0.1:8111` local map/telemetry HTTP endpoints and writes only standard `.blk` files into your `UserSights` folder. Zero memory reads, zero hooks.

- **4K 0-Idle-Redraw Engine**: Built with a native Win32/Tkinter dirty-flag loop (`4k_idle_redraws=0`) so your GPU and CPU stay dedicated to frame rates.
- **Portable Single-File Build**: Runs directly from any folder with zero registry pollution and zero background updater services.
- **100% Privacy-First**: No account registration, no analytics beacons, no adware.

---

## System Requirements

- **OS**: Windows 10 / Windows 11 (64-bit)
- **Display**: Borderless Windowed mode recommended for Always-on-Top click-through HUD overlays (1080p / 1440p / 4K DPI-aware)
- **Footprint**: ~9.54 MB portable executable, < 35 MB RAM

---

## Support & Releases

All official V2.0 releases, changelogs, and devlogs are published exclusively on itch.io:

- **Store Page & V2.0 Download (Free / Name Your Own Price on itch.io)**: [https://yjynkiaw.itch.io/aerodash-8111](https://yjynkiaw.itch.io/aerodash-8111)
- **Bug Reports / Feature Requests**: Open an issue in this repository.
