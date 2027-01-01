# YZ Palette for Obsidian

极深蓝近黑底（`#050A14`）+ 高饱和霓虹代码色，与 [VS Code YZ Theme](https://marketplace.visualstudio.com/items?itemName=yzha5.yz-theme) 及 Typora 版共用同一套配色。明暗双模式自动跟随 Obsidian 外观，另附护眼版与暖纸版 CSS 片段。

![YZ Palette screenshot](screenshot.png)

## Screenshots

| Dark (Neon) | Light (Cool White) |
| --- | --- |
| ![YZ Palette Dark](images/screenshot-dark-1600x900.png) | ![YZ Palette Light](images/screenshot-light-1600x900.png) |

## Features

- **Dark / Light** — 暗色对应 VS Code「YZ Theme Dark」霓虹版，亮色对应「YZ Theme Light」冷白版。
- **Neon syntax palette** — 关键字红 `#FF4D6D`、字符串绿 `#4ADE80`、函数蓝 `#38BDF8`、行内代码紫 `#C084FC`、表头金黄 `#FDE047`。
- **Modern Obsidian variables** — 基于 `--code-normal`、`--table-header-color`、`--list-marker-color`、`--blockquote-color`、`--callout-color` 等官方变量，Callout 使用十六进制单色值以兼容 `color-mix()`。
- **Low specificity** — 无 `!important`，不加载远程字体或图片，方便用 CSS 片段覆盖。
- **Two optional variants** — `variants/yz-comfort.css`（护眼暗色，降低对比度与饱和刺激）与 `variants/yz-paper.css`（暖纸亮色）。

## Installation

### From Community Themes

1. Open **Settings → Appearance → Themes → Manage**.
2. Search for **YZ Palette** and select **Install**.
3. Select **YZ Palette** in the Themes list.

### Manual installation

1. Copy `manifest.json` and `theme.css` into `<vault>/.obsidian/themes/YZ Palette/`.
2. Open **Settings → Appearance → Themes** and select **YZ Palette**.

### Optional variants (CSS snippets)

1. Copy `variants/yz-comfort.css` and/or `variants/yz-paper.css` into `<vault>/.obsidian/snippets/`.
2. Open **Settings → Appearance → CSS snippets**, enable the snippet, and reload Obsidian if needed.
3. Note: `yz-comfort.css` is designed for dark mode; `yz-paper.css` is designed for light mode.

## Compatibility

Designed and tested on **macOS Obsidian 1.16.2**. Uses standard CSS variables and selectors, so Windows and Linux should work as well, though they are not fully verified. `minAppVersion` is `1.5.0`; some Callout and inline-code refinements require newer Obsidian versions.

## Related themes

- [YZ Theme for VS Code](https://marketplace.visualstudio.com/items?itemName=yzha5.yz-theme)
- [YZ Theme for Typora](https://github.com/yzha5/YZ-Theme)

## License

MIT © yzha5
