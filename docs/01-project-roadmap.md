# 全流程开发方案与里程碑计划

本项目旨在打造一款个人桌面/实验室级 **USB 3.2 Gen 2 (10Gbps × 5) + 隔离 USB 2.0 (480Mbps × 3)** 自供电扩展坞。全流程分为 6 个阶段推进：

---

## Phase 0：需求冻结与架构论证（已完成）
- [x] 放弃稀缺且需 NDA 的 20G（Gen 2x2）芯片路线，确定采用 **Microchip `USB7206C`** 实现 **5 路原生 10Gbps 一级直出**（零高速级联）。
- [x] 确定 **3 口隔离 USB 2.0（1C + 2A，共隔离地）** 方案：`TI ISOUSB211DPR` (480Mbps) + `CH334P` + `URB2405YMD-15WR3` (15W 隔离电源)。
- [x] 确定 **独立 Type-C PD 20V 供电** + 上行口**纯 UFP 物理断开 VBUS**（严禁反向 PD 充电与 5V 倒灌）。
- [x] 确定 **6 层沉金盘中孔板 (`100mm × 90mm`, `JLC06161H-3313`) + 立创 EDA 专业版**，适配嘉立创 6 层免费打板券。

## Phase 1：原厂文档收集与 BOM 核验（已完成）
- [x] 收集并校验全部 **15 份核心芯片官方原厂 Datasheet PDF** 至 `docs/datasheets/`。
- [x] 逐项对照原厂手册修订详细硬件规格书 [docs/02-hardware-design-spec.md](02-hardware-design-spec.md)（修正封装、`USB7206C` 强制 Strap 电阻、`HD3SS3220` `DIR` 200kΩ 上拉至 3.3V、`SMBJ22A` 35.5V 钳位、8.15mm 爬电距离等）。
- [x] 通过立创商城实时核验全部核心器件料号、替换缺货料号（`CH224K→CH224D`、`TPS2556→TPS2557+SN74LVC1G06`、`TPS62825→SY8089AAAC`），输出 [manufacturing/bom.csv](../manufacturing/bom.csv) 与 [manufacturing/bom_jlcpcb.csv](../manufacturing/bom_jlcpcb.csv)。
- [ ] 可选补充：从 Microchip 官网手动下载 `EVB-USB7206` 评估板 PDF 原理图至 `docs/datasheets/` 备用。

## Phase 2：立创 EDA 专业版 6 页原理图绘制与审图（已完成）
- [x] 在 `hardware/usb3-hub/` 下创建立创 EDA 专业版工程（`usb3-hub.eprj3`，内置器件库）。
- [x] 按规范绘制 6 张 A3 原理图页并升级全部 8 路下行接口为 180° 立式朝上母座（`C3151750` / `C7501871` / `C18164539`）：
  - `01_Power_PD`（CH224D 20V + 5A保险丝/SMBJ22A + 双路 5V/5A Buck + 3.3V + 1.15V）
  - `02_Upstream_UFP`（上行 10G C 口 + HD3SS3220 #1 纯 UFP + 物理禁反充）
  - `03_USB7206C_Core`（主控 + 25MHz 晶振 + 12kΩ 1% RBIAS + 强制 Strap 电阻 + 全脚去耦）
  - `04_Downstream_TypeC_10G`（2 路立式 10G C 口 + HD3SS3220 #2/#3 + 1G06 + TPS2557 3A 开关）
  - `05_Downstream_TypeA_10G`（3 路立式 10G A 口 + TPS2553 1.5A 开关 + 0.25pF ESD）
  - `06_Isolated_USB2`（URB2405YMD-15WR3 + ISOUSB211DPR + CH334P + TUSB320 + 立式 1C/2A）
- [x] 完成 ERC 电气规则检查与逐脚复核。

## Phase 3：6 层 PCB 布局、阻抗布线与 DRC/DFM 检查（已完成）
- [x] 完成 `100mm × 100mm` 立式朝上分区布局（前排 5 路朝上高速 / 后沿卧式上行+PD / 右侧朝上隔离 3 口，宽间距防大体积 U 盘干涉）。
- [x] 按 `JLC06161H-3313` 配置 6 层叠层（L2/L5 零走线纯参考地平面）、38 对差分规则、12 颗 10G TX 耦合电容下 L2 反焊盘挖空、全板严格 45°/135° 走线（0 直角、0 锐角）、全 38 对差分对内等长通过 DRC（0 DRC 错误、0 飞线）。
- [x] 完成全 6 层 9.1mm 铜箔隔离间隙（8.5mm 净空带）与 2 条 2.0mm 机械隔离槽（Board Cutout），隔离母座外壳仅接 `ISO_GND`。
- [x] 导出 Gerber、坐标文件、BOM 至 `manufacturing/`。

## Phase 4：嘉立创 6 层免费打板 + 单面 SMT + 插件手焊
- [ ] 使用嘉立创 6 层沉金盘中孔免费券打板（5 片）。
- [ ] 下单 L1 顶面单面 SMT（核心 QFN/WQFN/USON/X2QFN 芯片与阻容）。
- [ ] 手焊插件 Type-A 母座、`URB2405YMD-15WR3` 隔离模块、大电感、电解电容与背面少量 0402 电容。

## Phase 5：分阶段上电 Bring-Up 与满载烤机验证
- [ ] 断电测全电源轨对地阻值 + 兆欧档测 `GND` 与 `ISO_GND` 绝缘（必须 OL）。
- [ ] 仅插 20V PD 空载上电：实测 20V / 5V / 3.3V / **1.15V (<1.20V)** / ISO_5V / ISO_3V3；**验证上行口 VBUS = 0.00V**。
- [ ] 连电脑枚举检查（`USBTreeView`）+ 5 个高速口逐口 10Gbps NVMe 硬盘盒正反插烤机（950~1050 MB/s）。
- [ ] 3 个隔离 2.0 口 480Mbps 高速 U 盘/调试器/声卡抗干扰实测，并设计 `mechanical/` 3D 散热外壳。
