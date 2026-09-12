# Exynos 7870 Revived

Open-source Android system bringup, kernel development, and device maintenance for Samsung devices powered by the Exynos 7870 chipset.

---

## Overview

Exynos 7870 Revived is a dedicated initiative focused on delivering a clean, modern, and unified LineageOS 19.1 (Android 12L) experience across Samsung Exynos 7870 smartphones. The project features unified device trees, open-source audio HAL integration, updated VINTF compatibility, the in-house ZephyrKernel, and a centralized OTA update infrastructure.

---

## Supported Devices

All supported devices have dedicated device and vendor trees targeting the unified `lineage-19.1` branch:

| Device Model | Codename | Device Tree | Vendor Tree | Target Lunch Combo |
| :--- | :--- | :--- | :--- | :--- |
| Samsung Galaxy A3 (2017) | `a3y17lte` | [android_device_samsung_a3y17lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_a3y17lte) | [android_vendor_samsung_a3y17lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_a3y17lte) | `lineage_a3y17lte-userdebug` |
| Samsung Galaxy J5 (2017) / Pro | `j5y17lte` | [android_device_samsung_j5y17lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j5y17lte) | [android_vendor_samsung_j5y17lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j5y17lte) | `lineage_j5y17lte-userdebug` |
| Samsung Galaxy J6 (2018) | `j6lte` | [android_device_samsung_j6lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j6lte) | [android_vendor_samsung_j6lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j6lte) | `lineage_j6lte-userdebug` |
| Samsung Galaxy J7 Neo / Core / Nxt | `j7velte` | [android_device_samsung_j7velte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j7velte) | [android_vendor_samsung_j7velte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j7velte) | `lineage_j7velte-userdebug` |
| Samsung Galaxy J7 (2016) | `j7xelte` | [android_device_samsung_j7xelte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j7xelte) | [android_vendor_samsung_j7xelte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j7xelte) | `lineage_j7xelte-userdebug` |
| Samsung Galaxy J7 (2017) / Pro | `j7y17lte` | [android_device_samsung_j7y17lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_j7y17lte) | [android_vendor_samsung_j7y17lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_j7y17lte) | `lineage_j7y17lte-userdebug` |
| Samsung Galaxy On7 (2016) / J7 Prime | `on7xelte` | [android_device_samsung_on7xelte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_on7xelte) | [android_vendor_samsung_on7xelte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_on7xelte) | `lineage_on7xelte-userdebug` |
| Samsung Galaxy On7 Prime (2018) / J7 Prime 2 | `on7xreflte` | [android_device_samsung_on7xreflte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_on7xreflte) | [android_vendor_samsung_on7xreflte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_on7xreflte) | `lineage_on7xreflte-userdebug` |
| Samsung Galaxy A6 (2018) | `a6lte` | [android_device_samsung_a6lte](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_a6lte) | [android_vendor_samsung_a6lte](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_a6lte) | `lineage_a6lte-userdebug` |

---

## Core Repositories

* **Common Device Tree**: [android_device_samsung_universal7870-common](https://github.com/Exynos7870-Revived-Beta/android_device_samsung_universal7870-common) (`lineage-19.1`)
  Shared build rules, overlays, SELinux policies, camera shims, and common configurations.
* **Common Vendor Tree**: [android_vendor_samsung_universal7870-common](https://github.com/Exynos7870-Revived-Beta/android_vendor_samsung_universal7870-common) (`lineage-19.1`)
  Shared proprietary blobs, HAL wrappers, and vendor definitions.
* **Kernel Source (ZephyrKernel)**: [android_kernel_samsung_exynos7870](https://github.com/Exynos7870-Revived-Beta/android_kernel_samsung_exynos7870) (`lineage-19.1`)
  Consolidated Linux 3.18 kernel source for all Exynos 7870 variants, with DTS alignments and driver fixes.
* **Hardware HAL**: [android_hardware_samsung](https://github.com/Exynos7870-Revived-Beta/android_hardware_samsung) (`lineage-19.1`)
  Samsung hardware interfaces with micro-USB OTG fallback support.
* **Local Manifests**: [android_manifest_samsung_universal7870-common](https://github.com/Exynos7870-Revived-Beta/android_manifest_samsung_universal7870-common) (`lineage-19.1`)
  Contains complete local manifests to sync source code for individual devices or the entire family.
* **OTA Infrastructure**: [OTA](https://github.com/Exynos7870-Revived-Beta/OTA) (`main`)
  Houses real-time JSON update metadata parsed directly by the LineageOS Updater application.
* **Releases**: [Releases](https://github.com/Exynos7870-Revived-Beta/Releases)
  Official pre-release and stable build distribution repository.

---

## Synchronizing the Source Code

To initialize and build LineageOS 19.1 for Exynos 7870 devices:

1. Initialize the LineageOS source tree:
```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-19.1 --git-lfs
```

2. Add the master local manifest for all Exynos 7870 devices:
```bash
mkdir -p .repo/local_manifests
curl -sL https://raw.githubusercontent.com/Exynos7870-Revived-Beta/android_manifest_samsung_universal7870-common/lineage-19.1/7870.xml -o .repo/local_manifests/7870.xml
```

3. Synchronize the repositories:
```bash
repo sync -c -j$(nproc --all) --force-sync --no-clone-bundle --no-tags
```

---

## Over-The-Air (OTA) Updates

All builds generated through `universal7870-common` include the OTA update URI out of the box:
```make
lineage.updater.uri=https://raw.githubusercontent.com/Exynos7870-Revived-Beta/OTA/main/{device}.json
```
When updates are published, the LineageOS Updater checks the corresponding device JSON file in the `OTA` repository and notifies users directly on their phones.

---

## Community & Contact

* Project Lead: Batuhan Turkoglu ([Telegram: @batuhantrkgl](https://t.me/batuhantrkgl))
* Support the Project: [Buy Me a Coffee](https://buymeacoffee.com/batuhantrkgl)
