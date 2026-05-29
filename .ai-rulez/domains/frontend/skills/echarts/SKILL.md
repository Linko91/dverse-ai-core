---
name: echarts
description: Build, configure, and debug Apache ECharts visualizations (bar, line, pie, scatter, geo, gauge, custom series, ECharts 6 features). Use whenever the user mentions echarts, ECharts, chart option, setOption, data visualization dashboards, Apache ECharts examples, theming/dark mode, dataset/transform, Canvas vs SVG renderer, dynamic chart updates, or needs to find official sample code — even if they only say "add a chart" or "fix the graph not rendering".
metadata:
  tags: echarts, charts, data-visualization, apache, dashboard, svg, canvas
---

## When to use

Use this skill when you need to:
- Add or fix charts in web apps (vanilla JS/TS, React, Vue, etc.)
- Write or debug `option` / `setOption` configuration
- Pick tree-shakable imports and renderer (Canvas vs SVG)
- Find official examples to copy or adapt
- Handle resize, dispose, async data, events, SSR

## Official documentation map

| Resource | URL | Use for |
|----------|-----|---------|
| Handbook (start here) | https://echarts.apache.org/handbook/en/get-started/ | First chart, mental model |
| Handbook index | https://echarts.apache.org/handbook/en/ | Concepts, how-tos, best practices |
| Examples gallery | https://echarts.apache.org/examples/en/index.html | Browse by chart type |
| Example editor | `https://echarts.apache.org/examples/en/editor.html?c={id}` | Live option + **Full Code** tab (tree-shake imports) |
| Example view (embed) | `https://echarts.apache.org/examples/en/view.html?c={id}` | Read-only preview |
| Option reference | https://echarts.apache.org/option.html | Every `option` field |
| API reference | https://echarts.apache.org/api.html | `init`, `dispose`, `resize`, events |
| Download / install | https://echarts.apache.org/handbook/en/basics/download/ | npm, CDN, custom build |
| Import / tree-shaking | https://echarts.apache.org/handbook/en/basics/import/ | `echarts/core`, `echarts.use` |
| ECharts 6 features | https://echarts.apache.org/handbook/en/basics/release-note/v6-feature/ | Themes, matrix, chord, SSR client |
| Example source (git) | https://github.com/apache/echarts-examples | `public/examples/ts/{id}.ts` |

**Example ID** = query param `c` (e.g. `line-simple`, `bar-stack`, `pie-doughnut`). Subfolder examples use paths like `doc-example/aria-pie`.

## Quick start (browser)

```bash
npm install echarts
```

```html
<div id="main" style="width:600px;height:400px;"></div>
<script type="module">
  import * as echarts from 'echarts';
  const chart = echarts.init(document.getElementById('main'));
  chart.setOption({
    xAxis: { type: 'category', data: ['A', 'B', 'C'] },
    yAxis: { type: 'value' },
    series: [{ type: 'bar', data: [5, 20, 36] }]
  });
</script>
```

Container **must have non-zero width and height** before `init`. On layout change: `chart.resize()`. On unmount: `chart.dispose()`.

## How to use this skill

Read rules in order for the task:

1. [rules/setup-and-import.md](rules/setup-and-import.md) — install, full vs tree-shakable bundle, TypeScript `ComposeOption`, renderer
2. [rules/option-and-data.md](rules/option-and-data.md) — `option` structure, `dataset`, `setOption` merge, dynamic data
3. [rules/examples-and-docs.md](rules/examples-and-docs.md) — **how to find and reuse official examples** (workflow agents must follow)
4. [rules/events-resize-ssr.md](rules/events-resize-ssr.md) — events, `resize`, dispose, loading, SSR/hydration

## Core principles

- **Examples first**: for non-trivial charts, locate the closest official example ID, open the editor, copy/adapt option — do not invent axis/series config from memory.
- **Name series**: use `name` on series when updating with `setOption` so ECharts can merge correctly.
- **Tree-shake in apps**: prefer `echarts/core` + `echarts.use([...])` + one renderer; use editor **Full Code** tab to generate the import list.
- **Lifecycle**: `init` → `setOption` → (`resize` on container change) → `dispose` when DOM node is removed.
- **Renderer choice**: default Canvas; consider SVG for many instances / mobile memory; Canvas for very large series (>~1k points rule of thumb). See [Canvas vs SVG](https://echarts.apache.org/handbook/en/best-practices/canvas-vs-svg/).

## ECharts 6 notes (short)

- New default theme; dynamic `chart.setTheme('dark' | 'default')` and `prefers-color-scheme` — see [v6 features](https://echarts.apache.org/handbook/en/basics/release-note/v6-feature/).
- Legacy look: register `v5` theme file if needed.
- New series/systems: chord, beeswarm, matrix coordinate, broken axis, enhanced candlestick.

## Framework integration

ECharts is framework-agnostic. Pattern: hold a ref to the DOM node, `init` in `onMounted` / `useEffect`, `resize` on window/container resize, `dispose` on unmount.

Community wrappers (`echarts-for-react`, `vue-echarts`) are optional; when debugging, verify the underlying instance with `getInstanceByDom` or direct `echarts.init` in a minimal repro.

## Troubleshooting checklist

| Symptom | Likely cause |
|---------|----------------|
| Blank chart | Container 0×0 at `init` time |
| `Component series.xxx not exists` | Missing `echarts.use` registration |
| Updates wrong series | Missing `name` on series |
| Chart never updates after route change | Container removed without `dispose`; re-init on new mount |
| Blurry on zoom | Canvas renderer; try `renderer: 'svg'` |
| Huge bundle | Importing full `echarts` instead of tree-shakable path |

## Regenerate project AI rules

After editing this skill under `.ai-rulez/`:

```bash
ai-rulez validate && ai-rulez generate
```
