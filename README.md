
# Redmi 5A — LineageOS 18.1 Installation Guide

![Device](https://img.shields.io/badge/Device-Redmi%205A-orange)
![Android](https://img.shields.io/badge/Android-11-green)
![ROM](https://img.shields.io/badge/ROM-LineageOS%2018.1-blue)
![Status](https://img.shields.io/badge/Status-Successful-brightgreen)

## About This Project

This repository documents my successful journey of upgrading
the Xiaomi Redmi 5A from MIUI 11 (Android 8.1 Oreo) to
LineageOS 18.1 (Android 11).

This project is based on my practical experience, including
bootloader unlocking, custom recovery installation, system
backup, ROM flashing and troubleshooting.


## Project Documentation

| Document | Description |
|---|---|
| [Bootloader](BOOTLOADER.md) | Bootloader unlocking |
| [Recovery](RECOVERY.md) | OrangeFox recovery |
| [Backup](BACKUP.md) | MIUI backup and SHA-256 verification |
| [Installation](INSTALLATION.md) | Complete ROM flashing process |
| [Troubleshooting](TROUBLESHOOTING.md) | Problems and solutions |
| [Downloads](DOWNLOADS.md) | Software and download resources |


## Device Specifications

| Specification | Details |
|---|---|
| Device | Xiaomi Redmi 5A |
| Model | MCI3B |
| Codename | riva |
| Processor | Qualcomm Snapdragon 425 |
| RAM | 3 GB |
| Storage | 32 GB |
| Original OS | MIUI 11 |
| Original Android | Android 8.1 Oreo |
| Custom ROM | LineageOS 18.1 (Unofficial) |
| New Android | Android 11 |
| Custom Recovery | OrangeFox R10.1 |
| Installation Status | Successful |

## Installation Roadmap

- [x] Device identification
- [x] Bootloader unlocking
- [x] OrangeFox recovery installation
- [x] MIUI system backup
- [x] SHA-256 backup verification
- [x] LineageOS 18.1 installation
- [x] Custom kernel installation
- [x] MindTheGapps installation
- [x] Successful Android 11 boot
- [x] Google Play Store testing

## Tools and Files Used

- Android SDK Platform Tools (ADB and Fastboot)
- OrangeFox Recovery
- LineageOS 18.1 Mi8937
- Mi8937 Linux 4.9.315 Kernel
- MindTheGapps Android 11 ARM64
- Windows 11

## Backup and Safety

A MIUI recovery backup was created before installing
the custom ROM.

- Backup size: Approximately 5.8 GB
- Total backup files: 27
- SHA-256 verification: 12 files passed

Backup restoration has not been tested.

## Final Result

The Redmi 5A successfully booted into Android 11
with LineageOS 18.1. Google Play Store was also
tested successfully.

## Disclaimer

This repository is for educational purposes.

Unlocking the bootloader and flashing custom ROMs
can cause data loss, security risks or device damage.

Always back up your data and verify device compatibility
before proceeding.

Proceed at your own risk.

## Credits

- Xiaomi
- LineageOS developers
- Mi8937 development community
- OrangeFox Recovery developers
- MindTheGapps developers
- Android open-source community

## Documentation Status

The installation was successful. Detailed installation
instructions, troubleshooting notes and verified download
sources will be added to this repository.

---
Giving an old smartphone a new life through open-source
Android development.
