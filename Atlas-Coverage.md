# Atlas coverage and verification

English | [中文](#中文) · [Wiki home](Home)

## Live release

The GitHub Pages demo serves commit `b8246b0a973a6a7ecfd101dbe930a030b9e07faa` from merged PR #47. Desktop and 360 px touch-mode checks covered zoom and legends in all nine surface regions, the Hoenn layer switch, and the Pokédex profile, distribution and moves flow. [Demo](https://garfieldzhu.github.io/Pokeco/) · [Release record](https://garfieldzhu.github.io/Pokeco/release.json) · [CI and deployment](https://github.com/GarfieldZHU/Pokeco/actions/runs/47526783955)

[PR #48](https://github.com/GarfieldZHU/Pokeco/pull/48) contains the distribution-map focus update. Its [CI run](https://github.com/GarfieldZHU/Pokeco/actions/runs/47527480086) passed. Changes reach the public demo after a successful default-branch deployment.

[PR #49](https://github.com/GarfieldZHU/Pokeco/pull/49) adds 28 original scenes, including the six Platinum Underground entry sectors, version-specific Reverse Alola, and detached maps for Orre, Hisui, Kitakami, the Terarium and Legends: Z-A Lumiose. It also reports all 53 encounter-version IDs and raises mapped encounter locations to 439. Desktop and 360 px verification passed on the candidate. [PR CI](https://github.com/GarfieldZHU/Pokeco/actions/runs/47528771647)

## Coverage references

- [Region and edition matrix](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/region-coverage.md) lists mapped and indexed settings and their sources.
- [Layers and entrances](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/layered-atlas.md) describes the surface grid, registered depths, independent coordinates, and edition-specific entrances.
- [Encounters and Pokédex](Pokedex) explains snapshot coverage and the route from a Pokédex species to a location.
- [Open issues](https://github.com/GarfieldZHU/Pokeco/issues?q=is%3Aissue+is%3Aopen) carry the acceptance criteria and remaining work.

## 中文

[English](#atlas-coverage-and-verification) | 中文 · [Wiki 首页](Home#中文)

### 线上发布

线上 Demo 使用 PR #47 合并后的提交 `b8246b0a973a6a7ecfd101dbe930a030b9e07faa`。已在桌面和 360 px 触屏模式检查九区缩放与图例、丰缘图层切换，以及图鉴资料、分布与招式流程。[Demo](https://garfieldzhu.github.io/Pokeco/) · [发布记录](https://garfieldzhu.github.io/Pokeco/release.json) · [CI 与部署](https://github.com/GarfieldZHU/Pokeco/actions/runs/47526783955)

[PR #48](https://github.com/GarfieldZHU/Pokeco/pull/48) 的分布图聚焦改动已通过 [CI](https://github.com/GarfieldZHU/Pokeco/actions/runs/47527480086)。公开 Demo 在默认分支部署成功后更新。

[PR #49](https://github.com/GarfieldZHU/Pokeco/pull/49) 新增 28 张原创场景，包括白金六个地下入口区、分版本的反转世界，以及欧雷、洗翠、北上乡、生态巨蛋和《传说 Z-A》密阿雷独立地图。报告覆盖 53 个版本 ID，已定位的遭遇地点增至 439 处。候选已通过桌面与 360 px 浏览器验收。[PR CI](https://github.com/GarfieldZHU/Pokeco/actions/runs/47528771647)

### 覆盖资料

- [地区与版本矩阵](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/region-coverage.md)汇总已绘地点、资料条目和来源。
- [图层与入口](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/layered-atlas.md)说明地表网格、注册深层、独立坐标与各版入口。
- [遭遇与图鉴](Pokedex#中文)说明快照覆盖和物种地点跳转。
- [开放事项](https://github.com/GarfieldZHU/Pokeco/issues?q=is%3Aissue+is%3Aopen)记录验收标准和剩余工作。
