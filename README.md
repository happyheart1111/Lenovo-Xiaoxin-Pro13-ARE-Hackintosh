# Lenovo 小新 Pro 13 ARE (2020) 黑苹果 EFI — macOS Sequoia

适用于 **联想小新 Pro 13 ARE 2020**(Ryzen 4000U/4000H 平台)的 OpenCore EFI。
本机从 **macOS Monterey 原版升级至 Sequoia 15.8**,当前配置在 15.8.x 上稳定运行。

> 基于上游 [wubiao1998/Lenovo-Xiaoxin-Pro13-AMD-hackintosh](https://github.com/wubiao1998/Lenovo-Xiaoxin-Pro13-AMD-hackintosh) 派生,
> 针对 macOS 15 (Sequoia) 修复与调优,详见下方「关键排障结论」。

## 硬件配置

| 项目 | 型号 |
|---|---|
| 机型 | Lenovo 小新 Pro 13 ARE 2020 |
| CPU | AMD Ryzen 7 4800U(8 核 / Vega 8 核显) |
| 核显 | AMD Radeon Vega 8 Graphics(NootedRed 驱动) |
| 无线 | Realtek RTL8822CE(AirportRTW) |
| 声卡 | Realtek ALC257(AppleALC,`alcid=96`) |
| 触控板 | I2C HID(VoodooI2C 2.8 + AMD GPIO 定制构建) |

## 环境版本

| 组件 | 版本 |
|---|---|
| OpenCore | **1.0.8 RELEASE**(请勿使用 DEBUG 版,原因见下) |
| macOS | Sequoia 15.8.x(Darwin 24.6) |
| SMBIOS | MacBookPro16,3 |

## 运行状态

| 功能 | 状态 |
|---|---|
| 系统引导 | ✅ Sequoia 15.8.3 稳定 |
| 核显加速 | ✅ NootedRed(非 NoAccel 模式) |
| 触控板 | ✅ VoodooI2C 轮询模式 |
| 键盘 | ✅ VoodooPS2 |
| 电池 / 亮度键 / 传感器 | ✅ SMCBatteryManager / BrightnessKeys / SMCLightSensor |
| USB | ✅ USBToolBox + 定制 USBMap |
| Wi-Fi (RTL8822CE) | ⚠️ AirportRTW 2.3.3(仅 macOS 15.2+ 可用,config 已按 Darwin 24 区间启用) |
| 声卡 | ⚠️ AppleALC `alcid=96` |
| 蓝牙 | ⚠️ 本机实为博通模块,`IntelBluetoothFirmware` 可能无效,待验证 |

## 关键排障结论(本项目最有价值的部分)

在 Monterey → Sequoia 升级过程中踩过并已解决的坑,同类机型大概率适用:

### 1. VoodooGPIO 必须「保链接、禁启动」(最重要)

**现象**:触控板 I2C 栈完整注入后,内核启动阶段必崩(卡 Logo / 重启循环);
2.8-AMD 与官方 2.9.1 两代 VoodooGPIO 构建均复现。

**结论**:VoodooI2C 主驱动对 GPIO 仅有一个符号引用(`VoodooGPIO::metaClass`),
该符号被 OpenCore 填 0 时内核可正常存活(有守护分支);而 GPIO 驱动**真正绑定
硬件启动**(`VoodooGPIOAMD` 匹配 `AMDI0030`)时会在 Sequoia 内核上崩溃。

**方案**(`EFI/OC/Kexts/VoodooI2C.kext/Contents/PlugIns/VoodooGPIO.kext/Contents/Info.plist`
已按此修改):保留 GPIO 二进制注入以满足链接与依赖声明,但把其 Info.plist 中
**全部 personality 的 `IONameMatch` 改为不匹配值**(如 `VoodooGPIODisabled`),
使驱动永远不绑定硬件。配合 `-vi2c-force-polling`(轮询模式,不依赖 GPIO 中断路径),触控板正常工作。

### 2. 触控板栈必须用 VoodooI2C 2.8 + AMD GPIO 定制构建

官方 VoodooI2C 2.9.1 的 VoodooGPIO **不含**可用的 AMD GPIO 路径,在本机 Sequoia 上
不可用;本仓库的 `VoodooI2C.kext` / `VoodooI2CHID.kext` 为上游验证过的
**2.8 + VoodooGPIO-AMD 定制构建**(personalities 含 `VoodooGPIOAMD`),与本机硬件实测兼容。

### 3. VoodooI2CServices.kext 必须带 ExecutablePath

config 重建时若把 `VoodooI2CServices.kext` 的 `ExecutablePath` 丢失,
会被当「纯 plist kext」注入:DEBUG 版 OpenCore 直接
`ASSERT → CpuDeadLoop` 假死;RELEASE 版虽能引导,但依赖声明不完整。
正确值:`Contents/MacOS/VoodooI2CServices`。

### 4. kext 注入顺序 = 依赖在前

OpenCore 1.0.8 对「依赖后置」的注入直接拒绝(`Invalid Parameter`)。
正确顺序(本 config 已按此排列):

```
VoodooI2C.kext → VoodooInput → VoodooI2CServices → VoodooGPIO → VoodooI2CHID.kext
```

### 5. 内核补丁

AMD Vanilla 内核补丁 25 条(22 启用),`Force cpuid_cores_per_package` 补丁的
Replace 值为 **0x08**(4800U = 8 物理核)。换 CPU 需同步修改。

### 6. 只用 RELEASE 版 OpenCore

DEBUG 版对「plist-only 注入 + Info.plist 含 CFBundleExecutable」的组合会触发
`ASSERT + CpuDeadLoop`(无限假死),RELEASE 版该检查不编译。

## 安装

1. 将 `EFI` 文件夹复制到目标磁盘 ESP 分区的 `EFI/OC`(保留 ESP 内已有引导文件,
   并把 `EFI/BOOT/BOOTx64.efi`(OC bootstrap)覆盖为磁盘默认引导入口,原文件先备份)。
2. **生成你自己的 SMBIOS**(必须!本仓库已清空序列号/MLB/UUID):
   用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 选 `MacBookPro16,3`
   生成并填入 `config.plist → PlatformInfo → Generic`。
3. BIOS 建议(以你机器实际菜单为准):关闭 Secure Boot;关闭 fTPM(Ryzen 黑苹果建议);
   开启 Above 4G Decoding(如有)。
4. 首选引导方式:启动菜单选内置盘;进入 OC 选择器后选 macOS。
5. 建议保留一根带本 EFI 的 U 盘作救援盘。

## 更新 OpenCore / kext

- 更新 OpenCore 时,`OpenCore.efi`、`EFI/BOOT/BOOTx64.efi`、`Drivers/*.efi`(OpenRuntime 等)
  必须取自**同一版本**;更新后用 [ocvalidate](https://github.com/acidanthera/OpenCorePkg/releases)
  校验 config。
- 升级 macOS 大版本前,先确认 [NootedRed](https://github.com/ChefKissTB/NootedRed)
  与 AirportRTW 对新系统的支持状态。

## 致谢

- [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)、Lilu 及各插件作者
- [ChefKissTB/NootedRed](https://github.com/ChefKissTB/NootedRed) — AMD APU 核显驱动
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) 及 VoodooGPIO-AMD 定制构建的社区作者
- [wubiao1998/Lenovo-Xiaoxin-Pro13-AMD-hackintosh](https://github.com/wubiao1998/Lenovo-Xiaoxin-Pro13-AMD-hackintosh) — 本 EFI 的上游基座
- [AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla) — AMD 内核补丁
- Senmn — AirportRTW(RTL8822CE 无线驱动)
- Dortania 文档与 AMD 黑苹果社区

## 免责声明

仅供个人学习与备份用途。因使用本 EFI 造成的任何问题需自行承担;SMBIOS 请务必自行生成,
不要复用他人序列号。
