# ONEPORT V0.9 — Native Storage Discovery Preview

**Device:** Xiaomi Pad 5 (nabu) running Samsung One UI 8.0 port with KernelSU.

Experimental public prerelease. Includes automatic discovery of a single unsupported volume, NTFS-3G/FUSE fallback, opt-in per-card NTFS write preference, native FAT32 pass-through, experimental exFAT read-only mounting, storage diagnostics and safe pause/eject controls. No Python or network server required for normal mounting.

Earlier device-specific V0.8 NTFS read/write operation was reported working by the project owner. This public V0.9 variant removes the private tester UUID, starts read-only and requires fresh hardware validation. Native Samsung My Files registration for NTFS and exFAT write support remain unfinished. Requires KernelSU and a trusted Termux NTFS-3G installation; executing Termux-supplied software as root involves trust and security risks. Back up media, keep a recovery method, and verify unmount before unplugging.

Archive integrity and SHA-256 verified. See repository README for installation and compatibility. Independent project; not affiliated with Samsung or Xiaomi.

**Aryan Singh · ARYAN SINGH STUDIO**
