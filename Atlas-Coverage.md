# Atlas coverage and verification

English | [中文](#中文) · [Wiki home](Home)

## Live release

The GitHub Pages demo serves `8225643b2ab762c3e18a8877dd3aa2c30ac6d14c` with API 1.7 and PRs #48, #49 and #51. On a desktop and a 360 px touch viewport, all nine regions shared the same world-map town marker thresholds. The overview and close zoom hide the markers. [Demo](https://garfieldzhu.github.io/Pokeco/#map) · [Release record](https://garfieldzhu.github.io/Pokeco/release.json) · [CI and deployment](https://github.com/GarfieldZHU/Pokeco/actions/runs/47596871200)

[PR #48](https://github.com/GarfieldZHU/Pokeco/pull/48) contains the published distribution-map focus update.

[PR #49](https://github.com/GarfieldZHU/Pokeco/pull/49) adds 28 original scenes, including the six Platinum Underground entry sectors, version-specific Reverse Alola, and detached maps for Orre, Hisui, Kitakami, the Terarium and Legends: Z-A Lumiose. It also reports all 53 encounter-version IDs and raises mapped encounter locations to 439. Desktop and 360 px verification passed on the candidate. [PR CI](https://github.com/GarfieldZHU/Pokeco/actions/runs/47528771647)

[PR #51](https://github.com/GarfieldZHU/Pokeco/pull/51) publishes three map languages and SDK locale options. The current manifest advertises `map-locales.v1`. The nine world regions, 831 mapped features and 68 views have three-language names. [Map language API](Map-API#map-language) · [Encounter localization gaps](https://github.com/GarfieldZHU/Pokeco/issues/50)

## Coverage references

- [Region and edition matrix](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/region-coverage.md) lists mapped and indexed settings and their sources.
- [Layers and entrances](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/layered-atlas.md) describes the surface grid, registered depths, independent coordinates, and edition-specific entrances.
- [Encounters and Pokédex](Pokedex) explains snapshot coverage and the route from a Pokédex species to a location.
- [Current issue status](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/issue-roadmap.md) and the [open issues](https://github.com/GarfieldZHU/Pokeco/issues?q=is%3Aissue+is%3Aopen) track remaining regional, edition and localization coverage.

## 中文

[English](#atlas-coverage-and-verification) | 中文 · [Wiki 首页](Home#中文)

### 线上发布

线上 Demo 使用 PR #48、#49 和 #51 合并后的提交 `8225643b2ab762c3e18a8877dd3aa2c30ac6d14c`。在桌面和 360 px 触屏视口验证，九区城镇圆点共享同一组缩放阈值，总览和近景均隐藏。[Demo](https://garfieldzhu.github.io/Pokeco/#map) · [发布记录](https://garfieldzhu.github.io/Pokeco/release.json) · [CI 与部署](https://github.com/GarfieldZHU/Pokeco/actions/runs/47596871200)

[PR #48](https://github.com/GarfieldZHU/Pokeco/pull/48) 的分布图聚焦改动已发布。

[PR #49](https://github.com/GarfieldZHU/Pokeco/pull/49) 新增 28 张原创场景，包括白金六个地下入口区、分版本的反转世界，以及欧雷、洗翠、北上乡、生态巨蛋和《传说 Z-A》密阿雷独立地图。报告覆盖 53 个版本 ID，已定位的遭遇地点增至 439 处。候选已通过桌面与 360 px 浏览器验收。[PR CI](https://github.com/GarfieldZHU/Pokeco/actions/runs/47528771647)

[PR #51](https://github.com/GarfieldZHU/Pokeco/pull/51) 已发布三种地图语言和 SDK 语言配置，线上清单提供 `map-locales.v1`。九区、831 个已绘要素和 68 个视图都有三语名称。[地图语言 API](Map-API#地图语言) · [生态数据翻译进度](https://github.com/GarfieldZHU/Pokeco/issues/50)

### 覆盖资料

- [地区与版本矩阵](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/region-coverage.md)汇总已绘地点、资料条目和来源。
- [图层与入口](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/layered-atlas.md)说明地表网格、注册深层、独立坐标与各版入口。
- [遭遇与图鉴](Pokedex#中文)说明快照覆盖和物种地点跳转。
- [当前事项](https://github.com/GarfieldZHU/Pokeco/issues?q=is%3Aissue+is%3Aopen)记录地区、版本及翻译覆盖的剩余验收项。
