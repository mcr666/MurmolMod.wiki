# 芒果 (Mango)

- **注册 id**：`murmol:mango`
- **类型**：食物

## 描述
可食用的芒果，种植得到**芒果丛**（`mango_bush`）。

## 变种
| 注册 id | 名称 | 说明 |
|---|---|---|
| `mango` | 芒果 | 基础水果 |
| `mango_astral` | 星辉芒果 | 幻星变种 |
| `mango_golden` | 金芒果 | 金色变种 |
| `mango_golden_enchant` | 附魔金芒果 | 附魔版本（配方 `encgoldemango.json`） |

## 获取
- 从成熟的**芒果丛**（`mango_bush`，AGE3）收获。
- 变种通过合成获得（`goldenmongo.json` 等）。

> 注意：`MangoItem` 已覆写 `getDescriptionId()` 指回 `item.murmol.mango` 翻译键（默认 BlockItem 会取方块键）。

## 相关
- [芒果丛 (Mango Bush)](Blocks/Mango-Bush) · [芒果丛阶段物品](Items/Mango-Bush-Stages)
