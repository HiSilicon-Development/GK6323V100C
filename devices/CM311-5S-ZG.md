# 中国移动 CM311-5S-ZG（GK6323V100C）机型硬件与刷机文档

本文档记录 **中国移动 CM311-5S-ZG**（国科微 GK6323V100C）的主板硬件参数、内存与分区布局、驱动支持现状、HiTool 线刷与在线升级说明。

返回芯片总览：[GK6323V100C README](../README.md) · 编解码说明：[HiVXE 2.0（GK6323V100C 章节）](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c)

---

## 1. 盒子硬件参数

| 项目 | CM311-5S-ZG 硬件配置 |
| --- | --- |
| **设备树 / 内核配置** | `gk6323v100c-cm311-5s.dtb` / `cm311_5s_defconfig` |
| **处理器** | 国科微 GK6323V100C，四核 Arm Cortex-A55（400–1400 MHz DVFS） |
| **3D GPU** | Arm Mali-450（主线 `lima` 开源驱动，200–675 MHz 六档调频） |
| **内存** | 2 GB DDR（原厂安全引导向 Linux 开放 1792 MiB：`0x00000000..0x6fffffff`） |
| **内置存储** | 8 GB 8-bit 不可移除 eMMC（200 MHz HS200 / DDR52） |
| **有线网络** | 10/100 Mb/s 以太网（`hisi_femac` + 片内 EPHY，MDIO 地址 2） |
| **无线接口** | 4-bit SDIO 50 MHz 高速 Wi-Fi 槽位（`GPIO4_3` 复位；按批次焊接无线模块） |
| **USB 接口** | 2 × 外置 USB 2.0 Host（片内 OHCI + EHCI） |
| **显示输出** | HDMI 2.0（最高 4K60 10-bit HDR10/HLG，4 物理图层 + Q9 缩放 + 画质增强） |
| **音频输出** | HDMI 音频（含多声道 LPCM / IEC 61937 / HBR 透传）+ 模拟立体声（Tianlai V730）+ S/PDIF TX，支持并发输出与硬件数字音量 |
| **指示灯与 IR** | 前面板绿灯（`GPIO5_4` 电源）、红灯（`GPIO5_0` 状态）、红外接收（LIRC / NEC） |
| **调试串口** | `UART0`（`/dev/ttyAMA0`，115200 8N1） |

---

## 2. 内存与 eMMC 分区布局

### 保留内存（总可见内存 1792 MiB）

| 区域 | 物理地址范围 | 容量与属性 | 用途 |
| --- | --- | --- | --- |
| `handoff@0` | `0x00000000..0x00000fff` | 4 KiB（独占） | 启动参数传递页 |
| `bl31@8020000` | `0x08020000..0x0821ffff` | 2 MiB（独占） | 开源 TF-A BL31 驻留内存 |
| `media-smmu@30000000` | `0x30000000..0x47ffffff` | 384 MiB（可复用默认 CMA） | 供 `gk-vdec`、`histb-vpss`、`histb-venc`、`histb-tde` 与 DRM 显示共享（空闲时归还系统） |

### 统一 5 分区 eMMC 布局

| 分区 | 名称 | 起始偏移 | 容量 | 说明 |
| --- | --- | ---: | ---: | --- |
| `mmcblk0p1` | `fastboot` | `0 MiB` | `1 MiB` | 原厂一级引导 |
| `mmcblk0p2` | `bootargs` | `1 MiB` | `1 MiB` | U-Boot 启动环境变量 |
| `mmcblk0p3` | `hwconfig` | `2 MiB` | `1 MiB` | 本机 MAC / 序列号等身份参数（**刷机时请勿覆盖**） |
| `mmcblk0p4` | `kernel` | `3 MiB` | `16 MiB` | 64 位 Linux 内核 + DTB + 开源 TF-A BL31 单体启动镜像 |
| `mmcblk0p5` | `rootfs` | `19 MiB` | 剩余全部 | Debian 13 ARM64 根文件系统（卷标 `CM311_ROOTFS`，首次开机自动扩容） |

---

## 3. 子系统适配状态一览

| 子系统 | 内核驱动 | 状态 | 说明 |
| --- | --- | :---: | --- |
| **CPU / 调压 / 温控** | `cpufreq-dt`、`hi3798mv310-regulator`、`hisi_thermal` | ✅ | 四核 Cortex-A55 400–1400 MHz DVFS，OTP 校准 + PWM 调压，95°C 降频 / 120°C 关机保护 |
| **3D GPU** | `lima` | ✅ | Mali-450，200–675 MHz 六档调频 |
| **HDMI 显示与 HDR** | `histb-vdp`、`histb-hdmi-mv310` | ✅ | 4K60 10-bit YUV420、`HT10`/`P010` 零拷贝、6 档 `HIHDR_V`、GHDR 图形叠加、锐化/ACC/ACM 画质调节 |
| **音频（HDMI / 模拟 / 光纤）** | `hi3798cv200-aiao`、`hi3798cv200-tianlai` | ✅ | 三路并发输出、硬件数字音量、HDMI 多声道与 HBR 透传 |
| **视频硬解 / 硬编 / 后处理 / 2D** | `gk-vdec`、`histb-venc`、`histb-vpss`、`histb-jpgd`、`histb-png`、`histb-tde` | ✅ | 4K60 HEVC/AVS2/VP9 10-bit 硬解、1080p H.264/HEVC 硬编、VPSS 4K/10-bit/TNR/SNR/DB/MCDI、TDE 2D 拷贝裁剪；无需外部视频固件 |
| **加解密 / 随机数 / 解复用** | `histb-spacc`、`histb-rng`、`histb-dmx` | ✅ | SPACC 对称/哈希加速、硬件真随机数 `/dev/hwrng`、Demux RAM 注入与多算法解扰 |
| **eMMC / 百兆网卡 / USB / 红外 / GPIO** | `dw_mmc-hi3798mv200`、`hisi_femac`、`ohci/ehci`、`ir-hix5hd2` | ✅ | eMMC 200 MHz HS200、百兆有线、USB 2.0、I2C0..2、GPIO0..8、双色 LED、SP805 看门狗 |
| **SDIO Wi-Fi 槽位** | `dw_mmc-hi3798mv200`（`mmc1`） | 🟨 | 50 MHz 高速总线与 `GPIO4_3` 上电复位已就绪；不同代工批次无线芯片不同，需按实板芯片安装对应固件/驱动 |
| **CVBS 复合输出 / 系统深睡** | — | ❌ | 聚焦 HDMI 数字输出；当前定制 BL31 不支持挂起深睡 |

---

## 4. 刷机与日常升级

### HiTool 首次完整线刷
1. 前往 [firmware Releases](https://github.com/HiSilicon-Development/firmware/releases/latest) 下载 `CM311-5S-ZG` 完整线刷包并解压。
2. 线刷前建议使用包内 `cm311-5s-idgen.exe` 生成或提前备份本机 `hwconfig.img`。
3. 在 HiTool 中选择 `eMMC` 烧录：
   - **必须关闭**“自动更新 bootargs 中分区表信息”。
   - 已有 `hwconfig` 时导入 `full.xml`（保留原机 MAC/SN）；需写入自建身份时使用 `first-flash-with-hwconfig.xml`。
4. 烧录完成后重启，首次开机自动扩容根分区、继承网卡 MAC 并生成 SSH 主机密钥。

### 已有系统在线升级
接入 [repo](https://github.com/HiSilicon-Development/repo) 官方 APT 软件源后直接升级：

```bash
sudo apt update && sudo apt upgrade
```

---

## 5. 板级硬件连接拓扑

```text
CM311-5S-ZG（GK6323V100C）
├── 显示与音频
│   ├── HDMI 2.0（4K60 10-bit HDR）<── histb-vdp + histb-hdmi-mv310
│   ├── HDMI 音频 / S/PDIF TX      <── aiao[2] + spdif-tx
│   └── 模拟音频（AV 孔）          <── aiao[0] + Tianlai V730 DAC
├── 媒体与图形
│   ├── Mali-450 GPU               ──> /dev/dri/renderD128（lima）
│   ├── gk-vdec / histb-venc       ──> 视频硬解与硬编（V4L2）
│   └── histb-vpss / jpgd / png / tde ──> 去隔行、缩放、图像硬解与 2D 加速
├── 存储与通信
│   ├── eMMC（8-bit HS200）        ──> /dev/mmcblk0
│   ├── SDIO 槽位（4-bit 50 MHz）  ──> mmc1（GPIO4_3 复位）
│   ├── 百兆网口（片内 EPHY）      ──> eth0
│   └── USB 2.0 Host               ──> OHCI / EHCI
└── 控制与调试
    ├── 调试串口 UART0             ──> /dev/ttyAMA0（115200 8N1）
    ├── 红外接收                   ──> /dev/lirc0
    └── 电源绿灯 / 状态红灯        ──> GPIO5_4 / GPIO5_0
```
