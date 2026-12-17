# USB 3.2 (10Gbps × 5) + 隔离 USB 2.0 (480Mbps × 3) 桌面自供电 Hub

基于 **Microchip `USB7206C` (VQFN-100)** + **3× TI `HD3SS3220` (10G Type-C MUX/CC)** + **TI `ISOUSB211DPR` (480Mbps 电容隔离器)** + **沁恒 `CH334P` / `CH224D`** 设计的桌面/实验室级高可靠扩展坞。采用 **立创 EDA 专业版** 设计 **6 层沉金盘中孔板 (`100mm × 90mm`, `JLC06161H-3313`)**，直接适配嘉立创 6 层免费打板券，**全板零固件代码开发**。

## 核心特性

- **5 路原生 10Gbps 高速直出（零高速级联）**：
  - 2× USB 3.2 Gen 2 Type-C (10Gbps，支持正反插、插入才开 5V/3A) + 3× USB 3.2 Gen 2 Type-A (10Gbps，独立 1.5A 限流)；
  - 全部由 `USB7206C` 一级原生端口直出，避免双 1 拖 4 级联带来的板内 10G 损耗、掉盘与端点资源浪费。
- **3 路真 480Mbps 电气隔离 USB 2.0 口（1C + 2A，共隔离地）**：
  - 采用 `TI ISOUSB211DPR`（5kVrms 电容隔离，8.15mm 爬电距离）+ `URB2405YMD-15WR3`（15W 隔离 5V/3A 电源）+ 隔离侧 `CH334P` (MTT 4 口 Hub)；
  - 彻底浮地隔离，专用于单片机调试器（J-Link/ST-Link/串口）、强电驱动板、逻辑分析仪与高敏 USB 声卡，防止烧毁电脑主板并消除地环路底噪。
- **独立 20V PD 供电 & 硬件死锁禁止反向充电**：
  - 独立 Type-C 供电口采用 `CH224D`（24V 原生耐压）纯硬件诱骗 20V，后级拆分为双路 5V/5A Buck (`SCT2450`) + 3.3V (`SY8303A`) + 精准 1.15V (`SY8089A`) + 15W 隔离 5V；
  - 上行数据 C 口配置为纯 UFP 模式并**物理断开 VBUS 供电通路**，仅经官方 `43kΩ/49.9kΩ` 高阻分压检测插拔，100% 杜绝 PD 反向充电与 5V 倒灌。
- **全硬件零代码直启**：所有主控、MUX、隔离器、PD 诱骗与限流开关均通过硬件电阻/内置 ROM 启动，上电即插即用。

## 仓库目录结构

```text
usb3-hub/
├── docs/                               # 设计文档与原厂技术资料库
│   ├── 01-project-roadmap.md           # 全流程开发方案与里程碑计划
│   ├── 02-hardware-design-spec.md      # 详细硬件设计规格书 (v2.0 原厂手册校验版)
│   └── datasheets/                     # 已收集校验的 15 份官方原厂 Datasheet PDF
├── hardware/                           # 立创 EDA 专业版工程目录 (待建 6 页原理图与 6 层 PCB)
│   └── libraries/                      # 自定义符号库与封装库预留目录
├── manufacturing/                      # 生产制造输出 (BOM、嘉立创 SMT 表、后续 Gerber)
│   ├── bom.csv                         # 核验过实时库存的详细工程 BOM
│   ├── bom_jlcpcb.csv                  # 嘉立创 SMT 标准 4 列格式 BOM
│   └── gerbers/                        # 6 层 Gerber 文件输出目录
├── firmware/                           # 零代码说明与可选 USB7206C OTP 配置说明
│   └── README.md
├── mechanical/                         # 3D 散热外壳模型预留目录
└── scripts/                            # 后续电气/BOM/走线自动化核验脚本预留目录
```

## 文档导航

1. [全流程开发方案 (docs/01-project-roadmap.md)](file:///C:/Users/lt/Desktop/usb3-hub/docs/01-project-roadmap.md)
2. [详细硬件设计规格书 (docs/02-hardware-design-spec.md)](file:///C:/Users/lt/Desktop/usb3-hub/docs/02-hardware-design-spec.md)
3. [立创商城核验 BOM (manufacturing/bom.csv)](file:///C:/Users/lt/Desktop/usb3-hub/manufacturing/bom.csv) | [嘉立创 SMT 标准 BOM (manufacturing/bom_jlcpcb.csv)](file:///C:/Users/lt/Desktop/usb3-hub/manufacturing/bom_jlcpcb.csv)
4. [固件与可选 OTP 配置说明 (firmware/README.md)](file:///C:/Users/lt/Desktop/usb3-hub/firmware/README.md)

## 当前进度

- [x] Phase 0：需求冻结与架构论证（`USB7206C` 5×10G 直出 + 3×隔离 2.0 + 独立 PD 20V + 物理禁反充 + 6 层 100×90mm 免费板）
- [x] Phase 1：收集 15 份官方 Datasheet PDF、逐册修订规格书并完成立创料号实时库存核验
- [ ] Phase 2：立创 EDA 专业版 6 页原理图绘制与审图
- [ ] Phase 3：6 层 PCB 布局、85Ω/90Ω 阻抗控制与隔离槽设计
- [ ] Phase 4：嘉立创 6 层免费打板 + 单面 SMT + 插件手焊
- [ ] Phase 5：分阶段上电 Bring-Up、10G 硬盘烤机与 480Mbps 隔离实测
