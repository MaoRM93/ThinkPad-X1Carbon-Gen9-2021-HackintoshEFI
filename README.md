**English** | [简体中文](README_zh.md)

# ThinkPad X1 Carbon Gen 9 (2021) Hackintosh EFI

OpenCore **1.0.8** EFI for **Lenovo ThinkPad X1 Carbon Gen 9 (`20XWA004CD`)** targeting **macOS Tahoe 26.7.3 (25G342)**.

> **Important**: Please regenerate your own SMBIOS (`SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM`) in `EFI/OC/config.plist` before daily use.

## Hardware Specifications

| Component | Model / Details |
| :--- | :--- |
| **Model** | ThinkPad X1 Carbon Gen 9 (`20XWA004CD`) |
| **BIOS** | `N32ETA2W 1.78` |
| **CPU** | Intel Core i7-1165G7 (Tiger Lake-U) |
| **iGPU** | Intel Iris Xe Graphics (`8086:9A49`) |
| **Display** | 14" 3840×2400 (CSOT `MNE007ZA1-2`, eDP 1.4) |
| **Wi-Fi / BT** | Intel AX201 (`8087:0026`) |
| **Audio** | Realtek ALC287 (via Intel SST) |
| **Trackpad** | SYNA8008 (I2C HID) + PS/2 TrackPoint & Buttons |

<img width="1707" height="1280" alt="a51c60cece16ac08cc28993edceb1bae" src="https://github.com/user-attachments/assets/e9325ae4-88f9-4b72-8b61-9cc37fbc3688" />


## Status

### Working
- **macOS Tahoe 26.7.3** boot & installation
- **Graphics Acceleration (Metal / QE/CI)** via `WhateverXe.kext` (0.8.6) + `WhateverXe-Graphics-0.4.5.pkg` on **external displays (USB-C / HDMI)**
- **Wi-Fi** (`AirportItlwm.kext` 2.4.0 alpha)
- **Built-in Keyboard, TrackPoint & Physical Buttons** (`VoodooPS2Controller.kext` 2.3.7)
- **I2C Trackpad** (`VoodooI2C.kext` 2.9.1 + `VoodooI2CHID.kext` + `SSDT-XOSI.aml` + `-vi2c-force-polling`)

### Known Issues / Work in Progress
- **Internal 4K eDP Display (`MNE007ZA1-2`)**: Detected in System Settings (`AppleBacklightDisplay`), but backlight/display does not light up due to `WhateverXe` eDP 1.4 link-training limitations. Use an external USB-C/HDMI display for now.
- **Bluetooth**: Scans nearby devices, fails to pair/connect.
- **Audio (ALC287)**: Not working yet (`AppleALC` with `layout-id` 11 / 21 tested).
 <img width="1702" height="1276" alt="00cc659be3e39e09ade43cfbb366fa26" src="https://github.com/user-attachments/assets/373cc43e-9011-49d7-a288-8bfcce48c185" />


## Key `boot-args`
```
-v keepsyms=1 debug=0x100 -allow3d -igfxdvmt -disablegfxfirmware -vi2c-force-polling -wex-tgl-edp-keep -wex-edp-fix-training
```

## Notes
- `WhateverXe-Graphics-0.4.5.pkg` must be installed inside macOS (`/Library` + AuxKC) after reaching the desktop for hardware acceleration to take effect.
