# DVSTRG kernel for sweet + KernelSU-Next v3.4.0-legacy (33294)

Custom build for Redmi Note 10 Pro (sweet, M2101K6G), MIUI Global
14.0.8.0(TKFMIXM), Android 13. Built 2026-12-06.

## What this is

- Base: devestrog/android_kernel_xiaomi_sm6150 tag **v23.2** (full history
  included in this repo), the exact source of the DVSTRG kernel that ships
  KernelSU-Next v3.2.0 + SuSFS v2.1.0.
- Driver replaced with upstream **KernelSU-Next v3.4.0-legacy** — the last
  release that still supports manual hook on kernel 4.14 (v3.4.2 dropped it
  and needs kernel 4.19+, so it can never work on this phone).
- **SuSFS v2.1.0** ported on top of the driver (devestrog's fork commit,
  hand-merged where v3.4.0 had diverged).
- `CONFIG_KSU_MANUAL_HOOK=y` pinned in sweet_defconfig.
- One upstream build fix in the driver (sulog timespec on < 4.19 kernels).

Driver history: the driver's own repo with all 3,007 commits is
**SaeedX302/sweet-ksun340-kernelsu-next**. Here the driver is vendored as
plain files (see the "Replace KernelSU-Next..." commit) so this tree
builds standalone.

## Built kernel

- Reports: **KernelSU-Next version: 33294**, SuSFS v2.1.0, manual hook.
- Pair with manager `KernelSU_Next_v3.4.0-spoofed_33294-release.apk`.
- Flashable AnyKernel3 zip + the official v23.2 rollback zip are attached
  to this repo's GitHub Release `v3.4.0-legacy-ksun33294`.
  - New kernel zip SHA256:
    `f9fa3a785428b77ffa258a8e581aa5159b0a7f0fcf911c826e24da6b220defa5`
  - Rollback (stock DVSTRG v23.2) SHA256:
    `b99d353ec66115ee2ecd9cf4677709b5b1d451613e3752af29d273de170ec4f9`

## Rebuild

Toolchain used: AOSP clang 12.0.5 (r416183b) +
aarch64-linux-android-4.9 / arm-linux-androideabi-4.9 gcc.

```
make ARCH=arm64 CROSS_COMPILE=<gcc64>/bin/aarch64-linux-android- \
     CROSS_COMPILE_ARM32=<gcc32>/bin/arm-linux-androideabi- \
     CC=clang CLANG_TRIPLE=aarch64-linux-gnu- sweet_defconfig
make ARCH=arm64 ... -j3
```

Version note: KernelSU computes its version from the driver repo's commit
count. The shipped kernel was built while the driver changes were still
uncommitted, so it reports exactly 33294. A rebuild from the committed
driver snapshot reads 33296; force the shipped value with
`KSU_VERSION_OVERRIDE=33294` if exact parity matters.

## Flashing

Back up boot + dtbo first. Flash the zip in OrangeFox, reboot, install the
33294 manager. If anything misbehaves, flash the rollback zip (the exact
kernel this phone ran before) the same way.
