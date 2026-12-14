# Project Xpider — HyperOS 4 Launcher (`RELEASE-8.0.2.0-Nholm`)

A custom-tuned, rebuilt **HyperOS 4 System Launcher (`com.miui.home`)** module for rooted HyperOS 4 devices, evolved from **Launcher Mod v7.5 by Kashi** and rebuilt for HyperOS 4 as **v8** under **Project Xpider**.

> **Notice:** This repository hosts official releases, documentation, and changelogs only. The modified application source remains **closed source**.

---

## Features

### Visuals & Glass Effects
- **HOS4 Native Soft Glass & Frosted Glass** — Switchable Glass Texture Styles with refracted rim highlights across the dock, folders, search pill, and widgets.
- **Smooth Recents & Full Edit Blur** — Smoothly animated blur transitions in Recents (with Light / Heavy / Disabled options) and full-screen blur in Home Edit & Shortcut Menu popups.
- **App Drawer Blur & Top-Left Quick Rename** — Clean rounded-corner blur in the App Drawer with a top-left quick rename pen icon on long-press (no resize clutter).
- **Notification Badge Edge Light & Frosted Pill** — Customizable notification badge styles (`Edge Light`, `Badge count in center`, `Frosted Pill`, adjustable edge glow opacity, accent colors, and animation speed).

### Productivity & Layout
- **Widget Stacking & Widget Stitching** — Native widget stacking and multi-widget stitching support directly on the home screen.
- **CTS in Button Navs** — Circle to Search trigger support in 3-button navigation mode.
- **Recents Shortcut Wheel** — Quick-access shortcut wheel in Recents.
- **Off-Page App Closing Animation** — Smooth off-page app close animations with parallax tuning.

### Performance & Compatibility
- **Lite Mode for Low-End Devices** — Toggleable Lite Mode in Launcher Settings to disable intensive textures for battery saving and smoother performance on lower-end hardware.
- **High-End Features Unlocked for All** — Flagship launcher animations, blur pipelines, and effects unlocked regardless of device tier.
- **Stability, Layout & Animation Bug Fixes** — Eliminates UI-thread wallpaper decoding stalls during folder close, prevents stale workspace scroll springs from cancelling folder animations, and fixes recents/quick-switch blur layering.
- **Auto ART Speed Cache (Module Feature)** — Automatically compiles `com.miui.home` with `cmd package compile -m speed` on first boot via `service.sh` for instant responsiveness.

---

## Screenshots

| Home & Soft Glass Dock | Stitched Widgets & Large Folders | Open Folder Blur |
| :---: | :---: | :---: |
| <img src="screenshots/home.png" width="260" alt="Home Screen" /> | <img src="screenshots/widgets.png" width="260" alt="Stitched Widgets" /> | <img src="screenshots/folder.png" width="260" alt="Open Folder" /> |

| Smooth Recents Blur | Launcher Mod Settings |
| :---: | :---: |
| <img src="screenshots/recents.png" width="260" alt="Recents Blur" /> | <img src="screenshots/settings.png" width="260" alt="Launcher Settings" /> |

---

## Requirements

- **ROM:** HyperOS 4
- **Root:** Magisk (`>= 20.4`), KernelSU, or APatch
- **Companion Mods:** **App Vault** & **Theme Manager Mod by Kashi** are required for full functionality (widget stacking/stitching and theme integration).

---

## Installation

1. Download the latest module ZIP (`HyperOS_Launcher_RELEASE-8.0.2.0-Nholm.zip`) from the [Releases](https://github.com/noirholm/Hyperos-Launcher/releases) page.
2. Open **Magisk** / **KernelSU** / **APatch** -> **Modules** -> **Install from storage**.
3. Select `HyperOS_Launcher_RELEASE-8.0.2.0-Nholm.zip` and flash it.
   - The installer automatically detects whether your ROM places `MiuiHome` in `/system_ext/priv-app`, `/product/priv-app`, or `/system/priv-app`, clears stale Dalvik/package caches, and sets `.replace` cleanly.
4. **Reboot** your device.
5. On first boot, `service.sh` will automatically build the ART `speed` cache for `com.miui.home` in the background.

### Troubleshooting
- **Conflicts:** If you have another module that modifies `MiuiHome` (e.g., an older `HyperOS_Launcher` or blur-fix module), disable or remove it before rebooting.
- **Updated Launcher in `/data/app`:** If you previously installed a System Launcher update manually or via APK, uninstall updates for **System launcher** (*Settings -> Apps -> Manage apps -> System launcher -> Uninstall updates*) so the module's version takes effect cleanly.

---

## Credits

- **Nholm (Project Xpider)** — HyperOS 4 rebuild, Soft/Frosted Glass tuning, animation/performance fixes, and module packaging.
- **Kashi** — Original Launcher Mod v7.5 base, App Vault & Theme Manager mods.
