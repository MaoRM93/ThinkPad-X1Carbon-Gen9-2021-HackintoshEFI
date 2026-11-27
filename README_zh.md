[English](README.md) | **简体中文**

# ThinkPad X1 Carbon Gen 9 (2021) 黑苹果 EFI

适用于 **Lenovo ThinkPad X1 Carbon Gen 9 (`20XWA004CD`)** 的 OpenCore **1.0.8** 引导配置，目标系统为 **macOS Tahoe 26.7.3 (25G342)**。

> **重要提示**：日常使用前，请在 `EFI/OC/config.plist` 中重新生成你自己的 SMBIOS 信息（`SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM`）。

## 硬件配置

| 硬件 | 型号 / 详情 |
| :--- | :--- |
| **机型** | ThinkPad X1 Carbon Gen 9 (`20XWA004CD`) |
| **BIOS** | `N32ETA2W 1.78` |
| **CPU** | Intel Core i7-1165G7 (Tiger Lake-U) |
| **核显** | Intel Iris Xe Graphics (`8086:9A49`) |
| **内屏** | 14" 3840×2400 (CSOT `MNE007ZA1-2`, eDP 1.4) |
| **无线 / 蓝牙** | Intel AX201 (`8087:0026`) |
| **声卡** | Realtek ALC287 (经由 Intel SST 连接) |
| **触摸板** | SYNA8008 (I2C HID) + PS/2 小红点与物理按键 |

## 适配状态

### 已正常工作
- **macOS Tahoe 26.7.3** 安装与正常启动
- **核显硬件加速（Metal / QE/CI）**：通过 `WhateverXe.kext` (0.8.6) + `WhateverXe-Graphics-0.4.5.pkg` 在**外接显示器（USB-C / HDMI）**上正常开启
- **Wi-Fi**：`AirportItlwm.kext` 2.4.0 alpha
- **内置键盘、小红点及触摸板物理三键**：`VoodooPS2Controller.kext` 2.3.7
- **I2C 触摸板触控面**：`VoodooI2C.kext` 2.9.1 + `VoodooI2CHID.kext` + `SSDT-XOSI.aml` + `-vi2c-force-polling`

### 已知问题 / 待完善
- **4K eDP 内屏（`MNE007ZA1-2`）**：系统设置中可识别到 `AppleBacklightDisplay`，但受限于 `WhateverXe` 对 eDP 1.4 面板的链路训练问题，当前无背光/黑屏，需暂用 USB-C / HDMI 外接显示器。
- **蓝牙**：可扫描到设备列表，但无法配对连接。
- **声卡（ALC287）**：暂未驱动成功（已测试 `AppleALC` `layout-id` 11 / 21）。

## 关键启动参数（`boot-args`）
```
-v keepsyms=1 debug=0x100 -allow3d -igfxdvmt -disablegfxfirmware -vi2c-force-polling -wex-tgl-edp-keep -wex-edp-fix-training
```

## 使用说明
- 进入 macOS 桌面后，必须安装 `WhateverXe-Graphics-0.4.5.pkg`（写入 `/Library` 并重建 AuxKC）并重启，核显硬件加速才会生效。
