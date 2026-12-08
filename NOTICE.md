# NOTICE — Guyv's BF1bot Options 第三方代码与署名

本项目（Guyv's BF1bot Options）是社区非官方补丁，仅用于《战地 1》离线人机模式研究。

## 上游项目

### BF1BOT AI Patch — `moom1zzziii-glitch/bf1_bot-Optimize`

- 许可证：MIT
- 版权：Copyright (c) 2026 bf1_bot-Optimize Contributors
- 用途：本项目的 `proxy/dinput8.dll` 以其代理加载器、补丁表和 `combat_sight` 模块为基础修改而来；修改点包括：
  - `bot_reaction_far_ms` / `bot_reaction_near_ms`：按距离分档的发现后开火延迟；
  - `bot_aim_offset_deg`：按 bot+目标+时间窗生成的稳定伪随机瞄准偏移；
  - `bot_bolt_action_only`：在人机主武器候选里只放行栓动步枪；
  - `bot_no_mortar`：禁止人机携带/部署迫击炮；
  - 独立模式（无补丁表）下仍安装代理层钩子；
  - 放宽原 `shotgun_reaction_ms` 的 800ms 上限，并兼容旧键。

### battlefield-director — `siilm/battlefield-director`

- 许可证：MIT
- 用途：`combat_sight.inc` 中「人机近距开火反应窗」与「手雷烟雾视线遮挡」的原生观测思路与部分结构参考（该文件头部保留原注释）。

### Frosty Toolsuite — `CadeEvs/FrostyToolsuite`

- 许可证：MIT
- 用途：本项目的 `frosty/*.fbmod` 模组基于 Frosty Editor 1.0.6.3 的 SDK 导出；发布物不包含 Frosty 工具本身。

## 原版模组

- **BF1BOT_3779779 Pre-Alpha v0.3**，作者 **Misaka_Mikoto_01**。
- 本项目不包含、不修改原版模组文件；代理在运行时按原始字节校验后热补丁。

## 游戏与商标

《战地 1》及相关商标归 Electronic Arts / DICE 所有。本项目与 EA 无关，仅面向离线单机体验，请勿用于官方联机。

## 修改说明

本项目在上述代码基础上的修改均以 MIT 条款公开；如再分发，请保留本 NOTICE、`LICENSE` 以及各上游项目的版权声明。
