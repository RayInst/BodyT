# BodyT — 实时人体骨架、3D 动捕与动态背景轮廓感知工作站

**Real-Time Human Skeleton, 3D Motion Capture & Dynamic Background Matting Workstation (Windows x64)**

> **开箱即用 · 零外部运行依赖**：无需安装 CUDA、TensorRT、Python 或系统级 SDK，解压即可在 NVIDIA 独显、Intel / AMD 核显与纯 CPU 环境下自动加速运行。
>
> **Out-of-the-Box · Zero External Dependencies**: No CUDA, TensorRT, Python, or system SDK installation required. Extract and run with automatic acceleration across NVIDIA RTX, Intel / AMD iGPU/dGPU, and pure CPU.

---

## 下载与安装 / Download & Quick Start

请前往 [**Releases**](https://github.com/RayInst/BodyT/releases/latest) 页面下载最新版 Windows 64 位分发包（自 `v0.2.0` 起采用**主程序与模型包分离分发**）：

1. **首次安装 / 从 v0.1.0 升级**：同时下载主程序包（`BodyT_App_v0.2.1_win64.zip`）与商用核心模型包（`BodyT_Models_v0.2.0.zip`），将模型包内的 `models/` 目录解压至 `BodyT.exe` 同级目录，直接双击 `BodyT.exe` 运行；
2. **从 v0.2.0 升级 / 后续版本更新**：仅需下载轻量主程序包（`BodyT_App_v0.2.1_win64.zip`）覆盖原程序目录（保留原有 `models/` 目录）即可，无需重复下载模型包；
3. **内置帮助**：完整中英双语参数手册、模型状态自检与下游软件接入步骤均内聚在软件内（点击顶部 **帮助 / Help** 查看）。

Download the latest Windows 64-bit release from [**Releases**](https://github.com/RayInst/BodyT/releases/latest) (decoupled **App + Models** archives since `v0.2.0`):

1. **First-time install / upgrading from v0.1.0**: Download both `BodyT_App_v0.2.1_win64.zip` and `BodyT_Models_v0.2.0.zip`, extract the `models/` folder next to `BodyT.exe`, and launch `BodyT.exe`.
2. **Upgrading from v0.2.0 / future updates**: Download only the lightweight `BodyT_App_v0.2.1_win64.zip` and overwrite your existing folder (keep your `models/` folder) — no need to re-download the model pack.
3. **Built-in Manual**: Full bilingual documentation, model readiness checks, and downstream integration guides are built into the app (click **Help** in the top menu).

---

## 核心特性 / Key Features

### 中文说明
- **全硬件自适应零依赖加速**
  - 自动选择最优推理后端：NVIDIA RTX 独显直通 TensorRT-RTX 硬加速（内置引擎持久化缓存，二次启动秒级就绪），全厂商 Intel / AMD / NVIDIA 核显与独显支持 DirectML，无独显工控机亦可切至纯 CPU 多线程模式稳定运行。
- **多源视频采集、统一光学标定、原生 720P 录制与双帧率深度模式**
  - **Orbbec 深度相机（专业版）**：免配置动态加载，自动读取设备出厂内参与镜头畸变标定参数，支持按硬件能力自动切换**常规 30FPS（原生 1280×720 高密深度）**与**高速 60FPS** 模式；支持 RGB/深度独立曝光增益、红外结构光、多级深度滤波、内置 IMU 自动水平校准与断流自动热重连。
  - **UVC 相机（普通 / 星光级 RGB / 850nm 红外）**：原生低延迟采集、物理 USB 端口持久绑定、自动曝光与防暗场降帧解耦控制、统一长边视场角（FOV）预设与广角边缘透视矫正裁切及断线自动热重连。
  - **本地视频源 & 实时原视频录制**：零依赖原生硬解 MP4 / MOV / AVI / MKV / WMV，帧级同步渲染；支持实时相机异步录制 `.mp4` 原视频（深度相机同步无损保存 16-bit 毫米级 `.btdepth` 伴随深度）。
- **实时 3D 全身精捕、双手手势、体型拟合与动态人像抠像**
  - 支持单人 / 多人实时全身骨骼追踪（25 点 / 17 点 / 高清 133 点全身 + 专项 256×256 精细双手与 52 通道面部捕捉），提供独立开关按需分配算力。
  - 明确区分空间精度：**深度相机模式输出真实物理米制 3D 坐标**；**单目 UVC 相机模式输出交互级相对 3D 与估算空间位置**，支持一键单目 T-Pose 水平与地面校准、透视运动学 3D-2D 上肢精准对齐、52 骨骼锁骨自然抬升联动（与胸腔/头部解耦防抖）、双臂交叉防穿模深度锁定、实时前向运动预测补偿（默认 20 ms）、实时锁脚防滑步、真实光学比例 2D/3D 白模体型拟合与可调 3D 空间地板。
  - **动态背景实时轮廓抠像**：无需绿幕与静帧空场背景，提供「标准高速」与「高精度异步人像隔离」双档位，高精度模式在独立后台线程并行运行，不拖慢骨骼与协议输出帧率。
  - **多人持久身份记忆、手势与 3D 围栏**：跨遮挡与进出场自动记忆演员体型骨长与多模板外观特征；支持握拳、张开手、合掌、拍手、剑指、举手等手势及自定义 3D 电子围栏触发事件。
- **独立离线精捕、同步视频回放与全生态协议输出**
  - **离线精捕与同步回放（专业版）**：独立离线精捕模块支持接入外部高精度离线重建引擎对整段视频逐帧精修（存在 `.btdepth` 伴随深度时自动注入真实米制深度），时间轴回放支持同步播放原视频并一键导出 BVH / Blender 脚本 / CSV / JSON / OpenSim TRC。
  - **Spout2 独立无头 DX11 共享**：窗口最小化仍不断流，输出 Raw、Alpha Mask、RGBA 抠像、多人 BodyIndex 与深度伪彩纹理，直连 TouchDesigner / Resolume / Unreal Engine / Unity。
  - **多目标并行网络推流（最多 8 路）**：原生支持统一 OSC、WebSocket（JSON）、VMC 2.0、Unreal Live Link、Rokoko Studio Live、PosiStageNet v2（grandMA3 / Disguise）及人形机器人关节重定向协议。

### English Overview
- **Zero-Dependency Adaptive Acceleration**
  - Automatically selects the fastest runtime: native TensorRT-RTX acceleration on NVIDIA RTX GPUs (with persistent engine caching for rapid restarts), DirectML across Intel / AMD / NVIDIA GPUs, and multi-threaded CPU fallback — no external driver packs or Python required.
- **Multi-Source Capture, Unified Optics, Native 720P Recording & Dual-Mode Depth**
  - **Orbbec Depth Cameras (Pro)**: Bundled dynamic SDK loader with automatic factory intrinsics & lens distortion loading, hardware-aware **Standard 30FPS (native 1280×720 dense depth)** and **High-Speed 60FPS** switching, independent RGB & Depth exposure/gain, IR laser & multi-stage filtering, IMU auto-leveling, and auto-reconnect stall recovery.
  - **UVC Cameras (Standard / Starlight RGB / 850nm IR)**: Native low-latency capture, persistent physical USB port binding, decoupled Auto Exposure + Low-Light FPS Lock, unified major-axis FOV presets with wide-FOV perspective cropping, and automatic USB hot-reconnect.
  - **Local Video & Live Raw Recording**: Native hardware decoding for MP4 / MOV / AVI / MKV / WMV with frame-exact synchronization; asynchronous live `.mp4` camera recording with synchronized lossless 16-bit millimeter depth sidecars (`.btdepth`) on depth cameras.
- **3D Full-Body Capture, Hands, Mesh Fitting & Dynamic Matting**
  - Real-time single- and multi-person tracking (25-pt / 17-pt / HD 133-pt whole-body + dedicated 256×256 hands + 52-channel face blendshapes) with independent skeleton and matting toggles.
  - Clear 3D precision scope: **Depth camera mode delivers true metric 3D coordinates**; **Monocular UVC mode delivers interactive relative 3D & estimated spatial position**, featuring one-click T-Pose calibration, perspective kinematic 3D-2D arm alignment, 52-bone clavicle articulation decoupled from chest/head stability, crossed-arm depth-order locking, live forward motion prediction (default 20 ms), foot locking, optically accurate 2D/3D body mesh fitting, and adjustable 3D floor size.
  - **Green-Screen-Free Dynamic Matting**: Choose between Standard high-speed matting and Precision async portrait isolation (runs on a dedicated background worker so skeleton & protocol streaming stay at full speed).
  - **Persistent Multi-Actor ID Memory, Gestures & 3D Zones**: Retains actor identities across occlusions and re-entries with multi-template appearance memory; detects Fist, Open Palm, Namaste, Clap, Sword Finger, and Raised Hand gestures plus custom 3D zone triggers.
- **Offline Precision Capture, Synced Playback & Multi-Protocol Ecosystem**
  - **Offline Precision & Synced Video Playback (Pro)**: Dedicated Offline Refine module supports optional external offline reconstruction engines (automatically injecting true metric depth from `.btdepth` sidecars), frame-synced source video playback, and export to BVH / Blender Python / CSV / JSON / OpenSim TRC.
  - **Independent Headless DX11 Spout2**: Continues streaming cleanly even when minimized, outputting Raw, Alpha Mask, RGBA Cutout, BodyIndex, and Depth textures to TouchDesigner, Resolume, Unreal Engine, and Unity.
  - **Up to 8 Parallel Network Outputs**: Unified OSC, WebSocket (JSON), VMC 2.0, Unreal Live Link, Rokoko Studio Live, PosiStageNet v2 (grandMA3 / Disguise), and Humanoid Robot Retargeting.

---

## 授权与版本说明 / Editions & Licensing

- **免费试用版（Free Trial · 30 分钟仅预览）**：启动即体验全部软件内感知与 3D 视口预览，不含 Spout2 共享、网络推流与录制导出；到期后暂停采集，重启可继续预览。
- **标准版（Standard）**：无时长限制 7×24 运行，支持 UVC/星光/红外相机与本地视频、133 点全身+双手、动态背景抠像、基础 Spout2（Raw / Mask / RGBA）及单目标 OSC / WebSocket 输出。
- **专业版（Pro）**：包含标准版全部功能，并解锁 Orbbec 深度相机、3D 全身精捕与 52 通道面捕、持久身份记忆、Spout2 多人索引与深度图、VMC / LiveLink / Rokoko / PSN v2 / 机器人重定向及 8 路并行推流、3D 电子围栏与手势事件、实时录像与离线精捕导出。
- **激活方式**：在软件右上角状态栏输入 `BDT-` 商业授权码在线激活，或导出机器码导入离线 `license.dat` 完成无网激活。授权获取与技术支持请访问 [r1gy.com](https://r1gy.com)。

---

## 系统要求 / System Requirements

- **操作系统 / OS**: Windows 10 / Windows 11 (64-bit)
- **图形接口 / GPU**: DirectX 11 / 12 兼容显卡（推荐 NVIDIA RTX 系列独显，或支持 DirectML 的 Intel / AMD 核显/独显；无独显亦可 CPU 运行）
- **内存 / RAM**: 建议 8 GB 及以上（高精度轮廓或离线精捕建议 16 GB）

---

> 本仓库仅用于发布 BodyT 可执行发行版与中英双语说明文档，不包含源代码。
> This repository hosts official BodyT binary releases and bilingual documentation only; source code is not included.
