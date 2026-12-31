## Introduction

PrivacySpace is an **Xposed / LSPosed** module that **globally hides and disguises apps**. It supports Android 8.0-17 (including Samsung Android 15+ One UI and MIUI/HyperOS) and delivers an isolated-space experience similar to MIUI's "Second Space".

## Core Features

### 1. Hide Apps

Tap the `+` button or open the top-right menu on the Home screen and go to **Hide Apps**. Check the apps you want to hide and the rule takes effect **immediately**; uncheck an app or long-press its icon on Home to unhide it.

- **Global Hiding**: Once hidden, other apps (excluding certain essential system components) and the system launcher can no longer detect that the app is installed, so its home screen icon disappearing is expected.
- **Multi-Page Free Grid Home**: Return to PrivacySpace's Home screen to view and launch all hidden apps. Home supports a multi-page free grid layout with configurable icons per row, drag-to-reorder, and cross-page dragging.
- **Smart Xposed Module Linking**: Recognizes both legacy and Modern Xposed modules, and automatically adds a module's recommended scope apps to **Linked Apps** when you hide it.

### 2. Blind Apps

Open **Blind Apps** from the top-right menu on Home. Working in the opposite direction of **Hide Apps**, blinding restricts an intrusive app so it cannot read the list of other non-system apps on your device—preventing installed-app scanning and cross-app ad redirects.

For example, once an app is blinded, it can no longer tell which third-party apps are installed on your phone.

### 3. Linked Apps

**Linked Apps** is a fine-grained complement to **Hide Apps** and **Blind Apps** that makes **two specific apps mutually visible**. There are two ways to configure it:
1. Long-press a hidden app's icon on Home and select **Manage Linked Apps** (or tap **Link Apps** directly below a checked app on the **Hide Apps** page);
2. On the **Blind Apps** page, check an app and tap **Link Apps** below it.

For example, if hiding a social or utility app prevents other apps from sharing or opening content with it, or if blinding an app stops it from launching an external browser, file manager, or other helper app, simply link them to allow that pair selectively. If you want a specific hidden app to remain visible on the system launcher, long-press its icon on Home and select **Link with Launcher**.

### 4. Whitelist

Open **Whitelist** from the top-right menu on Home. Whitelisted apps bypass all **Hide Apps** rules—**every hidden app remains visible to them**.

The most common use case is allowing Magisk when random package name is enabled, so hidden apps can request and obtain Root permission properly. (Note: **Whitelist** and **Blind Apps** are mutually exclusive.)

### 5. Disguise

Open **Disguise** from the top-right menu on Home to customize any app's **display name and icon** across the launcher and system—ideal when you want quick access on your home screen without anyone recognizing the app at a glance.

- **Icon Sources**: Choose from preset icons, copy an installed app's icon, or pick an image from your gallery, with adjustable corner radius (**Square / Subtle / Standard / Circle**);
- **Permissions**: Name disguise works **without Root**; global icon disguise requires Root permission to publish the icon resource pack;
- After saving, tap **Restart Launcher** in the top-right menu to refresh the launcher cache immediately. You can also toggle each rule on or off anytime using the switch in the list.

### 6. Random Package Name (Hide This App)

In **Other Settings → Random Package Name (Hide This App)** (requires Root), you can repackage PrivacySpace itself with a randomized package name, custom app label, and preset disguise icon (Calculator, Notes, Calendar, Clock, Tools, etc.).

- Automatically persists the random signing key and disguise configuration after repacking, supports automatic module enabling and scope migration in LSPosed, and provides seamless hot handoff;
- Future in-app updates support **same-signature in-place upgrades**, and you can restore the official package anytime with one tap via **Restore Original Package Name**.

### 7. Backup & Restore

In **Backup & Restore**, you can export all Hide Apps, Whitelist, Blind Apps, Linked Apps, and Disguise rules (including disguise icons), home layout settings, and random-package signing data into a backup file.

- Supports optional **AES-256-GCM password encryption** (strongly recommended when including signing data or storing backups in cloud storage);
- Supports both **Replace** and **Merge** restore modes, and can retain pending rules for apps not yet installed after switching phones or flashing a ROM (rules activate immediately once those apps are installed, and leftover rules can be cleaned up anytime).

### 8. In-App Updates, Usage Guide & Feedback

- **In-App Updates**: Check GitHub Releases directly inside the app with resumable downloads and official certificate verification; randomized builds automatically repack and upgrade using saved signing data;
- **Usage Guide**: Built-in **Usage Guide** in the menu with a quick comparison table and step-by-step instructions;
- **Email Feedback**: Go to **About → Send Feedback via Email** to optionally bundle device info, local crash logs, and the latest LSPosed log into a ZIP attachment when reporting an issue.

## FAQ

### 1. My app's home screen icon disappeared after hiding it. What should I do?
Hiding applies to the system launcher by default, so the icon disappearing is expected—you can launch hidden apps directly from PrivacySpace's Home screen. If you still want icons shown on the launcher:
- For a single app: long-press its icon on Home and choose **Link with Launcher**;
- For all hidden apps: add your system launcher to the **Whitelist**, then restart the launcher or reboot your phone.

### 2. Why didn't the launcher icon or name update immediately after hiding or disguising an app?
Tap **Restart Launcher** from the top-right menu on Home to refresh the launcher cache.

### 3. Why do hidden apps still appear in the MIUI / HyperOS sidebar?
Tap **Restart "Security" App** from the top-right menu on Home. If they still appear after restarting, check whether the "Security" app is in your **Whitelist**, or enable it in PrivacySpace's LSPosed scope as needed.

### 4. I hid PrivacySpace itself. How do I open it now?
1. Open the module directly from LSPosed Manager;
2. Enable **Quick Launch** (experimental) in **Other Settings**, then quickly press `Vol+` → `Vol-` → `Power` in sequence while the screen is on;
3. Rather than hiding its icon, using **Random Package Name** to disguise PrivacySpace as an everyday tool like Calculator or Notes is recommended.

### 5. Why does it keep saying the module is not active, or why is the app list incomplete?
- **Module not active**: Make sure the module is enabled in LSPosed, **System Framework (Android System)** is checked in its scope, and you have **rebooted your phone** (a reboot is also required after upgrading from an older version);
- **Incomplete app list**: On Chinese OEM ROMs, grant the **"Get installed apps"** permission and disable **Blank Pass / blank-info restrictions**, or grant Root permission;
- If the issue persists, use **Send Feedback via Email** inside the app to bundle device info and logs, or share your Android version, phone model, ROM version, and LSPosed log in the community group.

### 6. Which features require Root permission?
All core features—**Hide Apps, Blind Apps, Linked Apps, Whitelist, and name disguise**—work **without Root**. Root is only required for advanced features such as **global icon disguise, Random Package Name, silent in-place updates, clearing system directory data (when the module is inactive), and reading LSPosed logs**.

### 7. What if hiding a system app causes a bootloop?
Avoid hiding core system apps. If your device fails to boot, connect it to a computer (with USB debugging enabled) during boot and run `adb uninstall cn.geektang.privacyspace` (or replace it with your randomized package name), then reboot—or remove the module using an anti-bootloop module.
