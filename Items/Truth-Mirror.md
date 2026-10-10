# 照妖镜 (Truth Mirror)

- **注册 id**：`murmol:truth_mirror`
- **类型**：物品 + 方块 · 显形 / 返归人类

## 描述
原「堕落者图腾」更名重做（2.2.2）。兼具**变回人类**与**放置显形镜**双重用途。

## 物品用途
1. **变回人类**：举起 3 秒（`UseAnim.BOW` 拉弓动画）后变回人类并**消耗自身**；人类形态使用无效。
2. **放置成方块**：**潜行右键**可将镜面贴到方块任意六面放置成**照妖镜方块**（`truth_mirror` block）。

## 方块用途（[照妖镜方块](Blocks/Truth-Mirror)）
- 右键镜面给予 10 秒**显形**效果（重复右键刷新时长），见 [显形机制](Systems/Reveal)。

## 配方
```
四角 铜锭 · 两侧 玻璃板
上   星辰源质(astral_matrix)
下   不死图腾
中央 摩摩尔之魂(murmol_soul)
```
（配方 `data/murmol/recipe/maketotemofasju.json` 系列）

## 注意
- 显形药效中不可用（[Reveal](Systems/Reveal)）。
