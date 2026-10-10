# 月蛾 (Silkmoth)

- **注册 id**：`murmol:silkmoth`
- **类型**：形态（振翅夜行者）

## 描述
振翅悬停的夜行者：**翱翔于天际，夜晚如鱼得水，白天露天则虚弱迟缓**。原「飞蛾」于 2026-09-25 汉化改名为「月蛾」（英文名 silkmoth 不变）。

## 特性
- **悬停飞行**：按空格（跳跃输入）即切 `wings_flying`，无需等离地；长按上升、松手下落。
- **烘焙姿态路径**（`animateCoreBones=false`），专属 Silkmoth 模型 / 动画 / 贴图，`biped_*` 附加骨骼渲染。
- **环境机制**（`updateSilkmothEnvironmentModifiers`）：
  | 条件 | 效果 |
  |---|---|
  | 露天白天（天空光>0） | 移速 -0.05 · 生命 -4（`tf_silkmoth_day`） |
  | 露天夜晚 | 移速 +0.05 · 生命 +4（`tf_silkmoth_night`） |
  | 黑暗处 | 无增减 |
- **白天可睡觉**（`CanPlayerSleepEvent`）。
- **可穿胸甲**（胸甲槽不参与变形掉落，`canWearChestArmor=true`）。
- **唯一显示第一人称手臂**的形态；物品原版手持（不叼嘴）。
- 恢复原版碰撞箱与眼高。

## 祭品（变形材料）
见形态类 `getTransformMaterials()`。

## 相关物品
- [月蛾之魂](Items/Soul-Items)

## 起源（NeoOrigins）
- `origins.murmol.silkmoth`：选择该起源时自动变形为月蛾（`sync_silkmoth` 力量）。
