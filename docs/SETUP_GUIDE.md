# Setup guide: developer options, connecting and resetting

This guide is for people who have never done this before. It covers every button press: how to turn on developer
options, how to connect the box to a computer, how to check the connection, how to turn it all off again and how to
reset the box if something goes wrong. When you are connected, continue with
[step 2 of the conversion guide](../README.md#step-2-check-your-box).

Menu names differ a little between boxes and Android versions. Where they differ, the common alternatives are listed.

## Contents

1. [What you need](#1-what-you-need)
2. [Using the remote](#2-using-the-remote)
3. [Turn on developer options](#3-turn-on-developer-options)
4. [Switch on debugging](#4-switch-on-debugging)
5. [Install adb on your computer](#5-install-adb-on-your-computer)
6. [Connect over Wi-Fi or Ethernet](#6-connect-over-wi-fi-or-ethernet)
7. [Connect with a USB cable](#7-connect-with-a-usb-cable)
8. [Check the connection](#8-check-the-connection)
9. [Control the box from the computer](#9-control-the-box-from-the-computer)
10. [Disconnect and turn developer options off](#10-disconnect-and-turn-developer-options-off)
11. [Resetting](#11-resetting)
12. [Common problems](#12-common-problems)

## 1. What you need

- The TV box, its power adapter and its remote, connected to a TV over HDMI.
- A computer running Windows, macOS or Linux.
- The box and the computer on the **same network** (same router, Wi-Fi or cable). This is the easiest way to
  connect.
- Optional: a **USB A-to-A cable** (USB-A plug at both ends), if the network method doesn't work for your box.
- Optional: a **USB mouse or keyboard**. They plug straight into the box and help if the remote is missing or broken.

## 2. Using the remote

| Button | What it does |
|---|---|
| **Arrow keys** (up, down, left, right) | Move the highlight |
| **OK** (the centre button) | Select the highlighted item |
| **Back** | Go back one screen, close a dialog |
| **Home** | Return to the home screen |
| **Menu** (three lines or three dots, if your remote has it) | Options for the highlighted item |

"Press OK on X" means: move the highlight to X with the arrow keys, then press OK.

## 3. Turn on developer options

Developer options are hidden until you unlock them. This is safe and does not change anything by itself.

1. Press **Home**.
2. Open **Settings**: the gear icon at the top right of the home screen. If your home screen has no gear, open the
   **Settings** app from the app list.
3. Go to **Device Preferences → About**.
   - Older boxes: **Settings → About** or **Settings → System → About**.
4. Scroll down to **Build** (sometimes **Build number** or **Android TV OS build**).
5. Press **OK** on **Build** seven times in a row. After a few presses a message counts down ("You are now 3 steps
   away from being a developer"). After the seventh you see **"You are now a developer!"**
   - If the box asks for a PIN, enter the PIN you use to unlock the box.
   - If it says **"No need, you are already a developer"**, developer options are already on.
6. Press **Back** once. **Developer options** now appears in **Device Preferences** (on some boxes in
   **Settings → System**, at the bottom of the list).

## 4. Switch on debugging

Open **Settings → Device Preferences → Developer options** and set these:

| Setting | Set to | Why |
|---|---|---|
| **Developer options** (switch at the very top) | On | Turns the whole page on |
| **USB debugging** | On | Allows the computer to send commands. Confirm the warning with **OK**. |
| **Network debugging** / **ADB over network** / **Wireless debugging** | On, if your box has it | Lets the computer connect over Wi-Fi or Ethernet |
| **OTG mode** / **USB mode: device** | On, only if you will use a USB cable | Many Amlogic boxes need this before the USB port accepts a computer |
| **Stay awake** | On (optional) | Stops the screen turning off while you work |

Leave every other setting as it is.

## 5. Install adb on your computer

`adb` (Android Debug Bridge) is Google's free tool for talking to Android devices.

**Windows**

1. Download **SDK Platform-Tools for Windows** from
   [developer.android.com/tools/releases/platform-tools](https://developer.android.com/tools/releases/platform-tools).
2. Extract the zip to `C:\platform-tools`.
3. Open the Start menu, type **PowerShell** and open it.
4. Type:

   ```powershell
   cd C:\platform-tools
   .\adb version
   ```

   It should print a version number. In this folder, type `.\adb` instead of `adb` in every command of the guides.
   To type plain `adb` from any folder, add `C:\platform-tools` to your PATH (Start → "Edit the system environment
   variables" → Environment Variables → Path → New).

**macOS**: install [Homebrew](https://brew.sh), then run `brew install android-platform-tools`.

**Linux** (Debian, Ubuntu): `sudo apt install adb`.

## 6. Connect over Wi-Fi or Ethernet

1. Find the box's IP address: **Settings → Network & Internet**, press **OK** on the connected network. The IP
   address looks like `192.168.1.50`. Some boxes also show it under **Device Preferences → About → Status**.
2. On the computer:

   ```bash
   adb connect 192.168.1.50:5555
   ```

   (Use your box's address. `5555` is the standard port.)
3. Look at the TV. A dialog asks **"Allow USB debugging?"** with the computer's key fingerprint. Move to
   **Always allow from this computer**, press **OK** to tick it, then press **OK** on **Allow**.
4. The computer prints `connected to 192.168.1.50:5555`.

If the box has no network debugging switch and `adb connect` fails, connect once with a USB cable
([section 7](#7-connect-with-a-usb-cable)) and run:

```bash
adb tcpip 5555
```

Then unplug the cable and run `adb connect <IP>:5555`. On most boxes this lasts until the next restart.

## 7. Connect with a USB cable

1. Switch on **OTG mode** / **USB mode: device** in developer options (see [section 4](#4-switch-on-debugging)),
   if your box has it.
2. Connect a **USB A-to-A cable** from the computer to the box. Boxes with two USB ports usually accept the computer
   on only one of them (often the one marked **OTG**, or the one nearer the power socket). Try each port.
3. Keep the box's own power adapter plugged in.
4. Accept **Allow USB debugging?** on the TV as in [section 6](#6-connect-over-wi-fi-or-ethernet).
5. On Windows, if the box doesn't appear, install the
   [Google USB Driver](https://developer.android.com/studio/run/win-usb) and plug the cable in again.

## 8. Check the connection

```bash
adb devices
```

| What it shows | Meaning | What to do |
|---|---|---|
| `192.168.1.50:5555  device` or `abc123  device` | Connected | Continue with [step 2 of the conversion guide](../README.md#step-2-check-your-box) |
| `unauthorized` | The TV is waiting for you to allow it | Accept the dialog on the TV. If there is none, see [section 12](#12-common-problems). |
| `offline` | The connection dropped | Run `adb disconnect`, then connect again |
| Nothing listed | No connection | Check the IP, that both are on the same network, the cable and port, and that USB debugging is on |

## 9. Control the box from the computer

Useful when the remote is out of reach or broken. Each command presses a button on the box:

```bash
adb shell input keyevent KEYCODE_HOME          # Home
adb shell input keyevent KEYCODE_BACK          # Back
adb shell input keyevent KEYCODE_DPAD_UP       # also DPAD_DOWN, DPAD_LEFT, DPAD_RIGHT
adb shell input keyevent KEYCODE_DPAD_CENTER   # OK
adb shell input keyevent KEYCODE_MENU          # Menu
adb shell input text "hello"                   # types text into the focused field
adb shell am start -a android.settings.SETTINGS   # opens settings
adb reboot                                     # restarts the box
```

A USB mouse or keyboard plugged into the box works too.

## 10. Disconnect and turn developer options off

When you are done:

1. On the computer:

   ```bash
   adb disconnect
   ```

2. On the box, open **Developer options** and:
   - Press **OK** on **Revoke USB debugging authorisations** to forget every computer that was allowed.
   - Turn off **USB debugging**, **Network debugging** and **OTG mode**.
   - Turn off the **Developer options** switch at the top of the page. The page stays in the menu but does nothing.

Yeti TV OS keeps working with all of this off. You only need it on again to install an update or change something
over adb.

## 11. Resetting

Pick the smallest reset that fixes your problem.

### Undo Yeti TV OS only

Follow [Going back to stock](../README.md#going-back-to-stock). This removes Yeti TV OS and its changes and keeps
your apps, accounts and Wi-Fi.

### Fix the Play Store

**Settings → Apps → See all apps → Google Play Store → Clear data → OK**, then restart the box. Do the same for
**Google Play services** only if the Play Store still misbehaves. Never clear **Google Services Framework**: it
gives the box a new device ID and breaks a device registration.

### Factory reset from the settings menu

This erases everything you added: apps, Google accounts, Wi-Fi networks and settings, including Yeti TV OS and
developer options.

1. **Settings → Device Preferences → Reset** (on some boxes **Device Preferences → About → Factory reset**, or
   **Settings → System → Reset options → Erase all data**).
2. Press **OK** on **Factory reset**, then **Erase everything**. Enter your PIN if asked.
3. The box restarts and runs for a few minutes. Don't unplug it.
4. Set it up again like a new box.

What a factory reset does **not** undo: the files written to the `oem` partition (the Play Store feature file and
the boot animation), the resolution and screen size saved by the Display page, and anything written to other
partitions. To remove those, follow [Going back to stock](../README.md#going-back-to-stock) **before** the factory
reset, while adb still works.

### Factory reset when the box won't start (recovery mode)

Use this if the box is stuck on the logo, restarts again and again, or the home screen never appears.

**If adb still connects:**

```bash
adb reboot recovery
```

**Otherwise, with the reset button:**

1. Unplug the power adapter from the box.
2. Find the reset button. It is a tiny button inside a hole: on most Amlogic boxes it sits **inside the AV
   (headphone-style) socket**, otherwise in a pinhole on the bottom or back.
3. Push a toothpick (not metal) into the hole until you feel a click, and **keep holding it**.
4. Plug the power back in while still holding the button.
5. Keep holding for 5 to 10 seconds, until the recovery menu (a text list on a dark screen, or an Android robot)
   appears. Then let go.

**In the recovery menu** (use the remote's arrows and **OK**, or a USB keyboard's arrows and **Enter**; on some boxes
**Power** selects and **Volume** moves):

1. Move to **Wipe data/factory reset** and select it.
2. Select **Yes** (or **Factory data reset**) to confirm.
3. When it finishes, select **Reboot system now**.

Only use the wipe options. Don't select **Apply update**, **Wipe all** or anything about partitions or the
bootloader unless you know exactly what it does: some boxes cannot be recovered from a broken bootloader.

## 12. Common problems

| Problem | Fix |
|---|---|
| No **Build** entry under About | Look under **Settings → About** or **System → About**. Some boxes call it **Build number** or **Kernel version**; try pressing OK seven times on each. |
| Developer options doesn't appear after the seven presses | Press **Back** twice and look again in **Device Preferences** and **System**. Restart the box if needed. |
| `adb connect` says "failed to connect" or "cannot connect" | Check the IP address, that both are on the same network, that network debugging is on, and that no VPN runs on the computer. If the box has no network debugging switch, use the USB method once and `adb tcpip 5555`. |
| "Allow USB debugging?" never appears | In developer options, **Revoke USB debugging authorisations**, turn USB debugging off and on, then run `adb kill-server` and connect again. |
| `unauthorized` | The dialog was missed or dismissed. Same fix as above. |
| USB: nothing in `adb devices` | Turn on **OTG mode**, try the other USB port, use a real data cable (A-to-A), install the Google USB Driver on Windows. |
| `'adb' is not recognized` (Windows) | You are not in `C:\platform-tools`, or it is not on your PATH. Run `cd C:\platform-tools` and use `.\adb`. |
| The box restarts and adb disappears | Normal. Wait a minute, then connect again. |
| Recovery menu doesn't appear | Hold the reset button longer (up to 15 seconds) after plugging in power, and make sure the toothpick actually presses it. |

Still stuck? [Open an issue](../../../issues/new/choose) and say which section and what the screen shows.
