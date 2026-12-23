# 国科微 GK6323V100C

国科微 **Goke GK6323V100C** 机顶盒芯片的开源 **64 位主线 Linux 6.18.y** 与 **Trusted Firmware-A (BL31)** 适配仓库，面向通用 Debian 13 ARM64 系统。

- **首次完整线刷包**：[firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest)
- **日常在线升级（APT 软件源）**：[repo](https://github.com/HiSilicon-Development/repo)（`linux-kernel-cm311-5s` 及对应头文件包）
- **编解码与媒体加速文档**：[HiVXE 2.0（GK6323V100C 章节）](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c)
- **源码同步与编译**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build)

快速跳转：[原厂内核与主线适配总表](#原厂内核与主线适配总表) · [显示与 HDR 能力](#显示与-hdr-能力) · [音视频与安全硬件](#音视频与安全硬件) · [已适配机型](#已适配机型) · [片上硬件地址参考](#片上硬件地址参考) · [已知硬件边界](#已知硬件边界)

---

## 芯片概览

GK6323V100C 是国科微面向 4K 超高清机顶盒推出的 64 位芯片，采用四核 Arm Cortex-A55（ARMv8.2-A）处理器与 Arm Mali-450 GPU，14 × 14 mm TFBGA 封装。

其显示、音频、视频编码、后处理与大部分外设沿用海思机顶盒体系，而视频硬件解码引擎（VDH V5R7B5 / VFMW v6.2）采用独立寄存器与本地 SMMU。本项目在统一 **Linux 6.18.y** 内核树中实现了独立的 `gk-vdec` 解码驱动，配合开源 **TF-A BL31** 与标准 DRM / V4L2 / ASoC / MMC / Crypto 驱动栈，完全脱离原厂闭源中间件。

> **型号区分**：GK6323V100C 与 GK6323V100B 在封装、GPU 与编码规格上不同，本仓库仅针对 **GK6323V100C**。

---

<a id="原厂内核与主线适配总表"></a>
## 一、原厂内核与主线 Linux 6.18.y 适配总表

### 1. 架构对比

| 对比维度 | 原厂安卓内核（Linux 4.4 / 4.9） | 本项目主线 Linux 6.18.y |
| --- | --- | --- |
| **系统与安全引导** | 32 位内核 + 闭源 `atf` 与私有库 | 64 位 AArch64 + 上游开源 **TF-A BL31**（PSCI 1.1 / GIC-600） |
| **用户态接口** | 闭源 MSP / UNF / OMX 中间件 | 纯标准 DRM/KMS、V4L2 Request/M2M、ALSA/ASoC、Crypto API、NVMEM |
| **内存与零拷贝** | 静态 MMZ 切分预留 | 标准可复用 CMA（空闲归还系统）+ DMA-BUF 零拷贝直通显示与编码 |
| **音视频工具链** | 绑定原厂定制播放器 | 配套开源 **FFmpeg 9.1**（`v4l2request` / `v4l2m2m` / `hivxescale` / `hivxedei`）与 **Kodi GBM** |

### 2. 全模块硬件适配总表

符号说明：`✅` 已完整适配 · `🟨` 部分支持或受主板/芯片边界限制 · `❌` 硬件不支持或暂未启用。

| 类别 | 硬件模块 / 功能 | 原厂内核方案 | Linux 6.18.y 主线驱动与适配现状 | 状态 |
| --- | --- | --- | --- | :---: |
| **核心与电源** | 四核 Cortex-A55 + GICv3 | 私有 SMP + 闭源调压 | `cpufreq-dt`（400–1400 MHz，解锁 **1.4 GHz OPP**）+ `hi3798mv310-regulator`（OTP 校准 + PWM 调压）+ 开源 TF-A BL31 | ✅ |
| | 3D GPU（Mali-450） | 闭源 `mali.ko` | 主线开源 `lima` DRM 驱动 + 200–675 MHz `devfreq` 与 HPM 调压 | ✅ |
| | 温控与看门狗 | 私有温控 / WDT | `hisi_thermal`（95°C 触发 CPU/GPU 降频，120°C 临界关机保护）、`sp805-wdt` 看门狗 | ✅ |
| | 系统深睡（STR） | 闭源安全挂起 | 当前定制开源 BL31 未实现 `SYSTEM_SUSPEND`，主线暂不启用深睡 | ❌ |
| **显示与 HDMI** | VDP 显示引擎 + HDMI 2.0 | 闭源 `hi_vou` / `hi_hdmi` | `histb-vdp` + `histb-hdmi-mv310` Atomic DRM/KMS：4 物理图层（`G0/G1/V0/V1`）、V0 动态 ZME（**Q9 缩放系数**）、4K60 10-bit YUV420、CEC 与 AON 中断 | ✅ |
| | 10-bit 直扫、HDR 与画质增强 | 闭源 `HIHDR_V` / PQ | 支持 `HT10` / `P010` 零拷贝直显、HDMI HDR10/HLG 透传、6 档 `HIHDR_V` 色调映射、`GHDR` 图形叠加、硬件锐化 / ACC / ACM 画质调节 | ✅ |
| **视频与图像** | 视频硬解（VDH V5R7B5） | 闭源 VFMW v6.2 | `gk-vdec` 独立驱动（硬件表内置，无需外部固件）：4K60 HEVC 8/10-bit、4K AVS2 8/10-bit、VP9 8/10-bit、4K30 H.264、MPEG-2、VP8、AVS/AVS+；详情见 [HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c) | ✅ |
| | 视频硬编（VEDU V500） | 闭源 `hi_venc` | `histb-venc` V4L2 M2M：1080p H.264 与 HEVC Main 8-bit（CBR/VBR/FixQP、按行多 Slice、HEVC VUI SAR、BT.2020/ST.2084/HLG VUI） | ✅ |
| | 视频后处理（VPSS） | 闭源 `hi_vpss` | `histb-vpss`：4K/10-bit（`NV15`/`P010`/`CTS10`）、两遍硬件降噪（TNR / SNR / 去块 DB）、**MCDI 运动补偿去隔行**（`hivxedei=mcdi=1`）与偶数对齐裁剪 | ✅ |
| | JPEG / PNG 与 2D 加速 | 闭源 `hi_jpgd` / `hi_png` / `hi_tde` | `histb-jpgd`（Baseline 硬解）、`histb-png`（8-bit 硬解）、`histb-tde`（TDE V3 V4L2 M2M 2D 拷贝与裁剪） | ✅ |
| **音频** | AIAO + Tianlai V730 + HDMI + S/PDIF | 闭源 `hi_aiao` | `hi3798cv200-aiao` + `tianlai` + HDMI + S/PDIF：三路**并发播放**、硬件数字音量、HDMI 多声道 LPCM（5.1/7.1）及 IEC 61937 / HBR 768 kHz 透传 | ✅ |
| **存储与网络** | eMMC / SDIO | 原厂旧驱动 | `dw_mmc-hi3798mv200`：eMMC **200 MHz HS200 / DDR52**、SDIO Wi-Fi 50 MHz 高速 | ✅ |
| | 百兆以太网与 USB 2.0 | 原厂旧驱动 | `hisi_femac`（片内 EPHY，异步 PHY 初始化）、3 × USB 2.0 Host（OHCI + EHCI） | ✅ |
| **加解密与外设** | SPACC（SYMC_V200 + HASH_V200） | 闭源 `hi_cipher` | `histb-spacc`（标准 Linux Crypto API）：AES / DES / 3DES / SM4 与 SHA-1/224/256/384/512 / SM3 硬件加速 | ✅ |
| | TRNG / OTPv200 / Demux | 闭源驱动 | `histb-rng`（`/dev/hwrng`）、`hi3798mv310-otp`（只读校准）、`histb-dmx`（RAM 口 DMA 注入与多算法硬件解扰） | ✅ |
| | I2C / GPIO / 红外 / LED | 原厂旧驱动 | `i2c-hix5hd2`（I2C0..2）、GPIO0..8、`ir-hix5hd2` 红外、双色 GPIO LED、`UART0` 调试串口 | ✅ |
| **未启用或受限项** | 非安全 RSA/SM2、NAND、CVBS | — | 非安全侧无公开 RSA/SM2 接口；当前适配机型为 eMMC 与 HDMI，未启用 NAND 与 CVBS | ❌ |

---

<a id="显示与-hdr-能力"></a>
## 二、显示与 HDR 能力说明

`histb-vdp` + `histb-hdmi-mv310` 提供标准 Atomic DRM/KMS 输出（`/dev/dri/cardN`）：

- **4 物理图层与 Q9 动态缩放**：支持 `G0` / `G1` 图形层与 `V0` / `V1` 视频层。GK6323V100C 的 V0 ZME1 缩放器硬件系数为 **Q9 精度**（区别于 MV310 的 Q6），驱动按 SoC 自动匹配，确保 1080p→4K 等跨分辨率缩放清晰无条纹。
- **4K60 10-bit 零拷贝直显**：`gk-vdec` 解码的 10-bit `HT10` / `P010` 可直接送显 V0，HDMI 支持 4K60 10-bit YUV420 输出。
- **HDR 直通与硬件色调映射**：
  - **接 HDR 电视**：通过 `HDMI_INFOFRAME_TYPE_DRM` 透传 HDR10 / HLG 元数据，图形层由 **GHDR** 自动完成 HDR 混合。
  - **接 SDR 显示器**：通过 **HIHDR_V** 完成 `HDR10→SDR`、`HLG→SDR` 及 `HDR10↔HLG` 共 6 档硬件映射。
- **画质增强（VDP PQ）**：开放硬件锐化（Sharpen）、自适应对比度（ACC）与色彩管理（ACM）。

---

<a id="音视频与安全硬件"></a>
## 三、音视频与安全硬件要点

- **独立 10-bit 硬解与媒体加速**：`gk-vdec` 同时支持 **VP9 10-bit（Profile 2）**、**HEVC 10-bit** 与 **AVS2 10-bit**，配合 `histb-vpss`（TNR/SNR/DB + MCDI 去隔行）、`histb-venc`（H.264/HEVC）、`histb-tde`（2D 拷贝裁剪）与统一 [FFmpeg 9.1](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1)，详表见 [HiVXE 2.0（GK6323V100C 章节）](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c)。
- **硬件加解密与解扰**：`histb-spacc` 提供 AES/DES/3DES/SM4 与 SHA/SM3 硬件加速；`histb-dmx` 开放内存 RAM 口注入，支持 CSA2/CSA3、AES（含 CTR/IPTV/CISSA）、DES/TDES、SM4 多算法硬件解扰。

---

<a id="已适配机型"></a>
## 四、已适配机型

| 机型 | 内存 / 存储 | 刷机与升级方式 | 机型文档 |
| --- | --- | --- | --- |
| **中国移动 CM311-5S-ZG** | 2 GB DDR（可用 1792 MiB）+ 8 GB eMMC | HiTool 线刷 / APT 在线升级 | **[CM311-5S-ZG 机型与硬件文档](devices/CM311-5S-ZG.md)** |

---

<a id="片上硬件地址参考"></a>
## 五、片上硬件地址与中断参考

下表汇总 `arch/arm64/boot/dts/goke/gk6323v100c.dtsi` 中的主要硬件基址与 GICv3 SPI 中断号：

| 硬件模块 | 物理基址 | GICv3 SPI | 说明 |
| --- | --- | --- | --- |
| **GICv3** | GICD `0xf1000000`；GICR `0xf1040000` | — | 四核 Cortex-A55 中断控制器 |
| **系统控制 / 时钟复位** | `0xf8000000` / `0xf8a20000` / `0xf8a22000` | — | SYSCTRL、PERICTRL、CRG |
| **OTP / 调压 / 温控** | `0xf8ab0000` / `0xf8a2301c` / `0xf8a23028` | — | 工艺校准、PWM 联合调压、片上测温 |
| **红外 / 看门狗 / 串口 0** | `0xf8001000` / `0xf8a2c000` / `0xf8b00000` | 47 / — / 49 | IR、SP805、PL011 调试串口 |
| **SPACC / TRNG** | `0xf9a00000` / `0xf8ab4000` | 126 / — | 硬件对称加解密与真随机数 |
| **VDEC（VDH + Wrapper + SMMU）** | `0xf8c30000` / `0xf8c3a000` / `0xf8c3d000` | 137 / 149 | 独立视频硬解引擎与本地 SMMU |
| **JPGD / PNG / TDE / VENC / VPSS** | `0xf8c40000` / `0xf8c70000` / `0xf8c10000` / `0xf8c80000` / `0xf8cb0000` | 97 / 96 / 91 / 101 / 93 | 图像硬解、2D 加速、视频硬编与后处理 |
| **VDP / AIAO / HDMI** | `0xf8cc0000` / `0xf8cd0000` / `0xf8ce0000`（PHY `0xf8d30000`） | 90 / 84 / 88 | 显示、音频与 HDMI 控制器 |
| **Mali-450 GPU** | `0xf9200000` | 94 | GP / PP / MMU / PMU 共享中断 |
| **eMMC / SDIO** | `0xf9830000` / `0xf9c40000` | 35 / 86 | DesignWare MMC/SDIO |
| **USB 2.0 / 百兆以太网** | `0xf9880000` / `0xf9890000` / `0xf9c30000` | 67 / 66 / 72 | OHCI、EHCI 与片内 FEMAC |

---

<a id="已知硬件边界"></a>
## 六、已知硬件边界

- **无 RealVideo / AV1 / H.266 / JPEG 硬编硬件**：对应格式仅支持软件处理。
- **VENC V500 编码边界**：支持按行多 Slice 与 HEVC VUI SAR；硬件不支持按字节限长分片、ROI QP-map 及循环行帧内刷新。
- **CUVA HDR Vivid**：底层显示与色调映射通路同源 `HIHDR_V`，动态元数据算法属闭源用户态协议，内核仅开放底层硬件通路。
- **暂不支持系统深睡（STR）与非安全 RSA/SM2**：定制开源 BL31 未实现挂起恢复，非安全侧无公开 RSA/SM2 接口。

---

## 刷机、升级与编译

- **首次刷机**：前往 [firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest) 下载 `CM311-5S-ZG` 完整 HiTool 线刷包。
- **已有系统升级**：前往 [repo](https://github.com/HiSilicon-Development/repo) 接入官方 APT 软件源后执行 `sudo apt update && sudo apt upgrade`。
- **源码编译**：通过 [manifest](https://github.com/HiSilicon-Development/manifest) 同步源码后，在工作区根目录执行：
  ```bash
  ./build.sh --target kernel --boards cm311-5s
  ```

---

## 相关仓库

- **内核与底层**：[linux-6.18.y](https://github.com/HiSilicon-Development/linux-6.18.y) · [trusted-firmware-a](https://github.com/HiSilicon-Development/trusted-firmware-a) · [FFmpeg（9.1 分支）](https://github.com/HiSilicon-Development/FFmpeg/tree/9.1)
- **构建与发布**：[manifest](https://github.com/HiSilicon-Development/manifest) · [build](https://github.com/HiSilicon-Development/build) · [firmware](https://github.com/HiSilicon-Development/firmware) · [repo](https://github.com/HiSilicon-Development/repo)
- **媒体文档**：[HiVXE 2.0](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c)
- **其他 SoC 文档**：[Hi3798CV200](https://github.com/HiSilicon-Development/Hi3798Cv200) · [Hi3798MV310](https://github.com/HiSilicon-Development/Hi3798Mv310) · [MSO9385](https://github.com/HiSilicon-Development/MSO9385)

---

## 免责声明

本项目仅供个人技术研究、学习与开源交流使用。底层刷机存在变砖风险，操作前请务必备份原厂 `fastboot` 与 `hwconfig` 分区；使用本项目即代表您自行承担全部操作与法律责任。

---

## 公开参考资料

- 国科微产品页：[GK6323V100C 中文产品页](http://www.gokemicro.com/zngd/info.aspx?itemid=304) · [GK6323V100C 英文产品页](http://www.goke.com/en/zngd/info.aspx?itemid=351) · [GK6323V100B 产品页](http://www.gokemicro.com/zngd/info.aspx?itemid=47)
- Arm 文档：[Cortex-A55 处理器](https://www.arm.com/products/silicon-ip-cpu/cortex-a/cortex-a55)
