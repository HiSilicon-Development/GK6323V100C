# 国科微 GK6323V100C Linux 6.12.y 适配项目

本项目为 **国科微 GK6323V100C** 机顶盒 SoC 的 **AArch64 Linux 6.12.y** 开源移植工程，基于与海思 Hi3798CV200 / Hi3798MV310 统一的 6.12.y 内核树与开源媒体栈构建。

---

## 芯片与平台概览

**GK6323V100C** 是国科微（Goke Micro）面向 4K 超高清智能机顶盒与媒体终端推出的 64 位 ARMv8.2-A SoC，集成四核 Arm Cortex-A55 处理器与 Arm Mali-450 GPU。其系统外设、显示与编码子系统延续了海思机顶盒平台架构，而视频硬件解码引擎（VDH / VFMW v6.2）采用独立的寄存器、消息协议与本地 SMMU，因此在 Linux 6.12.y 中以独立的 `gk-vdec` 驱动实现解码，并与 `histb-venc`、`histb-vpss`、`histb-jpgd`、`histb-png` 共同组成标准 V4L2/DRM 开源媒体加速栈。

| 模块 | GK6323V100C 硬件规格（国科微公开规格） |
| --- | --- |
| **CPU** | 四核 64 位 Arm Cortex-A55（ARMv8.2-A，带 NEON 与硬件浮点），GICv3 中断控制器，PSCI 多核启动 |
| **GPU** | Arm Mali-450（OpenGL ES 2.0 / 1.1、OpenVG 1.1），Linux 开源 `lima` 驱动 |
| **内存接口** | DDR3 / DDR3L / DDR4 / LPDDR4（最高 32 位宽） |
| **存储与启动** | eMMC、SLC/MLC NAND、2 × SDIO 3.0 |
| **视频解码** | 4Kp60 H.265 / AVS2、4Kp30 H.264、1080p60 MPEG / AVS，以及 VP8 / VP9 等多格式硬解 |
| **视频编码** | 单路最高 1080p30 H.264 / H.265（HEVC Main）硬编 |
| **图像解码** | 独立 JPEG / PNG 硬件解码 |
| **显示与音频** | HDMI（最高 4Kp60）、CVBS 复合输出；模拟立体声、I²S、S/PDIF |
| **网络与外设** | 片内 10/100 Mb/s 以太网 MAC + EPHY、3 × USB 2.0 Host、3 × UART、3 × I²C、SPI、IR 红外、GPIO、SP805 看门狗 |
| **封装** | 14 × 14 mm TFBGA |

> 型号区分：GK6323V100C 与 GK6323V100B 在封装、GPU 配置及编码规格上存在差异，本仓库仅针对 **GK6323V100C**。

---

## 文档导航与相关仓库

| 文档 / 仓库 | 内容说明 |
| --- | --- |
| [已适配机型硬件总览（CM311-5S-ZG-INTRODUCTION.md）](CM311-5S-ZG-INTRODUCTION.md) | 已适配机型的板级规格、设备树节点树、保留内存布局与子系统支持现状 |
| [HiVXE 2.0 媒体文档（GK6323V100C 章节）](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c) | GK6323V100C 硬件编解码、图像硬解与后处理的完整支持/未支持清单及 FFmpeg 9.1 用法 |
| [Hi3798CV200 适配仓库](https://github.com/HiSilicon-Development/Hi3798Cv200) | 同内核树下海思 Hi3798CV200 的硬件与启动文档 |
| [编译教程（manifest）](https://github.com/HiSilicon-Development/manifest) | 源码同步清单与 [build 编译脚本](https://github.com/HiSilicon-Development/build) |

---

## SoC 硬件资源与地址映射参考

下表汇总 `gk6323v100c.dtsi` 中已确认的片上硬件物理基址与 GICv3 中断号（SPI）：

| 硬件模块 | 物理基址 | GICv3 SPI | 说明 |
| --- | --- | --- | --- |
| **GICv3** | GICD `0xf1000000`；GICR `0xf1040000` | — | 四核 Cortex-A55 中断控制器 |
| **SYSCTRL / PERICTRL / CRG** | `0xf8000000` / `0xf8a20000` / `0xf8a22000` | — | 系统控制、外设控制与时钟复位 |
| **OTP / PWM 调压 / 温度传感器** | `0xf8ab0000` / `0xf8a2301c` / `0xf8a23028` | — | 工艺校准、CPU/GPU 调压与片上测温 |
| **IR 红外 / 看门狗 / UART0** | `0xf8001000` / `0xf8a2c000` / `0xf8b00000` | 47 / — / 49 | IR、SP805 看门狗、PL011 调试串口 |
| **GPIO4 / GPIO5** | `0xf8b24000` / `0xf8004000` | 112 / 113 | PL061 GPIO 控制器 |
| **VDEC（VDH + Wrapper + SMMU）** | `0xf8c30000` / `0xf8c3a000` / `0xf8c3d000` | 137 / 149 | 独立视频硬解引擎与本地 SMMU |
| **JPGD / PNG / VENC / VPSS** | `0xf8c40000` / `0xf8c70000` / `0xf8c80000` / `0xf8cb0000` | 97 / 96 / 101 / 93 | 图像硬解、视频硬编与后处理 |
| **VDP / HDMI** | `0xf8cc0000` / `0xf8ce0000`（PHY `0xf8d30000`） | 90 / 88 | 显示控制器与 HDMI TX/PHY |
| **Mali-450 GPU** | `0xf9200000` | 94 | GP / PP0 / PP1 / MMU / PMU 共享中断 |
| **eMMC / SDIO** | `0xf9830000` / `0xf9c40000` | 35 / 86 | DesignWare MMC/SDIO 控制器 |
| **USB 2.0 PHY / OHCI / EHCI** | `0xf9865000` / `0xf9880000` / `0xf9890000` | — / 67 / 66 | USB 2.0 物理层与主控 |
| **百兆以太网（FEMAC）** | `0xf9c30000` | 72 | 片内 10/100 Mb/s MAC + EPHY |

---

## 免责声明与风险提示

本项目（含内核源码、硬件文档与驱动配置）仅供个人技术研究、学习与开源社区交流使用。刷机与底层内核调试存在变砖风险，下载、编译或使用本项目即代表您已阅读并同意自行承担全部操作与法律责任。

---

## 公开参考资料

- 国科微官方产品页：[GK6323V100C 中文产品页](http://www.gokemicro.com/zngd/info.aspx?itemid=304) · [GK6323V100C 英文产品页](http://www.goke.com/en/zngd/info.aspx?itemid=351) · [GK6323V100B 产品页（型号区分）](http://www.gokemicro.com/zngd/info.aspx?itemid=47)
- Arm 架构文档：[Cortex-A55 处理器](https://www.arm.com/products/silicon-ip-cpu/cortex-a/cortex-a55)
- 公开板级参考：[公开 GK6323V100C 设备树样本](https://github.com/WowYouCanReallyDance/cm311-5-gk6323-dtb/blob/ae5c4e6e8cde159c9f846a8b37553efa1a918c77/dtbdump_Goke.dts) · [Sumavision MediaBox Q7 规格表](https://cdn.prod.website-files.com/63364c5443334f68698c00e7/636218f5da06918057927c4e_MediaBox_Q7_Sumavision.pdf)
