# Security and packages

Read-only snapshot, 2026-12-20. The snapshot sections below describe the box before changes. **The debloat was applied later the same day; see "Debloat applied" at the end.**

## Root, SELinux, bootloader

| Check | Result |
|---|---|
| `su` binary | `-rwsr-sr-x root shell /system/xbin/su` (setuid + setgid, 5,688 bytes, SELinux label `su_exec`) |
| `su 0 id` | `uid=0(root) gid=0(root) ... context=u:r:su:s0` |
| SELinux | `Permissive` |
| `ro.debuggable` | `1` |
| `ro.secure` | `1` |
| Build type | `userdebug` |
| Bootloader | unlocked: `ro.boot.flash.locked=0`, `ro.boot.verifiedbootstate=orange`, `ro.oem_unlock_supported=1` |
| Encryption | `/data` file-based encryption (`ro.crypto.state=encrypted`) |
| Magisk | Not installed (no `/data/adb`, `/sbin/.magisk`, or `/system/bin/magisk`) |
| `init.d` | No `/system/etc/init.d` |

Root is built into the firmware (a `su` in `/system/xbin`), not added by Magisk. `su -c` fails on this build; use `su 0 <cmd>` or `su 0 sh -c '...'`.

## ADB configuration

| Property / file | Value |
|---|---|
| `service.adb.tcp.port` | `5555` (also set in `/vendor/build.prop` and by `/vendor/etc/init/hw/init.rk30board.rc`) |
| `service.adb.tls.port` | `46343` (wireless debugging) |
| `persist.adb.tls_server.enable` | `1` |
| `init.svc.adbd` | `running` (runs as user `shell`) |

Network ADB on port 5555 is turned on by the vendor firmware at boot, so no USB step was needed.

Other vendor init files: `/vendor/etc/init/hw/init.box.samba.rc` (Samba config exists, but no Samba process or port 445 was seen).

## Listening ports

From `su 0 ss -tulnp`:

| Proto | Port | Bind | Process | What it is |
|---|---|---|---|---|
| TCP | 5555 | all | `adbd` | Network ADB (unencrypted legacy TCP ADB) |
| TCP | 46343 | all | `adbd` | Wireless debugging (TLS) |
| TCP | 8008, 8009, 8443, 9000 | all | `com.google.android.apps.mediashell` | Google Cast receiver |
| TCP | 36593, 46425 | all | `com.google.android.apps.mediashell` | Cast receiver (dynamic) |
| TCP | 10042 | localhost | `com.google.android.apps.mediashell` | Cast receiver (local) |
| TCP | 6466, 6467 | all | `com.google.android.tv.remote.service` | Android TV Remote protocol (Google TV phone remote) |
| UDP | 1900 | all | `com.google.android.apps.mediashell` | SSDP discovery |
| UDP | 5353 | all | mdnsd, mediashell, system_server | mDNS |
| UDP | 35669, 38737 | all | mdnsd | mDNS |
| UDP | 50028, 49906 | all / localhost | mediashell | Cast |
| UDP | **30213** | all | **`com.sysserver.systemUpdate`** | Unknown; vendor "system update" service |

No telnet, SSH, or Samba listeners were seen.

## Running non-standard background processes

```
system   com.fuyao.elf.center          (runs as system uid)
system   com.sysserver.systemUpdate    (runs as system uid; owns UDP 30213)
system   com.rockchip.devicetest       (runs as system uid)
```

Everything else running was standard Android, Google TV, or Rockchip HAL services.

## Packages of interest (vendor / non-AOSP)

Most of these share `android.uid.system` (uid 1000), which gives them system-level privileges. "Requested" lists the permissions the app itself asks for.

| Package | APK path | Version | uid | Requested permissions / notes | State at snapshot |
|---|---|---|---|---|---|
| `com.hcy.remoteAceess` | `/system/app/GoogleMail/GoogleMail.apk` | 14 | system | INJECT_EVENTS, WRITE_SECURE_SETTINGS, SYSTEM_ALERT_WINDOW, QUERY_ALL_PACKAGES, INTERNET. Declares an **accessibility service** `RemoteMouseService`. Disguised folder name "GoogleMail". | installed, not stopped |
| `com.hcy.remoteAceessdesk` | `/system/app/RemoteHelper/RemoteHelper.apk` | 14 | system | Same set: INJECT_EVENTS, WRITE_SECURE_SETTINGS, SYSTEM_ALERT_WINDOW, QUERY_ALL_PACKAGES, INTERNET | stopped |
| `com.sysserver.systemUpdate` | `/system/priv-app/SysServer/SysServer.apk` | 80.0.6 | system | INSTALL_PACKAGES, RECOVERY, INTERNET, RECEIVE_BOOT_COMPLETED, mount/storage perms. **DEBUGGABLE.** Listening on UDP 30213. | **running** |
| `com.abupdate.fota_demo_iot` | `/system/app/Abupdate/Abupdate.apk` | 2.1.24 | system | Abupdate FOTA updater: INSTALL_PACKAGES, RECOVERY, location (incl. background), INTERNET, RECEIVE_BOOT_COMPLETED. DEBUGGABLE. | stopped |
| `com.www.intallapp` | `/system/app/installApp1/installApp1.apk` | 14 | system | INTERNET, SYSTEM_ALERT_WINDOW, WRITE_SETTINGS, location, Bluetooth, RECEIVE_BOOT_COMPLETED, storage. Name suggests a silent app installer. | installed, not stopped |
| `com.charon.rocketfly` | `/system/app/SkyRocketFly/SkyRocketFly.apk` | 2.0 | system | GET_TASKS, SYSTEM_ALERT_WINDOW, VIBRATE | stopped |
| `com.fuyao.elf.center` | `/data/app/...` (user-installed location, but system uid) | 9.10 | system | INJECT_EVENTS, READ_FRAME_BUFFER (screen capture), WRITE_SECURE_SETTINGS, SYSTEM_ALERT_WINDOW / overlay, KILL_BACKGROUND_PROCESSES, INTERNET, RECEIVE_BOOT_COMPLETED | **running** |
| `com.hcy.firstbt` | `/system/app/firstbt/firstbt.apk` | 8.3 | system | Bluetooth (incl. privileged), location, RECEIVE_BOOT_COMPLETED. Probably Bluetooth remote pairing helper. | installed |
| `com.luancher.apps` | `/system/priv-app/tvlauncehrapps/tvlauncehrapps.apk` | 14 | system | No requested permissions listed | installed |
| `com.hkw.simplelauncher` | `/system/app/SimpleAllApp/SimpleAllApp.apk` | 1.0 | app | POST_NOTIFICATIONS only. "All apps" list. | installed |
| `com.rockchips.mediacenter` | `/system/priv-app/MediaCenter/MediaCenter.apk` | 3.7.014 | system | **ACCESS_SUPERUSER**, INSTALL_PACKAGES, DELETE_PACKAGES, REQUEST_INSTALL_PACKAGES, SYSTEM_ALERT_WINDOW, INTERNET | stopped |
| `com.rockchip.mediacenter` | `/system/priv-app/DLNA/DLNA.apk` | | | Rockchip DLNA | |
| `com.rockchip.devicetest` | `/system/priv-app/HcyDeviceTest1/HcyDeviceTest1.apk` | | | Factory device test | **running** |
| `com.rockchip.wfd` | `/system/app/WifiDisplay/WifiDisplay.apk` | | | Miracast / Wi-Fi Display | |
| `com.android.smart.terminal` | `/system/priv-app/test/test.apk` | 14 | system | Folder named "test" | |

Accessibility: no accessibility services are enabled (`enabled_accessibility_services` = null).

### Assessment

- The disguised `GoogleMail` folder for `com.hcy.remoteAceess`, remote-control apps that can inject input events and change secure settings, an app (`com.fuyao.elf.center`) that can capture the screen and inject events, silent installers, and an unknown UDP listener from a debuggable "system update" app are all typical of cheap generic TV-box firmware, and some of them match known TV-box adware/remote-control behavior. Treat the box as untrusted until cleaned: don't sign in to important Google accounts on it, and keep it off sensitive networks.
- No outbound traffic was captured; this is a static look at packages, permissions, and ports only.

## Full package inventory

98 packages total: 7 third-party, 91 system.

### Third-party (`pm list packages -3`)

| Package | Notes |
|---|---|
| `com.google.android.youtube.tv` | YouTube for TV |
| `com.amazon.amazonvideo.livingroom` | Prime Video |
| `com.netflix.mediaclient` | Netflix |
| `cm.aptoidetv.pt` | Aptoide TV (third-party app store) |
| `com.apkpure.aegon` | APKPure (third-party app store) |
| `com.ionitech.airscreen` | AirScreen (AirPlay/Cast/Miracast receiver) |
| `com.fuyao.elf.center` | Vendor/unknown; system uid; see above |

### Non-Google, non-AOSP system apps

| Package | Path |
|---|---|
| `com.abupdate.fota_demo_iot` | /system/app/Abupdate |
| `com.charon.rocketfly` | /system/app/SkyRocketFly |
| `com.hcy.firstbt` | /system/app/firstbt |
| `com.hcy.remoteAceess` | /system/app/GoogleMail |
| `com.hcy.remoteAceessdesk` | /system/app/RemoteHelper |
| `com.hkw.simplelauncher` | /system/app/SimpleAllApp |
| `com.luancher.apps` | /system/priv-app/tvlauncehrapps |
| `com.rockchip.devicetest` | /system/priv-app/HcyDeviceTest1 |
| `com.rockchip.mediacenter` | /system/priv-app/DLNA |
| `com.rockchip.wfd` | /system/app/WifiDisplay |
| `com.rockchips.mediacenter` | /system/priv-app/MediaCenter |
| `com.sysserver.systemUpdate` | /system/priv-app/SysServer |
| `com.www.intallapp` | /system/app/installApp1 |
| `com.android.smart.terminal` | /system/priv-app/test |
| `com.android.inputmethod.latin` | /system/app/BoxLatinIME (Rockchip TV keyboard) |
| `com.android.inputmethod.pinyin` | /system/app/PinyinIME |

### Google system apps

`com.google.android.tvlauncher` (default launcher), `com.google.android.apps.mediashell` (Cast), `com.google.android.tv.remote.service`, `com.google.android.katniss` (voice search), `com.google.android.tvrecommendations`, `com.google.android.leanbacklauncher.partnercustomizer`, `com.google.android.gms`, `com.google.android.gsf`, `com.android.vending` (Play Store), `com.google.android.tts`, `com.google.android.marvin.talkback`, `com.google.android.feedback`, `com.google.android.onetimeinitializer`, `com.google.android.syncadapters.calendar`, `com.google.android.ext.shared`, `com.android.chrome`.

The rest are standard AOSP packages (Settings, SystemUI, providers, APEX modules, etc.).

### Default launcher

```
Launcher: ComponentInfo{com.google.android.tvlauncher/com.google.android.tvlauncher.MainActivity}
HOME activities: com.google.android.tvlauncher/.MainActivity (default), com.android.tv.settings/.system.FallbackHome
```

No packages are disabled (`pm list packages -d` is empty).

## Recommended debloat list (NOT applied)

Prefer `pm disable-user --user 0 <pkg>` or `pm uninstall -k --user 0 <pkg>` (per-user removal, reversible with `cmd package install-existing <pkg>`) over deleting system files.

| Priority | Package | Why |
|---|---|---|
| High | `com.hcy.remoteAceess` | Remote-control/accessibility app with input injection, disguised as GoogleMail |
| High | `com.hcy.remoteAceessdesk` | Companion remote-access app |
| High | `com.fuyao.elf.center` | Screen capture + input injection, runs as system, running now |
| High | `com.sysserver.systemUpdate` | Debuggable vendor updater with unknown UDP listener |
| High | `com.www.intallapp` | Suspected silent installer |
| Medium | `com.abupdate.fota_demo_iot` | Vendor OTA updater that can install packages; disable if OTA isn't wanted |
| Medium | `com.charon.rocketfly` | Unknown vendor app with overlay permission |
| Medium | `cm.aptoidetv.pt`, `com.apkpure.aegon` | Third-party app stores |
| Low | `com.rockchip.devicetest` | Factory test app, running |
| Low | `com.android.smart.terminal` | Unknown "test" priv-app; inspect before removing |
| Optional | `com.netflix.mediaclient`, `com.amazon.amazonvideo.livingroom`, `com.google.android.youtube.tv`, `com.ionitech.airscreen` | Only if not needed for the custom player |
| Keep | `com.hcy.firstbt` | Probably needed for the Bluetooth remote |
| Keep | `com.rockchips.mediacenter`, `com.rockchip.mediacenter` | Local media / DLNA playback, may be useful |

Before removing anything, pull the APKs for backup: `adb pull /system/app/GoogleMail/GoogleMail.apk`, and so on. Keep ADB working (don't touch `adbd` settings) so there's always a way back in.

## Debloat applied (2026-12-20)

Each APK was pulled to `h96max-h313-backup/` on the PC first (sizes matched the originals on the box). Then each package was force-stopped and disabled for user 0:

```bash
adb shell am force-stop <pkg>
adb shell pm disable-user --user 0 <pkg>     # worked as the shell user; root was not needed
```

| Package | Backup file | Result |
|---|---|---|
| `com.hcy.remoteAceess` | `com.hcy.remoteAceess.apk` | disabled-user |
| `com.hcy.remoteAceessdesk` | `com.hcy.remoteAceessdesk.apk` | disabled-user |
| `com.fuyao.elf.center` | `com.fuyao.elf.center.apk` | disabled-user |
| `com.sysserver.systemUpdate` | `com.sysserver.systemUpdate.apk` | disabled-user |
| `com.www.intallapp` | `com.www.intallapp.apk` | disabled-user |
| `com.abupdate.fota_demo_iot` | `com.abupdate.fota_demo_iot.apk` | disabled-user |
| `com.charon.rocketfly` | `com.charon.rocketfly.apk` | disabled-user |
| `cm.aptoidetv.pt` | `cm.aptoidetv.pt.apk` | disabled-user |
| `com.apkpure.aegon` | `com.apkpure.aegon.apk` | disabled-user |

Verification:

- `pm list packages -d` lists exactly these 9 packages.
- `su 0 ss -tulnp`: **UDP 30213 is no longer listening**. Remaining listeners are ADB (5555, wireless-debugging TLS), Google Cast, the Android TV remote service, and mDNS/SSDP.
- `ps`: `com.fuyao.elf.center` and `com.sysserver.systemUpdate` are no longer running.
- Still enabled and untouched: `com.hcy.firstbt` (Bluetooth remote), `com.google.android.tvlauncher`, `com.rockchips.mediacenter`, `com.rockchip.mediacenter`, and `adbd` (still running, TCP 5555).

To undo one: `adb shell pm enable <pkg>` (or reinstall the backup APK with `adb install -r`).

Not changed: `com.rockchip.devicetest`, `com.android.smart.terminal`, Netflix, Prime Video, YouTube, AirScreen.

Accessibility note: after this snapshot, Projectivy Launcher's accessibility service was enabled so the Home button opens Projectivy (see custom-player notes).
