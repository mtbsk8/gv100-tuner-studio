<div align="center">

# GV100 Tuner Studio (`v0.4`)

**RAM-Only Quad-Unlock & Real-Time V/F Curve Suite for NVIDIA GV100 / Tesla V100 on Windows**

[![Language](https://img.shields.io/badge/Language-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-2F81F7)](#)
[![Release](https://img.shields.io/badge/Release-v0.4-2EA043)](#changelog)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6)](#)
[![Architecture](https://img.shields.io/badge/GPU-NVIDIA%20Volta%20GV100%20(Single%2FMulti--GPU)-76B900)](#validation-matrix--known-boundaries)
[![SPI Flash](https://img.shields.io/badge/SPI%20Flash-Zero%20Write%20(100%25%20RAM--Only)-success)](#architecture--security-design)
[![Anti-Cheat Friendly](https://img.shields.io/badge/3--Axis%20Mode-Zero%20Driver%20%2F%20No%20Test--Signing-informational)](#quickstart-two-tier-workflow)

**English** | **[简体中文](README_ZH.md)**

*Core Boost Cap `±500 MHz` · Real-Time V/F Curve Offset `±300 MHz` (Hardware 127-pt Graph) · Power Limit `±33%` (with RAM-Only InfoROM PPO `0xFD` Clearer) · HBM2 35-Step Whitelist (`648–1107 MHz`)*

</div>

---

## Screenshots (`v0.4`)

<p align="center">
  <img src="assets/quickstart_v04.png" alt="First-Launch 3-Step Out-of-the-Box QuickStart Modal" width="76%" />
  <br />
  <em><b>NEW · First-Launch 3-Step Out-of-the-Box QuickStart</b>: Automatically locks onto your V100 (skipping display GPUs), dumps a clean stock VBIOS backup, checks your active injection channel, and offers one-click staging of the driverless Gaming 3-Axis preset.</em>
</p>

<p align="center">
  <img src="assets/tab_tune_v04.png" alt="Tuning Workbench Tab" width="92%" />
  <br />
  <em><b>Tuning Workbench</b>: Target GPU PCI BDF switcher, <code>? Guide</code> shortcut, 4 tiered presets (Stock / ★ Gaming Driverless 3-Axis / Research Full 4-Axis / Eco Driverless), plus GRID-aware Hot-Reload and Read-Only Meter buttons.</em>
</p>

<p align="center">
  <img src="assets/tab_vf_curve_v04.png" alt="V/F Curve Editor Tab with Live 127-Point Hardware Graph" width="92%" />
  <br />
  <em><b>V/F Curve Tab</b>: Live 127-point hardware curve (NvAPI <code>0x21537AD4</code>), stock vs. active vs. draft preview curves, temperature-aware <code>VRel</code> voltage wall, and interactive hover crosshair inspector.</em>
</p>

<p align="center">
  <img src="assets/tab_hw_v04.png" alt="Devices & Drivers Tab with Multi-GPU Table and Channel Switcher" width="92%" />
  <br />
  <em><b>Devices &amp; Drivers Tab</b>: Dual VBIOS injection channel switcher (Native Class Key vs. <code>gv100vbios.sys</code>), Multi-V100 sync toggle, driver-reinstall drift detector, and clickable detected NVIDIA GPU table.</em>
</p>

---

## Why GV100 Tuner Studio?

NVIDIA Tesla V100 (Volta / GV100 — 5,120 CUDA cores, 640 Tensor cores, 4096-bit HBM2) is a powerhouse silicon that suffers from **four firmware/driver locks** on Windows:

1. **Core Boost Cap (`1530 MHz`)**: Factory VPState / P0 / `clkprog` caps prevent GPCCLK from scaling beyond `1530 MHz` (Apps `1312 MHz`).
2. **Locked V/F Curve & `1785 MHz` `VRel` Wall**: Even after raising the boost cap to `1912 MHz`, V100 stalls around `~1785 MHz` with `PerfCap = VRel`. Reverse-engineering the GV100 VBIOS (`VOLT_RAIL P[26]`, `VFE equ[0]`, `CLK_DOMAIN C[2]`) proved that V100 enforces a reliability voltage wall of $V_{\mathrm{Rel}}(T) = \operatorname{clamp}(1139.84375 - 1.09375 \cdot T,\ 1025.0,\ 1068.75)\ \text{mV}$ while locking `CLK_DOMAIN[0]` GPCCLK `freqDeltaMin/Max` to `[0, 0]`. Patching just those 4 bytes in RAM unlocks full `±500 MHz` NvAPI / Afterburner V/F curve shifting — letting V100 exceed **`2.0 GHz`** inside stock `1.068 V` without overvolting!
3. **Two-Tier Power Limit (`300 W` Lock)**: Older VBIOS revisions trigger `nvlddmkm`'s `WAR1` `300 W` clamp (`CL <= 0x015A30DD`), and decommissioned datacenter SXM2 cards often carry a persistent InfoROM `PPO` (`0xFD`) `300 W` client cap written by a previous BMC/OOB controller.
4. **Locked HBM2 Memory Clocks (`877.5 MHz`)**: NVIDIA exposes no HBM2 OC API on V100, and repeated hot-switching on Windows risks HBM2 desync and uncorrectable ECC DBE.

**GV100 Tuner Studio `v0.4`** unlocks all four with a **100% reversible, zero-SPI-flash, two-tier** workflow:

- **Zero Physical SPI Flash Writes**: Every VBIOS override, PPO clear, V/F offset, and HBM2 frequency step stays strictly in volatile memory or Windows registry. Reverting to stock or cold-power-cycling restores factory hardware state 100%.
- **Anti-Cheat Friendly 3-Axis Mode (`v0.4` Default — Zero Driver, Zero Test-Signing)**: Core Cap + Power Limit + Plan A V/F Curve Unlock now default to Windows' native `Control\Class\{4d36e968-...}\000X\vbios` registry channel. **No third-party `.sys` driver and no `testsigning on` required**, keeping Secure Boot, HVCI, and BattlEye / EAC anti-cheat games intact — plus ~3-second **`pnputil` Hot-Reload (no reboot)** on consumer/modded WDDM drivers.
- **Full 4-Axis Mode with Zero Resident Drivers**: When overclocking HBM2 (4th axis) or running on hosts with shutdown `pnputil /remove-device` scripts, both anti-BYOVD micro-drivers (`gv100vbios.sys` and `gv100hbm_locked.sys`) execute once at startup via `GV100_Tuner_Studio.exe --boot-apply` and are immediately `sc stop`-unloaded from kernel memory.
- **Universal Multi-Segment VBIOS Engine & Heterogeneous Multi-GPU Isolation**: Full `55AA/PCIR` + `VN/NPDS` chain walker natively supports `88.00.13.00.02`, `88.00.4F.00.09`, and arbitrary standard GV100 ROM layouts; every subsystem targets whitelisted V100s strictly by PCI BDF, safely skipping consumer display GPUs (e.g., GTX 960 + 2× V100 dual-driver hosts).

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
> **Why V/F Curve Shifting Improves Both Speed and Efficiency**: Moving from `1912 / 350 W / VF +0` (`85.57 TFLOPS`) to `2010 / 351 W / VF +225` (`94.70 TFLOPS`) adds **`+9.13 TFLOPS` (+10.7%) at the exact same ~338 W power envelope**, delivering higher SM clocks at lower voltage before hitting the power wall. Community testing in Time Spy and PUBG also confirmed strong real-world core clock gains using just the driverless 3-axis mode (`HBM2` left at stock `877.5 MHz`).

---

## Architecture & Security Design

| Component | Layer | Responsibility & Security Properties |
| :--- | :--- | :--- |
| **`GV100_Tuner_Studio.exe`** | Portable GUI + Headless Boot Engine (`--boot-apply`) | Single-file dark HiDPI app (no Python required). Houses 4 peer tabs (**Tuning**, **V/F Curve**, **Devices & Drivers**, **Logs**), a first-launch **3-Step QuickStart modal**, multi-GPU PCI BDF selector, dual VBIOS channel switcher, driver-reinstall drift detector, GRID hot-reload safety guard, and hang-proof bounded `--boot-apply` execution. |
| **Universal Chain-Walking BIT VBIOS Patcher** | Pure User Mode (Built-in) | Walks the entire `55AA/PCIR` + `VN/NPDS (ct=0xE0)` segment chain with zero hardcoded segment sizes and strict coverage verification; dynamically parses `BIT['i']`, `BIT_P[0/11/14/15]`, `BIT_C[2/3/6]`, logs a transparent BIT table changelog (Core Cap `±500 MHz` + `clkprog`, Power `±33%` + `WAR1 bypass`, Plan A `BIT_C[2]` 4-byte `±500 MHz` V/F unlock), and bounds-checks OEM `tgp_index`. |
| **Native Class-Key & Hot-Reload Engine** | Pure User Mode (Built-in, Default) | Maps `Enum\PCI` ↔ `Control\Class\{4d36e968-...}\000X` per V100 BDF to persist `vbios` with zero kernel drivers; supports ~3s `pnputil /restart-device` hot-reload/rollback on consumer/modded WDDM drivers while automatically blocking official NVIDIA GRID drivers (`nvgrid*.cat`/`nvdm*.cat`) to prevent Code 31. |
| **Multi-GPU NvAPI V/F Curve Controller** | Pure User Mode (Built-in) | Matches each target V100 by PCI Bus/Slot (never hitting display GPUs at index 0); reads all 127 hardware V/F points (`0x21537AD4`), live VDDC (`0x465F9BCF`), and PerfCap (`0x3D358A0C`); applies live V/F offsets in ~5 ms with optional multi-V100 sync. |
| **Cross-Version Multi-GPU PPO (`0xFD`) Clearer** | Pure User Mode (Built-in) | Handles dual-driver `nvml.dll` hosts cleanly, resolves `nvmlInternalGetExportTable` dynamically, binds by PCI BDF, and proves **`RmControl 0x2080E61E flags == 0` in memory** (RAM+PMU only, never SPI Flash) before clearing `0xFD`. |
| **Multi-GPU User-Mode VBIOS Extractor** | Pure User Mode (Built-in) | Auto-runs on first launch per V100 BDF via `NvAPI_GPU_GetVbiosImage`, dumping a clean bare `55 AA` stock VBIOS backup without `nvflash`. |
| **`gv100vbios.sys` (`v1.2.0.0`)** | Optional System-Start Micro-Driver (`Start=1`, auto-unloaded) | Optional fallback for hosts running shutdown `pnputil /remove-device` scripts or wanting Safe Mode auto-bypass; `AutoDisarm` guard (multi-GPU aware); zero IOCTL, zero MMIO; passes **HVCI static PE audit** and WDK `InfVerif /v /u`. |
| **`gv100hbm_locked.sys` (`v1.2.0.0`)** | Optional Demand-Start Micro-Driver (`Start=3`, auto-unloaded) | Required only for 4th-axis HBM2 overclocking; checks 14 whitelisted GV100 PCI IDs + `PMC_BOOT_0` (`0x14000000`); strict 35-step symmetric HBM2 PLL table (`648.0–1107.0 MHz`); volatile `RuntimeBootGuard` once-per-boot lock (with `MeteredThisBoot` flag preventing stale frequency readings across reboots); zero IOCTL; passes **HVCI static PE audit** and WDK `InfVerif /v /u`. |

---

## Validation Matrix & Known Boundaries

We maintain full transparency between **implemented code coverage** and **hardware-verified coverage**:

| Dimension | Implemented Scope | Hardware-Verified Status |
| :--- | :--- | :--- |
| **GV100 SKUs & Multi-GPU** | 14 GV100 / V100 PCI IDs (`1DB1`, `1DB2`, `1DB3`, `1DB4`, `1DB5`, `1DB6`, `1DB7`, `1DB8`, `1DBA`, `1DF0`, `1DF2`, `1DF5`, `1DF6`, `1D81`) + heterogeneous multi-GPU coexistence | • Fully hardware-verified on **`10DE:1DB1` (Tesla V100-SXM2-16GB)**<br>• Dual-driver multi-GPU pipeline fixed & regression-tested against community **`GTX 960 display + 2× V100`** topology. Community testing welcome on PCIe / 32GB / V100S! |
| **VBIOS Compatibility** | Dynamic multi-segment `55AA/PCIR` + `VN/NPDS` chain walker & BIT parser (zero hardcoded offsets/sizes) | • **`88.00.13.00.02`** (323,584 B): Hardware-verified across all 4 axes<br>• **`88.00.4F.00.09`** (327,680 B): **100% bit-exact (327,680 / 327,680 bytes, 0 diffs)** verified against real community stock & booted patched ROMs<br>• Other standard GV100 BIT VBIOS revisions supported automatically with full pre-save checksum validation |
| **Driver Branches & Hot-Reload** | Cross-version NVML/NvAPI + `InfPath`/`CatalogFile` branch classifier | • **`NVIDIA GRID 582.78`** (`nvgridsw.CAT`, Win11 x64): Full 4-axis hardware-verified; **`pnputil /restart-device` hot-reload is NOT supported by GRID drivers** (triggers `DxgKrnl Event 456` / Code 31) — automatically blocked in `v0.4`; use normal reboot<br>• **Consumer / Modded WDDM drivers (e.g., RainCandy RTCSE 582.41)**: Community hardware-verified for native Class-key writes & 2–3s `pnputil` hot-reload / rollback |
| **Core V/F Curve Offset** | `±500 MHz` driver range; GUI `-300 ~ +300 MHz` | • **`+150 MHz` / `+180 MHz`**: Verified safe sweet spot (`91.30 / 92.21 TF`, zero SHA-256 mismatch)<br>• **`+225 MHz` (2010 MHz cap)**: Verified on golden sample (`94.70 TF`, Time Spy `16,200`, `0/634` mismatch) — **silicon-dependent**; always test live with **Apply Live** before saving! |
| **HBM2 35-Step Table** | `#1..#35` (`648.0–1107.0 MHz`, `#18` = `877.5 MHz` stock) | • **`1026.0 MHz (#29)`**: Recommended safe ceiling (`1,500` rounds / `56.7 TiB`, `0` errors)<br>• **`810.0 MHz (#13)`**: Verified Eco downclock (`808.5 GB/s`, `20` rounds `0` errors)<br>• **`1053.0 MHz (#31)`**: **Known fail point** on test unit (`FBPA 7` ECC DBE + retired page + `0x116`) |
| **HVCI & Secure Boot** | Static PE audit compliant; **3-Axis Driverless Mode is fully compatible with Secure Boot ON & HVCI ON** | Runtime HVCI testing for optional HBM2 micro-driver pending Microsoft EV Attestation Signing; 3-Axis Native Class-Key mode works today with `Secure Boot ON + HVCI ON`. |

---

## Release Package Contents (`V0.4`)

```text
V0.4/
├── GV100_Tuner_Studio.exe                  # Standalone GUI + --boot-apply engine (v0.4, 10.2 MB)
├── README.md                               # English documentation (this file)
├── README_ZH.md                            # 简体中文文档
├── RELEASE_NOTES.md                        # Bilingual GitHub Release Notes
├── SHA256SUMS.txt                          # SHA-256 verification manifest for all files
├── assets/                                 # Real-hardware v0.4 GUI screenshots
│   ├── quickstart_v04.png
│   ├── tab_tune_v04.png
│   ├── tab_vf_curve_v04.png
│   └── tab_hw_v04.png
├── drivers/                                # Optional: ONLY needed for 4th-axis HBM2 OC or shutdown-remove scripts
│   ├── unsigned/                           # Clean unsigned v1.2.0.0 kernel micro-drivers (NotSigned)
│   │   ├── gv100vbios.sys / .inf
│   │   └── gv100hbm_locked.sys / .inf
│   └── attestation_cabs/                   # WDK InfVerif /v /u verified Microsoft submission CABs
│       ├── gv100vbios_attestation.cab
│       └── gv100hbm_locked_attestation.cab
└── tools/
    ├── restore_stock_env.ps1               # Uninstalls drivers/tasks/Class keys & restores ECC on V100s only
    ├── pause_gpu_tuner.ps1                 # Lossless pause (keeps boot_profile.json) for CPU OC / maintenance
    └── resume_gpu_tuner.ps1                # One-click resume after reconnecting V100
```

> [!IMPORTANT]
> **Driverless Mode vs. Optional Micro-Driver Signing**:  
> - **Gaming / Daily 3-Axis Mode (Core Cap + Power + V/F Curve)**: **You do NOT need `drivers/` or `testsigning on`!** Just extract and double-click `GV100_Tuner_Studio.exe`.  
> - **Optional 4th-Axis HBM2 OC (`gv100hbm_locked.sys`) or Micro-Driver Channel (`gv100vbios.sys`)**: Binaries in `drivers/unsigned/` are clean unsigned (`NotSigned`) builds pending Microsoft EV Attestation Signing. Sign locally with your own test certificate only on a dedicated `testsigning on` machine; never use leaked certificates and never launch kernel anti-cheat games with `testsigning on`.

---

## Quickstart (Two-Tier Workflow)

### Mode A (Recommended · Gaming / Daily Driverless 3-Axis Mode)

Best for gamers and everyday users: **Zero custom kernel drivers, no `testsigning`, anti-cheat safe**.

1. **Launch & Auto-Check**  
   Extract the archive and double-click **`GV100_Tuner_Studio.exe`** (prompts UAC). On first launch, the **3-Step QuickStart modal** automatically locks onto your V100 (skipping any display GPU) and dumps a clean stock `vbios_stock_*.bin` backup.
2. **Apply Preset & Activate**  
   Click **Apply "Gaming Driverless (3-Axis)" Preset** (`+382 MHz` Core / `+150 MHz` V/F / `+17%` Power / stock `877.5 MHz` HBM2) → click **Save Configuration** (writes native `Class\...\vbios`):
   - **Consumer / Modded WDDM drivers (e.g., RainCandy 582.41)**: Click **Hot-Reload (No Reboot)** to activate in ~2–3 seconds (brief screen flicker if attached to a display; seamless on compute-only cards).
   - **Official NVIDIA GRID drivers (e.g., 582.78)**: Hot-reload is automatically guarded; perform a normal Windows **Restart** (do not use Fast Startup Shut Down).
3. **Tune V/F Live & Instant Rollback**  
   Open the **`V/F Curve`** tab to test offsets live in ~5 ms with the 127-point hardware graph. Click **Restore Factory Default** anytime to revert cleanly.

> [!NOTE]
> **After Updating or Reinstalling NVIDIA Drivers**: Reinstalling drivers clears the `Class\...\vbios` key. `v0.4` automatically detects this drift at startup and offers a **one-click reapply** banner in **Devices & Drivers**.

### Mode B (Advanced · Full 4-Axis Research / Benchmark Mode with HBM2 OC)

For users who want **`1,034 GB/s` HBM2 overclocking** or hosts running **shutdown `pnputil /remove-device` scripts**:

1. On a `testsigning on` test machine, sign `drivers/unsigned/gv100hbm_locked.sys` (and optionally `gv100vbios.sys`) with your local test certificate.
2. Open **GV100 Tuner Studio** → **Devices & Drivers** → click **Install / Update Driver Services** (auto-discovers local `drivers/` folders).
3. Switch to **Tuning** → pick **`Research Full (4-Axis + HBM2)`** (`+382 / VF +150 / HBM 1026 MHz / +17%`) → click **Save Configuration** → **Restart Windows normally** (avoid Fast Startup).
4. After reboot, verify **`● Zero-Resident`** in the top bar and read your live HBM2 frequency from the **`HBM2 Measured`** KPI card (hardware cycle counter, whereas `nvidia-smi` always reports the static `877 MHz` VBIOS table value).

---

## Maintenance, Recovery & Full Uninstall

- **Temporarily Pause for CPU Overclocking / Removing GPU** *(preserves all saved profiles & patched ROM)*:
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\pause_gpu_tuner.ps1"
  ```
  Re-enable after reconnecting your V100:
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\resume_gpu_tuner.ps1"
  ```
- **Revert to Stock Clocks / Power**: Open GUI → click **Restore Factory Default** → Hot-Reload (consumer WDDM) or Restart (GRID / HBM2).
- **Complete Uninstall & Clean OS Restore** *(v0.4 scopes ECC restore strictly to whitelisted V100s, never touching consumer display GPUs)*:
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\restore_stock_env.ps1" -DisableTestSigning
  ```
- **Cold-Power-Cycle Recovery (Half-Initialized / NVML `Not Found`)**:  
  Because physical SPI Flash is never touched, if extreme settings ever leave the GPU half-initialized or unenumerated by NVML, simply **Shut Down completely → unplug AC power for 30 seconds to drain capacitors → power back on** to return 100% to factory state.
- **Windows Fast Startup Notice**: Always use **Restart** (not Shut Down) when applying VBIOS or HBM2 boot changes, or disable Fast Startup (`powercfg /h off`). `v0.4` automatically warns when `HiberbootEnabled=1` is detected.

---

## Changelog

### `v0.4` (2026-12-11 · Multi-GPU + Universal 4F/BIT + Native Class Key + 3-Step QuickStart)
- **Universal Multi-Segment VBIOS Checksum Engine (`88.00.4F.00.09` Fixed)**
  - Rewrote `vbios_patcher.py` with a full `55AA/PCIR` + `VN/NPDS (ct=0xE0)` chain walker and segment-coverage verifier (removing the hardcoded `0x1E400` length), fixing missing secondary checksums (e.g., `0x3DDFF`) on `88.00.4F.00.09` and other newer GV100 ROMs.
  - Achieved **100% bit-exact parity (327,680 / 327,680 bytes, 0 diffs)** against real community-dumped stock & booted `88.00.4F.00.09` ROMs; added OEM `tgp_index` bounds protection and a human-readable BIT table changelog (`BIT_C[2]` 4-byte V/F unlock, VPState/P0/TGP, `clkprog`).
- **Two-Tier Product Split & Native `Class`-Key Driverless Channel**
  - Separated **★ Gaming Driverless (3-Axis: Core + Power + V/F)** (zero kernel drivers, no `testsigning`, BattlEye/EAC safe) from **Research Full (4-Axis + HBM2)** with a redesigned 4-preset bar.
  - Defaults fresh systems to Windows' native `Control\Class\{4d36e968-...}\000X\vbios` channel while seamlessly preserving `gv100vbios.sys` on hosts that already use it (e.g., shutdown `pnputil /remove-device` workflows).
  - Added ~3s **`Hot-Reload (No Reboot)`** (`pnputil /restart-device`) for consumer/modded WDDM drivers with automatic hard safety guards blocking official NVIDIA GRID drivers (`nvgrid*.cat`/`nvdm*.cat`, preventing `DxgKrnl Event 456` / Code 31) and active HBM2 sessions.
  - Added **driver-reinstall Class-key drift detection** with a one-click reapply banner.
- **Heterogeneous Multi-GPU & Dual-Driver Isolation**
  - Upgraded NVML dual-driver loader, NvAPI V/F controller, PPO clearer, VBIOS extractor, Class-key mapper, and `restore_stock_env.ps1` to bind strictly by PCI BDF to whitelisted V100s — safely skipping consumer display GPUs (e.g., GTX 960 + 2× V100) and fixing an `nvmlShutdown()` handle leak.
  - Added a header **Target GPU selector**, **Multi-V100 sync toggle**, and a clickable **Detected NVIDIA GPUs** table.
- **Out-of-the-Box UX & Reliability Hardening**
  - Added first-launch **3-Step QuickStart modal** (plus persistent `? Guide` button), automatic stock VBIOS backup on first run, and local `drivers/` auto-discovery.
  - Hardened `--boot-apply` with 10s bounded probes, a 180s watchdog, and a 5-minute Task Scheduler limit to eliminate startup hangs.
  - Fixed stale `MeasuredKHz` across reboots via volatile `RuntimeBootGuard\MeteredThisBoot` and pre-start HBM diagnostic cleanup; added telemetry guards (hotspot hint at `≥70 °C` core, prominent `ECC OFF` alert, Fast Startup warning, and 30s cold-power-cycle recovery guidance).

### `v0.3` (2026-12-09 · Quad-Unlock + Real-Time V/F Curve Graph)
- Promoted **V/F Curve** to a dedicated peer tab with `VfCurveCanvas` plotting all 127 real hardware V/F points (`NvAPI 0x21537AD4`), temperature-aware `VRel` wall, live `(VDDC, SM)` dot, interactive hover crosshair, and quick offset chips.
- Verified `2010 MHz` Cap + `+225 MHz` V/F + `1026 MHz` HBM2 + `351 W`: **`94.70 TFLOPS`** Tensor, **`19.68 TFLOPS`** FP32, **`~16,200`** Time Spy Graphics, `0/634` SHA-256 mismatches, `0/0` ECC.
- Bundled lossless [pause_gpu_tuner.ps1](tools/pause_gpu_tuner.ps1) and [resume_gpu_tuner.ps1](tools/resume_gpu_tuner.ps1).

### `v0.2` (2026-12-06 · Plan A V/F Curve Offset Integration)
- Added **Plan A** 4-byte `BIT_C[2]` GPCCLK `[-500, +500] MHz` V/F offset unlock, pure user-mode `vf_controller.py`, and `--boot-apply` Step 4 auto-apply (`92.21 TFLOPS` Tensor / `19.11 TFLOPS` FP32 at `1912 MHz / +180 MHz / 350 W`).

### `v0.1` (2026-12-04 · Initial Internal Preview)
- Initial portable `GV100_Tuner_Studio.exe` with 3-axis RAM-only unlock (Core Cap, HBM2 35-step, Power + RAM-only PPO `0xFD` clearer), user-mode VBIOS extractor, HVCI-audited `v1.2.0.0` micro-drivers, and 44.55-minute thermal steady-state + Eco validation.

---

## Risks & Disclaimer

1. **Hardware, Hotspot & Silicon Safety**: Even without SPI Flash writes, pushing clocks or power beyond verified bounds (`Core Cap > +382 MHz`, `V/F > +180 MHz`, `HBM2 > 1026 MHz`, `Power > +17%`) can cause ECC DBEs, permanent HBM2 retired pages, silent compute errors, `0x116` BSODs, or VRM/adapter overheating. **Always keep `ECC = Enabled`** (no error telemetry is logged when ECC is off) and note that ~`70 °C` core temperature can correspond to ~`85 °C` hotspot near thermal throttle.
2. **Anti-Cheat Warning**: The driverless 3-Axis Native Class-Key mode uses zero custom kernel drivers and requires no `testsigning`. However, if you enable `testsigning on` for 4th-axis HBM2 overclocking, **never** launch kernel anti-cheat games (BattlEye, EAC, Vanguard, etc.) in that configuration.
3. **Bug Reports & Community Testing**: If testing on other GV100 SKUs (SXM2-32GB, PCIe-16/32GB, V100S), other VBIOS revisions, or newer driver branches, please attach `boot_profile.json`, `boot_apply_receipt.json`, and the GUI **Logs** tab output in a GitHub Issue.

---

## References & Acknowledgments

This project builds upon hardware documentation, reverse-engineering research, and community hardware testing. We gratefully acknowledge the following upstream projects and contributors:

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
| **[physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)** | Pre-boot UEFI DXE GPU unlocking architecture studied during Phase C1 feasibility evaluation prior to standardizing on Windows zero-resident workflows. |
| **[GamersNexus — NVIDIA TITAN V Overclocking Analysis](https://gamersnexus.net/guides/3172-nvidia-titana-v-gpu-core-vs-hbm2-memory-overclocking)** | Real-world GV100 (TITAN V) hardware VDDC vs. V/F curve offset measurements that helped prove V100's `1785 MHz` `VRel` cap could be surpassed via V/F shifting without overvolting. |
| **Community Testers & Feedback Contributors** | Special thanks to community members who contributed real `88.00.4F.00.09` stock/patched ROM fixtures, heterogeneous `GTX 960 + 2× V100` dual-driver diagnostics, RainCandy 582.41 native Class-key + `pnputil /restart-device` hot-reload field tests, and the driverless 3-axis gaming split! |

---

## Development & AI Collaboration Credits

**GV100 Tuner Studio** was co-developed by the project maintainer alongside AI-assisted systems research and engineering:

- **Project Lead & Maintainer**: Defined project goals, safety boundaries, and product direction; built and maintained the physical V100-SXM2 testbench; executed all real-hardware reboots (including live GRID hot-reload boundary testing), thermal/power monitoring, 3DMark Time Spy runs, real-world gaming tests, and UI/UX acceptance reviews.
- **Lead AI Co-Developer — Antigravity (Google DeepMind / Gemini)**:
  - **Reverse Engineering & Quad-Unlock Breakthroughs**: Analyzed `nvlddmkm` `WAR1` power clamping (`CL <= 0x015A30DD`), isolated the physical InfoROM `PPO (0xFD)` 300 W client lock, engineered the cross-driver-version pure-RAM `nvmlInternalGetExportTable` (`RmControl 0x2080E61E`, dynamic `flags == 0` proof) PPO clearer, and derived the GV100 `VRel(T)` voltage wall and Plan A 4-byte `BIT_C[2]` GPCCLK `±500 MHz` V/F curve unlock.
  - **Anti-BYOVD Kernel Micro-Drivers (`v1.2.0.0`)**: Designed, implemented, and statically audited the zero-IOCTL, HVCI-compliant `gv100vbios.sys` and `gv100hbm_locked.sys` micro-drivers along with WDK `InfVerif /v /u` Attestation CAB packaging.
  - **Desktop Studio & Multi-GPU Evolution (`v0.1` → `v0.4`)**: Built the standalone `GV100_Tuner_Studio.exe` desktop suite, universal `55AA/PCIR`+`VN/NPDS` chain-walking BIT VBIOS patcher, native Class-key driverless channel with GRID hot-reload guard, heterogeneous multi-GPU & dual-driver PCI BDF isolation, 3-step QuickStart onboarding, real-time 127-point hardware `VfCurveCanvas`, hang-proof `--boot-apply` engine, and automated regression & screenshot QA suites.
  - **Deterministic Verification Suite**: Implemented `exp_b3_core_verify.py` (327,680-thread SHA-256 bit-exact Tensor/FP32 verification), `exp_a_hbm_gate.py` (1-bit fault-injection + 7-pattern/Rowhammer VRAM gate), and `exp_sweetspot_soak.py` (44.55-minute continuous thermal-soak validator).
- **AI Research & Technical Review — OpenAI Codex**:
  - **Prior-Art Survey & Test Methodology**: Compiled Volta/professional GPU unlock references and designed the staged single-axis → combined-load → rollback validation plan (coordinated via local MCP mailbox).
  - **Release Evidence & Integrity Audit**: Cross-checked experiment logs, driver/CAB SHA-256 checksums, UEFI feasibility scope, static vs. runtime HVCI boundaries, and `1053 MHz` ECC failure gating.
- **Early Prototyping & Independent Review — DeepSeek**:
  - **Early Windows HBM2 PoC & Boundary Discovery**: Built an early WDM prototype (`gv100hbm.sys`) validating `0x98BC98` multicast writes, 16-partition PLL readback, and 36-bit DRAM counter metering; ruled out user-mode BAR0 mapping and direct R580 registry VBIOS persistence, clarifying the need for the `gv100vbios.sys` boot-injection architecture.
  - **Candidate Tooling & Independent Report Audit**: Authored early offline VBIOS candidate/readback utilities (`build_vbios_candidates.py`, `dump_running_vbios.py`, PTX load scripts) and reviewed the `2026-12-02` report—flagging the `350 W` soft-vs-enforced limit divergence (later resolved by the PPO `0xFD` clearer) and strict `ECC=Enabled` certification criteria.
