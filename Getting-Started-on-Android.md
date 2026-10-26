## What you need

- An Android phone or tablet (64‑bit, Android 6 or later).
- An adapter:
  - an **ELM327** type adapter that supports J1850 VPW over **Bluetooth** or **Wi‑Fi** (no cable to the phone; the vLinker FD and a cheap Wi‑Fi clone have been tried), or
  - the **AVT‑841** on a USB‑serial adapter UVScan can drive — **FTDI**, **CP210x**, **CH340 / CH341**, **CDC‑ACM**, or the **Keyspan USA‑19HS** — with **USB host / OTG** and an OTG cable, or an AVT with an **Ethernet port** on the same network as the phone.

## Install

UVScan isn't in the Play Store; the APK on the release page is the app itself.

1. On the phone, open the **[latest release](https://github.com/jdredd87/UVSCAN/releases/latest)** and, under **Assets**, tap **`UVScan-<version>-build<n>.apk`** to download it.
2. Open it: tap the download when it finishes, or find it in **Files** / **My Files** → **Downloads**.
3. Android says it isn't allowed to install unknown apps from this source: tap **Settings**, turn on **Allow from this source**, go back and tap **Install**. (Android 7 and older: **Settings → Security → Unknown sources**.)
4. If **Play Protect** says it doesn't know the developer, tap **More details → Install anyway**.

**Updates:** UVScan checks once a day and opens the release page when there is a newer one. Install the new APK the same way: it goes over the one you have and keeps your settings, PIDs, dashboards and logs. Don't uninstall first; uninstalling deletes the settings and the logs in UVScan's folder.

From a PC with adb: `adb install -r UVScan-<version>-build<n>.apk`. More in the [user guide](https://github.com/jdredd87/UVSCAN/blob/main/docs/user-guide.md#installing-on-android).

**From the source** instead: with the phone on adb (USB, or Wi‑Fi so the phone's USB port stays free for the adapter), `build.cmd android install` with **Delphi 13** builds `Android64\Debug\UVScan\bin\UVScan.apk` and installs it. That one is signed with a different key than the releases, so switching between the two means uninstalling first (copy the logs off before that). See the [development notes](https://github.com/jdredd87/UVSCAN/blob/main/docs/development.md).

## First connection

1. Plug the adapter into the vehicle, key on.
2. On **Connect** choose the adapter, **AVT** or **ELM327**, then where it is:
   - **ELM327, Bluetooth:** pair it first in Android's Bluetooth settings (PIN usually 1234 or 0000). It shows in the port list as **BT** *name* **[address]**. Android 12 and later ask once to let UVScan use nearby devices.
   - **ELM327, Wi‑Fi:** join the adapter's own Wi‑Fi network (e.g. *WIFI_OBDII*) in the Wi‑Fi settings. Android says *Internet may not be available*: choose **Keep Wi‑Fi connection** (the phone then stays on it whenever it is in range; forget the network to undo that). In UVScan choose **Network (TCP/IP)** and type `192.168.0.10:35000`. The adapter takes one connection at a time.
   - **AVT on USB:** plug the USB‑serial adapter into the phone; Android asks whether UVScan may use it — allow it. Choose it (**Refresh** re‑reads the list) and 115200 baud.
   - **Network AVT:** **Network (TCP/IP)** and its address, e.g. `192.168.2.99:10001`.
3. **Connect**. UVScan reads the adapter, the VIN and the PCM's OS ID.
4. Tick PIDs on the **PIDs** page, then **Start scan** in the top bar. The ticks are locked while it scans (stop the scan to change them).

<p>
<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/phone-connect-wifi.png" width="200" alt="Connected to a Wi-Fi ELM327">
<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/phone-live-wifi.png" width="200" alt="Scanning and logging over Wi-Fi">
<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/phone-pids-locked.png" width="200" alt="The PID ticks locked while scanning">
</p>

[![Connecting to the simulator, picking a PID, scanning](https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/media/phone-tour.webp)](https://github.com/jdredd87/UVSCAN/blob/main/docs/media/phone-tour.mp4)

## Good to know

- **Back** (button or gesture) leaves an editor or sub‑page (asking first if you changed something), goes from a *More* page to the menu and from any page to *Live*; on *Live* it sends UVScan to the background like Home.
- **Long‑press** does what a right‑click does on Windows: on a PID, a gauge or a chart (to select a stretch).
- **Stay in UVScan while logging.** Android pauses apps it is not showing, which would cut the stream off. If you leave UVScan for longer than *Settings → Logging → Stop and disconnect when away for* (15 s unless you change it), it closes the log, stops the scan and disconnects; a notification says so. Back sooner and everything carries on.
- **Keep the screen on** (*Settings*, on by default) so the phone does not lock mid‑drive.
- Logs are saved in `Android/data/com.jdredd87.uvscan/files/Logs`, which you can reach over USB from a PC. The log viewer opens them on the phone.
- **About** (*More → About*) shows the version and checks for a newer release once a day; on a phone **Get** opens the release page. On an adapter's own Wi‑Fi there is no internet, so it says *no internet connection* and tries again next time.
- UVScan works upright and sideways — see [[Phones and tablets|Phones-and-Tablets]].

<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/phone-about.png" width="200" alt="About on a phone">
