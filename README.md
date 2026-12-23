# Rune Canvas for Morz

Official **Morz Native SDK v1.30** distribution repository for **[Rune Canvas](https://github.com/Quorafind/rune-canvas)** — a high-performance infinite canvas & mind-map plugin powered by Rust/WASM.

> **Source Code & Issue Tracker**: [Quorafind/rune-canvas](https://github.com/Quorafind/rune-canvas)  
> **Morz Community Registry**: Indexed automatically via the `morz-plugin` topic (`cumany/morz-registry`).

## Features / 核心功能

- **8 Built-in Color Themes & Per-Board Persistence**: Choose from 8 dual-mode (light/dark) palettes globally or per canvas (`runeTheme`) without altering JSON Canvas `1`–`6` color values.
- **Layers Panel, Visibility & Persistent Group Folding**: Left-side Layers panel (`Alt+L`) with nested group & ink tree, search/filter pills, persistent hide (`runeHidden` / `hidden`), and persistent group folding (`runeGroupFolded`) with wavy dashed cross-group proxy connectors.
- **Borderless Ink Grouping & Flexible Connectors**: Logical freehand stroke grouping (`groupId`), double-click inline edge label editing, 4 connector shapes (`curve` / `straight` / `elbow` / `wavy`) and 3 dash styles (`solid` / `dashed` / `dotted`) persisted in `runeStyle`.
- **Precision Interactions & Customizable Enter Key**: Center-axis snapping guides, hover connection ports, `Ctrl/Cmd` multi-select/toggle, `Shift+Drag` edge detaching, `Ctrl+Drag` proximity auto-linking, and 3-mode `Enter` key customization in the inline Markdown editor.
- **JSON Canvas & Excalidraw Interchange**: Native `.canvas`, `.excalidraw`, and `.excalidraw.md` (`json` & LZ-String `compressed-json`) editing with round-trip preservation.
- **Full MindMap Mode**: 5 layout directions (`LR` / `RL` / `BI` / `TB` / `BT`), subtree collapse badges (`−` / `+N`), automatic branch colors, multi-level Markdown heading splitting, outline export, and full keyboard navigation.
- **Canvas Power Kit (Rust/WASM)**: Full-board fuzzy search (`Ctrl+F`), single-card folding, adaptive resize-to-fit & collision push-apart, 8-side wikilink auto-linking & quick connect (`Ctrl+Shift+K`), and connected-edge focus highlight.
- **Nested Sub-Canvases**: Zoom up to 5 levels deep into `.canvas` sub-boards, and drag cards or ink strokes bidirectionally out of or into sub-canvas previews (`Alt+Drag` to move, `Alt+Shift+Drag` to copy, with proportional scaling and cross-canvas `Ctrl+Z` undo/redo; long-press on touch).
- **Wire-Drop Creation**: Drag a wire from any card port onto blank canvas to pop up a creation/import menu and auto-connect the new card with single-step undo.
- **Rich Host-Native Integration**: Uses Morz's built-in `ctx.render.math()`, `ctx.render.diagram()`, `ctx.render.pdf()`, on-demand inline Markdown editor, and unified v1.30 drag-and-drop (`ctx.ui.dropTarget` + `ctx.ui.startDrag` to drag cards straight into the editor, file tree, or another canvas) — zero external network requests.
- **Autosave, Version History & Mobile Touch**: Idle autosave, per-canvas version history snapshots, and multi-touch gestures (pinch zoom with pan handoff, two-finger tap undo, three-finger tap redo, two-stage long-press).

## Permissions / 权限说明

| Permission | Purpose |
| --- | --- |
| `vault:read` | Read `.canvas`, `.excalidraw`, `.excalidraw.md`, linked notes, and attachments |
| `vault:write` | Save canvas files, linked note edits, and imported media attachments |
| `workspace` | Register commands, ribbon entry, file tree actions, and active view tracking |
| `editor:direct` | Mount Morz's native CodeMirror Markdown editor on demand when editing a card |
| `views` | Register the Rune Canvas custom document view and `![[...]]` note embed previews |
| `settings` | Persist plugin defaults and per-board quick settings |

## Installation / 安装方式

1. **Morz Community Marketplace**: Search **Rune Canvas** in Morz Settings → Community Plugins and click Install.
2. **Manual**: Download `manifest.json`, `main.js`, `styles.css`, and `icon.svg` from [Releases](https://github.com/Quorafind/rune-canvas-morz/releases) into a folder, then install via **Settings → Third-party plugins → Install from local folder**.

## License

MIT License — see [LICENSE](LICENSE) and [THIRD-PARTY.txt](THIRD-PARTY.txt).
