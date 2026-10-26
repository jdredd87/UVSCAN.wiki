**UVScan** is a data logger and scan tool for GM vehicles on **J1850 VPW (GM Class 2)**, using an **AVT‑841** (or 838 / 842) interface or an **ELM327** type adapter (Bluetooth, USB or Wi‑Fi). It was written for the 1996‑2005 GM V6s (3100 / 3400 / 3800) and works with any Class 2 PCM. It runs on **Windows** and **Android** phones and tablets, from one Delphi 13 FireMonkey code base with no third‑party components.

**Download:** the Windows setup program and the Android APK are on the **[latest release](https://github.com/jdredd87/UVSCAN/releases/latest)**; UVScan checks for newer ones itself and offers them. The APK installs without the Play Store: see [[Getting started on Android|Getting-Started-on-Android]].

[![Live data on Windows](https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/media/win-live.webp)](https://github.com/jdredd87/UVSCAN/blob/main/docs/media/win-live.mp4)

<p>
<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/phone-live.png" width="200" alt="Live data on a phone">
<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/phone-dashboard.png" width="200" alt="Dashboard on a phone">
<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/phone-log-viewer.png" width="200" alt="Log viewer on a phone">
</p>

## What it does

- **Live data** — up to 48 bytes of PIDs streamed from the PCM, about 10 updates a second, with min / max, calculated PIDs and the AVT's analog inputs.
- **Alerts** — green / yellow / red levels per PID that recolour the row and the gauge, flash and sound an alarm.
- **Dashboard** — dial, bar and big‑number gauges.
- **Quick start** — one tap (or a desktop shortcut) to pick a scan list and dashboard, connect, scan, log and go full screen.
- **Live chart and log viewer** — charts in lanes or overlaid, playback at 0.25×‑20×, zoom, selections with min / avg / max, saved views.
- **Live view on the network** — the grid, the live chart and the dashboard in a web browser on any phone, tablet or laptop on the same Wi‑Fi, nothing to install; the chart is what UVScan's shows, and each device can pick its own PIDs.
- **Logs** — CSV logging with marks and log names from a pattern; a page to open, share, rename and clear out logs; and **sending logs while logging** by email (or on Windows to a folder) for a crew away from the car.
- **Sensors** — a wideband, an EGT box or anything that sends numbers on a serial, Bluetooth or network port, read beside the car and logged, charted and alerted on like the PCM's PIDs.
- **Trouble codes** from every module, **VIN / OS ID**, **real‑time controls** (GM mode $AE), a **PID editor** and a **search of the PCM** for every PID it answers.
- **ELM327 adapters** — Bluetooth, USB or Wi‑Fi, about 10 updates a second too; only the AVT's analog inputs are missing.
- **Installer and updates** — a Windows setup program, an Android APK, and a daily check for a newer release (*More → About*).
- **Simulator** — everything works without a car.

## Pages

- [[Demos]] — short clips of UVScan at work on both platforms.
- [[Getting started on Windows|Getting-Started-on-Windows]]
- [[Getting started on Android|Getting-Started-on-Android]]
- [[Phones and tablets|Phones-and-Tablets]] — how the layout changes with the screen, upright and sideways.
- [[Trying it without a car|Trying-It-Without-a-Car]] — the simulator, the test display and the demo drive.

The full reference is the **[user guide](https://github.com/jdredd87/UVSCAN/blob/main/docs/user-guide.md)** in the repository: every page, dialog and setting. The [data files](https://github.com/jdredd87/UVSCAN/blob/main/docs/data-files.md), [protocol notes](https://github.com/jdredd87/UVSCAN/blob/main/docs/protocol.md) and [development notes](https://github.com/jdredd87/UVSCAN/blob/main/docs/development.md) are there too.

Nearly all screenshots and clips use the built‑in simulator, so the values are made up; the Wi‑Fi adapter ones are from a real adapter and a PCM on the bench, engine off.

<p>
<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/win-connect-wifi.png" width="520" alt="Connected to a Wi-Fi ELM327 on Windows">
<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/phone-live-wifi.png" width="170" alt="Scanning over Wi-Fi on a phone">
</p>
