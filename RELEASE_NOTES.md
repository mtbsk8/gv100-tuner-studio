# GV100 Tuner Studio `v0.3` — Quad-Unlock & Real-Time V/F Curve Graph

**English** | **[简体中文](#简体中文发布说明)**

## Highlights

- **Quad-Unlock Complete (100% RAM-Only, Zero SPI Flash Write, Zero Resident Drivers)**:
  - **Core Boost Cap (`±500 MHz`)** — automatically raises `BIT_C[3] clkprog` ceiling above `1912 MHz` (tested up to `2010 MHz`).
  - **NEW: Core V/F Curve Offset (`±500 MHz` Plan A `BIT_C[2]` unlock, GUI `-300 ~ +300 MHz`)** — breaks through the V100 `1785 MHz` `VRel` (`1.06875 V`) wall *without overvolting*, applied live in ~5 ms via pure user-mode `NvAPI_GPU_SetPstates20` (`0x0F4DAE6B`) and persisted on boot via `--boot-apply`.
  - **HBM2 35-Step Symmetric Whitelist (`648.0 – 1107.0 MHz`)** — verified safe ceiling `1026.0 MHz` (`1,034.1 GB/s`, `+18.6%`).
  - **Power Limit (`±33%`) + Cross-Version Pure-RAM InfoROM PPO (`0xFD`) Clearer** — dynamically proves `RmControl 0x2080E61E flags == 0` in memory.
- **NEW: Dedicated Peer `V/F Curve` Tab with Real-Time 127-Point Hardware Graph**:
  - Reads all 127 real hardware V/F points (`NvAPI 0x21537AD4`), plotting stock baseline, active curve, live-drag preview curve, temperature-aware `VRel` voltage wall, frequency ceiling, live `(VDDC, SM)` operating point, and an interactive hover crosshair inspector.
  - Includes quick offset chips (`+0 / +150 / +180 / +210 / +225`), live zero reset, and direct boot-config sync.
- **Verified Benchmarks (`Tesla V100-SXM2-16GB`, `GRID 582.78`, `ECC = Enabled`)**:
  - Safe Sweet Spot (`1912 / 999 / 350 W / VF +180`): **`92.21 TFLOPS`** Tensor (`+18.2%`), **`19.11 TFLOPS`** FP32 (`+23.9%`), `0` SHA-256 mismatch, `0/0` ECC.
  - 2.0 GHz OC *(silicon-dependent)* (`2010 / 1026 / 351 W / VF +225`): **`94.70 TFLOPS`** Tensor (`+21.4%`, `0.2808 TF/W`), **`19.68 TFLOPS`** FP32 (`+27.6%`), **`~16,200`** 3DMark Time Spy Graphics (`+20.0%`), `0/634` SHA-256 mismatches, `0/0` ECC.
- **NEW Maintenance Tools**: Lossless `tools/pause_gpu_tuner.ps1` and `tools/resume_gpu_tuner.ps1` for safe CPU overclocking or hardware disconnects without losing saved profiles.

> **Signing Notice**: `drivers/unsigned/*.sys` (`v1.2.0.0`, HVCI static PE audited) are clean unsigned builds (`NotSigned`) pending Microsoft EV Attestation Signing. Sign locally on a test-signing machine; never use leaked certificates or play anti-cheat games in test-signing mode.

---

## 简体中文发布说明

### 核心更新亮点

- **四解锁全闭环（100% 纯内存态 · 零刷写 SPI Flash · 运行期零常驻驱动）**：
  - **核心频率上限（`±500 MHz`）**：超出 `1912 MHz` 时自动同步抬高 `BIT_C[3] clkprog` 顶盖（已实测至 `2010 MHz`）。
  - **新增 · 核心 V/F 曲线偏移（方案 A `BIT_C[2]` 4 字节 `±500 MHz` 解锁，GUI `-300 ~ +300 MHz`）**：不突破原厂 `1.068 V` `VRel` 安全电压即可同压提频冲破 `2.0 GHz`；纯用户态 `NvAPI_GPU_SetPstates20`（`0x0F4DAE6B`）5 ms 免重启实时生效，支持 `--boot-apply` 开机自动应用。
  - **HBM2 显存 35 档对称白名单（`648.0 ~ 1107.0 MHz`）**：长稳安全上限 `1026.0 MHz`（`1,034.1 GB/s`，`+18.6%`）。
  - **功耗墙（`±33%`）+ 跨版本纯内存 InfoROM PPO (`0xFD`) 解除器**：运行时动态证明 `RmControl 0x2080E61E flags == 0` 绝不写 SPI Flash。
- **新增 · 独立同级「V/F 曲线」标签页与实时 127 点硬件曲线图**：
  - 直接读取 NvAPI `0x21537AD4` 全部 127 个真机频点，同屏展示原厂基准 / 当前生效 / 拖动实时预览曲线、随温度动态变化的 `VRel` 电压墙、当前频率顶盖、实时 `(VDDC, SM)` 工况点与鼠标悬停十字准星对比浮窗。
  - 提供 `原厂 +0 / 甜点 +150 / 满血 +180 / 冲 2G +210 / 极客 +225` 快捷偏移芯片、实时归零与同步写入开机配置。
- **真机实测成绩（`Tesla V100-SXM2-16GB` · `GRID 582.78` · 全程 `ECC = Enabled`）**：
  - 安全甜点（`1912 / 999 / 350 W / VF +180`）：Tensor **`92.21 TFLOPS`**（`+18.2%`）、FP32 **`19.11 TFLOPS`**（`+23.9%`），SHA-256 零错配、`0/0` ECC。
  - 破 2.0 GHz 超频 *（视硅片体质）*（`2010 / 1026 / 351 W / VF +225`）：Tensor **`94.70 TFLOPS`**（`+21.4%`，`0.2808 TF/W`）、FP32 **`19.68 TFLOPS`**（`+27.6%`）、3DMark Time Spy 显卡分 **`~16,200`**（`+20.0%`），`634/634` 帧 SHA-256 零错配、`0/0` ECC。
- **新增运维脚本**：随包附带无损 `tools/pause_gpu_tuner.ps1` 与 `tools/resume_gpu_tuner.ps1`，超频 CPU 或临时拔卡时可一键暂停所有 GPU 开机任务与微驱动并完整保留存档。

> **驱动签名提示**：`drivers/unsigned/*.sys`（`v1.2.0.0`，通过 HVCI 静态 PE 审计）为纯净未签名构建件，请按 README 指引在测试模式下自签测试；严禁使用泄露证书，切勿在测试签名态登录反作弊网游。
