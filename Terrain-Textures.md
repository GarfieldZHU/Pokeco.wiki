# Terrain textures and assets

English | [中文](#中文) · [Wiki home](Home)

## Regional rollout · 22 December 2026

- HGSS (Johto–Kanto) uses a continuous L1–L8 regional pyramid with sparse L16/L32 close-ups. Hoenn uses the registered `emerald` L1–L8 sheet, with ORAS as the geographic reference. The dedicated ORAS interior and routing inventory is future work.
- The [v16 release](https://github.com/GarfieldZHU/Pokeco/releases/tag/terrain-assets-v16) publishes three refreshed packages (HGSS base, HGSS close-up and Hoenn base) with 431 files. The complete manifest also retains three v15 pilot-scene packages, totalling 469 files. The deployed v16 atlas includes connected river and bridge approaches, waterfall material, Mt. Pyre and reef-guided Hoenn routes.
- [PR #150](https://github.com/GarfieldZHU/Pokeco/pull/150) merged and [CI / Pages](https://github.com/GarfieldZHU/Pokeco/actions/runs/51003656532) deployed `3d22249` on 22 December. The actual map passed HGSS and Hoenn L8 rendering, texture switches and vector fallback at 1366 and 390 CSS px with no loading errors. #138, #141 and #142 closed after acceptance. [Live release record](https://garfieldzhu.github.io/Pokeco/release.json)
- Stage 3 continues with Hoenn deployment and seabed material, then Sinnoh. Later generations follow the rollout in [#96](https://github.com/GarfieldZHU/Pokeco/issues/96).

## HGSS coastal audit · #140

| Area | v16 audit |
| --- | --- |
| Vermilion Bay, S.S. Aqua and Route 12 | Accepted on Pages. |
| Whirl Islands | Four separate islands still need to be carved out, including the mainland water gap and entrance/Surf alignment. |
| Routes 47–48 | Both waterfalls are visible; the cliff corridor north to the Safari Zone still crosses a water gap. |
| Coast and Route 25 | Refine geometric coastlines and shape the Sea Cottage headland. |
| Ruins of Alph and National Park | Add stone ground and improve the park woodland outline. |

A subsequent local candidate completed the remaining P1 and P2 terrain corrections: four separate rocky islands and an offshore Route 41 with a dry landing, the Route 47–48 cliff corridor, naturalized shores and cape, weathered ruins ground and wooded park lawn. HGSS base and sparse close-up archives were packed locally and verified. L1/L2/L4/L8 and maximum zoom on 1366/390 CSS px, existing L16/L32, seam checks and browser regression passed. The next permitted asset batch and matching source still need deployment and acceptance. Keep [#140](https://github.com/GarfieldZHU/Pokeco/issues/140) open until its acceptance criteria pass. [#39](https://github.com/GarfieldZHU/Pokeco/issues/39) tracks independent building exteriors.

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
- 12 月 22 日 [PR #150](https://github.com/GarfieldZHU/Pokeco/pull/150) 合并，[CI 与 Pages](https://github.com/GarfieldZHU/Pokeco/actions/runs/51003656532) 已部署 `3d22249`。1366 和 390 CSS px 实际 L8 绘制、显隐与矢量回退验收无加载错误，#138、#141、#142 已关闭。[实时发布清单](https://garfieldzhu.github.io/Pokeco/release.json)
- 阶段 3 继续完成丰缘部署验收及海底材质，然后推进神奥。后续按世代扩展，见 [#96](https://github.com/GarfieldZHU/Pokeco/issues/96)。

### HGSS 海岸地貌复核 · #140

| 地区 | v16 复核状态 |
| --- | --- |
| 枯叶湾、水流号、12 号道路 | 已通过线上验收。 |
| 漩涡列岛 | 仍需分离四座岛、与主岛的水道及洞口和冲浪路线。 |
| 47–48 号道路 | 已有双瀑，北侧通往狩猎地带的悬崖陆路仍需填补水面断口。 |
| 海岸与 25 号道路 | 自然化局部岸线，突出正辉小屋海角。 |
| 阿露福遗迹与自然公园 | 增加石质地表，优化公园林荫轮廓。 |

后续本地候选已实现剩余 P1、P2 地貌：四座独立岩岛和潮旋、41 号水路南绕及独立登陆步行段、47–48 号悬崖连接、岸线及华蓝海角、遗迹草石地表和公园林荫草坪。基础与既有稀疏近景包已本地打包校验，1366／390 CSS px 下 L1/L2/L4/L8、实际最大缩放和原有 L16/L32、接缝与浏览器回归通过。待下一次允许的资产发布及对应源码合入后进行 Pages 复验。完成验收前保持 [#140](https://github.com/GarfieldZHU/Pokeco/issues/140) 开放，建筑外景由 [#39](https://github.com/GarfieldZHU/Pokeco/issues/39) 独立追踪。

### 资产管理

瓦片存放于不可变 GitHub Release 归档。CI 按 `data/terrain/assets-manifest.json` 恢复及校验 SHA-256，再生成独立版本的 Pages 资产目录。地图支持纹理显隐和矢量回退，建筑和路线保持独立。上海时区每周限两次资产发布，周一至周四共享一个额度。维护者已批准 v16 提前使用周末额度，12 月 21 日当周的两次额度已耗尽。

- [地形纹理计划](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/terrain-texture-plan.md)
- [地形材质指南](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/terrain-material-guide.md)
- [资产管理](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/terrain-assets.md)
- [丰缘地表方案](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/hoenn-surface-plan.md)
- [#138 ORAS 地理](https://github.com/GarfieldZHU/Pokeco/issues/138) · [#141 瀑布](https://github.com/GarfieldZHU/Pokeco/issues/141) · [#142 水系](https://github.com/GarfieldZHU/Pokeco/issues/142)
