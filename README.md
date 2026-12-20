<div align="center">

# ◈ ONEPORT STORAGE FIX

### External storage. Restored.

**Xiaomi Pad 5 (nabu) · Samsung One UI 8.0 Port**

![Version](https://img.shields.io/badge/version-0.9.0-6366f1?style=for-the-badge)
![Device](https://img.shields.io/badge/device-nabu-ff6900?style=for-the-badge)
![Root](https://img.shields.io/badge/root-KernelSU-16a34a?style=for-the-badge)
![Status](https://img.shields.io/badge/status-experimental-f59e0b?style=for-the-badge)

**An independent project by ARYAN SINGH STUDIO**

[Features](#features) · [Compatibility](#compatibility) · [Installation](#installation) · [Roadmap](#roadmap) · [Releases](https://github.com/dapperdude404/oneport-storage/releases)

</div>

---

## Overview

ONEPORT is a device-specific, systemless storage compatibility module for **Xiaomi Pad 5 running a port of Samsung One UI 8.0**. It addresses external NTFS storage mounting failures without replacing the kernel or Samsung's volume daemon (`vold`).

The project prioritizes offline access, reversible changes and safe handling of removable media.

> [!IMPORTANT]
> This is an experimental project for the nabu One UI port, not a universal Android module. The earlier device-specific builds were tested by the project owner; the public V0.9 build requires separate hardware validation.

## Features

| Capability | Status |
| :--- | :--- |
| NTFS mounting through NTFS-3G + FUSE | Tested on earlier builds |
| NTFS direct browsing in ES File Explorer | Tested on earlier builds |
| NTFS read/write | Reported working on V0.8 |
| Automatic startup and persistent preferences | Implemented; public build validation pending |
| Automatic filesystem discovery | V0.9 experimental |
| Native FAT32 pass-through | Native FAT32 verified on test device |
| exFAT | Experimental read-only |
| Offline operation | No network server required for normal mounting |
| Samsung My Files — NTFS | Not implemented |
| Safe eject and read-only default | Design features; validate before use |

## Compatibility

| Component | Target environment |
| :--- | :--- |
| Device | Xiaomi Pad 5 (nabu) |
| ROM | Samsung One UI 8.0 port |
| Android | 16 |
| Tested kernel family | 4.14.180-moon |
| Root solution | KernelSU |
| NTFS dependency | Termux root repository / NTFS-3G |
| File manager | ES File Explorer (earlier builds tested) |

Other Xiaomi models, stock HyperOS, other kernels and other One UI ports are outside the validated scope.

## Architecture

```mermaid
flowchart TD
    A[USB OTG / SD card reader] --> B[Filesystem discovery]
    B --> C{Android mounts natively?}
    C -->|Yes| D[Android storage manager]
    D --> E[Samsung My Files]
    C -->|No: supported filesystem| F[ONEPORT service]
    F --> G[NTFS-3G / FUSE or exFAT driver]
    G --> H[Offline file manager access]
```

ONEPORT leaves natively mounted volumes under Android's control. Its fallback mount is separate from native Android storage registration; this is why NTFS does not yet appear as a standard USB volume in Samsung My Files.

## Installation

> [!WARNING]
> Back up removable media before testing. Root modules can cause instability. Keep a known-working recovery option and never unplug a mounted drive during writes.

1. Confirm your device and ROM match the compatibility table.
2. In normal Termux, install the dependency:

   ```sh
   pkg install root-repo -y
   pkg install ntfs-3g -y
   ```
3. Safely unmount existing external storage.
4. Obtain the module ZIP from [Releases](https://github.com/dapperdude404/oneport-storage/releases) once published.
5. Install through KernelSU → Modules → Install from storage.
6. Reboot, reconnect the card and verify read-only access before enabling writes.

### Daily operation

Use the KernelSU module Action control to pause mounting and confirm safe unmount before removing the drive. Automatic mounting is intended to remove the need for daily terminal commands. Write access is opt-in and should only be enabled for backed-up media.

### Troubleshooting

For diagnostic purposes, open Termux, grant root with `su`, and run:

```sh
sm list-volumes all
sh /data/adb/modules/oneport_storage/storage.sh status
```

- If Android already mounts FAT32, use native Samsung My Files.
- If the NTFS volume is absent, reconnect the reader and check USB detection.
- If deletion is unsupported, verify whether the mount is read-only. Do not force a mount or bypass safety checks.
- If Samsung My Files does not list NTFS, use the compatible file-manager fallback; native registration is still pending.

## Roadmap

| Version | Milestone |
| :--- | :--- |
| V0.1–V0.3.1 | NTFS mounting, automation and read/write mount tests |
| V0.4 | File export bridge |
| V0.5–V0.6 | Direct offline browsing |
| V0.7 | NTFS / exFAT detection |
| V0.8 | Persistent NTFS write preferences |
| **V0.9** | **Filesystem discovery and native-volume diagnostics** |
| V1.0 | Native NTFS registration, notifications and safe eject — research target |

## Release status

Current target: **V0.9.0 public experimental prerelease**.

Release assets and the project website are pending publication. NTFS registration in Samsung My Files, standalone driver packaging and full exFAT read/write remain unfinished.

## Support & credits

Report issues using [GitHub Issues](https://github.com/dapperdude404/oneport-storage/issues). Include your ROM version, kernel, filesystem and relevant error logs; remove personal identifiers before sharing.

Built by **Aryan Singh · ARYAN SINGH STUDIO**.

Independent development project. Not affiliated with Samsung, Xiaomi, KernelSU or Termux. Third-party components retain their respective licenses.

---

<div align="center">

**ONEPORT** · Purpose-built for nabu.

[GitHub profile](https://github.com/dapperdude404) · [Project repository](https://github.com/dapperdude404/oneport-storage)

</div>
