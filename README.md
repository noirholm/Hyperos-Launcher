<div align="center">

# Project Xpider — HyperOS 4 Launcher

**`RELEASE-8.0.2.0-Nholm` (v8)**

A tuned, rebuilt **HyperOS 4 System Launcher (`com.miui.home`)** Magisk / KernelSU / APatch module — evolved from **Launcher Mod v7.5 by Kashi** and engineered for **HyperOS 4**.

[![Version](https://img.shields.io/badge/Release-8.0.2.0--Nholm-blue?style=for-the-badge)](https://github.com/noirholm/Hyperos-Launcher/releases)
[![Target](https://img.shields.io/badge/Target-HyperOS%203%20%2F%204-orange?style=for-the-badge)](#requirements)
[![Runtime](https://img.shields.io/badge/Base-Java%20%2F%20Kotlin%20(ART)-success?style=for-the-badge)](#architecture-note)
[![Source](https://img.shields.io/badge/Source-Closed%20Source-lightgrey?style=for-the-badge)](#)

[Download Latest Release](https://github.com/noirholm/Hyperos-Launcher/releases) • [Demo](#demo) • [Features](#features) • [Screenshots](#screenshots) • [Installation](#installation) • [Credits](#credits)

</div>

---

## Architecture Note

> [!NOTE]
> **This is NOT a Rust-based launcher.**
> Project Xpider HyperOS 4 Launcher is built natively on the **Java / Kotlin (Android ART)** `com.miui.home` codebase — preserving native HyperOS system integration, low-level Folme physics animations, and RenderEffect/shader pipelines, paired with automatic **ART `speed` AOT compilation** on first boot.

> [!IMPORTANT]
> **Closed Source:** This repository hosts official releases, documentation, and changelogs only. Modified application binaries and smali/source files are kept closed source.

---

## Features

### Visuals & Glass Effects
- **HOS4 Native Soft Glass & Frosted Glass** — Switchable Glass Texture Styles with refracted rim highlights across the dock, folders, search pill, and widgets *(Soft Glass requires HyperOS 4)*.
- **Drag Reflection** — Real-time glass drag reflection effects when moving icons and widgets on the home screen.
- **Notification Badge & Count Styles** — Full customization with **Edge Light**, **Badge Count in Center**, **Frosted Pill** count style, **Frost Light** / custom count colors, **Badge Accent Color**, **Edge Glow Opacity** slider, and **Badge Animation Speed** control.
- **Smooth Recents & Full Edit Blur** — Smoothly eased blur transitions in Recents (`Disabled` / `Light` / `Heavy`) plus full-screen blur in Home Edit and Shortcut Menu popups.
- **App Drawer Blur & Top-Left Quick Rename** — Clean rounded-corner blur in the App Drawer with a top-left quick rename pen icon on long-press (without resize clutter).

### Productivity & Navigation
- **Widget Stacking & Widget Stitching** — Native widget stacking and multi-widget stitching directly on the home screen.
- **CTS in Button Navs** — Circle to Search trigger support in 3-button navigation mode.
- **Recents Shortcut Wheel** — Quick-access shortcut wheel in Recents.
- **Off-Page App Closing Animation** — Smooth off-page app close animations with refined wallpaper parallax.

### Performance & Compatibility
- **All High-End Features Unlocked for Low-End Devices** — Flagship animations, blur pipelines, and visual effects unlocked regardless of device tier.
- **Lite Mode for Low-End Devices** — Toggleable Lite Mode in Launcher Settings to disable intensive textures for battery saving and smoother performance on lower-end hardware.
- **Animation & Render Fixes** — Eliminates UI-thread wallpaper decoding stalls during folder close, prevents stale workspace scroll springs from cancelling folder close animations, and fixes recents/quick-switch blur layering.

### Module Feature
- **Auto ART Speed Cache on First Boot** — Automatically runs `cmd package compile -m speed -f com.miui.home` on first boot via `service.sh` for instant responsiveness and zero cold-start jank.

---

## Demo

<div align="center">

<video src="docs/demo.mp4" controls width="300" playsinline></video>

**[Watch / Download Demo Video (`docs/demo.mp4`)](docs/demo.mp4)** — Rapid single-app & parallel open/close, folder zoom, and liquid widget stack flips running **HyperOS 4 (`RELEASE-8.0.3.4-Nholm`)**.

</div>

---

## Screenshots

<div align="center">

| Home & Soft Glass Dock | Stitched Widgets & Large Folders | Open Folder Blur |
| :---: | :---: | :---: |
| <img src="screenshots/home.png" width="250" alt="Home Screen" /> | <img src="screenshots/widgets.png" width="250" alt="Stitched Widgets" /> | <img src="screenshots/folder.png" width="250" alt="Open Folder" /> |

| Smooth Recents Blur | Launcher Mod Settings |
| :---: | :---: |
| <img src="screenshots/recents.png" width="250" alt="Recents Blur" /> | <img src="screenshots/settings.png" width="250" alt="Launcher Settings" /> |

</div>

---

## Requirements

| Requirement | Details |
| :--- | :--- |
| **ROM** | **HyperOS 3 / 4** *(Note: HOS4 Native Soft Glass won't work on HyperOS 3)* |
| **Root Solution** | Magisk (`>= 20.4`), KernelSU, or APatch |
| **Companion Mods** | **Latest App Vault** & **Theme Manager** modules by **Kashi** *(required for widget stacking/stitching and full launcher functionality)* |

---

## Installation

1. Download **`HyperOS_Launcher_RELEASE-8.0.2.0-Nholm.zip`** from the [Releases](https://github.com/noirholm/Hyperos-Launcher/releases) page.
2. Open **Magisk** / **KernelSU** / **APatch** -> **Modules** -> **Install from storage**.
3. Flash `HyperOS_Launcher_RELEASE-8.0.2.0-Nholm.zip`.
   - The installer automatically detects `MiuiHome` in `/system_ext/priv-app`, `/product/priv-app`, or `/system/priv-app`, clears stale Dalvik/package caches, and applies `.replace` cleanly.
4. **Reboot** your device.
5. On first boot, `service.sh` automatically compiles the ART `speed` cache for `com.miui.home` in the background.

> [!WARNING]
> **Disable Conflicting Modules Before Rebooting:**
> You **must turn off or remove** any other Magisk/KernelSU modules targeting the launcher — including the **Rust Launcher module** and **Blur Fix module by Kashi** — if they are currently active. Leaving them enabled will override `MiuiHome` or cause crashes/visual glitches.

### Troubleshooting
- **Module Conflicts:** Ensure no other `MiuiHome` / Launcher module (such as the Rust Launcher module, older `HyperOS_Launcher`, or Kashi's Blur Fix module) is enabled in Magisk / KernelSU / APatch.
- **Dependencies:** Make sure you have the **latest App Vault** and **Theme Manager** modules by Kashi installed and active for full launcher functionality.
- **Existing `/data/app` Update:** If you previously installed a System Launcher update via APK, uninstall updates (*Settings -> Apps -> Manage apps -> System launcher -> Uninstall updates*) so the module version takes effect cleanly.

---

## Credits

- **Nholm (Project Xpider)** — [`@noirholm`](https://github.com/noirholm) — HyperOS 4 rebuild, Soft/Frosted Glass tuning, animation/performance fixes, and module packaging.
- **Kashi** — `kakashi_1v1` (GitHub) — Original Launcher Mod v7.5 base, App Vault & Theme Manager mods.
- **Antigravity** — AI engineering & reverse-engineering assistant.
