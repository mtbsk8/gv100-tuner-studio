<div align="center">

# GV100 Tuner Studio (`v0.3`)

**RAM-Only Quad-Unlock & Real-Time V/F Curve Suite for NVIDIA GV100 / Tesla V100 on Windows**

[![Language](https://img.shields.io/badge/Language-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-2F81F7)](#)
[![Release](https://img.shields.io/badge/Release-v0.3%20(Preview)-2EA043)](#changelog)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6)](#)
[![Architecture](https://img.shields.io/badge/GPU-NVIDIA%20Volta%20GV100-76B900)](#validation-matrix--known-boundaries)
[![SPI Flash](https://img.shields.io/badge/SPI%20Flash-Zero%20Write%20(100%25%20RAM--Only)-success)](#architecture--security-design)
[![Kernel Residency](https://img.shields.io/badge/Runtime%20Drivers-Zero%20Resident-informational)](#architecture--security-design)

**English** | **[简体中文](README_ZH.md)**

*Core Boost Cap `±500 MHz` · Real-Time V/F Curve Offset `±300 MHz` (Hardware 127-pt Graph) · HBM2 35-Step Whitelist (`648–1107 MHz`) · Power Limit `±33%` (with RAM-Only InfoROM PPO `0xFD` Clearer)*

</div>

---

## Screenshots

<p align="center">
  <img src="assets/tab_vf_curve_preview_v03.png" alt="V/F Curve Editor Tab with Live 127-Point Hardware Graph" width="92%" />
  <br />
  <em>Dedicated <b>V/F Curve</b> Tab: Live 127-point hardware curve (NvAPI <code>0x21537AD4</code>), stock vs. active vs. draft preview curves, temperature-aware <code>VRel</code> voltage wall, and interactive hover crosshair inspector.</em>
</p>

<p align="center">
  <img src="assets/tab_tune_v03.png" alt="Tuning Workbench Tab" width="92%" />
  <br />
  <em><b>Tuning</b> Workbench: Zoned safe/over-threshold sliders, 3-step boot-apply workflow, live KPI telemetry (SM / VDDC / Power / Measured HBM2 / ECC), and 5-column Live vs. Boot vs. Draft comparison.</em>
</p>

---

## Why GV100 Tuner Studio?

NVIDIA Tesla V100 (Volta / GV100 — 5,120 CUDA cores, 640 Tensor cores, 4096-bit HBM2) is a powerhouse silicon that suffers from **four firmware/driver locks** on Windows:

1. **Core Boost Cap (`1530 MHz`)**: Factory VPState / P0 / `clkprog` caps prevent GPCCLK from scaling beyond `1530 MHz` (Apps `1312 MHz`).
2. **Locked V/F Curve & `1785 MHz` `VRel` Wall**: Even after raising the boost cap to `1912 MHz`, V100 stalls around `~1785 MHz` with `PerfCap = VRel`. Reverse-engineering the GV100 VBIOS (`VOLT_RAIL P[26]`, `VFE equ[0]`, `CLK_DOMAIN C[2]`) proved that V100 enforces a reliability voltage wall of $V_{\mathrm{Rel}}(T) = \operatorname{clamp}(1139.84375 - 1.09375 \cdot T,\ 1025.0,\ 1068.75)\ \text{mV}$ while locking `CLK_DOMAIN[0]` GPCCLK `freqDeltaMin/Max` to `[0, 0]`. Patching just those 4 bytes in RAM unlocks full `±500 MHz` NvAPI / Afterburner V/F curve shifting — letting V100 exceed **`2.0 GHz`** inside stock `1.068 V` without overvolting!
3. **Locked HBM2 Memory Clocks (`877.5 MHz`)**: NVIDIA exposes no HBM2 OC API on V100, and repeated hot-switching on Windows risks HBM2 desync and uncorrectable ECC DBE.
4. **Two-Tier Power Limit (`300 W` Lock)**: Older VBIOS revisions trigger `nvlddmkm`'s `WAR1` `300 W` clamp (`CL <= 0x015A30DD`), and decommissioned datacenter SXM2 cards often carry a persistent InfoROM `PPO` (`0xFD`) `300 W` client cap written by a previous BMC/OOB controller.

**GV100 Tuner Studio** solves all four with a **100% reversible, zero-SPI-flash, zero-resident-driver** workflow:

- **Zero Physical SPI Flash Writes**: Every VBIOS patch, PPO override, HBM2 frequency step, and V/F offset operates strictly in volatile memory. Removing the tool or rebooting to stock restores factory behavior 100%.
- **Zero Resident Custom Kernel Drivers**: Both micro-drivers (`gv100vbios.sys` and `gv100hbm_locked.sys`) execute once at startup via the self-contained `GV100_Tuner_Studio.exe --boot-apply` engine and are immediately `sc stop`-unloaded from kernel memory.
- **Anti-BYOVD Hardening**: Zero `IoCreateDevice`, zero symbolic links, zero IOCTLs — user mode can never pass arbitrary physical addresses or raw register values. `gv100hbm_locked.sys` enforces a strict 35-step lookup table, ephemeral BAR0 mapping (`< 30 ms`), and a `REG_OPTION_VOLATILE` once-per-boot kernel guard.
- **Real-Time 5 ms V/F Tuning**: Once the Plan A RAM-only VBIOS patch is active, V/F curve offsets apply live in pure user mode via `NvAPI_GPU_SetPstates20` (`0x0F4DAE6B`) with zero reboot and live 127-point visual feedback.

---

## Verified Benchmark Results

All tests were executed on a **`Tesla V100-SXM2-16GB` (`10DE:1DB1`)**, VBIOS `88.00.13.00.02`, Driver **`NVIDIA GRID 582.78`**, with **`ECC = Enabled`** throughout and deterministic 327,680-thread SHA-256 bit-exact verification against the `1530 MHz` stock golden hash:

| Profile (`Core Cap / HBM2 / Power / V/F Offset`) | Tensor Core (FP16→FP32) | Tensor Efficiency | FP32 FMA | HBM2 Bandwidth | 3DMark Time Spy Graphics | Verification & ECC |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **Stock Baseline** (`1530 / 877.5 / 300 W / +0`) | `78.00 TFLOPS` | `0.3376 TF/W` | `15.42 TFLOPS` | `871.6 GB/s` | `13,500` | Golden SHA-256 · `0/0` ECC |
| **Eco Underclock** (`1327 / 810.1 / 225 W / +0`) | `67.24 TFLOPS` (`155.7 W`) | **`0.4319 TF/W` (+27.9%)** | `13.36 TFLOPS` (`120.2 W`) | `808.5 GB/s` | — | Peak `48 / 40 °C` · 20-rd `0` err · `0/0` ECC |
| **Triple-Unlock** (`1912 / 1026 / 350 W / +0`) | `85.57 TFLOPS` (`+9.7%`) | `0.258 TF/W` | `17.56 TFLOPS` (`+13.9%`) | **`1,034.1 GB/s` (+18.6%)** | `14,800` *(at 300 W)* | 1,500-rd HBM2 (`56.7 TiB` @ `70–72 °C` 44.5 min burn-in) · `0` err |
| **Quad-Unlock Safe** (`1912 / 999 / 350 W / +180`) | **`92.21 TFLOPS` (+18.2%)** | `0.2757 TF/W` | **`19.11 TFLOPS` (+23.9%)** | `~1,007 GB/s` | — | 327,680-th SHA-256 `0` mismatch · `0/0` ECC |
| **Quad-Unlock 2.0 GHz OC** *(silicon-dependent)* (`2010 / 1026 / 351 W / +225`) | **`94.70 TFLOPS` (+21.4%)** | **`0.2808 TF/W`** | **`19.68 TFLOPS` (+27.6%)** | **`1,034.1 GB/s`** | **`~16,200` (+20.0%)** | **634/634 chunks SHA-256 `0` mismatch** + `2002 MHz @ 1.0625 V` peak verify · `0/0` ECC |

> [!TIP]
> **Notice the efficiency win of V/F Curve Shifting**: Moving from `1912 / 350 W / VF +0` (`85.57 TFLOPS`) to `2010 / 351 W / VF +225` (`94.70 TFLOPS`) adds **`+9.13 TFLOPS` (+10.7%) at the exact same ~338 W power envelope**, because raising the V/F curve delivers higher SM clocks at lower voltage (`0.91–1.01 V` under heavy load) before hitting the power limit!

---

## Architecture & Security Design

| Component | Layer | Responsibility & Security Properties |
| :--- | :--- | :--- |
| **`GV100_Tuner_Studio.exe`** | Portable GUI + Headless Boot Engine (`--boot-apply`) | Single-file dark HiDPI app (no Python installation required). Houses 4 peer tabs (**Tuning**, **V/F Curve**, **Devices & Drivers**, **Logs**), background NVML + NvAPI telemetry, zoned safety sliders, mandatory Over-Threshold Risk Disclaimer modal, and headless `\GV100Tuner_BootApplyOnce` execution. |
| **Dynamic BIT VBIOS Patcher** | Pure User Mode (Built-in) | Parses NVIDIA BIT tables dynamically (`BIT['i']`, `BIT_P[0/11/14/15]`, `BIT_C[2/3/6]`). Patches core boost cap (`±500 MHz`, auto-lifting `BIT_C[3] clkprog` above `1912 MHz`), power limit (`±33%`, auto `WAR1 bypass` for `CL <= 0x015A30DD`), and **Plan A `BIT_C[2]` GPCCLK `±500 MHz` V/F OC unlock**, recomputing all 8-bit PCI Option ROM & NPDS checksums. |
| **NvAPI V/F Curve Controller** | Pure User Mode (Built-in) | Reads all 127 hardware V/F points (`0x21537AD4`), live VDDC (`0x465F9BCF`), and PerfCap (`0x3D358A0C`); applies live V/F offsets via `NvAPI_GPU_SetPstates20` (`0x0F4DAE6B`) in ~5 ms and persists automatically on boot. |
| **Cross-Version PPO (`0xFD`) Clearer** | Pure User Mode (Built-in) | Locates `nvml.dll` in `DriverStore`, resolves `nvmlInternalGetExportTable` GUID `{6C3EFEC4-8FC9-4E6C-A327-EE696E12F7C4}` dynamically across driver versions, and verifies **`RmControl 0x2080E61E flags == 0` in memory** (proving RAM+PMU only, never SPI Flash) before clearing `0xFD`. |
| **User-Mode VBIOS Extractor** | Pure User Mode (Built-in) | Calls `NvAPI_GPU_GetVbiosImage` via `nvapi64.dll` to dump a clean bare `55 AA` stock VBIOS image without `nvflash`. |
| **`gv100vbios.sys` (`v1.2.0.0`)** | System-Start Micro-Driver (`Start=1`, auto-unloaded) | Injects verified VBIOS image into `nvlddmkm` registry read during GPU init; `AutoDisarm=1` single-shot guard; zero IOCTL, zero MMIO; passes **HVCI static PE audit** (`/GS`, `/GUARD:CF`, `/INTEGRITYCHECK`, `POOL_NX_OPTIN=1`, `0x1000` alignment, zero RWX) and WDK `InfVerif /v /u`. |
| **`gv100hbm_locked.sys` (`v1.2.0.0`)** | Demand-Start Micro-Driver (`Start=3`, auto-unloaded) | Enumerates 14 whitelisted GV100 PCI IDs and checks `PMC_BOOT_0` (`0x14000000` Volta mask); strict 35-step symmetric HBM2 PLL table (`NDIV=48..82`, `648.0–1107.0 MHz`, `13.5 MHz` step); kernel `RuntimeBootGuard` volatile lock; zero IOCTL; passes **HVCI static PE audit** and WDK `InfVerif /v /u`. |

---

## Validation Matrix & Known Boundaries

We believe in full transparency between **implemented code coverage** and **hardware-verified coverage**:

| Dimension | Implemented Scope | Hardware-Verified Status |
| :--- | :--- | :--- |
| **GV100 SKU Whitelist** | 14 GV100 / V100 PCI IDs (`1DB1`, `1DB2`, `1DB3`, `1DB4`, `1DB5`, `1DB6`, `1DB7`, `1DB8`, `1DBA`, `1DF0`, `1DF2`, `1DF5`, `1DF6`, `1D81`) | Verified on **`10DE:1DB1` (Tesla V100-SXM2-16GB)**, VBIOS `88.00.13.00.02`. Community testing welcome on PCIe / 32GB / V100S! |
| **NVIDIA Driver Compatibility** | Cross-version dynamic `nvmlInternalGetExportTable` + NvAPI query | Verified on **`NVIDIA GRID 582.78`** (Windows 11 x64). |
| **Core V/F Curve Offset** | `±500 MHz` driver range; GUI `-300 ~ +300 MHz` | • **`+150 MHz` / `+180 MHz`**: Verified safe sweet spot (`91.30 / 92.21 TF`, zero SHA-256 mismatch)<br>• **`+225 MHz` (2010 MHz cap)**: Verified on golden sample (`94.70 TF`, Time Spy `16,200`, `0/634` mismatch) — **silicon-dependent**; always test live with **Apply Now** before saving to boot! |
| **HBM2 35-Step Table** | `#1..#35` (`648.0–1107.0 MHz`, `#18` = `877.5 MHz` stock) | • **`1026.0 MHz (#29)`**: Recommended safe ceiling (`1,500` rounds / `56.7 TiB`, `0` errors)<br>• **`810.0 MHz (#13)`**: Verified Eco downclock (`808.5 GB/s`, `20` rounds `0` errors)<br>• **`1053.0 MHz (#31)`**: **Known fail point** on test unit (`FBPA 7` ECC DBE + retired page + `0x116`) |
| **HVCI (Memory Integrity)** | Static PE audit compliant | Pending runtime test once Microsoft EV Attestation Signing is completed. |

---

## Release Package Contents (`V0.3`)

```text
V0.3/
├── GV100_Tuner_Studio.exe                  # Standalone GUI + --boot-apply engine (v0.3, 10.1 MB)
├── README.md                               # English documentation (this file)
├── README_ZH.md                            # 简体中文文档
├── RELEASE_NOTES.md                        # Bilingual GitHub Release Notes
├── SHA256SUMS.txt                          # SHA-256 verification manifest for all files
├── assets/                                 # Real-hardware v0.3 GUI screenshots
│   ├── tab_tune_v03.png
│   ├── tab_vf_curve_preview_v03.png
│   └── tab_vf_curve_live225_v03.png
├── drivers/
│   ├── unsigned/                           # Clean unsigned v1.2.0.0 kernel micro-drivers (NotSigned)
│   │   ├── gv100vbios.sys / .inf
│   │   └── gv100hbm_locked.sys / .inf
│   └── attestation_cabs/                   # WDK InfVerif /v /u verified Microsoft submission CABs
│       ├── gv100vbios_attestation.cab
│       └── gv100hbm_locked_attestation.cab
└── tools/
    ├── restore_stock_env.ps1               # Complete driver/task uninstall & clean stock restore
    ├── pause_gpu_tuner.ps1                 # Lossless pause (keeps boot_profile.json) for CPU OC / maintenance
    └── resume_gpu_tuner.ps1                # One-click resume after reconnecting V100
```

> [!IMPORTANT]
> **Driver Signing Notice (`v0.3` Preview)**:  
> The binaries in `drivers/unsigned/` are **clean unsigned (`NotSigned`) builds** pending Microsoft Partner Center (EV) Attestation Signing.
> - **Preview Requirement**: Enable Windows Test Signing (`bcdedit /set testsigning on` with `Secure Boot OFF`) on a dedicated test machine, sign both `.sys` files using your own local test certificate, and import that cert into `LocalMachine\Root` and `LocalMachine\TrustedPublisher`.
> - **Never use leaked or expired third-party certificates**: They fail `Secure Boot ON` and are blacklisted by AV and kernel anti-cheat systems.

---

## Quickstart (5-Step Safe Workflow)

1. **Sign the Unsigned Micro-Drivers Locally (Preview Build)**  
   On a test-signing-enabled machine, sign `drivers/unsigned/gv100vbios.sys` and `gv100hbm_locked.sys` with your local test certificate.
2. **Launch & Dump Your Clean Stock VBIOS**  
   Extract the release archive to a local folder and run **`GV100_Tuner_Studio.exe`** (prompts UAC):
   - Go to **Devices & Drivers (`设备与驱动`)** → click **Dump Stock VBIOS (`导出本机 VBIOS`)** to save `vbios_stock_*.bin` cleanly before any modification.
   - Click **Probe PPO Resolver (`检测跨版本 PPO 解除器`)** to verify dynamic slot matching and `flags == 0` safety proof on your driver version.
3. **Install Micro-Driver Services**  
   In **Devices & Drivers**, click **Install / Update Driver Services (`安装 / 更新驱动服务`)** and point to the folder containing your signed `.sys` files.
4. **Stage Safe Quad-Unlock Boot Profile & Reboot**  
   In **Tuning (`调校`)**, choose a preset (e.g., **`★ Sweet-Spot Quad-Unlock`** `+382 / VF +150 / HBM 1026 MHz / +17%`) and click **Save for Next Boot (`保存为下次开机配置`)**. Reboot normally (avoid Fast Startup).
5. **Tune Your V/F Curve Live with Visual Feedback**  
   After rebooting, open **GV100 Tuner Studio** and verify the top-right **`● Zero-Resident (零常驻)`** pill. Switch to the **`V/F Curve (V/F 曲线)`** tab:
   - Drag the V/F offset slider or click quick chips (`+0 / +150 / +180 / +210 / +225`) while watching the 127-point curve shift relative to your `VRel` voltage wall and frequency ceiling.
   - Click **Apply Live (`立即实时应用`)** to test new offsets in 5 ms **without writing them to boot** — if pushing for `2.0 GHz` (`+210/+225`) ever triggers a TDR, a simple reboot safely resets back to your stable boot profile!

---

## Pause, Resume & Full Uninstall

- **Temporarily Pause for CPU Overclocking / Removing GPU** *(preserves all saved profiles & patched ROM)*:
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\pause_gpu_tuner.ps1"
  ```
  Re-enable after reconnecting your V100:
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\resume_gpu_tuner.ps1"
  ```
- **Revert to Stock Clocks / Power**: Open GUI → click **Restore Factory Default (`恢复原厂默认`)** → Reboot.
- **Complete Uninstall & Clean OS Restore**: Open GUI → **Devices & Drivers** → **Uninstall Drivers & Boot Task**, or run in an Administrator PowerShell:
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\restore_stock_env.ps1" -DisableTestSigning
  ```

---

## Risks & Disclaimer

1. **Hardware & Silicon Safety**: Even without SPI Flash writes, pushing clocks or power beyond verified bounds (`Core Cap > +382 MHz`, `V/F > +180 MHz`, `HBM2 > 1026 MHz`, `Power > +17%`) can cause ECC DBEs, permanent HBM2 retired pages, silent compute errors, `0x116` BSODs, or VRM/adapter overheating. **Always keep `ECC = Enabled`** and verify stability with bit-exact workloads before saving aggressive V/F offsets to boot.
2. **Anti-Cheat Warning**: Do **not** launch kernel anti-cheat games (BattlEye, EAC, Vanguard, etc.) while `testsigning on` or unsigned/test-signed drivers are configured on your system.
3. **Bug Reports & Community Testing**: If testing on other GV100 SKUs (SXM2-32GB, PCIe-16/32GB, V100S) or newer driver branches, please attach `boot_profile.json`, `boot_apply_receipt.json`, and the GUI **Logs** tab output in a GitHub Issue.

---

## Changelog

### `v0.3` (2026-12-09 · Quad-Unlock + Real-Time V/F Curve Graph)
- **Dedicated Peer `V/F Curve` Tab & Live 127-Point Hardware Graph**
  - Promoted V/F curve tuning to a first-class top-level tab alongside **Tuning**, **Devices & Drivers**, and **Logs** (`Tuning` streamlined back to 3 spacious boot-apply sliders + one-click shortcut to the V/F graph).
  - Implemented `VfCurveCanvas` plotting all **127 real hardware V/F points** (`NvAPI 0x21537AD4`, `450–1237.5 mV` in `6.25 mV` steps) with stock dashed baseline, active cyan hardware curve, synchronous live-drag preview curve, temperature-aware `VRel` voltage wall line, frequency cap line, live `(VDDC, SM)` operating indicator, interactive hover crosshair tooltip, and `Active Zone (550–1150 mV)` / `Full Range (450–1250 mV)` toggle.
  - Added quick offset chips (`+0 / +150 / +180 / +210 / +225`), one-click live zero reset, and direct boot-profile sync button.
- **2.0 GHz+ Breakthrough Verification**
  - Verified **`2010 MHz` Cap + `+225 MHz` V/F Offset + `1026 MHz` HBM2 + `351 W`** on test sample (`ECC=Enabled`): **`94.70 TFLOPS`** Tensor (`0.2808 TF/W`), **`19.68 TFLOPS`** FP32, **`~16,200`** Time Spy Graphics, `0/634` SHA-256 mismatches, `0/0` ECC errors.
- **Maintenance Utilities**
  - Bundled lossless [pause_gpu_tuner.ps1](tools/pause_gpu_tuner.ps1) and [resume_gpu_tuner.ps1](tools/resume_gpu_tuner.ps1) for safe CPU overclocking / hardware disconnects without losing saved GPU profiles.

### `v0.2` (2026-12-06 · Plan A V/F Curve Offset Integration)
- Added **Plan A** 4-byte `BIT_C[2]` (`CLK_DOMAIN 3.0`) GPCCLK `[-500, +500] MHz` V/F offset unlock to the dynamic VBIOS patcher.
- Added pure user-mode `vf_controller.py` (`NvAPI_GPU_SetPstates20 0x0F4DAE6B`, live VDDC `0x465F9BCF`, PerfCap `0x3D358A0C`) and Step 4 startup auto-apply in `--boot-apply`.
- Verified **`92.21 TFLOPS`** Tensor / **`19.11 TFLOPS`** FP32 at `1912 MHz / +180 MHz / 350 W` with zero SHA-256 or ECC errors.

### `v0.1` (2026-12-04 · Initial Internal Preview)
- Initial portable `GV100_Tuner_Studio.exe` with 3-axis RAM-only unlock (Core Cap `±500 MHz`, HBM2 35-step `648–1107 MHz`, Power `±33%` + cross-version RAM-only PPO `0xFD` clearer), user-mode VBIOS extractor, HVCI-audited `v1.2.0.0` micro-drivers (`gv100vbios.sys` & `gv100hbm_locked.sys`), and 44.55-minute thermal steady-state + Eco efficiency validation.

---

## References & Acknowledgments

This project builds upon hardware documentation, reverse-engineering research, and open-source methodology from the GPU research community. We gratefully acknowledge the following upstream projects:

| Project / Resource | Contribution & Reference Role |
| :--- | :--- |
| **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)** *(MIT License)* | GV100 HBM2 BAR0 PLL register map (`0x98BC98` multicast write, `0x988000..0x98C000` read-forbidden window, per-partition `CFG/COEFF`, `f = 27 × NDIV / (MDIV × PLDIV)`), 36-bit DRAM cycle counter metering (`0x130000`), and the survey → program → lock-wait → rollback sequence that directly informed `gv100hbm_locked.sys`. |
| **[scvxzf1/v100-vbios-research](https://github.com/scvxzf1/v100-vbios-research)** | Foundational Tesla V100-SXM2-16GB RAM-only VBIOS override research, NVIDIA BIT table analysis (`BIT_P` / `BIT_C`), `1785 MHz` `VRel` ceiling findings, and `350 W` power-table unlocking baseline on R580 drivers. |
| **[xmm2333/Tesla-v100-vbios-research](https://github.com/xmm2333/Tesla-v100-vbios-research)** | Pioneering Windows V100 VBIOS research that documented silent GEMM math corruption under unstable V/F parameters, directly motivating our 327,680-thread deterministic SHA-256 verification gate (`exp_b3_core_verify.py`). |
| **[Panchovix/nvidia-windows-vbios-vix-loader](https://github.com/Panchovix/nvidia-windows-vbios-vix-loader)** & **[nvidia-vbios-vix-editor](https://github.com/Panchovix/nvidia-vbios-vix-editor)** | Zero-flash Windows registry VBIOS injection paradigm and VBIOS table editing workflow that inspired the zero-IOCTL, HVCI-hardened `gv100vbios.sys` micro-driver and dynamic BIT patcher. |
| **[NVIDIA/open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules)** & **[NVIDIA/open-gpu-doc](https://github.com/NVIDIA/open-gpu-doc)** | Official open-source RM headers (`VFE 3.0`, `CLK_DOMAIN 3.0`, `CLK_PROG 1.0`, `VOLT_RAIL`, `PWR_POLICY`, `RmControl 0x2080E61E`) and GV100 PRI register manuals used to verify our dynamic BIT parser, `VRel(T)` derivation, and Plan A 4-byte V/F unlock. |
| **[1CatAI — V100 Overclocking Results](https://1catai.com/results/v100-overclock/)** | Multi-node (24-GPU / 6-host) V100 HBM2 overclocking empirical dataset (`1026–1107 MHz` across 16GB/32GB V100s) and cross-card stability reference. |
| **[cachenetics/170tune](https://github.com/cachenetics/170tune)** | Inspired the `hbm-gate` 7-pattern + Rowhammer bit-exact VRAM certification gate and deterministic 1-bit fault-injection self-test design. |
| **[duggasco/CMP100-210](https://github.com/duggasco/CMP100-210)** | Volta GV100 architecture firmware/hardware behavior and memory/PLL unlock notes. |
| **[QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)** & **[pigeon-labs-stack/v100-sxm2-reference](https://github.com/pigeon-labs-stack/v100-sxm2-reference)** | GV100 `v100_hbm_ndiv` / `NV_THERM_VID0_PWM_1` L3 PLM documentation and V100 SXM2 800-pin power / SMBus / `PWR_BRK` hardware carrier reference. |
| **[physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)** | Pre-boot UEFI DXE GPU unlocking architecture studied during Phase C1 feasibility evaluation prior to standardizing on Windows zero-resident micro-drivers. |
| **[GamersNexus — NVIDIA TITAN V Overclocking Analysis](https://gamersnexus.net/guides/3172-nvidia-titana-v-gpu-core-vs-hbm2-memory-overclocking)** | Real-world GV100 (TITAN V) hardware VDDC vs. V/F curve offset measurements that helped prove V100's `1785 MHz` `VRel` cap could be surpassed via V/F shifting without overvolting. |

---

## Development & AI Collaboration Credits

**GV100 Tuner Studio** was co-developed by the project maintainer alongside AI-assisted systems research and engineering:

- **Project Lead & Maintainer**: Defined project goals, safety boundaries, and product direction; built and maintained the physical V100-SXM2 testbench; executed all real-hardware reboots, thermal/power monitoring, 3DMark Time Spy runs, real-world gaming tests, and UI/UX acceptance reviews.
- **Lead AI Co-Developer — Antigravity (Google DeepMind / Gemini)**:
  - **Reverse Engineering & Quad-Unlock Breakthroughs**: Analyzed `nvlddmkm` `WAR1` power clamping (`CL <= 0x015A30DD`), isolated the physical InfoROM `PPO (0xFD)` 300 W client lock, engineered the cross-driver-version pure-RAM `nvmlInternalGetExportTable` (`RmControl 0x2080E61E`, dynamic `flags == 0` proof) PPO clearer, and derived the GV100 `VRel(T)` voltage wall and Plan A 4-byte `BIT_C[2]` GPCCLK `±500 MHz` V/F curve unlock.
  - **Anti-BYOVD Kernel Micro-Drivers (`v1.2.0.0`)**: Designed, implemented, and statically audited the zero-IOCTL, HVCI-compliant `gv100vbios.sys` (14-SKU whitelist, built-in PCI Option ROM checksum validation, `AutoDisarm=1`) and `gv100hbm_locked.sys` (14-SKU + `PMC_BOOT_0` validation, 35-step symmetric HBM2 table, `REG_OPTION_VOLATILE` once-per-boot lock, ephemeral BAR0 mapping) along with WDK `InfVerif /v /u` Attestation CAB packaging.
  - **Desktop Studio & Automation (`v0.1` → `v0.3`)**: Built the standalone `GV100_Tuner_Studio.exe` desktop suite, dynamic zero-hardcoded-offset BIT VBIOS patcher, pure user-mode NvAPI VBIOS extractor, real-time 127-point hardware `VfCurveCanvas` and NvAPI V/F controller, self-contained `--boot-apply` zero-resident startup engine, and lossless pause/resume/restore scripts.
  - **Deterministic Verification Suite**: Implemented `exp_b3_core_verify.py` (327,680-thread SHA-256 bit-exact Tensor/FP32 verification), `exp_a_hbm_gate.py` (1-bit fault-injection + 7-pattern/Rowhammer VRAM gate), and `exp_sweetspot_soak.py` (44.55-minute continuous thermal-soak validator).
- **AI Research & Technical Review — OpenAI Codex**:
  - **Prior-Art Survey & Test Methodology**: Compiled Volta/professional GPU unlock references and designed the staged single-axis → combined-load → rollback validation plan (coordinated via local MCP mailbox).
  - **Release Evidence & Integrity Audit**: Cross-checked experiment logs, driver/CAB SHA-256 checksums, UEFI feasibility scope, static vs. runtime HVCI boundaries, and `1053 MHz` ECC failure gating.
- **Early Prototyping & Independent Review — DeepSeek**:
  - **Early Windows HBM2 PoC & Boundary Discovery**: Built an early WDM prototype (`gv100hbm.sys`) validating `0x98BC98` multicast writes, 16-partition PLL readback, and 36-bit DRAM counter metering; ruled out user-mode BAR0 mapping and direct R580 registry VBIOS persistence, clarifying the need for the `gv100vbios.sys` boot-injection architecture.
  - **Candidate Tooling & Independent Report Audit**: Authored early offline VBIOS candidate/readback utilities (`build_vbios_candidates.py`, `dump_running_vbios.py`, PTX load scripts) and reviewed the `2026-12-02` report—flagging the `350 W` soft-vs-enforced limit divergence (later resolved by the PPO `0xFD` clearer) and strict `ECC=Enabled` certification criteria.
