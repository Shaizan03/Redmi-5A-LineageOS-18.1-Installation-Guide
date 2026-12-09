
# Bootloader Unlocking — Redmi 5A

## Overview

This document describes my experience unlocking the
bootloader of the Xiaomi Redmi 5A before installing
LineageOS 18.1.

## Device Information

| Specification | Details |
|---|---|
| Device | Xiaomi Redmi 5A |
| Model | MCI3B |
| Codename | riva |
| MIUI Version | 11.0.2.0 Global Stable |
| Build | OCKMIXM |
| Android Version | 8.1 Oreo |
| Computer OS | Windows 11 |
| Python Version | 3.11.9 |

## Requirements

- Windows computer
- USB data cable
- Android SDK Platform Tools
- Compatible USB drivers
- Python
- Sufficient phone battery
- Backup of important personal data

## Important Warning

Unlocking the bootloader may erase personal data
and reduce device security.

Always verify your device model and back up
important files before proceeding.

## Device Preparation

1. Enable Developer Options.
2. Enable USB Debugging.
3. Enable OEM Unlocking, if available.
4. Connect the phone to the computer.
5. Authorize USB debugging.

## ADB Connection

Check whether the device is detected:

```cmd
adb devices
```

Reboot the device into Fastboot mode:

```cmd
adb reboot bootloader
```

Verify Fastboot connectivity:

```cmd
fastboot devices
```

## Unlocking Method

During my installation journey, I successfully used
an unofficial Python-based Xiaomi bootloader
unlocking method involving miunlock and migate.

This is not an official Xiaomi-supported method.

Exact tool versions, source links and unlocking
commands require further verification before
being published here.

Never share Xiaomi account credentials,
authentication tokens or device identifiers.

## Bootloader Verification

After unlocking, the bootloader status was checked:

```cmd
fastboot oem device-info
```

The relevant successful results were:

```text
Device unlocked: true
Device critical unlocked: true
```

## Final Status

- [x] ADB connectivity established
- [x] Fastboot connectivity established
- [x] Bootloader successfully unlocked
- [x] Critical unlock status verified
- [x] Ready for custom recovery installation

## Security Considerations

An unlocked bootloader reduces protection against
unauthorized system modifications.

Do not relock the bootloader while running an
incompatible custom ROM or recovery.

## Conclusion

The Redmi 5A bootloader was successfully unlocked,
allowing the installation of OrangeFox Recovery
and LineageOS 18.1.

---

Part of the Redmi 5A LineageOS 18.1
Installation Guide project.
