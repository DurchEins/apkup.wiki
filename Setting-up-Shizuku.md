# ⚡ Setting up Shizuku for Silent Updates

[Shizuku](https://shizuku.rikka.app) allows ordinary apps like ApkUp to use system-level Android application management APIs directly—**without Root** and without having to tap "Install" and "Update" for every single package manually.

This guide provides a quick setup walkthrough. For advanced architecture details, refer to the full [Shizuku & Background Installation Guide](https://github.com/DurchEins/apkup/wiki/Shizuku-&-Background-Installation).

---

## 📑 Quick Navigation

* [1. Why Use Shizuku with ApkUp?](#1-why-use-shizuku-with-apkup)
* [2. Method A: Wireless Debugging (Android 11+, No PC Required)](#2-method-a-wireless-debugging-android-11-no-pc-required)
* [3. Method B: Setup via PC / Mac (USB ADB)](#3-method-b-setup-via-pc--mac-usb-adb)
* [4. Method C: Rooted Devices](#4-method-c-rooted-devices)
* [5. Granting Shizuku Permission to ApkUp](#5-granting-shizuku-permission-to-apkup)
* [6. Device-Specific Quirks (Xiaomi / HyperOS, Samsung, OnePlus)](#6-device-specific-quirks-xiaomi--hyperos-samsung-oneplus)

---

## 1. Why Use Shizuku with ApkUp?

Without Shizuku, Android requires user interaction for every APK installation: a system dialog pops up, requiring you to confirm each update one-by-one.

With Shizuku enabled:
* ✅ **Batch Updates:** Update 20 apps in one go with a single tap.
* ✅ **Silent Background Installations:** When scheduled background checks find updates, ApkUp can download and install them silently while your screen is off.
* ✅ **Split APKs (`.apkm` / App Bundles):** Multi-part split packages are merged and installed seamlessly via Android's PackageInstaller session API.
* ✅ **Play Store Attribution:** Updates are tagged with Play Store installer metadata (`com.android.vending`) so Play Protect and in-app billing remain intact.

---

## 2. Method A: Wireless Debugging (Android 11+, No PC Required)

If your device runs Android 11 or newer and is connected to Wi-Fi:

1. Install **Shizuku** from Google Play, F-Droid, or [GitHub Releases](https://github.com/RikkaApps/Shizuku/releases).
2. Enable Android **Developer Options**:
   * Open Android **Settings ➔ About Phone**.
   * Tap **Build Number** 7 times until you see *"You are now a developer!"*.
3. Go to **Settings ➔ System ➔ Developer Options** (or search for *Developer Options*).
4. Enable **Wireless Debugging** (toggle switch).
5. Open the **Shizuku** app:
   * Under *Start via Wireless Debugging*, tap **Pairing**.
   * Tap **Developer Options** in the prompt.
   * Under Wireless Debugging, tap **Pair device with pairing code**.
   * Enter the 6-digit pairing code in the Shizuku notification prompt.
6. Return to Shizuku and tap **Start**. Shizuku will start running in the background!

> **Tip:** You only need to pair once. After pairing, you simply tap *Start* whenever your device restarts (or automate it via Shizuku's auto-start setting).

---

## 3. Method B: Setup via PC / Mac (USB ADB)

For Android 10 or older, or if Wireless Debugging is unavailable:

1. Enable **USB Debugging** under **Developer Options**.
2. Connect your device to your computer via USB.
3. Open a terminal / command prompt and run the following command provided in the Shizuku app:
   ```bash
   adb shell sh /sdcard/Android/data/moe.shizuku.privileged.api/start.sh
   ```
4. Shizuku will activate immediately.

---

## 4. Method C: Rooted Devices

If your device is rooted with Magisk, KernelSU, or APatch:
1. Open Shizuku.
2. Tap **Start (for rooted devices)**.
3. Grant Superuser permission in your root manager.

---

## 5. Granting Shizuku Permission to ApkUp

Once Shizuku shows *"Shizuku is running"*:

1. Open **ApkUp**.
2. Go to **Settings ➔ Installation Method**.
3. Select **Shizuku (Silent Background Updates)**.
4. When prompted by Shizuku, select **Allow all the time**.
5. Test it: Go to the **Updates** tab, tap **Update All**, and watch ApkUp update your applications smoothly in the background!

> **Tip:** In ApkUp **Settings ➔ Advanced ➔ System & Permissions**, tap **Battery Optimization** to open Android's background usage menu directly and switch ApkUp to **Unrestricted** to prevent OEM battery savers from interrupting background updates. *(When all three system permissions are already granted, the System & Permissions section collapses automatically with an **"All granted"** badge — tap it anytime to inspect or adjust individual permissions.)*

---

## 6. Device-Specific Quirks (Xiaomi / HyperOS, Samsung, OnePlus)

### Xiaomi / Redmi / POCO (MIUI & HyperOS)
* **Crucial Setting:** In **Developer Options**, you **must enable** both:
  1. *USB Debugging*
  2. **USB Debugging (Security Settings)** (requires SIM card insertion on MIUI).
  Without this toggle enabled, MIUI blocks apps from executing install commands via ADB!

### Samsung (One UI)
* Samsung aggressively puts background processes into deep sleep.
* Go to **Settings ➔ Apps ➔ Shizuku ➔ Battery** and set it to **Unrestricted**.
* Under **Apps ➔ ApkUp ➔ Battery**, also set battery usage to **Unrestricted** to ensure background update checks run on schedule.

### OnePlus / OPPO / Realme (ColorOS / OxygenOS)
* Disable "Auto-freeze" or "Background execution limit" for both Shizuku and ApkUp in system battery settings.
