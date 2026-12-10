<div align="center">

# GV100 Tuner Studio（`v0.4`）

**面向 NVIDIA GV100 / Tesla V100 的 Windows 端纯内存态四解锁与实时 V/F 曲线调校套件**

[![Language](https://img.shields.io/badge/Language-English%20%7C%20%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-2F81F7)](#)
[![Release](https://img.shields.io/badge/Release-v0.4-2EA043)](#八更新日志changelog)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0078D6)](#)
[![Architecture](https://img.shields.io/badge/GPU-NVIDIA%20Volta%20GV100%20(%E5%8D%95%E5%8D%A1%2F%E5%A4%9A%E5%8D%A1)-76B900)](#四实机验证范围与边界透明公开)
[![SPI Flash](https://img.shields.io/badge/SPI%20Flash-%E9%9B%B6%E5%88%B7%E5%86%99%20(100%25%20%E7%BA%AF%E5%86%85%E5%AD%98)-success)](#三核心架构与反-byovd-安全设计)
[![Anti-Cheat Friendly](https://img.shields.io/badge/%E5%89%8D%E4%B8%89%E8%BD%B4%E6%A8%A1%E5%BC%8F-%E5%85%8D%E9%A9%B1%E5%8A%A8%20%2F%20%E5%85%8D%E6%B5%8B%E8%AF%95%E7%AD%BE%E5%90%8D-informational)](#六开箱即用指南双模式分层)

**[English](README.md)** | **简体中文**

*核心频率上限 `±500 MHz` · 实时 V/F 曲线偏移 `±300 MHz`（127 点真机曲线图）· 功耗墙 `±33%`（含 InfoROM PPO `0xFD` 纯内存解除）· HBM2 显存 35 档对称白名单（`648~1107 MHz`）*

</div>

---

## 界面预览（`v0.4`）

<p align="center">
  <img src="assets/quickstart_v04.png" alt="首次启动 3 步开箱即用指南" width="76%" />
  <br />
  <em><b>新增 · 首次启动 3 步开箱即用指南</b>：自动锁定目标 V100（跳过消费亮机卡）、自动导出纯净原厂 VBIOS 基准并检测当前驱动通道，支持一键套用「★ 游戏免签名（前三轴）」预设进入主界面。</em>
</p>

<p align="center">
  <img src="assets/tab_tune_v04.png" alt="主调校工作台标签页" width="92%" />
  <br />
  <em><b>调校工作台</b>：顶部新增多卡 PCI BDF 切换栏与「? 指南」入口；4 套分层预设（原厂默认 / ★ 游戏免签名（前三轴）/ 科研满血（四轴+HBM2）/ 低温节能（免签名））；新增 GRID 驱动安全识别的「热重载(免重启)」与「只读测频」按钮。</em>
</p>

<p align="center">
  <img src="assets/tab_vf_curve_v04.png" alt="V/F 曲线实时硬件图表标签页" width="92%" />
  <br />
  <em><b>V/F 曲线</b>：实读 NvAPI <code>0x21537AD4</code> 全部 127 个硬件电压-频率点，同屏对比原厂基准 / 当前生效 / 草稿预览曲线，自动绘制随温度动态变化的 <code>VRel</code> 电压墙与交互式悬停十字准星检查器。</em>
</p>

<p align="center">
  <img src="assets/tab_hw_v04.png" alt="设备与驱动管理与多卡识别标签页" width="92%" />
  <br />
  <em><b>设备与驱动</b>：支持「原生驱动 Class 键直写（免驱动/免签名）」与「<code>gv100vbios.sys</code> 微驱动」双通道切换、多卡同步应用、驱动重装漂移检测与可点击切换的本机 NVIDIA 显卡清单。</em>
</p>

---

## 一、为什么开发 GV100 Tuner Studio？

NVIDIA Tesla V100（Volta / GV100 架构：5,120 CUDA / 640 Tensor Core / 4096-bit HBM2）硬件底子极其强悍，但在 Windows 端长期受困于**四道固件/驱动枷锁**：

1. **核心 Boost 频率墙（`1530 MHz`）**：原厂 VPState / P0 / `clkprog` 顶盖将频率锁死在 `1530 MHz`（Apps `1312 MHz`）。
2. **V/F 曲线锁定与 `1785 MHz` `VRel` 瓶颈**：即使单独拉高 Boost 上限到 `1912 MHz`，V100 实际频率依然会卡死在 `~1785 MHz` 并显示 `PerfCap = VRel`。通过逆向 VBIOS（`VOLT_RAIL P[26]`、`VFE equ[0]`、`CLK_DOMAIN C[2]`）我们证实：V100 存在随温度变化的可靠性电压墙 $V_{\mathrm{Rel}}(T) = \operatorname{clamp}(1139.84375 - 1.09375 \cdot T,\ 1025.0,\ 1068.75)\ \text{mV}$，且原厂将 `CLK_DOMAIN[0]` 的 GPCCLK `freqDeltaMin/Max` 锁为 `[0, 0]`。只需在内存中动态修补这 **4 个字节**，即可无损解锁原生 `±500 MHz` NvAPI / Afterburner V/F 曲线偏移——**不突破原厂 `1.068 V` 安全电压也能实现同压提频冲破 `2.0 GHz`！**
3. **双层 `300 W` 功耗墙**：旧版 VBIOS（`CL <= 0x015A30DD`）会触发 `nvlddmkm` 驱动 `WAR1` 钳位 `300 W`；同时大量二手数据中心 SXM2 卡的物理 InfoROM `PPO`（`0xFD`）中残留机房 BMC/OOB 写入的 `300 W` 限制，导致 `enforced.power.limit` 死锁。
4. **HBM2 显存锁频（`877.5 MHz`）**：驱动不开放 V100 HBM2 超频接口，且 Windows 下反复热切 HBM2 极易引发失步与不可纠正 ECC DBE。

**GV100 Tuner Studio `v0.4`** 以一套**100% 可逆、绝不刷写 SPI Flash、双模式分层**的工程方案打通四轴调校：

- **100% 纯内存 / 注册表态（Zero SPI Flash Write）**：所有 VBIOS 补丁、PPO 解除、V/F 偏移与 HBM2 调频均不触碰物理 SPI Flash；恢复原厂或冷启即可 100% 回到出厂状态。
- **反作弊友好 · 前三轴零驱动免签名（`v0.4` 默认新通道）**：核心顶盖 + 功耗墙 + V/F 曲线解锁默认通过 Windows 原生 `Control\Class\{4d36e968-...}\000X\vbios` 键直写生效，**全程零第三方内核驱动、无需开启 `testsigning`、不影响 BattlEye / EAC 等内核反作弊网游**；消费版 / 魔改 WDDM 驱动还支持约 3 秒 **`pnputil` 免重启热重载**。
- **满血四轴 · 运行期零内核驱动常驻**：需要解锁第 4 轴 HBM2 显存（或本机使用关机 `pnputil /remove-device` 删键脚本）时，两款反 BYOVD 微驱动（`gv100vbios.sys` 与 `gv100hbm_locked.sys`）仅在开机瞬间由 `GV100_Tuner_Studio.exe --boot-apply` 单次调用，完成后立即 `sc stop` 彻底卸载出内核内存。
- **全段通用 VBIOS 解析与异构多卡支持**：全新全链式 `55AA/PCIR` + `VN/NPDS` 多段校验和重算引擎原生兼容 `88.00.13.00.02`、`88.00.4F.00.09` 及任意标准 GV100 BIT 布局固件；全链路按 PCI BDF 精确绑定白名单 V100，在「GTX 960 亮机卡 + 多张 V100」双驱动环境下自动跳过非白名单显卡。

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
> 在同样的 ~338 W 满载功耗下，从旧三解锁（`85.57 TFLOPS`）升级到四解锁（`94.70 TFLOPS`），算力额外净增 **`+9.13 TFLOPS`（`+10.7%`）**！原因在于正向偏移 V/F 曲线本质上实现了**同频降压 / 同压提频**，在触及功耗墙之前用更低电压跑出更高 SM 频率。同时，社区实测在 PUBG / Time Spy 等游戏场景下，即便显存维持原厂 `877.5 MHz`、仅启用前三轴免签名模式，也能稳定吃到核心高频与降压收益。

---

## 三、核心架构与反 BYOVD 安全设计

| 组件 | 层级 | 核心职责与安全属性 |
| :--- | :--- | :--- |
| **`GV100_Tuner_Studio.exe`** | 单文件桌面端 + 无界面开机引擎（`--boot-apply`） | 免 Python 安装，深色高 DPI 界面；4 个同级页面（**调校 / V/F 曲线 / 设备与驱动 / 日志**）+ 首次启动 **3 步开箱即用指南**；多卡 PCI BDF 切换、双通道 VBIOS 注入、驱动重装漂移检测、GRID 驱动热重载安全防护、有界超时防卡死 `--boot-apply` 引擎。 |
| **全链式动态 BIT VBIOS 修补引擎** | 纯用户态（内置） | 动态遍历全部 `55AA/PCIR` + `VN/NPDS (ct=0xE0)` 固件段，零硬编码段偏移重算全部 8-bit 校验和并校验覆盖完整性；动态解析 `BIT['i']` / `BIT_P[0/11/14/15]` / `BIT_C[2/3/6]`，输出透明 BIT 表变更清单（核心上限 `±500 MHz` + `clkprog` 联动、功耗墙 `±33%` + `WAR1 bypass`、方案 A `BIT_C[2]` 4 字节 `±500 MHz` V/F 解锁），自动防越界保护 OEM 功耗表。 |
| **原生 Class 键直写与热重载通道** | 纯用户态（内置，默认通道） | 通过 `Enum\PCI` ↔ `Control\Class\{4d36e968-...}\000X` 精确映射目标 V100 的设备实例与 `vbios` 二进制键，零驱动实现前三轴持久化；在消费版 / 魔改 WDDM 驱动下支持 `pnputil /restart-device` 约 3 秒免重启生效/回滚；自动识别官方 GRID 驱动（`nvgrid*.cat` / `nvdm*.cat`）并禁用热重载以规避代码 31。 |
| **多卡 NvAPI V/F 曲线控制器** | 纯用户态（内置） | 按 PCI Bus/Slot 精确匹配目标 V100（绝不误命中亮机卡）；实读 127 点硬件 V/F 曲线（`0x21537AD4`）、实时核心电压 VDDC（`0x465F9BCF`）与 PerfCap（`0x3D358A0C`）；5 ms 实时应用偏移并支持多卡同步。 |
| **跨版本多卡 PPO (`0xFD`) 解除器** | 纯用户态（内置） | 双驱动优先加载兼容 NVML、自动定位 `DriverStore` 中 `nvml.dll` 并通过 `nvmlInternalGetExportTable` 跨版本解析，按 BDF 绑定目标卡并在内存中动态证明 **`RmControl 0x2080E61E flags == 0`**（只写 RAM+PMU、绝不写 SPI Flash）后清除 `0xFD`。 |
| **多卡用户态 VBIOS 导出器** | 纯用户态（内置） | 首次启动自动按 PCI BDF 调用 `NvAPI_GPU_GetVbiosImage`，无需 `nvflash` 一键备份纯净原厂裸 `55 AA` 镜像。 |
| **`gv100vbios.sys` (`v1.2.0.0`)** | 可选系统启动型微驱动（`Start=1`，进桌面自动卸载） | 仅在用户需要兼容“关机 `pnputil /remove-device` 删键脚本”或希望安全模式自动旁路时启用；`AutoDisarm` 单次解除警戒（多卡自动适配）；零 IOCTL、零 MMIO；通过 **HVCI 静态 PE 审计**与 WDK `InfVerif /v /u`。 |
| **`gv100hbm_locked.sys` (`v1.2.0.0`)** | 可选按需单次微驱动（`Start=3`，用完立即卸载） | 仅在解锁第 4 轴 HBM2 显存超频时按需部署；枚举 14 款 GV100 白名单并核验 `PMC_BOOT_0`（`0x14000000` Volta 掩码）；硬编码 35 档对称 PLL 白名单（`648.0~1107.0 MHz`）；`RuntimeBootGuard` 易失注册表开机一次锁（含 `MeteredThisBoot` 防止旧读数串台）；零 IOCTL；通过 **HVCI 静态 PE 审计**与 WDK `InfVerif /v /u`。 |

---

## 四、实机验证范围与边界（透明公开）

| 维度 | 代码实现范围 | 当前实机验证状态 |
| :--- | :--- | :--- |
| **支持卡型与多卡共存** | 14 款 GV100 / V100 SKU（`1DB1 / 1DB2 / 1DB3 / 1DB4 / 1DB5 / 1DB6 / 1DB7 / 1DB8 / 1DBA / 1DF0 / 1DF2 / 1DF5 / 1DF6 / 1D81`），支持异构亮机卡 + 多卡 V100 共存 | • 已在 **`10DE:1DB1`（Tesla V100-SXM2-16GB）** 单卡完整实测<br>• 多卡 + 双驱动架构已针对社区 **`GTX 960 亮机卡 + 2× V100`** 拓扑完成全链路修复与回归测试，欢迎多卡 / PCIe / 32GB / V100S 用户继续反馈！ |
| **VBIOS 版本兼容** | 全链式 `55AA/PCIR` + `VN/NPDS` 动态解析与 BIT 定位，无硬编码段长 | • **`88.00.13.00.02`**（323,584 B）：实机全轴点亮与烤机通过<br>• **`88.00.4F.00.09`**（327,680 B）：已用社区真机原厂与实测点亮固件完成 **327,680 / 327,680 字节 100% 逐字节一致**验证<br>• 其他标准 GV100 VBIOS 理论上即开即用，且保存前会强制校验全段校验和与 BIT 合法性 |
| **NVIDIA 驱动与热重载边界** | 跨版本 `nvmlInternalGetExportTable` + NvAPI + `InfPath/CatalogFile` 分支检测 | • **`NVIDIA GRID 582.78`**（`nvgridsw.CAT`，Win11 x64）：实机全轴通过；**不支持 `pnputil /restart-device` 热重载**（GRID 驱动返回 `DxgKrnl Event 456` / 代码 31），`v0.4` 已自动识别并拦截，请走正常重启<br>• **消费版 / 魔改 WDDM 驱动（如 RainCandy RTCSE 582.41）**：社区实机验证原生 Class 键直写与 `pnputil` 2~3 秒热重载/回滚均稳定可用 |
| **核心 V/F 曲线偏移** | 驱动层 `±500 MHz`；GUI 滑轨 `-300 ~ +300 MHz` | • **`+150 MHz` / `+180 MHz`**：已验证安全甜点（`91.30 / 92.21 TF`，零 SHA-256 错配）<br>• **`+225 MHz`（`2010 MHz` 顶盖）**：实测大雕体质达成（`94.70 TF`，Time Spy `16,200`，`0/634` 错配）——**高度依赖个体硅片体质**，务必先用 **`立即实时应用`** 测试稳定后再写入开机配置！ |
| **HBM2 35 档白名单** | `#1..#35`（`648.0~1107.0 MHz`，`#18` 为 `877.5 MHz` 原厂） | • **`1026.0 MHz (#29)`**：长稳推荐上限（累计 `1,500` 轮 / `56.7 TiB` 零错）<br>• **`810.0 MHz (#13)`**：已验证节能降频档（`808.5 GB/s`，`20` 轮零错）<br>• **`1053.0 MHz (#31)`**：测试卡**已知失败档**（触发 `FBPA 7` DBE、永久退役页与 `0x116` 蓝屏） |
| **HVCI（内存完整性）** | 双驱动均通过 HVCI 静态 PE 合规审计；**前三轴免驱动模式完全兼容 HVCI ON / Secure Boot ON** | 仅开启第 4 轴 HBM2 驱动时需等待微软 EV 证明签名后补充 HVCI ON 实测；前三轴纯 Class 键模式现已可直接与 `Secure Boot ON + HVCI ON` 共存。 |

---

## 五、V0.4 发布包目录结构

```text
V0.4/
├── GV100_Tuner_Studio.exe                  # 单文件桌面程序 + --boot-apply 开机引擎（v0.4，10.2 MB）
├── README.md                               # English GitHub README
├── README_ZH.md                            # 简体中文说明文档（本文档）
├── RELEASE_NOTES.md                        # 中英双语 GitHub Release 发布说明
├── SHA256SUMS.txt                          # 全文件 SHA-256 校验清单
├── assets/                                 # v0.4 真机界面截图
│   ├── quickstart_v04.png
│   ├── tab_tune_v04.png
│   ├── tab_vf_curve_v04.png
│   └── tab_hw_v04.png
├── drivers/                                # 仅「满血四轴（含 HBM2）」或「关机删键脚本」用户需要
│   ├── unsigned/                           # 纯净未签名 v1.2.0.0 内核微驱动（NotSigned）
│   │   ├── gv100vbios.sys / .inf
│   │   └── gv100hbm_locked.sys / .inf
│   └── attestation_cabs/                   # 通过 WDK InfVerif /v /u 校验的微软证明签名提交包
│       ├── gv100vbios_attestation.cab
│       └── gv100hbm_locked_attestation.cab
└── tools/
    ├── restore_stock_env.ps1               # 彻底卸载驱动、清理 Class 键/任务并仅对白名单 V100 恢复 ECC
    ├── pause_gpu_tuner.ps1                 # 无损临时暂停（完整保留存档，适合超频 CPU 或拔卡维护）
    └── resume_gpu_tuner.ps1                # 插回 V100 后一键恢复开机配置
```

> [!IMPORTANT]
> **关于免签名模式与微驱动签名的说明**：  
> - **如果你只玩游戏 / 日常提频（前三轴：核心上限 + 功耗墙 + V/F 曲线）**：**完全不需要使用 `drivers/` 目录，也不需要开启测试签名！** 直接解压双击 `GV100_Tuner_Studio.exe` 即可开箱使用。  
> - **如果你要超第 4 轴 HBM2 显存（`gv100hbm_locked.sys`）或启用微驱动注入通道（`gv100vbios.sys`）**：`drivers/unsigned/` 下两份 `.sys` 为纯净未签名构建件（`NotSigned`），请仅在开启测试模式（`bcdedit /set testsigning on` + `Secure Boot OFF`）的测试机上使用自建测试证书签名后安装。**严禁使用来路不明的过期/泄露证书，且切勿在 `testsigning on` 状态下登录内核反作弊网游。**

---

## 六、开箱即用指南（双模式分层）

### 模式 A（推荐 · 日常 / 游戏免签名模式 · 前三轴零内核驱动）

适合绝大多数游戏与日常用户：**无需安装驱动、无需开启测试签名、兼容反作弊游戏**。

1. **双击启动并完成自动体检**  
   解压整包后双击 **`GV100_Tuner_Studio.exe`**（自动请求管理员 UAC）。首次启动会自动弹出 **「3 步开箱即用指南」**，同时在后台自动锁定目标 V100（多卡自动跳过亮机卡）并备份纯净原厂 `vbios_stock_*.bin`。
2. **一键套用预设并保存生效**  
   点击弹窗中的 **「★ 套用『游戏免签名』预设并开始」**（核心 `+382 MHz` / V/F `+150 MHz` / 功耗 `+17%` / HBM2 保持原厂 `877.5 MHz`），在「调校」页点击 **「保存配置」**（自动写入原生 `Class\...\vbios` 键）：
   - **消费版 / 魔改 WDDM 驱动（如 RainCandy 582.41）**：直接点击 **「热重载(免重启)」**，约 2~3 秒立即生效（接显示器会有短暂闪屏，纯计算卡几乎无感）；
   - **官方 NVIDIA GRID 驱动（如 582.78）**：界面会自动提示热重载已禁用，点击 **开始菜单 → 重启**（请勿使用“关机再开”的快速启动）即可生效。
3. **实时微调 V/F 曲线与秒级回滚**  
   切到 **`V/F 曲线`** 标签页，拖动滑块或点击快捷芯片（`+0 / +150 / +180 / +210 / +225`）并点 **`立即实时应用`**，即可 5 ms 免重启观察 127 点硬件曲线与稳定性；随时可点 **`恢复原厂`** 秒回出厂态。

> [!NOTE]
> **更新或重装 NVIDIA 驱动后怎么办？**  
> 重装显卡驱动会清空注册表 `Class\...\vbios` 键。`v0.4` 启动时会自动比对你的存档与当前 Class 键，一旦检测到驱动重装导致覆盖丢失，会在「设备与驱动」页高亮提示并提供**一键补写**。

### 模式 B（进阶 · 科研 / 跑分满血四轴模式，含 HBM2 显存超频）

适合需要冲击 **`1,034 GB/s` HBM2 显存超频**，或本机存在**关机 `pnputil /remove-device` 删键脚本**的用户：

1. 在测试机开启 `testsigning on` 并用本地自建测试证书签名 `drivers/unsigned/gv100hbm_locked.sys`（及需要时签名 `gv100vbios.sys`），放入同目录的 `drivers/` 或自选文件夹。
2. 打开 `GV100_Tuner_Studio.exe` → 切到 **「设备与驱动」** → 点击 **「安装 / 更新驱动服务」**（`v0.4` 会自动优先发现本地 `drivers/` 目录）。
3. 切到 **「调校」** → 选择 **`科研满血（四轴+HBM2）`** 预设（`+382 / VF +150 / HBM 1026 MHz / +17%`）→ 点击 **「保存配置」** → **正常重启 Windows**（勿用快速启动）。
4. 重启后确认右上角显示 **`● 零常驻`**，顶部 KPI 卡片以 **`HBM2 实测`**（硬件周期计数器实测频率）为准，而非 `nvidia-smi` 的静态 VBIOS 频率表值。

---

## 七、运维、恢复与故障兜底

- **CPU 超频 / 临时拔卡前无损暂停**（完整保留 `boot_profile.json` 与补丁镜像）：
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\pause_gpu_tuner.ps1"
  ```
  插回 V100 后一键恢复（再重启一次生效）：
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\resume_gpu_tuner.ps1"
  ```
- **仅恢复原厂频率 / 功耗**：打开 GUI → 点击 **「恢复原厂」** → 消费版驱动可直接点「热重载(免重启)」，GRID 驱动或已超 HBM2 时正常重启即可。
- **彻底卸载驱动、Class 键与开机任务**：在 GUI「设备与驱动」页点击 **「卸载驱动与开机任务」**，或用管理员 PowerShell 运行（`v0.4` 已修复多卡环境仅对白名单 V100 恢复 ECC，不再误触亮机卡）：
  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\tools\restore_stock_env.ps1" -DisableTestSigning
  ```
- **极端参数卡死 / NVML 报 `Not Found` 的冷启兜底**：  
  所有修改均绝不触碰 SPI Flash。如果激进参数导致显卡进入半初始化状态（例如重启后设备管理器报错或 NVML 找不到 GPU），只需**完全关机 → 拔掉主机电源线等待 30 秒让主板与卡上电容彻底放空 → 重新通电开机**即可 100% 恢复出厂硬件态。
- **关于 Windows 快速启动（Fast Startup）**：  
  原生 Class 键和开机任务均要求完整的内核重新初始化。请始终使用 Windows **「重启」**而非「关机后再按开机键」，或关闭快速启动（`powercfg /h off`）。`v0.4` 会在检测到快速启动开启时自动提醒。

---

## 八、更新日志（Changelog）

### `v0.4`（2026-12-11 · 多卡异构 + 全段 4F/通用 VBIOS + 免驱动原生 Class 键 + 3 步开箱即用）
- **核心修复 · 全段通用 VBIOS 校验和引擎（彻底打通 `88.00.4F.00.09`）**
  - 重写 `vbios_patcher.py`，由硬编码 `0x1E400` 升级为完整 `55AA/PCIR` + `VN/NPDS (ct=0xE0)` 链式遍历与覆盖完整性核验，彻底解决 `88.00.4F.00.09` 等新版固件因多段长度差异导致第二校验和未更新（如 `0x3DDFF`）而无法点亮的问题。
  - 使用社区真机 `88.00.4F.00.09`（327,680 B）原厂与点亮固件完成 **100% 逐字节零差异**回归验证；新增 OEM 功耗表 `tgp_index` 越界防护与透明 BIT 表修改摘要（清晰标注 `BIT_C[2]` 4 字节 V/F 解锁与 VPState/TGP 变更）。
- **新增 · 双模式产品分层与原生 `Class` 键免驱动直写**
  - 将「**★ 游戏免签名（前三轴）**」（核心 + 功耗 + V/F，零内核驱动、免测试签名、兼容 BattlEye / EAC 反作弊）与「**科研满血（四轴+HBM2）**」明确分层，新增全新 4 预设栏（原厂 / 游戏免签名 / 科研满血 / 低温节能）。
  - 在未安装 `gv100vbios.sys` 的干净环境默认启用原生 `Control\Class\{4d36e968-...}\000X\vbios` 直写通道；已装 `gv100vbios.sys`（或使用关机删键脚本）的老用户无缝保留微驱动通道，并可在「设备与驱动」页自由切换。
  - 新增消费版 / 魔改 WDDM 驱动 **`热重载(免重启)`**（`pnputil /restart-device` 约 3 秒生效/回滚），同时内置官方 NVIDIA GRID 驱动（`nvgrid*.cat` / `nvdm*.cat`）与已超 HBM2 状态**硬性拦截防护**，避免在 GRID 驱动下触发 `DxgKrnl Event 456` / 代码 31。
  - 新增**驱动重装 Class 键漂移检测**与一键补写提醒。
- **全面重构 · 异构多卡与双驱动隔离**
  - 针对「消费亮机卡（如 GTX 960）+ 单/多张 Tesla V100」场景，全面重构 NVML 双驱动优选加载、NvAPI V/F 控制器、PPO 解除器、VBIOS 导出器、Class 键映射与 `restore_stock_env.ps1`，全链路严格按 PCI BDF 锁定白名单 V100，杜绝误操作亮机卡并修复旧版 `nvmlShutdown()` 句柄泄漏。
  - GUI 顶部新增 **目标 GPU 下拉切换器**，「设备与驱动」页新增**多卡同步应用开关**与可点击的本机 NVIDIA 显卡清单表。
- **开箱即用体验与防误导遥测加固**
  - 新增首次启动 **「3 步开箱即用指南」**（含右上角 `? 指南` 常驻入口）、首次启动自动导出原厂 VBIOS 与本地 `drivers/` 目录自动发现，大幅降低新手上手门槛。
  - `--boot-apply` 增加 10 秒有界探测 + 180 秒进程看门狗 + 计划任务 5 分钟硬超时，杜绝异常环境下开机任务永久挂起。
  - 新增易失标志 `RuntimeBootGuard\MeteredThisBoot` 解决重启后未超显存却残留显示旧实测频率的问题，并在启动 HBM 服务前清空上次诊断键值。
  - 增强监控防误导提示：核心温度 `≥70 °C` 时提醒热点温度可能接近 87 °C 降频线、`ECC OFF` 时醒目提示无错误计数记录、新增快速启动（`HiberbootEnabled`）检测与 30 秒断电冷启恢复指引。

### `v0.3`（2026-12-09 · 四解锁 + 实时 127 点 V/F 曲线图版）
- **新增独立顶级「V/F 曲线」标签页与实时硬件曲线图**：实读 NvAPI `0x21537AD4` 全部 127 个硬件 V/F 频点，同屏对比原厂基准 / 当前生效 / 实时预览曲线、温度感知 `VRel` 电压墙、交互式悬停十字准星与 5 档快捷偏移芯片。
- **2.0 GHz 突破与逐位算力实证**：实测 `2010 MHz` 顶盖 + `V/F +225 MHz` + `HBM2 1026 MHz` + `351 W` 达成 Tensor `94.70 TFLOPS`、FP32 `19.68 TFLOPS`、Time Spy `~16,200`，`634/634` 帧 SHA-256 零错配、`0/0` ECC。
- **新增运维工具脚本**：随包提供无损 [pause_gpu_tuner.ps1](tools/pause_gpu_tuner.ps1) 与 [resume_gpu_tuner.ps1](tools/resume_gpu_tuner.ps1)。

### `v0.2`（2026-12-06 · 方案 A V/F 曲线偏移集成）
- 动态 VBIOS 修补器新增 **方案 A** `BIT_C[2]` (`CLK_DOMAIN 3.0`) GPCCLK `[-500, +500] MHz` 4 字节偏移解锁。
- 新增纯用户态 `vf_controller.py` 及 `--boot-apply` 开机自动应用步骤，实测 `1912 MHz / VF +180 MHz / 350 W` 达成 Tensor `92.21 TFLOPS` / FP32 `19.11 TFLOPS`。

### `v0.1`（2026-12-04 · 内部测试初版）
- 首发便携单文件 `GV100_Tuner_Studio.exe`，实现核心上限 / HBM2 35 档 / 功耗墙（含跨版本纯内存 PPO `0xFD` 解除）三轴内存态解锁、用户态 VBIOS 导出、HVCI 静态审计通过的 `v1.2.0.0` 双微驱动与 44.55 分钟热稳态验证。

---

## 九、风险提示与免责声明

1. **硬件、热点与显存风险**：尽管绝不刷写物理 SPI Flash，但超出安全阈值（核心上限 `> +382 MHz`、V/F 偏移 `> +180 MHz`、HBM2 `> 1026 MHz` 或 `< 756 MHz`、功耗 `> +17%`）仍可能导致 ECC DBE、HBM2 显存页永久退役、计算静默出错、`0x116` 蓝屏或供电接口过热。**强烈建议始终保持 `ECC = Enabled`**（关闭 ECC 时驱动不会记录内存纠错计数），并在烤机时注意核心 `~70 °C` 时硅片热点可能已达 `~85 °C`（逼近降频线）。
2. **反作弊兼容性提示**：仅使用「免驱动原生 Class 键（前三轴）」且系统保持 `testsigning off` 时，不包含任何第三方内核驱动；若为了第 4 轴 HBM2 显存开启了 `testsigning on` 或部署了自签微驱动，**严禁在该状态下登录使用内核反作弊（BattlEye / EAC / Vanguard 等）的网游账号**。
3. **社区反馈**：如在其他 V100 型号、其他 VBIOS 版本或新版本驱动遇到问题，欢迎提交 Issue 并附上 `boot_profile.json`、`boot_apply_receipt.json` 与 GUI「日志」页内容。

---

## 十、参考项目与开发贡献致谢

### 10.1 上游参考项目与社区致谢

本项目的底层硬件分析、VBIOS 内存覆盖范式与多环境实证得益于 GPU 开源研究社区与热心实测用户，特此致谢：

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
| **[physicsdolphin/nv-uefi-unlocker](https://github.com/physicsdolphin/nv-uefi-unlocker)** | 为项目阶段 C1 评估 UEFI 预启动 DXE 解锁可行性提供了重要范式参考（评估后最终定型为 Windows 端零常驻架构）。 |
| **[GamersNexus — NVIDIA TITAN V 超频与实测电压分析](https://gamersnexus.net/guides/3172-nvidia-titana-v-gpu-core-vs-hbm2-memory-overclocking)** | 提供同核心 GV100（TITAN V）实测核心电压与 V/F 曲线正向偏移对照数据，直接推动了“不加压突破 V100 `1785 MHz` `VRel` 墙冲击 2.0 GHz”的研究路线。 |
| **社区实测与反馈贡献者** | 特别感谢提供真实 `88.00.4F.00.09` 原厂/点亮固件样本、`GTX 960 + 2× V100` 双驱动多卡排障反馈、RainCandy 582.41 原生 `Class` 键 + `pnputil /restart-device` 免重启热重载实测以及“前三轴免签名游戏模式”分层思路的热心社区用户！ |

### 10.2 开发贡献与 AI 协作说明

**GV100 Tuner Studio** 由项目发起人主导硬件工程与实机验收，并与 AI 协作者深度联合开发完成：

- **项目发起人与维护者**：负责整体产品方向、安全边界决策与硬件平台搭建，承担全部真机重启验证（含 GRID 驱动热重载边界实机排障）、散热与供电评估、3DMark Time Spy 跑分、真实网游稳定性观察以及 UI/UX 开箱体验验收评审。
- **主力 AI 开发者 — Antigravity（Google DeepMind / Gemini）**：
  - **底层逆向与四解锁核心突破**：定位 `nvlddmkm` `WAR1` 功耗钳位（`CL <= 0x015A30DD`）与物理 InfoROM `PPO (0xFD)` 300 W 遗留限制，研制跨驱动版本纯内存态 `nvmlInternalGetExportTable`（`RmControl 0x2080E61E`、实时动态证明 `flags == 0`）PPO 解除器；逆向推导 GV100 `VRel(T)` 温度电压墙与方案 A 4 字节 `BIT_C[2]` GPCCLK `±500 MHz` V/F 曲线偏移解锁。
  - **反 BYOVD 内核微驱动（`v1.2.0.0`）**：设计、编写并静态审计两款零 IOCTL、符合 HVCI 静态规范的微驱动——`gv100vbios.sys` 与 `gv100hbm_locked.sys`，并完成 WDK `InfVerif /v /u` 微软证明签名 `.cab` 打包。
  - **桌面端套件与多卡演进（`v0.1` → `v0.4`）**：完成独立便携版 `GV100_Tuner_Studio.exe` 全部功能开发，涵盖全链式 `55AA/PCIR`+`VN/NPDS` 动态 BIT 修补引擎、原生 Class 键免驱动通道与 GRID 安全热重载防护、异构多卡与双驱动 PCI BDF 隔离、3 步开箱即用指南、实时 127 点硬件 `VfCurveCanvas` 图表、防卡死 `--boot-apply` 引擎以及全套自动化回归与可视化截图验收测试。
  - **确定性验证测试套件**：开发 `exp_b3_core_verify.py`（327,680 线程逐位 SHA-256 Tensor/FP32 算力校验）、`exp_a_hbm_gate.py`（1-bit 注入自检 + 7-pattern/Rowhammer 显存门禁）与 `exp_sweetspot_soak.py`（44.55 分钟连续热平衡稳态烤机）。
- **前期调研与技术审阅 — OpenAI Codex**：
  - **前期调研与验证路线**：汇总 Volta 及相近专业卡公开解锁案例，提出「原厂基线 → 分轴验证 → 组合负载与回退」的串行验证方案，并通过本地 MCP 信箱协作同步复核意见。
  - **发布证据与驱动核验**：核对实验日志、驱动与提交包 SHA-256、UEFI 方案边界、HVCI 静态与运行态验证范围，以及 `1053 MHz` ECC 故障档的发布准入审阅。
- **早期原型与独立复核 — DeepSeek**：
  - **早期 HBM2 原型与路线排错**：早期实现 WDM 实验驱动（`gv100hbm.sys`）验证了 `0x98BC98` 多播写、16 分区 PLL 读回与 36-bit DRAM 周期测频；并排除用户态 BAR0 映射与 R580 注册表持久化等阻断点，明确了改用 `gv100vbios.sys` 内核注入的设计边界。
  - **候选工具与报告独立复核**：编写早期离线 VBIOS 候选构建与回读/压测脚本（`build_vbios_candidates.py`、`dump_running_vbios.py` 等），并对 `2026-12-02` 报告进行独立复核，指出了 `350 W` 软上限与 `enforced` 限制分离（后续通过 PPO `0xFD` 解除器彻底解决）及全程 `ECC=Enabled` 认证口径。
