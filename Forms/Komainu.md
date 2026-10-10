# 狛犬 (Komainu)

- **注册 id**：`murmol:komainu`
- **类型**：形态（守护石像）

## 描述
守护之犬：**静止片刻便化作磐石，免除多数怪物注意并获得抗性**；立于磐座上更可入定回血。

## 石像机制
- **静止石化**：静止 5 秒进入「石像」状态（2.1.2 起）。
  - 贴图变为原版石头（磐座上为苔石），抗性提升（Ⅱ 级）、锁定潜行动画。
  - 2 格外怪物无法选取（`TargetingConditionsMixin`）。
  - 进出伴随石头破坏粒子；移动解除。
- **磐座石化**：站在磐座（`banza`）上右键**立即石化** + **缓慢回血**；石像期间回血。
  - 仅按 **Shift** 解除（使用物品 / 挥动手臂不打断）。
- **免疫石化**：狛犬形态对石化效果免疫。
- 身体贴图 `komainu.png`（2026-09-30 换新 Komainu2）。
- 不显示第一人称手臂；头盔跟随兽头渲染（`FeralArmorLayerMixin`）。

## 祭品（变形材料）
**石头 / 樱花树苗 / 骨头 / 钻石**。

## 相关物品
- [狛犬之魂](Items/Soul-Items) · [磐座](Blocks/Banza-Pedestal) · [石化机制](Systems/Petrify)

## 起源（NeoOrigins）
- `origins.murmol.komainu`：选择该起源时自动变形为狛犬（`sync_komainu` 力量）。
