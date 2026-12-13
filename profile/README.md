<div align="center">

# Exynos 7870 Revived

**A clean, unified LineageOS (19.1 / 24.0) & Custom Recovery (TWRP / OrangeFox / PBRP) ecosystem for 19 Samsung Exynos 7870 phones & tablets.**

[![Android Version](https://img.shields.io/badge/Android-17%20(LineageOS%2024.0)%20%7C%2012L%20(19.1)-3DDC84?logo=android&logoColor=white)](https://github.com/Exynos7870-Revived-Beta)
[![Chipset](https://img.shields.io/badge/Chipset-Samsung%20Exynos%207870-0078D7)](https://en.wikipedia.org/wiki/Exynos#Exynos_7_Octa_(7870))
[![Kernel](https://img.shields.io/badge/Kernel-ZephyrKernel%203.18.140%20(5.4%20eBPF)-orange)](https://github.com/Exynos7870-Revived-Beta/android_kernel_samsung_exynos7870)
[![Devices](https://img.shields.io/badge/Supported%20Devices-19%20Models%20(13%20Phones%20%2B%206%20Tablets)-blue)](https://github.com/Exynos7870-Revived-Beta#supported-devices)
[![Recoveries](https://img.shields.io/badge/Recoveries-TWRP%20%7C%20OrangeFox%20%7C%20PBRP-purple)](https://github.com/Exynos7870-Revived-Beta/Releases)
[![OTA](https://img.shields.io/badge/OTA-Automated%20Updates-brightgreen)](https://github.com/Exynos7870-Revived-Beta/OTA)
[![License](https://img.shields.io/badge/License-GPL%20%2F%20Apache%202.0-blue.svg)](LICENSE)

<p align="center">
  <a href="#about">About</a> •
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

Exynos 7870 Revived is an active community organization dedicated to reviving, maintaining, and updating smartphones and tablets powered by the Samsung Exynos 7870 SoC. We develop and distribute clean **LineageOS 19.1 (Android 12L)** and **LineageOS 24.0 (Android 17)** ROMs, **TWRP 12.1 / OrangeFox (`fox_12.1`) / PitchBlack (`pbrp_12.1`)** custom recoveries, our custom **ZephyrKernel**, updated vendor HALs, and an automated OTA update network.

---

## Supported Devices

All **19 Exynos 7870 devices** (13 phones + 6 tablets) have dedicated device & vendor trees tracking `lineage-24.0` (and `twrp-12.1`, `fox_12.1`, `pbrp_12.1` for recoveries):

### Phones (13)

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
| **Galaxy A2 Core** | `a2corelte` | [device/a2corelte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_a2corelte) | [vendor/a2corelte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_a2corelte) | `lineage_a2corelte-userdebug` |
| **Galaxy M10** | `m10lte` | [device/m10lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_m10lte) | [vendor/m10lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_m10lte) | `lineage_m10lte-userdebug` |
| **Galaxy J7 (2018) / J7 Top** | `j7toplte` | [device/j7toplte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j7toplte) | [vendor/j7toplte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j7toplte) | `lineage_j7toplte-userdebug` |
| **Galaxy Feel (SC-04J)** | `a3xpremiumlte` | [device/a3xpremiumlte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_a3xpremiumlte) | [vendor/a3xpremiumlte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_a3xpremiumlte) | `lineage_a3xpremiumlte-userdebug` |

### Tablets (6)

| Device | Codename | Device Tree | Vendor Tree | Lunch Target |
| :--- | :--- | :--- | :--- | :--- |
| **Galaxy Tab A 10.1 (2016) Wi-Fi** | `gtaxlwifi` | [device/gtaxlwifi](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_gtaxlwifi) | [vendor/gtaxlwifi](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_gtaxlwifi) | `lineage_gtaxlwifi-userdebug` |
| **Galaxy Tab A 10.1 (2016) LTE** | `gtaxllte` | [device/gtaxllte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_gtaxllte) | [vendor/gtaxllte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_gtaxllte) | `lineage_gtaxllte-userdebug` |
| **Galaxy Tab A 10.1 S-Pen Wi-Fi** | `gtanotexlwifi` | [device/gtanotexlwifi](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_gtanotexlwifi) | [vendor/gtanotexlwifi](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_gtanotexlwifi) | `lineage_gtanotexlwifi-userdebug` |
| **Galaxy Tab A 10.1 S-Pen LTE** | `gtanotexllte` | [device/gtanotexllte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_gtanotexllte) | [vendor/gtanotexllte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_gtanotexllte) | `lineage_gtanotexllte-userdebug` |
| **Galaxy Tab Active2 (LTE / Wi-Fi)** | `gtactive2lte` | [device/gtactive2lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_gtactive2lte) | [vendor/gtactive2lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_gtactive2lte) | `lineage_gtactive2lte-userdebug` |
| **Galaxy Tab A 10.1 Advanced Wi-Fi** | `gtaxladwifi` | [device/gtaxladwifi](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_gtaxladwifi) | [vendor/gtaxladwifi](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_gtaxladwifi) | `lineage_gtaxladwifi-userdebug` |

---

## Core Repositories

| Repository | Purpose | Branches |
| :--- | :--- | :--- |
| **[universal7870-common (Device)](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_universal7870-common)** | Unified makefiles, overlays, audio policies, and sepolicy | `lineage-24.0`, `lineage-19.1` |
| **[universal7870-common (Vendor)](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_universal7870-common)** | Common proprietary blobs, HALs, and firmware packages | `lineage-24.0`, `lineage-19.1` |
| **[ZephyrKernel](https://github.com/Exynos7870-Revived-Beta/android_kernel_samsung_exynos7870)** | Unified Linux 3.18.140 kernel with Linux 5.4 eBPF & F2FS/EXT4 encryption | `lineage-24.0`, `lineage-19.1-bpf`, `twrp-12.1` |
| **[hardware_samsung](https://github.com/Exynos7870-Revived-Beta/android_hardware_samsung)** | Samsung HAL interfaces, RIL interfaces, and USB controllers | `lineage-24.0`, `lineage-19.1` |
| **[Local Manifests](https://github.com/Exynos7870-Revived-Beta/android_manifest_samsung_universal7870-common)** | Local manifest files for all 19 supported devices | `lineage-24.0`, `lineage-19.1` |
| **[OTA](https://github.com/Exynos7870-Revived-Beta/OTA)** | Device update metadata feeds for LineageOS Updater | `main` |
| **[Patches](https://github.com/Exynos7870-Revived-Beta/Patches)** | Platform, framework, and HAL patches | `lineage-24.0`, `lineage-19.1` |
| **[Releases](https://github.com/Exynos7870-Revived-Beta/Releases)** | Automated CircleCI pipelines & releases for TWRP, OrangeFox, PBRP | `main`, `fox_12.1`, `pbrp_12.1` |

---

## Kernel

The organization maintains **ZephyrKernel** (`android_kernel_samsung_exynos7870`), a unified Linux 3.18.140 kernel for all 19 Exynos 7870 phones and tablets.

Key highlights:
- Unified defconfigs and DTBs for all 19 models reporting `CONFIG_LOCALVERSION="-ZephyrKernel"`.
- Backported **Linux 5.4 eBPF** (`CONFIG_BPF_SYSCALL`, `CONFIG_BPF_JIT`, `CONFIG_CGROUP_BPF`) for modern Android networking.
- Enabled `CONFIG_EXT4_ENCRYPTION`, `CONFIG_FS_ENCRYPTION`, `CONFIG_F2FS_FS_ENCRYPTION`, and `CONFIG_RD_LZMA`.
- Fixed FIMC-IS vendor camera driver bindings, Synaptics recovery touch handling, and regional DTB handling.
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
# Initialize LineageOS manifest (lineage-24.0 or lineage-19.1)
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs

# Add master 7870 local manifest (all 19 devices)
mkdir -p .repo/local_manifests
curl -sL https://raw.githubusercontent.com/Exynos7870-Revived-Beta/android_manifest_samsung_universal7870-common/lineage-24.0/7870.xml -o .repo/local_manifests/7870.xml

# Sync repositories
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

### 2. Build for Your Device

```bash
# Set up build environment
source build/envsetup.sh

# Lunch target (example: Galaxy J6 2018)
lunch lineage_j6lte-userdebug

# Compile ROM package
m bacon -j$(nproc --all)
```

---

## Support

If our work keeps your device running and you would like to support ongoing development:

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-batuhantrkgl-yellow?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/batuhantrkgl)

- **Telegram**: [@batuhantrkgl](https://t.me/batuhantrkgl)
- **Donations**: [buymeacoffee.com/batuhantrkgl](https://buymeacoffee.com/batuhantrkgl)
