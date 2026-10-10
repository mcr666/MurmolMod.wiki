# 变形机制 (Transformation)

MurmolMod 的核心玩法：玩家可化身数种东方神兽形态。逻辑集中在 **`FeralFormManager`**，形态注册于 **`FeralForms`** 注册表。

## 形态列表

| id | 名称 | 页面 |
|---|---|---|
| `human` | 人类 | [Human](Forms/Human) |
| `luohong` | 落瓣春花 | [Petalfall Vernal](Forms/Petalfall-Vernal) |
| `chen_huang` | 乘黄 | [Chen Huang](Forms/Chen-Huang) |
| `moss_beast` | 苔叶兽 | [Moss Beast](Forms/Moss-Beast) |
| `silkmoth` | 月蛾 | [Silkmoth](Forms/Silkmoth) |
| `komainu` | 狛犬 | [Komainu](Forms/Komainu) |
| `wenyao` | 文鳐 | [Wenyao](Forms/Wenyao) |
| `ferocious` | 狰 | [Ferocious](Forms/Ferocious) |

## 变形途径

1. **形态之魂**：手持对应形态之魂（`*_soul`）右键直接变身为该形态。
2. **唤灵台**：将祭品材料放在唤灵台上，手持**摩摩尔之魂**右键，无序配方匹配成功即变形。
3. **返归人类**：人类形态（水桶 + 不死图腾 + 绿宝石 + 任意船配方）；或用**照妖镜**举起 3 秒。

## 机制要点

- **属性修饰符**（id `murmol:tf`）：各形态按环境（洞穴/地面/昼夜/水中）增减，见各形态页面。
- **变身瞬间**：附加**失明 + 创造冲击 + 缓慢**各 3 秒。
- **护甲**：量子态附魔可让装备在变形时不脱落（[Enchantments](Systems/Enchantments)）。
- **骑乘**：骑乘载具（矿车/船/马等）时动画统一为潜行待机（坐姿）。
- **指令**：`/murmol tf <form>`（权限 2），Tab 补全形态 id，绕过两仪禁用（`ignoreToggle`）。

## 相关
- [唤灵台](Blocks/Spirit-Table) · [形态之魂](Items/Soul-Items) · [两仪](Systems/Two-Principles) · [显形](Systems/Reveal)
