# Map API

[Home](https://github.com/GarfieldZHU/Pokeco/wiki) · English | [中文](#中文) · [Integration](https://github.com/GarfieldZHU/Pokeco/wiki/Integration)

Read `api/v1/manifest.json`, resolve its `assetBase` against the manifest URL, and import the ESM entry from that directory. Pass the same manifest to `createAtlasClient()`. Use the deployment's `capabilities` to see which interfaces are available. The live demo exposes the registered layer and route-planning capabilities.

For a release advertising `atlas-data.v1`, resolve its `data` index within the same asset base. See [Atlas data and analysis](Atlas-Data) for schema and offline SQL.

## Discover and open a view

```js
const paldea = await client.listViews({ regionId: 'paldea' });
const sheet = paldea.find(({ view }) => view.kind === 'region' && view.sheetId === 'scarlet-violet');
if (sheet) {
  await map.setView(sheet.view);
  const ref = { namespace: 'pokeco', id: 'paldea/poco-mesagoza-corridor' };
  const feature = await client.getFeature(ref);
  if (feature?.placements.some(({ view }) => view.kind === 'region' && view.sheetId === 'scarlet-violet')) {
    map.focusFeature(ref);
  }
}
```

When all eight sheets are available, the continuous world map spans nine core regions. The world view stays active while you zoom. Standalone maps and local scenes have their own cell coordinates.

| Region / 地区 | Standalone `sheetId` | Example local `sceneId` |
| --- | --- | --- |
| Johto–Kanto 城都—关都 | `hgss` | `johto-kanto-border` |
| Hoenn 丰缘 | `emerald` | `hoenn-route-126-seabed` |
| Sinnoh 神奥 | `platinum` | `platinum-lake-verity` |
| Unova 合众 | `black-white` | `bw-pinwheel-skyarrow` |
| Kalos 卡洛斯 | `x-y` | `xy-coumarine-azure-bay` |
| Alola 阿罗拉 | `sun-moon` | `sm-hauoli-iki` |
| Galar 伽勒尔 | `sword-shield` | `swsh-south-wild-area` |
| Paldea 帕底亚 | `scarlet-violet` | `sv-poco-mesagoza` |

For search, pass the active `view` to `client.search()` so each result has a placement in that view. Paldea’s named paths are of kind `connector`. Use `client.queryFeatures()` with view coordinates for data queries, or `map.queryRenderedFeatures()` with container-relative CSS pixels for visible hits. Obtain transport modes from `client.getView(view).layers`.

## World ocean textures

```js
if (manifest.capabilities.includes('world-ocean.v1')) {
  await map.setView({ kind: 'world' });
  map.setLayerVisibility('terrain:ocean', false);
}
```

The layer changes decorative depths and swell marks independently of the land and regional textures. A controlled iframe can use `frame.request('setLayerVisibility', 'terrain:ocean', false)` in the world view. The renderer bootstrap capability groups startup data and leaves catalog queries available independently. Geometry remains on Wasm ABI 1.

## Registered and independent layers

Use `getView({ kind: 'world' }).transfers` and `map.followTransfer(id)` to enter published layers. When `coordinates.kind === 'world'`, features, the camera, spatial queries and overlays use the shared grid. A scene without registered coordinates uses its own cells. `goBack()` restores the preceding view and camera.

The `directed-layer-transfers.v1` capability in [PR #49](https://github.com/GarfieldZHU/Pokeco/pull/49) omits `reverseId` for one-way story transfers. Read the current view’s transfers to locate an onward exit. [API guide](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/api.md) · [Atlas coverage](Atlas-Coverage)

## Map language

The public API 1.7 release advertises `map-locales.v1`. It accepts `locale: 'zh'`, `'en'`, or `'ja'` at `mountAtlas()` and support `setLocale()`, `getLocale()`, and `localechange`. The SDK and controlled iframe preserve the current view and camera during a switch. Set a global default, a `viewLocales` entry such as `scene/hoenn-route-124-seabed`, and a `layerLocales` entry such as `route:surf`. Layer options take precedence. [API reference and examples](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/api.md#map-language)

## Town buildings & regional terrain textures

- **`building-controls.v1` & `town-buildings.v1`**: Hosts and controlled iframes can focus surveyed towns (`focusTownExterior()`), toggle building categories (`listBuildingCategories()`, `setBuildingCategoryVisibility()`, including `cave-entrance`), list footprints (`listBuildings(sheetId)`), apply instance-scoped runtime edits (`updateBuildings()`), and listen for `buildingchange`. [Building controls guide](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/building-controls.md)
- **Baked regional terrain pyramids**: Both `hgss` (Johto–Kanto, L1–L8 + close-up) and `emerald` (Hoenn, L1–L8) publish baked WebP terrain textures controllable via the `terrain:textures` layer.

## 中文

部署清单声明 `atlas-data.v1` 时，可以在同一发布根路径加载 `data` 索引。字段、坐标和离线 SQL 见[地图数据与分析](Atlas-Data#中文)。

从当前部署的 `api/v1/manifest.json` 读取 `assetBase`、ESM 入口和 `capabilities`。导入模块与创建客户端时使用同一份清单。上表列出八张版本地图及局部详图示例。用 `listViews({ regionId })` 确认部署实际发布的视图。

世界总览可连续缩放，独立地图与局部详图则使用各自的格坐标。帕底亚的具名通道属于 `connector`。用 `queryFeatures()` 查询地图坐标范围内的数据，用 `queryRenderedFeatures()` 查询画布 CSS 像素位置的可见要素。

API 1.4 的 `world-ocean.v1` 支持世界视图里的 `terrain:ocean`。海洋纹理开关独立于地区地形纹理。受控 iframe 可以用同名命令切换图层。启动数据合并读取，地点目录按需加载，Wasm 几何仍使用 ABI 1。

[API reference on the default branch](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/api.md) · [默认分支 API 参考](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/api.md)


### 注册图层与独立坐标

通过 `getView({ kind: 'world' }).transfers` 发现入口，用 `map.followTransfer(id)` 进入。注册图层的相机、要素、空间查询和覆盖层使用共用世界坐标，独立场景用自己的格坐标。`goBack()` 恢复上一视图与相机。

[PR #49](https://github.com/GarfieldZHU/Pokeco/pull/49) 的 `directed-layer-transfers.v1` 支持省略单向剧情转接的 `reverseId`。后续出口应从当前视图的转接列表读取。[API 指南](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/api.md) · [地图覆盖](Atlas-Coverage#中文)

### 地图语言

已发布的 API 1.7 提供 `map-locales.v1`，支持 `mountAtlas()` 的 `locale: 'zh'`、`'en'`、`'ja'`，也可通过 SDK 或受控 iframe 调用 `setLocale()`、`getLocale()` 或监听 `localechange`。切换时保留视图与相机。`viewLocales` 可指定 `scene/hoenn-route-124-seabed` 等视图，`layerLocales` 可指定 `route:surf` 等图层。图层语言优先。[API 参考与示例](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/api.md#地图语言)
