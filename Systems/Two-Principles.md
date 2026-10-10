# 两仪 (Two Principles)

- **方块 id**：`murmol:two_principles`

## 概述
「两仪」方块（太极图）管理本世界各形态的**启用状态**。右键打开形态管理 GUI，动态检测已加载形态并实时显示启用状态。

## 功能
- **权限**：3 级权限可编辑（点击行切换 / 全部启用 / 全部禁用），改动经「确认」批量提交、「取消」放弃；普通玩家只读。
- **效果**：
  - 被禁用的形态无法通过信物变形（提示「该形态已被两仪禁用」且不消耗物品）。
  - 已变形者不受影响。
  - 指令变形绕过（`/murmol tf`）。
- **持久化与同步**：世界级 SavedData（`FeralFormToggles`）+ S→C / C→S 网络同步；登录同步、修改广播。

## 配方
四白四黑混凝土太极形 + 中间摩摩尔之魂（`two_principles.json`）。

## 相关
- [两仪方块](Blocks/Two-Principles) · [变形机制](Systems/Transformation)
