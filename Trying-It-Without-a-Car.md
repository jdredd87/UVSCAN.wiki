Three ways to use UVScan with no vehicle and no adapter:

| | What it is | Where |
|---|---|---|
| **Simulator** | A pretend adapter (an AVT, or an ELM327 when that is the adapter chosen) and GM PCM. Everything works against it: connecting (it has a VIN and an OS ID), scanning, logging, trouble codes, real‑time controls and the PID search. | Pick **Simulator** as the port on *Connect*. |
| **Test display** | Made‑up values that slowly sweep every ticked PID through its gauge scale, so every alert level is crossed — for trying colours, flashing, sounds and gauge layouts. Nothing is sent or logged. | **Test display** on *Live* or *Gauges* (or their **⋮**), when not scanning. |
| **Demo drive** | A generated 10‑minute log (cold start, city, highway, a hard pull with knock retard) for trying the log viewer. | **Demo** in the log viewer. |

## The simulator's drive

The simulator drives a pretend car: the throttle comes and goes (now and then wide open), speed and gear follow, and the PIDs follow from those — RPM, MAP, load, MAF, spark advance (pulled back when the knock sensor sees something at heavy throttle), injector time, the front O2 switching rich / lean, fuel trims, transmission speeds, slip and duty, about 14.2 V, a warm engine and no misfires. Its values are the inverse of the default PID formulas, so a PID you define yourself with another formula reads whatever its raw bytes give.

Nearly all the screenshots and clips in the documentation and on this wiki come from it; the Wi‑Fi adapter ones are from a real adapter and a PCM on the bench.

## The simulator on the network

`tools\Win32\UVScanSimServer.exe` (built by `build.cmd`) serves the same simulator over TCP/IP, as an AVT with an Ethernet port would be (the AVT only; a Wi‑Fi ELM327 needs the real thing), so the **Network (TCP/IP)** connection can be tried without one:

```
UVScanSimServer 10001 127.0.0.1    this PC only: in UVScan, Network (TCP/IP), 127.0.0.1:10001
UVScanSimServer                    every network: from a phone on the same Wi-Fi, use the PC's address
```

An Android emulator reaches the PC as `10.0.2.2`; a phone on USB can use `adb reverse tcp:10001 tcp:10001` and `127.0.0.1:10001`.

[![Live data from the simulator](https://raw.githubusercontent.com/jdredd87/UVSCAN/main/docs/media/win-live.webp)](https://github.com/jdredd87/UVSCAN/blob/main/docs/media/win-live.mp4)
