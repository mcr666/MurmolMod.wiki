# 文鳐 (Wenyao)

- **注册 id**：`murmol:wenyao`
- **类型**：形态（水中飞鱼）

## 描述
水中飞鱼：**可在水中呼吸、游泳迅捷且可振翅出水，但离水便缺氧窒息、陆上寸步难行**。

## 特性
- **悬停飞行**：同月蛾机制。
- **环境机制**（`updateWenyaoEnvironmentModifiers`）：
  | 条件 | 效果 |
  |---|---|
  | 水中 | 回满氧气 + 移速 +0.06 + 水动效率 +1.0（`tf_wenyao_water`） |
  | 陆上 | 移速 -0.085（`tf_wenyao_land`）+ 缺氧窒息 |
- **陆上窒息**：用「缺氧量」计数抵消原版 baseTick 每 tick 回氧（直接 setAirSupply 会被回充抵消）。
- **整体替换渲染**：`WenyaoPlayerRenderer` + `fish_*` Bedrock 动画（改名 / 实体 / 贴图 / 动画由 changed 模组方案接入）。
- 碰撞箱高 **0.5**。
- 第一人称持物品正常渲染、空手不显示手臂；第三人称不渲染手持物品。

## 祭品（变形材料）
**任意鱼（`fishes` 标签，`getTagMaterial()` 标签匹配）/ 幻翼膜 / 水草 / 水桶**。

## 相关物品
- [文鳐之魂](Items/Soul-Items)

## 起源（NeoOrigins）
- `origins.murmol.wenyao`：选择该起源时自动变形为文鳐（`sync_wenyao` 力量）。
