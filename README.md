<div align="center">

# Sweet Kernel — DVSTRG + KernelSU-Next v3.4.0-legacy

**Redmi Note 10 Pro (sweet / sweetin) · MIUI 14 · Android 13**

![Kernel](https://img.shields.io/badge/kernel-4.14.357-blue)
![KernelSU-Next](https://img.shields.io/badge/KernelSU--Next-v3.4.0--legacy%20(33294)-green)
![SuSFS](https://img.shields.io/badge/SuSFS-v2.1.0-orange)
![Hook](https://img.shields.io/badge/hook-manual-lightgrey)
![Device](https://img.shields.io/badge/device-sweet%20%2F%20sweetin-red)

</div>

A custom build of the [DVSTRG kernel](https://github.com/devestrog/android_kernel_xiaomi_sm6150) (v23.2 base) with the KernelSU-Next driver updated from **v3.2.0-legacy** to **v3.4.0-legacy (33294)** — the last KernelSU-Next version that still supports the manual hook on 4.14 NON-GKI kernels — with **SuSFS v2.1.0** ported on top.

Looking for a **Redmi Note 10 Pro (sweet) kernel with KernelSU-Next and SuSFS for MIUI 14**? Ready-made MIUI kernels for this phone top out at KernelSU-Next v3.2.0. This is a tested, flashable **AnyKernel3 zip** that brings the newest possible KernelSU-Next (**v3.4.0-legacy, 33294, manual hook**) plus **SuSFS v2.1.0** to the Redmi Note 10 Pro / Note 10 Pro Max (sweet / sweetin) on MIUI 14 / Android 13 — root hiding with SuSFS, Zygisk Next support, SELinux Enforcing.

> **Why v3.4.0 and not newer?** KernelSU-Next v3.4.1+ dropped the manual hook. Its new arm64 hook needs kernel 4.19+, so it can never run on this phone's 4.14 kernel. v3.4.0-legacy is the ceiling for sweet — and this build gets you there.

## Tested on

| | |
|---|---|
| Device | Redmi Note 10 Pro (sweet, M2101K6G) |
| ROM | MIUI Global 14.0.8.0 (TKFMIXM) |
| Android | 13 |
| Kernel | 4.14.357-openela-dvstrg-kns |
| Manager | KernelSU-Next v3.4.0-spoofed (33294) |
| Hook mode | Manual |
| SuSFS | v2.1.0 (NON-GKI), supported |
| SELinux | Enforcing |

Verified working on a real device: root, modules, superusers and Zygisk Next all carry over from the previous kernel.

## Download

Grab the flashable zip from the [**Releases**](../../releases) page:

```
sweet-kernel-dvstrg-kns-v3.4.0-legacy-ksun33294.zip
```

SHA256: `f9fa3a785428b77ffa258a8e581aa5159b0a7f0fcf911c826e24da6b220defa5`

## Install

1. **Back up first.** In OrangeFox/TWRP, back up **Boot** and **DTBO**. Keep the backup somewhere safe — that is your rollback.
2. Flash the zip in OrangeFox/TWRP (AnyKernel3 — it flashes boot + dtb + dtbo itself). The zip is unsigned, which is normal for AnyKernel3.
3. Reboot to system. First boot may take a little longer than usual.
4. Install the matching manager: **`KernelSU_Next_v3.4.0-spoofed_33294-release.apk`** from the [KernelSU-Next v3.4.0 release](https://github.com/KernelSU-Next/KernelSU-Next/releases/download/v3.4.0/KernelSU_Next_v3.4.0-spoofed_33294-release.apk) (scroll to v3.4.0 — do **not** take the latest release).
5. Open the manager and confirm it shows **v3.4.0-legacy (33294)**, **Manual** hook and **SuSFS v2.1.0**.

### ⚠️ Important

- **Never install the "new available version". Other then v3.4.0 cannot work on a 4.14 kernel.
- Manager and driver versions must match — 33294 manager with this 33294 kernel.
- MIUI 14 / Android 13 only. Do not flash on AOSP ROMs or other devices.
- If anything goes wrong, restore your Boot + DTBO backup in recovery and reinstall the old manager.

## What's inside

- Base: DVSTRG kernel v23.2 (`devestrog/android_kernel_xiaomi_sm6150`), the exact source of the stock DVSTRG release
- KernelSU-Next driver replaced with upstream **v3.4.0-legacy**, manual hook pinned in `sweet_defconfig` (`CONFIG_KSU_MANUAL_HOOK=y`)
- **SuSFS v2.1.0** driver-side port cherry-picked from devestrog's fork and hand-merged where upstream changed (notably `setuid_hook.c`); kernel-tree-side SuSFS was already v2.1.0 in DVSTRG
- One upstream build fix for kernels < 4.19 (`sulog/event.c` timespec API)
- Compat backports the KernelSU-Next setup applies to the tree (`path_umount`, seccomp `filter_count`)

Full build details, toolchain and every change vs v23.2 are in [README-BUILD.md](README-BUILD.md).

## Build from source

```bash
git clone -b ksun-v3.4.0-legacy https://github.com/SaeedX302/sweet-ksun340-kernel.git
cd sweet-ksun340-kernel
# AOSP clang r416183b (12.0.5) + aarch64-linux-android-4.9 gcc, see README-BUILD.md
make ARCH=arm64 O=../build-out sweet_defconfig
make ARCH=arm64 O=../build-out -j$(nproc)
```

Note: the shipped kernel reports driver version **33294** because it was built with the SuSFS port uncommitted (KernelSU version = 30000 + commit count + 289). Building the committed tree as-is reports 33296; use `KSU_VERSION_OVERRIDE=33294` if you want an exact match with the release manager.

## FAQ

**Which is the latest KernelSU-Next for Redmi Note 10 Pro?**
v3.4.0-legacy (33294). Newer versions (v3.4.1, v3.4.2 / 33355) dropped the manual hook and require kernel 4.19+, so they cannot work on sweet's 4.14 NON-GKI kernel.

**Does this kernel have SuSFS?**
Yes — SuSFS v2.1.0, supported and shown as such in the KernelSU-Next manager, for root hiding on MIUI 14.

**Which ROMs does it work on?**
MIUI 14 / Android 13 (tested on MIUI Global 14.0.8.0 TKFMIXM). Not for AOSP ROMs.

**Which manager app do I install?**
KernelSU-Next v3.4.0-spoofed (33294) — the version must match the driver. Do not install v3.4.2.

**Will my modules and superusers survive?**
Yes. They live in `/data/adb`, which flashing a kernel does not touch. Verified on a real device: 18 superusers, 5 modules, Zygisk Next working after the flash.

**How do I go back?**
Restore your Boot + DTBO backup in OrangeFox/TWRP and reinstall your previous manager.

## Credits

- [devestrog](https://github.com/devestrog) — DVSTRG kernel base and the SuSFS v2.1.0 fork this port came from
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next) team — root driver
- [sidex15 / SuSFS](https://gitlab.com/simonpunk/susfs4ksu) — SuSFS
- [osm0sis](https://github.com/osm0sis) — AnyKernel3
- [Saeedx302](https://github.com/osm0sis) — maintained
## Disclaimer

Flash at your own risk. This kernel is tested on one device with one ROM; your setup may differ. Always keep a Boot + DTBO backup and know how to restore it before flashing. Nobody is responsible for a bricked phone but the person holding it.

---

<div align="center">

Built and maintained by **SaeedX302** · TSun Studio

XDA thread: https://xdaforums.com/t/kernel-miui-14-sweet-dvstrg-based-kernel-with-kernelsu-next-v3-4-0-legacy-33294-susfs-v2-1-0.4814374/

</div>
