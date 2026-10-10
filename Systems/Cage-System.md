# 囚笼系统 (Cage System)

- **方块 id**：`murmol:cage`

## 概述
囚笼（`cage`）通过红石信号将实体**禁锢**在笼内，是模组的核心锁定机制之一。

## 机制
- **激活禁锢**：红石激活时，踩到笼顶的玩家/生物被传送进笼内。
- **锁定期**：被困者无法移动/用物品/攻击/交互（复用 `CAGED_STATE` 锁定链路，与 [Petrify](Systems/Petrify) 的 `PetrifyLockHandlers.isLocked` 一致）。
- **单笼上限**：1 个实体，碰撞箱等比缩小至 **0.75 高**关押，释放还原缩放（`persistentData` 存原值）。
- **释放**：断电弹出笼顶；破坏方块原地释放。
- **自救**：被困者只能挖掘脚下囚笼自救（等效黑曜石时长）。
- **兜底**：`petrified_state` 附件逐 tick 自愈兜底。
- 硬度同钻石块、镐子挖掘、不会窒息。

## 相关
- [囚笼方块](Blocks/Cage) · [贪食者史莱姆](Entities/Gluttony-Slime) · [石化](Systems/Petrify)
