# 10Gbps USB 3.2 (5口直出) + 3口隔离 USB 2.0 桌面 Hub 工程落地文档（v2.0 原厂手册校验版）

> **版本说明**：本版已基于 `docs/datasheets/` 目录中下载的 **15 份原厂官方 Datasheet PDF** 与 **立创商城实时库存接口** 完成二次逐项校对，修正了封装、配置电阻、供电耐压、使能极性、隔离爬电距离及缺货料号。  
> **目标工艺**：立创 EDA 专业版，**6 层沉金 + 盘中孔 + `JLC06161H-3313` 阻抗控制**，尺寸 **100mm × 90mm**（≤10×10cm，适配嘉立创 6 层免费打板券）。

---

## 1. 规格定义与设计红线

| 维度 | 规格指标 | 设计红线 / 强制要求 |
| :--- | :--- | :--- |
| **上行数据口** | 1× USB 3.2 Gen 2 Type-C (10Gbps) | **纯 UFP 数据口；硬件物理禁止 PD 反向充电、禁止 5V 倒灌回主机** |
| **高速下行口（5 口）** | 2× USB 3.2 Type-C (10Gbps)<br>3× USB 3.2 Type-A (10Gbps) | 全部由 `USB7206C` **一级原生直出，零高速级联**；C 口支持正反插与插入后上电 |
| **隔离下行口（3 口）** | 1× 隔离 USB 2.0 Type-C (480Mbps)<br>2× 隔离 USB 2.0 Type-A (480Mbps) | **三口共隔离地 (`ISO_GND`)**，与主机/主地物理隔离（数据 5kVrms + 电源 500V~1500VDC） |
| **独立供电输入** | 1× 独立 Type-C PD 输入口 | 默认诱骗 **20V**（兼容 12V/15V，建议配 65W~100W PD 电源） |
| **输出供电能力** | 高速 C 口：5V / 3A ×2<br>高速 A 口：5V / 1.5A ×3<br>隔离 3 口：5V / 共 3A（C 口 1.5A、A 口各 1A） | 每口配**独立限流负载开关 + 大容量储能电容 + 超低容 ESD** |
| **固件需求** | **0 代码** | 全芯片硬件引脚/配置电阻直启，无需编写固件 |

---

## 2. 系统架构与电源树

### 2.1 数据信号架构图

```text
[电脑主机 USB-C 10G 上行]
         │ (TX1/RX1, TX2/RX2, D+/D-, CC1/CC2)
   [HD3SS3220 #1]  ◄── ADDR=NC(GPIO), PORT=GND(纯UFP), DIR经200kΩ上拉至VCC33
         │ (10Gbps TX/RX + USB 2.0 D+/D-)
┌────────┴─────────────────────────────────────────────────────┐
│                Microchip USB7206C (100-VQFN)                  │
│   25MHz晶振 | RBIAS=12kΩ(1%) | VDD33=3.3V | VCORE=1.15V(1.3A) │
│    强制Strap: STRAP1=10k↓, STRAP2=200k↓, STRAP3=200k↓        │
└──┬────────┬────────┬────────┬────────┬───────────────────┬───┘
   │P1(10G) │P2(10G) │P3(10G) │P4(10G) │P5(10G)            │P6(USB 2.0 Only)
   ▼        ▼        │        │        │                   ▼
[HD3SS3220][HD3SS3220]        │        │            [TI ISOUSB211DPR] (BSSOP-28)
 #2(DFP)    #3(DFP)  │        │        │                   ║  ◄── PCB 全层隔离净空(≥8.15mm)
   │        │        │        │        │                   ▼
[3.2 C1] [3.2 C2] [3.2 A1] [3.2 A2] [3.2 A3]       [沁恒 CH334P] (QFN-16, 4口2.0 Hub)
 (10G)    (10G)    (10G)    (10G)    (10G)          ├─► [TUSB320IRWBR] ─► 隔离 2.0 Type-C
                                                    ├─► 隔离 2.0 Type-A 1
                                                    └─► 隔离 2.0 Type-A 2
```

### 2.2 完整电源树（Power Tree，已核对全芯片耐压上限）

```text
[独立 PD 供电 Type-C (16P, C165948)]
        │ (CC1/CC2 接 CH224D [C3975094], CFG1=NC 请求 20V, VBUS原生耐压24V)
        ▼
[5A 贴片保险丝 + SMBJ22A TVS (钳位≤35.5V < 36V)] ──► VIN_20V 主母线 (兼容 9V~24V)
        │
        ├──► [Buck #1: SCT2450QSTER (C2929524)] ──► 5V_BUS_C (5V / 5A)
        │       ├─► 3.2 Type-C #1 VBUS (HD3SS3220#2 ID → 1G06反相 → TPS2557 3A开关)
        │       ├─► 3.2 Type-C #2 VBUS (HD3SS3220#3 ID → 1G06反相 → TPS2557 3A开关)
        │       └─► HD3SS3220 #1/#2/#3 的 VDD5 (Pin30, 需 4.5V~5.5V)
        │
        ├──► [Buck #2: SCT2450QSTER (C2929524)] ──► 5V_BUS_A (5V / 5A)
        │       ├─► 3.2 Type-A #1 VBUS (TPS2553DDBVR 1.5A 高有效限流开关)
        │       ├─► 3.2 Type-A #2 VBUS (TPS2553DDBVR 1.5A 高有效限流开关)
        │       ├─► 3.2 Type-A #3 VBUS (TPS2553DDBVR 1.5A 高有效限流开关)
        │       └─► ISOUSB211 主侧 VBUS1 (Pin1, 5V)
        │
        ├──► [Buck #3: SY8303AAIC (C2937216, TSOT-23-8)] ──► VDD_3V3 (3.3V / 3A)
        │       ├─► USB7206C 全部 VDD33 / VDDIO (满载约 100mA)
        │       ├─► HD3SS3220 #1/#2/#3 的 VCC33 (Pin8) 与 DIR 上拉参考
        │       └─► [Buck #4: SY8089AAAC (C78988, SOT-23-5)] ──► VCORE_1V15 (1.146V / 2A)
        │               └─► USB7206C 全部 VCORE (满载约 1.31A，严禁超 1.21V!)
        │
        └──► [隔离电源模块: URB2405YMD-15WR3 (C22391375)] (9~36V 输入 -> 隔离 5V / 3A)
                ║  ◄── 跨越 PCB 隔离槽
                ▼
             [ISO_5V / ISO_GND 隔离电源域]
                ├─► 隔离 2.0 Type-C VBUS (TUSB320 ID → TPS2552DBVR 1.5A 低有效开关)
                ├─► 隔离 2.0 Type-A #1 VBUS (TPS2553DDBVR 1A 限流开关, EN接ISO_5V)
                ├─► 隔离 2.0 Type-A #2 VBUS (TPS2553DDBVR 1A 限流开关, EN接ISO_5V)
                ├─► ISOUSB211 副侧 VBUS2 (Pin28, 5V)
                └─► [LDO: RT9013-33GB (C47773)] ──► ISO_3V3 (3.3V / 500mA)
                        └─► CH334P (V5与VDD33共接ISO_3V3降发热) + TUSB320IRWBR (VDD)
```

---

## 3. 分页原理图级精准设计规范（对照原厂 Datasheet 校验）

建议在立创 EDA 专业版中建立 **6 页原理图**，以下参数均已从 `docs/datasheets/` 原厂 PDF 逐一核实：

### Sheet 1：`01_Power_PD`（PD 20V 供电与 4 路 Buck 转换）

1. **PD 独立供电口（`CH224D`，QFN-20，`C3975094`，现货 >10,000）**
   * *选型升级理由*：原计划 `CH224K (C970725)` 当前立创缺货且 `VBUS` 耐压仅 13.5V；改用 **`CH224D (C3975094)`** 现货充足，且 `VBUS` 原生耐压 **24V**、`CC1/CC2` 原生耐压 **20V**、内置 3.3V 稳压输出（外接 `1uF` 到 `VDD` Pin7 即可，无需限流降压电阻）。
   * **连接器**：`TYPE-C-31-M-12`（16-Pin，`C165948`，额定 20V/5A），丝印标 **`POWER IN ONLY (PD 20V)`**。
   * **20V 诱骗配置**（`CH224DS1.pdf` p.3~4）：
     * `CFG2` (Pin13)、`CFG3` (Pin12) 悬空；
     * `CFG1` (Pin19) 对 GND 预留一颗 0402 焊盘 **`R_CFG1` 默认不焊（NC = 20V）**（焊 `56kΩ`=15V，`24kΩ`=12V，`6.8kΩ`=9V）；
     * **仅启用 PD 协议屏蔽 A 口快充**（p.4 Section 5.5）：`CH224D` 的 `UDP` (Pin8) 与 `UDM` (Pin9) **直接短接在一起**，不连接 Type-C 母座 D+/D-；
     * `VBUS` (Pin2) 直接接输入 VBUS（并放 `1uF/35V` 去耦），`VDD` (Pin7) 接 `1uF` 到 GND；不外挂 NMOS 时 `GATE/NMOS#/ISP/ISN/DRV` 按手册留空或接参考电路。
   * **输入保护**：入口串联 **5A 贴片保险丝** + 并联 **`SMBJ22A`（`C113993`）单向 TVS**（反向关断 22V，最大钳位 **35.5V < 后级 36V 耐压上限**，不要用钳位 38.9V 的 SMBJ24A）。

2. **双路 5V/5A 主 Buck（`SCT2450QSTER`，ESOP-8，`C2929524`）**
   * 依据 `SCT2450.pdf` p.14 官方推荐参数：
     * 基准电压 `VREF = 0.8V ±1%`；
     * **5.0V 输出反馈电阻**：`R_TOP (R5) = 53.6kΩ (1%)`，`R_BOT (R6) = 10.2kΩ (1%)`；
     * **开关频率 500kHz 设置**：`RT/CLK` 引脚对 GND 接 **`200kΩ (1%)`**（公式 $R_3(\text{k}\Omega) = 100000 / f_{SW}(\text{kHz})$）；
     * **输入 UVLO 设置**：可通过 `EN` 分压设为 ~8.5V 开启，防止误插 5V 弱充电头导致系统反复重启；
     * **电感与电容**：`10uH / ≥7A` 一体成型电感，输入 `10uF/35V` ×2，输出 `22uF/10V` ×3 + `100uF` 固态电容。

3. **3.3V/3A Buck（`SY8303AAIC`，TSOT-23-8，`C2937216`）**
   * 输入耐压 `4.5V~40V`，基准 `VREF = 0.6V`。
   * **3.3V 反馈电阻**：`R_TOP = 45.3kΩ (1%)`，`R_BOT = 10.0kΩ (1%)`（理论输出 `3.318V`）；配 `4.7uH / ≥4A` 电感。

4. **1.15V/2A 核心供电（`SY8089AAAC`，SOT-23-5，`C78988`）**
   * 输入接 `VDD_3V3`（2.7V~5.5V 范围），基准 `VREF = 0.6V ±2%`（0.588V~0.612V）。
   * **1.15V 精准反馈电阻**（`USB7206C` `VCORE` 绝对最大耐压 `+1.21V`！）：
     * `R1 (上电阻) = 9.1kΩ (0.5%或1%)`，`R2 (下电阻) = 10.0kΩ (0.5%或1%)` $\rightarrow$ 标称输出 **`1.146V`**，最坏偏差 `1.146 × 1.02 × 1.01 = 1.180V < 1.21V`，绝对安全！
     * `R1` 两端并联 **`22pF`** 前馈电容（`SY8089A.pdf` p.1 典型应用）；电感选 **`2.2uH / ≥3A`**，输出 `22uF` ×2。
   * **上电时序天然合规**（`USB7206C.pdf` p.42）：`VCORE_1V15` 由 `VDD_3V3` 降压产生，天然保证 `VCORE` 晚于/同步于 `VDD33` 建立（满足 $t_{VDD33} \ge 0\text{ ms}$）。

---

### Sheet 2：`02_Upstream_UFP`（上行 10G Type-C 与绝对禁反充死锁）

1. **连接器**：24-Pin 全功能 USB 3.2 Type-C 母座（`TYPE-C 24P QT`，`C2681555`）。
2. **`HD3SS3220RNHT #1`（WQFN-30-EP，`C2155924`）纯硬件 UFP 精准引脚配置**（`HD3SS3220.pdf` p.3~5, p.26）：
   * `ADDR` (Pin22)：**悬空 (NC)** $\rightarrow$ 纯硬件 GPIO 模式；
   * `PORT` (Pin4)：**直连 `GND`** $\rightarrow$ 锁定 **纯 UFP（从设备）模式**（只呈 5.1kΩ Rd，绝不对外广播或供电）；
   * `VDD5` (Pin30)：接 `5V_BUS_C`（旁路 `0.1uF` + `1uF`）；
   * `VCC33` (Pin8)：接 `VDD_3V3`（旁路 `0.1uF`）；
   * `ENn_CC` (Pin29) & `ENn_MUX` (Pin12)：均直连 `GND`（常使能）；
   * **`DIR` (Pin11，强制必接！)**：经 **`200kΩ` 上拉电阻接到 `VCC33`（3.3V）**！*（原厂 p.3 强调必须安装 200kΩ 上拉才能正常工作；p.5 规定绝对最大耐压 `VCC33 + 0.3V`，严禁上拉到 5V！）*
   * `VBUS_DET` (Pin5)：经 **`900kΩ`** 串联电阻接上行 Type-C 母座 `VBUS`；
   * `CURRENT_MODE` (Pin3)：UFP 模式下不关心，悬空（内部有 250kΩ 下拉）；`ID`/`INT_N`/`SDA`/`SCL`/`VCONN_FAULT_N` 开漏脚在 UFP 模式下悬空或经 200kΩ 上拉。
3. **物理禁止反向充电与 5V 倒灌（4 条死锁规则）**：
   * 上行母座 `VBUS` **绝不连接**任何板内 `5V_BUS_*` 或 `VIN_20V`！
   * 上行母座 `VBUS` 仅接：
     1. 经 `900kΩ` 到 `HD3SS3220 #1` 的 `VBUS_DET` (Pin5)；
     2. 经官方精确分压 **`43kΩ` 上拉 + `49.9kΩ` 下拉到 GND**（`USB7206C.pdf` p.11 原厂电路）$\rightarrow$ `USB7206C` 的 `VBUS_MON_UP` (`PF30`)；
     3. `0.1uF/16V` 去耦 + VBUS ESD 管。
4. **高速信号与 ESD**：
   * 上行 4 对高速线（`TX1±/RX1±/TX2±/RX2±`）在母座与 `HD3SS3220 #1` 之间放置 **2 颗 `TPD4E02B04DQAR`（`C106794`，0.25pF）**；
   * **`USB7206C` 发往主机的 `TX±`** 串联 **`0.1uF`（0402 X7R）** AC 耦合电容（`HD3SS3220.pdf` p.27：仅 TX 需串 100nF）。

---

### Sheet 3：`03_USB7206C_Core`（10G 主控与强制 Strap 电阻表）

依据 `USB7206C.pdf`（DS00003850A）p.11~20、p.38~42 核对以下**全部必接外围电路**：

1. **时钟与基准**：
   * 晶振：`X322525MOB4SI`（25.000MHz, 12pF, `C9006`）接 `XTALI/XTALO`，配两颗 `18pF`（按杂散电容 3pF 算 $2 \times (12-3)=18\text{pF}$）NP0/C0G 0402 负载电容；
   * **`RBIAS`**：**`12.0kΩ ±1%`** 0402 电阻紧贴芯片引脚直连干净 GND；
   * **`RESET_N`**：`10kΩ` 上拉至 `VDD_3V3` + `1uF` 电容至 GND（或配一颗 2.93V 复位芯片如 `SGM809`）。
2. **强制硬件 Strap 配置电阻表（不外挂 SPI Flash 时全部为 Mandatory！）**：

| 引脚名 | 复用引脚 | 推荐电阻接法 | 实现功能（核对自 `USB7206C.pdf` p.16~18） |
| :--- | :--- | :--- | :--- |
| **`CFG_STRAP1`** | — | **`10kΩ` 下拉至 GND** | 与 STRAP2 共同选择唯一的 **Configuration 3**（表 3-4） |
| **`CFG_STRAP2`** | — | **`200kΩ` 下拉至 GND** | 选择 **Configuration 3**（表 3-4） |
| **`CFG_STRAP3`** | — | **`200kΩ` 下拉至 GND** | 手册 p.17 强制要求必须经 200kΩ 下拉至 GND |
| **`CFG_NON_REM`** | — | **`200kΩ` 下拉至 GND** | 全部 6 个端口均配置为可插拔端口（表 3-2） |
| **`CFG_BC_EN`** | `SPI_D0` | **`10kΩ` 下拉至 GND**（或 `200kΩ` 下拉） | `10kΩ↓`=仅 Port1/2 (两高速C口) 开 BC1.2；`200kΩ↓`=全关 BC1.2（表 3-3） |
| **`SPI_D[1:3]` / `SPI_CLK`** | — | 各经 **`10kΩ` 弱下拉至 GND** | 手册 p.11 规定不使用 SPI Flash 时弱下拉到 GND |
| **`VBUS_MON_UP`** | `PF30` | 上行 VBUS 经 **`43kΩ` / `49.9kΩ`** 分压 | 检测主机 VBUS 状态（5V 分压至 ~2.68V，严禁直连 5V） |
| **`I2S_*` / `MSTR_I2C_*` / `SLV_I2C_*`** | `PF3~7` 等 | 经 `10kΩ` 弱下拉至 GND（可预留 SLV_I2C 测试点） | 手册表 3-6 规定未用功能弱下拉至 GND |

3. **电源去耦与满载功耗校验（p.40 Table 9-2）**：
   * 实测 5×10G + 1×2.0 全速并发电流：`VCORE (1.15V) ≈ 1.31A`，`VDD33 (3.3V) ≈ 97mA`；
   * **每个 `VCORE` 引脚**和**每个 `VDD33` 引脚**旁必须就近放置一颗 `0.1uF` (0402) 陶瓷电容，大焊盘 EPAD 打 5×5 地过孔阵列。
4. **端口电源控制与过流反馈（`PRT_CTL1~6`）**：
   * 在 Configuration 3 下，`PRT_CTL1~6`（对应 `PF17~13, PF28`）在端口使能时处于**内部上拉高电平输入状态**（同时监测外部低有效过流 `FAULT` 信号），端口禁用时输出低电平；
   * 3 个 10G Type-A 口（Port 3~5）的 `PRT_CTL3~5` 可直接接高有效限流开关 **`TPS2553DDBVR` (`C521201`)** 的 `EN`（并串联 `1kΩ` 电阻或将开漏 `FAULT` 接回 `PRT_CTL` 按 `EVB-USB7206` 评估板参考接法实现过流上报）；
   * 2 个 10G Type-C 口（Port 1~2）的 VBUS 由 `HD3SS3220` 的 `ID` 控开关主导，保证符合 Type-C 插入后才供电规范，`PRT_CTL1~2` 经 `10kΩ` 上拉至 `VDD_3V3`（或接限流开关 `FAULT` 引脚上报过流）；Port 6 的 `PRT_CTL6` 经 `10kΩ` 上拉至 `VDD_3V3`。

---

### Sheet 4：`04_Downstream_TypeC_10G`（2 路 10Gbps Type-C 下行口）

每路配置：**1× 24P Type-C 母座 (`C2681555`) + 1× `HD3SS3220RNHT` (`C2155924`) + 1× `SN74LVC1G06DCKR` (`C7828`) + 1× `TPS2557DRBR` (`C130056`) + 2× `TPD4E02B04DQAR` (`C106794`)**：
1. **`HD3SS3220 #2 / #3` 纯硬件 DFP 精准配置**：
   * `ADDR` (Pin22) = **NC**（GPIO 模式）；
   * `PORT` (Pin4) = **接 `VDD5`（5V）**（纯 DFP 下行主机口）；
   * `CURRENT_MODE` (Pin3) = **经 `10kΩ` 上拉至 `VDD5`** $\rightarrow$ 广播 **3.0A (15W)**（若想降为 1.5A 则换 `500kΩ` 到 `VDD5`）；
   * `DIR` (Pin11) = **经 `200kΩ` 上拉至 `VCC33`（3.3V）**（强制要求！）；
   * `ENn_CC` (Pin29) & `ENn_MUX` (Pin12) = 接 `GND`；`VDD5` (Pin30) 放 `0.1uF + 10uF~100uF`（满足手册表 5.3 VCONN 储能要求）。
2. **`ID` 联动 3A 限流开关（插入才开 5V）**：
   * `HD3SS3220` 的 `ID` (Pin27，开漏低有效) 经 `200kΩ` 上拉至 `VDD5`，接到开漏反相器 **`SN74LVC1G06DCKR` (`C7828`)** 输入端；
   * `SN74LVC1G06` 输出端经 `10kΩ` 上拉至 `5V_BUS_C`，接到高有效 5A 限流开关 **`TPS2557DRBR` (`C130056`)** 的 `EN` (Pin4)；
   * **逻辑验证**：空载时 `ID=高` $\rightarrow$ `1G06输出=低` $\rightarrow$ `TPS2557关断 (VBUS=0V)`；插入设备握手成功 `ID=低` $\rightarrow$ `1G06输出=高` $\rightarrow$ `TPS2557导通 (VBUS=5V)`！
   * **3A 精准限流电阻**（`TPS2556_TPS2557.pdf` p.15 官方公式）：`ILIM` (Pin5) 对 GND 接 **`33.2kΩ (1%)`** $\rightarrow$ 保证最小限流 **3.00A**、最大限流 **3.59A**，稳带 3A 设备绝不误保护。
3. **滤波与 ESD**：每口 VBUS 输出放 `100uF/10V` + `0.1uF`；4 对 10G 线放 2 颗 `TPD4E02B04DQAR`，`D+/D-` 放 `USBLC6-2SC6`。下行 `TX±` 串联 `0.1uF` (0402) AC 耦合电容。

---

### Sheet 5：`05_Downstream_TypeA_10G`（3 路 10Gbps Type-A 下行口）

每路配置：**1× 9P USB 3.0 卧式母座 (`HC-USB3.0-L168-WJ`, `C7501851`) + 1× `TPS2553DDBVR` (`C521201`) + 1× `TPD4E02B04DQAR` (`C106794`) + 1× `USBLC6-2SC6` (`C7519`)**：
* `TPS2553DDBVR`（高有效 `EN`）：`IN` 接 `5V_BUS_A`，`EN` 接 `USB7206C` 对应 `PRT_CTL3~5`（或上拉至 `5V_BUS_A`）；
* **1.5A 限流电阻**（依据 `TPS2552_TPS2553.pdf`：`ILIM` 对 GND 接 **`16.9kΩ` 或 `18kΩ` (1%)**，对应 ~1.4A~1.5A 限流，画图时按 `TPS2552_TPS2553.pdf` p.14 表精准取值）；
* 输出放 `100uF/10V` + `0.1uF`；`SS_TX±` 串联 `0.1uF` (0402) AC 耦合电容。

---

### Sheet 6：`06_Isolated_USB2`（3 路共地隔离 USB 2.0：1C + 2A）

原理图上明确分隔 **主地 (`GND`)** 与 **隔离地 (`ISO_GND`)**：

1. **隔离电源（`URB2405YMD-15WR3`，`C22391375`，DIP 6-Pin）**
   * **引脚排列**（`URB2405YMD-15WR3.pdf` p.4 实测校验）：`Pin1:+Vin`、`Pin2:-Vin (GND)`、`Pin3:CNT (悬空=开启)`、`Pin4:-VO (ISO_GND)`、`Pin5:NC`、`Pin6:+VO (ISO_5V)`；
   * **重要实测提示（务必注意！）**：立创现货料号 `C22391375`（瑞达康兼容版）手册标称隔离耐压为 **500VDC**、**最小推荐负载电流 0.3A**（约 10% 满载，避免空载输出轻度飘高，我们在隔离侧自带 `ISOUSB211` + `CH334P` + 电源指示灯，若想更稳可在 `ISO_5V` 上并一颗 `51Ω/1W` 假负载电阻或确认空载电压在 5.15V 以内）；**若需要真正的 1500VDC 隔离且支持 0mA 空载稳压，建议在淘宝/金升阳授权店采购金升阳 Mornsun 原厂 `URB2405YMD-15WR3`（同封装引脚 100% 兼容直接焊上！）**。
   * 输入端配 `10uH` 差模电感 + `100uF/35V` 电解电容，输出端配 `220uF/10V` 电解 + `10uF` + `0.1uF`；后接 `RT9013-33GB` (`C47773`) 输出 `ISO_3V3` (500mA)。

2. **480Mbps USB 2.0 隔离器（主选 `TI ISOUSB211DPR`，BSSOP-28，`C5772877`）**
   * *采购提示*：`C5772877` 在立创国际站暂显示 Stock:0，建议优先在**国内立创商城 / 贸泽 / 淘宝正规芯片店**采购 `ISOUSB211DPR`（价格约 ¥30~45，免晶振最简洁）；若必须 100% 走嘉立创一站式 SMT 现货，可切换为 **`ADUM3165BRSZ-RL`（`C7457605`，SSOP-20，现货 1,434 颗，约 $17，需在副侧外配 1 颗 24MHz 晶振）**。
   * **`ISOUSB211DPR`（BSSOP-28）精准接法**（`ISOUSB211.pdf` p.3, p.24）：
     * **Side 1（主侧 `GND`）**：`VBUS1` (Pin1) 接 `5V_BUS_A`（`0.1uF + 1uF`）；`V3P3V1` (Pin2) 由内部 LDO 输出（接 `1uF + 0.1uF`）；**`VCC1` (Pin5) 接 `V3P3V1`**（用 3.3V 转 1.8V 显著降低芯片发热）；**Pin4 与 Pin11 (`V1P8V1`) 必须外部短接**并各就近放 `0.1uF + 1uF`；`GND1` = Pin3, Pin12；`UD-/UD+` = Pin7, Pin8 接 `USB7206C` Port 6；`EQ10/EQ11` (Pin9, 10) 接 `GND1`；`CDPENZ1` (Pin13) 接 `V3P3V1`（禁用 CDP）；`NC` (Pin14) 悬空。
     * **Side 2（隔离侧 `ISO_GND`）**：`VBUS2` (Pin28) 接 `ISO_5V`（`0.1uF + 1uF`）；`V3P3V2` (Pin27) 接 `1uF + 0.1uF`；**`VCC2` (Pin24) 接 `V3P3V2`**；**Pin18 与 Pin25 (`V1P8V2`) 必须外部短接**并各就近放 `0.1uF + 1uF`；`GND2` = Pin17, Pin26 接 `ISO_GND`；`DD-/DD+` = Pin22, Pin21 接 `CH334P` 上行 `DMU/DPU`；`EQ20/EQ21` (Pin20, 19) 接 `GND2`；`CDPENZ2` (Pin16) 接 `V3P3V2`；`NC` (Pin15) 悬空。

3. **隔离侧 4 口 USB 2.0 Hub（`CH334P`，QFN-16 3×3mm，`C5373042`，现货 36,897）**
   * **工业级低温升接法**（`CH334P.pdf` p.26）：将 `V5` (Pin15) 与 `VDD33` (Pin16) **共同接到外部 `ISO_3V3`**（绕过内部 5V→3.3V LDO，显著降低发热），各并 `0.1uF + 10uF` 电容；
   * **晶振特别提醒**（`CH334P.pdf` p.26）：`XI` (Pin2) 与 `XO` (Pin1) **已内置约 16pF 振荡电容，外接 12MHz 晶体时严禁再额外并联负载电容**！（也可留空启用内置时钟，但推荐焊 12MHz 裸晶体保 480Mbps 稳定性）；
   * `RESET#/CDP` (Pin13)：**完全悬空**；底板 EPAD (Pin0) 接 `ISO_GND`。

4. **隔离侧 3 个下行口（1C + 2A）**
   * **隔离 2.0 Type-C（`TYPE-C-31-M-12`, `C165948`）**：正反 `D+` 短接、正反 `D-` 短接，配 `USBLC6-2SC6` (`C7519`)；CC1/CC2 接 **`TUSB320IRWBR`（`C80170`，X2QFN-12）**：
     * `VDD` 接 `ISO_3V3`（支持 2.7V~5.5V），`ADDR` 悬空（GPIO 模式），`PORT` 经 `10kΩ` 上拉至 `ISO_3V3`（DFP 模式），`EN_N` 接 `ISO_GND`；
     * *手册说明*（`TUSB320.pdf` p.11~12）：GPIO 模式下 `TUSB320` 仅广播 Default USB 2.0 电流（500mA），但配合其低有效 `ID` 引脚（经 `200kΩ` 上拉）直接驱动低有效限流开关 **`TPS2552DBVR`（`C46506`，设 1.5A 限流）**，既保证插入才通 5V 的安全性，又允许实际设备平滑取电至 1.5A（绝大多数调试器/声卡/开发板都能稳定工作）。
   * **隔离 2.0 Type-A #1 / #2（`902-131A1011D10100`, `C2345`，卧式直插 4P，现货 55,950）**：各经一颗 **`TPS2553DDBVR`（`C521201`，EN 接 `ISO_5V`，`ILIM` 设 1.0A）** 供电，输出配 `47uF/10V` + `0.1uF` 与 `USBLC6-2SC6`。
   * **隔离口金属壳**：3 个隔离母座金属壳接 `ISO_GND`（绝不能连主地 `GND` 或整机公共金属外壳）。

---

## 4. 6 层 PCB 叠层与 Layout 铁律

### 4.1 嘉立创免费 6 层板叠层（`JLC06161H-3313`，100mm × 90mm）

| 层号 | 名称 | 用途分配 | 阻抗与参考 |
| :--- | :--- | :--- | :--- |
| **L1** | Top | **10Gbps 差分主走线层** + 全部核心贴片器件 | 参考 L2 GND：**85Ω 差分**（Microchip 推荐 85Ω±10%） |
| **L2** | Inner 1 | **完整参考地平面（主地 `GND` / 右侧 `ISO_GND`）** | 禁止在 10G 线正下方走线或割裂地平面 |
| **L3** | Inner 2 | USB 2.0（90Ω 差分）、CC、EN/FAULT、状态灯 | 参考 L2 GND |
| **L4** | Inner 3 | 主电源层（`VIN_20V`、`5V_BUS_C`、`5V_BUS_A`、`VDD_3V3`、`VCORE_1V15` / 右侧 `ISO_5V`） | 大电流电源加宽覆铜 |
| **L5** | Inner 4 | **完整参考地平面（主地 `GND` / 右侧 `ISO_GND`）** | 紧耦合 L4 电源与 L6 底层高速线 |
| **L6** | Bottom | 辅助 10G 走线 + `USB7206C` 背面 `0.1uF` 去耦电容 | 参考 L5 GND：**85Ω 差分** |

### 4.2 10Gbps 与隔离带 Layout 必检清单
1. **差分阻抗与等长**：10G `TX/RX` 按 **85Ω**（或 90Ω）阻抗、**对内等长 ≤ 5 mil**；USB 2.0 按 **90Ω**、**对内等长 ≤ 20 mil**。
2. **AC 耦合电容反焊盘掏空**：所有 10G `TX±` 串联的 `0.1uF` (0402) 焊盘正下方，**L2 地平面挖空**，避免阻抗跌落。
3. **ESD 器件穿心直连**：`TPD4E02B04DQAR` 采用 Flow-Through 直穿走线，**禁止拉 T 型短桩（Stub）**。
4. **换层对称回流孔**：10G 差分对如必须换层，在过孔旁 1mm 内**对称打 2 颗 GND 过孔**连 L2/L5。
5. **隔离带爬电距离（对照 `ISOUSB211.pdf` Rev D p.34！）**：`ISOUSB211DPR` 最新版爬电距离为 **8.15mm**。确保主地（`GND`）与隔离地（`ISO_GND`）在 **L1~L6 全部 6 层** 保持 **≥ 8.2mm** 净空带（`ISOUSB211DPR` 和 `URB2405YMD-15WR3` 正下方禁止任何铜皮），并在两器件之间的空闲带开一条 **≥ 2mm 宽全层机械隔离槽（Board Cutout）**。
6. **单面 SMT 省钱布局**：尽可能把全部细间距贴片 IC 和阻容放 L1 顶面，L6 背面仅留少量可轻松手焊的 0402 电容，只下嘉立创**单面 SMT**。

---

## 5. 分阶段上电调试指南（Bring-Up Checklist）

焊接完成后，**严禁直接插电脑！** 严格按以下 6 步验证：

1. **断电测短路与隔离绝缘**：
   * 测 `VIN_20V`、`5V_BUS_C`、`5V_BUS_A`、`VDD_3V3`、`VCORE_1V15` 对 `GND` 无短路；
   * 测 `ISO_5V`、`ISO_3V3` 对 `ISO_GND` 无短路；
   * **万用表兆欧档测 `GND` 与 `ISO_GND`、以及隔离口外壳与主口外壳之间电阻，必须为无穷大（OL）！**
2. **不插电脑，仅插 20V PD 电源空载上电**：
   * 串 USB 功率计观察输入应成功握手 **20V**（空载电流 ~50~150mA）；
   * 实测各电压轨：
     * `VIN_20V`：`19.5V ~ 20.5V`
     * `5V_BUS_C` / `5V_BUS_A`：`4.95V ~ 5.15V`
     * `VDD_3V3`：`3.25V ~ 3.35V`
     * **`VCORE_1V15`：`1.12V ~ 1.18V`（>1.20V 立即断电查 R1/R2！）**
     * `ISO_5V`（黑表笔接 `ISO_GND`）：`4.90V ~ 5.20V`（若用瑞达康模块空载略高于 5.25V，补一颗 `51Ω/1W` 假负载电阻在 `ISO_5V` 到 `ISO_GND`）
     * `ISO_3V3`：`3.25V ~ 3.35V`
3. **验证“绝对禁反充”与“Type-C 空载 0V”**：
   * 不插电脑，测**上行数据 C 口 `VBUS` 对 `GND` 必须为 `0.00V`**；
   * 空载测 2 个高速下行 C 口 + 1 个隔离 C 口的 `VBUS` 均为 **`0.00V`**（插 C-to-C 线接负载后立刻跳变 5.0V）。
4. **连电脑检查 USB 拓扑**：
   * 用 10Gbps 全功能 C-to-C 线（≤1m）连接主机，打开 `USBTreeView` 确认枚举出 1 个 `SuperSpeedPlus (10G) Hub (USB7206C)` + 伴随 `USB 2.0 Hub` + Port 6 下的隔离 `CH334P (480Mbps Hub)`。
5. **10Gbps 烤机验证**：
   * 用 10Gbps NVMe 硬盘盒逐个测试 2×C 口（**正反两面均测**）+ 3×A 口，确认全部握手 `SuperSpeedPlus (10Gbps)`、连续读写 **950~1050 MB/s**、50GB 大文件连续拷贝不掉盘。
6. **隔离口 480Mbps 实测**：
   * 在隔离 C 口（正反插）与 2×隔离 A 口插高速 U 盘/逻辑分析仪/调试器，确认传输达 **30~40 MB/s**（真 480Mbps High-Speed），且与电脑完全浮地隔离。

---

## 6. 已收集的本地官方资料库（`docs/datasheets/`）

本项目已在 `docs/datasheets/` 目录备齐全部 **15 份官方原厂 Datasheet PDF**（完整列表见根目录 [README.md](file:///C:/Users/lt/Desktop/usb3-hub/README.md)）。  
画 `USB7206C` 核心原理图前，建议再从 Microchip 官网产品页（`https://www.microchip.com/en-us/development-tool/EVB-USB7206`）手动下载一份 `EVB-USB7206` 评估板 PDF 原理图放到 `docs/datasheets/` 作为对照参考。

> 精确核验过的立创商城料号 BOM 见：[manufacturing/bom.csv](file:///C:/Users/lt/Desktop/usb3-hub/manufacturing/bom.csv) 与嘉立创标准 SMT 表 [manufacturing/bom_jlcpcb.csv](file:///C:/Users/lt/Desktop/usb3-hub/manufacturing/bom_jlcpcb.csv)
