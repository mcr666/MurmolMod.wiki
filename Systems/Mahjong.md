# 麻雀 (Mahjong)

- **命名空间**：`richi`

## 概述
模组内置了完整的**立直麻雀（日麻）**玩法。

## 内容
- **风盘（2×2 麻雀桌）**：四人牌局（东南西北，25000 点起步）。
- **NPC 玩家**：[摩摩尔（Murmol NPC）](Entities/Murmol-NPC)（钉位传送）。
- `/murmol mahjong refresh`：清理麻雀桌面实体。
- 帕秋莉手册「杂项 → 日麻」有入门条目。
- 观战可摊开四家手牌（`spectatorOpenHands` 配置）。

## 风盘点歌
手持任意唱片（`JUKEBOX_PLAYABLE` 组件）右击风盘 → 服务端向 32 格内玩家广播 `FengPanMusicPayload.PlayRecord`，客户端在桌心播唱片音效（`RECORDS` 声道，`MusicManagerMixin` 压制原版 BGM 至唱片时长结束后 5 秒恢复），一次性提示「正在播放xxx」（曲名绿色），唱片不消耗、不开大厅。

## 相关
- [音乐唱片](Items/Music-Discs) · [麻雀屋](Systems/Astral-Biome)
