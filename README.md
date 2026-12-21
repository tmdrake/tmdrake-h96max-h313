# tmdrake-h96max-h313

Notes and documentation for a **LEFFOT H313 / H96Max\_H313** Android TV box (Rockchip RK3518) that is being turned into a custom media player.

Snapshot taken over Wi-Fi ADB on 2026-12-20. Everything was read-only: nothing on the box was changed, disabled, or uninstalled.

> Privacy: serial numbers, MAC addresses, ADB GUIDs, Wi-Fi network names, and the box's LAN address are left out on purpose. `<LAN-IP>` stands for the box's address on the local network.

## Quick specs

| Item | Value |
|---|---|
| Marketing name | LEFFOT H313 (reports model `H96Max_H313`) |
| SoC | Rockchip **RK3518** (device tree `rockchip,rk3518-evb1-ddr4-v10`, `rockchip,rk3528a`; platform `rk3528`) |
| CPU | 4x ARM Cortex-A53 (32-bit `armeabi-v7a`), 1.2-1.416 GHz, governor `interactive` |
| GPU | ARM **Mali-450 MP**, OpenGL ES 2.0, 700-800 MHz |
| RAM | 2 GB (about 1.9 GiB usable) + 1.5 GiB zram swap |
| Storage | eMMC, about 14.6 GiB raw; `/data` 11 GB (about 10 GB free) |
| OS | Android 14 (SDK 34), Rockchip SDK `ANDROID14_MS_RKR2`, build `RZX.V01.20251224.0351`, **userdebug** |
| Kernel | Linux 6.1.118 |
| Display | HDMI (plus AV/composite). Android UI renders at 1280x720 @ 60 Hz; the HDMI sink lists modes up to 1920x1080 |
| Audio | HDMI, on-board codec (AV out), SPDIF |
| Network | Wi-Fi + Bluetooth combo (Seekwave SWT6621S over SDIO), 100M Ethernet |
| USB | USB host controllers (USB 2.0 + USB 3.0 xHCI, EHCI/OHCI), USB gadget/OTG on the DWC3 controller |
| Root | **Yes**: setuid `/system/xbin/su`, `su 0 id` gives uid 0 |
| SELinux | **Permissive** |
| Bootloader | **Unlocked** (`flash.locked=0`, verified boot `orange`) |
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
- [docs/security-and-packages.md](docs/security-and-packages.md): root, SELinux and bootloader state, listening ports, background processes, package inventory, and a recommended debloat list (recommendations only, not applied).
- [docs/custom-player-notes.md](docs/custom-player-notes.md): ideas for turning it into a custom media player.

## Status / log

- 2026-12-20: Connected over Wi-Fi ADB at `<LAN-IP>:5555`, confirmed root, took the initial read-only snapshot, created this repo.
