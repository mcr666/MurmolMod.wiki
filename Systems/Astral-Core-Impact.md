# Astral Core 冲击 (Astral Core Impact)

- **弹射物 id**：`murmol:astral_core_projectile`
- **来源物品**：`murmol:astral_core` / `murmol:astral_codex`

## 概述
由 **Astral Core** 物品或**星幻奥秘**（Astral Codex）发射的有重力弹射物，命中实体/方块或 5 秒后触发**星幻冲击**。

## 冲击效果（2026-09-30 新增）
1. **视觉闪电劈落** + **圆心不破坏方块爆炸**（强度 3.0）。
2. 触发点同一高度生成**同心圆粒子**（半径 4→0 逐圈收缩，每圈粒子带 ±1 随机偏移，约 12 圈 / 每 tick 一圈）。
3. 粒子 50% 向上 / 50% 向下螺旋（圆周运动 + 切向匀加速外扩 1.015 + 垂直匀加速 0.005），5 秒销毁。
4. 音效 `astral_burst` 播放一次。
5. 半径 4 内所有实体（含释放者）**强力上抛一次**并获得**星幻感染 5 秒**。

## 星幻感染结算（2026-10-03 修复）
- 此前伤害公式 `0.3×amplifier` 在 0 级时为 0，导致对玩家实际无伤害。
- 现改为每 20 tick（1 秒）结算一次 `1.0×(amplifier+1)` 伤害（`shouldApplyEffectTickThisTick` 按 `duration%20` 触发）。

## 相关
- [Astral Core](Items/Astral-Core) · [星幻奥秘](Items/Astral-Codex) · [星幻感染](Systems/Astral-Infection)
