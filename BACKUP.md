
# MIUI Backup and Verification — Redmi 5A

## Overview

Before installing LineageOS 18.1, I created a
recovery backup of my original MIUI 11 system
using OrangeFox Recovery.

The purpose of this backup was to preserve
important partitions in case the custom ROM
installation failed.

## Original System Information

| Specification | Details |
|---|---|
| Device | Xiaomi Redmi 5A |
| Codename | riva |
| MIUI Version | 11.0.2.0 Global Stable |
| Android Version | 8.1 Oreo |
| Recovery | OrangeFox R10.1 |

## Backup Statistics

| Property | Result |
|---|---|
| Total Files | 27 |
| Total Size | 5,799,667,601 bytes |
| Approximate Size | 5.8 GB |
| Verification Method | SHA-256 |
| Files Verified | 12 |
| Verification Result | PASS |

## Partitions Backed Up

- Boot
- Data
- EFS
- Modem
- Persist
- Recovery
- System Image
- Vendor Image

## Backup Procedure

1. Boot into OrangeFox Recovery.
2. Open the Backup section.
3. Select the required partitions.
4. Create the recovery backup.
5. Transfer the backup to the computer.
6. Verify the integrity of the transferred files.
7. Preserve the backup before installing the ROM.

## Backup Location

The backup was stored locally on my Windows PC:

```text
C:\Redmi5A_Backup\MIUI11_OREO_BACKUP
```

## SHA-256 Verification

SHA-256 checksums were used to verify the
integrity of 12 backup files.

All 12 checked files passed verification.

Example command for calculating a file checksum:

```cmd
certutil -hashfile "backup-file" SHA256
```

Compare the generated checksum against the
corresponding trusted reference checksum.

Matching checksums confirm file integrity,
but do not guarantee successful restoration.

## Backup Limitations

- Internal storage was not included.
- The bootloader itself was not backed up.
- Restoration has not been tested.
- Not all 27 files were individually verified.

## Privacy and Security

The original backup files are not uploaded
to this public GitHub repository.

Recovery backups may contain:

- Personal data
- Device identifiers
- Account information
- Application data
- Sensitive device partitions

Never publicly upload EFS, modem or personal
data backups.

## Final Status

- [x] MIUI backup created
- [x] Backup transferred to computer
- [x] Backup size recorded
- [x] SHA-256 verification completed
- [x] All 12 checked files passed
- [x] Original backup preserved
- [ ] Backup restoration tested

## Conclusion

Creating and verifying a recovery backup was
an important safety measure before installing
LineageOS 18.1 on my Redmi 5A.

---

Part of the Redmi 5A LineageOS 18.1
Installation Guide project.
