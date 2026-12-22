# Recovery, Fastboot, Loader Mode, and eMMC Partitions

Findings and verified full-ROM unbrick procedure from 2026-12-21.

## Warnings

### 1. Do not force 1080p display mode or wipe `baseparameter` without a stock backup
- The stock firmware renders Android UI at **1280x720 @ 60 Hz** and allocates only an **8 MiB CMA pool** (`0x7f800000`).
- Changing HDMI display output to 1080p or erasing the `baseparameter` partition can leave the box **frozen on the static boot splash logo** (no boot animation, no ADB).
- The factory `baseparameter` partition (1 MiB) uses Rockchip `BASP` v2.0 with **8 display slots (`DISP_0`–`DISP_7`)** at `0x9048`-byte stride plus a mirror copy—a minimal synthetic `BASP` image does not match it. Keep a verbatim dump of `baseparameter.img` from a working unit.

### 2. Boot freezes can also come from eMMC corruption in `super`
- On Unit #1, wiping `userdata`/`cache`/`metadata` (via both Fastboot and Recovery factory reset) and even flashing verbatim virgin `baseparameter`, `misc`, `dtbo`, `vbmeta`, `boot`, and `recovery` did **not** resolve the boot freeze/loop.
- Reflashing the read-only **`super`** partition (2.3 GiB, Android `system`/`vendor`/`product`/`odm`) from a virgin unit's dump **completely fixed the box**—indicating a silent bit-flip or flaky eMMC block inside `super` (rewriting all 2.3 GiB forced the eMMC controller to remap and rewrite clean data).
- Standard userspace changes (`pm disable-user`, sideloading APKs, Projectivy Launcher, browser prefs) only touch `/data` (`userdata`), not `super`, so they cannot corrupt `super`.

### 3. Do not flash public "H96 Max H313" firmwares
- Despite the marketing label (`LEFFOT H313` / `H96Max_H313`), this board uses a **Rockchip RK3518** (`rk3528` platform, device tree `rockchip,rk3518-evb1-ddr4-v10`).
- Publicly distributed "H96 Max H313" firmware images are for the **Allwinner H313** SoC and are completely incompatible.

---

## Recovery Mode & U-Boot Fastboot

- **Hardware Recovery button:** recessed pinhole button inside the **3.5 mm AV jack**.
- **USB connection:** requires a **USB A-to-A cable** connected to the box's OTG USB port.

### Reaching U-Boot Fastboot
Android Recovery's userspace `fastbootd` does **not** enumerate on USB because `sys.usb.controller` is unset in Recovery's `init.rc`. To get a working Fastboot connection:

1. Hold the recessed AV pinhole button while powering on to enter **Android Recovery**.
2. Choose **Enter fastboot**.
3. From `fastbootd`, choose **Reboot to bootloader** to enter **U-Boot Fastboot**.

### USB Driver & Fastboot Behavior
- **USB ID:** `USB\VID_18D1&PID_4D00` (`Android Bootloader Interface`).
- **Windows driver:** Google official USB Driver (`android_winusb.inf`, installable via `pnputil`).
- **U-Boot version:** `2017.09`.
- **Unlock/flashing quirk:** `fastboot getvar all` reports `unlocked:no`, yet `fastboot erase`, `fastboot format:ext4`, and `fastboot flash` execute successfully on `misc`, `dtbo`, `vbmeta`, `boot`, `recovery`, `baseparameter`, `super`, `cache`, `metadata`, and `userdata`.
- **Large partitions (`recovery`, `super`):** `fastboot flash super super.img` automatically converts the raw 2,415,919,104-byte image into 33 sparse chunks (~64 MiB each) and flashes them in ~2 minutes over USB 2.0.

---

## Rockchip Loader Mode (`Rockusb`)

### How to enter
1. Unplug wall power.
2. Press and hold the recessed pinhole button inside the **3.5 mm AV jack**.
3. Plug the USB A-to-A cable from the PC into the box's **OTG USB port** (power comes over USB).

### USB Driver & Tools (Windows)
- **USB ID:** `USB\VID_2207&PID_350C` (`Rockusb Device`).
- **Windows driver:** Rockchip `DriverAssitant_v5.14` (`rockusb.inf`).
- **Tool:** `RKDevTool v3.32` (set `Selected=2` in UTF-16LE `config.ini` for English UI). Connects as `Found One LOADER Device` with `14,910 MB` eMMC (`0x1d1f000` sectors).

### Known `RKDevTool` Loader Read Cap (32 MiB)
On this board's U-Boot, `RKDevTool`'s `ExportImage` in Loader mode reads cleanly only up to **LBA `65536` (`0x10000`, 32 MiB)**. Every byte at or above LBA `65536` is returned as `0xCC` padding.

Because `baseparameter`, `recovery`, `super`, and most of `boot` sit above 32 MiB, **do not rely on Loader `ExportImage` for full partition backups**. Dump partitions from a booted unit over ADB root instead (see below).

---

## eMMC GPT Partition Table

Dumped from LBA `0`–`63` of the `14,910 MB` eMMC (`512`-byte sectors):

| Partition | Start LBA (hex) | Start LBA (dec) | Sector Count (hex) | Sector Count (dec) | Size | Notes |
|---|---:|---:|---:|---:|---:|---|
| `security` | `0x00002000` | `8192` | `0x00002000` | `8192` | 4.0 MiB | |
| `uboot` | `0x00004000` | `16384` | `0x00002000` | `8192` | 4.0 MiB | U-Boot `2017.09` |
| `trust` | `0x00006000` | `24576` | `0x00002000` | `8192` | 4.0 MiB | |
| `misc` | `0x00008000` | `32768` | `0x00002000` | `8192` | 4.0 MiB | BCB / boot mode |
| `dtbo` | `0x0000a000` | `40960` | `0x00002000` | `8192` | 4.0 MiB | |
| `vbmeta` | `0x0000c000` | `49152` | `0x00000800` | `2048` | 1.0 MiB | |
| `boot` | `0x0000c800` | `51200` | `0x00020000` | `131072` | 64.0 MiB | Android boot v2, page size 2048, kernel 10,717,016 B, ramdisk 1,344,500 B at `0xa39000`, second 6,344,704 B |
| `recovery` | `0x0002c800` | `182272` | `0x00030000` | `196608` | 96.0 MiB | |
| `backup` | `0x0005c800` | `378880` | `0x000c0000` | `786432` | 384.0 MiB | |
| `cache` | `0x0011c800` | `1165312` | `0x000c0000` | `786432` | 384.0 MiB | `ext4` |
| `metadata` | `0x001dc800` | `1951744` | `0x00020000` | `131072` | 64.0 MiB | `ext4` |
| `baseparameter` | `0x001fc800` | `2082816` | `0x00000800` | `2048` | 1.0 MiB | Display/HDMI config (`BASP` v2.0, 8 slots) |
| `super` | `0x001fd000` | `2084864` | `0x00480000` | `4718592` | 2,304.0 MiB | Dynamic partitions (`system`/`vendor`/`product`/`odm`) |
| `userdata` | `0x0067d000` | `6803456` | `0x016a1fc0` | `23732160` | 11,588.0 MiB | `ext4` |

---

## UART Serial Console

The stock kernel command line enables a serial console on `uart8250,mmio32,0xff9f0000` (`ttyFIQ0`):

- **Baud rate:** `1,500,000` (1.5 Mbps), `8N1`
- **Voltage:** `3.3V` TTL (TX/RX/GND)

---

## Verified Full-ROM Backup & Unbrick Procedure

### 1. Dump a golden stock ROM from a working unit (read-only over Wi-Fi ADB)
Because the stock firmware includes root (`su 0`) and `/system/bin/gzip`, stream all partitions directly to the PC using `adb exec-out` (no temporary files written on the box, bypasses Loader mode's 32 MiB read cap):

```bash
adb connect <LAN-IP>:5555

# Small partitions & bootloader/GPT (raw)
adb -s <LAN-IP>:5555 exec-out "su 0 sh -c 'dd if=/dev/block/mmcblk1 bs=1M count=4 2>/dev/null'" > gpt_idbloader_4m.img
for p in security uboot trust misc dtbo vbmeta baseparameter boot recovery; do
  adb -s <LAN-IP>:5555 exec-out "su 0 sh -c 'dd if=/dev/block/by-name/$p bs=4M 2>/dev/null'" > "${p}.img"
done

# Large partitions (compressed on the fly; super.img.gz is ~1.22 GiB from 2.3 GiB raw, ~20 min over Wi-Fi)
adb -s <LAN-IP>:5555 exec-out "su 0 sh -c 'dd if=/dev/block/by-name/backup bs=4M 2>/dev/null | gzip -1'" > backup.img.gz
adb -s <LAN-IP>:5555 exec-out "su 0 sh -c 'dd if=/dev/block/by-name/super bs=4M 2>/dev/null | gzip -1'" > super.img.gz
```

*(Note: on Windows PowerShell, redirect via `System.Diagnostics.Process` binary `BaseStream.CopyTo` rather than `>` so PowerShell does not mangle binary bytes.)*

### 2. Unbrick a stuck unit via U-Boot Fastboot (~2 minutes)
Boot the target unit into **U-Boot Fastboot** (Recovery → **Enter fastboot** → **Reboot to bootloader**), decompress `super.img.gz` to `super.img`, and flash:

```bash
fastboot flash misc misc.img
fastboot flash dtbo dtbo.img
fastboot flash vbmeta vbmeta.img
fastboot flash boot boot.img
fastboot flash recovery recovery.img
fastboot flash baseparameter baseparameter.img
fastboot flash super super.img

fastboot erase cache && fastboot format:ext4 cache
fastboot erase metadata && fastboot format:ext4 metadata
fastboot erase userdata && fastboot format:ext4 userdata
fastboot reboot
```

Unplug the USB A-to-A cable and power-cycle on wall power + HDMI. Verified on 2026-12-21: Unit #1 booted cleanly to the Android 14 setup screen.
