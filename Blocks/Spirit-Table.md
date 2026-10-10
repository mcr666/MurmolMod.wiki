# 唤灵台 (Spirit Table)

- **注册 id**：`murmol:spirit_table`
- **类型**：方块（交互核心）

## 描述
变形系统的**核心方块**。4 个物品槽位，用于摆放祭品材料并触发变形。

## 功能
- **摆放材料**：手持物品右键放入，空手或潜行右键依次取下；物品 2×2 平放展示于台面。
- **触发变形**：手持**摩摩尔之魂**（`murmol_soul`）右键，进行无序配方检测，匹配成功消耗材料变形。
- **收取灵魂**：手持**魂之瓶**（`soul_bottle`）右键，收取对应形态的灵魂物品。

## 配方
```
BDB
 A
CCC
```
- B = 磨制深板岩 · A = 工作台 · D = 幻星锭 · C = 黑曜石
- （`spirit_table.json`）

## 相关
- [变形机制](Systems/Transformation) · [摩摩尔之魂](Items/Murmol-Soul) · [魂之瓶](Items/Soul-Bottle)
