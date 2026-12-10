# GV100 Tuner Studio `v0.4` — Multi-GPU, Universal 4F/BIT Checksum, Driverless Class-Key & 3-Step QuickStart

**English** | **[简体中文](#简体中文发布说明)**

## Highlights

- **Universal Multi-Segment VBIOS Checksum Engine (`88.00.4F.00.09` & Newer GV100 ROMs Fixed)**:
  - Rewrote `vbios_patcher.py` from a hardcoded segment length (`0x1E400`) to a full `55AA/PCIR` + `VN/NPDS (ct=0xE0)` chain walker with strict segment-coverage verification, resolving the missing secondary checksum (e.g., `@0x3DDFF`) that prevented `88.00.4F.00.09` patched ROMs from initializing.
  - Verified **100% bit-exact parity (`327,680 / 327,680` bytes, 0 diffs)** against real community-dumped stock and booted `88.00.4F.00.09` ROMs, alongside full `88.00.13.00.02` compatibility.
  - Added OEM power-table `tgp_index` bounds guarding and a transparent BIT table changelog (`BIT_C[2]` 4-byte `±500 MHz` V/F unlock, VPState/P0/TGP, `clkprog`).
- **Two-Tier Product Split & Driverless Native `Class`-Key Channel (Anti-Cheat Friendly)**:
  - **★ Gaming Driverless (3-Axis: Core Cap + Power Limit + V/F Curve)**: Defaults fresh systems to Windows' native `Control\Class\{4d36e968-...}\000X\vbios` registry channel — **zero third-party kernel drivers, no `testsigning on`, compatible with Secure Boot, HVCI, and BattlEye / EAC anti-cheat games** (HBM2 stays at stock `877.5 MHz`).
  - **Research Full (4-Axis + HBM2)** & Legacy Micro-Driver Compatibility: Hosts that already installed `gv100vbios.sys` (or run shutdown `pnputil /remove-device` scripts) seamlessly keep the micro-driver channel, and both channels can be switched anytime in **Devices & Drivers**.
  - **Hot-Reload (No Reboot) with Official GRID Guard**: Consumer / modded WDDM drivers (e.g., RainCandy RTCSE 582.41) can activate or roll back Class-key VBIOS edits in ~2–3 seconds via `pnputil /restart-device`. Official NVIDIA GRID drivers (`nvgrid*.cat` / `nvdm*.cat`, e.g., 582.78) are automatically detected and safely blocked from hot-reload (preventing `DxgKrnl Event 456` / Code 31), guiding users to a normal reboot instead.
  - **Driver-Reinstall Drift Detection**: Detects when an NVIDIA driver reinstall wipes the `Class\...\vbios` key and provides a one-click reapply alert banner.
- **Heterogeneous Multi-GPU & Dual-Driver Isolation (`GTX 960 + 2× V100` Ready)**:
  - Upgraded NVML dual-driver loader, NvAPI V/F controller, PPO (`0xFD`) clearer, VBIOS extractor, Class-key mapper, and `tools/restore_stock_env.ps1` to bind strictly by PCI BDF to whitelisted GV100/V100 GPUs — never mistargeting display GPUs and fixing an `nvmlShutdown()` handle leak.
  - Added a top-bar **Target GPU selector**, **Multi-V100 sync toggle**, and clickable **Detected NVIDIA GPUs** table.
- **Out-of-the-Box Onboarding & Reliability Hardening**:
  - **First-Launch 3-Step QuickStart Modal** (plus persistent `? Guide` button): Automatically locks onto your V100, backs up your clean stock VBIOS on first launch, auto-discovers local `drivers/` folders, and stages the driverless 3-axis gaming preset in one click.
  - **Hang-Proof `--boot-apply`**: Added 10s bounded probes, a 180s watchdog, and a 5-minute Task Scheduler timeout.
  - **Anti-Misleading Telemetry**: Added volatile `RuntimeBootGuard\MeteredThisBoot` (fixing stale `MeasuredKHz` across reboots), pre-start HBM diagnostic cleanup, hotspot hint at `≥70 °C` core, prominent `ECC OFF` alert, Fast Startup (`HiberbootEnabled`) detection, and 30-second AC cold-power-cycle recovery guidance.

> **Signing Notice**: The **3-Axis Gaming Driverless Mode** requires **no drivers and no test-signing**. Only if you enable 4th-axis HBM2 overclocking (`gv100hbm_locked.sys`) or the optional `gv100vbios.sys` micro-driver channel do you need to locally test-sign `drivers/unsigned/*.sys` (`v1.2.0.0`, HVCI static PE audited) on a `testsigning on` machine. Never use leaked certificates or launch kernel anti-cheat games in `testsigning on` mode.

---

## 简体中文发布说明

### 核心更新亮点

- **全段通用 VBIOS 校验和引擎（彻底修复 `88.00.4F.00.09` 等新版固件）**：
  - 将 `vbios_patcher.py` 从旧版硬编码段长（`0x1E400`）重写为完整 `55AA/PCIR` + `VN/NPDS (ct=0xE0)` 链式遍历与覆盖完整性核验引擎，彻底解决 `88.00.4F.00.09` 等新版 VBIOS 第二校验和（如 `@0x3DDFF`）漏算导致的无法点亮问题。
  - 已使用社区真机 `88.00.4F.00.09`（327,680 B）原厂与点亮固件完成 **327,680 / 327,680 字节 100% 逐字节一致**回归验收，同时完整兼容 `88.00.13.00.02` 及其他标准 GV100 BIT 固件。
  - 新增 OEM 功耗表 `tgp_index` 越界防护与透明 BIT 表变更清单（清晰标注 `BIT_C[2]` 4 字节 `±500 MHz` V/F 解锁、VPState/P0/TGP 与 `clkprog` 改动）。
- **双模式产品分层与原生 `Class` 键免驱动直写（兼容反作弊游戏）**：
  - **★ 游戏免签名（前三轴：核心上限 + 功耗墙 + V/F 曲线）**：在干净系统默认走 Windows 原生 `Control\Class\{4d36e968-...}\000X\vbios` 键直写，**全程零第三方内核驱动、无需开启 `testsigning`、兼容 Secure Boot / HVCI 与 BattlEye / EAC 反作弊游戏**（显存维持原厂 `877.5 MHz`）。
  - **科研满血（四轴+HBM2）与老用户兼容**：本机已装 `gv100vbios.sys`（或使用关机 `pnputil /remove-device` 删键脚本）时自动无缝保留微驱动通道，并支持在「设备与驱动」页随时切换。
  - **消费版 3 秒免重启热重载 + 官方 GRID 驱动安全硬拦**：消费版 / 魔改 WDDM 驱动（如 RainCandy RTCSE 582.41）支持一键 **`热重载(免重启)`**（`pnputil /restart-device` 约 2~3 秒生效或回滚）；自动识别官方 NVIDIA GRID 驱动（`nvgrid*.cat` / `nvdm*.cat`，如 582.78）与已超 HBM2 状态并强制禁用热重载，彻底规避 `DxgKrnl Event 456` / 代码 31。
  - **驱动重装 Class 键漂移检测**：启动时自动比对存档与 Class 键，重装驱动导致 VBIOS 覆盖被清空时高亮提醒并支持一键补写。
- **异构多卡与双驱动隔离（全面适配「亮机卡 + 多张 V100」）**：
  - 全链路重构 NVML 双驱动优选加载、NvAPI V/F 控制器、PPO (`0xFD`) 解除器、VBIOS 导出器、Class 键映射与 `tools/restore_stock_env.ps1`，严格按 PCI BDF 锁定白名单 V100，杜绝误操作 GTX 960 等非白名单亮机卡，并修复 `nvmlShutdown()` 句柄泄漏。
  - 顶部新增 **目标 GPU 切换下拉框**，「设备与驱动」页新增**多卡同步应用开关**与可点击的本机 NVIDIA 显卡清单表。
- **3 步开箱即用与稳定性全面加固**：
  - **首次启动 3 步开箱即用指南**（含右上角 `? 指南` 常驻入口）：自动锁定目标 V100、首次自动导出纯净原厂 VBIOS 基准、自动发现本地 `drivers/` 目录，支持一键套用免签名游戏预设。
  - **防卡死 `--boot-apply` 引擎**：增加 10 秒有界探测、180 秒进程看门狗与计划任务 5 分钟硬超时。
  - **防误导遥测与恢复兜底**：通过易失标志 `RuntimeBootGuard\MeteredThisBoot` 修复重启后残留旧显存实测频率的问题，启动 HBM 服务前自动清空旧诊断键值；新增核心 `≥70 °C` 热点提醒、`ECC OFF` 醒目告警、Windows 快速启动检测及 30 秒拔电源冷启兜底指引。

> **免签名与微驱动提示**：使用 **「★ 游戏免签名（前三轴）」** 模式**完全不需要 `drivers/` 目录，也无需开启测试签名**。仅在需要解锁第 4 轴 HBM2 显存（`gv100hbm_locked.sys`）或启用 `gv100vbios.sys` 微驱动通道时，才需按 README 指引在测试模式下对 `drivers/unsigned/*.sys`（`v1.2.0.0`，通过 HVCI 静态 PE 审计）自签测试；切勿在 `testsigning on` 态登录内核反作弊网游。
