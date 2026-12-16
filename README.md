# 👋 yeungtuzi

**第一关注：[deepinfer-musa](https://github.com/yeungtuzi/deepinfer-musa)** —— 把 DeepSeek 官方 DeepInfer 推理框架移植到 MUSA（MTT S5000），
支持 DeepSeek-V4.1-Flash 8 卡 EP=8 + Host Engram、MP31 原生内核与 MUSA Graph。
其余仓库多围绕 **摩尔线程 M1000（MTGPU / ARM64）** 上的系统、桌面、工具链与游戏栈展开。

## 🧠 第一关注：AI Infra

| 项目 | 说明 |
|---|---|
| [deepinfer-musa](https://github.com/yeungtuzi/deepinfer-musa) | **当前积极开发**：DeepInfer 推理框架的 MUSA（MTT S5000）移植与性能优化：DeepSeek-V4.1-Flash 8 卡 `DP=8 / EP=8 / CP=1` + Host Engram、MP31 原生内核（MXFP4 MegaMoE、DSpark/DFlash 采样/验证算子）与 MUSA Graph |
| [xiaotu-sglang](https://github.com/yeungtuzi/xiaotu-sglang) | SGLang（sglang-musa）分支，CUDA / MUSA 双后端；覆盖 DeepSeek-V4.1-Flash（GPU+CPU 混合）、Qwen3.8-Flash-Next（MXFP4，TP=2/TP=4 全驻留）与 Qwen4-35B-A3B（CUDA / MUSA / MTT M1000）；含 MP31 FP8 prefill、原生 MXFP4 MoE、低延迟 LSA all-reduce 等 MUSA 平台改进 |
| [xiaotu-moe](https://github.com/yeungtuzi/xiaotu-moe) | CPU MoE 推理引擎（Apache-2.0）：量化 MoE 模型的 CPU 侧专家计算，供 xiaotu-sglang 混合推理调用 |
| [vllm](https://github.com/yeungtuzi/vllm) | vLLM fork，承载 XTU 相关的开发线（维护） |
| [aibook-llm-prune](https://github.com/yeungtuzi/aibook-llm-prune) | AIBOOK M1000 上的 Qwen3.6-35B-A3B 端侧推理：160 专家全驻留 coder 20.4 tok/s；256 + 128 热专家 13.2 tok/s；96 + 运维 N-gram 15–32 tok/s；全程保持 >6 GB 余量 |
| [Xiaotu-LLM](https://github.com/yeungtuzi/Xiaotu-LLM) | **已退役 / 维护状态（不再积极开发）**：vLLM 插件 + CPU MoE 引擎（AVX512-VNNI / BF16 / MXFP4 / FP8）+ GPU 流式长 prefill 的混合推理实现（SM80 / MUSA）；其 CPU MoE 引擎与 GPU 流式长 prefill 方法由 xiaotu-sglang 沿用 |

## 🎮 游戏与模拟器

| 项目 | 说明 |
|---|---|
| [chronos_engine](https://github.com/yeungtuzi/chronos_engine) | 跨厂商 **Vulkan 1.2/1.3 实时路径追踪**与音乐律动演示引擎（MIT，零专有 SDK、原创资产）：硬件光追 `VK_KHR_ray_query`，不支持时回退 Compute-BVH2；FSR 1.0 / TAAU 超分、2× 帧生成、HDR10 PQ / scRGB；[v1.0.0](https://github.com/yeungtuzi/chronos_engine/releases/tag/v1.0.0) 提供 4K 32 SPP 成片与 Windows / Linux / macOS 包 |
| [mtgpu-steam-fex](https://github.com/yeungtuzi/mtgpu-steam-fex) | Steam（arm64）+ FEX-Emu + Proton ARM64 跑 Windows 游戏：安装脚本、`M1000ARM64` 兼容工具、DXVK 2.3.1、720p Game Mode |
| [mtgpu-pegasus](https://github.com/yeungtuzi/mtgpu-pegasus) | Pegasus 模拟器前端：aarch64 构建、`/opt/pegasus` 安装、`Game Mode - 模拟器`（720p@60，退出恢复 2880x1800@120） |
| [reunion-lite](https://github.com/yeungtuzi/reunion-lite) | 《红色警戒2 重聚未来》战役启动器：Windows x64 / Linux arm64（原生 Qt6），0.2 起支持 ARM64 + MTGPU，可真正进任务 |

## 🖥️ 桌面与显示

| 项目 | 说明 |
|---|---|
| [mtgpu-kde](https://github.com/yeungtuzi/mtgpu-kde) | KDE Plasma 6.8 for M1000：构建记录、**EDR/HDR**（固定 1000 nit 客户端目标、参考白随亮度条、**BT.2390 滚降 LUT**）、半屏修复、fcitx5；含 `mtgpu-kwin-edr` 覆盖包，是 mtgpu-chromium 的配套依赖 |
| [mtgpu-woa](https://github.com/yeungtuzi/mtgpu-woa) | 在 KVM/QEMU 上跑 Windows 11 ARM64：显示走 RDP/RemoteFX，M1000 vfio-pci 直通，无专有组件 |
| [metalhdr](https://github.com/yeungtuzi/metalhdr) | macOS 网页 **SDR → HDR**：Safari 扩展 / Chromium 扩展 / 油猴脚本三形态；读取 `NSScreen` 的 EDR 峰值自动定标，**C1 连续软肩滚降、不裁切**；高（多 pass 高光检测）/ 低（单 pass）两档画质，4K25 实测 19.7 ms/帧 |

## 🛠️ 工具链与浏览器

| 项目 | 说明 |
|---|---|
| [mtgpu-clang](https://github.com/yeungtuzi/mtgpu-clang) | aarch64 clang/LLVM（AArch64-only、`cortex-a78+nocrypto`）deb，只装到 `/opt/mtgpu-toolchain`，不动系统 clang |
| [mtgpu-rust](https://github.com/yeungtuzi/mtgpu-rust) | aarch64 Rust 1.100-nightly（Chromium 固定 commit）+ `rustc-dev` + bindgen + **crubit**，同样只装 `/opt` |
| [mtgpu-chromium](https://github.com/yeungtuzi/mtgpu-chromium) | AIBOOK 上源码构建的 Chromium 157（[Release](https://github.com/yeungtuzi/mtgpu-chromium/releases/tag/v157.0.8103.38)）：**mtgpu VPU 硬解**（H.264/HEVC/VP9/AV1）、配合 mtgpu-kde 的 **EDR**（HDR1000 → TrueBlack HDR500）、去 Google 版；需与 mtgpu-kde 配套，仅 AIBOOK 验证 |

## ⚙️ 其他工具

| 项目 | 说明 |
|---|---|
| [btop-xtu](https://github.com/yeungtuzi/btop-xtu) | btop++ fork：MUSA（摩尔线程）等国产 GPU 支持 + 自适应 GPU 布局 |

## 🧩 相关的红警2 生态

- [vera20k](https://github.com/yeungtuzi/vera20k) — 用 Rust 重写的《红色警戒2：尤里的复仇》引擎
- [vera20k-launcher](https://github.com/yeungtuzi/vera20k-launcher) — VERA20K 的战役/地图启动器

## 🔗 主题与列表

- 仓库统一打了 [`mtgpu`](https://github.com/topics/mtgpu) / [`moore-threads`](https://github.com/topics/moore-threads) topic；
- GitHub List：**[MUSA](https://github.com/stars/yeungtuzi/lists/musa)** — `mtgpu-*`、`reunion-lite`、`deepinfer-musa`、`xiaotu-sglang`（含退役的 `Xiaotu-LLM`）的合集。

更多仓库见 [Repositories](https://github.com/yeungtuzi?tab=repositories)。
