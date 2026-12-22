# Atlas coverage and verification

English | [中文](#中文) · [Wiki home](Home)

## Live release

The Pages release record checked on 22 December 2026 points to `3d222492e02c09b0223a71b55d610c788b2ce25a`. [Current release record](https://garfieldzhu.github.io/Pokeco/release.json)

The earlier release `56a680aa0c686920fe5e400d707bbb36e7651bc8` served API 1.10. The Chromium release audit covered all 83 views, 189 directed transfers, 17 continuous details and three town exteriors. It exercised navigation, encounter filters and keyboard access at 1,366, 360 and 320 CSS px. The seam audit is recorded in #67. Fixed geometry, schematic coverage and catalogue-only evidence remain visible separately in the release data. [Demo](https://garfieldzhu.github.io/Pokeco/#map) · [Release record](https://garfieldzhu.github.io/Pokeco/release.json) · [CI and Pages](https://github.com/GarfieldZHU/Pokeco/actions/runs/47838180914) · [Seam audit](https://github.com/GarfieldZHU/Pokeco/issues/67)

[PR #48](https://github.com/GarfieldZHU/Pokeco/pull/48) contains the published distribution-map focus update.

[PR #49](https://github.com/GarfieldZHU/Pokeco/pull/49) adds 28 original scenes, including the six Platinum Underground entry sectors, version-specific Reverse Alola, and detached maps for Orre, Hisui, Kitakami, the Terarium and Legends: Z-A Lumiose. It also reports all 53 encounter-version IDs and raises mapped encounter locations to 439. Desktop and 360 px verification passed on the candidate. [PR CI](https://github.com/GarfieldZHU/Pokeco/actions/runs/47528771647)

[PR #51](https://github.com/GarfieldZHU/Pokeco/pull/51) publishes three map languages and SDK locale options. The current manifest advertises `map-locales.v1`. The world atlas uses Chinese, English and Japanese across its nine regions. [Map language API](Map-API#map-language) · [Encounter localization gaps](https://github.com/GarfieldZHU/Pokeco/issues/50)

Layer milestone #7 and named otherworld milestone #43 passed release verification. Follow-up scope is tracked in [#62](https://github.com/GarfieldZHU/Pokeco/issues/62) and [#59](https://github.com/GarfieldZHU/Pokeco/issues/59).

## Terrain texture rollout · 22 December 2026

[Terrain texture and asset rollout](Terrain-Textures) records the v16 archive, HGSS and Hoenn regional coverage, the accepted #138/#141/#142 issues, and the open #140 locally accumulated refinement awaiting deployment.

## Coverage references

- [Region and edition matrix](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/region-coverage.md) lists mapped and indexed settings and their sources.
- [Layers and entrances](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/layered-atlas.md) describes the surface grid, registered depths, independent coordinates, and edition-specific entrances.
- [Encounters and Pokédex](Pokedex) explains snapshot coverage and the route from a Pokédex species to a location.
- [Current issue status](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/issue-roadmap.md) and the [open issues](https://github.com/GarfieldZHU/Pokeco/issues?q=is%3Aissue+is%3Aopen) track remaining regional, edition and localization coverage.

## 中文

[English](#atlas-coverage-and-verification) | 中文 · [Wiki 首页](Home#中文)

### 线上发布

2026 年 12 月 22 日检查 Pages 线上发布清单，提交为 `3d222492e02c09b0223a71b55d610c788b2ce25a`。[当前发布清单](https://garfieldzhu.github.io/Pokeco/release.json)

此前 `56a680aa0c686920fe5e400d707bbb36e7651bc8` 版本发布了 API 1.10。Chromium 发布检查覆盖 83 个视图、189 条有向转接、17 个连续详图和三处城镇外景，并在 1366、360 和 320 CSS 像素宽度下验证导航、遭遇筛选和键盘操作。边界检查记录见 #67。发布数据标明固定几何、示意覆盖和仅有目录证据的项目。[Demo](https://garfieldzhu.github.io/Pokeco/#map) · [发布清单](https://garfieldzhu.github.io/Pokeco/release.json) · [CI 与 Pages](https://github.com/GarfieldZHU/Pokeco/actions/runs/47838180914) · [边界检查](https://github.com/GarfieldZHU/Pokeco/issues/67)

[PR #48](https://github.com/GarfieldZHU/Pokeco/pull/48) 的分布图聚焦改动已发布。

[PR #49](https://github.com/GarfieldZHU/Pokeco/pull/49) 新增 28 张原创场景，包括白金六个地下入口区、分版本的反转世界，以及欧雷、洗翠、北上乡、生态巨蛋和《传说 Z-A》密阿雷独立地图。报告覆盖 53 个版本 ID，已定位的遭遇地点增至 439 处。候选已通过桌面与 360 px 浏览器验收。[PR CI](https://github.com/GarfieldZHU/Pokeco/actions/runs/47528771647)

[PR #51](https://github.com/GarfieldZHU/Pokeco/pull/51) 已发布三种地图语言和 SDK 语言配置，线上清单提供 `map-locales.v1`。九个地区的世界地图支持简体中文、英语和日语。[地图语言 API](Map-API#地图语言) · [生态数据翻译进度](https://github.com/GarfieldZHU/Pokeco/issues/50)

基础分层 #7 和具名异空间 #43 已通过发布核验。剩余深层场景和动态传送分别见 [#62](https://github.com/GarfieldZHU/Pokeco/issues/62)、[#59](https://github.com/GarfieldZHU/Pokeco/issues/59)。

### 地形纹理升级 · 2026 年 12 月 22 日

[地形纹理与资产升级](Terrain-Textures#中文)记录 v16 资产、城都—关都及丰缘覆盖、#138/#141/#142 已关闭事项及 #140 本地累计候选待部署验收。

### 覆盖资料

- [地区与版本矩阵](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/region-coverage.md)汇总已绘地点、资料条目和来源。
- [图层与入口](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/layered-atlas.md)说明地表网格、注册深层、独立坐标与各版入口。
- [遭遇与图鉴](Pokedex#中文)说明快照覆盖和物种地点跳转。
- [当前事项](https://github.com/GarfieldZHU/Pokeco/issues?q=is%3Aissue+is%3Aopen)记录地区、版本及翻译覆盖的剩余验收项。
