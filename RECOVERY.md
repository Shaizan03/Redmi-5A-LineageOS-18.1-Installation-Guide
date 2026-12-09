
# OrangeFox Recovery — Redmi 5A

## Overview

This document describes the custom recovery used
during my successful Redmi 5A LineageOS installation.

## Recovery Information

| Specification | Details |
|---|---|
| Recovery | OrangeFox |
| Version | R10.1 Stable |
| Device | Xiaomi Redmi 5A |
| Codename | riva |
| Compatibility | Android Oreo |
| Installation Status | Successful |

## Recovery File Used

`OrangeFox-riva-stableR10.1_O1.zip`

## Requirements

- Unlocked bootloader
- Compatible OrangeFox recovery
- ADB and Fastboot tools
- USB data cable
- Sufficient battery charge

## Bootloader Preparation

Before installing a custom recovery, ensure that
the bootloader is unlocked.

Check the bootloader status:

```cmd
fastboot oem device-info
```

## Recovery Installation

The Oreo-compatible OrangeFox R10.1 recovery
was successfully installed on my Redmi 5A.

The exact flashing commands and original download
source will be added after verification.

Do not flash a recovery intended for another device
or an incompatible Android firmware version.

## Recovery Features Used

- System backup
- Partition backup
- ZIP installation
- Partition wiping
- Custom ROM installation
- Custom kernel installation
- Google Apps installation

## Important Safety Notes

- Always verify the device codename.
- Never flash incompatible recovery images.
- Create a backup before wiping partitions.
- Avoid unnecessary partition formatting.
- Keep a copy of the original MIUI firmware.

## Preserving OrangeFox

During the LineageOS setup, the option to update
Lineage Recovery was left unchecked to preserve
OrangeFox Recovery.

## Final Status

- [x] OrangeFox recovery installed
- [x] Recovery successfully booted
- [x] MIUI backup created
- [x] ROM installation completed
- [x] OrangeFox retained

## Credits

Thanks to the OrangeFox Recovery development
team and the Redmi 5A development community.

---

Part of the Redmi 5A LineageOS 18.1
Installation Guide project.
