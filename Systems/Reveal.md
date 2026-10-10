# 显形 (Reveal)

- **效果 id**：`murmol:reveal`

## 概述
显形效果（`murmol:reveal`）：让玩家**临时变回 / 改变形态**，用于揭示真身。

## 触发途径
- 右键**照妖镜方块**（镜面），给予 10 秒显形（重复右键刷新时长）。
- 饮用**显形药水**（粗制 + 摩摩尔之魂，1 分钟；+红石 → 5 分钟延长版）。

## 机制要点
- **首次生效记录原形态**至 `PlayerVariables.revealOriginalFormId`（持久附件，跨重登）并**临时替换形态**：
  - 变形者 → 人类
  - 人类 → 两仪启用中的随机形态
- **结束复原**：效果 Expired / Remove 事件 + 服务端 tick 自愈双保险。
- **锁定**：显形期间灵魂物品与照妖镜不可用（`RevealManager.isLocked`）。
- **粒子**：绿色粒子；图标复用照妖镜贴图。
- 药水路径经 `RevealMobEffect.onEffectStarted`，方块路径经 `RevealManager.apply`，共用 `beginReveal`。

## 药水
| 药水 | 酿造 | 时长 |
|---|---|---|
| 显形药水 | 粗制药水 + 摩摩尔之魂 | 1 分钟 |
| 显形药水（延长） | + 红石 | 5 分钟 |

## 相关
- [照妖镜物品](Items/Truth-Mirror) · [照妖镜方块](Blocks/Truth-Mirror) · [变形机制](Systems/Transformation)
