<div align="center">

# GV100 Tuner Studio（`v0.3`）

**面向 NVIDIA GV100 / Tesla V100 的 Windows 端纯内存态四解锁与实时 V/F 曲线调校套件**

[![Language](https://img.shields.io/badge/Language-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-2F81F7)](#)
[![Release](https://img.shields.io/badge/Release-v0.3%20(%E9%A2%84%E8%A7%88%E7%89%88)-2EA043)](#八更新日志changelog)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6)](#)
[![Architecture](https://img.shields.io/badge/GPU-NVIDIA%20Volta%20GV100-76B900)](#四实机验证范围与边界透明公开)
[![SPI Flash](https://img.shields.io/badge/SPI%20Flash-%E9%9B%B6%E5%88%B7%E5%86%99%20(100%25%20%E7%BA%AF%E5%86%85%E5%AD%98)-success)](#三核心架构与反-byovd-安全设计)
[![Kernel Residency](https://img.shields.io/badge/%E8%BF%90%E8%A1%8C%E6%9C%9F%E5%86%85%E6%A0%B8%E9%A9%B1%E5%8A%A8-%E9%9B%B6%E5%B8%B8%E9%A9%BB-informational)](#三核心架构与反-byovd-安全设计)

**[English](README.md)** | **简体中文**

*核心频率上限 `±500 MHz` · 实时 V/F 曲线偏移 `±300 MHz`（127 点真机曲线图）· HBM2 显存 35 档对称白名单（`648~1107 MHz`）· 功耗墙 `±33%`（含 InfoROM PPO `0xFD` 纯内存解除）*

</div>

---

## 界面预览

<p align="center">
  <img src="assets/tab_vf_curve_preview_v03.png" alt="V/F 曲线实时硬件图表标签页" width="92%" />
  <br />
  <em>全新独立 <b>V/F 曲线</b> 页面：实读 NvAPI <code>0x21537AD4</code> 全部 127 个硬件电压-频率点，同屏对比原厂基准 / 当前生效 / 草稿预览曲线，自动绘制随温度动态变化的 <code>VRel</code> 电压墙与交互式悬停十字准星检查器。</em>
</p>

<p align="center">
  <img src="assets/tab_tune_v03.png" alt="主调校工作台标签页" width="92%" />
  <br />
  <em><b>调校</b> 工作台：分区安全滑轨、三步重启流程条、实时 KPI 遥测（核心频率 / 电压 VDDC / 功耗 / HBM2 硬件实测 / ECC 状态）及 5 列「实时 / 下次开机 / 草稿」生效对比表。</em>
</p>

---

## 一、为什么开发 GV100 Tuner Studio？

NVIDIA Tesla V100（Volta / GV100 架构：5,120 CUDA / 640 Tensor Core / 4096-bit HBM2）硬件底子极其强悍，但在 Windows 端长期受困于**四道固件/驱动枷锁**：

1. **核心 Boost 频率墙（`1530 MHz`）**：原厂 VPState / P0 / `clkprog` 顶盖将频率锁死在 `1530 MHz`（Apps `1312 MHz`）。
2. **V/F 曲线锁定与 `1785 MHz` `VRel` 瓶颈**：即使单独拉高 Boost 上限到 `1912 MHz`，V100 实际频率依然会卡死在 `~1785 MHz` 并显示 `PerfCap = VRel`。通过逆向 VBIOS（`VOLT_RAIL P[26]`、`VFE equ[0]`、`CLK_DOMAIN C[2]`）我们证实：V100 存在随温度变化的可靠性电压墙 $V_{\mathrm{Rel}}(T) = \operatorname{clamp}(1139.84375 - 1.09375 \cdot T,\ 1025.0,\ 1068.75)\ \text{mV}$，且原厂将 `CLK_DOMAIN[0]` 的 GPCCLK `freqDeltaMin/Max` 锁为 `[0, 0]`。只需在内存中动态修补这 **4 个字节**，即可无损解锁原生 `±500 MHz` NvAPI / Afterburner V/F 曲线偏移——**不突破原厂 `1.068 V` 安全电压也能实现同压提频冲破 `2.0 GHz`！**
3. **HBM2 显存锁频（`877.5 MHz`）**：驱动不开放 V100 HBM2 超频接口，且 Windows 下反复热切 HBM2 极易引发失步与不可纠正 ECC DBE。
4. **双层 `300 W` 功耗墙**：旧版 VBIOS（`CL <= 0x015A30DD`）会触发 `nvlddmkm` 驱动 `WAR1` 钳位 `300 W`；同时大量二手数据中心 SXM2 卡的物理 InfoROM `PPO`（`0xFD`）中残留机房 BMC/OOB 写入的 `300 W` 限制，导致 `enforced.power.limit` 死锁。

**GV100 Tuner Studio** 以一套**100% 可逆、绝不刷写 SPI Flash、运行期零内核驱动常驻**的工程方案一次性打通四轴调校：

- **100% 纯内存态（Zero SPI Flash Write）**：所有 VBIOS 补丁、PPO 解除、HBM2 调频与 V/F 偏移均在易失内存生效；恢复默认或卸载重启即可 100% 回到出厂状态。
- **运行期零第三方内核驱动常驻**：两款微驱动（`gv100vbios.sys` 与 `gv100hbm_locked.sys`）仅在开机瞬间由自包含引擎 `GV100_Tuner_Studio.exe --boot-apply` 单次调用，完成后立即 `sc stop` 彻底卸载出内核内存。
- **严格反 BYOVD 安全设计**：零 `IoCreateDevice`、零符号链接、零 IOCTL，杜绝用户态传入任意物理地址或任意数值；HBM2 驱动采用硬编码 35 档查表 + 瞬时 BAR0 映射（`< 30 ms`）+ `REG_OPTION_VOLATILE` 内核开机一次锁。
- **5 ms 免重启实时 V/F 曲线调节**：方案 A 内存态 VBIOS 激活后，可在独立的 **`V/F 曲线`** 标签页中通过纯用户态 `NvAPI_GPU_SetPstates20`（`0x0F4DAE6B`）毫秒级实时调节并同步观察 127 点曲线变化，支持一键归零或同步写入开机自启。

---

## 二、真机实测成绩

测试平台：**`Tesla V100-SXM2-16GB` (`10DE:1DB1`)** · VBIOS `88.00.13.00.02` · 驱动 **`NVIDIA GRID 582.78`** · 全程 **`ECC = Enabled`**，所有算力均通过 327,680 线程逐位 SHA-256 哈希与原厂 `1530 MHz` 金标准比对校验：

| 配置阶段（`核心上限 / HBM2 / 功耗 / V/F 偏移`） | Tensor Core (FP16→FP32) | Tensor 能效 | FP32 FMA | HBM2 显存带宽 | 3DMark Time Spy 显卡分 | 正确性与 ECC 验证 |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **原厂基线**（`1530 / 877.5 / 300 W / +0`） | `78.00 TFLOPS` | `0.3376 TF/W` | `15.42 TFLOPS` | `871.6 GB/s` | `13,500` | 金标准 SHA-256 · `0/0` ECC |
| **Eco 节能降频**（`1327 / 810.1 / 225 W / +0`） | `67.24 TFLOPS` (`155.7 W`) | **`0.4319 TF/W` (+27.9%)** | `13.36 TFLOPS` (`120.2 W`) | `808.5 GB/s` | — | 温峰 `48 / 40 °C` · 20 轮 `0` 错 · `0/0` ECC |
| **旧三解锁**（`1912 / 1026 / 350 W / +0`） | `85.57 TFLOPS` (`+9.7%`) | `0.258 TF/W` | `17.56 TFLOPS` (`+13.9%`) | **`1,034.1 GB/s` (+18.6%)** | `14,800` *(300 W 下)* | 1,500 轮 HBM2（含 44.55 min `70–72 °C` 烤机 `56.7 TiB`）`0` 错 |
| **四解锁安全甜点**（`1912 / 999 / 350 W / +180`） | **`92.21 TFLOPS` (+18.2%)** | `0.2757 TF/W` | **`19.11 TFLOPS` (+23.9%)** | `~1,007 GB/s` | — | 327,680 线程 SHA-256 `0` 错配 · `0/0` ECC |
| **四解锁冲 2.0 GHz** *（视硅片体质）*（`2010 / 1026 / 351 W / +225`） | **`94.70 TFLOPS` (+21.4%)** | **`0.2808 TF/W`** | **`19.68 TFLOPS` (+27.6%)** | **`1,034.1 GB/s`** | **`~16,200` (+20.0%)** | **634/634 帧 SHA-256 `0` 错配** + `2002 MHz @ 1.0625 V` 专项零错 · `0/0` ECC |

> [!TIP]
> **为什么 V/F 曲线偏移同时带来更高算力与更高能效？**  
> 在同样的 ~338 W 满载功耗下，从旧三解锁（`85.57 TFLOPS`）升级到四解锁（`94.70 TFLOPS`），算力额外净增 **`+9.13 TFLOPS`（`+10.7%`）**！原因在于正向偏移 V/F 曲线本质上实现了**同频降压 / 同压提频**，在触及功耗墙之前用更低电压跑出更高 SM 频率。

---

## 三、核心架构与反 BYOVD 安全设计

| 组件 | 层级 | 核心职责与安全属性 |
| :--- | :--- | :--- |
| **`GV100_Tuner_Studio.exe`** | 单文件桌面端 + 无界面开机引擎（`--boot-apply`） | 免 Python 安装，深色高 DPI 界面；4 个同级页面（**调校 / V/F 曲线 / 设备与驱动 / 日志**）、后台无卡顿遥测、分区安全滑轨、超阈值强制免责弹窗，开机计划任务 `\GV100Tuner_BootApplyOnce` 直接调用自身 `--boot-apply`。 |
| **动态 BIT VBIOS 修补引擎** | 纯用户态（内置） | 动态解析任意 GV100 VBIOS 的 NVIDIA BIT 表（`BIT['i']` / `BIT_P[0/11/14/15]` / `BIT_C[2/3/6]`），支持核心上限 `±500 MHz`（超过 `1912 MHz` 自动同步抬高 `BIT_C[3] clkprog`）、功耗墙 `±33%`（自动为 `CL <= 0x015A30DD` 启用 `WAR1 bypass`）、**方案 A `BIT_C[2]` `±500 MHz` V/F 偏移解锁**，并重算全部 8-bit 校验和。 |
| **NvAPI V/F 曲线控制器** | 纯用户态（内置） | 实读 127 点硬件 V/F 曲线（`0x21537AD4`）、实时核心电压 VDDC（`0x465F9BCF`）与 PerfCap（`0x3D358A0C`）；通过 `NvAPI_GPU_SetPstates20`（`0x0F4DAE6B`）实现 5 ms 实时写入与开机自动应用。 |
| **跨版本动态 PPO (`0xFD`) 解除器** | 纯用户态（内置） | 自动扫描 `DriverStore` 定位 `nvml.dll`，通过官方 `nvmlInternalGetExportTable` GUID `{6C3EFEC4-8FC9-4E6C-A327-EE696E12F7C4}` 跨版本定位槽位，并在内存中动态证明 **`RmControl 0x2080E61E flags == 0`**（只写 RAM+PMU、绝不写 SPI Flash）后放行清除 `0xFD`。 |
| **纯用户态 VBIOS 导出器** | 纯用户态（内置） | 调用 `nvapi64.dll`（`NvAPI_GPU_GetVbiosImage`），无需 `nvflash` 一键导出纯净原厂裸 `55 AA` VBIOS 镜像。 |
| **`gv100vbios.sys` (`v1.2.0.0`)** | 系统启动型微驱动（`Start=1`，进桌面自动卸载） | 仅在 `nvlddmkm` 初始化读注册表瞬间注入已校验镜像；`AutoDisarm=1` 单次解除警戒；零 IOCTL、零 MMIO；通过 **HVCI 静态 PE 审计**（`/GS`, `/GUARD:CF`, `/INTEGRITYCHECK`, `POOL_NX_OPTIN=1`, `0x1000` 对齐, 零 RWX）与 WDK `InfVerif /v /u`。 |
| **`gv100hbm_locked.sys` (`v1.2.0.0`)** | 按需单次微驱动（`Start=3`，用完立即卸载） | 枚举 14 款 GV100 白名单并核验 `PMC_BOOT_0`（`0x14000000` Volta 掩码）；内置 35 档严格对称 PLL 白名单（`NDIV=48..82`，`648.0~1107.0 MHz`，步进 `13.5 MHz`）；`RuntimeBootGuard` 易失注册表开机一次锁；零 IOCTL；通过 **HVCI 静态 PE 审计**与 WDK `InfVerif /v /u`。 |

---

## 四、实机验证范围与边界（透明公开）

| 维度 | 代码实现范围 | 当前实机验证状态 |
| :--- | :--- | :--- |
| **支持卡型白名单** | 14 款 GV100 / V100 SKU（`1DB1 / 1DB2 / 1DB3 / 1DB4 / 1DB5 / 1DB6 / 1DB7 / 1DB8 / 1DBA / 1DF0 / 1DF2 / 1DF5 / 1DF6 / 1D81`） | 已在 **`10DE:1DB1`（Tesla V100-SXM2-16GB）** + VBIOS `88.00.13.00.02` 完整验证；欢迎 PCIe / 32GB / V100S 社区用户反馈实测结果！ |
| **NVIDIA 驱动版本** | 跨版本动态 `nvmlInternalGetExportTable` + NvAPI 解析 | 已在 **`NVIDIA GRID 582.78`**（Windows 11 x64）实测通过。 |
| **核心 V/F 曲线偏移** | 驱动层 `±500 MHz`；GUI 滑轨 `-300 ~ +300 MHz` | • **`+150 MHz` / `+180 MHz`**：已验证安全甜点（`91.30 / 92.21 TF`，零 SHA-256 错配）<br>• **`+225 MHz`（`2010 MHz` 顶盖）**：实测大雕体质达成（`94.70 TF`，Time Spy `16,200`，`0/634` 错配）——**高度依赖个体硅片体质**，务必先用 **`立即实时应用`** 测试稳定后再写入开机配置！ |
| **HBM2 35 档白名单** | `#1..#35`（`648.0~1107.0 MHz`，`#18` 为 `877.5 MHz` 原厂） | • **`1026.0 MHz (#29)`**：长稳推荐上限（累计 `1,500` 轮 / `56.7 TiB` 零错）<br>• **`810.0 MHz (#13)`**：已验证节能降频档（`808.5 GB/s`，`20` 轮零错）<br>• **`1053.0 MHz (#31)`**：测试卡**已知失败档**（触发 `FBPA 7` DBE、永久退役页与 `0x116` 蓝屏） |
| **HVCI（内存完整性）** | 双驱动均通过 HVCI 静态 PE 合规审计 | 待完成微软 EV 证明签名后补充开启 HVCI 运行态实测。 |

---

## 五、V0.3 发布包目录结构

```text
V0.3/
├── GV100_Tuner_Studio.exe                  # 单文件桌面程序 + --boot-apply 开机引擎（v0.3，10.1 MB）
├── README.md                               # English GitHub README
├── README_ZH.md                            # 简体中文说明文档（本文档）
├── RELEASE_NOTES.md                        # 中英双语 GitHub Release 发布说明
├── SHA256SUMS.txt                          # 全文件 SHA-256 校验清单
├── assets/                                 # v0.3 真机界面截图
│   ├── tab_tune_v03.png
│   ├── tab_vf_curve_preview_v03.png
│   └── tab_vf_curve_live225_v03.png
├── drivers/
│   ├── unsigned/                           # 纯净未签名 v1.2.0.0 内核微驱动（NotSigned）
│   │   ├── gv100vbios.sys / .inf
│   │   └── gv100hbm_locked.sys / .inf
│   └── attestation_cabs/                   # 通过 WDK InfVerif /v /u 校验的微软证明签名提交包
│       ├── gv100vbios_attestation.cab
│       └── gv100hbm_locked_attestation.cab
└── tools/
    ├── restore_stock_env.ps1               # 彻底卸载驱动、清理开机任务与恢复纯净原厂态
    ├── pause_gpu_tuner.ps1                 # 无损临时暂停（完整保留存档，适合超频 CPU 或拔卡维护）
    └── resume_gpu_tuner.ps1                # 插回 V100 后一键恢复四解锁开机配置
```

> [!IMPORTANT]
> **关于 `v0.3` 预览版驱动签名的重要说明**：  
> `drivers/unsigned/` 下两份 `.sys` 为**纯净未签名构建件（`NotSigned`）**，尚未经过微软 Partner Center（EV 证书）正式证明签名。  
> - **预览版使用要求**：请在测试机上开启 Windows 测试模式（`bcdedit /set testsigning on` + `Secure Boot OFF`），使用你本地自建测试证书自行签名并导入 `LocalMachine\Root` 与 `TrustedPublisher` 后安装。  
> - **严禁使用来路不明的过期/泄露第三方证书代签**：无法通过 `Secure Boot ON`，且会被杀软与反作弊永久标记。

---

## 六、5 步快速上手指南

1. **本地测试签名（预览版）**  
   在开启测试模式的机器上，用自建测试证书为 `drivers/unsigned/gv100vbios.sys` 与 `gv100hbm_locked.sys` 签名。
2. **首次启动并导出原厂 VBIOS**  
   解压整包后双击 **`GV100_Tuner_Studio.exe`**（自动请求管理员 UAC）：
   - 切到 **「设备与驱动」** → 点击 **「导出本机 VBIOS」**，在纯净原厂态下保存 `vbios_stock_*.bin`；
   - 点击 **「检测跨版本 PPO 解除器」**，确认当前驱动已匹配并通过 `flags == 0` 内存态安全证明。
3. **一键安装微驱动服务**  
   在 **「设备与驱动」** 页签点击 **「安装 / 更新驱动服务」**，选择包含已签名两份 `.sys` 的文件夹即可自动部署。
4. **保存四解锁启动配置并重启**  
   在 **「调校」** 页签选择推荐预设（如 **`★ 甜点四解锁`** `+382 / VF +150 / HBM 1026 MHz / +17%`），点击 **「保存为下次开机配置（重启生效）」**，然后正常重启 Windows（勿用快速启动）。
5. **在「V/F 曲线」页实时微调与看图验收**  
   重启后打开 `GV100_Tuner_Studio.exe`，确认右上角显示 **`● 零常驻`**，切换到 **`V/F 曲线`** 标签页：
   - 拖动滑块或点击快捷芯片（`+0 / +150 / +180 / +210 / +225`），实时观察 127 点硬件曲线与 `VRel` 电压墙的相对抬升；
   - 点击 **`立即实时应用`** 即可 5 ms 免重启测试稳定性——即使冲 2.0 GHz 触发掉驱动（TDR），重启一下就能安全回退到稳定开机档，绝不进黑屏死循环！

---

## 七、临时暂停、恢复与彻底卸载

- **CPU 超频 / 临时拔卡前无损暂停**（完整保留 `boot_profile.json` 与补丁镜像）：
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\pause_gpu_tuner.ps1"
  ```
  插回 V100 后一键恢复（再重启一次生效）：
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\resume_gpu_tuner.ps1"
  ```
- **仅恢复原厂频率/功耗**：打开 GUI → 点击 **「恢复原厂默认」** → 手动重启。
- **彻底卸载驱动与开机任务**：在 GUI「设备与驱动」页点击 **「卸载驱动与开机任务」**，或用管理员 PowerShell 运行：
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\restore_stock_env.ps1" -DisableTestSigning
  ```

---

## 八、更新日志（Changelog）

### `v0.3`（2026-12-09 · 四解锁 + 实时 127 点 V/F 曲线图版）
- **新增独立顶级「V/F 曲线」标签页与实时硬件曲线图**
  - 将 V/F 曲线调校升级为与「调校」「设备与驱动」「日志」同级的独立页面（「调校」页恢复清爽三轴布局并增加一键直达按钮）。
  - 自研纯 Canvas `VfCurveCanvas`：直接实读 NvAPI `0x21537AD4` 全部 **127 个硬件 V/F 频点**，同屏展示原厂基准灰虚线、当前生效青实线、拖动实时跟随预览曲线、随温度动态计算的 `VRel` 电压墙竖虚线、当前频率顶盖横虚线、实时 `(VDDC, SM)` 工况点与交互式悬停十字准星浮窗，支持「工作区 `550~1150 mV` / 全量程 `450~1250 mV`」切换。
  - 新增 5 档快捷偏移芯片（`+0 / +150 / +180 / +210 / +225`）、一键实时归零与同步写入开机配置按钮。
- **2.0 GHz 突破与逐位算力实证**
  - 在测试样机（`ECC=Enabled`）验证 `2010 MHz` 顶盖 + `V/F +225 MHz` + `HBM2 1026 MHz` + `351 W`：**Tensor `94.70 TFLOPS` (`0.2808 TF/W`)**、**FP32 `19.68 TFLOPS`**、**Time Spy 显卡分 `~16,200`**，`634/634` 帧 SHA-256 零错配、`0/0` ECC。
- **新增运维工具脚本**
  - 随包提供无损 [pause_gpu_tuner.ps1](tools/pause_gpu_tuner.ps1) 与 [resume_gpu_tuner.ps1](tools/resume_gpu_tuner.ps1)，方便 CPU 超频或临时断开显卡时彻底停用所有 GPU 开机脚本与微驱动。

### `v0.2`（2026-12-06 · 方案 A V/F 曲线偏移集成）
- 动态 VBIOS 修补器新增 **方案 A** `BIT_C[2]` (`CLK_DOMAIN 3.0`) GPCCLK `[-500, +500] MHz` 4 字节偏移解锁。
- 新增纯用户态 `vf_controller.py`（`NvAPI_GPU_SetPstates20 0x0F4DAE6B`、VDDC `0x465F9BCF`、PerfCap `0x3D358A0C`）及 `--boot-apply` 开机自动应用步骤。
- 实测 `1912 MHz / VF +180 MHz / 350 W` 达成 Tensor `92.21 TFLOPS` / FP32 `19.11 TFLOPS`，零算错零 ECC 报错。

### `v0.1`（2026-12-04 · 内部测试初版）
- 首发便携单文件 `GV100_Tuner_Studio.exe`，实现核心上限 / HBM2 35 档 / 功耗墙（含跨版本纯内存 PPO `0xFD` 解除）三轴内存态解锁、用户态 VBIOS 导出、HVCI 静态审计通过的 `v1.2.0.0` 双微驱动，以及 44.55 分钟连续热稳态与 Eco 节能档验证。

---

## 九、风险提示与免责声明

1. **硬件与显存风险**：尽管绝不刷写物理 SPI Flash，但超出安全阈值（核心上限 `> +382 MHz`、V/F 偏移 `> +180 MHz`、HBM2 `> 1026 MHz` 或 `< 756 MHz`、功耗 `> +17%`）仍可能导致 ECC DBE、HBM2 显存页永久退役、计算静默出错、`0x116` 蓝屏或供电接口过热。**强烈建议始终保持 `ECC = Enabled`**。
2. **反作弊兼容性提示**：预览版在 `testsigning on` 或自签测试证书状态下，**严禁登录使用内核反作弊（BattlEye / EAC / Vanguard 等）的网游账号**。
3. **社区反馈**：如在其他 V100 型号或新版本驱动遇到问题，欢迎提交 Issue 并附上 `boot_profile.json`、`boot_apply_receipt.json` 与 GUI「日志」页内容。

---

## 十、参考项目与开发贡献致谢

### 10.1 上游参考项目与致谢

本项目的底层硬件分析、VBIOS 内存覆盖范式与显存门禁验证体系得益于 GPU 开源研究社区的先驱工作，特此向以下参考项目致谢：

| 参考项目 / 资料 | 参考内容与技术贡献 |
| :--- | :--- |
| **[FBR-ROM/FBR-RAM-Downloader](https://github.com/FBR-ROM/FBR-RAM-Downloader)** *(MIT 协议)* | 提供 GV100 HBM2 BAR0 PLL 寄存器图（`0x98BC98` 多播写、`0x988000..0x98C000` 禁读窗口、各分区 `CFG/COEFF`、`f = 27 × NDIV / (MDIV × PLDIV)`）、36-bit DRAM 周期计数器实测频法（`0x130000`）以及 survey → program → lock-wait → rollback 流程，直接启发并支撑了 `gv100hbm_locked.sys` 的实现。 |
| **[scvxzf1/v100-vbios-research](https://github.com/scvxzf1/v100-vbios-research)** | Tesla V100-SXM2-16GB 纯内存态 VBIOS 覆盖的奠基性研究，提供 NVIDIA BIT 表（`BIT_P` / `BIT_C`）结构分析、`1785 MHz` `VRel` 瓶颈观察以及 R580 驱动下 `350 W` 功耗表解锁基线。 |
| **[xmm2333/Tesla-v100-vbios-research](https://github.com/xmm2333/Tesla-v100-vbios-research)** | 早期 Windows 端 V100 VBIOS 表项研究，率先记录了不当 V/F 参数导致的 GEMM 静默算错现象，直接启发了本项目 327,680 线程逐位 SHA-256 算力正确性校验门禁（`exp_b3_core_verify.py`）。 |
| **[Panchovix/nvidia-windows-vbios-vix-loader](https://github.com/Panchovix/nvidia-windows-vbios-vix-loader)** 与 **[nvidia-vbios-vix-editor](https://github.com/Panchovix/nvidia-vbios-vix-editor)** | 确立了 Windows 端免刷写注册表 VBIOS 注入范式与 VBIOS 表编辑思路，启发了本项目零 IOCTL、HVCI 加固的 `gv100vbios.sys` 微驱动与动态 BIT 修补引擎。 |
| **[NVIDIA/open-gpu-kernel-modules](https://github.com/NVIDIA/open-gpu-kernel-modules)** 与 **[NVIDIA/open-gpu-doc](https://github.com/NVIDIA/open-gpu-doc)** | 提供官方开源 RM 头文件（`VFE 3.0`、`CLK_DOMAIN 3.0`、`CLK_PROG 1.0`、`VOLT_RAIL`、`PWR_POLICY`、`RmControl 0x2080E61E`）及 GV100 PRI 寄存器手册，直接支撑动态 BIT 解析、`VRel(T)` 推导与方案 A 4 字节 V/F 解锁。 |
| **[1CatAI — V100 超频实测数据与复现工具](https://1catai.com/results/v100-overclock/)** | 提供多卡多机（24 卡 / 6 主机）V100 16GB/32GB HBM2 超频（`1026–1107 MHz`）大样本实证基准与稳定性参考方法。 |
| **[cachenetics/170tune](https://github.com/cachenetics/170tune)** | 启发了本项目的 `hbm-gate` 7-pattern + Rowhammer 位精确显存门禁框架与 1-bit 故障注入自检设计。 |
| **[duggasco/CMP100-210](https://github.com/duggasco/CMP100-210)** | 提供 Volta GV100 固件/硬件行为及显存/PLL 解锁技术记录。 |
| **[QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver)** 与 **[pigeon-labs-stack/v100-sxm2-reference](https://github.com/pigeon-labs-stack/v100-sxm2-reference)** | 提供 GV100 `v100_hbm_ndiv` / `NV_THERM_VID0_PWM_1` L3 权限机制文档及 V100 SXM2 800-pin 供电/SMBus/`PWR_BRK` 硬件引脚参考。 |
| **[physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)** | 为项目阶段 C1 评估 UEFI 预启动 DXE 解锁可行性提供了重要范式参考（评估后最终定型为 Windows 端零常驻微驱动架构）。 |
| **[GamersNexus — NVIDIA TITAN V 超频与实测电压分析](https://gamersnexus.net/guides/3172-nvidia-titana-v-gpu-core-vs-hbm2-memory-overclocking)** | 提供同核心 GV100（TITAN V）实测核心电压与 V/F 曲线正向偏移对照数据，直接推动了“不加压突破 V100 `1785 MHz` `VRel` 墙冲击 2.0 GHz”的研究路线。 |

### 10.2 开发贡献与 AI 协作说明

**GV100 Tuner Studio** 由项目发起人主导硬件工程与实机验收，并与 AI 协作者深度联合开发完成：

- **项目发起人与维护者**：负责整体产品方向、安全边界决策与硬件平台搭建，承担全部真机重启验证、散热与供电评估、3DMark Time Spy 跑分、真实网游稳定性观察以及 UI/UX 验收评审。
- **主力 AI 开发者 — Antigravity（Google DeepMind / Gemini）**：
  - **底层逆向与四解锁核心突破**：定位 `nvlddmkm` `WAR1` 功耗钳位（`CL <= 0x015A30DD`）与物理 InfoROM `PPO (0xFD)` 300 W 遗留限制，研制跨驱动版本纯内存态 `nvmlInternalGetExportTable`（`RmControl 0x2080E61E`、实时动态证明 `flags == 0`）PPO 解除器；逆向推导 GV100 `VRel(T)` 温度电压墙与方案 A 4 字节 `BIT_C[2]` GPCCLK `±500 MHz` V/F 曲线偏移解锁。
  - **反 BYOVD 内核微驱动（`v1.2.0.0`）**：设计、编写并静态审计两款零 IOCTL、符合 HVCI 静态规范的微驱动——`gv100vbios.sys`（14-SKU 白名单、内置 PCI Option ROM 8-bit 校验和核验、`AutoDisarm=1`）与 `gv100hbm_locked.sys`（14-SKU + `PMC_BOOT_0` 硅片核验、35 档对称显存白名单、`REG_OPTION_VOLATILE` 开机一次锁、瞬时 BAR0 映射），并完成 WDK `InfVerif /v /u` 微软证明签名 `.cab` 打包。
  - **桌面端套件与自动化工具链（`v0.1` → `v0.3`）**：完成独立便携版 `GV100_Tuner_Studio.exe` 全部功能开发，涵盖零硬编码偏移 BIT VBIOS 动态修补器、纯用户态 NvAPI 原厂 VBIOS 导出器、实时 127 点硬件 `VfCurveCanvas` 图表与 NvAPI V/F 控制器、自包含 `--boot-apply` 零常驻开机引擎以及无损暂停/恢复/还原运维脚本。
  - **确定性验证测试套件**：开发 `exp_b3_core_verify.py`（327,680 线程逐位 SHA-256 Tensor/FP32 算力校验）、`exp_a_hbm_gate.py`（1-bit 注入自检 + 7-pattern/Rowhammer 显存门禁）与 `exp_sweetspot_soak.py`（44.55 分钟连续热平衡稳态烤机）。
- **前期调研与技术审阅 — OpenAI Codex**：
  - **前期调研与验证路线**：汇总 Volta 及相近专业卡公开解锁案例，提出「原厂基线 → 分轴验证 → 组合负载与回退」的串行验证方案，并通过本地 MCP 信箱协作同步复核意见。
  - **发布证据与驱动核验**：核对实验日志、驱动与提交包 SHA-256、UEFI 方案边界、HVCI 静态与运行态验证范围，以及 `1053 MHz` ECC 故障档的发布准入审阅。
- **早期原型与独立复核 — DeepSeek**：
  - **早期 HBM2 原型与路线排错**：早期实现 WDM 实验驱动（`gv100hbm.sys`）验证了 `0x98BC98` 多播写、16 分区 PLL 读回与 36-bit DRAM 周期测频；并排除用户态 BAR0 映射与 R580 注册表持久化等阻断点，明确了改用 `gv100vbios.sys` 内核注入的设计边界。
  - **候选工具与报告独立复核**：编写早期离线 VBIOS 候选构建与回读/压测脚本（`build_vbios_candidates.py`、`dump_running_vbios.py` 等），并对 `2026-12-02` 报告进行独立复核，指出了 `350 W` 软上限与 `enforced` 限制分离（后续通过 PPO `0xFD` 解除器彻底解决）及全程 `ECC=Enabled` 认证口径。
