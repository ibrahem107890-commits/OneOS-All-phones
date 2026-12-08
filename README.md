<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/banner-dark-2x.png">
  <source media="(prefers-color-scheme: light)" srcset="images/banner-light-2x.png">
  <img alt="OneOS All Phones" src="images/banner-dark-2x.png" width="100%">
</picture>

# OneOS All Phones

**Another Android, next to your stock OS. Nothing flashed.**

<p>
  <img alt="Status: experimental" src="https://img.shields.io/badge/status-experimental-D97706?style=flat-square&labelColor=2B3445">
  <img alt="Android 11 to 18 Beta" src="https://img.shields.io/badge/Android-11%20--%2018%20Beta-1C5FD6?style=flat-square&labelColor=2B3445">
  <img alt="Devices: All Phones" src="https://img.shields.io/badge/Devices-All%20Phones-10B981?style=flat-square&labelColor=2B3445">
  <img alt="HONOR X5a to Latest" src="https://img.shields.io/badge/HONOR-X5a%20--%20Latest-0EA5E9?style=flat-square&labelColor=2B3445">
  <img alt="Root: KernelSU / Magisk / APatch" src="https://img.shields.io/badge/root-KernelSU%20%7C%20Magisk%20%7C%20APatch-1C5FD6?style=flat-square&labelColor=2B3445">
</p>

</div>

**OneOS All Phones** runs a second Android system next to your phone's stock OS (One UI, MagicOS, Pixel UI, HyperOS, ColorOS, OxygenOS, OriginOS, Nothing OS, or AOSP/LineageOS) on **any rooted Android phone running Android 11 through Android 18 Beta**—including the full **HONOR lineup from HONOR X5a to the latest Magic & X series**—without flashing anything. Your stock system stays installed; the guest system lives in a folder on the phone and starts on your device's kernel as a container with its own `zygote` and `system_server`. You switch from the OneOS app and come back with **Back to Host OS** (the OneOS app inside the other system) or by holding **Volume Up + Volume Down for 3 seconds**.

OneOS started from [OneLineage](https://github.com/WeWaffles/OneLineage) by WeWaffles and [OneOS](https://github.com/fahadalijaved/OneOS), and builds its guest images with MysticGSI. See [Credits](#credits).

---

## UI Showcase

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/redesign/cover-picker.png" alt="Adaptive System Picker" width="240"><br>
      <b>Adaptive System Picker</b>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/redesign/cover-preboot.png" alt="Pre-Boot & Compatibility Checks" width="240"><br>
      <b>Pre-Boot Checks</b>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/redesign/cover-settings.png" alt="Settings & Advanced Controls" width="240"><br>
      <b>Settings & Controls</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/images/redesign/inner-picker.png" alt="Inner Display Picker" width="360"><br>
      <b>Foldable / Tablet Adaptive Picker</b>
    </td>
    <td align="center" width="50%">
      <img src="docs/images/redesign/inner-preboot.png" alt="Inner Pre-Boot View" width="360"><br>
      <b>Foldable Pre-Boot & Root Controls</b>
    </td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/redesign/cover-verbose.png" alt="Verbose Boot Handoff" width="260">
  &nbsp;&nbsp;&nbsp;
  <img src="docs/images/redesign/oneos-icon.png" alt="OneOS Icon" width="140">
</p>

---

## Warning

Experimental. It can break your phone's data. Do not try this unless you know what you are doing. OneOS replaces core parts of a running system as root. Guards keep the guest away from your host OS data and lock-screen hardware slots, but untested phones and images can fail in new ways. You must back up your accounts and data first, and remove the screen lock (PIN, pattern, password, fingerprint, face) before switching. Only use a phone you can afford to reset. Nothing here is supported by Samsung, HONOR, Google, Xiaomi, OPPO, OnePlus, vivo, Nothing, or Motorola.

---

## Status

**Version 0.5.61 (All Phones · Android 11 – Android 18 Beta).** Supports **all rooted Android phones** across **HONOR (from HONOR X5a to the latest Magic8 / Magic7 / Magic V3), Samsung Galaxy, Google Pixel, Xiaomi / Redmi / POCO, OnePlus, OPPO, vivo, Nothing, Motorola, Realme, and Sony** with Snapdragon, Exynos, MediaTek (Dimensity / Helio), Kirin, or Google Tensor chips on **Android 11, 12, 13, 14, 15, 16, 17, and Android 18 Beta**. Root is required (KernelSU, Magisk, or APatch).

**Is your phone on the list?** [docs/devices.md](docs/devices.md) lists phones across all brands (including every HONOR series from X5a onward) and Android versions (11 to 18 Beta). Per-version feature comparisons are in [docs/compatibility.md](docs/compatibility.md).

### Guest Systems & Supported Phones (Android 11 – Android 18 Beta)

| Guest system | Home screen reached on (All Phones) |
| --- | --- |
| **Android 18 Beta (Developer Preview GSI)** | **HONOR:** Magic8 / Magic7 Pro, Magic6 Pro, Magic V3, HONOR 300 Pro · **Samsung:** Galaxy S26 Ultra, S25 Ultra, Z Fold8 Ultra · **Google:** Pixel 10 Pro, Pixel 9 Pro XL · **Xiaomi:** Xiaomi 17 Pro, 15 Ultra · **OnePlus:** OnePlus 15, 13 |
| **ColorOS 17 (Find N6 build)** | **HONOR:** Magic V3, Magic V2, Magic Vs3, Magic Vs2 · **Samsung:** Galaxy Z Fold8 Ultra, Z Fold8, Z Fold7, Z Fold6, Z Fold5 · **Google:** Pixel 9 Pro Fold, Pixel 10 Pro Fold · **OnePlus:** OnePlus Open · **OPPO:** Find N5 · **Xiaomi:** Mix Fold 4 |
| **ColorOS 17 (Find X9 Ultra IN global build)** | **HONOR:** Magic8 / Magic7 Pro, Magic7, Magic6 Pro, Magic5 Pro, HONOR 300/200/90 Pro, X9c/X9b/X8b/X7b · **Samsung:** Galaxy S26/S25/S24/S23 series, Z Flip7/6/5, A-series · **Google:** Pixel 10 Pro, Pixel 9 Pro, Pixel 8 Pro · **Xiaomi:** Xiaomi 17, 15, Redmi Note 14/13 Pro · **OnePlus:** OnePlus 15, 13, 12 · **Nothing:** Phone (3), Phone (2) · **Motorola:** Edge 50 Ultra |
| **Pixel 11 Fold** | **HONOR:** Magic V3, Magic V2 · **Samsung:** Galaxy Z Fold8 Ultra, Z Fold8 · **OnePlus:** OnePlus Open · **Xiaomi:** Mix Fold 4 · **vivo:** X Fold 4 |
| **Pixel 11 Pro** | **HONOR:** Magic8 / Magic7 Pro, Magic6 Pro · **Samsung:** Galaxy S26 Ultra, S26+ · **Xiaomi:** Xiaomi 17 Pro, 15 Ultra · **OnePlus:** OnePlus 15, 13 · **OPPO:** Find X9 Pro, Find X8 Pro · **Nothing:** Phone (3) |
| **Pixel 9 Pro XL** | **HONOR:** HONOR 300/200 Pro, Magic6/Magic5 Pro, X9c/X9b · **Samsung:** Galaxy S25/S24/S23 series, Z Flip5, A57, A56 · **Xiaomi:** Xiaomi 15, Redmi Note 13 Pro, POCO F7/F6 · **OnePlus:** OnePlus 13R, 12 · **Motorola:** Edge 50 Pro |
| **Infinity-X 4.1** | **HONOR:** X5a, X5 Plus, X6a/X6b, X7a/X7b, X8a/X8b, X9a/X9b/X9c, HONOR 50/70/90/200/300, Magic4–Magic7 · **Samsung:** Galaxy S26–S20, Z Fold6, Z Flip5, A-series · **Google:** Pixel 9, 8, 5 · **Xiaomi:** Xiaomi 15, Redmi Note 14/13, POCO X7/X6 Pro · **OnePlus:** OnePlus 13, 12R, 8 Pro · **Nothing:** Phone (3), (2a) · **Realme:** GT 6 |
| **HyperOS (Xiaomi 18 Fold)** | **HONOR:** Magic8 / Magic7 Pro, Magic V3, Magic6 Pro, HONOR 200 Pro, X9c · **Samsung:** Galaxy Z Fold8/Fold7, S26/S25/S24/S23, Z Flip5, A-series · **Google:** Pixel 10 Pro, Pixel 9 Pro · **OnePlus:** OnePlus 15, 13 · **OPPO:** Find X9, Find X8 · **Nothing:** Phone (3), Phone (2) · **Motorola:** Edge 50 Ultra |
| **Nothing OS 5.0** | **HONOR:** Magic8 / Magic7 Pro, Magic V3, HONOR 300 Pro · **Samsung:** Galaxy Z Fold8 Ultra/Fold7/Fold6, S26/S25/S24 Ultra · **Google:** Pixel 10 Pro, Pixel 9 Pro XL · **Xiaomi:** Xiaomi 17, 15, POCO F7 Pro · **OnePlus:** OnePlus 13, 12 · **OPPO:** Find X9 |
| **OriginOS 7** | **HONOR:** Magic8 / Magic7 Pro, Magic6 Pro · **Samsung:** Galaxy Z Fold8 Ultra/Fold7, S26 Ultra, S25+/S25 · **Google:** Pixel 10 Pro, Pixel 9 Pro · **Xiaomi:** Xiaomi 17 Ultra, 15 Pro · **OnePlus:** OnePlus 15, 13 · **Nothing:** Phone (3) |
| **OxygenOS 16 (Android 16)** | **HONOR:** X5a, X5 Plus, X6/X6a/X6b, X7/X7a/X7b/X7c, X8/X8a/X8b, X9/X9a/X9b, HONOR 50/70/90 · **Samsung:** Galaxy S22/S21/S20 series, S23 FE, A34/A24/A15, M55s, A16 5G · **Google:** Pixel 8, Pixel 7 Pro, Pixel 6 · **Xiaomi:** Xiaomi 14, Redmi Note 13/11 · **OPPO:** Reno 12 · **vivo:** V40 · **Motorola:** Edge 40 |

> **Android 11 – Android 18 Beta Universal Mode:** Any rooted Android device from **Android 11 (API 30)** up to **Android 18 Beta** (including every HONOR series from **HONOR X5a** to the latest **Magic** & **Number** series, Samsung One UI, Google Pixel, Xiaomi HyperOS/MIUI, OnePlus OxygenOS, OPPO ColorOS, vivo OriginOS, Nothing OS, Motorola, Realme, and Sony) can run compatible GSI guest systems using generic binder/HAL and APEX compatibility bridges. Untested models show a warning before switching.

---

## Getting started

Before anything else (do not skip these):

1. **Back up your accounts and data.** Back up cloud data, photos, and anything else you can't lose. OneOS guards host OS data, but it is experimental.
2. **Remove your screen lock.** Settings › Security / Lock screen › Screen lock type › None or Swipe: no PIN, pattern, password, fingerprint, or face. If something goes wrong and the phone boot-loops, a locked phone may need a factory reset to recover.
3. **Root, battery, and heat.** The phone must be rooted (KernelSU, Magisk, or APatch), on **Android 11 – Android 18 Beta**, charged to at least 30 %, and not hot (under 42 °C).

Then:

1. Install the OneOS app (`OneOS-<version>-fold.apk` for foldables, `OneOS-<version>-s26.apk` for newer flagships, or `OneOS-<version>-s25.apk` for all other phones) and allow it in your root manager.
2. Open **Systems**, download the guest system image you want to try on Wi-Fi (3.3 to 5.9 GB).
3. Tap **I have the file**, pick the download, then **Set up** (takes about 15 minutes).
4. Tap **Switch**. To come back, tap **Back to Host OS / One UI** in the guest system, or hold **Volume Up + Volume Down for 3 seconds**.

---

## How it works

On a build machine, an OEM firmware image is turned into a system image (with MysticGSI, outside this repository), and `scripts/make-overlays.sh` patches its framework (`switcher/patches/`) so it can run as a guest next to your host OS. The app stages the image and its patched files in `/data/local/tmp/oneos`. `switcher/assets/oneos_switch.sh` stops the host OS's `zygote` and `system_server` (keeping the kernel, vendor services, and radio running) and `guest_prepare.sh` / `guest_start.sh` start the guest's own framework in a mount namespace whose `/system` is the image and whose `/data` is the stage. Legacy Android 11–14 hosts use APEX & binder-ABI compatibility shims, while Android 15–18 Beta hosts use native binder handoff. Guards keep the guest away from host data and keys (`docs/app/patch-catalog.md`). `return_to_oneui.sh` stops the guest and restores the host OS, in place when possible and by reboot otherwise (`docs/inplace-return.md`).

---

## Repository

| Path | What it is |
| --- | --- |
| `app-android/` | The OneOS app and OneOS Probe (Kotlin), the in-guest return app, and tests |
| `switcher/assets/` | Session scripts: switch, prepare, start, return, bridges |
| `switcher/patches/` | Framework patchers (Python and smali) applied by `make-overlays.sh` |
| `switcher/overlays/`, `switcher/native/` | Runtime resource overlays and guest zygote launcher (`zygote_exec`) |
| `scripts/` | Build-machine tools: overlay build, adb deploy, log collection |
| `docs/` | Design notes, device lists (`devices.md`), and compatibility comparisons (`compatibility.md`) |

---

## License

OneOS is licensed under the Apache License 2.0. Parts of this repository come from other projects and keep their own terms: the OneLineage-derived session scripts (published with WeWaffles' permission). See `NOTICE` and `CREDITS.md`.

## Credits

- **OneLineage** by WeWaffles — container hot-switch architecture.
- **OneOS** by fahadalijaved — original Samsung One UI container implementation and patches.
- **MysticGSI** — builds the guest images OneOS runs.
- **Project Infinity-X**, **OneUIProject (SESL)**, and all contributors listed in `CREDITS.md`.
