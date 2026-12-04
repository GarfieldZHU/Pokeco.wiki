# Customize the atlas

[Home](https://github.com/GarfieldZHU/Pokeco/wiki) · English | [中文](#中文) · [Integration](https://github.com/GarfieldZHU/Pokeco/wiki/Integration)

| Customize | Use |
| --- | --- |
| View, camera, and selection | `setView`, `fitBounds`, `focusFeature`, `setSelection` |
| Markers, lines, and zones | `setOverlay`, `updateOverlay`, `removeOverlay` |
| Host controls and panels | Subscribe to `selectionchange`, `featureactivate`, and `cameraidle` with `on()`. |
| Layers and spatial inspection | Check the deployment's capabilities, then use `setLayerVisibility`, `queryFeatures`, or `queryRenderedFeatures`. |
| An atlas hosted in an iframe | Use `attachAtlasFrame` and exact origins for both pages. |

## Add a point to Hoenn

Use the controller from the integration guide. Overlay coordinates belong to the chosen view.

```js
const view = { kind: 'region', sheetId: 'emerald' };
await map.setView(view);
map.setOverlay({
  id: 'trip',
  view,
  features: [{
    id: 'meeting-point',
    label: 'Meeting point',
    interactive: true,
    geometry: { type: 'Point', coordinates: [370.5, 350.5] },
    style: { color: '#d85040', markerSize: 8 },
  }],
});
```

[Full customization guide](https://github.com/GarfieldZHU/Pokeco/blob/1703d50e2263baca7fe0dbb6a7f73e8a5c6af42d/docs/customization.md) · [API reference](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/api.md)

## 中文

用 `setView()` 切换视图，`focusFeature()` 聚焦地点，`setOverlay()` 添加点、线和区域。覆盖层坐标使用目标视图的坐标系。通过事件将选择、激活与相机变化同步到宿主界面。图层、空间查询及 iframe 控制需要对应的发布能力。

[完整自定义指南](https://github.com/GarfieldZHU/Pokeco/blob/1703d50e2263baca7fe0dbb6a7f73e8a5c6af42d/zh_CN/docs/customization.md)包含样式取值、坐标转换、覆盖层更新、空间查询和可控 iframe 示例。
