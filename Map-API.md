# Map API

[Home](https://github.com/GarfieldZHU/Pokeco/wiki) · English | [中文](#中文) · [Integration](https://github.com/GarfieldZHU/Pokeco/wiki/Integration)

Read `api/v1/manifest.json`, resolve its `assetBase` against the manifest URL, and import the ESM entry from that directory. Pass the same manifest to `createAtlasClient()`. Use the deployment's `capabilities` to see which interfaces are available. The documentation below includes API 1.4.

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

## 中文

从当前部署的 `api/v1/manifest.json` 读取 `assetBase`、ESM 入口和 `capabilities`。导入模块与创建客户端时使用同一份清单。上表列出八张版本地图及局部详图示例。用 `listViews({ regionId })` 确认部署实际发布的视图。

世界总览可连续缩放，独立地图与局部详图则使用各自的格坐标。帕底亚的具名通道属于 `connector`。用 `queryFeatures()` 查询地图坐标范围内的数据，用 `queryRenderedFeatures()` 查询画布 CSS 像素位置的可见要素。

API 1.4 的 `world-ocean.v1` 支持世界视图里的 `terrain:ocean`。海洋纹理开关独立于地区地形纹理。受控 iframe 可以用同名命令切换图层。启动数据合并读取，地点目录按需加载，Wasm 几何仍使用 ABI 1。

[API reference on the default branch](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/api.md) · [默认分支 API 参考](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/api.md)
