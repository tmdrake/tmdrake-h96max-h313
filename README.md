# tmdrake-h96max-h313

Notes and documentation for a **LEFFOT H313 / H96Max\_H313** Android TV box (Rockchip RK3518) that is being turned into a custom media player.

Initial snapshot taken over Wi-Fi ADB on 2026-12-20 (read-only). On the same day the box was debloated, media players, browsers, and Projectivy Launcher were installed; see the status log.

> Privacy: serial numbers, MAC addresses, ADB GUIDs, Wi-Fi network names, and the box's LAN address are left out on purpose. `<LAN-IP>` stands for the box's address on the local network.

> **Warning (HDMI / `baseparameter`):** Do **not** force 1080p display settings or erase the `baseparameter` partition without first backing up `baseparameter` (1 MiB) from a working unit over ADB root. Also do **not** flash public "H96 Max H313" firmware images—those are for Allwinner H313 boards and are incompatible with this Rockchip RK3518 hardware. See [docs/recovery-fastboot-and-partitions.md](docs/recovery-fastboot-and-partitions.md).

## Quick specs

| Item | Value |
|---|---|
| Marketing name | LEFFOT H313 (reports model `H96Max_H313`) |
| SoC | Rockchip **RK3518** (device tree `rockchip,rk3518-evb1-ddr4-v10`, `rockchip,rk3528a`; platform `rk3528`) |
| CPU | 4x ARM Cortex-A53 (32-bit `armeabi-v7a`), 1.2-1.416 GHz, governor `interactive` |
| GPU | ARM **Mali-450 MP**, OpenGL ES 2.0, 700-800 MHz |
| RAM | 2 GB (about 1.9 GiB usable) + 1.5 GiB zram swap (8 MiB CMA pool at `0x7f800000`) |
| Storage | eMMC, 14,910 MB (`0x1d1f000` 512-byte sectors); `/data` 11 GB (about 10 GB free) |
| OS | Android 14 (SDK 34), Rockchip SDK `ANDROID14_MS_RKR2`, build `RZX.V01.20251224.0351`, **userdebug** |
| Kernel | Linux 6.1.118 |
| Display | HDMI (plus AV/composite). Android UI renders at 1280x720 @ 60 Hz; the HDMI sink lists modes up to 1920x1080 |
| Audio | HDMI, on-board codec (AV out), SPDIF |
| Network | Wi-Fi + Bluetooth combo (Seekwave SWT6621S over SDIO), 100M Ethernet |
| USB | USB host controllers (USB 2.0 + USB 3.0 xHCI, EHCI/OHCI), USB gadget/OTG on the DWC3 controller |
| Root | **Yes**: setuid `/system/xbin/su`, `su 0 id` gives uid 0 |
| SELinux | **Permissive** |
| Bootloader | **Unlocked** (`flash.locked=0`, verified boot `orange`); U-Boot `2017.09` |
| ADB | Network ADB on TCP **5555** is enabled by the firmware itself; wireless-debugging TLS port also active |

## ADB and root quickstart

From a PC with platform-tools on the same network:

```bash
adb connect <LAN-IP>:5555
adb -s <LAN-IP>:5555 shell
# on the box:
su 0 id                 # uid=0(root) ...
su 0 sh -c 'ls -la /'   # run a command as root (note: "su -c" fails on this build; use "su 0 sh -c")
```

- ADB shell logs in as `shell`, not root. Use `su 0` to get root.
- Network ADB on 5555 has **no pairing or authentication prompt** beyond the usual RSA key check on first connect. Keep the box on a trusted network (or a guest network).
- `adbd` itself runs as `shell`.

## Docs

- [docs/hardware-and-os.md](docs/hardware-and-os.md): SoC, CPU, GPU, RAM, storage and partitions, display, audio, USB, Wi-Fi/Bluetooth, Android build properties.
- [docs/security-and-packages.md](docs/security-and-packages.md): root, SELinux and bootloader state, listening ports, background processes, package inventory, and the debloat that was applied (with backups and verification).
- [docs/custom-player-notes.md](docs/custom-player-notes.md): ideas for turning it into a custom media player, plus the players, browsers, and launcher that are installed.
- [docs/recovery-fastboot-and-partitions.md](docs/recovery-fastboot-and-partitions.md): 1080p/`baseparameter` warning, Recovery and U-Boot Fastboot access, Rockchip Loader (`Rockusb`) mode and its 32 MiB `ExportImage` cap, full eMMC GPT partition table, UART serial console settings, and the verified full-ROM ADB backup & Fastboot recovery procedure.

## Roadmap: Custom OS / Repacked `super.img`

Compiling AOSP from scratch for the RK3518 is not practical without Rockchip's private Android 14 SDK and closed-source hardware blobs (Seekwave SWT6621S Wi-Fi/BT, Mali-450 GPU, HDMI, and hardware video decode). The planned path for a clean, repeatable custom OS image is to **repack our verified stock `super.img` dump**:

1. **Unpack dynamic partitions** (`system`, `product`, `system_ext`, `vendor`) from the golden stock `super.img` backup.
2. **Permanently strip vendor bloat** (the 9 disabled packages and background services listed in [docs/security-and-packages.md](docs/security-and-packages.md)) instead of disabling them per-device after setup.
3. **Bake in custom apps and defaults** — preinstall the chosen launcher, media/karaoke/display apps, default timezone (`America/New_York`), `build.prop` tweaks, and any startup scripts.
4. **Repack with `lpmake`** into a single flashable `super.img` so any new RK3518 unit can be provisioned in one `fastboot flash super` pass while keeping all stock kernel and vendor hardware drivers intact.

*Alternative worth keeping in mind:* because the bootloader is unlocked (`userdebug`, SELinux permissive) and uses Project Treble, a 32-bit Android 14 (`armeabi-v7a`) GSI can also replace just the `system` slot inside `super` while keeping stock `boot` and `vendor`, though it may need minor tweaks for HDMI audio or remote keymaps.

## Status / log

- 2026-12-20: Connected over Wi-Fi ADB at `<LAN-IP>:5555`, confirmed root, took the initial read-only snapshot, created this repo.
- 2026-12-20: Backed up 9 vendor/bloat APKs to `h96max-h313-backup/` on the PC, then disabled them with `pm disable-user` (reversible). UDP 30213 is gone and the vendor background processes stopped. Details in [docs/security-and-packages.md](docs/security-and-packages.md).
- 2026-12-20: Installed VLC 3.7.1, Kodi 21.3 Omega, Nova Video Player 6.6.16, Pluto TV 3.7.0 (leanback), and LocalNow 5.9.3. Tubi, Plex, and Zeam were not sideloaded (no clean automatic download source without a Play Store sign-in).
- 2026-12-20: Browsers: preinstalled Chrome 137 works but has no TV home-screen icon; its homepage/startup prefs are set to `https://flurrydynelabs.com/`. Installed TV Bro 3.2.0 (TV home-screen icon) with custom homepage `https://flurrydynelabs.com/`, verified loading.
- 2026-12-20: Installed Projectivy Launcher 4.74 and made it the default home; the Home button lands on Projectivy. Stock `com.google.android.tvlauncher` is kept enabled as a fallback. Details in [docs/custom-player-notes.md](docs/custom-player-notes.md).
- 2026-12-21: Documented Recovery/U-Boot Fastboot, Rockchip Loader mode (`VID_2207&PID_350C`), full 14-partition GPT layout, `RKDevTool` 32 MiB `ExportImage` cap, and UART console (`ttyFIQ0`, 1.5 Mbps).
- 2026-12-21 (verified recovery): Dumped a complete golden stock ROM over Wi-Fi ADB root from a second virgin unit (`gpt_idbloader_4m`, `mmcblk1boot0/1`, `security`, `uboot`, `trust`, `misc`, `dtbo`, `vbmeta`, `baseparameter`, `boot`, `recovery`, `backup.img.gz`, `super.img.gz`) and successfully revived Unit #1 from its boot freeze by flashing `misc`, `dtbo`, `vbmeta`, `boot`, `recovery`, `baseparameter`, and `super` (2.3 GiB, 33 sparse chunks) plus formatting `cache`/`metadata`/`userdata` via U-Boot Fastboot. Details in [docs/recovery-fastboot-and-partitions.md](docs/recovery-fastboot-and-partitions.md).
