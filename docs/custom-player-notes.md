# Custom player notes

Practical notes for turning the H96Max_H313 into a dedicated custom media player. Nothing here has been applied yet.

## Connecting over ADB (Wi-Fi)

The firmware starts network ADB on port 5555 at boot, so USB isn't needed.

```bash
adb connect <LAN-IP>:5555
adb devices -l          # <LAN-IP>:5555  device product:rk3518_box_32 model:H96Max_H313
adb -s <LAN-IP>:5555 shell
```

- If the box gets a new DHCP address, find it again (router client list, or a network scan for port 5555) or give it a DHCP reservation.
- Wireless debugging (TLS, port 46343 in the snapshot) is also on, but plain 5555 is simpler.
- Root from the shell: `su 0 sh -c '<command>'`.

## Installing apps

- 32-bit ARM only (`armeabi-v7a`). Pick APKs that include `armeabi-v7a` libraries.
- Android 14 blocks installing very old apps (target SDK below 23). If needed: `adb install --bypass-low-target-sdk-block old.apk`.
- Sideload: `adb install -r player.apk`. As root, `su 0 pm install -r /data/local/tmp/player.apk` also works.
- Unknown-sources installs are allowed (`install_non_market_apps=1`).

## Replacing the default launcher

The current default is `com.google.android.tvlauncher/.MainActivity`.

```bash
# see HOME apps
adb shell cmd package query-activities -a android.intent.action.MAIN -c android.intent.category.HOME
# make your app the home screen (Android 10+)
adb shell cmd package set-home-activity <your.package>/<your.package.HomeActivity>
# or with root, choose the preferred activity
adb shell su 0 cmd package set-home-activity <component>
```

If your player has no HOME activity, a lightweight launcher such as a simple TV app launcher can sit in front, or use an autostart approach below.

To go back: `adb shell cmd package set-home-activity com.google.android.tvlauncher/.MainActivity`.

## Kiosk / auto-start

- Simplest: make the player the HOME app, so it opens on boot and when Home is pressed.
- Boot receiver: an app with `RECEIVE_BOOT_COMPLETED` can start itself after boot.
- Root script: there's no `init.d`, and Magisk isn't installed. Options:
  - Add a custom `.rc` file under `/vendor/etc/init/` or `/system/etc/init/` (needs remounting read-only partitions read-write; back up first).
  - Install Magisk later for `service.d` boot scripts (bootloader is unlocked, so this is possible, but it's a bigger change).
- Keep the screen on: `adb shell settings put global stay_on_while_plugged_in 7` (the firmware already sets `ro.rk.screenoff_time` very high).
- Hide system bars / immersive mode from inside the player app.

## USB and storage

- USB sticks and drives mount automatically under `/storage/<UUID>`; list with `sm list-volumes all`.
- Internal shared storage is `/sdcard` (`/storage/emulated/0`), with about 10 GB free on `/data`.
- Push media: `adb push movie.mp4 /sdcard/Movies/`. For big libraries, a USB drive or network share (SMB/DLNA) is more practical; the box has Rockchip DLNA (`com.rockchip.mediacenter`).
- The microSD slot can add storage too.
- Ethernet (`eth0`) is available if Wi-Fi streaming isn't stable enough for high-bitrate video.

## Display and audio

- Android UI currently runs at 1280x720 @ 60 Hz, although the TV reports 1080p modes. Check Rockchip display settings (`Settings > Device Preferences > Display`, or the Rockchip output settings) if 1080p is wanted.
- Audio outputs: HDMI, AV analog codec, SPDIF. HDMI carries audio to the TV.

## Boot animation

- Current file: `/system/media/bootanimation.zip` (about 1.8 MB).
- No `bootanimation.zip` in `/product/media`, `/vendor/media`, `/oem/media`, or `/data/local`.
- To replace it (root, after backing up the original):

```bash
adb pull /system/media/bootanimation.zip bootanimation.orig.zip
adb push bootanimation.zip /data/local/tmp/
adb shell su 0 sh -c 'mount -o remount,rw / && cp /data/local/tmp/bootanimation.zip /system/media/bootanimation.zip && chmod 644 /system/media/bootanimation.zip && mount -o remount,ro /'
```

A bootanimation.zip is an uncompressed zip holding `desc.txt` plus numbered folders of PNG/JPG frames.

## Safety checklist before changing things

1. Back up vendor APKs you plan to remove (`adb pull`).
2. Keep network ADB on 5555 working.
3. Change one thing at a time and reboot to test.
4. Since the bootloader is unlocked, a bad system change can usually be recovered by reflashing with Rockchip tools, but keep the stock firmware image handy if one can be found.
