# Integrate Pokéco

[Home](https://github.com/GarfieldZHU/Pokeco/wiki) · English | [中文](#中文) · [Customization](https://github.com/GarfieldZHU/Pokeco/wiki/Customization)

## Embed the atlas

Paste this into an HTML-capable blog or CMS to get the map and its built-in controls.

```html
<iframe src="https://garfieldzhu.github.io/Pokeco/#map"
        title="Pokéco world atlas" loading="lazy"
        style="width:100%;height:640px;border:0"></iframe>
```

## Integrate with your app

| Host | Public entry points |
| --- | --- |
| Browser app | Fetch `api/v1/manifest.json`, import its ESM entry, then call `createAtlasClient()` and `mountAtlas()`. |
| Worker or server-side JavaScript | Use `createAtlasClient()` for `listViews()`, `getFeature()`, and `search()`. |
| WebAssembly host | Read the manifest’s `wasm` path, instantiate with an empty import set, and check `pokeco_abi_version() == 1` before calling projection or grid snapping. |

The manifest and its asset directory identify one release. Keep that pair together when self-hosting. The full guide covers cross-origin hosting, framework lifecycle, TypeScript declarations, and native Wasm commands.

[Full integration guide](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/integration.md) · [Hosted Web SDK example](https://garfieldzhu.github.io/Pokeco/atlas-example.html)

The [map API guide](https://github.com/GarfieldZHU/Pokeco/wiki/Map-API) lists the eight edition IDs, local scenes, and the capability checks for each deployment.

## 中文

博客和 CMS 可直接复制上方 iframe。Web 应用可通过 `api/v1/manifest.json` 发现发布版，加载 ESM 后用 `createAtlasClient()` 和 `mountAtlas()` 挂载地图。Worker 和服务器端 JavaScript 可以用同一客户端查询地点。原生 Wasm 宿主可用空导入集合加载几何模块，并先验证 ABI 版本。

[完整接入指南](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/integration.md)包含可运行示例、跨域与子路径部署、组件卸载和 Wasmtime 命令。

用[地图 API 指南](https://github.com/GarfieldZHU/Pokeco/wiki/Map-API#中文)查看各版本视图、场景 ID 和部署能力。
