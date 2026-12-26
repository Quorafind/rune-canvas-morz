<p align="center">
  <img src="icon.svg" alt="Rune Canvas Logo" width="96" />
</p>

<h1 align="center">Rune Canvas for Morz（无限画布与脑图插件）</h1>

<p align="center">
  <strong>简体中文</strong> | <a href="#rune-canvas-for-morz-english">English</a> · <a href="README.zh-CN.md">完整项目中文手册 (README.zh-CN.md)</a>
</p>

**[Rune Canvas](https://github.com/Quorafind/rune-canvas)** 官方 **Morz Native SDK v1.30** 发行仓库 —— 由 **Rust 2024 + WASM** 驱动的高性能无限画布与脑图插件（支持 Morz >= 0.3.21）。

> **主源码仓库与问题反馈**：[Quorafind/rune-canvas](https://github.com/Quorafind/rune-canvas)  
> **Morz 社区插件市场**：已通过 `morz-plugin` topic 自动接入社区索引（`cumany/morz-registry`）。

---

## 核心功能（v0.8.3）

- **20,000 张卡片规模 60 FPS 引擎与轻量 GPU Canvas 2D 表面（`canvas2d-gpu`）**：内置零体积膨胀的 `< 4 KB` 硬件加速 Canvas 2D 表面渲染器（插件包体保持 ~1.49 MiB），在 Morz 中激活全套远景 0-DOM 微缩合批 LOD、万级超远景微边简化与 `1024` 网格连线空间索引，2 万张卡片冷打开与全景漫游流畅满帧；左侧图层面板（`Alt+L`）升级为 `32 px` 固定行高虚拟滚动与树缓存（2 万节点 ~70 ms 秒开、DOM 减少 99.9%），并修复分帧续挂误触发全量重绘与视口增量挂载 O(视口) 空间裁剪。
- **右下角常驻小地图与 Zoom In 极致性能**：右下角缩放栏最左侧新增小地图（Minimap）开关按钮，默认常驻开启、单击即收起/展开，支持点击定位、拖拽漫游、滚轮缩放及选区工具栏自动避让；同步升级 Zoom In 渲染与交互性能（消除缩放模糊、高响应弹簧收敛、PDF 一步锁定目标高清档位、连线 SVG 节点池化复用与 `512` 均匀网格空间索引）。
- **默认 2 秒空闲自动保存、多选手套光标与卡片角标让位**：默认开启停止编辑 2 秒后自动保存（2–120 秒可调，仍可切换手动或离开时保存）；未选中或多选卡片（含悬浮编辑器）统一显示拖拽手套光标（`grab` / `grabbing` / `Alt` 复制 `copy`），仅单选唯一可编辑卡片时显示文本光标；各类卡片右上角操作按钮与折叠箭头统一让位不遮挡。
- **5 款可切换背景纹理与柔和化网格**：提供 **柔和点阵 (`dots`)、方格细线 (`lines`)、双级工程方格 (`blueprint`)、十字准星 (`cross`)、横线信纸 (`ruled`)** 5 款严格对齐网格原点的背景纹理，支持在画布右上角快捷设置与 Morz 全局设置中实时切换，并同步导出至区域 PNG 截图。
- **8 套内置配色主题与画布专属持久化**：内置默认跟随、羊皮暖纸、柔雾莫兰迪、北欧霜雪、工程蓝图、抹茶森语、樱花绯雪、极简墨白共 8 套亮暗双态和谐主题，支持全局与单画布持久化（`runeTheme`），不改写 JSON Canvas 源文件 1–6 号预设色值。
- **JSON Canvas 与 Excalidraw 双向互通**：原生读写 `.canvas`（JSON Canvas 1.0）、`.excalidraw` 与 `.excalidraw.md`（含 `json` 与 LZ-String `compressed-json` 围栏），无损保留元数据、文本索引与扩展属性。
- **全功能 5 向脑图模式（`Alt+M`）**：支持向右 / 向左 / 双向 / 向下 / 向上 5 种紧凑布局、子树折叠徽标（`−` / `+N`）、主分支颜色自动继承、按 Markdown 多级标题一键拆分脑图、导出 Markdown 大纲及全键盘导航。
- **Morz 原生 AI 助手（`ctx.ai`）集成**：选中卡片或脑图节点即可在悬浮工具栏或右键菜单调用 Morz 内置 AI 进行脑图扩写、多卡总结、翻译与 Mermaid 图表生成，配备顶部实时进度横幅与一键取消。
- **图层面板、元素隐藏与群组折叠持久化**：左侧图层面板（`Alt+L`）支持嵌套群组与手绘树形浏览、搜索筛选、单元素隐藏（`runeHidden` / `hidden`）与群组折叠为 40px 标题条（`runeGroupFolded`）并渲染跨组波浪虚线代理连线。
- **优化布局与 22 种排列方式（`Ctrl+Shift+L`）**：内置对齐、等距分布、同尺寸、横排、竖排、网格、瀑布流、环形、向右/向下流程与**优化布局**（依托 Rust/WASM `smart_drop` 避障路由推开重叠并绕卡重路由既有连线）。
- **无边框画笔编组、灵活连线与 Canvas Style Menu 兼容**：纯手绘笔迹 `Ctrl+G` 共享 `groupId` 逻辑编组不生成多余边框；双击连线原地编辑标签、双击图形原地居中多行输入；支持曲线 / 直线 / 折线 / 波浪线与实线 / 虚线 / 点线持久化，并兼容 `Canvas Style Menu` JSON 样式配置。
- **高频交互、滚轮手感调校与统一修饰键体系**：默认上下滚轮平移画布（`Ctrl/Cmd+滚轮` 平稳缩放、`Shift+滚轮` 左右滚动，支持 `wheelSpeed` 40%–250% 滚轮灵敏度微调、长卡片滚动边界锁定、短卡片透传与滚轮会话意图锁定）；支持 8 方向自由缩放或仅右下角缩放（`resizeMode`）、分区二级悬浮选中工具栏、已选卡片单击目标行直接进入编辑与滚动位置保留、`Ctrl+拖空白` 高清 Retina 区域 PNG 截图与建卡菜单、`Shift+拖动` 正交锁轴、`Alt+拖动` 原地复制、`Ctrl+拖动` 靠近自动连线、`Ctrl+Shift+拖动` 断开既有连线、框选中按 `Alt` 临时反转包含/相交，以及编辑态 `Enter` 键自定义。
- **跨子画布双向拖拽、带草稿返回与深度缩放**：最多支持 5 层嵌套 `.canvas` 子画布缩放浏览（`100%×100%` 原生清晰预览、滚轮放大靠近进入阈值时防误触并显示「继续放大进入 ↗」预告），支持携带未保存草稿退回父画布及全链路级联保存，并支持 `Ctrl/Cmd+Alt+拖动` 跨子画布直接移出/移入卡片与笔迹（叠加 `Shift` 复制）及跨画布原子撤销。
- **深度复用 Morz 宿主能力**：原生调用 Morz `ctx.render.math()`、`ctx.render.diagram()`、`ctx.render.pdf()`、按需内联 Markdown 编辑器与 v1.30 统一拖放（`ctx.ui.dropTarget` + `ctx.ui.startDrag`，支持把画布卡片直接拖回编辑器或文件树）；零外部网络请求，内置空闲自动保存、版本历史快照与移动端多指触控。

## 常用快捷键

| 功能 | 快捷键 / 手势 |
| --- | --- |
| 平移 / 缩放 / 适配 | 上下滚轮纵移、`Shift+滚轮` 横移、`Ctrl+滚轮`/捏合缩放、`空格+拖动`/右键/中键拖动、`F` 适配视口、`0` 重置 100% |
| 文本 / 分组 / 链接 | 双击空白或 `T` 文本、`G` 分组、`Ctrl+K` 链接、已选卡片单击正文直接编辑 |
| 画笔 / 橡皮 / 图形 | `P` 钢笔、`B` 铅笔、`M` 荧光笔、`E` 橡皮（`Shift` 整笔擦除）、`C` 调色板、`R/O/D/A/L` 图形 |
| 图层 / 搜索 / 排列 / 编组 | `Alt+L` 图层、`Alt+B` 反链、`Ctrl+F` 搜索、`Ctrl+Shift+L` 排列与优化布局、`Ctrl+G` / `Ctrl+Shift+G` 编组/解组 |
| 拖拽与框选修饰键 | `Shift+拖` 正交/等比、`Alt+拖` 复制、`Ctrl+拖` 自动连线、`Ctrl+Shift+拖` 断线、`Ctrl+Alt+拖` 跨子画布/禁吸附、`Ctrl+拖空白` 截图与建卡 |
| 脑图模式 | `Alt+M` 切换脑图、`Tab` 子节点、`Enter` 兄弟节点、`Alt+方向键` 导航、`Ctrl+/` 折叠子树 |
| 保存 / 撤销 / 帮助 | `Ctrl+S` 保存、`Ctrl+Shift+S` 另存为、`Ctrl+Z` / `Ctrl+Shift+Z` 撤销/重做、`?` 快捷键总览 |

*（macOS 请将 `Ctrl` 替换为 `Cmd`。）*

## 权限说明

| 权限 | 用途 |
| --- | --- |
| `vault:read` | 读取 `.canvas`、`.excalidraw`、`.excalidraw.md`、关联笔记与附件 |
| `vault:write` | 保存画布文件、关联笔记改动与导入的媒体附件 |
| `workspace` | 注册命令、侧栏入口、文件树菜单与视图焦点跟踪 |
| `editor:direct` | 编辑卡片时按需挂载 Morz 原生 CodeMirror Markdown 编辑器 |
| `views` | 注册 Rune Canvas 自定义文档视图与 `![[...]]` 笔记内嵌预览 |
| `settings` | 持久化插件全局默认设置与单画布快捷设置 |
| `ai` | 调用 Morz 原生 AI 能力进行脑图扩写、总结、翻译与 Mermaid 制图 |

## 安装方式

1. **Morz 社区插件市场（推荐）**：在 Morz「设置 → 社区插件」中搜索 **Rune Canvas** 直接安装更新。
2. **手动安装**：从 [Releases](https://github.com/Quorafind/rune-canvas-morz/releases) 下载 `manifest.json`、`main.js`、`styles.css`、`icon.svg` 放入同一文件夹，在 Morz「设置 → 第三方插件 → 从本地文件夹安装」选择该目录启用。

---

# Rune Canvas for Morz (English)

Official **Morz Native SDK v1.30** distribution repository for **[Rune Canvas](https://github.com/Quorafind/rune-canvas)** — a high-performance infinite canvas & mind-map plugin powered by Rust 2024 & WebAssembly (Morz >= 0.3.21).

> **Source Code & Issue Tracker**: [Quorafind/rune-canvas](https://github.com/Quorafind/rune-canvas)  
> **Morz Community Registry**: Indexed automatically via the `morz-plugin` topic (`cumany/morz-registry`).

## Key Features (v0.8.3)

- **20,000-Card 60 FPS Performance Engine & Lightweight GPU Canvas 2D Surface (`canvas2d-gpu`)**: Introduces a `< 4 KB` hardware-accelerated Canvas 2D surface renderer (keeping `main.js` at `1.49 MiB`) that unlocks full far-zoom 0-DOM miniature card batching, sub-pixel micro-edge simplification, and a `1024`-grid edge spatial index with far-zoom SVG edge LOD; upgrades the left Layers panel (`Alt+L`) to fixed-row virtual scrolling with tree caching (opening 20k-node boards in ~70 ms with 99.9% fewer DOM nodes), fixes incremental mount frames from triggering full repaints, and switches viewport sync to O(viewport) spatial queries.
- **Persistent Minimap & Zoom-In Performance Engine**: Always-on Minimap opens by default via the leftmost button in the bottom-right zoom dock (click to collapse/expand, click to jump, drag to pan, wheel to zoom, with selection-bar avoidance), paired with sharp zoom-in rendering (zero `.rc-navigating` blur, snappy spring convergence, single-step target-tier PDF crispness, pooled SVG edges, and a `512` uniform spatial grid index).
- **2 s Default Idle Autosave, Multi-Select Grab Cursors & Yielding Card Corners**: Idle autosave is enabled by default (`2 s`, configurable `2–120 s`); hovering unselected or multi-selected cards (including floating editors) shows a grab hand (`grab` / `grabbing` / `copy` on `Alt+Drag`), reserving text I-beam exclusively for a single selected editable card; top-right card buttons cleanly yield to collapse chevrons.
- **5 Canvas Background Textures & Softened Grid**: Switch live between **Soft Dots (`dots`)**, **Grid Lines (`lines`)**, **5×5 Blueprint Grid (`blueprint`)**, **Crosshairs (`cross`)**, and **Ruled Paper (`ruled`)** aligned strictly to world grid coordinates, reflected identically in PNG region exports.
- **8 Built-in Color Themes & Per-Board Persistence**: 8 dual-mode (light/dark) palettes configurable globally or per canvas (`runeTheme`) without altering JSON Canvas `1`–`6` preset colors.
- **JSON Canvas & Excalidraw Interchange**: Native `.canvas`, `.excalidraw`, and `.excalidraw.md` (`json` & LZ-String `compressed-json`) editing with round-trip preservation.
- **Full 5-Direction MindMap Mode (`Alt+M`)**: `LR` / `RL` / `BI` / `TB` / `BT` layouts, subtree collapse badges (`−` / `+N`), automatic branch color inheritance, Markdown heading splitting, outline export, and full keyboard navigation.
- **Morz Native `ctx.ai` Assistant**: Expand mind-map branches, summarize selected cards, translate text, and generate Mermaid diagrams directly via Morz's native AI API with streaming progress and cancellation.
- **Layers Panel, Visibility & Persistent Group Folding**: Left Layers panel (`Alt+L`) with nested group/ink tree, search/filter pills, persistent hide (`runeHidden` / `hidden`), and persistent group folding (`runeGroupFolded`) with wavy dashed cross-group proxy connectors.
- **Optimize Layout & 22 Arrangement Modes (`Ctrl+Shift+L`)**: Align, distribute, match size, grid, masonry, radial, directional flow, plus Rust/WASM `smart_drop` **Optimize Layout** to resolve overlaps and route connectors cleanly around cards.
- **Borderless Ink Grouping, Flexible Connectors & Canvas Style Menu Compat**: Logical `groupId` ink grouping, inline double-click edge labels & centered multiline shape text, 4 edge shapes × 3 dash styles, and `Canvas Style Menu` JSON compatibility.
- **Unified Interactions, Calibrated Wheel Physics & High-DPI Region Capture**: Default vertical wheel panning (`Ctrl/Cmd+wheel` smooth zoom, `Shift+wheel` horizontal scroll, configurable `wheelSpeed` `40%–250%`, card scroll containment, and wheel session lock), 8-direction or corner-only resize handles (`resizeMode`), partitioned selection toolbar with flyout sub-bars, single-click line editing on selected cards with preserved scroll position, `Ctrl+Drag` Retina PNG region capture, full `Ctrl/Shift/Alt` drag modifiers, and `Enter` key customization.
- **Nested Sub-Canvases & Host-Native Integration**: Up to 5 levels of zoomable `.canvas` sub-boards with `100%×100%` crisp previews, progressive zoom-in preview hint (`Keep zooming to enter ↗`), draft-preserving return with cascaded save, bidirectional card/ink transfer, native `ctx.render.math()` / `diagram()` / `pdf()`, on-demand inline Markdown editor, v1.30 drag-and-drop (`dropTarget` / `startDrag`), 2 s default autosave, version history, and mobile touch gestures.

## Permissions

| Permission | Purpose |
| --- | --- |
| `vault:read` | Read `.canvas`, `.excalidraw`, `.excalidraw.md`, linked notes, and attachments |
| `vault:write` | Save canvas files, linked note edits, and imported media attachments |
| `workspace` | Register commands, ribbon entry, file tree actions, and active view tracking |
| `editor:direct` | Mount Morz's native CodeMirror Markdown editor on demand when editing a card |
| `views` | Register the Rune Canvas custom document view and `![[...]]` note embed previews |
| `settings` | Persist plugin defaults and per-board quick settings |
| `ai` | Invoke Morz's built-in AI for mind-map expansion, summarization, translation, and diagram generation |

## Installation

1. **Morz Community Marketplace (Recommended)**: Search **Rune Canvas** in **Settings → Community Plugins** and install or update directly.
2. **Manual**: Download `manifest.json`, `main.js`, `styles.css`, and `icon.svg` from [Releases](https://github.com/Quorafind/rune-canvas-morz/releases) into a folder, then install via **Settings → Third-party plugins → Install from local folder**.

## License

MIT License — see [LICENSE](LICENSE) and [THIRD-PARTY.txt](THIRD-PARTY.txt).
