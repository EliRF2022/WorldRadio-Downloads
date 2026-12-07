# WorldRadio — downloads

The app itself. **Binaries only** — the source stays private.

| What | Download |
|---|---|
| **Android phone** (Android 8+) | [WorldRadio.apk](https://github.com/EliRF2022/WorldRadio-Downloads/releases/latest/download/WorldRadio.apk) |
| **Windows PC** (WebView2) | [WorldRadio-PC.zip](https://github.com/EliRF2022/WorldRadio-Downloads/releases/latest/download/WorldRadio-PC.zip) |
| **Linux** | [WorldRadio-Linux.zip](https://github.com/EliRF2022/WorldRadio-Downloads/releases/latest/download/WorldRadio-Linux.zip) |

Latest version: **v2.1457**

## Install

**Android / Fire TV**
1. Tap the APK link and allow "install unknown apps" for your browser when asked.
2. Open the file and install.
   Fire TV: `adb connect <firetv-ip>:5555` then `adb install -r -g WorldRadio.apk`

**Windows**
1. Download the zip, extract it anywhere.
2. Run `WorldRadio.exe`. Needs the Microsoft Edge WebView2 runtime (already on Windows 11).

**Linux**
1. Extract the zip, then `./install.sh` (adds a desktop entry), or run `python3 worldradio_host.py`.
