# BodyT — 实时人体骨架与动态背景轮廓感知工作站

**Real-Time Human Skeleton, 3D Motion Capture & Dynamic Background Matting Workstation (Windows x64)**

> **开箱即用 · 零外部运行依赖**：无需安装 CUDA、TensorRT、Python 或系统级 SDK，解压即可在 NVIDIA 独显、Intel / AMD 核显与纯 CPU 环境下自动加速运行。
>
> **Out-of-the-Box · Zero External Dependencies**: No CUDA, TensorRT, Python, or system SDK installation required. Extract and run with automatic acceleration across NVIDIA RTX, Intel / AMD iGPU/dGPU, and pure CPU.

---

## 下载 / Download

请前往 [**Releases**](https://github.com/RayInst/BodyT/releases/latest) 页面下载最新版 Windows 64 位绿色便携包（`BodyT_Portable_v0.1.0_win64.zip`）。解压后直接双击 `BodyT.exe` 即可运行，软件内置完整中英双语使用手册（点击顶部 **帮助 / Help** 查看）。

Download the latest Windows 64-bit portable archive (`BodyT_Portable_v0.1.0_win64.zip`) from [**Releases**](https://github.com/RayInst/BodyT/releases/latest). Extract and run `BodyT.exe` directly — the full bilingual manual is built into the app (click **Help** in the top menu).

---

## 核心特性 / Key Features

### 中文说明
- **全硬件自适应零依赖加速**
  - 自动选择最优推理后端：NVIDIA RTX 独显直通 TensorRT-RTX 硬加速（内置引擎持久化缓存，二次启动秒级就绪），全厂商 Intel / AMD / NVIDIA 核显与独显支持 DirectML，无独显工控机亦可切至纯 CPU 多线程模式稳定运行。
- **多源视频采集与精准光学控制**
  - **UVC 相机（普通 / 星光级 RGB / 850nm 红外）**：原生低延迟采集、物理 USB 端口持久绑定与断线自动热重连；支持自动曝光与防暗场降帧解耦控制、硬件增益调节及高刷单色流极速直通。
  - **Orbbec 深度相机（专业版）**：内置驱动动态加载，支持 RGB 与深度传感器独立曝光/增益、红外结构光与 4 级硬件深度滤波，以及基于内置 IMU 的自动水平校正。
  - **本地视频源**：零依赖原生硬解 MP4 / MOV / AVI / MKV / WMV，支持循环播放、0.25×~2.0× 倍速与暂停定格，直接驱动全链路实时追踪与协议输出。
- **全身骨架、3D 精捕、双手手势与动态人像抠像**
  - 支持单人 / 多人实时全身骨骼追踪（25 点 / 17 点 / 133 点全身+精细双手与 52 通道面部捕捉），提供独立开关避免多余算力消耗。
  - 明确区分空间精度：**深度相机模式输出真实米制 3D 坐标**；**单目 UVC 相机模式输出交互级相对 3D 与估算空间位置**，支持一键单目 T-Pose 水平与地面高度校准、实时锁脚防滑步。
  - **动态背景实时轮廓抠像**：无需绿幕与静帧背景采集，提供「标准高速」与「高精度异步人像隔离」双档位，高精度模式在独立后台线程运行，不阻塞骨骼与协议主帧率。
  - **多人持久身份防串号**：跨遮挡与进出场自动记忆演员体型骨长与外观特征，支持手动标号与持久化保存。
  - **手势与 3D 空间事件**：支持握拳、张开手、合掌、拍手、剑指等手势识别，以及自定义 3D 电子围栏触发事件。
- **专业零拷贝画面共享与多协议生态对接**
  - **Spout2 独立无头 DX11 共享**：最小化托盘不断流，支持 Raw、Alpha Mask、RGBA 抠像、多人 BodyIndex 与深度伪彩纹理共享，直连 TouchDesigner / Resolume / Unreal Engine / Unity。
  - **多目标并行网络推流（最多 8 路）**：原生支持统一 OSC、WebSocket（JSON）、VMC（VR / Vtuber）、Unreal Live Link、Rokoko Studio Live、PosiStageNet v2（grandMA3 / Disguise 舞台灯光）以及人形机器人关节重定向协议，并支持动作录制与 BVH / JSON / CSV 导出。

### English Overview
- **Zero-Dependency Adaptive Acceleration**
  - Automatically selects the fastest runtime: native TensorRT-RTX acceleration on NVIDIA RTX GPUs (with persistent engine caching for sub-second warm launches), DirectML across Intel / AMD / NVIDIA GPUs, and multi-threaded CPU fallback — zero external driver packs or Python environments required.
- **Multi-Source Capture & Hardware Optical Controls**
  - **UVC Cameras (Standard / Starlight RGB / 850nm IR)**: Native low-latency Media Foundation capture, persistent physical USB port binding, automatic USB hot-reconnect, decoupled Auto Exposure + Low-Light FPS Lock, hardware gain control, and fast-path monochrome YUYV decoding.
  - **Orbbec Depth Cameras (Pro)**: Bundled dynamic SDK loader, independent RGB & Depth exposure/gain, IR laser & 4-stage depth filtering, and built-in IMU auto-leveling.
  - **Local Video Input**: Native hardware decoding for MP4 / MOV / AVI / MKV / WMV with loop, 0.25×–2.0× playback speed, and frame pause feeding the entire live tracking and output pipeline.
- **Whole-Body Skeleton, 3D Mocap, Hands & Dynamic Background Matting**
  - Real-time single- and multi-person tracking (25-pt / 17-pt / 133-pt whole-body + detailed hands + 52-channel face blendshapes) with independent toggles for skeleton and contour pipelines.
  - Clear 3D precision scope: **Depth camera mode delivers true metric 3D coordinates**; **Monocular UVC mode delivers interactive relative 3D & estimated spatial position** with one-click T-Pose horizon/floor calibration and real-time foot locking.
  - **Green-Screen-Free Dynamic Matting**: Switch between Standard high-speed matting and Precision async portrait isolation (runs on a dedicated parallel worker thread so skeleton & protocol streaming stay at full speed).
  - **Persistent Multi-Actor ID Memory, Gestures & 3D Zones**: Retains actor identities across occlusions and re-entries; detects Fist, Open Palm, Namaste, Clap, and Sword Finger gestures plus custom 3D spatial zone events.
- **Headless Spout2 & Multi-Protocol Integration**
  - **Independent Headless DX11 Spout2**: Continues streaming cleanly even when minimized, outputting Raw, Alpha Mask, RGBA Cutout, BodyIndex, and Depth textures to TouchDesigner, Resolume, Unreal Engine, and Unity.
  - **Up to 8 Parallel Network Outputs**: Unified OSC, WebSocket (JSON), VMC, Unreal Live Link, Rokoko Studio Live, PosiStageNet v2 (grandMA3 / Disguise), and Humanoid Robot Retargeting, plus offline recording & BVH / JSON / CSV export.

---

## 授权与版本说明 / Editions & Licensing

- **免费试用版（Free Trial · 30 分钟仅预览）**：启动即体验全部软件内感知与 3D 视口预览，不含 Spout2 共享、网络推流与录制导出；到期后暂停采集，重启可继续预览。
- **标准版（Standard）**：无时长限制 7×24 运行，支持 UVC/星光/红外相机与本地视频、133 点全身+双手、动态背景抠像、基础 Spout2（Raw / Mask / RGBA）及单目标 OSC / WebSocket 输出。
- **专业版（Pro）**：包含标准版全部功能，并解锁 Orbbec 深度相机、3D 全身精捕与 52 通道面捕、持久身份记忆、Spout2 多人索引与深度图、VMC / LiveLink / Rokoko / PSN v2 / 机器人重定向及 8 路并行推流、3D 电子围栏与手势事件、录制与全格式导出。
- **激活方式**：在软件右上角状态栏输入 `BDT-` 商业授权码在线激活，或导出机器码导入离线 `license.dat` 完成无网激活。授权获取与技术支持请访问 [r1gy.com](https://r1gy.com)。

---

## 系统要求 / System Requirements

- **操作系统 / OS**: Windows 10 / Windows 11 (64-bit)
- **图形接口 / GPU**: DirectX 11 / 12 兼容显卡（推荐 NVIDIA RTX 系列独显，或支持 DirectML 的 Intel / AMD 核显与独显；无独显亦可 CPU 运行）
- **内存 / RAM**: 建议 8 GB 及以上（高精度轮廓模式建议 16 GB）

---

> 本仓库仅用于发布 BodyT 可执行发行版与中英双语说明文档，不包含源代码。
> This repository hosts official BodyT binary releases and bilingual documentation only; source code is not included.
