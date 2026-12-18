# Vector Map Editor

[Home](https://github.com/GarfieldZHU/Pokeco/wiki) · English | [中文](#中文) · [Atlas data and analysis](Atlas-Data) · [Customization](https://github.com/GarfieldZHU/Pokeco/wiki/Customization)

Pokéco ships with a browser-based **Vector Map Editor** powered by the dedicated **`pokeco_editor.wasm`** Rust engine (`rust/core` + `rust/editor`). It edits non-texture vector layers—places, orthogonal routes, buildings, and extensible custom building types—across all eight core regional sheets while keeping `data/world/` read-only.

## Quick Commands

| Task | Command | Description |
| --- | --- | --- |
| **Edit** | `pnpm run editor` | Builds `dist/` if missing, compiles incremental `pokeco_editor.wasm`, launches <http://127.0.0.1:4182/> |
| **Preview with overrides** | `pnpm run editor:preview` | Runs `build-web.ts --overrides` and starts the local preview server at <http://127.0.0.1:4173/> |
| **Validate overrides** | `pnpm run editor:check` | Validates all `data/overrides/*.override.json` files through Rust `pokeco_editor.wasm` |
| **List / export JSON** | `pnpm run editor:export` / `pnpm run editor:export -- hgss ./hgss.override.json` | Lists saved overrides, or validates and exports a normalized standalone JSON file |
| **Maintainer merge preview** | `pnpm run editor:merge -- hgss` | Dry-run preview via native Rust `apply-override` CLI (no disk writes) |
| **Promote to `data/world/`** | `pnpm run editor:merge -- hgss --write` | Merges verified place and building overrides into canonical `data/world/` files |

## Key Features

- **Non-destructive overrides (`MapOverrideV1`)**: Edits save to `data/overrides/<sheetId>.override.json` (gitignored by default). Plain `pnpm run build` ignores local overrides so local and CI builds match; CI fails fast if any stray `*.override.json` exists.
- **Red-Alert-style footprint collision check**: Real-time green/red per-cell preview against sheet bounds, existing building AABBs, and topmost terrain polygons (water, mountains, cliffs blocked by default). Toggleable ON/OFF in the top bar.
- **Extensible building types**: Register new custom building categories (`+ 新类型`) with localized names, default footprint size, roof color, and optional `allowedTerrains`.
- **Orthogonal route grid rules**: Diagonal clicks automatically insert an orthogonal corner and the Rust engine validates all route waypoints against `pokeco-world` cell-grid rules.
- **Strict Wasm isolation**: `pokeco_editor.wasm` is only loaded by the editor; the online world map keeps its zero-dependency `world.wasm` (29 KB).

[Full English User Guide](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/vector-editor-guide.md) · [Architecture & Data Design](https://github.com/GarfieldZHU/Pokeco/blob/master/docs/vector-editor-design.md)

---

## 中文

[首页](https://github.com/GarfieldZHU/Pokeco/wiki#中文) · [English](#vector-map-editor) | 中文

Pokéco 内置基于独立 Rust WebAssembly 引擎（`pokeco_editor.wasm`，`rust/core` + `rust/editor`）的浏览器可视化**矢量地图增量编辑器**，面向全部 8 张核心地区矢量底图编辑地点、正交线路、建筑与自定义建筑类型，并保证 `data/world/` 原始数据始终只读。

### 常用快捷命令

| 场景 | 命令 | 说明 |
| --- | --- | --- |
| **启动编辑** | `pnpm run editor` | 缺少 `dist/` 时自动构建，增量编译 `pokeco_editor.wasm`，打开 <http://127.0.0.1:4182/> |
| **带覆盖预览 Demo** | `pnpm run editor:preview` | 执行 `build-web.ts --overrides` 并启动本地预览 <http://127.0.0.1:4173/> |
| **离线校验覆盖文件** | `pnpm run editor:check` | 使用 Rust `pokeco_editor.wasm` 校验全部 `data/overrides/*.override.json` |
| **查看 / 导出 JSON** | `pnpm run editor:export` / `pnpm run editor:export -- hgss ./hgss.override.json` | 列出已保存覆盖，或校验并导出独立规范化 JSON |
| **作者合入预览** | `pnpm run editor:merge -- hgss` | 调用原生 Rust `apply-override` CLI 做 dry-run 预览（不写盘） |
| **正式合入源码** | `pnpm run editor:merge -- hgss --write` | 将已验证的地点与建筑改动写回 `data/world/` |

### 核心特性

- **非破坏式增量覆盖（`MapOverrideV1`）**：改动仅写入 `data/overrides/<sheetId>.override.json`（默认 gitignore）；常规 `pnpm run build` 不套用本地覆盖，CI 检测到残留覆盖文件会立即报错。
- **红警式逐格碰撞检测**：悬停摆放或拖拽建筑时实时展示绿/红逐格预览（校验越界、已有建筑重叠与水域/山脉等不可建地形），顶栏支持一键开关。
- **可持续扩展建筑类型**：支持在右侧随时新增自定义建筑类型（中英文名、默认宽高、屋顶色及可选 `allowedTerrains` 白名单）。
- **正交网格线路校验**：对角点击自动补全正交拐点，Rust 引擎统一校验整数正交网格；线路覆盖作用于渲染层（`regions/<id>.json`），作者合入时输出人工复核提示。
- **Wasm 严格隔离**：`pokeco_editor.wasm` 仅在编辑器中加载，不影响线上零依赖 `world.wasm`（29 KB）。

[完整中文使用手册](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/vector-editor-guide.md) · [架构与数据设计](https://github.com/GarfieldZHU/Pokeco/blob/master/zh_CN/docs/vector-editor-design.md)
