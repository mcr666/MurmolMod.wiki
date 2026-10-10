# 形态之魂 (Soul Items)

各形态的「形态之魂」是变形媒介物品：**手持右键即可直接变身为对应形态**，也是合成的关键材料。

> 通用配方：**古代知识残页 + 摩摩尔之魂 + 对应祭品**。所有形态之魂的动态贴图均有 4 帧动画（`frametime 3`）。

| 注册 id | 名称 | 对应形态 | 额外说明 |
|---|---|---|---|
| `chen_huang_soul` | 乘黄之魂 | [乘黄](Forms/Chen-Huang) | — |
| `luohong_soul` | 春花之魂 | [落瓣春花](Forms/Petalfall-Vernal) | — |
| `moss_beast_soul` | 苔叶之魂 | [苔叶兽](Forms/Moss-Beast) | — |
| `silkmoth_soul` | 月蛾之魂 | [月蛾](Forms/Silkmoth) | 4 帧动态贴图 |
| `komainu_soul` | 狛犬之魂 | [狛犬](Forms/Komainu) | 4 帧动态贴图 |
| `wenyao_soul` | 文鳐之魂 | [文鳐](Forms/Wenyao) | 贴图暂用月蛾之魂占位 |
| `ferocious_soul` | 狰之魂 | [狰](Forms/Ferocious) | — |

## 获取

- 通过**唤灵台**：手持**魂之瓶**（`soul_bottle`）右键已匹配的唤灵台，收取对应形态的灵魂物品。
- 或直接合成（残页 + 摩摩尔之魂 + 祭品）。
- 变形状态下手持**不死图腾**右键，可获得当前形态的灵魂物品（消耗图腾，40 tick 冷却）。

## 使用

- 手持右键 → 触发完整变形流程（`FeralFormManager.transformFromItem`）。
- 若对应形态被**两仪**禁用，会提示失败且不消耗物品（详见 [Two Principles](Systems/Two-Principles)）。
- 显形药效中不可用（[Reveal](Systems/Reveal)）。

## 相关

- [摩摩尔之魂](Items/Murmol-Soul) · [魂之瓶](Items/Soul-Bottle) · [古代知识残页](Items/Ancient-Knowledge-Scrap)
