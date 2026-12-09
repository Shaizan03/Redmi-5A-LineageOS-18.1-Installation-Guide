
# LineageOS 18.1 Installation — Redmi 5A

## Overview

This document records my successful installation
of LineageOS 18.1 (Android 11) on the Xiaomi
Redmi 5A, upgrading from MIUI 11 (Android 8.1).

## Device Compatibility

| Specification | Details |
|---|---|
| Device | Xiaomi Redmi 5A |
| Model | MCI3B |
| Codename | riva |
| RAM | 3 GB |
| Storage | 32 GB |
| Original OS | MIUI 11 |
| Target OS | LineageOS 18.1 |
| Android Version | 11 |
| Architecture | ARM64 ROM |
| ROM Type | Unofficial |
| Recovery | OrangeFox R10.1 |

## Files Used

### 1. Custom ROM

`lineage-18.1-20220511-UNOFFICIAL-Mi8937.zip`

### 2. Custom Kernel

`Mi8937-Kernel-4.9.315-20220524-b595a171d482.zip`

### 3. Google Apps

`MindTheGapps-11.0.0-arm64-20230922_081122.zip`

### 4. Custom Recovery

`OrangeFox-riva-stableR10.1_O1.zip`

These are the exact filenames used during my
successful installation.

Original download sources and file authenticity
must be verified before attempting installation.

## Prerequisites

- Unlocked bootloader
- Working OrangeFox Recovery
- Compatible ROM, kernel and GApps
- Backup of important personal data
- Verified MIUI recovery backup
- Sufficient battery charge
- Reliable USB cable

Read the following documents before continuing:

- [Bootloader Unlocking](BOOTLOADER.md)
- [OrangeFox Recovery](RECOVERY.md)
- [MIUI Backup](BACKUP.md)

## Step 1 — Prepare Installation Files

Transfer the ROM, kernel and GApps ZIP files
to an accessible storage location on the device.

Do not extract the installation ZIP files.

## Step 2 — Boot into Recovery

Reboot the Redmi 5A into OrangeFox Recovery.

An available ADB command is:

```cmd
adb reboot recovery
```

## Step 3 — Wipe Partitions

During my successful installation, I selected
the following partitions in OrangeFox:

| Partition | Action |
|---|---|
| Dalvik / ART Cache | Wipe |
| Data | Wipe |
| Cache | Wipe |
| System | Not selected |
| Vendor | Not selected |
| Internal Storage | Not selected |

I performed a regular Data wipe rather than
using the Format Data option.

These selections describe my specific installation.
Other firmware versions or encryption states may
require a different procedure.

Wiping Data removes installed applications and
their data. Always create a backup first.

## Step 4 — Flash LineageOS

Open the OrangeFox ZIP installation section.

Select:

`lineage-18.1-20220511-UNOFFICIAL-Mi8937.zip`

Confirm the installation and check for errors.

## Step 5 — Flash Custom Kernel

After installing the ROM, install:

`Mi8937-Kernel-4.9.315-20220524-b595a171d482.zip`

This was the kernel used in my successful setup.

## Step 6 — Flash Google Apps

Before the first system boot, install:

`MindTheGapps-11.0.0-arm64-20230922_081122.zip`

The package must match the ROM's Android version
and architecture.

## Installation Order

The successful flashing sequence was:

1. LineageOS 18.1 ROM
2. Mi8937 custom kernel
3. MindTheGapps
4. Reboot System

Do not continue if any installation reports
a critical error.

## Step 7 — First Boot

After completing the installation, reboot
the device into the system.

The first boot may take longer than normal.

My Redmi 5A successfully booted into
LineageOS 18.1 based on Android 11.

## Step 8 — Initial Setup

- Complete Android setup.
- Configure Wi-Fi.
- Configure Google services.
- Test Google Play Store.
- Check basic device functionality.

I left the option to update Lineage Recovery
unchecked to preserve OrangeFox Recovery.

## Post-Installation Results

| Feature | Result |
|---|---|
| System Boot | Successful |
| Android Version | Android 11 |
| LineageOS | 18.1 |
| Wi-Fi | Working |
| Google Play Store | Working after initial issue |
| User Interface | Smooth in initial testing |
| OrangeFox Recovery | Retained |

## Known Limitations

- This is an unofficial LineageOS build.
- The ROM and kernel are older releases.
- Current security patch support is not verified.
- Long-term stability has not been tested.
- Not every hardware feature has been tested.
- Original MIUI backup restoration is untested.

## Final Result

Successfully upgraded my Redmi 5A from
Android 8.1 Oreo to Android 11.

The original MIUI backup remains safely
stored on my computer.

## Disclaimer

This document records my personal installation
experience and is not a universal flashing guide.

Custom ROM installation may cause data loss,
bootloops, security issues or device damage.

Verify all files, compatibility and installation
requirements before proceeding.

Proceed at your own risk.

## Credits

- LineageOS developers
- Mi8937 development community
- OrangeFox Recovery developers
- MindTheGapps developers
- Android open-source community

---

Giving an old smartphone a new life through
open-source Android development.
