<h1 align="center">Hello, 你好! 👋 这里是 Puiching-Memory</h1>
<h3 align="center">@梦归云帆 · 2027届本科在读 | 正在寻找算法工程 / 端侧部署 / 游戏程序实习与校招机会 · 1138663075@qq.com</h3>

<p align="center">
  <a href="https://gitee.com/dream-to-cloud-sail">
    <img src="https://img.shields.io/badge/Gitee-dream--to--cloud--sail-C71D23?style=flat-square&logo=gitee&logoColor=white" alt="Gitee" />
  </a>
  <a href="https://git.code.tencent.com/u/Puiching-Memory">
    <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF%E5%B7%A5%E8%9C%82-Puiching--Memory-0052D9?style=flat-square&logo=git&logoColor=white" alt="腾讯工蜂" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=Puiching-Memory&color=orange&style=flat-square" alt="Visitor Count" />
</p>
<p align="center">
  <sub>部分实习研发与团队协作代码托管于 <a href="https://gitee.com/dream-to-cloud-sail">Gitee</a> 与 <a href="https://git.code.tencent.com/u/Puiching-Memory">腾讯工蜂</a></sub>
</p>

---

<div align="center">

[![GitHub Roast 评分卡](https://ghfind.com/api/card/mini/puiching-memory?variant=radar&lang=zh)](https://ghfind.com/u/puiching-memory?ref=badge)

<p align="center">
  <img src="https://github-stats-extended.vercel.app/api?username=Puiching-Memory&show_icons=true&theme=transparent" alt="GitHub Stats" height="170"/>
  <a href="https://github.com/stats-organization/github-stats-extended">
    <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Puiching-Memory&layout=compact" alt="Top Langs" height="170"/>
  </a>
</p>

</div>

<br/>

<h3>🛠 Tech Stack</h3>
<p>
  <b>Languages:</b> C++ (C++20), Python, Rust, C, C#, Cython, Lua, TypeScript<br/>
  <b>AI &amp; Inference:</b> PyTorch (QAT / DDP / LoRA), CUDA, TensorRT, ONNX Runtime, Rockchip RKNN / MPP / RGA, VLM &amp; Agent Harness (MCP)<br/>
  <b>Media, Graphics &amp; Game:</b> Neural Video Coding (MLVC), H.264 / HEVC / AV1, Unity (Lua / C# / DouyinWorldSDK), Unreal Engine (Oasis UGC / Lua), Godot 4, GameMaker, Three.js (WebGL2)<br/>
  <b>Infra &amp; Tools:</b> Docker, Linux / OpenHarmony, Git, CMake, FastAPI, Qt, CI/CD
</p>

<h3>🎓 Education</h3>
<p>
  <b>Guangdong Polytechnic Normal University (广东技术师范大学)</b><br/>
  B.E. in Network Engineering (网络工程) | 2023 - 2027<br/>
  <i>Qualifications: CET-4 | Driving License C2</i>
</p>

<h3>💼 Experience</h3>

- **Algorithm Intern @ 广州磐钴智能科技有限公司** `2026.06 - 2026.12`
  - Built a plugin-based **Rockchip Linux Video Codec Runtime** with a stable C ABI, dynamically probing MPP / RGA / RKNN for H.264/HEVC hardware codecs, SVT-AV1, **MLVC** neural video coding, 3× NPU super-resolution, and GB28181 PS mux/demux; verified on **RK3588 / RK3576 / RV1126B**.
  - Designed a **codec-aware multi-scale neural video super-resolution** model (single weight for ×2 / ×3 / ×4 to 1080p) conditioned on frozen MLVC QP & decoder features, trained with **TorchAO PT2E INT8 QAT** for RKNN deployment.
  - Engineered the **MLVC C++20 pipeline** (`YUV420`, recurrent GOP/DPB, `rANS`) across four isolated inference backends (`ONNX Runtime`, `libtorch`, `TensorRT`, and a self-contained **CUDA Driver API AOT** build with fused recurrent/quantization kernels).

- **Algorithm Intern @ Desay SV (惠州市德赛西威汽车电子股份有限公司 002920.SZ)** `2024.06 - 2024.09`
  - Developed a **YOLOv5** traffic sign detection system (40+ multi-label classes) with **ONNX / TensorRT** post-processing migration, virtual telephoto, OC-SORT + Kalman tracking, and hard-negative mining.
  - Built a fast-slow **VLM** end-to-end driving agent using **LoRA** fine-tuning and automated sensor-to-image-text data pipelines.
  - Improved **MonoDLE** & **Anchor3DLane** for multi-task 3D object & lane detection with 8×H800 **DDP** training and two-tier memory/Pickle caching.

<h3>🚀 Selected Projects</h3>

#### Systems, Neural Video Coding & Edge AI

- **[mlvc.cpp](https://github.com/Puiching-Memory/mlvc.cpp)** `C++20 · CUDA · ASM`
  - Standalone C++20 neural video coding & inference engine for Microsoft MLVC (`DMC-6.1sb`) — a 6.1 MiB zero-ML-framework library reaching **1,100+ FPS on NVIDIA A30** or pure C++/ASM on mobile/edge CPU (`Linux / macOS / Windows / Android / OpenHarmony`).
- **[rockchip-video-codec](https://github.com/Puiching-Memory/rockchip-video-codec)** & **[ohos-rknnrt](https://github.com/Puiching-Memory/ohos-rknnrt)** `C++ / C · RKNN · OpenHarmony`
  - Neural video codec & super-resolution deployment on Rockchip NPU (`RK3588 / RK3576 / RV1126B`), plus a drop-in ABI-compatible `librknnrt.so` for OpenHarmony (`musl`) via isolated glibc worker + DMA-BUF zero-copy.
- **[TAAC_2026](https://github.com/Puiching-Memory/TAAC_2026)** ![Stars](https://img.shields.io/github/stars/Puiching-Memory/TAAC_2026?style=flat-square) `PyTorch · KDD 2026`
  - Open experiment workspace for Tencent Advertising Algorithm Competition × KDD 2026 on unified sequence modeling & feature interaction, with reproducible pipelines, CI, and full documentation.
- **[MonoLite](https://github.com/Puiching-Memory/monolite)** / **[MonoDDLE](https://github.com/Puiching-Memory/MonoDDLE)** & **[OPT4TorchDataset](https://github.com/Puiching-Memory/OPT4TorchDataset)** `PyTorch · Cython · CUDA`
  - Monocular 3D detection with Depth Anything V3 depth distillation, uncertainty-guided loss, plug-and-play OPT dataset caching, and agent-harness CUDA optimization.
- **[RL-RC-DoT](https://github.com/Puiching-Memory/RL-RC-DoT)** `PPO · x264 · YOLOv5`
  - Independent from-scratch reproduction of NVIDIA CVPR 2025 block-level RL rate control for task-aware video compression.

#### Game Dev, Engine Tooling & Game AI

- **《黎明战线》(DaybreakDefenseProject)** `Unreal Engine (Oasis UGC) · Lua · 2026.11 - Present · Team Project (Tencent Code)`
  - Core gameplay programmer & group owner (`零乘互娱UGC工作室`, 10-member team) for a day-night survival tower-defense UGC game; implemented turret building/placement collision, 9 turret types, team-shared blueprint unlock & collaborative upgrades, weapon loadout/affix attachments & shooting range, ladder/vault interaction, HUD, and GM debug tooling.
- **《神奇大海岛》(MagicalSpiritVoyage)** `Unity · Lua (DouyinScript) · C# Editor · 2025.12 - 2026.07 · Team Project (Tencent Code)`
  - Primary developer (130+ commits across a 7-member team) for a Douyin virtual-world game built on Unity & DouyinWorldSDK (`2.3.1 → 2.16.0`); led Lua architecture refactors (`LifetimeScope`, Lua config schema sync, FSM spirit AI), built warehouse/backpack, expedition dispatch, island travel & save systems, and wrote C# Editor compliance validators, Shader variant stripping, and Terrain optimization tools.
- **[GameJamGStar2025 (Git竞技场)](https://github.com/Puiching-Memory/GameJamGStar2025)** `JS · FastAPI · Qwen · CosyVoice`
  - Turn-based card battle game turning 30+ Git commands into combat skills, with AI opponent, optional LLM live commentary, and TTS audio backend.
- **[mjai](https://github.com/Puiching-Memory/mjai)** `PyTorch · ONNX · Rust/tract`
  - Reinforcement learning framework for `mjai.app` Mahjong AI competition: async shared-memory self-play training with native Rust + ONNX deployment.
- **[GM-OnnxRuntime](https://github.com/Puiching-Memory/GM-OnnxRuntime)** `C++ · GameMaker · ONNX`
  - Out-of-the-box ONNX Runtime native extension plugin for GameMaker.
- **[FakeBrain (入梦机器)](https://github.com/Puiching-Memory/fakebrain)** `C++ · Qt · Unity · ONNX`
  - BCI-to-Unity TCP backend & 2D pixel puzzle-platformer framework (*2025 BCI AI Contest Institute Special Prize*).
- **[rainy-night-konbini](https://github.com/Puiching-Memory/rainy-night-konbini)** `Three.js · WebGL2`
  - Interactive procedural toon-shaded Japanese convenience store diorama in a single self-contained HTML file (no external assets).
- **[TGAC_2025](https://github.com/Puiching-Memory/TGAC_2025)** `Vanna · LightRAG · MCP`
  - Text-to-SQL Agent Harness with schema graph modeling (LightRAG MCP server) and domain glossary for Tencent Game Algorithm Competition.

<h3>🏆 Competitions &amp; Awards</h3>

| Event | Result | Year |
| :--- | :--- | :--- |
| **National Undergraduate Electronics Design Contest (全国大学生电子设计竞赛·控制类E题)** | Provincial 3rd Prize | 2025 |
| **BCI AI Contest (脑机接口人工智能大赛《Unity+Qt游戏：入梦机器》)** | Institute Special Prize | 2025 |
| **Chinese Collegiate Computer Design Contest (计算机设计大赛)** | Provincial 3rd Prize | 2023 |
| **Lanqiao Cup (蓝桥杯 Python 赛项)** | Provincial 3rd Prize | 2023 |
| **6th Jittor AI Challenge — Dynamic Graph Recommendation ([jittor-GPNUT1-JGRec](https://github.com/Puiching-Memory/jittor-GPNUT1-JGRec))** | Rank 28 (Board B) | 2026 |
| **19th "Challenge Cup" AI+ Special Track — Edge Dual-Arm Manipulation** | Rank 33 | 2025 |
| **Tencent Game Algorithm Competition — Text2SQL ([TGAC_2025](https://github.com/Puiching-Memory/TGAC_2025))** | Rank 54 | 2025 |

<h3>🌟 Open Source</h3>

- **[SwanLab](https://github.com/SwanHubX/SwanLab) Active Contributor** — 4 merged PRs ([`#668`](https://github.com/SwanHubX/SwanLab/pull/668), [`#673`](https://github.com/SwanHubX/SwanLab/pull/673), [`#674`](https://github.com/SwanHubX/SwanLab/pull/674), [`#859`](https://github.com/SwanHubX/SwanLab/pull/859)) covering runtime environment monitoring, port selection, log directory helpers, and `torch.profiler` tracing.

<h3>📄 Publications</h3>

- **Zhang Kai**, et al. (2025). *Research on Narrowband Satellite IoT Video Transmission Technology Based on an Optimized AVS3 Model*. IEEE IoTAAI Conference. (4th Author)

<br/>

<hr>

<p>Last edit in 2026.12.01</p>
