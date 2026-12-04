# Yeti TV OS

**Convert your Android TV box into a Yeti TV OS box:** a clean Google TV style home screen, a working Google Play
Store, streaming apps such as YouTube and Prime Video, and a branded boot from the power-on logo to the home screen.
This page walks through the full process, step by step.

New to this? The **[setup guide](docs/SETUP_GUIDE.md)** explains every button press: developer options,
connecting a computer, and resetting the box.

Got stuck at any step? **[Open an issue](../../issues/new/choose)** with your box details and we will help.

Created by **Udit Kumar Mahato, Founder, Yeti TV**.

![Home](docs/screenshots/home.png)

## Contents

- [What you get](#what-you-get)
- [Will it work on my box?](#will-it-work-on-my-box)
- [Full conversion process](#full-conversion-process)
  - [Step 1: Turn on developer options and connect](#step-1-turn-on-developer-options-and-connect)
  - [Step 2: Check your box](#step-2-check-your-box)
  - [Step 3: Install Yeti TV OS](#step-3-install-yeti-tv-os)
  - [Step 4: Make it the only home screen](#step-4-make-it-the-only-home-screen)
  - [Step 5: Fix the Google Play Store](#step-5-fix-the-google-play-store)
  - [Step 6: Install Netflix, YouTube and other apps](#step-6-install-netflix-youtube-and-other-apps)
  - [Step 7 (optional): Branded boot animation](#step-7-optional-branded-boot-animation)
  - [Going back to stock](#going-back-to-stock)
- [Troubleshooting](#troubleshooting)
- [Problems and questions](#problems-and-questions)
- [Features](#features)
- [Screenshots](#screenshots)
- [Supported hardware](#supported-hardware)
- [Build from source](#build-from-source)
- [Permissions](#permissions)
- [Boot animation](#boot-animation)
- [Project layout](#project-layout)
- [Known limitations](#known-limitations)

## What you get

- A Google TV style home screen: your apps as 16:9 cards, missing streaming apps one click away, no clutter.
- Its own settings pages for Wi-Fi, Network, Display, Sound, Date & time and Apps, all usable with the remote.
- A built-in Wi-Fi picker with live signal strength and password entry.
- Brightness, contrast, colour, resolution and screen-size controls on Amlogic boxes.
- Fixes for the Play Store problems cheap TV boxes usually have: "not compatible", downloads stuck on "Pending".
- An optional branded boot animation that hands off to the home screen with no black frame.

Everything in steps 1 to 6 can be undone. Nothing in this guide flashes firmware.

## Will it work on my box?

| Part | What your box needs |
|---|---|
| Home screen, settings pages, Wi-Fi picker | Any Android TV box on Android 5.0 or later |
| Brightness, contrast, colour, resolution, screen size | An Amlogic chip with the vendor library `droidlogic.software.core` and SELinux permissive |
| Play Store fix (step 5) | Root access over adb (`adb root` works on `userdebug` firmware) and a writable `/oem` partition |
| Boot animation (step 7) | Root access and a writable `/oem` or `/system` partition |

Yeti TV OS is built and tested on an **Amlogic S905W2** box with Android 11. Other Amlogic boxes (S905X, S905X2,
S905X3, S905W, S905Y) are the most likely to work fully. On other chips the home screen and settings work and the
Amlogic-only controls hide themselves.

## Full conversion process

You need a Windows, macOS or Linux computer with
[Android platform tools](https://developer.android.com/tools/releases/platform-tools) (`adb`) installed, and the box
and computer on the same network (or a USB A-to-A cable).

### Step 1: Turn on developer options and connect

Short version below. The [setup guide](docs/SETUP_GUIDE.md) has every press in detail, USB cable setup,
installing adb on Windows, controlling the box from the computer and how to reset it.

1. On the box: **Settings → Device Preferences → About**, then press OK on **Build** seven times.
2. **Settings → Device Preferences → Developer options**: turn on **USB debugging**. Many boxes also have a
   **Network debugging** or **ADB over network** switch; turn it on as well. For a USB cable, some Amlogic boxes
   also need **OTG mode** switched on in the same menu.
3. Find the box's IP address under **Settings → Network & Internet**.
4. On the computer:

   ```bash
   adb connect 192.168.1.50:5555     # use your box's IP address
   adb devices                       # the box should be listed as "device"
   ```

   Accept the **Allow USB debugging?** prompt on the TV the first time.

### Step 2: Check your box

```bash
adb shell getprop ro.build.version.release      # Android version
adb shell getprop ro.build.type                 # "userdebug" means adb root works
adb shell getprop ro.board.platform             # chip family
adb shell getenforce                            # "Permissive" lets the picture controls work
adb shell "pm list features | grep leanback"    # needed for TV apps in the Play Store
adb shell ls /vendor/framework/droidlogic.jar   # Amlogic display library
```

Keep this output. If something goes wrong later, paste it into your issue.

### Step 3: Install Yeti TV OS

1. Download `YetiTV-OS-1.0.apk` from the [latest release](../../releases/latest).
2. Install it, grant its permissions and make it the home app:

   ```bash
   adb install -r YetiTV-OS-1.0.apk
   adb shell appops set tv.yeti.launcher WRITE_SETTINGS allow
   adb shell pm grant tv.yeti.launcher android.permission.WRITE_SECURE_SETTINGS
   adb shell pm grant tv.yeti.launcher android.permission.INTERACT_ACROSS_USERS
   adb shell pm grant tv.yeti.launcher android.permission.ACCESS_FINE_LOCATION
   adb shell cmd package set-home-activity tv.yeti.launcher/.MainActivity
   adb shell cmd package compile -m speed -f tv.yeti.launcher
   ```

3. Press Home on the remote. You should see the Yeti TV OS home screen.

The last command compiles the app ahead of time so the home screen opens faster after boot. What each permission
is for is listed under [Permissions](#permissions).

### Step 4: Make it the only home screen

Most boxes ship their own launcher, which can come back after an update or when Home is pressed twice. List the
home screens installed on the box:

```bash
adb shell cmd package query-activities --brief -a android.intent.action.MAIN -c android.intent.category.HOME
```

For every entry except `tv.yeti.launcher` and `com.android.tv.settings` (the settings fallback), remove it for the
current user. This keeps the app on the system partition, so it can be restored at any time:

```bash
adb shell pm uninstall --user 0 <package.name>
```

Only remove home screens this way. Don't remove `com.android.settings`, even if you never use it: other system
screens depend on it.

### Step 5: Fix the Google Play Store

Most TV boxes have one or more of these three problems. Check them in this order.

**5a. TV apps show as "not compatible".** Google Play shows TV apps (YouTube for Android TV, Netflix, Prime Video)
only to devices that declare the `android.software.leanback` feature. Many boxes declare only
`android.software.leanback_only`. If the `pm list features` command in step 2 did not print
`feature:android.software.leanback`, add it (needs root):

Download [`device/yeti_tv_features.xml`](device/yeti_tv_features.xml) from this repository, then:

```bash
adb root
adb push yeti_tv_features.xml /data/local/tmp/
adb shell "mount -o remount,rw /oem && mkdir -p /oem/etc/permissions && cp /data/local/tmp/yeti_tv_features.xml /oem/etc/permissions/ && chmod 644 /oem/etc/permissions/yeti_tv_features.xml && sync && mount -o remount,ro /oem"
adb shell pm clear com.android.vending
adb reboot
```

After the reboot, `adb shell "pm list features | grep leanback"` should list both features.

**5b. "This version of the app isn't compatible".** The Play Store updated itself to the phone version while the
feature was missing. Roll it back to the built-in version and let it update again as the TV version:

```bash
adb shell cmd package uninstall-system-updates com.android.vending
adb shell pm clear com.android.vending
adb reboot
```

Then open the Play Store, sign in and give it a few minutes. Google Play services also updates itself in the
background; old boxes need that update before modern apps install.

**5c. Downloads stuck on "Pending".** The Play Store only downloads on unmetered connections, and phone hotspots and
some routers mark themselves as metered. Mark your Wi-Fi network as unmetered:

```bash
adb shell cmd netpolicy set metered-network "Your Wi-Fi name" false
```

This is saved per network, so repeat it for any new network that has the same problem.

### Step 6: Install Netflix, YouTube and other apps

Once step 5 is done, the **Get more to watch** row on the home screen opens each missing app's Play Store page, and
**Get apps** opens the Play Store itself. YouTube, Prime Video, VLC, a browser and most other TV apps install
normally.

**About Netflix.** Netflix is stricter than other apps. It only appears in the Play Store on devices that Google
lists as **Play Protect certified**, and most generic TV boxes are not. Check yours in the Play Store under
**Settings → About → Play Protect certification**.

- **Certified:** Netflix installs from the Play Store like any other app.
- **Not certified:** Registering the device's GSF ID on Google's
  [uncertified device registration page](https://www.google.com/android/uncertified/) lets you sign in to Google
  apps, but it does not make the box certified, so Netflix usually stays hidden in the Play Store. On these boxes
  Netflix can only be installed from an APK, and Netflix may then limit picture quality or refuse to play, depending
  on the box's DRM (Widevine) level. Only install APKs from sources you trust.

Find the GSF ID for the registration page (needs root and `sqlite3` on the box; otherwise any "Device ID" app from
the Play Store shows it):

```bash
adb root
adb shell
sqlite3 /data/data/com.google.android.gsf/databases/gservices.db "select value from main where name='android_id'"
exit
```

Don't clear the data of `com.google.android.gsf`: it creates a new GSF ID and the registration is lost.

If you got Netflix working in full quality on a specific box, please share the model in an issue so others can
benefit.

### Step 7 (optional): Branded boot animation

Download `bootanimation.zip` from the [latest release](../../releases/latest) (or build your own, see
[Boot animation](#boot-animation)) and copy it to the box (needs root):

```bash
adb root
adb push bootanimation.zip /data/local/tmp/
adb shell "mount -o remount,rw /oem && mkdir -p /oem/media && cp /data/local/tmp/bootanimation.zip /oem/media/ && chmod 644 /oem/media/bootanimation.zip && sync && mount -o remount,ro /oem"
adb reboot
```

On boxes without an `oem` partition the file goes to `/system/media/bootanimation.zip` instead, if `/system` can be
remounted read-write. The power-on logo shown before the animation is stored in device-specific partitions and is
not covered here: writing the wrong partition can permanently brick a box. See the
[developer guide](docs/DEVELOPER_GUIDE.md) for how it was done on the reference box.

### Going back to stock

```bash
adb shell pm install-existing <package.name>               # restore each launcher removed in step 4
adb uninstall tv.yeti.launcher
adb root
adb shell "mount -o remount,rw /oem && rm -f /oem/etc/permissions/yeti_tv_features.xml /oem/media/bootanimation.zip && sync && mount -o remount,ro /oem"
adb reboot
```

## Troubleshooting

| Problem | Fix |
|---|---|
| Box won't start or is stuck on the logo | Factory reset from recovery mode, see the [setup guide](docs/SETUP_GUIDE.md#factory-reset-when-the-box-wont-start-recovery-mode). |
| `adb devices` shows `unauthorized` | Accept the prompt on the TV. If it doesn't appear, turn USB debugging off and on. |
| `adb root` says "cannot run as root in production builds" | Your firmware is a `user` build. Steps 1 to 4 and 6 still work; steps 5a and 7 need root. |
| `mount: /oem not found` or "read-only file system" | Your box has no writable `oem` partition. Open an issue with the step 2 output. |
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | A copy signed with a different key is installed. Run `adb uninstall tv.yeti.launcher` and install again. |
| The old launcher comes back | Repeat step 4 for every home screen listed. |
| Brightness, contrast or resolution are missing | Your box is not Amlogic, or lacks the vendor library. The other features still work. |
| Wi-Fi list is empty | Grant `ACCESS_FINE_LOCATION` (step 3) and make sure Wi-Fi is on. |
| Play Store downloads stay on "Pending" | Step 5c, then restart the download. |
| YouTube or Prime Video "not compatible" | Step 5a, then 5b. |
| Netflix not in the Play Store | The box is not Play Protect certified. See step 6. |

## Problems and questions

If a step fails or your box behaves differently, **[open an issue](../../issues/new/choose)**. The template asks
for your box's chip, Android version and the step 2 output, which is usually all that's needed to help. Reports of
boxes where everything worked are welcome too: they help others pick a box.

## Features

### Home screen

The home screen is one fixed page with no scrolling, laid out for a TV viewed from across the room.

- **Top bar.** Yeti TV logo on the left. On the right: a Wi-Fi pill showing the connected network name and a
  drawn signal-strength icon (it opens the Wi-Fi picker), an Ethernet pill that only appears while a cable is
  connected, a settings button and a live clock that follows the system 12/24-hour setting.
- **Hero panel.** Today's date, a greeting that changes with the time of day (morning, afternoon, evening) and a
  live connection line: connected over Ethernet, connected to a named Wi-Fi network, connected but without
  internet, or offline. The main button changes with that state: **Connect to Wi-Fi** when the box is offline,
  **Get apps** (opens the Play Store) when it is online. A second button opens **All apps**. The hero uses the
  height left over by the rows below, so it grows when a row is hidden.
- **Your apps.** Up to six apps as 16:9 cards, installed streaming apps first, followed by everything else in
  alphabetical order, and an **All apps** card at the end with the number of installed apps. Apps that ship a TV
  banner show that banner. Apps without one get a card tinted with the dominant colour of their icon (computed on
  the device from a 24×24 sample of the icon, saturated pixels weighted higher), with the icon centred. The app's
  name fades in under the card while it is focused.
- **Get more to watch.** Cards for popular streaming apps that are not installed yet (YouTube, Netflix, Prime
  Video, VLC, a TV browser), each in the service's own accent colour. Selecting one opens its Play Store page. The
  whole row hides itself once every app in it is installed.
- **Settings row.** Pills for Wi-Fi, Network, Display, Sound, Date & time, Apps, All settings and About. All of
  them open Yeti TV OS's own pages except **All settings**, which opens the full Android TV settings.
- **Live updates.** The page refreshes itself when apps are installed, updated or removed, when Wi-Fi or Ethernet
  connect or drop, when signal strength changes and every minute for the greeting and clock.
- **App options.** Long-press OK, or press Menu, on any app card to get **Open**, **App info** and
  **Uninstall** (Uninstall is not offered for built-in apps).

### Branded boot

The box shows the same picture from the moment it is switched on until the home screen appears, with no change
in logo size and no black frame in between.

- **Power-on logo.** A 1920×1080 Yeti TV logo shown by the bootloader while the system starts.
- **Boot animation.** Built from that exact logo frame, pixel for pixel, at the full 1920×1080 resolution.
  Android draws boot animations at their native size without scaling, so a smaller animation would make the logo
  appear to shrink and reappear; matching the frame avoids that. The only movement is a loading line under the
  logo: three dots that pulse in turn and the text "Starting Yeti TV OS". The animation runs at 15 frames per second
  as a one-second loop and is 2.3 MB in total, so it decodes smoothly on a quad-core Cortex-A35.
- **Launcher splash.** The home screen's window background is the same logo on the same navy colour, so when
  Android stops the boot animation and shows the launcher, nothing visibly changes.
- **Hand-off animation.** After a fresh boot, the launcher keeps the dots pulsing for at least 0.7 seconds, then
  slides the splash off to the left while fading it out, and brings the home rows in from the right one after
  another (55 ms apart, 600 ms each, decelerating). Focus lands on the main hero button when it finishes. This only
  plays within three minutes of boot; a later launcher restart goes straight to the home screen.
- **Faster first frame.** The install script compiles the launcher ahead of time, because the home screen's first
  frame is the last step Android waits for before ending the boot animation.

### Wi-Fi

A built-in Wi-Fi picker that works entirely with the remote.

- **On/off switch** for the Wi-Fi radio.
- **Connection card** for the current network: name, signal quality in words and dBm, IP address, link speed and
  band with channel number.
- **Live network list**, rescanned every 20 seconds. Each network appears once (its strongest access point), with
  a drawn signal icon (0 to 4 bars, padlock for secured networks), the security type (Open, WEP, WPA/WPA2, WPA3,
  Enterprise) and the band (2.4, 5 or 6 GHz). The connected network is listed first, then saved networks, then the
  rest by signal strength. Focus stays on the same network when the list refreshes.
- **Password entry** in an overlay placed above the on-screen keyboard, with **Show password**, a minimum-length
  check (8 characters for WPA, any length for WEP keys) and hexadecimal key support. A wrong password is detected
  from the authentication error, the failed network is removed again and the password screen reopens with an error
  message.
- **Open and saved networks** connect with one press. Long-press a saved network to forget it.
- Networks saved earlier through Android TV settings, and Enterprise (802.1X) networks, are handed to Android TV
  settings, because Android only lets an app change networks that app created.

### Network & internet

- **Summary card** for the active connection (Ethernet takes priority over Wi-Fi): online, no internet or offline,
  with IP address, router (default gateway) and DNS servers.
- **Wi-Fi** row with the connected network name, opening the Wi-Fi picker.
- **Ethernet** row with connection state, internet check and link speed (10 or 100 Mbps), or "Cable unplugged".
- **Device name**, opening the Android TV rename screen.
- **Wi-Fi and Ethernet MAC addresses**, read from the kernel because Android 11 hides them from apps.
- Link to Android TV network settings for proxy and static IP.
- The page updates live as connections change.

### Display

Display controls go through the Amlogic system service, so they act on the actual HDMI output.

- **Resolution.** **Automatic (best for this TV)** or any mode the connected TV reports over HDMI, sorted from
  highest to lowest (4K at 60, 50, 30, 25 and 24 Hz, 1080p, 1080i, 720p and lower). Computer-only modes such as
  1024×768 are left out. After switching, a **Keep this resolution?** dialog counts down from 15 seconds. If nothing
  is pressed (for example because the TV shows no signal), or Back or **Revert** is pressed, the previous mode is
  restored. The countdown keeps running even if the page is closed.
- **Screen size.** 80 to 100 percent, for TVs that crop the edges of the picture (overscan). Applied live while the
  slider moves.
- **Brightness, Contrast and Colour.** Sliders from 0 to 100, with 50 as the standard picture. They adjust the
  video processor after video and menus are combined, so they change the whole picture, home screen included. The
  values are saved and re-applied at every boot. **Reset picture** returns all three to 50.
- **Summary card** with the current HDMI mode, whether it was chosen automatically, the raw signal name and the
  interface resolution (the UI renders at 1920×1080 even on 4K output).
- Link to Android TV display settings for HDR and colour format.

### Sound

- **Volume** slider for the main audio stream, shown as a percentage. Moving it also unmutes.
- **Mute** switch.
- **Remote click sounds** switch for the system sound effects.
- **Audio output** shown in the summary card: TV speakers over HDMI, a sound system over HDMI ARC, USB audio or
  Bluetooth.
- Link to Android TV sound settings for surround sound and audio formats.

### Date & time

- **Large live clock** with the full date.
- **Time zone card**: city, zone name, current offset from GMT and whether the clock is set automatically.
- **Automatic date & time** and **Automatic time zone** switches.
- **24-hour clock** switch, with a preview of the format.
- Links to Android TV settings to pick a time zone or set the time by hand.

### Apps

- **Storage card**: free space, total space and the number of installed apps. The free-space figure turns amber
  below 0.5 GB.
- **Google Play Store** shortcut.
- **Every installed app** with its version, marked **Built in** for system apps. Selecting an app opens
  **Open**, **App info** and, for apps you installed, **Uninstall**.
- Link to Android TV app settings for permissions and special access.

### All apps

A grid of every launchable app (both TV and phone-style launch entries), six per row in alphabetical order, with
the same long-press and Menu options as the home screen.

### About

The Yeti TV logo, Yeti TV OS version and the founder credit, with live device information: device name, software
version, processor, memory (total and free), storage (free and total), IP address with the connection type, and
uptime.

### Remote control and focus

- Everything is reachable with the D-pad, OK, Back, Home and Menu.
- Focused cards get a white ring drawn above the card image (so it also shows on app banners), zoom by 10% and
  lift with a shadow. Focused buttons and pills turn solid white with dark text and icons, Google TV style.
- Sliders move one step per left or right press; Back closes any dialog first.
- Pressing Home while already on the home screen returns focus to the hero's main button.
- Dialogs block focus from reaching the page behind them.

### Design system and screen scaling

- The whole interface is designed on a 1920×1080 canvas inside 5% TV-safe margins and scaled to the real window
  size. The same layout looks identical at 720p, 1080p and on 4K output, whatever pixel density the box reports.
- Near-black neutral surfaces, a single Yeti-blue accent, rounded cards and pill buttons, Android's system sans-serif
  font in regular and medium weights.
- Icons that must stay sharp at any size (the Wi-Fi signal icon) are drawn in code rather than shipped as images.

## Screenshots

| | |
|---|---|
| ![Boot animation](docs/screenshots/boot-animation.png) | ![Boot hand-off](docs/screenshots/boot-handoff.png) |
| ![Display](docs/screenshots/display.png) | ![Resolution](docs/screenshots/resolution.png) |
| ![Sound](docs/screenshots/sound.png) | ![Apps](docs/screenshots/apps.png) |

## Supported hardware

Yeti TV OS is built and tested on an **Amlogic S905W2** box running an Android 11 TV base with 4K HDMI output and a
1080p interface.

- The home screen, Wi-Fi, Network, Sound, Date & time, Apps and About work on any Android TV device running
  Android 5.0 or later.
- Resolution, screen size and the picture sliders need the Amlogic vendor library (`droidlogic.software.core`).
  Where it is missing, those controls hide themselves.
- The picture sliders, resolution and screen size also rely on the base firmware allowing the app to reach the
  Amlogic system service (true when SELinux is permissive, as on the reference box).

## Build from source

Requirements: Android SDK with platform 34 and JDK 17 (Android Studio's bundled JDK works).

```bash
./gradlew assembleRelease
```

Release builds are signed with the key named in `keystore.properties` (copy `keystore.properties.example` and fill
it in). Without that file the build uses the debug key.

On Windows, `tools/dev.ps1` builds, installs over USB or network adb, compiles the app ahead of time, grants the
permissions, sets Yeti TV OS as the home app and saves a screenshot of every screen to `shots/`:

```powershell
powershell -ExecutionPolicy Bypass -File tools\dev.ps1
```

See the [developer guide](docs/DEVELOPER_GUIDE.md) for architecture, hardware notes and device setup.

## Permissions

Most permissions are granted at install time. These four have to be granted over adb (the install script does it):

| Permission | Needed for | Without it |
|---|---|---|
| `ACCESS_FINE_LOCATION` | Wi-Fi scan results and the connected network name | The Wi-Fi picker asks for it |
| `WRITE_SETTINGS` (app-op) | Remote click sounds, 24-hour clock | The switch opens Android TV settings |
| `WRITE_SECURE_SETTINGS` | Automatic date & time and time zone | The switch opens Android TV settings |
| `INTERACT_ACROSS_USERS` | Resolution changes | Resolution cannot be changed |

```bash
adb shell appops set tv.yeti.launcher WRITE_SETTINGS allow
adb shell pm grant tv.yeti.launcher android.permission.WRITE_SECURE_SETTINGS
adb shell pm grant tv.yeti.launcher android.permission.INTERACT_ACROSS_USERS
adb shell pm grant tv.yeti.launcher android.permission.ACCESS_FINE_LOCATION
```

The app targets API 28 on purpose: Android only lets apps targeting API 28 or lower add, enable and switch Wi-Fi
networks themselves, which the Wi-Fi picker needs.

## Boot animation

```bash
python branding/make_bootanimation.py
```

Needs Python with Pillow and NumPy. It builds `branding/bootanimation.zip` from the power-on logo
(`branding/yeti_bootup.bmp`) and also writes the launcher's matching splash image. On the reference box the
animation lives on the `oem` partition:

```bash
adb push branding/bootanimation.zip /data/local/tmp/
adb shell "mount -o remount,rw /oem && cp /data/local/tmp/bootanimation.zip /oem/media/ && chmod 644 /oem/media/bootanimation.zip && sync && mount -o remount,ro /oem"
```

On devices without an `oem` partition it goes in `/system/media/bootanimation.zip`.

## Project layout

| Path | Contents |
|---|---|
| `app/src/main/java/tv/yeti/launcher/` | The launcher: `MainActivity` (home), `BootIntro` (boot hand-off), `SettingsPage` and the settings pages, `WifiActivity` and `Wifi`, `Amlogic` (display controls), `Ui` (design system and scaling) |
| `app/src/main/res/` | Icons, logos, splash and theme |
| `branding/` | Logos, power-on logo, boot animation and its generator |
| `tools/dev.ps1` | Build, install and screenshot script |
| `device/yeti_tv_features.xml` | Android TV feature declaration for the Play Store fix (step 5a) |
| `.github/ISSUE_TEMPLATE/` | Forms for problem reports and box reports |
| `docs/SETUP_GUIDE.md` | Beginner guide: developer options, connecting, controlling the box from a computer, resets |
| `docs/DEVELOPER_GUIDE.md` | Architecture, hardware notes, display internals, boot branding, Play Store fixes, safety |
| `docs/screenshots/` | Screenshots used in this README |

## Known limitations

- The Wi-Fi picker can only switch to or forget networks it saved itself.
- The remote's dedicated app buttons still follow the base firmware's mapping.
- The all-apps grid still uses square tiles rather than the 16:9 cards of the home screen.
- Apps that require a Play Protect certified device (such as Netflix) depend on the base firmware's certification,
  not on Yeti TV OS.
