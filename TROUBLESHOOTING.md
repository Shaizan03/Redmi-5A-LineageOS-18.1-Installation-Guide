
# Troubleshooting — Redmi 5A LineageOS 18.1

## Overview

This document records issues encountered during
my Redmi 5A custom ROM installation journey,
along with solutions and useful diagnostic steps.

## Issue 1 — Bootloader Unlocking

### Problem

The bootloader needed to be unlocked before
installing a custom recovery and ROM.

### Resolution

An unofficial Python-based unlocking method
involving miunlock and migate was used successfully.

The unlock status was verified using:

```cmd
fastboot oem device-info
```

Successful result:

```text
Device unlocked: true
Device critical unlocked: true
```

The exact unlocking procedure requires further
verification before publication.

## Issue 2 — Recovery Compatibility

### Problem

Selecting a compatible recovery for the original
Android 8.1 Oreo firmware was important.

### Resolution

The following Oreo-compatible OrangeFox
recovery package was used:

`OrangeFox-riva-stableR10.1_O1.zip`

The recovery successfully booted and was used
for backup and ROM installation.

## Issue 3 — Backup Integrity

### Concern

A damaged or incomplete backup could make
recovery of the original MIUI system difficult.

### Resolution

- Created an OrangeFox recovery backup.
- Transferred 27 files to the computer.
- Recorded approximately 5.8 GB of backup data.
- Verified 12 files using SHA-256 checksums.
- All 12 checked files passed verification.

Restoration has not been tested.

## Issue 4 — Google Play Store Crashing

### Problem

Google Play Store initially experienced crashing
after installing LineageOS and MindTheGapps.

### Result

Google Play Store was subsequently confirmed
to be working.

The exact cause and corrective steps have not
been independently verified.

### General Troubleshooting Suggestions

If a similar issue occurs:

1. Verify the installed GApps package.
2. Check Android version compatibility.
3. Check ROM architecture compatibility.
4. Restart the device.
5. Check Google Play Store cache and app data.

These are general suggestions, not a confirmed
record of the exact fix used in my installation.

## Issue 5 — Mobile Hotspot Compatibility

### Problem

The Redmi 5A supports 2.4 GHz Wi-Fi and cannot
connect to a 5 GHz-only mobile hotspot.

### Configuration Used

The hotspot on my realme P1 5G was configured
with the following settings:

| Setting | Value |
|---|---|
| Hotspot Band | 2.4 GHz |
| Security | WPA2/WPA3 Personal |
| Wi-Fi 6 | Disabled |

If compatibility problems persist, WPA2 Personal
may be worth trying.

## Issue 6 — Preserving OrangeFox Recovery

### Concern

Updating Lineage Recovery could replace
the existing custom recovery.

### Resolution

The option to update Lineage Recovery
was left unchecked during setup.

OrangeFox Recovery was retained.

## Useful Diagnostic Commands

Check ADB connectivity:

```cmd
adb devices
```

Check Fastboot connectivity:

```cmd
fastboot devices
```

Check bootloader status:

```cmd
fastboot oem device-info
```

Check Android version:

```cmd
adb shell getprop ro.build.version.release
```

Check device codename:

```cmd
adb shell getprop ro.product.device
```

## General Safety Recommendations

- Never flash files intended for another device.
- Never ignore critical flashing errors.
- Keep a verified backup before modifying partitions.
- Do not format partitions unnecessarily.
- Do not relock the bootloader with an incompatible ROM.
- Never publish personal recovery backups.
- Verify download sources before flashing.

## Final Results

| Component | Status |
|---|---|
| Bootloader Unlock | Successful |
| OrangeFox Recovery | Working |
| MIUI Backup | Created |
| Backup Verification | 12 files passed |
| LineageOS Installation | Successful |
| Android 11 Boot | Successful |
| Google Play Store | Working |
| Wi-Fi | Working |

## Conclusion

The Redmi 5A successfully transitioned from
MIUI 11 to LineageOS 18.1.

This project demonstrates practical experience
with Android customization, troubleshooting,
data integrity verification and system recovery.

---

Part of the Redmi 5A LineageOS 18.1
Installation Guide project.
