# FD-200 Console (unofficial)

An unofficial, offline-capable web app for the **ISDT FD-200** 200 W smart discharger. It connects straight to the discharger over Bluetooth from your browser, with nothing to install from an app store.

**Open it:** https://sabre777-labs.github.io/fd200/ (add `#demo` to try it without a discharger)

> Not affiliated with or endorsed by ISDT. Community-made, use at your own risk.

## Features
- Live watts, amps, pack and per-cell voltage, cell count, temperature, progress
- Live graph (V/cell and watts) with CSV export
- Start a discharge (2–8S, 3.30–3.80 V/cell cutoff, 0.5–25 A) with sanity checks for cell count and the FD-200's 7 V minimum input
- Big STOP button; device error codes shown in plain English
- Installable (home-screen icon, full screen) and works **offline** after the first visit
- Fits modern phones properly (no buttons hidden under the status/navigation bars)
- Debug log you can copy when something looks wrong

## Which browsers work
| Browser | Works? |
|---|---|
| Chrome on Android | ✅ Recommended |
| Chrome / Edge on Windows, Mac, ChromeOS | ✅ Needs Bluetooth 4.0+ |
| Opera | ✅ Usually |
| Brave | ⚠️ Turned off by default: `brave://flags` → "Web Bluetooth API" → Enabled → Relaunch. Brave disables it for privacy; the risk is small because a site can only connect to a device you pick in a picker. Or use Chrome/Edge for this app. |
| Samsung Internet, other Android browsers | ⚠️ Varies; use Chrome if Connect does nothing |
| Firefox | ❌ No Web Bluetooth support |
| iPhone / iPad (any browser) | ❌ Apple blocks Web Bluetooth on iOS |

## Pairing
1. Plug a battery into the FD-200 (it runs on the battery's power; needs ≥ 7 V).
2. Hold **left + right** buttons until the light **blinks blue** (binding mode).
3. Tap **Connect FD-200** and choose the ISDT FD200. The light turns **white** when connected.

Don't pair it in your phone's or PC's Bluetooth settings; the browser does it. The FD-200 appears to remember one app at a time, so pairing this app may un-pair the official app (and the other way around).

## Safety
Lithium batteries can catch fire. Never leave the discharger running unattended, keep the fan area clear, use a non-flammable surface, and double-check the cell count. On 2S packs, use a cutoff of 3.50 V/cell or higher so the pack stays above the FD-200's 7 V minimum input.

## How it works
The FD-200 speaks a small framed protocol over BLE (service `FFF0`). This app was written from scratch for interoperability, by studying how the official app communicates. It contains no ISDT code. Everything is in `index.html`; `sw.js` provides offline caching.

## Status
Early version. Monitoring and start/stop are being verified against real hardware. Issues and logs (⋯ → Debug log → Copy log) welcome.

## License
MIT
