# Custom player notes

Practical notes for turning the H96Max_H313 into a dedicated custom media player. See "Installed apps" at the end for what is on the box now.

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

## Installed apps (2026-12-20)

The box is 32-bit `armeabi-v7a` only, so every APK below includes `armeabi-v7a` (or has no native libraries).

| App | Package | Version | ABI on box | Source |
|---|---|---|---|---|
| VLC for Android | `org.videolan.vlc` | 3.7.1 | armeabi-v7a | Official VideoLAN download |
| Kodi | `org.xbmc.kodi` | 21.3 (Omega) | armeabi-v7a | Official Kodi mirror |
| Nova Video Player | `org.courville.nova` | 6.6.16-20261218.2236 | armeabi-v7a | Official GitHub releases |
| Pluto TV (Android TV) | `tv.pluto.android` | 3.7.0-leanback | armeabi-v7a | Aptoide mirror; signature is Pluto TV's (SHA-1 `6A:AF:91:B1:...`) and marked as matching Google Play |
| LocalNow | `com.weathergroup.localnow` | 5.9.3 | armeabi-v7a | Aptoide mirror; signature matches the Google Play listing per Aptoide |
| TV Bro | `com.phlox.tvwebbrowser` | 3.2.0 (geckoExcluded, uses system WebView) | none (universal) | Official GitHub releases |
| Projectivy Launcher | `com.spocky.projengmenu` | 4.74 | armeabi-v7a | Official GitHub releases |
| Chrome (preinstalled) | `com.android.chrome` | 137.0.7151.72 | armeabi-v7a | `/product/app/Chrome` |

VLC, Kodi, Nova, Pluto TV, LocalNow, and TV Bro all show up on the TV home screen.

Not installed: **Tubi** (APKMirror/APKPure blocked automated download, Uptodown's download needs a Cloudflare check, the box has Play Store but no Google account), **Plex** and **Zeam** (no clean direct APK found). Tubi can be installed from the Play Store on the box after signing in, if wanted.

## Browsers and the FlurryDyne homepage

- **Chrome**: no `LEANBACK_LAUNCHER` activity, so it has no icon on the TV home screen (it can be opened from the all-apps list or by ADB). First launch showed Chrome's first-run screen; `/data/local/tmp/chrome-command-line` now contains `_ --disable-fre --no-first-run --no-default-browser-check`. In the profile `Preferences` file, `homepage` = `https://flurrydynelabs.com/`, `homepage_is_newtabpage` = false, home button shown, and startup set to open `https://flurrydynelabs.com/`. Opening `https://flurrydynelabs.com/` in Chrome was verified (address bar showed flurrydynelabs.com). Note: tapping Chrome's home button still showed the new-tab page, so the homepage preference may not be honored by this Chrome build on TV; the startup URL setting is the more reliable route. Chrome's phone-style UI is awkward with a TV remote.
- **TV Bro** (remote-friendly): homepage set to custom `https://flurrydynelabs.com/` by writing `home_page` and `home_page_mode` = 2 (custom) into `/data/data/com.phlox.tvwebbrowser/shared_prefs/main.xml.xml` as root while the app was stopped. Verified: the open tab was `https://flurrydynelabs.com/` ("Flurrydyne Lab's Manual Archive").

## Launcher: Projectivy

- Installed Projectivy Launcher 4.74 and ran `su 0 cmd package set-home-activity com.spocky.projengmenu/com.spocky.projengmenu.ui.home.MainActivity` (returned Success; `android.app.role.HOME` holder is now `com.spocky.projengmenu`).
- The firmware's Home key still sends an explicit intent to `com.google.android.tvlauncher/.MainActivity`, so the role alone was not enough. Projectivy's accessibility service handles this: it was enabled with
  `settings put secure enabled_accessibility_services com.spocky.projengmenu/com.spocky.projengmenu.services.ProjectivyAccessibilityService` and `settings put secure accessibility_enabled 1`.
- Projectivy's first-run onboarding was completed (notification access was already granted; anonymous usage/crash reporting prompt answered "No").
- Verified: `input keyevent KEYCODE_HOME`, including from inside TV Bro, lands on `com.spocky.projengmenu/.ui.home.MainActivity`.
- `com.google.android.tvlauncher` is still installed and enabled as a fallback.
- To go back: disable Projectivy's accessibility service (`settings put secure enabled_accessibility_services ""`) and run `cmd package set-home-activity com.google.android.tvlauncher/.MainActivity`.
