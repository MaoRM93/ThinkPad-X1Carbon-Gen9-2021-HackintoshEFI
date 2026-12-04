[English](README.md) | **简体中文**

# ThinkPad X1 Carbon Gen 9 (2021) 黑苹果 EFI

适用于 **Lenovo ThinkPad X1 Carbon Gen 9 (`20XWA004CD`)** 的 OpenCore **1.0.8** 引导配置，目标系统为 **macOS Tahoe 26.7.3 (25G342)**。

> **致谢与关键项目说明**：
> - 4K 内屏点亮与熄屏唤醒（`-wex-edp-fix-training` + `-wex-edp-wake-cycle`）采用 **[qqaoshi888/WhateverXe](https://github.com/qqaoshi888/WhateverXe/releases/tag/0.8.6)**（`0.8.6` / `lyndon-0.8.6` 分支，Fork 自 [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)），并需配合 `WhateverXe-Graphics-0.4.5.pkg` 使用。
> - Wi-Fi、802.1X 企业网（如 `RUC-Mobile`）以及 **隔空投送（AirDrop）/ 接力 / 通用剪贴板** 采用 **[retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.7.0-alpha.4)**（`0.7.0-alpha.4` Tahoe 版）+ `BTLEAdvFixup.kext`（`0.9.8`）。
> - **指纹解锁（近似 Touch ID 体验）** 使用 **[labrouss/RidgeKey](https://github.com/labrouss/RidgeKey/releases/latest)**（`RidgeKey-1.1.1.pkg`，针对 Synaptics Match-on-Chip `06cb:00fc` 的用户态守护进程与应用）。

> **重要提示**：日常使用或登录 iCloud 前，请在 `EFI/OC/config.plist` 中重新生成你自己的 `MacBookPro16,2` SMBIOS 信息（`SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM`）。

## 硬件配置

| 硬件 | 型号 / 详情 |
| :--- | :--- |
| **机型** | Lenovo ThinkPad X1 Carbon Gen 9 (2021, `20XWA004CD`) |
| **BIOS** | `N32ETA2W 1.78` |
| **CPU** | Intel Core i7-1165G7 (Tiger Lake-U) |
| **核显** | Intel Iris Xe Graphics (`8086:9A49`, 1536 MB) |
| **内屏** | 14" 3840 × 2400 (CSOT `MNE007ZA1-2`, eDP 1.4) |
| **无线 / 蓝牙** | Intel AX201 (`8087:0026`) |
| **指纹** | Synaptics Prometheus Match-on-Chip (`06cb:00fc`) |
| **声卡** | Realtek ALC287 (经由 Intel SST `8086:A0C8` 连接) |
| **触摸板 / 键盘** | SYNA8008 (I2C HID) + PS/2 键盘、小红点与物理按键 |
| **系统版本** | macOS Tahoe 26.7.3 (`25G342`) |

<img src="screenshots/01-about-this-mac.png" width="680" alt="关于本机 - macOS Tahoe 26.7.3" />

---

## 适配状态

### 已正常工作
- ✅ **Iris Xe 核显硬件加速**（通过 `qqaoshi888/WhateverXe` 0.8.6 分支 + `WhateverXe-Graphics-0.4.5.pkg` 开启 Metal / QE/CI）
- ✅ **原生 4K 内屏显示与显示器熄屏唤醒**（通过 `-wex-edp-fix-training` 点亮 `3840 × 2400` HiDPI，通过 `-wex-edp-wake-cycle` 修复仅熄屏后亮屏）
- ✅ **内屏亮度调节与快捷键**（`SSDT-PNLF.aml` `_UID=19` + `BrightnessKeys.kext` + `ReYogaSMC.kext`，支持系统滑块与键盘快捷键）
- ✅ **USB-C 一线通 / C 转 DP 视频输出**（实测最高支持 4K 60Hz，更高刷新率未测试）

<img src="screenshots/02-dual-display-usbc.jpg" width="680" alt="4K 内屏 + USB-C 外接双屏正常显示" />

<img src="screenshots/03-internal-display-brightness.png" width="520" alt="内建显示器 HiDPI、亮度滑块与 Display P3" />

- ✅ **Wi-Fi（含 802.1X 企业认证网络）**（`ForbiddenItlwm.kext` `0.7.0-alpha.4` Tahoe 版 —— 5GHz、手机热点、网页 Portal 与 `RUC-Mobile` 等 802.1X 网络均正常）
- ✅ **隔空投送（AirDrop）、接力（Handoff）与通用剪贴板**（`ForbiddenItlwm.kext` `0.7.0-alpha.4` + `BTLEAdvFixup.kext` `0.9.8`，配合 `-btleadv itlawdlsched=1 -btleadvnodupfilter`）
- ✅ **蓝牙**（`IntelBluetoothFirmware.kext` 2.5.2 + `BlueToolFixup.kext` 2.7.2 + `BTLEAdvFixup.kext` 0.9.8；已禁用 `IntelBTPatcher.kext`）
- ✅ **指纹解锁（近似 Touch ID）**：通过 **[labrouss/RidgeKey](https://github.com/labrouss/RidgeKey)**（安装 `RidgeKey-1.1.1.pkg`）实现 **锁屏指纹解锁、管理员授权弹窗、终端 `sudo` 指纹确认及指纹手势**，且不会擦除 Windows Hello / BIOS 指纹；*(注：非苹果 T2 安全隔区原生 Touch ID，Apple Pay / App Store / Safari Passkey 不可用)*
- ✅ **触摸板、小红点及物理三键（macOS 与 Windows 双系统均正常）**（`VoodooI2C.kext` 2.9.1 + `VoodooI2CHID.kext` + 修复版 `SSDT-XOSI.aml` + `-vi2c-force-polling`；非 Darwin 系统下已透传 `_OSI(Arg0)`，经 OpenCore 进 Windows 不再失效）
- ✅ **键盘背光与功能快捷键**（`ReYogaSMC.kext` 2.1.0 + `BrightnessKeys.kext` 1.0.3）
- ✅ **音频输出（内置扬声器）**（`SimpleHDA.kext` 1.0.2 + `AppleALC.kext` 1.9.8，`layout-id=21`）
- ✅ **USB 存储设备与高速口**（`USBToolBox.kext` 1.2.0 + `UTBDefault.kext` 1.0）
- ✅ **Apple ID 登录**、**内置摄像头**、**电池电量显示**、**系统定位服务**
- ✅ **图形化引导选单（OpenCanopy）**（采用 [Acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData) 的 `GoldenGate` 主题，配合 `Resolution=Max` 与 `UIScale=2` 适配 4K HiDPI 高分屏）

<details>
<summary>更多实测截图（Wi-Fi、蓝牙、电池、音频输出、定位）</summary>

| Wi-Fi | 蓝牙 |
| :---: | :---: |
| <img src="screenshots/04-wifi.png" width="360" alt="Wi-Fi" /> | <img src="screenshots/05-bluetooth.png" width="360" alt="蓝牙" /> |

| 电池状态 | 音频输出 |
| :---: | :---: |
| <img src="screenshots/06-battery.png" width="360" alt="电池" /> | <img src="screenshots/07-audio-output.png" width="360" alt="音频输出" /> |

| 定位服务 |
| :---: |
| <img src="screenshots/08-location.png" width="560" alt="定位服务" /> |

</details>

### 暂不可用 / 已知问题
- ❌ **整机深度睡眠（S0ix）**：机型固件默认处于 Modern Standby（S0ix），无法进入传统 S3 睡眠（`-wex-edp-wake-cycle` 仅解决“仅熄屏唤醒”，不解决整机睡眠）。
- ❌ **音频输入（内置麦克风）**：`layout-id=21` 下可识别出 `Internal Microphone`，但录音波形为一条直线（内置 PDM 阵列麦挂在 Intel SST 上，目前 `IntelSSTDMIC` 在 Tahoe 下无法解析 `SimpleHDA` 内存装载的 `AppleHDA` 符号）。建议使用蓝牙耳机麦或 USB 麦克风代替。
- ❌ **HDMI 视频输出花屏**：机身物理 HDMI 接口输出呈绿/粉偏色花屏，建议改用 USB-C / DP Alt Mode 外接显示器。
- ❌ **Instant Hotspot、无线随航（Sidecar）与 4G WWAN**：暂不支持（USB 有线随航可用）。

| 音频输入（无波形） | HDMI 输出偏色花屏 |
| :---: | :---: |
| <img src="screenshots/09-audio-input.png" width="380" alt="音频输入接口" /> | <img src="screenshots/10-hdmi-glitch.jpg" width="320" alt="HDMI 花屏效果" /> |

---

## 关键启动参数（`boot-args`）
```text
keepsyms=1 debug=0x100 -allow3d -igfxdvmt -disablegfxfirmware -vi2c-force-polling -wex-tgl-edp-keep -wex-edp-fix-training -btleadv -wex-edp-wake-cycle itlawdlsched=1 -btleadvnodupfilter
```
*(已关闭 `-v` 啰嗦跑码及 OpenCore 选单前调试日志 `Target=0`，日常开机干净简洁。)*

## 使用说明
1. **重新自拟 SMBIOS**：下载后请先将 `EFI/OC/config.plist` 中全零占位的 `SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM` 替换为自拟的 `MacBookPro16,2` 四码。
2. **安装核显驱动包**：首次进入 macOS 桌面后，必须安装 **`WhateverXe-Graphics-0.4.5.pkg`**（来自 [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe/releases)）并重启，核显硬件加速才会生效。
3. **可选：开启指纹解锁**：从 [labrouss/RidgeKey](https://github.com/labrouss/RidgeKey/releases/latest) 下载安装 **`RidgeKey-1.1.1.pkg`**，即可在锁屏、授权弹窗和 `sudo` 中使用电源键指纹。
4. **macOS 系统更新前提醒**：因 `BTLEAdvFixup` 在内存中修补 `bluetoothd`，升级系统小版本前请先临时去掉 `-btleadv` 与 `-btleadvnodupfilter` 重启一次再点更新。
5. **左 Alt ↔ Command 键位习惯**：在 **系统设置 → 键盘 → 键盘快捷键 → 修饰键** 中将 **Option (`⌥`)** 与 **Command (`⌘`)** 互换，即可让空格左侧的左 `Alt` 充当 `Command`。
6. **解决双系统时间差 8 小时**：在 Windows 管理员 CMD 下执行：
   ```cmd
   reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\TimeZoneInformation" /v RealTimeIsUniversal /t REG_DWORD /d 1 /f
   ```

## 致谢
- **[qqaoshi888/WhateverXe](https://github.com/qqaoshi888/WhateverXe/releases/tag/0.8.6)**（`lyndon-0.8.6` 分支，提供 `-wex-edp-fix-training` 与 `-wex-edp-wake-cycle`）
- **[b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe)**（上游 Intel Xe-LP 核显驱动与 `WhateverXe-Graphics-0.4.5.pkg`）
- **[retropineaple/ForbiddenItlwm](https://github.com/retropineaple/ForbiddenItlwm)**（`0.7.0-alpha.4` AWDL/隔空投送、802.1X 修复与 `BTLEAdvFixup`）
- **[labrouss/RidgeKey](https://github.com/labrouss/RidgeKey)**（类 Touch ID 指纹登录与授权工具）
- **[laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)**（Tahoe 原版 AppleHDA 内存还原）
- **Acidanthera**（OpenCore、OpenCanopy 与 OcBinaryData、Lilu、AppleALC、VirtualSMC、VoodooPS2、BrightnessKeys、NVMeFix、BlueToolFixup）
- **OpenIntelWireless**、**VoodooI2C**、**USBToolBox**、**ReYogaSMC**、**1Revenger1**（ECEnabler）、**dhinakg**（AMFIPass）
