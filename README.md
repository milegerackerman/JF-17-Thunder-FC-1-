[README.md](https://github.com/user-attachments/files/36550849/README.md)
# JF-17-Thunder-FC-1-
The CAC/PAC JF-17 Thunder (FC-1 Xiaolong) is a lightweight, single-engine, all-weather multirole fighter tailored specifically for Nuclear Option 0.35.
# JF-17 Thunder (FC-1) — Nuclear Option 0.35 Mod

![Nuclear Option](https://img.shields.io/badge/Nuclear%20Option-0.35-brightgreen)
![Blueprinter](https://img.shields.io/badge/Blueprinter-2.2.0-blue)
![BepInEx](https://img.shields.io/badge/BepInEx-5.4-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

<p align="center">
  <img src="assets/JF17_MapIcon.png" alt="JF-17 Silhouette" width="140"/>
  &nbsp;&nbsp;&nbsp;
  <img src="assets/JF17_StatusWireframe.png" alt="JF-17 Wireframe" width="140"/>
  &nbsp;&nbsp;&nbsp;
  <img src="assets/kg600_preview.png" alt="KG600 ECM Pod" width="248"/>
</p>

**[中文说明](#中文介绍) | [English](#english)**

---

## 中文介绍

### 简介
本 Mod 为 **Nuclear Option 0.35** 新增轻型单发多用途战斗机 **JF-17“枭龙”（FC-1 Thunder）**，包含完整可动气动面与起落架动画、三屏实时原生 0.35 玻璃座舱、定制 23mm 机炮、专属剪影与损伤线框图，以及独立建模的 **KG600 电子战吊舱**。

### 参数一览

| 项目 | 数值 / 配置 |
| :--- | :--- |
| 机体造价 | `$32M`（挂载一对 KG600 电子战吊舱后 `$82M`） |
| 雷达反射截面积 (RCS) | `1.5` |
| 动力系统 | 无矢量 **RD-93MA** 涡扇发动机（军推 `58.5 kN` / 加力 `97 kN`，极速 `1.6 Ma`） |
| 机载雷达 | `120°` 扫描角（`±60°`），`20 km` 最大探测距离 |
| 激光照射通道 | `4` 通道同时引导 |
| 机载电容 | 标准 `400 kJ`；挂载 `KG600 ECM Pod` 自动解锁 `1000 kJ` + 双倍以上高回充 |
| 内置机炮 | **`23mm Autocannon`**（35mm 炮弹弹道与毁伤，`3400 RPM`，`150` 发总备弹，`30` 发弹夹） |

### 核心特色
- **全套可动机械动画**：前/主起落架与贴合式轮舱门、水泡透明座舱盖、全动平尾、副翼、方向舵、襟翼、前缘缝翼、尾部四片分体式减速板；视觉网格与气动物理完全解耦。
- **三屏 3:4 竖屏实时座舱**：左屏（原生雷达 + 时钟/机炮弹药 + 光电/着陆视角）、中屏（放大上移姿态水平仪 ADI）、右屏（`RD-93MA` 推力/转速/油门 + 燃油/红外/推重比 + 六项系统状态），搭配原生弹射椅与紧凑型 0.35 衍射平显 HUD。
- **专属定制 `KG600 ECM Pod`**（挂载于内挂架，成对 **`$50M`**）：
  - 切至该武器按住开火键即可发射（无需锁敌）；
  - 释放 **`40 km` 敌我无差别范围雷达压制**，提供极强本机抗锁定并**直接烧穿来袭 `AAM-29` / `AAM-36` 主动雷达弹导引头**（阻断 HOJ）；
  - 极速耗电设计，满电 `1000 kJ` 最多持续输出 **10 秒**。
- **4 组挂点体系**（无内置弹舱）：
  - **机炮**：`23mm Autocannon`
  - **机翼内挂架**：`AGM-48 ×3`、`AGR-18 ×21`、`IRM-S2 ×3`、多用途对空/对地武器、**`KG600 ECM Pod`**
  - **机翼外挂架**：`MMR-S3 ×1`、`AAM-29 Scythe ×1`、`Eyeball Mk.II ×1`、`AGM-48 ×1 / ×2`、`AGR-18 ×7`、`PAB-80LR ×1`、`IRM-S2 ×1`
  - **翼尖挂架**：`MMR-S3 ×1`、`AAM-29 ×1`、`AAM-36 ×1`、`IRM-S2 ×1`、`ARAD-45 ×1`、烟雾/诱饵吊舱

### 安装方法
1. 确保已安装 **Nuclear Option 0.35**、**BepInEx 5** 及 **Blueprinter 2.2.0**。
2. 前往右侧 **Releases** 下载 `JF17_Thunder_v1.0.0_NO035.zip`。
3. 直接解压到 `Nuclear Option` 游戏根目录，确认以下两个文件位于 `BepInEx\plugins\`：
   - `BepInEx\plugins\JF17_Thunder_1.0.0.nobp`
   - `BepInEx\plugins\JF17_Compat035.dll`
4. 启动游戏即可在机场机库与航母中选择 **JF-17 Thunder** 出击（已完整适配 0.35，无过时弹窗）。

---

## English

### Overview
Adds the **CAC/PAC JF-17 Thunder (FC-1 Xiaolong)** lightweight multirole fighter to **Nuclear Option 0.35**, featuring full mechanical animations, a live 3-MFD 0.35 glass cockpit, custom 23mm autocannon, custom map/wireframe icons, and a bespoke 3D-modeled **KG600 Electronic Warfare Pod**.

### Specifications

| Spec | Value |
| :--- | :--- |
| Aircraft Cost | `$32M` (`$82M` with KG600 ECM Pod pair) |
| Base RCS | `1.5` |
| Powerplant | Non-TVC **Klimov RD-93MA** (`58.5 kN` dry / `97 kN` wet, Mach 1.6 max) |
| Radar | `120°` scan arc (`±60°`), `20 km` max range |
| Laser Channels | `4` simultaneous designator targets |
| Capacitor | `400 kJ` standard; `1000 kJ` + high recharge when `KG600 ECM Pod` is equipped |
| Internal Cannon | **`23mm Autocannon`** (35mm shell ballistics, `3400 RPM`, `150` rounds, `30`-rd mag) |

### Key Features
- **Full Mechanical Animations**: Retractable landing gear & flush gear doors, bubble canopy, flaps, leading-edge slats, ailerons, all-moving elevators, rudder, and 4 split tail airbrakes, with pure visual/physics decoupling.
- **Live 3-MFD Glass Cockpit**: Left MFD (Radar + Clock/Ammo + Target/Landing Cam), Center MFD (Artificial Horizon ADI), Right MFD (`RD-93MA` Engine/Fuel/IR/TWR + System Status), in-game ejection seat, crystal-clear canopy, and compact HUD symbology.
- **Custom `KG600 ECM Pod`** (Inner Wing Pylons, **`$50M`** per pair):
  - Select and hold Fire (**no target lock required**) to unleash an **indiscriminate `40 km` omnidirectional AOE jamming blanket** affecting both enemy and friendly radars;
  - Grants extreme self anti-lock and **burns through incoming `AAM-29` / `AAM-36` active radar seekers** (defeating Home-On-Jam);
  - Extreme capacitor draw limits continuous bursts to **10 seconds max** on the `1000 kJ` pod capacitor.
- **4 Hardpoint Sets (External-Only Layout)**:
  - **Internal Cannon**: `23mm Autocannon`
  - **Inner Wing Pylons**: `AGM-48 ×3`, `AGR-18 Lynchpin ×21`, `IRM-S2 ×3`, multirole ordnance, **`KG600 ECM Pod`**
  - **Outer Wing Pylons**: `MMR-S3 ×1`, `AAM-29 Scythe ×1`, `Eyeball Mk.II ×1`, `AGM-48 ×1 / ×2`, `AGR-18 ×7`, `PAB-80LR ×1`, `IRM-S2 ×1`
  - **Wingtip Pylons**: `MMR-S3 ×1`, `AAM-29 ×1`, `AAM-36 ×1`, `IRM-S2 ×1`, `ARAD-45 ×1`, Flare/Smoke pods

### Installation
1. Requirements: **Nuclear Option 0.35**, **BepInEx 5**, and **Blueprinter 2.2.0**.
2. Download `JF17_Thunder_v1.0.0_NO035.zip` from **Releases**.
3. Extract directly into your `Nuclear Option` game directory so both files sit in `BepInEx/plugins/`:
   - `BepInEx/plugins/JF17_Thunder_1.0.0.nobp`
   - `BepInEx/plugins/JF17_Compat035.dll`
4. Launch the game — zero outdated-mod popups, playable from all standard airbase hangars and carriers.

---

## Repository Structure
- `release/` — Ready-to-upload GitHub Release archive (`JF17_Thunder_v1.0.0_NO035.zip`)
- `src/JF17Compat035/` — BepInEx 0.35 compatibility & avionics/EW plugin source (`JF17Compat035Plugin.cs`)
- `src/UnityEditor/` — Blueprinter Unity Editor build script (`JF17ModBuilder.cs`)
- `assets/` — Custom deployment silhouette icon, status wireframe, and KG600 pod render

## License
Released under the [MIT License](LICENSE).
