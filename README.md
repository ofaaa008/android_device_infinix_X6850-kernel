# Infinix X6850 (MT6789) kernel artifacts

Prebuilt kernel payload for the LineageOS 23.2 device tree. Everything here is
extracted from the stock firmware package
`X6850-15.1.2.180SP05(BASE001PF001AZ)`; no kernel source exists for this device.

Regenerate with:

```
cd ../android_device_infinix_X6850
make kernel DUMP=<dump-dir>
```

which runs `tools/populate-kernel-tree.sh` (unpack boot + vendor_boot, decode the
vendor_boot ramdisk fragment table, pull the module sets).

## Contents

| Path | Source | Size |
| --- | --- | --- |
| `Image.gz` | `boot.img` kernel section | 19,659,735 B |
| `dtb/01_dtbdump_MT6789.dtb` | `vendor_boot.img` appended DT | 208,711 B |
| `dtbo.img` | `dtbo.img` partition | 8 MiB |
| `ramdisk/*.ko` + `modules.load` | vendor_boot ramdisk `lib/modules` | 220 modules |
| `vendor_dlkm/*.ko` + `modules.load` | `vendor_dlkm` partition | 211 modules |
| `boot-info.json`, `vendor_boot-info.json` | boot header decode | — |

`boot-info.json` records the header v4 fields (`header_size` 1584, page size
4096, cmdline `bootopt=64S3,32N2,64N2`). `vendor_boot-info.json` records the
single vendor ramdisk fragment (`platform`, type 1, 28,135,984 B) plus the
appended DT at `0x47c80000`.

## The vermagic mismatch is stock, not ours

```
kernel (boot.img)   5.10.237-android12-9-00014-gf82f7360927e-ab14119954
modules (all sets)  5.10.237-android12-9-g9ffd77b13b98-dirty
```

The kernel's own embedded `VERMAGIC_STRING` (read from the decompressed Image,
next to `SMP preempt mod_unload modversions aarch64`) is identical to its
`Linux version` banner, so this is a genuine difference between the kernel build
and the module build — not a cosmetic string.

`IKCONFIG` inside the kernel confirms:

```
CONFIG_MODVERSIONS=y
# CONFIG_MODULE_FORCE_LOAD is not set
# CONFIG_MODULE_SIG is not set
```

`/vendor/bin/init.insmod.sh` loads modules with a plain `insmod` / `modprobe`
(no `--force`), so a module whose vermagic does not match cannot be inserted.

Conclusion: whatever the stock firmware does, it does with this exact pairing.
This tree therefore reproduces stock byte-for-byte at the kernel level — same
`Image.gz`, same module set, same `modules.load` order — and makes no attempt to
"fix" the mismatch. **Never mix in a kernel or module set from another
firmware** (for example the user's `15.1.2.128SP02` build, whose kernel is
`5.10.237-android12-9-g9ffd77b13b98-dirty` and would actually match the modules
but not this package's boot image).

If modules turn out not to load on hardware, the fallback is to keep the stock
`boot.img` and `vendor_boot.img` flashed as-is and only replace `system`,
`system_ext`, `product` and `vendor`, which is a supported split for MTK
devices.

## Not included

`kernel-headers/`. A prebuilt kernel has no headers tree, and pointing
`TARGET_KERNEL_SOURCE` at a missing directory breaks the Soong generator. If
kernel headers are ever needed (for example by an out-of-tree module), they have
to be generated from the stock kernel's `IKCONFIG` blob and the vmlinux symbol
table.
