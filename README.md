# ONEPORT Storage Fix

**ARYAN SINGH STUDIO · v0.9.0 Public Preview**

Offline external storage for rooted Android One UI ports. Built around KernelSU and Termux NTFS-3G, with automatic discovery and native FAT32 pass-through.

## Compatibility

- NTFS direct browsing and read/write reported working on the earlier v0.8 device-specific build using ES File Explorer.
- FAT32 native mounting and Samsung My Files notifications verified on the test tablet.
- exFAT read-only support is experimental.
- Native Samsung My Files registration for NTFS is not implemented.
- Public v0.9 build requires fresh hardware testing.

## Installation

Back up your data, safely eject existing external storage, install the release ZIP in KernelSU and reboot. NTFS requires the Termux root repository's ntfs-3g package. Read-only is the default; enable writes only for a backed-up selected drive. Always pause and confirm unmount before unplugging.

## Status

Experimental prerelease; not affiliated with Samsung, Xiaomi or KernelSU. No guarantee of compatibility with other devices. Release assets and project site pending publication.
