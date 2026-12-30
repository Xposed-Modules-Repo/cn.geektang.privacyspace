# Privacy Space

[![Stars](https://img.shields.io/github/stars/GeekTR/PrivacySpace?label=Stars)](https://github.com/GeekTR/PrivacySpace)
[![Release](https://img.shields.io/github/v/release/Xposed-Modules-Repo/cn.geektang.privacyspace?label=Release)](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/releases/latest)
[![Download](https://img.shields.io/github/downloads/Xposed-Modules-Repo/cn.geektang.privacyspace/total)](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/releases/latest)
[![Channel](https://img.shields.io/badge/Follow-Telegram-blue.svg?logo=telegram)](https://t.me/PrivacySpaceReleases)
[![GitHub license](https://img.shields.io/github/license/Xposed-Modules-Repo/cn.geektang.privacyspace)](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/blob/main/LICENSE)

[Source code](https://github.com/GeekTR/PrivacySpace) | [中文文档](https://github.com/Xposed-Modules-Repo/cn.geektang.privacyspace/blob/main/README_CN.md)

An **Xposed / LSPosed** module that hides apps globally and disguises app names & icons—delivering an experience similar to MIUI's "Second Space" on Android 8.0–16 (including Samsung Android 15+ One UI and MIUI/HyperOS).

## What cool things can it do?

1. **Hide Xposed / Root modules**: Some banking or game apps detect Xposed modules in addition to Root. Hide them globally while keeping module-host communication working.
2. **Prevent unwanted store updates**: Keep a favorite version of an app without app stores detecting or auto-updating it.
3. **Block cross-app ad redirects & app-list scanning**: Prevent aggressive apps from reading your installed app list or automatically launching other apps from ads.
4. **Camouflage sensitive apps**: Keep apps accessible on your home screen while disguising their name and icon as a calculator, notes app, or any custom icon.
5. **Protect your privacy**: Keep private apps out of sight—both from other software vendors and from anyone glancing at your phone.

## Core Features

### Privacy Rules at a Glance

| Feature | Effect | Typical Use Case |
| :--- | :--- | :--- |
| **Hide Apps** | Others can't see it | Hide private apps or Xposed modules from detection and store updates |
| **Blind Apps** | It can't see others | Stop apps from scanning installed apps or triggering ad redirects |
| **Linked Apps** | Mutually visible | Allow specific app pairs for login, payments, sharing, or module hosts |
| **Disguise** | Custom name & icon | Camouflage an app on the launcher and system without hiding it |
| **Whitelist** | Can see all hidden apps | Allow trusted tools (such as randomized Magisk) to see hidden apps |

### Highlights

- **Hide Apps & Smart Xposed Module Support**: Globally hide selected apps from other apps and the launcher; supports both legacy and Modern Xposed module detection and automatically links recommended scope apps.
- **App Disguise**: Customize any app's display name and icon across the launcher and system using preset icons, copying another installed app's icon, or picking from your gallery with adjustable corner radius (name disguise works without Root; global icon disguise requires Root).
- **Multi-Page Free Grid Launcher**: Launch hidden apps from PrivacySpace's home screen with configurable icons per row, drag-to-reorder, and cross-page dragging.
- **Random Package Name (Hide This App)**: Repackage PrivacySpace itself with a randomized package name, custom app label, and preset disguise icon (requires Root), featuring automatic LSPosed module & scope migration, seamless hot handoff, persisted signing keys for in-place upgrades, and one-tap restore to the official package.
- **Encrypted Backup & Restore (`.dat`)**: Export and import all rules, disguise icons, layout settings, and random-package signing data with optional **AES-256-GCM** password encryption. Supports **Replace** and **Merge** modes, plus keeping or cleaning up pending rules for uninstalled apps when switching devices or flashing ROMs.
- **In-App Updates**: Check GitHub Releases directly inside the app with resume support and official certificate verification; randomized builds automatically repack and upgrade in place using saved signing data.
- **Built-in Usage Guide & Diagnostics**: Interactive in-app Usage Guide with contextual tips, quick launch via hardware key combo (`Vol+` → `Vol-` → `Power`, experimental), one-tap system data reset, and local crash log capture with optional ZIP email feedback.
- **Multi-Language Support**: Simplified Chinese, Traditional Chinese, and English.

## Scope

1. **System Framework** (`android`) — **Required**
2. **Targeted Apps** — Optional (only needed when System Framework alone does not take effect on a specific app, e.g., MIUI/HyperOS Security app for sidebar/battery stats)

## Notice

1. **Magisk Random Package Name**: If random package name is enabled in Magisk, add it to the **Whitelist**; otherwise apps hidden in PrivacySpace cannot obtain Root permission properly.
2. **Reboot After Upgrading**: Always reboot your device after updating PrivacySpace so updated system-framework hooks take full effect.
3. **Refresh Launcher Cache**: Hidden apps can be launched directly from the PrivacySpace home screen. If launcher icons or disguised names/icons do not refresh immediately, use **Restart Launcher** (or **Restart "Security" App** on MIUI/HyperOS) from the home menu.
4. **Root Permissions**: Core hiding, blind, whitelist, linked apps, and name disguise work **without Root**. Root is only required for advanced features such as global disguise icons, Random Package Name, silent updates, and reading LSPosed logs for feedback.
5. **System Apps Caution**: Avoid hiding core system apps, as doing so may cause system instability or prevent the device from booting.
6. **Bootloop Recovery**: If hiding a system app prevents your device from booting, connect to a computer (with USB debugging enabled) during boot and run `adb uninstall cn.geektang.privacyspace` (or your randomized package name), then reboot.

## Todo

- [x] Add the search function on the app list page.
- [x] Adapt to Android version 8–10 (now supports Android 8.0–16).
- [x] Fix the bug where some phones crashed without Root permission.
- [x] Remove the dependency on Root permissions for core features.
- [x] Configuration backup and restore (with optional encryption & disguise icons).
- [ ] Automatically hide newly installed Xposed modules (optional).
- [ ] Let users choose whether to add recommended scope apps as Linked Apps when hiding an Xposed module.
