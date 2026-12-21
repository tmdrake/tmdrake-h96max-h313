# Hardware and OS

Read-only snapshot, 2026-12-20.

## Identity

| Property | Value |
|---|---|
| `ro.product.model` | `H96Max_H313` |
| `ro.product.brand` / `manufacturer` | `RockChip` / `RockChip` |
| `ro.product.device` / `name` | `rk3518_box_32` |
| `ro.product.board` | `RK3528` |
| `ro.board.platform` | `rk3528` |
| `ro.hardware` / `ro.boot.hardware` | `rk30board` |
| Device tree compatible | `rockchip,rk3518-evb1-ddr4-v10`, `rockchip,rk3528a` |
| Device tree model | `Rockchip RK3518 EVB1 DDR4 V10 Board` |
| `ro.build.real.id` | `RK3518_YT_V1313R1` |
| `ro.build.characteristics` | `tv` |

The box is sold as an "H313", but the hardware is a Rockchip RK3518, not an Allwinner H313. The RK3518 is a close relative of the RK3528, which is why the platform and board strings say `rk3528`.

## CPU

- 4 cores online (`0-3`), ARMv7 Processor rev 4, implementer `0x41` (ARM), part `0xd03` = Cortex-A53.
- Features include NEON, VFPv4, LPAE, AES, PMULL, SHA1, SHA2, CRC32.
- Frequencies: min 1.2 GHz, max 1.416 GHz (only those two steps listed). All four cores were at 1.416 GHz when sampled.
- Governor `interactive`; available: interactive, conservative, ondemand, userspace, powersave, performance.
- ABI: `armeabi-v7a, armeabi` only. **32-bit userspace**, `zygote32`. APKs must include 32-bit ARM native libs (or be pure Java/Kotlin).
- `lscpu` is not present (toybox).

## GPU

- `GLES: ARM, Mali-450 MP, OpenGL ES 2.0` (SurfaceFlinger). `ro.hardware.egl=mali`, driver `libGLES_mali.so`, `vendor.gmali.version=r7p0-00rel1-8`.
- `/sys/class/devfreq/ff700000.gpu`: 700 MHz current, 700/800 MHz available, governor `simple_ondemand`.
- `ro.opengles.version` = 131072 (0x20000 = ES 2.0).

## Memory

```
Mem:   1.9G total, ~1.3G used, ~590M free (~1.2G available)
Swap:  1.4G total (zram0), ~250M used
```

- MemTotal 2,045,284 kB.
- Swap is zram: `/dev/block/zram0`, 1,533,956 kB.
- `ro.config.low_ram=true` (low-RAM TV configuration, `TvLowRamOverlay`).

## Storage and partitions

eMMC `mmcblk1`, about 15,267,840 blocks of 1 KiB (about 14.6 GiB).

| Partition | Device | Size (KiB) | Role |
|---|---|---|---|
| security | mmcblk1p1 | 4096 | |
| uboot | mmcblk1p2 | 4096 | bootloader |
| trust | mmcblk1p3 | 4096 | TEE |
| misc | mmcblk1p4 | 4096 | bootloader messages |
| dtbo | mmcblk1p5 | 4096 | device tree overlays |
| vbmeta | mmcblk1p6 | 1024 | verified boot metadata |
| boot | mmcblk1p7 | 65536 | kernel + ramdisk |
| recovery | mmcblk1p8 | 98304 | |
| backup | mmcblk1p9 | 393216 | |
| cache | mmcblk1p10 | 393216 | `/cache` 320M |
| metadata | mmcblk1p11 | 65536 | `/metadata` 52M |
| baseparameter | mmcblk1p12 | 1024 | display parameters |
| super | mmcblk1p13 | 2359296 | dynamic partitions (system, vendor, product, ...) |
| userdata | mmcblk1p14 | 11866080 | `/data` 11G, ext4, file-based encryption |

`df -h` highlights:

```
/dev/block/dm-0       1.0G  /          (system, ext4, ro)
/dev/block/dm-3       129M  /vendor    (ro)
/dev/block/dm-2        47M  /system_ext
/dev/block/dm-7       753M  /product   (ro)
/dev/block/mmcblk1p10 320M  /cache
/dev/block/mmcblk1p14  11G  /data      (982M used, ~10G free)
/dev/fuse              11G  /storage/emulated
```

System partitions are mounted read-only ext4 (not EROFS despite the `erofs` feature flag). Dynamic partitions (`super`) are mapped through device-mapper (`dm-*`).

## Display

- Output: HDMI-A-1 connected and enabled; the DRM device also exposes `card0-TV-1` (composite AV).
- Android UI: `wm size` = 1280x720, `wm density` = 213 (property `ro.sf.lcd_density=160`). Only one Android display mode: 1280x720 @ 60 Hz. No HDR (`ro.surface_flinger.has_HDR_display=false`).
- HDMI sink mode list from `/sys/class/drm/card0-HDMI-A-1/modes`: 1920x1080 (several refresh rates), 1920x1080i, 1280x1024, 1280x720, 1024x768, 1440x480i, 800x600, 720x480(i).
- `vendor.hwc.resolution_mode` = `720x576p50` (property; doesn't match the 720p UI, noted as-is).
- HDMI-CEC service is present (`android.hardware.tv.hdmi.cec-service`).

So the TV can do 1080p, but Android is currently drawing at 720p. Worth checking the Rockchip display settings if 1080p output is wanted.

## Audio

`/proc/asound/cards`:

```
0 [rockchiphdmi ]: rockchip_hdmi - rockchip,hdmi
1 [rk3528acodec ]: simple-card - rk3528-acodec
2 [ROCKCHIPSPDIF]: simple-card - ROCKCHIP,SPDIF
```

All three are playback-only devices.

## USB

- Host controllers: `usb1` and `usb2` on the DWC3 xHCI (`fe500000.dwc3`, USB 2.0 at 480 Mb/s and USB 3.0 at 5000 Mb/s), `usb3` EHCI (`ff100000.usb`), `usb4` OHCI (`ff140000.usb`).
- Gadget/OTG: `sys.usb.controller=fe500000.dwc3`, `sys.usb.config=adb`, `persist.sys.usb.config=adb`. USB manager reported the gadget disconnected (no USB cable to a PC), as expected since ADB is over Wi-Fi.
- Features: `android.hardware.usb.host`, `android.hardware.usb.accessory`.
- No USB devices were attached at snapshot time.
- The external ports are USB-A, so a wired ADB connection to a PC needs a USB-A to USB-A cable and the OTG-capable port.

## Network: Wi-Fi, Bluetooth, Ethernet

- Wi-Fi/BT combo: Seekwave **SWT6621S** (modules `swt6621s_wifi`, `skw_sdio_lite`; driver `sv6160_wireless1`). Bluetooth stack reports `SKWBT`.
- Interfaces: `wlan0` up (connected), `eth0` present but down.
- Features: wifi, wifi.direct, ethernet, bluetooth, bluetooth_le. (The `nfc` feature is also declared, probably a firmware leftover; no NFC hardware expected.)
- Bluetooth profiles enabled include A2DP source, AVRCP target, HID host/device, OPP, PAN.

## Android build

| Property | Value |
|---|---|
| `ro.build.version.release` | 14 |
| `ro.build.version.sdk` | 34 |
| `ro.build.version.security_patch` | 2025-01-01 |
| `ro.build.id` | `UTT2.241219.001` |
| `ro.build.display.id` | `RZX.V01.20251224.0351` |
| `ro.build.date` | Wed Dec 24 03:51:02 UTC 2025 |
| `ro.build.type` / tags | `userdebug` / `release-keys` |
| `ro.build.flavor` | `rk3518_box_32-userdebug` |
| `ro.build.version.incremental` | `eng.root.20251224.035142` |
| `ro.rksdk.version` | `ANDROID14_MS_RKR2` |
| `ro.build.fingerprint` | `google/redfin/redfin:13/TQ2A.230305.008.F1/7679548:user/release-keys__2021-10-05` |
| `ro.product.first_api_level` | 34 |
| Kernel | `Linux 6.1.118 #212 SMP PREEMPT Wed Dec 24 03:43:35 UTC 2025 armv7l` |
| Default timezone / locale | `Asia/Shanghai` / `en-US` |
| Wi-Fi country code | `CN` |

The build fingerprint is **spoofed**: it claims to be a Google Pixel 5 (`redfin`) on Android 13, while the device really runs Android 14. This is common on generic TV boxes, often to pass app or Play compatibility checks.

Kernel and build are from December 2025; the security patch level is 2025-01-01.
