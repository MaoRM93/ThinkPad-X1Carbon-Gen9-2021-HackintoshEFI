**English** | [简体中文](README_zh.md)

# ThinkPad X1 Carbon Gen 9 (2021) Hackintosh EFI

OpenCore **1.0.8** EFI for **Lenovo ThinkPad X1 Carbon Gen 9 (`20XWA004CD`)** running **macOS Tahoe 26.7.3 (25G342)**.

> **Credits & Key Fork**: Internal 4K eDP display bring-up (`-wex-edp-fix-training`) uses the modified **`WhateverXe.kext` 0.8.6** (`lyndon-0.8.6` branch) by **[qqaoshi888/WhateverXe](https://github.com/qqaoshi888/WhateverXe/releases/tag/0.8.6)** (forked from [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)), paired with `WhateverXe-Graphics-0.4.5.pkg`.

> **Important**: Please regenerate your own SMBIOS (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) in `EFI/OC/config.plist` before daily use or signing into iCloud.

## Hardware Specifications

| Component | Details |
| :--- | :--- |
| **Laptop** | Lenovo ThinkPad X1 Carbon Gen 9 (2021, `20XWA004CD`) |
| **BIOS** | `N32ETA2W 1.78` |
| **CPU** | Intel Core i7-1165G7 (Tiger Lake-U) |
| **GPU** | Intel Iris Xe Graphics (`8086:9A49`, 1536 MB) |
| **Display** | 14" 3840 × 2400 (CSOT `MNE007ZA1-2`, eDP 1.4) |
| **Wi-Fi / BT** | Intel AX201 (`8087:0026`) |
| **Audio** | Realtek ALC287 (via Intel SST `8086:A0C8`) |
| **Trackpad / Keyboard** | SYNA8008 (I2C HID) + PS/2 Keyboard, TrackPoint & Buttons |
| **OS** | macOS Tahoe 26.7.3 (`25G342`) |

<img src="screenshots/01-about-this-mac.png" width="680" alt="About This Mac - macOS Tahoe 26.7.3" />

---

## Status

### What's working
- ✅ **Iris Xe hardware graphics acceleration** (Metal / QE/CI via `qqaoshi888/WhateverXe` 0.8.6 + `WhateverXe-Graphics-0.4.5.pkg`)
- ✅ **Native 4K internal display** (`3840 × 2400` HiDPI via `-wex-edp-fix-training`)
- ✅ **Internal display brightness control** (System Settings slider & Fn hotkeys via `SSDT-PNLF.aml` `_UID=19` + `BrightnessKeys.kext` + `ReYogaSMC.kext`)
- ✅ **USB-C to USB-C / C to DP video output** (Max 4K 60Hz tested; higher refresh rates untested)

<img src="screenshots/02-dual-display-usbc.jpg" width="680" alt="4K Internal Display + USB-C External Monitor" />

<img src="screenshots/03-internal-display-brightness.png" width="520" alt="Internal Display HiDPI, Brightness Slider and Display P3" />

- ✅ **Wi-Fi** (`AirportItlwm.kext` 2.4.0 alpha Tahoe build — 5 GHz & personal hotspot verified; 802.1X Enterprise networks such as `Your-Company-Wifi` may fail, while captive-portal networks such as `Starbucks Free WIFI` work)
- ✅ **Bluetooth** (`IntelBluetoothFirmware.kext` 2.5.2 + `IntelBTPatcher.kext` 2.5.2 + `BlueToolFixup.kext` 2.7.2 — tested pairing with Logitech K580 keyboard)
- ✅ **Trackpad, TrackPoint & Physical Buttons** (`VoodooI2C.kext` 2.9.1 + `VoodooI2CHID.kext` + `SSDT-XOSI.aml` + `-vi2c-force-polling`; `VoodooPS2Controller.kext` 2.3.7)
- ✅ **Keyboard backlight & Keyboard function keys** (`ReYogaSMC.kext` 2.1.0 + `BrightnessKeys.kext` 1.0.3)
- ✅ **Audio output (Internal Speakers)** (`SimpleHDA.kext` 1.0.2 + `AppleALC.kext` 1.9.8 with `layout-id=21`)
- ✅ **USB storage devices** (`USBToolBox.kext` 1.2.0 + `UTBDefault.kext` 1.0)
- ✅ **Apple ID sign-in**, **Built-in Camera**, **Battery Status**, and **Location Services**

<details>
<summary>More Screenshots (Wi-Fi, Bluetooth, Battery, Audio Output, Location)</summary>

| Wi-Fi | Bluetooth |
| :---: | :---: |
| <img src="screenshots/04-wifi.png" width="360" alt="Wi-Fi" /> | <img src="screenshots/05-bluetooth.png" width="360" alt="Bluetooth" /> |

| Battery | Audio Output |
| :---: | :---: |
| <img src="screenshots/06-battery.png" width="360" alt="Battery" /> | <img src="screenshots/07-audio-output.png" width="360" alt="Audio Output" /> |

| Location Services |
| :---: |
| <img src="screenshots/08-location.png" width="560" alt="Location Services" /> |

</details>

### What's not working yet
- ❌ **Sleep and wake**: Modern Standby (S0ix) firmware does not enter traditional S3 sleep (`S0ixSleep.kext` not yet integrated).
- ❌ **Audio input**: `Built-in Microphone` appears under `layout-id=21`, but records silence (a flat line) because the internal PDM DMIC array is wired to Intel SST and `IntelSSTDMIC` cannot currently hook `SimpleHDA`'s in-memory `AppleHDA` on macOS Tahoe. Use a Bluetooth headset mic or USB mic instead.
- ❌ **HDMI output**: Severe green/magenta color distortion when outputting over the built-in HDMI port. Use USB-C / DP Alt Mode instead.
- ❌ **AirDrop / Continuity**: Not supported due to Intel Wi-Fi lacking Apple AWDL.
- ❌ **4G WWAN & Fingerprint Reader**: Unsupported on macOS.

| Audio Input (Flat Line) | HDMI Color Glitch |
| :---: | :---: |
| <img src="screenshots/09-audio-input.png" width="380" alt="Audio Input Interface" /> | <img src="screenshots/10-hdmi-glitch.jpg" width="320" alt="HDMI Output Color Glitch" /> |

---

## Key `boot-args`
```text
keepsyms=1 debug=0x100 -allow3d -igfxdvmt -disablegfxfirmware -vi2c-force-polling -wex-tgl-edp-keep -wex-edp-fix-training
```
*(Verbose `-v` and OpenCore pre-picker debug logging `Target=0` are disabled for clean daily booting.)*

## Installation Notes
1. After reaching the macOS desktop, install **`WhateverXe-Graphics-0.4.5.pkg`** (from [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe/releases)) and reboot for full Intel Iris Xe hardware acceleration.
2. For Windows + macOS dual-boot time sync (fixing the 8-hour offset), run in an elevated Windows CMD:
   ```cmd
   reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
   ```

## Credits
- **[qqaoshi888/WhateverXe](https://github.com/qqaoshi888/WhateverXe/releases/tag/0.8.6)** (`lyndon-0.8.6` branch, `-wex-edp-fix-training` internal 4K eDP fix)
- **[b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)** (Upstream Tiger Lake Xe-LP graphics driver & `WhateverXe-Graphics-0.4.5.pkg`)
- **[laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)** & **[laobamac/itlwm](https://github.com/laobamac/itlwm)** (macOS Tahoe AppleHDA restoration & Tahoe `AirportItlwm`)
- **Acidanthera** (OpenCore, Lilu, AppleALC, VirtualSMC, VoodooPS2, BrightnessKeys, NVMeFix, BrcmPatchRAM/BlueToolFixup)
- **OpenIntelWireless**, **VoodooI2C**, **USBToolBox**, **ReYogaSMC**, **1Revenger1** (ECEnabler), **dhinakg** (AMFIPass)
