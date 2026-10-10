# 石化 (Petrify)

- **效果 id**：`murmol:petrify`

## 概述
石化是模组的核心控制机制之一。被石化的生物**贴图替换为石头、AI 冻结、无法行动**。

## 触发途径
- 踩上 / 挖掘**诅咒石头**（`cursed_stone`）。
- 喷**石化药水**（粗制 + 石头酿造，30 秒）。
- 狛犬形态**静止 5 秒**或立于**磐座**右键（[狛犬](Forms/Komainu)）。

## 机制要点
- **同步附件**：生物贴图替换依赖 `petrified_state` 同步型数据附件（原版不把生物效果同步给观察客户端，`ClientboundUpdateMobEffectPacket` 只发本人/登录/坐骑乘客）。
- **三路清除**：效果过期 / 牛奶 / 逐 tick 自愈，清除并恢复 AI。
- **交互锁**：石化 / 禁锢 / 创造冲击统一在 `PetrifyLockHandlers.isLocked`（禁止用 mayBuild 做临时交互锁）。
- **粒子**：所有石化类效果始终不显示粒子（`PetrifyEffectInvisibleMixin`）。
- **免疫**：狛犬形态免疫石化。
- **磐座石化**：仅按 Shift 解除（使用物品 / 挥动手臂不打断）。

## 药水
| 药水 | 酿造 | 时长 |
|---|---|---|
| 石化药水 | 粗制药水 + 石头 | 30 秒 |

（普通/喷溅/滞留/药水箭均支持，见 [Effects & Potions](Systems/Effects-Potions)）

## 相关
- [诅咒石头](Systems/Cursed-Stone) · [磐座](Blocks/Banza-Pedestal) · [狛犬](Forms/Komainu)
