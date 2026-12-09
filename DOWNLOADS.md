
# Downloads and Resources — Redmi 5A

## Overview

This document lists the files and tools used
during my successful installation of LineageOS
18.1 on the Xiaomi Redmi 5A (riva).

## 1. LineageOS 18.1 ROM

- Android Version: Android 11
- Build Date: 11 May 2022
- Build Type: Unofficial
- Platform: Mi8937

### Filename

`lineage-18.1-20220511-UNOFFICIAL-Mi8937.zip`

### Resources

- [LineageOS Website](https://lineageos.org/)
- [LineageOS GitHub](https://github.com/LineageOS)

Exact unofficial build download: Pending verification.

## 2. Mi8937 Custom Kernel

- Kernel Version: Linux 4.9.315
- Build Date: 24 May 2022

### Filename

`Mi8937-Kernel-4.9.315-20220524-b595a171d482.zip`

Exact kernel download: Pending verification.

## 3. OrangeFox Recovery

- Version: R10.1 Stable
- Device: Redmi 5A (riva)
- Compatibility: Oreo firmware

### Filename

`OrangeFox-riva-stableR10.1_O1.zip`

### Resources

- [OrangeFox Website](https://orangefox.tech/)
- [OrangeFox Downloads](https://orangefox.download/)

Exact recovery package download: Pending verification.

## 4. MindTheGapps

- Android Version: 11
- Architecture: ARM64
- Build Date: 22 September 2023

### Filename

`MindTheGapps-11.0.0-arm64-20230922_081122.zip`

### Download

- [MindTheGapps Android 11 ARM64 Releases](https://github.com/MindTheGapps/11.0.0-arm64/releases)

Select the release matching the filename above.

## 5. Android SDK Platform Tools

Platform Tools includes ADB and Fastboot,
which are useful for Android device communication
and bootloader operations.

### Official Download

- [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools)

## 6. Python

Python was used during the unofficial
bootloader unlocking process.

- Version Used: Python 3.11.9

### Official Download

- [Python 3.11.9](https://www.python.org/downloads/release/python-3119/)

## 7. Original MIUI Firmware

| Property | Details |
|---|---|
| Device | Redmi 5A |
| Codename | riva |
| MIUI | 11.0.2.0 Global Stable |
| Build | OCKMIXM |
| Android | 8.1 Oreo |

Original firmware download: Pending verification.

## File Verification

Always verify downloaded files before flashing.

Example SHA-256 command on Windows:

```cmd
certutil -hashfile "filename.zip" SHA256
```

Compare the result with a trusted checksum
published by the original developer.

A matching filename alone does not establish
file authenticity or device compatibility.

## Download Verification Status

| Component | Source Status |
|---|---|
| LineageOS ROM | Exact build source pending |
| Mi8937 Kernel | Exact build source pending |
| OrangeFox | Project website listed |
| MindTheGapps | Matching release identified |
| Platform Tools | Official website listed |
| Python | Official website listed |
| MIUI Firmware | Exact source pending |
| Bootloader Unlock Tool | Pending verification |

## Redistribution Policy

This repository contains documentation only.

ROMs, kernels, recovery images, Google Apps
and personal device backups are not hosted
in this repository.

All software belongs to its respective
developers and copyright holders.

## Security Warning

- Avoid unknown download websites.
- Verify device compatibility.
- Check file integrity before flashing.
- Do not share account credentials.
- Do not upload personal device backups.
- Older Android builds may contain security risks.

## Credits

Special thanks to:

- Xiaomi
- LineageOS developers
- Mi8937 development community
- OrangeFox Recovery developers
- MindTheGapps developers
- Google Android developers
- Python Software Foundation
- Open-source Android community

---

Part of the Redmi 5A LineageOS 18.1
Installation Guide project.
