# 国科微 GK6323V100C

国科微 **Goke GK6323V100C** 机顶盒 SoC 的 **AArch64 主线 Linux 6.18.y** 开源适配项目，与海思 Hi3798CV200 / Hi3798MV310、晨星 MSO9385 共用统一 6.18.y 内核树与开源媒体栈，面向通用 Debian 13 ARM64 系统（原 6.12.y 文档与配置已迁移升级至 6.18.y）。

- **固件与内核更新包**：[Releases](https://github.com/HiSilicon-Development/firmware/releases)
- **源码同步与编译**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)

---

## SoC 硬件概览

**GK6323V100C** 是国科微（Goke Micro）面向 4K 超高清智能机顶盒与媒体终端推出的 64 位 ARMv8.2-A SoC，集成四核 Arm Cortex-A55 处理器与 Arm Mali-450 GPU。其系统外设、显示、音频与编码子系统延续了海思机顶盒平台架构，而视频硬件解码引擎（VDH V5R7B5 / VFMW v6.2）采用独立的寄存器、消息协议与本地 SMMU，因此在 Linux 6.18.y 中以独立的 `gk-vdec` 驱动实现无状态硬件解码，并与 `histb-venc`、`histb-vpss`、`histb-jpgd`、`histb-png`、`histb-aiao` 共同组成标准 V4L2 / DRM / ASoC 开源媒体加速栈：

| 模块 | 硬件规格与 Linux 6.18.y 实现 |
| --- | --- |
| **CPU 与中断** | 四核 64 位 Arm Cortex-A55（ARMv8.2-A，NEON / 硬件浮点），GICv3 中断控制器，PSCI 多核启动；OTP 校准 + PWM 联合调压 DVFS 与温控降频 |
| **GPU** | Arm Mali-450（OpenGL ES 2.0 / 1.1、OpenVG 1.1），Linux 主线开源 `lima` DRM 驱动 + 200–675 MHz `devfreq` |
| **内存接口** | DDR3 / DDR3L / DDR4 / LPDDR4（最高 32 位宽） |
| **显示与音频** | `histb-vdp` + `histb-hdmi` DRM/KMS（最高 4Kp60）；`histb-aiao` ASoC（`CM311-5S-HDMI` HDMI 音频与 S/PDIF TX） |
| **视频硬解** | `gk-vdec` 独立 VDH V5R7B5 / VFMW v6.2 无状态解码驱动：4Kp60 H.265 / AVS2（8/10-bit）、4Kp30 H.264、VP9（8/10-bit）、1080p60 MPEG-2 / VP8 / AVS / AVS+ |
| **视频硬编与图像** | `histb-venc`（V500，单路最高 1080p30 H.264 / HEVC Main）、`histb-jpgd`（JPEG 硬解）、`histb-png`（PNG 硬解）、`histb-vpss`（线性缩放/裁剪后处理）；配套 FFmpeg 9.1 |
| **存储、网络与外设** | 8-bit eMMC、SDIO 3.0、片内 10/100 Mb/s FEMAC + EPHY、3 × USB 2.0 Host、UART、I²C、IR 红外、GPIO、SP805 看门狗、HWRNG |
| **封装** | 14 × 14 mm TFBGA |

> 型号区分：GK6323V100C 与 GK6323V100B 在封装、GPU 配置及编码规格上存在差异，本仓库仅针对 **GK6323V100C**。

---

## 支持机型

| 机型 | 内存 / 存储 | 在线更新 / 刷机方式 | 机型文档 |
| --- | --- | --- | --- |
| **中国移动 CM311-5S-ZG** | 2 GB DDR + 8-bit eMMC | HiTool 首次烧录 / `update-cm311-5s-*.tar.gz` 原地在线升级 | **[CM311-5S-ZG 机型与硬件文档](devices/CM311-5S-ZG.md)** |

---

## 快速安装与编译

### 已有系统在线升级内核
1. 在 [Releases](https://github.com/HiSilicon-Development/firmware/releases) 下载 `update-cm311-5s-<ver>-<date>.tar.gz` 并核对 `SHA256SUMS`。
2. 解压后先执行只读预检：`sudo sh update.sh --check`。
3. 预检通过后执行安装：`sudo sh update.sh --reboot`（仅更新 `mmcblk0p4` 偏移 2 MiB 处的 `DTB + uImage` 与 `/lib/modules`，完整保留 `p1` Fastboot、`p3` `hwconfig` 及 `p4` 前 2 MiB 本机 BL31）。

### 从源码编译内核
使用 [manifest](https://github.com/HiSilicon-Development/manifest) 同步源码后，在 [build](https://github.com/HiSilicon-Development/build) 目录执行：

```bash
./build.sh --target kernel --boards cm311-5s
```

---

## SoC 硬件资源与地址映射参考

下表汇总 `arch/arm64/boot/dts/goke/gk6323v100c.dtsi` 中的片上硬件物理基址与 GICv3 中断号（SPI）：

| 硬件模块 | 物理基址 | GICv3 SPI | 说明 |
| --- | --- | --- | --- |
| **GICv3** | GICD `0xf1000000`；GICR `0xf1040000` | — | 四核 Cortex-A55 中断控制器 |
| **SYSCTRL / PERICTRL / CRG** | `0xf8000000` / `0xf8a20000` / `0xf8a22000` | — | 系统控制、外设控制与时钟复位 |
| **OTP / PWM 调压 / 温度传感器** | `0xf8ab0000` / `0xf8a2301c` / `0xf8a23028` | — | 工艺校准、CPU/GPU 联合调压与片上测温 |
| **IR 红外 / 看门狗 / UART0** | `0xf8001000` / `0xf8a2c000` / `0xf8b00000` | 47 / — / 49 | IR、SP805 看门狗、PL011 调试串口 |
| **GPIO4 / GPIO5** | `0xf8b24000` / `0xf8004000` | 112 / 113 | PL061 GPIO 控制器 |
| **VDEC（VDH + Wrapper + SMMU）** | `0xf8c30000` / `0xf8c3a000` / `0xf8c3d000` | 137 / 149 | 独立视频硬解引擎（V5R7B5 / VFMW v6.2）与本地 SMMU |
| **JPGD / PNG / VENC / VPSS** | `0xf8c40000` / `0xf8c70000` / `0xf8c80000` / `0xf8cb0000` | 97 / 96 / 101 / 93 | 图像硬解、视频硬编与后处理 |
| **VDP / AIAO / HDMI** | `0xf8cc0000` / `0xf8cd0000` / `0xf8ce0000`（PHY `0xf8d30000`） | 90 / 84 / 88 | 显示控制器、音频控制器与 HDMI TX/PHY |
| **Mali-450 GPU** | `0xf9200000` | 94 | GP / PP0 / PP1 / MMU / PMU 共享中断 |
| **eMMC / SDIO** | `0xf9830000` / `0xf9c40000` | 35 / 86 | DesignWare MMC/SDIO 控制器 |
| **USB 2.0 PHY / OHCI / EHCI** | `0xf9865000` / `0xf9880000` / `0xf9890000` | — / 67 / 66 | USB 2.0 物理层与主控 |
| **百兆以太网（FEMAC）** | `0xf9c30000` | 72 | 片内 10/100 Mb/s MAC + EPHY |

---

## 相关仓库

- [linux-6.18.y](https://github.com/HiSilicon-Development/linux-6.18.y)：统一 6.18.y 主线内核源码树
- [FFmpeg（9.1 分支）](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1) · [HiVXE-2.0（GK6323V100C 章节）](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c)：硬件编解码、图像硬解、后处理支持清单与 FFmpeg 9.1 用法
- [manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)：源码同步清单与自动化构建脚本
- 同组织其他平台：[Hi3798Cv200](https://github.com/HiSilicon-Development/Hi3798Cv200) · [MSO9385](https://github.com/HiSilicon-Development/MSO9385)

---

## 免责声明

本项目（含内核源码、硬件文档与驱动配置）仅供个人技术研究、学习与开源社区交流使用。刷机与底层存储调试存在变砖风险，操作前请务必备份原厂 `Fastboot`、`hwconfig` 及本机 `BL31` 分区；下载、编译或使用本项目即代表您已阅读并同意自行承担全部操作与法律责任。

---

## 公开参考资料

- 国科微官方产品页：[GK6323V100C 中文产品页](http://www.gokemicro.com/zngd/info.aspx?itemid=304) · [GK6323V100C 英文产品页](http://www.goke.com/en/zngd/info.aspx?itemid=351) · [GK6323V100B 产品页（型号区分）](http://www.gokemicro.com/zngd/info.aspx?itemid=47)
- Arm 架构文档：[Cortex-A55 处理器](https://www.arm.com/products/silicon-ip-cpu/cortex-a/cortex-a55)
- 公开板级参考：[公开 GK6323V100C 设备树样本](https://github.com/WowYouCanReallyDance/cm311-5-gk6323-dtb/blob/ae5c4e6e8cde159c9f846a8b37553efa1a918c77/dtbdump_Goke.dts) · [Sumavision MediaBox Q7 规格表](https://cdn.prod.website-files.com/63364c5443334f68698c00e7/636218f5da06918057927c4e_MediaBox_Q7_Sumavision.pdf)
