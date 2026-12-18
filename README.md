# Limbus Company x Hollow Knight 外观替换 Mod（五人合集 · 2026-12-18 更新）

把《边狱公司》的五个人格替换成《空洞骑士》角色。本仓库上次只放了堂吉诃德/辛克莱，这次更新为**五个人格、4 个最新版包**合集。

![五人外观预览](preview_five_skins.jpg)

## 最新下载（2026-12-18）

| 人格 | PID | 新外观 | 最新包 |
|---|---:|---|---|
| 堂吉诃德 · 楔子事务所 | 10316 | 大黄蜂 Hornet | `KnightHornetWedge-v2.3.3.zip` |
| 辛克莱 · 楔子事务所 | 11017 | 小骑士 The Knight | `KnightHornetWedge-v2.3.3.zip` |
| 奥提斯 · 楔子事务所代表 | 11116 | 纯粹容器 Pure Vessel | `PureVesselOutis-v1.1.0.zip` |
| 格里高尔 · 黎明事务所代表 | 11216 | 白王 White King | `WhiteKingDawnGregor-v6.0.1.zip` |
| 浮士德 · 黎明事务所收尾人 | 10216 | 白色夫人 White Lady | `WhiteLadyDawnFaust-v1.0.0.zip` |

- `KnightHornetWedge-v2.3.3.zip` — 大黄蜂 + 小骑士（同一包，40 + 36 个 SD 动作帧 + 待机 Spine；小骑士为原版 2/3 尺寸）。
- `PureVesselOutis-v1.1.0.zip` — 纯粹容器 × 奥提斯（52 个战斗 SD 帧 + 待机 Spine；v1.1.0 起全部模型放大 1.5 倍）。
- `WhiteKingDawnGregor-v6.0.1.zip` — 白王 × 格里高尔（v6 整体烘焙版：63/64 帧 body+p1+p2 合为单张完整角色；v6.0.1 修正 s6_f2/s7_f2「准备拔背上的剑」姿势）。
- `WhiteLadyDawnFaust-v1.0.0.zip` — 白色夫人 × 浮士德（66 个战斗本体帧 + 待机 Spine）。

旧版 `KnightHornetWedge-v2.2.0.zip` 和旧预览仍留在根目录，作为回退；最新版以下载表为准。

## 本次更新了什么

- **KnightHornetWedge v2.2.0 → v2.3.3**：小骑士三技能特写修正（Q 版头身比恢复、背身/侧脸朝向与尺寸统一）、相关镜像帧同步；其余帧与大黄蜂不变（详见包内 README）。
- **PureVesselOutis v1.1.0**：奥提斯纯粹容器全部模型放大 1.5 倍；含 11116 与 11216 中的镜像帧。
- **WhiteKingDawnGregor v6.0.1**：剑/手铠/符文层透明并整体烘焙进角色模型；21 帧修复 + S8 漏帧补齐；v6.0.1 修正 `s6_f2`/`s7_f2` 的拔剑姿势。
- **WhiteLadyDawnFaust v1.0.0**：白色夫人 66 帧战斗本体 + `yuna_faust_idle` 待机；原版效果层保持。

以上更新均在 LimbusSkinManager v2.6.1 中与原有 mod 一起应用通过；Manager 状态 `modded_intact`。10216（白色夫人）与 10316/11017/11116/11216 之间的连携镜像随各自包自带。

## SHA-256

| 文件 | SHA-256 |
|---|---|
| `KnightHornetWedge-v2.3.3.zip` | `59d1770a8f753f53d48f117ce445ed1a23bbc38e64044af9269a22dd2576ae40` |
| `PureVesselOutis-v1.1.0.zip` | `a55b4a071ee3a46ec70f79d670676cf01bf70f7e92457b9e663e69b53f7f8c25` |
| `WhiteKingDawnGregor-v6.0.1.zip` | `252b66c7c7446a9f5d8c8a089762efaa60a9a6a0aed176516651e8d941f98652` |
| `WhiteLadyDawnFaust-v1.0.0.zip` | `c885bd5a5184e67d4189dd5af5149bd05020b6d32b7e38eb9f0c1f48588b406a` |

## 安装

1. 关闭游戏，用 **LimbusSkinManager v2.6.1** 逐个导入需要的 zip，并勾选要用的 mod。
2. 五个可同时勾选（combo_sync 开启）；应用后 Manager 显示 `modded_intact` 即可。
3. 回退：在 Manager 中还原，或使用对应旧版 zip（`KnightHornetWedge-v2.2.0.zip` 仍在仓库中）。

## 其它

- 适用 Limbus Company PC Steam 官服；需要 Manager v2.6.1。
- 只替换外观资产：战斗 SD 帧、待机 Spine、连携镜像；原版立绘、语言、语音、动画时间轴和独立特效不变（各包另有说明）。
- 常见问题：确认游戏已关闭、Manager 已应用成功并且五个 mod 一起应用。
