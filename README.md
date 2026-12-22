# SRCM.R1183.02.4-V1.0 — RK3576 核心板配套底板

开源硬件项目：基于 **Rockchip RK3576** 核心板 `SRCM.R1183.02` 的配套功能底板。单板 PD 12V 供电，集成双千兆网口、HDMI 2.1 输出、HDMI 2.0 输入、TF 卡、USB 3.0 Type-C 与双 M.2 M-Key PCIe 2.0 ×1 插槽。

本文档依据立创 EDA 专业版导出的 `netlist.json`（368 个元件、373 个网络、1381 个已连接引脚）逐信号核对生成，所有网络名、位号、引脚号均与网表原文一致。

---

## 1. 实物与 3D 渲染图

### 1.1 核心板实拍（RK3576 / SRCM.R1183.02）

![核心板实拍](top.jpg)

核心板主控为 Rockchip **RK3576**（丝印 `NACFNYK8 2618 / R18C183 000`），板载 LPDDR 与 eMMC/UFS 存储颗粒，四周 castellated 半孔金手指与底板 `M1` 的 248 脚板对板接口对应；板面丝印 `SRCM-R1183.02`。

### 1.2 底板顶层 3D 渲染

![底板顶层 3D 渲染](screenshots/top_view.png)

顶层布局（以图中核心板座为基准）：
- 上边：PD 供电 Type-C 座 `U35`（含 `CH224K` 协议芯片）、Wi-Fi/BT 陶瓷天线区域与 RoHS 丝印
- 右边：两个 M.2 M-Key 座 `U95`（PCIe0）/ `U16`（PCIe1）
- 下边：双 RJ45 `RJ2` / `RJ3`、双 HDMI-A 座 `U36`（TX）/ `U9`（RX）、调试串口 2×2P 排针 `H1`（丝印 `T/R`）、USB-A `USB3`、TF 卡座 `U4` / `SIM1`

### 1.3 底板底层 3D 渲染

![底板底层 3D 渲染](screenshots/bottom_view.png)

底层可见核心板 B2B 焊盘阵列、背面电源/ESD 器件、24 MHz 晶振 `X1` / `X2`、电源与地测试点（`GND`、`VE` 等丝印）以及 `T/R` 丝印调试排针对应区域。

---

## 2. 硬件规格总表

| 项目 | 规格 | 网表依据 |
|---|---|---|
| 核心板 | Rockchip RK3576，模块位号 `M1`，248 脚 B2B / 半孔接口 | `M1` = `SRCM.R1183.02`，248 pin 全部有网络 |
| 供电输入 | USB Type-C PD 12V（5V~20V 宽压降压），`U35` + `CH224K` | `U35.A9B4/B9A4` → `DC_IN`；`U14.CFG1` 经 `R111=24kΩ` 下拉 |
| 以太网 | 2 × 1000BASE-T，RGMII | `RJ2`/`RJ3` = `HR911130A`（内置变压器）；`U17`/`U5` = `YT8531H-CA`；`X1`/`X2` = 24 MHz |
| HDMI 输出 | 1 × HDMI 2.1 TX（HDMI-A） | `U36` ← `M1.HDMI_TX_D0~D2/CLK` (pin 62~69) |
| HDMI 输入 | 1 × HDMI 2.0 RX（HDMI-A，核心板侧 RK628 接收） | `U9` → `M1.RK628_HDMI_RX_*` (pin 71~81, 209, 210) |
| SD 卡 | 1 × MicroSD (TF)，SDMMC 4-bit | `U4` / `SIM1`（二选一贴装）→ `M1.SDMMC0_*` (pin 42~47) |
| USB 3.0 | 1 × 全功能 USB Type-C（USB 3.0 SuperSpeed + USB2 OTG0 + DP Alt 复用） | `USB1` / `USB2`（二选一贴装）↔ `M1.USB2_OTG0_*` + `M1.DP_TX_D0/D1/D2/D3` |
| USB 2.0 | 1 × USB-A Host + 1 × 1.25mm 4P 扩展座并联 | `USB3`、`CN1` ↔ `M1.USB2_OTG1_DP/DN` (pin 37/38) |
| PCIe / M.2 | 2 × M.2 2280 M-Key，PCIe 2.0 ×1，独立 3.3V 电源 | `U95` → `PCIE0` (M1 pin 140~146)；`U16` → `PCIE1` (M1 pin 30~35) |
| 调试串口 | 1 × 2.54mm 2×2P TTL 排针（丝印 `T/R`），3.3V 电平 | `H1` → `LINUX_RX_T` / `LINUX_TX_T`（预留，见 §8） |
| 按键 | 2 × 轻触按键（复位 + ADC 功能键） | `SW3` → `M1.RST` (pin 228)；`SW2` → `M1.ADC1` (pin 83) |
| 指示 | 2 × 红灯（PCIe0/PCIe1 供电指示）+ 1 × 绿灯（5V PG） | `LED1`、`LED2`、`LED3` |
| ESD | HDMI / USB / SD / 串口全路径 TVS 保护 | `U1`,`U2`,`U19`,`U23` (`ESD73034D-ES`)；`U10`,`U38`~`U46` (`RCLAMP0522P-ES`)；`D7`,`D8` 等 |

---

## 3. 电源架构

### 3.1 供电链路（Mermaid）

```mermaid
flowchart LR
    PD["PD 12V<br/>U35 Type-C 16P"] --> DCIN["DC_IN"]
    CC["CC1/CC2"] --> CH["U14 CH224K<br/>CFG1=24kΩ→GND"]
    DCIN --> U8["U8 NB680GD<br/>5V_EN_B 使能"]
    U8 --> V5["VCC5V<br/>M1 pin2~6"]
    DCIN --> U7["U7 MT2492"]
    U7 --> V33["VCC3V3"]
    DCIN --> U11["U11 TD8113X / U3 MT2492<br/>二选一兼容"]
    U11 --> V33P1["VCC3V3_PCIE1"]
    DCIN --> U15["U15 TD8113X"]
    U15 --> V33P0["VCC3V3_PCIE0"]
    V5 --> U42["U42 TMI6263BH LDO"] --> VBUS["VBUS → USB3 USB-A"]
    V5 --> D1["D1 B5819WS"] --> H5V1["VCC5V_HDMI_RK628"]
    V5 --> D14["D14 B5819WS"] --> H5V2["VCC5V_HDMI_TX"]
    V33P1 --> U29["U29 MT9700-N<br/>GPIO0_B6 使能"] --> VSD["VCC3V3_SD"]
    V33 --> V33S3["VCC_3V3_S3 (R93 0Ω)"]
    V33 --> VIO["VCCIO_GMAC0 / VCC_1V8_S3 (R56 0Ω)"]
    V33 --> VPHY0["VCC3V3_PHY0 (R104 0Ω)"]
    V33 --> VPHY1["VCC3V3_PHY1 (R107 0Ω)"]
```

### 3.2 电源网络明细

| 网络 | 来源 | 用途 |
|---|---|---|
| `DC_IN` | `U35` Type-C VBUS（PD 12V） | 全部 DC-DC 输入母线；`D2` (BZT52C12) 12V 稳压保护 `CH224K.VBUS` |
| `VCC5V` | `U8` NB680GD（EN 由 `5V_EN_B` 控制，`R51=47kΩ` 上拉 + `R118=0Ω` 接 `GPIOH_8`） | 核心板 `M1` 5V 输入（pin 2~6）、HDMI 5V、USB-A LDO 输入、`CN1` 供电 |
| `VCC3V3` | `U7` MT2492，反馈 `MT_FB1`（`R39`/`R110` 10kΩ 分压） | 主 3.3V，经 0Ω 电阻分配至 PHY、核心板 3V3_S3、GMAC IO 等 |
| `VCC3V3_PCIE1` | `U11` TD8113X / `U3` MT2492（同封装兼容方案），`L1`/`L5` | M.2 插槽 `U16` 3.3V 供电 + `LED2` |
| `VCC3V3_PCIE0` | `U15` TD8113X，`L6`，反馈 `MT_FB10`（`R4`/`R38` 10kΩ） | M.2 插槽 `U95` 3.3V 供电 + `LED1` |
| `VBUS` | `U42` TMI6263BH LDO（IN/EN=`VCC5V`，`ILIM` 经 `R121=2kΩ` 设定） | `USB3` USB-A 座 5V 输出 |
| `VCC3V3_SD` | `U29` MT9700-N 限流开关（EN=`GPIO0_B6`，`SET` 经 `R456=6.8kΩ`） | TF 卡座 `U4` / `SIM1` VDD |
| `VCC5V_HDMI_TX` / `VCC5V_HDMI_RK628` | `VCC5V` 经 `D14` / `D1` 肖特基二极管 | 两路 HDMI-A pin18 +5V |
| `VDD10_PHY0` / `VDD10_PHY1` | `L4` / `L2` 从 3V3 滤波/降压 | 两颗 YT8531H 的 1.0V AVDDL / DVDDL |
| `VDDIO_PHY0` / `VDDIO_PHY1` | `VCCIO_GMAC0` 经 0Ω (`R7`,`R115`,`R125`,`R56`,`R82`) | RGMII IO 电源域，与核心板 `VCC_1V8_S3`/`VCCIO5` 同源（1.8V 电平） |

> 反馈分压与限流电阻阻值均以网表 `Value` 字段为准（`R110`/`R39`/`R4`/`R38`/`R234`/`R235` = 10kΩ；`R1` = 10Ω，尽管其型号 `FRC0402F1003TS` 标称 100kΩ）。

---

## 4. 功能模块与信号映射

### 4.1 双千兆以太网（RGMII）

| 通道 | RJ45 | PHY | 核心板引脚组 | 时钟 |
|---|---|---|---|---|
| ETH0 | `RJ2` `HR911130A` | `U17` `YT8531H-CA` | `ETH0_*_M0` (`GPIO3` 组，M1 pin 113~131，另 PTP 信号 243/245/246) | `X1` 24 MHz |
| ETH1 | `RJ3` `HR911130A` | `U5` `YT8531H-CA` | `ETH1_*_M1` (`GPIO1` 组，M1 pin 177~181、213~230) | `X2` 24 MHz |

信号链路：`RJ45 MDI0~MDI3` ↔ `YT8531H TRXP0~TRXP3` ↔ `RGMII TXD[3:0]/TX_CTL/TX_CLK + RXD[3:0]/RX_CTL/RX_CLK` ↔ `M1`。
管理总线：`ETH0_MDC_M0` / `ETH0_MDIO_M0`（`U17` pin13/14）、`ETH1_MDC_M1` / `ETH1_MDIO_M1`（`U5`，见 §8 异常项）。中断/唤醒：`GMAC0_INT/PMEB` → `M1.88 (GPIO3_A1)`，`GMAC1_INT/PMEB` → `M1.186 (GPIO0_B4)`；PTP 信号 `ETH0_PTP_REFCLK_M0`、`ETH0_PPSCLK_M0`、`ETH0_PPSTRIG_M0`、`ETH1_PPSCLK_M1`、`ETH1_PPSTRIG_M1` 已引出至 `M1`。

### 4.2 HDMI 2.1 输出（`U36`）

```mermaid
flowchart LR
    M1["M1 HDMI_TX_D0~D2/CLK<br/>pin 62~69"] --> C["AC 耦合电容<br/>C24~C29, C49, C50"]
    C --> U36["U36 HDMI-A<br/>HDA39-N1S1-4000-A"]
    M1 --> ESD["U1/U2 ESD73034D-ES"]
    U36 --> ESD
    Q["Q3/Q4/Q8/Q9 MS3134<br/>GPIO0_D1 控制"] --> R["R91/R95/R96~R101 590Ω"]
    R --> C
    Q2["Q5/Q6/Q7 + R86/R92 1.8K<br/>CEC/DDC 电平转换"] --> U36
```

- FRL/TMDS 4 组差分对经 100 nF 级 AC 耦合电容直连，源端 590Ω 偏置电阻由 `GPIO0_D1` 经 NMOS `Q3/Q4/Q8/Q9` 控制。
- CEC：`HDMI_TX_CEC_PORT` 经 `Q5` 与 `R85=100Ω` / `R19=27kΩ` 电平转换；DDC：`HDMI_TX_SCL_PORT` / `HDMI_TX_SDA_PORT` 经 `Q6`/`Q7`（栅极 `VCC3V3`，源极 `GPIO4_C2`/`GPIO4_C3`）与 `R86`/`R92` 1.8kΩ 上拉。
- HPD/eARC：`U36.pin19` → `HDMI0_EARCN`，`U36.pin14` → `HDMI0_EARCP`。

### 4.3 HDMI 2.0 输入（`U9` → 核心板 RK628）

- TMDS 4 对：`U9` pin 1/3、4/6、7/9、10/12 → `RK628_HDMI_RX_D2± / D1± / D0± / CLK±` → `M1` pin 74~81，途经 `U19`/`U23` (`ESD73034D-ES`)。
- DDC/CEC/HPD：
  - `U9.pin15/16` SCL/SDA → `R20`/`R21` 22Ω → `M1.72/71` (`RK628_HDMI_RX_SCL_OD` / `SDA_OD`)，上拉 `R49`/`R46` 47kΩ 至 `VCC5V_HDMI_RK628`，ESD 保护 `U28`/`U24`。
  - `U9.pin13` CEC → `R47` 10kΩ → `M1.210`，下拉 `R48` 100kΩ，ESD `U37`。
  - `U9.pin19` HPD → `R102` 10kΩ → `M1.209`，下拉 `R103` 100kΩ，ESD `U30`。
- 核心板侧 `RK628` 负责 HDMI RX 解码，底板仅做信号引出、保护与 5V 供电（`D1` 防倒灌）。

### 4.4 USB 3.0 Type-C（`USB1` / `USB2`）

`USB1` (`HC005-1A1H1A103-0HR`) 与 `USB2` (`U264-2430N-4BSK00`) 均为 24P 全功能 Type-C 母座，**接完全相同的网络，为二选一贴装方案**（不同封装/高度）。

| 信号组 | Type-C 引脚 | 核心板网络 / 引脚 | 说明 |
|---|---|---|---|
| USB2.0 D± | A6/A7, B6/B7 | `USB2_OTG0_DP/DN` → `M1.41/40` | USB2 OTG0 |
| SuperSpeed RX1 | B10/B11 | `DP_TX_D0N/P` → `M1.163/164` (`USB3_OTG0_SSRX1N/P`) | 直连，ESD `U10` |
| SuperSpeed RX2 | A10/A11 | `DP_TX_D2N/P` → `M1.159/160` (`USB3_OTG0_SSRX2N/P`) | 直连，ESD `U40`；两备选座子 P/N 定义相反，USB3 支持极性反转 |
| SuperSpeed TX1 | A2/A3 | `TYPECTX1_P/N` → `C75`/`C90` → `DP_TX_D1P/N` → `M1.162/161` | AC 耦合，ESD `U10` |
| SuperSpeed TX2 | B2/B3 | `TYPECTX2_P/N` → `C53`/`C48` → `DP_TX_D3P/N` → `M1.158/157` | AC 耦合，ESD `U39` |
| CC1 / CC2 | A5 / B5 | `TYPEC_CC1` / `TYPEC_CC2`，各经 `R89`/`R90` = 5.1kΩ | 下拉配置 |
| VBUS | A4/A9/B4/B9 | `VBUS_TYPEC0` ← `R41` 0Ω ← `VCC5V` | 由板上 5V 供给 |

> 网络名 `DP_TX_D*` 是 RK3576 `USB3_OTG0` 与 `DP_TX` 的引脚复用命名，此设计中按 USB3.0 SuperSpeed 通道使用。`DP_TX_AUXN/AUXP`（`M1.155/156`）与 `HDMI_TX_SBDP/SBDN` 底板未引出。

### 4.5 USB 2.0 Host / 扩展与调试串口

- `USB3` (`HC-USB2.0-L195-02P`, USB-A 2.0) 与 `CN1` (`HC-1.25-4PWT`, 1.25mm 4P) 并行接 `USB2_OTG1_DP/DN` → `M1.37/38`，VBUS 由 `U42` LDO 输出。
- `H1` (`PZ254V-12-4P`, 2.54mm 2×2P 排针，丝印 `T/R`)：pin1 `VCC3V3`、pin2 `LINUX_RX_T`、pin3 `GND`、pin4 `LINUX_TX_T`。`LINUX_TX_T` 经 `R126` 1kΩ → `UART0_TXD` (`M1.193`)，`LINUX_RX_T` 经 `R127` 1kΩ → `UART0_RXD` (`M1.194`)，两线各经 `R137`/`R138` 4.7kΩ 上拉至 `VCC3V3`，带 `D7`/`D8` (`HPESDNC2FD5VBS`) ESD 保护。

### 4.6 M.2 M-Key PCIe 2.0 ×1（`U95` / `U16`）

两颗 `APCI0107-P001A`（M.2 NGFF 67Pin Key-M，H4.2mm）座：

| 插槽 | 网络前缀 | 核心板引脚 | 3.3V 电源 | 电源指示 |
|---|---|---|---|---|
| `U95` | `PCIE0_*` | `M1.140~146` (`PCIE0_TXP/TXN/RXP/RXN/REFCLKP/REFCLKN`) | `VCC3V3_PCIE0` (`U15` TD8113X) | `LED1` 红灯 + `R32` 3.3kΩ |
| `U16` | `PCIE1_*` | `M1.30~35` (`PCIE1_TXP/TXN/RXP/RXN/REFCLKP/REFCLKN`) | `VCC3V3_PCIE1` (`U11`/`U3`) | `LED2` 红灯 + `R33` 3.3kΩ |

- 每槽仅接 x1 lane（M.2 pin 41/43/47/49）与 100 MHz REFCLK（pin 53/55），M.2 pin 5~37 的 x2/x3/x4 与 SATA 差分对悬空。
- 控制信号全部接核心板 `GPIO0`（经 0Ω 电阻，可按需要改为 NC 或上拉）：

| M.2 座 | 信号 | 电阻 | 核心板 GPIO / 引脚 |
|---|---|---|---|
| `U16` (PCIe1) | `PERST#` pin50 | `R35` 0Ω | `GPIO0_C3` (`M1.191`) |
| `U16` | `CLKREQ#` pin52 | `R36` 0Ω | `GPIO0_C4` (`M1.179`) |
| `U16` | `PEWAKE#` pin54 | `R37` 0Ω | `GPIO0_D0` (`M1.180`) |
| `U95` (PCIe0) | `PERST#` pin50 | `R346` 0Ω | `GPIO0_D3` (`M1.13`) |
| `U95` | `CLKREQ#` pin52 | `R347` 0Ω | `GPIO0_C7` (`M1.14`) |
| `U95` | `PEWAKE#` pin54 | `R348` 0Ω | `GPIO0_C6` (`M1.16`) |

- `DEVSLP`(pin38) 经 `R34`/`R345` 10kΩ 上拉至各自 3.3V 电源域；`DAS/DSS`(pin10) 经 `R33`/`R32` 3.3kΩ 串 `LED2`/`LED1` 作状态指示。

### 4.7 MicroSD / TF 卡（`U4` / `SIM1`）

`U4` (`LCK-TF-113BH1509-WLG`, H1.5mm) 与 `SIM1` (`1040310811`, H1.42mm，器件名为 MicroSD 卡座) **接相同网络，二选一贴装**。

- 4-bit SDMMC：`SDMMC0_CLK/CMD/D0~D3` (`M1.42~47`, `GPIO2_A0~A5`) 经 `R131~R135` 22Ω 串阻接卡座 `SDMMC0_*_B`。
- 插卡检测：`DET` ← 卡座 CD/SWITCH → `R1` (Value 10Ω) → `GPIO0_A7` (`M1.197`)。
- 电源：`VCC3V3_SD` ← `U29` MT9700-N，由 `GPIO0_B6` (`M1.187`) 使能。
- 每根信号线配 `U20`~`U22`、`U25`~`U27` (`ESD5341N-ES`) ESD 保护。

### 4.8 按键与 LED

| 位号 | 网络 | 功能 |
|---|---|---|
| `SW3` | `R109` 100Ω → `RST` (`M1.228`) | 复位按键 |
| `SW2` | `R108` 100Ω → `ADC1` (`M1.83`) | ADC 检测按键 |
| `LED1` / `LED2` | `VCC3V3_PCIE0` / `VCC3V3_PCIE1` → 串联 3.3kΩ | PCIe0 / PCIe1 3.3V 电源指示 |
| `LED3` | `NB_V5` ← `U8.PG`，`R80` 110kΩ | NB680GD 5V Power-Good 指示 |

---

## 5. 核心板 M1 引脚资源（248 pin）

| 功能分组 | 网络/引脚范围 | 底板使用情况 |
|---|---|---|
| 5V 电源输入 | `VCC5V` (pin 2~6) | 已接 `VCC5V` |
| S3 电源与 IO 电平 | `VCC_3V3_S3`(137), `VCC_1V8_S3`(136), `VCCIO5`(135), `1V8`(138) | 已接（0Ω 跨接至 3V3 / 1.8V 域） |
| GND | 40 个引脚 | 全接 GND |
| ETH0 RGMII | `ETH0_*_M0` (`GPIO3` 组) | 已接 `U17` + `RJ2` |
| ETH1 RGMII | `ETH1_*_M1` (`GPIO1` 组) | 已接 `U5` + `RJ3` |
| HDMI TX | `HDMI_TX_D0~D2/CLK/SBD` (pin 60~69) | 已接 `U36` |
| RK628 HDMI RX | `RK628_HDMI_RX_*` (pin 71~81, 209, 210) | 已接 `U9` |
| USB2/USB3 OTG0 | `USB2_OTG0_DP/DN`(40/41), `DP_TX_D0~D3`(157~164) | 已接 `USB1`/`USB2` |
| USB2 OTG1 | `USB2_OTG1_DP/DN` (37/38) | 已接 `USB3` + `CN1` |
| PCIe0 / PCIe1 | pin 140~146 / pin 30~35 | 已接 `U95` / `U16` |
| SDMMC0 | pin 42~47 | 已接 `U4` / `SIM1` |
| UART0 | `UART0_TXD/RXD` (193/194) | 底板未引出 |
| RST / ADC / GPIO | `RST`(228), `ADC1/3/4/5/6/7`, `GPIO0/3/4` 若干 | `RST`、`ADC1`、`GPIO0_A7`、`GPIO0_B6`、`GPIO4_C0~C3` 等已用；其余预留 |
| DP / MIPI DSI / MIPI CSI / CAM | `DP_TX_AUX*`, `MIPI_CPHY_DSI_TX_*`, `MIPI_CSI0_*`, `CAM_CLK*` | 底板预留（电容性端接或悬空），未引出连接器 |

---

## 6. 关键器件 BOM（LCSC 料号）

| 位号 | 型号 | LCSC | 功能 |
|---|---|---|---|
| `M1` | `SRCM.R1183.02` | — | RK3576 核心板（248 pin） |
| `U14` | `CH224K` | C970725 | USB PD 受电协议 |
| `U8` | `NB680GD` | C2844893 | 12V→5V 降压 |
| `U7` | `MT2492` | C89358 | 3.3V 降压（2A） |
| `U11` / `U15` | `TD8113X` | C5308001 | PCIe0/PCIe1 3.3V 降压（3A） |
| `U3` | `MT2492` | C89358 | `U11` 兼容替换方案（同 FB/SW 网络） |
| `U42` | `TMI6263BH` | C782122 | USB-A 5V LDO |
| `U29` | `MT9700-N` | C42441843 | SD 卡 3.3V 限流开关（2A） |
| `U17` / `U5` | `YT8531H-CA` | C22373778 | 千兆以太网 PHY（RGMII） |
| `RJ2` / `RJ3` | `HR911130A` | C54408 | 带变压器 1000M RJ45 |
| `U36` / `U9` | `HDA39-N1S1-4000-A` | C52740747 | HDMI-A 母座（TX / RX） |
| `U95` / `U16` | `APCI0107-P001A` | C7498140 | M.2 M-Key 67Pin H4.2mm |
| `USB1` | `HC005-1A1H1A103-0HR` | C2894904 | USB-C 24P 5A（全功能） |
| `USB2` | `U264-2430N-4BSK00` | C5147105 | USB-C 24P 5A（备选封装） |
| `U35` | `HX TYPE-C 16PIN` | C5178539 | PD 供电 Type-C 16P |
| `USB3` | `HC-USB2.0-L195-02P` | C51927038 | USB-A 2.0 侧插 |
| `U4` / `SIM1` | `LCK-TF-113BH1509-WLG` / `1040310811` | C50380703 / C585350 | MicroSD 卡座（二选一） |
| `X1` / `X2` | `2520-25-9-10-10/A` | C2981624 | 24 MHz 晶振（PHY0 / PHY1） |
| `Q1`~`Q9` | `MS3134` | C2836310 | N-MOS 20V/800mA（电平转换/偏置控制） |
| `U1`,`U2`,`U19`,`U23` | `ESD73034D-ES` | C19725108 | HDMI 差分对 ESD |
| `U10`,`U38`~`U46` | `RCLAMP0522P-ES` | C19170902 | USB/SD 高速线 ESD |
| `U20`~`U22`,`U24`~`U30`,`U33`,`U34`,`U37` | `ESD5341N-ES` | C5199191 | 单线 ESD |

---

## 7. 仓库文件说明

| 文件 | 说明 |
|---|---|
| `SRCM.R1183.02.4-V1.0.epro2` | 立创 EDA 专业版工程源文件 |
| `netlist.json` | 立创 EDA 导出的网表（368 元件 / 373 网络），本文档数据来源 |
| `Gerber_SRCM.R1183.02.4-V1.0_2026-12-22.zip` | Gerber 光绘 + 钻孔文件 + 飞针测试文件 |
| `InteractiveBOM_SRCM.R1183.02.4-V1.0_2026-12-22.html.zip` | 交互式 BOM（解压后用浏览器打开 HTML；原文件 117.7 MiB 超过 GitHub 100 MiB 单文件限制，故以 zip 入库） |
| `top.jpg` | RK3576 核心板实拍 |
| `screenshots/top_view.png`、`screenshots/bottom_view.png` | 底板顶层 / 底层 3D 渲染截图 |

---

## 8. 网表核验发现（打样前务必对照原理图确认）

1. **ETH1 PHY 的 MDC/MDIO 交叉（确定错误，必须改线）**：`U5` (`YT8531H-CA`, PHY1) pin13 `MDC` 接 `ETH1_MDIO_M1` (`M1.218`, `GPIO1_D3`)、pin14 `MDIO` 接 `ETH1_MDC_M1` (`M1.219`, `GPIO1_D2`)；而 `U17` (PHY0) pin13 `MDC` 接 `ETH0_MDC_M0` (`M1.115`)、pin14 `MDIO` 接 `ETH0_MDIO_M0` (`M1.113`) 正确。MDC 是 SoC 输出时钟、MDIO 是双向数据线，接反后 Linux RK3576 GMAC 驱动无法通过 MDIO 读到 PHY ID，ETH1 初始化失败；RGMII 数据通路虽独立，但该网口在软件侧不可用。
   - **V1.0 飞线修法**：热风拆 `U5`，将 pin13 / pin14 抬脚脱离原焊盘（或在两脚出线 ~1 mm 处割断），焊回后用两根漆包线交叉连接：`U5.pin13 (MDC)` → `R16.2`（`ETH1_MDC_M1` 网络，`M1.219`），`U5.pin14 (MDIO)` → `R15.2`（`ETH1_MDIO_M1` 网络，`M1.218`）。`R15`/`R16` 均为 1.8kΩ 上拉至 `VDDIO_PHY1`，留在原网络不动，与 ETH0 侧 `R44`/`R45` 一致；PHY 地址由 `PHYAD0/1/2` 决定，不受影响。下一版改板只需在原理图中交换 `U5` pin13/14 的网络。
2. **`5V_HDMI` 网络无驱动源**：网表中 `5V_HDMI` 仅连接 `Q5.1(G)`、`R86.2`、`R92.2`，未找到与 `VCC5V` 或 HDMI 5V 的连接。若确为悬空，HDMI TX 的 CEC/DDC 电平转换与 1.8kΩ 上拉无法工作。
3. **`VCC_3V3` 网络无驱动源**：仅连接 `R17.2`、`R18.2`（`GPIO4_C1` 上拉与 `Q1`/`Q2` 栅极上拉），与 main `VCC3V3` 不同名。需核对是否网表导出遗漏电源符号或原理图上应接到 `VCC3V3`。
4. **`R1` 阻值字段与料号冲突**：`R1` 的 `Value` = `10Ω`，但型号 `FRC0402F1003TS` 与 Description 为 `100kΩ`。按 Value 字段作为 SD 卡 `DET` 上拉会导致强上拉，打样前以原理图/BOM 实际值为准。

### 已核实为正常的设计

- **USB 3.0 SuperSpeed 差分对极性**：`USB1` 与 `USB2` 二选一贴装时，`A10/A11` (SSRX2) 的 P/N 定义相反，但 USB 3.x SuperSpeed 接收机支持极性反转（8b/10b 编码 + CDR 链路训练自动校正），不构成错误。注意 **USB 2.0 D+/D- 与 HDMI TMDS 不可交换极性**。
- **M.2 控制信号**：`PERST#`/`CLKREQ#`/`PEWAKE#` 均经 0Ω 电阻接 `GPIO0`（见 §4.6），`DEVSLP` 经 10kΩ 上拉，`DAS/DSS` 经 3.3kΩ 串 LED，无悬空。
- **调试串口**：`H1` 经 `R126`/`R127` 1kΩ 串阻接 `M1.UART0_TXD/RXD`（pin 193/194），连通。

---

*文档基于 `netlist.json`（导出日期 2026-12-22）生成。*
