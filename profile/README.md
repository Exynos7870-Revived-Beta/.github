<div align="center">

# Exynos 7870 Revived

**A clean, unified LineageOS 19.1 (Android 12L) ecosystem for Samsung Exynos 7870 devices.**

[![Android Version](https://img.shields.io/badge/Android-12L%20(LineageOS%2019.1)-3DDC84?logo=android&logoColor=white)](https://github.com/Exynos7870-Revived-Beta)
[![Chipset](https://img.shields.io/badge/Chipset-Samsung%20Exynos%207870-0078D7)](https://en.wikipedia.org/wiki/Exynos#Exynos_7_Octa_(7870))
[![Kernel](https://img.shields.io/badge/Kernel-ZephyrKernel%203.18-orange)](https://github.com/Exynos7870-Revived-Beta/android_kernel_samsung_exynos7870)
[![Devices](https://img.shields.io/badge/Supported%20Devices-9%20Models-blue)](https://github.com/Exynos7870-Revived-Beta#supported-devices)
[![OTA](https://img.shields.io/badge/OTA-Automated%20Updates-brightgreen)](https://github.com/Exynos7870-Revived-Beta/OTA)
[![License](https://img.shields.io/badge/License-GPL%20%2F%20Apache%202.0-blue.svg)](LICENSE)

<p align="center">
  <a href="#about">About</a> •
  <a href="#features">Features</a> •
  <a href="#supported-devices">Supported Devices</a> •
  <a href="#core-repositories">Repositories</a> •
  <a href="#kernel">Kernel</a> •
  <a href="#ota-updates">OTA System</a> •
  <a href="#quick-start">Quick Start</a> •
  <a href="#support">Support</a>
</p>

</div>

---

## About

Exynos 7870 Revived is an active community organization dedicated to reviving, maintaining, and updating smartphones powered by the Samsung Exynos 7870 SoC. We develop and distribute clean LineageOS 19.1 (Android 12L) ROMs, our custom ZephyrKernel, updated vendor HALs, and an automated OTA update network.

---

## Features

- **Unified LineageOS 19.1 Base**: Single shared codebase across all Exynos 7870 devices with consolidated common device and vendor trees.
- **Open-Source Audio (OSS HAL)**: Native OSS audio HAL implementation with custom mixer path routing for clean voice calls, media, and VoIP playback.
- **ZephyrKernel**: Custom Linux 3.18 kernel optimized specifically for Exynos 7870 with DTS alignments, camera driver fixes, and micro-USB OTG fallback support.
- **Updated VINTF & HAL Fragments**: Clean Treble compatibility layers resolving HIDL and HAL version conflicts.
- **Built-In OTA Updater**: Direct integration with LineageOS Updater application for seamless over-the-air updates.
- **Turnkey Local Manifests**: Modular XML manifests allowing full-tree synchronization with a single command.

---

## Supported Devices

Every device has dedicated device and vendor trees tracking our unified `lineage-19.1` branch:

| Device | Codename | Device Tree | Vendor Tree | Lunch Target |
| :--- | :--- | :--- | :--- | :--- |
| **Galaxy A3 (2017)** | `a3y17lte` | [device/a3y17lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_a3y17lte) | [vendor/a3y17lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_a3y17lte) | `lineage_a3y17lte-userdebug` |
| **Galaxy J5 (2017) / Pro** | `j5y17lte` | [device/j5y17lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j5y17lte) | [vendor/j5y17lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j5y17lte) | `lineage_j5y17lte-userdebug` |
| **Galaxy J6 (2018)** | `j6lte` | [device/j6lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j6lte) | [vendor/j6lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j6lte) | `lineage_j6lte-userdebug` |
| **Galaxy J7 Neo / Core / Nxt** | `j7velte` | [device/j7velte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j7velte) | [vendor/j7velte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j7velte) | `lineage_j7velte-userdebug` |
| **Galaxy J7 (2016)** | `j7xelte` | [device/j7xelte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j7xelte) | [vendor/j7xelte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j7xelte) | `lineage_j7xelte-userdebug` |
| **Galaxy J7 (2017) / Pro** | `j7y17lte` | [device/j7y17lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j7y17lte) | [vendor/j7y17lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j7y17lte) | `lineage_j7y17lte-userdebug` |
| **Galaxy On7 (2016) / J7 Prime** | `on7xelte` | [device/on7xelte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_on7xelte) | [vendor/on7xelte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_on7xelte) | `lineage_on7xelte-userdebug` |
| **Galaxy On7 Prime / J7 Prime 2** | `on7xreflte` | [device/on7xreflte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_on7xreflte) | [vendor/on7xreflte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_on7xreflte) | `lineage_on7xreflte-userdebug` |
| **Galaxy A6 (2018)** | `a6lte` | [device/a6lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_a6lte) | [vendor/a6lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_a6lte) | `lineage_a6lte-userdebug` |

---

## Core Repositories

| Repository | Purpose | Branch |
| :--- | :--- | :--- |
| **[universal7870-common (Device)](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_universal7870-common)** | Unified makefiles, overlays, audio policies, and sepolicy | `lineage-19.1` |
| **[universal7870-common (Vendor)](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_universal7870-common)** | Common proprietary blobs, HALs, and firmware packages | `lineage-19.1` |
| **[ZephyrKernel](https://github.com/Exynos7870-Revived-Beta/android_kernel_samsung_exynos7870)** | Custom Linux 3.18 kernel with Exynos 7870 driver improvements | `lineage-19.1` |
| **[hardware_samsung](https://github.com/Exynos7870-Revived-Beta/android_hardware_samsung)** | Samsung HAL interfaces, RIL interfaces, and USB controllers | `lineage-19.1` |
| **[Local Manifests](https://github.com/Exynos7870-Revived-Beta/android_manifest_samsung_universal7870-common)** | Local manifest files for all supported devices | `lineage-19.1` |
| **[OTA](https://github.com/Exynos7870-Revived-Beta/OTA)** | Device update metadata feeds for LineageOS Updater | `main` |
| **[Patches](https://github.com/Exynos7870-Revived-Beta/Patches)** | LineageOS 19.1 platform, framework, and HAL patches | `lineage-19.1` |
| **[Releases](https://github.com/Exynos7870-Revived-Beta/Releases)** | Pre-compiled ROM zip archives and recovery images | Main |

---

## Kernel

The organization maintains **ZephyrKernel** (`android_kernel_samsung_exynos7870`), a unified Linux 3.18 kernel for all Exynos 7870 devices.

Key highlights:
- Unified defconfigs for all 9 models reporting `CONFIG_LOCALVERSION="-ZephyrKernel"`.
- Fixed FIMC-IS vendor camera driver bindings and regional DTB handling.
- Optimized CPU/GPU frequency scaling governors and interactive tuning.
- Micro-USB OTG port fallback logic for devices without Type-C controllers.

---

## OTA Updates

Over-The-Air updates are fully integrated into our build system via `universal7870-common`:

```make
lineage.updater.uri=https://raw.githubusercontent.com/Exynos7870-Revived-Beta/OTA/main/{device}.json
```

When a new build is released, the corresponding `{device}.json` file in the [OTA repository](https://github.com/Exynos7870-Revived-Beta/OTA) is updated with the build timestamp, package hash, and download mirror. The Updater app notifies users directly on their device.

---

## Quick Start

### 1. Initialize Source Tree

```bash
# Initialize LineageOS 19.1 manifest
repo init -u https://github.com/LineageOS/android.git -b lineage-19.1 --git-lfs

# Add master 7870 local manifest
mkdir -p .repo/local_manifests
curl -sL https://raw.githubusercontent.com/Exynos7870-Revived-Beta/android_manifest_samsung_universal7870-common/lineage-19.1/7870.xml -o .repo/local_manifests/7870.xml

# Sync repositories
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

### 2. Build for Your Device

```bash
# Set up build environment
source build/envsetup.sh

# Lunch target (example: Galaxy J7 2017)
lunch lineage_j7y17lte-userdebug

# Compile ROM package
m bacon -j$(nproc --all)
```

---

## Support

If our work keeps your device running and you would like to support ongoing development:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-batuhantrkgl-yellow?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/batuhantrkgl)

- **Telegram**: [@batuhantrkgl](https://t.me/batuhantrkgl)
- **Donations**: [buymeacoffee.com/batuhantrkgl](https://buymeacoffee.com/batuhantrkgl)

---

<div align="center">
  <sub>Maintained by <a href="https://github.com/batuhantrkgl">Batuhan Türkoğlu</a> and the Exynos 7870 Revived Team</sub>
</div>
