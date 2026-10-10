# 效果与药水 (Effects & Potions)

## 效果 (Mob Effects)

| id | 名称 | 说明 |
|---|---|---|
| `murmol:petrify` | 石化 | 生物贴图替换、AI 冻结，见 [石化](Systems/Petrify) |
| `murmol:reveal` | 显形 | 临时改变形态，见 [显形](Systems/Reveal) |
| `murmol:astral_infection` | 星幻感染 | 周期性伤害，见 [星幻感染](Systems/Astral-Infection) |
| `murmol:creative_shock` | 创意震撼 | 变身时 3 秒：关闭容器、禁止交互（`PetrifyLockHandlers`） |
| `murmol:frozened` | 寒冷刺骨 | 冰霜线效果 |

## 药水 (Potions)

注册于 `MurmolModPotions`。无独立注册物品，创造栏给 普通/喷溅/滞留 成品，支持药水箭。

| 药水 | 酿造 | 时长 |
|---|---|---|
| 石化药水 | 粗制药水 + 石头 | 30 秒 |
| 显形药水 | 粗制药水 + 摩摩尔之魂 | 1 分钟 |
| 显形药水（延长） | + 红石 | 5 分钟 |

> 延长版与普通版同名，时长由提示区分。

## 相关
- [石化](Systems/Petrify) · [显形](Systems/Reveal) · [星幻感染](Systems/Astral-Infection)
