# 固件与配置说明 (Zero-Code / Optional OTP Config)

本项目的全部核心芯片均采用 **纯硬件引脚配置 / 原厂内置 ROM 默认模式**，**无需编写或烧录任何固件代码即可直接上电工作**：

* **Microchip `USB7206C`**：通过外围 `CFG_STRAP[3:1]`、`CFG_NON_REM`、`CFG_BC_EN` 配置电阻选择 Configuration 3 模式，直接由芯片内部 256KB ROM 启动并完成 USB 3.2 Gen 2 + USB 2.0 枚举。
* **TI `HD3SS3220` ×3 & `TUSB320IRWBR`**：`ADDR` 引脚悬空锁定纯硬件 GPIO 模式，零代码控制正反插与 VBUS 开关。
* **沁恒 `CH224D` & `CH334P`**：全硬件电阻/默认配置工作，零代码。
* **TI `ISOUSB211DPR`**：纯硬件 480Mbps 电气隔离中继，零代码。

---

## 可选进阶配置（仅在需要自定义 VID/PID 或关闭部分功能时使用）

如果后续希望修改 `USB7206C` 的默认厂商名、产品字符串、VID/PID 或调整高速 PHY 驱动强度（`PHYBoost` / `VariSense`）：

1. 从 Microchip 官网下载图形化工具 **MPLAB Connect Configurator**（免写代码，图形化勾选）。
2. 将开发板接入 PC，通过 `USB7206C` 内置的 **Hub Feature Controller (HFC)** USB 端点（或板载预留的 `SLV_I2C` 测试点）连接工具，可先在 RAM 中在线验证参数，确认无误后再写入芯片内部 **8KB OTP ROM**。
3. 所有自定义配置文件（`.cfg` / `.bin`）后续可归档在本目录中。
