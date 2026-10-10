# 苔叶兽 (Moss Beast)

- **注册 id**：`murmol:moss_beast`
- **类型**：形态（洞穴之子）

## 描述
洞穴之子：**在地下获得移速与挖掘加成**，露天则步履蹒跚；体格强健，生命值提升且难以被击退。

## 环境修饰符
| 位置 | 效果 | 修饰符 id |
|---|---|---|
| 洞穴（天空光 = 0） | 移速 +0.02 · 跳跃 +0.2 · 挖掘 +1 | `murmol:tf_cave` |
| 地面（露天） | 移速 -0.015 | `murmol:tf_surface` |

> 判定：所处位置天空光 `getBrightness(LightLayer.SKY) == 0` 视为洞穴。

## 相关物品
- [苔叶之魂](Items/Soul-Items) · [植之心](Items/Tree-Heart)

## 起源（NeoOrigins）
- `origins.murmol.moss_beast`：选择该起源时自动变形为苔叶兽（`sync_moss_beast` 力量）。
