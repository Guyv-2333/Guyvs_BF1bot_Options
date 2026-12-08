# Guyv's BF1bot Options

BF1BOT v0.3的Bot调整工具：设置人机开火延迟、设置瞄准偏移、禁用 AI 迫击炮，并可使用fbmod开启人机大栓模式。

<img width="1050" height="1014" alt="image" src="https://github.com/user-attachments/assets/84bf03f6-8ddb-4bf9-9168-4d7e870976ad" />




# 注意

-本项目并不提供 BF1BOT_3779779 Pre-Alpha v0.3 及游戏文件，请自行下载。

-本项目由AI辅助生成，但流程结构人工可控。

## 目录结构

```
Guyv's_BF1bot_Options/
├── Guyvs_BF1bot_Options.exe        ← 双击启动（单文件 exe，免安装）
├── 启动游戏（带大栓MOD）.bat         ← 读本目录 game_dir.txt，直接启动游戏
├── 一键卸载还原.bat                 ← 恢复安装前的 dinput8.dll
├── uninstall.ps1                   ← 上面 bat 调用的还原脚本
├── frosty/                          ← 两份寒霜 MOD
│   ├── BF1-Bolt-Action.fbmod           （每阵营只用本国栓动）
│   └── BF1-Bolt-Action-All.fbmod       （全部 15 把栓动都能用）
├── proxy/
│   └── dinput8.dll                 ← 修改版代理，程序会自动安装
├── game_dir.txt                    ← 程序记住的游戏目录
├── README.md
├── NOTICE.md
└── LICENSE
```

## 安装

1. 准备原版模组 BF1BOT v0.3（`dinput8.dll` 在游戏根目录）；
2. 双击 `Guyvs_BF1bot_Options.exe`；
3. 选择游戏目录（会自动记住）；
4. 点 **「安装/更新代理」**（关键：会把原模组恢复成 `bf1bot.dll`，再放入我们的代理；只点「保存配置」不会装代理）；
5. 按需要调参数 → 点 **「保存配置」**；
6. 点 **「启动离线游戏」**（或双击 bat）。

## 界面按钮

| 按钮 | 作用 |
|---|---|
| 保存配置 | 写 `bf1bot_tweaks.ini`：反应延迟、瞄准偏移、大栓模式、禁用迫击炮 |
| 安装/更新代理 | 备份并替换游戏目录的 `dinput8.dll`（蓝色主按钮，还原/重装后必须点） |
| 检查大栓 MOD | 扫描 `ModData` 里有没有大栓 MOD 方案 |
| 启动离线游戏 | 勾选大栓模式 → 带 `ModData` 启动；未勾选 → 直接启动 |
| 一键卸载还原 | 恢复安装前的 `dinput8.dll`，移除本工具参数 |

## 参数

| 参数 | 默认 | 作用 |
|---|---|---|
| 远处反应延迟 | 3500 ms | 人机在 >8 米发现玩家后至少等这么久才开火 |
| 近处反应延迟 | 2000 ms | ≤8 米内的反应延迟；0 沿用远处值 |
| 瞄准偏移 | 1.5° | 人机瞄准的稳定随机偏移，0 关闭 |
| 大栓模式 | 关 | 人机主武器只允许栓动步枪（玩家不受影响） |
| 禁用 AI 迫击炮 | 关 | 人机不再携带/部署迫击炮（玩家不受影响） |

## 大栓模式

`frosty/` 里两份 MOD 二选一：

- `BF1-Bolt-Action.fbmod`：每个兵种只多出**本阵营**的栓动步枪（只有原厂无瞄具版本）；
- `BF1-Bolt-Action-All.fbmod`：每个兵种多出**全部 15 把**栓动步枪。

用 Frosty Mod Manager 添加 → 勾选 → Apply，生成 `ModData/<方案名>`；回到本工具勾选「大栓模式」并保存。

## 卸载

双击 `一键卸载还原.bat`，或程序里的「一键卸载还原」按钮：

1. 从 `dinput8.dll.bak-reaction` 恢复（没有备份时用 `bf1bot.dll` 恢复）；
2. 从 `bf1bot_tweaks.ini` 移除本工具的五个参数；
3. 删除本工具的安装记录。

## 系统要求

- Windows 10 1809+ / Windows 11；
- 单文件自包含，不需要 .NET 或 Windows App SDK；
- 少数精简系统若提示缺少 `vcruntime140.dll` / `msvcp140.dll`，安装 VC++ 2015-2022 运行库；
- exe 未签名，SmartScreen 提示「未知发布者」时选择仍要运行。

## 与BF1BOT AI Patch的兼容使用

本工具可以与 [BF1BOT AI Patch](https://github.com/moom1zzziii-glitch/bf1_bot-Optimize)（下称 AI Patch）同时使用，两者不冲突。

**推荐顺序**：

1. 先按 AI Patch 的说明完整安装它（含补丁表和配置）；
2. 打开本工具，选择游戏目录，点「安装/更新代理」——只替换 `dinput8.dll`，补丁表保留；
3. 调整参数并点「保存配置」；
4. 启动游戏。此时 AI Patch 的 119 条补丁 + 本工具的反应延迟 / 瞄准偏移 / 大栓模式 / 禁用迫击炮同时生效。

**注意**：

- AI Patch 的「一键部署」或更新会把自己的代理写回去，本工具的功能会暂时失效，再点一次本工具的「安装/更新代理」即可；
- AI Patch 的配置界面只修改它认识的参数，本工具写入的 `bot_reaction_far_ms`、`bot_reaction_near_ms`、`bot_aim_offset_deg`、`bot_bolt_action_only`、`bot_no_mortar` 会保留在 `bf1bot_tweaks.ini` 中；
- 不装 AI Patch 也能单独使用，只是没有 AI Patch 的 AI 行为补丁。

**原理**：
本工具的 `proxy/dinput8.dll` 基于 AI Patch 的代理源码（MIT）改造而来，是它的超集。只要游戏目录里保留 AI Patch 的 `bf1bot_patches.txt` 补丁表，我们的代理在启动时会自动加载并应用 AI Patch 的全部补丁。

## 鸣谢

- **BF1BOT**（`BF1BOT_3779779 Pre-Alpha v0.3`）——作者 **Misaka_Mikoto_01**。
- **BF1BOT AI Patch**（[moom1zzziii-glitch/bf1_bot-Optimize](https://github.com/moom1zzziii-glitch/bf1_bot-Optimize)）——作者 **Slion-Holnfs / bf1_bot-Optimize Contributors**。本项目的代理正是基于它开源的「`dinput8.dll` 代理加载 + 按 RVA 运行时热补丁 + 原生函数钩子（hook）接管 bot 行为」这套技术方案改造而来。
- **battlefield-director**（[siilm/battlefield-director](https://github.com/siilm/battlefield-director)）——提供了「人机近距开火反应窗」与「手雷烟雾视线遮挡」的原始观测思路。

以上项目均为 MIT 许可，本项目在修改与再分发时保留了它们的版权声明（见 `NOTICE.md`）。

## 说明

- 仅供离线单机体验，请勿用于官方联机；
- 原版模组作者：Misaka_Mikoto_01；
- 代理基础与补丁表：bf1_bot-Optimize（MIT）；
- 近距开火反应/烟雾视线思路：siilm/battlefield-director（MIT）。
