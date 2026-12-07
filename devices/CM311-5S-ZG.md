# 中国移动 CM311-5S-ZG（GK6323V100C）

本文档记录基于国科微 **GK6323V100C** 的 **中国移动 CM311-5S-ZG** 在 **Linux 6.18.y** 上的板级硬件规格、保留内存布局、子系统支持现状、在线升级说明与设备树节点映射。

- 芯片基础规格与 SoC 物理地址表见 [README](../README.md)。
- 硬件视频编解码、图像硬解与 FFmpeg 9.1 用法见 [HiVXE 2.0 媒体文档（GK6323V100C 章节）](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c)。

---

## 板级硬件规格

| 项目 | CM311-5S-ZG 配置 |
| --- | --- |
| **机型标识** | `China Mobile CM311-5S-ZG`（`chinamobile,cm311-5s-zg`） |
| **设备树 / 内核配置** | `arch/arm64/boot/dts/goke/gk6323v100c-cm311-5s.dtb` / `cm311_5s_defconfig` |
| **SoC / CPU** | 国科微 GK6323V100C，4 × Arm Cortex-A55（400 / 600 / 800 / 1200 MHz DVFS） |
| **GPU** | Arm Mali-450（`lima` 开源驱动，200–675 MHz 六档 OPP） |
| **内存** | 2 GiB DDR（原厂固件向 Linux 暴露 1792 MiB：`0x00000000..0x6fffffff`） |
| **存储** | 板载 8-bit 不可移除 eMMC（`mmc0`） |
| **有线网络** | 10/100 Mb/s 以太网（`hisi_femac` + 片内 EPHY，MDIO 地址 2，`mii` 模式） |
| **无线接口** | 4-bit SDIO Wi-Fi 槽位（`mmc1`，`GPIO4_3` 低有效复位时序） |
| **USB 接口** | USB 2.0 Host（OHCI + EHCI） |
| **显示与音频** | HDMI 显示（`histb-vdp` + `histb-hdmi`）；HDMI 音频与 S/PDIF TX（`histb-aiao` + `CM311-5S-HDMI` `simple-audio-card`） |
| **人机与调试** | 红外接收（`ir-hix5hd2`）、绿/红双色状态灯（`GPIO5_4` 电源绿灯、`GPIO5_0` 状态红灯）、`UART0`（`ttyAMA0` 115200 8N1） |

---

## 保留内存与媒体 CMA 布局

`gk6323v100c-cm311-5s.dts` 在 1792 MiB 可见物理内存中配置了以下保留区域：

| 节点名 | 物理地址范围 | 容量与属性 | 用途 |
| --- | --- | --- | --- |
| `handoff@0` | `0x00000000..0x00000fff` | 4 KiB，`no-map` | 保留 U-Boot 发布的 BL31 参数指针页 |
| `bl31@8020000` | `0x08020000..0x0821ffff` | 2 MiB，`no-map` | 保留原厂 EL3 / BL31 驻留内存窗口 |
| `media-smmu@30000000` | `0x30000000..0x47ffffff` | 384 MiB，`reusable` 默认 CMA | 供 `gk-vdec`、`histb-vpss`、`histb-venc` 及 DRM/KMS 共享（支持 1080p Main10 与 4K 硬解，空闲时可供系统页缓存复用） |

---

## Linux 6.18.y 子系统适配现状

| 子系统 | 设备树节点 / 驱动模块 | 状态 | 说明 |
| --- | --- | :---: | --- |
| **CPU 与多核启动** | `cpu@0..3`、`psci`（SMC） | ✅ | 四核 Cortex-A55，400–1200 MHz DVFS（`cpufreq-dt`） |
| **OTP 校准与调压** | `efuse@f8ab0000`、`power-controller@f8a2301c` | ✅ | 读取片内 OTP 校准值（`hi3798mv310-otp`），PWM 调压器为 CPU/GPU 联合投票调压 |
| **温控与看门狗** | `thermal-sensor@f8a23028`、`watchdog@f8a2c000` | ✅ | `hisi_thermal`（95°C 触发 CPU/GPU 被动降频，120°C 临界保护关机）；`sp805-wdt` 看门狗 |
| **3D GPU** | `gpu@f9200000`（`lima.ko`） | ✅ | Mali-450，开源 `lima` DRM 驱动，200–675 MHz OPP |
| **显示与 HDMI** | `display-controller@f8cc0000`、`hdmi@f8ce0000` | ✅ | `histb-vdp` + `histb-hdmi` DRM/KMS 输出及 Framebuffer 控制台 |
| **HDMI 音频与 S/PDIF** | `audio-controller@f8cd0000`、`sound`（`CM311-5S-HDMI`） | ✅ | `snd-soc-hi3798cv200-aiao` + `simple-audio-card`（AIAO DAI 2 接入 HDMI，同时配置 S/PDIF TX） |
| **硬件视频解码** | `video-decoder@f8c30000`（`gk-vdec.ko`） | ✅ | 独立 VDH V5R7B5 / VFMW v6.2 驱动，支持 H.264、HEVC（8/10-bit）、VP9（8/10-bit）、MPEG-2、VP8、AVS/AVS+、AVS2（8/10-bit）；详情见 [HiVXE 文档](https://github.com/HiSilicon-Development/HiVXE-2.0#gk6323v100c) |
| **硬件视频编码** | `video-codec@f8c80000`（`histb-venc.ko`） | ✅ | V500 后端，支持 H.264 与 HEVC Main（8-bit `NV12M`/`NV21M`） |
| **图像硬解与后处理** | `jpeg-decoder@f8c40000`、`png-decoder@f8c70000`、`vpss@f8cb0000` | ✅ | `histb-jpgd`、`histb-png`、`histb-vpss`（基础线性缩放与偶数对齐裁剪） |
| **板载 eMMC** | `mmc@f9830000`（`dw_mmc-hi3798mv200`） | ✅ | 8-bit 不可移除 eMMC |
| **百兆以太网** | `ethernet@f9c30000`（`hisi_femac`） | ✅ | 10/100 Mb/s MAC + 片内 EPHY |
| **USB 2.0** | `phy@f9865000`、`ohci@f9880000`、`ehci@f9890000` | ✅ | `phy-hi3798mv310-usb2` + 通用 OHCI/EHCI，支持外接存储与外设 |
| **SDIO Wi-Fi 槽位** | `mmc@f9c40000`（`mmc-pwrseq-simple`，`GPIO4_3` 复位） | 🟨 | SDIO 总线与上电复位时序已就绪（含 `btmtksdio` 兼容补丁）；需按具体板载无线芯片配套驱动与固件 |
| **串口 / GPIO / LED / 红外** | `uart0`、`gpio4/5`、`leds`、`ir@f8001000` | ✅ | `ttyAMA0`（115200 8N1）、双色 GPIO LED、`ir-hix5hd2`（LIRC / NEC） |
| **CVBS 复合输出** | — | ❌ | 尚未在当前设备树中启用 |
| **系统休眠 / CPUIdle** | — | ❌ | 当前配置未启用 `CONFIG_SUSPEND` 与 `CONFIG_CPU_IDLE` |
| **NAND 闪存** | `gkfmc100` | ❌ | CM311-5S-ZG 使用 eMMC，未适配 NAND 机型 |

---

## 在线内核升级与分区保护说明

CM311-5S-ZG 使用紧凑 eMMC 分区布局并通过 `update-cm311-5s-<ver>-<date>.tar.gz` 实现原地在线更新：

- **写入范围**：仅更新 `mmcblk0p4` 偏移 `2 MiB` 处的 `DTB + kernel.uImage` 载荷与 `/lib/modules/<release>`。
- **保留分区**：不触碰 `mmcblk0p1`（原厂 Fastboot）、`mmcblk0p3`（`hwconfig` 本机参数）、`mmcblk0p4` 前 `2 MiB`（本机原厂 BL31）及分区末扇区记录。
- **推荐流程**：
  ```bash
  tar -xf update-cm311-5s-*.tar.gz
  cd update-cm311-5s-*
  sudo sh update.sh --check
  sudo sh update.sh --reboot
  ```

---

## 板级节点树

```text
/
|-- leds ----------------------------------> GPIO5_4 (green power), GPIO5_0 (red status)
|-- mmc-pwrseq ----------------------------> GPIO4_3 (SDIO Wi-Fi reset)
|-- sound ---------------------------------> CM311-5S-HDMI（aiao[2] <-> hdmi）
`-- soc
    |-- mmc@f9830000 ----------------------> /dev/mmcblk0（8-bit eMMC）
    |-- mmc@f9c40000 ----------------------> SDIO Wi-Fi 槽位（4-bit）
    |-- ethernet@f9c30000/ethernet-phy@2 --> eth0（10/100 Mb/s FEMAC + 片内 EPHY）
    |-- gpu@f9200000 ----------------------> Mali-450 /dev/dri/renderD128（lima）
    |-- display-controller@f8cc0000 -------> /dev/dri/cardN（histb-vdp）
    |-- audio-controller@f8cd0000 ---------> ALSA PCM / S/PDIF（histb-aiao）
    |-- hdmi@f8ce0000 ---------------------> cardN-HDMI-A-1（histb-hdmi）
    |-- video-decoder@f8c30000 ------------> gk-vdec /dev/videoN, /dev/mediaN
    |-- video-codec@f8c80000 --------------> histb-venc /dev/videoN
    |-- video-post-processing@f8cb0000 ----> histb-vpss /dev/videoN
    |-- jpeg-decoder@f8c40000 / png@f8c70000 -> histb-jpgd / histb-png /dev/videoN
    |-- serial@f8b00000 -------------------> /dev/ttyAMA0（115200 8N1 控制台）
    |-- ir@f8001000 -----------------------> /dev/lirc0
    |-- watchdog@f8a2c000 -----------------> /dev/watchdog0
    `-- usb@f9880000 / usb@f9890000 -------> USB 2.0 OHCI / EHCI Root Hubs
```
