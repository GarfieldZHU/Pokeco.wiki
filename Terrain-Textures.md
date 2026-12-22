# Terrain textures and assets

English | [中文](#中文) · [Wiki home](Home)

## Regional rollout · 22 December 2026

- HGSS (Johto–Kanto) uses a continuous L1–L8 regional pyramid with sparse L16/L32 close-ups. Hoenn uses the registered `emerald` L1–L8 sheet, with ORAS as the geographic reference. The dedicated ORAS interior and routing inventory is future work.
- The [v16 release](https://github.com/GarfieldZHU/Pokeco/releases/tag/terrain-assets-v16) publishes three refreshed packages (HGSS base, HGSS close-up and Hoenn base) with 431 files. The complete manifest also retains three v15 pilot-scene packages, totalling 469 files. The v16 candidate includes connected river and bridge approaches, waterfall material, Mt. Pyre and reef-guided Hoenn routes.
- Pages was checked at `6a439e00` on 22 December. The matching v16 source, map data and manifest are submitted in [PR #150](https://github.com/GarfieldZHU/Pokeco/pull/150) and need to merge and deploy before the updated textures are visible in the public demo. Consult the [live release record](https://garfieldzhu.github.io/Pokeco/release.json).
- Stage 3 continues with Hoenn deployment and seabed material, then Sinnoh. Later generations follow the rollout in [#96](https://github.com/GarfieldZHU/Pokeco/issues/96).

## HGSS coastal audit · #140

| Area | v16 audit |
| --- | --- |
| Vermilion Bay, S.S. Aqua and Route 12 | Implemented; verify the public build. |
| Whirl Islands | Four separate islands still need to be carved out, including the mainland water gap and entrance/Surf alignment. |
| Routes 47–48 | Both waterfalls are visible; the cliff corridor north to the Safari Zone still crosses a water gap. |
| Coast and Route 25 | Refine geometric coastlines and shape the Sea Cottage headland. |
| Ruins of Alph and National Park | Add stone ground and improve the park woodland outline. |

Complete the remaining P1 topology before P2 details, then rebake affected levels, confirm seam and route checks, and verify Pages. Keep [#140](https://github.com/GarfieldZHU/Pokeco/issues/140) open until its acceptance criteria pass. [#39](https://github.com/GarfieldZHU/Pokeco/issues/39) tracks independent building exteriors.

## Asset workflow

The terrain packages are immutable GitHub Release archives. CI restores them from `data/terrain/assets-manifest.json`, checks archive and extracted-file SHA-256, and builds the versioned Pages asset directory. The renderer provides a texture toggle with vector fallback. Buildings and routes remain independent. The cadence is two terrain releases per Asia/Shanghai week, with one shared Monday–Thursday slot. The maintainer authorized publishing v16 early using the weekend slot. Both slots for the week of 21 December are consumed.

- [Terrain plan](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/terrain-texture-plan.md)
- [Material guide](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/terrain-material-guide.md)
- [Asset management](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/terrain-assets.md)
- [Hoenn surface plan](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/hoenn-surface-plan.md)
- [#138 ORAS geography](https://github.com/GarfieldZHU/Pokeco/issues/138) · [#141 waterfalls](https://github.com/GarfieldZHU/Pokeco/issues/141) · [#142 river systems](https://github.com/GarfieldZHU/Pokeco/issues/142)

## 中文

[English](#terrain-textures-and-assets) | 中文 · [Wiki 首页](Home#中文)

### 地区进度 · 2026 年 12 月 22 日

- 城都—关都 HGSS 使用连续 L1–L8 瓦片及稀疏 L16/L32 近景。丰缘采用已配准的 `emerald` L1–L8 版图，以 ORAS 为地理基准，完整 ORAS 独立版本室内及路线仍待扩展。
- [v16](https://github.com/GarfieldZHU/Pokeco/releases/tag/terrain-assets-v16) 发布 HGSS 基础、HGSS 近景及丰缘基础三个更新包，共 431 个文件；完整清单还引用三个 v15 独立场景包，合计 469 个文件。新版本包括连通水系与桥梁、瀑布材质、送神山及礁石引导的丰缘水路。
- 12 月 22 日检查 Pages 时线上提交为 `6a439e00`。v16 源码、地图数据及清单已提交 [PR #150](https://github.com/GarfieldZHU/Pokeco/pull/150)，合入和部署后才能使用新纹理。[实时发布清单](https://garfieldzhu.github.io/Pokeco/release.json)
- 阶段 3 继续完成丰缘部署验收及海底材质，然后推进神奥。后续按世代扩展，见 [#96](https://github.com/GarfieldZHU/Pokeco/issues/96)。

### HGSS 海岸地貌复核 · #140

| 地区 | v16 复核状态 |
| --- | --- |
| 枯叶湾、水流号、12 号道路 | 已实现，待线上部署验收。 |
| 漩涡列岛 | 仍需分离四座岛、与主岛的水道及洞口和冲浪路线。 |
| 47–48 号道路 | 已有双瀑，北侧通往狩猎地带的悬崖陆路仍需填补水面断口。 |
| 海岸与 25 号道路 | 自然化局部岸线，突出正辉小屋海角。 |
| 阿露福遗迹与自然公园 | 增加石质地表，优化公园林荫轮廓。 |

先做剩余 P1 水陆拓扑，再做 P2 地貌细节，重烘受影响的档位并验收接缝、路线和 Pages。完成验收前保持 [#140](https://github.com/GarfieldZHU/Pokeco/issues/140) 开放，建筑外景由 [#39](https://github.com/GarfieldZHU/Pokeco/issues/39) 独立追踪。

### 资产管理

瓦片存放于不可变 GitHub Release 归档。CI 按 `data/terrain/assets-manifest.json` 恢复及校验 SHA-256，再生成独立版本的 Pages 资产目录。地图支持纹理显隐和矢量回退，建筑和路线保持独立。上海时区每周限两次资产发布，周一至周四共享一个额度。维护者已批准 v16 提前使用周末额度，12 月 21 日当周的两次额度已耗尽。

- [地形纹理计划](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/terrain-texture-plan.md)
- [地形材质指南](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/terrain-material-guide.md)
- [资产管理](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/terrain-assets.md)
- [丰缘地表方案](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/hoenn-surface-plan.md)
- [#138 ORAS 地理](https://github.com/GarfieldZHU/Pokeco/issues/138) · [#141 瀑布](https://github.com/GarfieldZHU/Pokeco/issues/141) · [#142 水系](https://github.com/GarfieldZHU/Pokeco/issues/142)
