## What you need

- An adapter:
  - an **AVT‑841** (or 838 / 842) on a serial port — the AVT's own, or a USB‑serial adapter — or an AVT with an **Ethernet port** on your network, or
  - an **ELM327** type adapter that supports J1850 VPW: **Bluetooth**, **USB** or **Wi‑Fi** (the vLinker FD and a cheap Wi‑Fi clone have been tried).
- A GM vehicle (or a PCM on the bench) with a **Class 2 / J1850 VPW** bus.
- Windows 10 or 11.

## Install

Download **`UVScan-<version>-build<n>-setup.exe`** from the **[latest release](https://github.com/jdredd87/UVSCAN/releases/latest)** and run it. It asks whether to install for you only (no admin needed) or for all users, and adds UVScan to the Start menu and the desktop. The setup program is not signed yet, so Windows may say *Windows protected your PC*: click *More info*, then *Run anyway*.

UVScan keeps its PIDs, lists and settings in `C:\ProgramData\UVScan` (created on first run from defaults built into the exe) and its logs in *Documents\UVScan Logs*. Updating or uninstalling leaves both alone.

**Updates:** once a day, a few seconds after it starts, UVScan asks GitHub for a newer release and offers to install it (it downloads the setup program, runs it and closes so it can be replaced). While a scan or a log is running it only shows a notice. *More → About* has **Check now** and turns the daily check off.

<img src="https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/win-update.png" width="410" alt="Asking to install a newer UVScan">

**From the source** instead: `build.cmd` with **Delphi 13** (RAD Studio 37.0) builds `Win32\Debug\UVScan.exe`, the unit tests (and runs them) and the bench tool; `build.cmd installer` builds the setup program. See the [development notes](https://github.com/jdredd87/UVSCAN/blob/main/docs/development.md).

## First connection

1. Plug the adapter into the PC and the vehicle, key on.
2. On the **Connect** page choose the adapter, **AVT** or **ELM327**, then where it is:
   - **AVT:** its COM port and 115200 baud, or **Network (TCP/IP)** and its address, e.g. `192.168.2.99:10001`.
   - **ELM327, Bluetooth:** pair it in Windows' Bluetooth settings (PIN usually 1234 or 0000); Windows makes it a COM port (*Standard Serial over Bluetooth link*). Choose that port.
   - **ELM327, USB:** its COM port, usually 38400 baud.
   - **ELM327, Wi‑Fi:** join the adapter's own Wi‑Fi network (e.g. *WIFI_OBDII*; Windows says *No internet*, which is right), then **Network (TCP/IP)** and `192.168.0.10:35000`. The adapter takes one connection at a time.
3. **Connect**. UVScan reads the adapter, the VIN and the PCM's OS ID.
4. Tick PIDs in the list on the left (the footer counts the bytes: the PCM streams at most 48).
5. **Start scan**. The ticks are locked while it scans (stop the scan to change them). **F8** (or **Start log** on the *Live* bar) starts a log, **F9** pauses it, **F7** opens the log viewer.

![Connected to a Wi-Fi ELM327](https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/win-connect-wifi.png)

While it logs, the status dot is red and the strip counts the rows. The **‹** at the end of the *Scan list* row (or **Ctrl + L**) puts the PID list away for a wider grid, also while scanning; the **›** strip down the left edge brings it back:

![Logging over Wi-Fi with the PID list put away](https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/win-pids-hidden.png)

No car handy? Pick **Simulator** as the port — see [[Trying it without a car|Trying-It-Without-a-Car]].

[![Searching the PCM for PIDs](https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/media/win-pid-search.webp)](https://github.com/jdredd87/UVSCAN/blob/main/docs/media/win-pid-search.mp4)

## Keyboard and command line

| Key | Action |
|---|---|
| F7 | Log viewer |
| F8 / F9 | Start or stop / pause or resume the log |
| Ctrl + L | Put the PID list away / bring it back |
| Ctrl + / − / 0, Ctrl + wheel | Zoom the live grid |
| Space | Log viewer: play / pause |
| Esc | Closes an open **⋮** menu; leaves an editor (asking first if you changed something) |

```
UVScan.exe -port COM9 -connect -scan -log
UVScan.exe -port 192.168.2.99:10001 -connect
UVScan.exe -adapter elm327 -port 192.168.0.10:35000 -connect -scan
```

## About

*More → About* shows the version (also in the title bar, e.g. *UVScan 2.0.0 (build 106)*), the update check, who wrote UVScan, the source code and what this copy runs on; **Copy version info** puts it on the clipboard for a bug report.

![About](https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/images/win-about.png)

## A Windows tablet

UVScan lays itself out by the size of its window, not by the platform, so a Windows tablet gets the same layouts as an Android one: upright (narrow) the PID list moves to its own page and the buttons into **⋮**; sideways it docks beside the pages. Windows that would not fit the screen — the log viewer and the PID editor are big — are made to fit when they open and again when the tablet turns. See [[Phones and tablets|Phones-and-Tablets]].
