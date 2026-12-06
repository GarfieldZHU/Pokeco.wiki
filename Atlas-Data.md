# Atlas data and analysis

[Home](Home) · English | [中文](#中文) · [Map API](Map-API)

The [API 1.10 candidate](https://github.com/GarfieldZHU/Pokeco/pull/57) publishes `atlas-data.v1`. Check the deployment manifest before enabling that capability. The [live Demo](https://garfieldzhu.github.io/Pokeco/#map) follows the default-branch publication workflow.

The source files live under `data/world/`. The edition audit names the source, version, coverage status and limitations for each checked claim. Runtime geometry uses schematic placement, cell coordinates and derived transforms. Exact game coordinates require their own evidence. The published data index connects feature, view, placement, transfer, geometry, source, coverage and routing tables without adding requests to the Demo.

Run a local build, then `pnpm run data:analyze validate` to check joins, `pnpm run data:analyze coverage` to summarize coverage, or `pnpm run data:analyze --sql-file query.sql` to query the data with DuckDB. The [full handbook](https://github.com/GarfieldZHU/Pokeco/blob/codex/atlas-coverage-data-workbench/docs/map-data.md) documents each table, coordinates, customization, and Parquet export.

Regional source review, remaining physical layers and rotating portals are tracked in [#5](https://github.com/GarfieldZHU/Pokeco/issues/5), [#7](https://github.com/GarfieldZHU/Pokeco/issues/7) and [#43](https://github.com/GarfieldZHU/Pokeco/issues/43). The optional planar editor and version comparison reports are tracked in [#55](https://github.com/GarfieldZHU/Pokeco/issues/55) and [#56](https://github.com/GarfieldZHU/Pokeco/issues/56).

## 中文

[English](#atlas-data-and-analysis) | 中文 · [地图 API](Map-API#中文)

[API 1.10 候选](https://github.com/GarfieldZHU/Pokeco/pull/57) 增加 `atlas-data.v1`。使用前先查询部署清单中的能力标识。[公开 Demo](https://garfieldzhu.github.io/Pokeco/#map) 随默认分支发布。

源数据统一归置于 `data/world/`。版本审核记录每项事实的来源、覆盖状态和精度限制；项目绘制的示意坐标和构建计算的投影在手册中单独说明。版本化索引包含地点、视图、落点、转场、几何、来源、覆盖和路网。分析表按需读取。

本机构建后运行 `pnpm run data:analyze validate` 校验关联，`pnpm run data:analyze coverage` 汇总覆盖，或用 `pnpm run data:analyze --sql-file query.sql` 执行离线 DuckDB SQL。[完整手册](https://github.com/GarfieldZHU/Pokeco/blob/codex/atlas-coverage-data-workbench/zh_CN/docs/map-data.md)包含字段、坐标、自定义和 Parquet 导出说明。

地区与版本、物理深层、异空间入口剩余工作见 [#5](https://github.com/GarfieldZHU/Pokeco/issues/5)、[#7](https://github.com/GarfieldZHU/Pokeco/issues/7) 和 [#43](https://github.com/GarfieldZHU/Pokeco/issues/43)。平面编辑器和发布数据对比见 [#55](https://github.com/GarfieldZHU/Pokeco/issues/55)、[#56](https://github.com/GarfieldZHU/Pokeco/issues/56)。
