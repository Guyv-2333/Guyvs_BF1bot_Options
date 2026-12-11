# Guyv's BF1bot Options

BF1BOT v0.3 的 Bot 调整工具：人机开火延迟、瞄准偏移、禁用 AI 迫击炮、大栓模式，以及**按兵种/按国家自定义人机武器**（硬规则 + 软规则两种模式）。

# 注意

本项目并不提供 BF1BOT_3779779 Pre-Alpha v0.3 及游戏文件，请自行下载。

---

## 目录结构

```
Guyv's_BF1bot_Options/
├── Guyvs_BF1bot_Options.exe        ← 双击启动（单文件 exe，免安装）
├── 启动游戏（带fbmod）.bat         ← 自动选 ModData 方案并带 -dataPath 启动
├── 一键卸载还原.bat                 ← 恢复安装前的 dinput8.dll（有确认提示）
├── uninstall.ps1                   ← 上面 bat 调用的还原脚本
├── app/
│   ├── Data/                       ← 武器数据（主武器 + 副武器名称）
│   ├── proxy/dinput8.dll           ← 修改版代理，程序会自动安装
│   ├── tools/WeaponForge.exe       ← fbmod 生成器（程序调用，不用手点）
│   └── sdk/                        ← 内置 Frosty SDK（不需要装 Frosty Editor）
├── frosty/                          ← 两份寒霜 MOD
│   ├── BF1-Bolt-Action.fbmod           （每阵营只用本国栓动）
│   └── BF1-Bolt-Action-All.fbmod       （全部 15 把栓动都能用）
├── json/                           ← 生成的勾选清单（自动创建）
├── README.md
├── NOTICE.md
└── LICENSE
```

> `app/sdk` 已内置 Frosty SDK，**不需要安装 Frosty Editor**；
> 生成 fbmod 仍然需要 **Frosty Mod Manager** 来安装/应用。

---

## 快速开始（独立版）

1. 准备原版模组 BF1BOT v0.3（`dinput8.dll` 在游戏根目录）；
2. 双击 `Guyvs_BF1bot_Options.exe`；
3. 选择游戏目录（会记住，下次自动读取）；
4. 点 **「安装/更新代理」**（关键，只点保存不会装代理）；
5. 按需要调参数 → **「保存配置」**；
6. 用 **「启动离线游戏」** 或 `启动游戏（带fbmod）.bat` 进游戏。

> 如果之前装过 AI Patch：先装 AI Patch，再点本工具的「安装/更新代理」（只替换 `dinput8.dll`，保留补丁表），即可同时获得 AI Patch 补丁与本工具功能。

---

## 功能说明

### 人机调整

| 参数 | 默认 | 作用 |
|---|---|---|
| 远处反应延迟 | 3500 ms | >8 米发现玩家后至少等这么久才开火 |
| 近处反应延迟 | 2000 ms | ≤8 米内的反应延迟；0 沿用远处值 |
| 瞄准偏移 | 1.5° | 人机瞄准的稳定随机偏移，0 关闭 |
| 禁用 AI 迫击炮 | 关 | 人机不再携带/部署迫击炮（玩家不受影响） |

### 大栓模式

开启后，人机主武器只允许栓动步枪（**玩家不受影响**）。
需要先在 Frosty Mod Manager 里安装 `frosty/BF1-Bolt-Action.fbmod` 或 `BF1-Bolt-Action-All.fbmod`。

原理：fbmod 给每个阵营的 kit **追加**对应制式栓动（默认武器保留），代理只对 bot 否决非栓动。

### 自定义武器（两种模式）

| | 硬规则 | 软规则 |
|---|---|---|
| 按钮 | 硬规则启用自定义武器 | 软规则启用自定义武器（玩家不受影响） |
| fbmod | **替换**：清空默认武器，只留勾选的枪 | **追加**：默认武器保留，额外勾选的枪加进去 |
| 玩家 | 受限（只能用勾选的枪） | 不受限（默认枪都在） |
| 人机 | 只能用勾选的枪 | 只能用勾选的枪（代理钩子限制） |

1. 在「兵种枪械配置」里勾选武器 → 用对应按钮导出 fbmod（会同时生成 `json/<名字>.selection.json` 清单）；
2. 用 Frosty Mod Manager 安装该 fbmod；
3. 在自定义武器模式里**下拉选择这个 fbmod**（旁边会显示「软规则 / 硬规则」）；
4. 打开对应开关 → 「保存配置」（软规则会按所选 fbmod 的清单写钩子文件）；
5. 「启动离线游戏」。

> 注意：国家士兵配置只支持硬规则（代理无法区分 bot 所属国家）。

### 兵种枪械配置

- 四个兵种抽屉：突击兵 / 医疗兵 / 支援兵 / 侦察兵；
- 每个抽屉里：四个兵种的主武器板块 + 一个「副武器」板块（通用 / 专属 / 特殊分组）；
- 每个板块有「全选」，支持跨兵种 DIY（例如让突击兵用医疗兵的枪）；
- 「导入现有 fbmod（修改勾选）」可以读取本工具生成的清单，回填勾选后再改。

### 国家士兵配置

- 6 个阵营：德意志帝国 / 奥匈帝国 / 意大利王国 / 英国 / 美国 / 奥斯曼帝国；
- 按国家生成 fbmod（**硬规则**，玩家使用该国家时也会受限）。

---

## 生成与安装 fbmod

1. 在配置页勾选武器，填 fbmod 名称，点「一键生成 fbmod 文件」（硬）或「一键导出软规则 fbmod」；
2. 文件输出到程序目录的 `frosty/` 文件夹；
3. 打开 **Frosty Mod Manager** → 添加该 .fbmod → 勾选 → **Apply**（生成 `ModData/<方案>`）；
4. 回到本工具点「启动离线游戏」（勾选大栓/自定义武器模式会自动带 `-dataPath`）。

> 首次生成需要初始化 Frosty SDK（约 4 分钟），之后会复用常驻进程，每次几秒。

---

## 卸载

双击 `一键卸载还原.bat`（会先确认 y/N），或程序里的「一键卸载还原」按钮：
1. 从备份恢复 `dinput8.dll`；
2. 从 `bf1bot_tweaks.ini` 移除本工具写入的参数；
3. 删除安装记录。

---

## 常见问题

- **生成时提示工具启动失败**：确认整个文件夹完整解压（`app/tools/WeaponForge.exe` 在）；检查杀毒软件（Avast 会误杀 WeaponForge.exe，请加白名单）；
- **首次生成很慢**：Frosty SDK 初始化约 4 分钟，之后每次几秒；
- **只勾副武器不能生成**：游戏部署要求至少一把主武器，界面会提示「请选择至少一把主武器」；
- **软规则不生效**：确认已勾「软规则启用自定义武器（玩家不受影响）」+ 已选对应的软规则 fbmod + 已保存配置；日志里应有 `custom_soft=1` 和 `custom_weapons: x/x/x/x`；
- **Windows 10/11 首次运行**：exe 未签名，SmartScreen 提示「未知发布者」时选择仍要运行。

---

## 鸣谢

- **BF1BOT**（`BF1BOT_3779779 Pre-Alpha v0.3`）——作者 **Misaka_Mikoto_01**。没有这个离线人机模组，就没有本项目；本项目不包含、不修改原版模组文件，只在运行时对它做内存热补丁。
- **BF1BOT AI Patch**（[moom1zzziii-glitch/bf1_bot-Optimize](https://github.com/moom1zzziii-glitch/bf1_bot-Optimize)）——作者 **Slion-Holnfs / bf1_bot-Optimize Contributors**。本项目的代理基于它开源的「`dinput8.dll` 代理加载 + 按 RVA 运行时热补丁 + 原生函数钩子」方案改造；内置的 Frosty SDK 来自 FrostyToolsuite（MIT）。
- **battlefield-director**（[siilm/battlefield-director](https://github.com/siilm/battlefield-director)）——提供了近距开火反应与手雷烟雾视线思路。

以上项目均为 MIT 许可，本项目在修改与再分发时保留了版权声明（见 `NOTICE.md`）。

## 说明

- 仅供离线单机体验，请勿用于官方联机；
- 原版模组作者：Misaka_Mikoto_01；
- 代理基础与补丁表：bf1_bot-Optimize（MIT）；
- 近距开火反应/烟雾视线思路：siilm/battlefield-director（MIT）。
