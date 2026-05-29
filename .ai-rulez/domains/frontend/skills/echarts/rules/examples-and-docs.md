# Examples and documentation workflow

This is the primary reference for **finding, reading, and reusing** official ECharts examples. Prefer this over guessing `option` shape.

## URL patterns (memorize)

| Purpose | URL pattern |
|---------|-------------|
| Gallery (browse) | https://echarts.apache.org/examples/en/index.html |
| Gallery hash filter | `.../index.html#chart-type-bar` (chart type anchors) |
| **Editor** (edit + run) | `https://echarts.apache.org/examples/en/editor.html?c={exampleId}` |
| **View** (preview only) | `https://echarts.apache.org/examples/en/view.html?c={exampleId}` |
| Editor with edit UI | `.../editor.html?c={exampleId}&edit=1&reset=1` |
| Handbook | `https://echarts.apache.org/handbook/en/{path}` |
| Option field | `https://echarts.apache.org/option.html#series-bar.label` |
| API method | `https://echarts.apache.org/api.html#echarts.init` |

`{exampleId}` examples: `line-simple`, `bar-stack`, `pie-doughnut`, `scatter-clustering`, `doc-example/aria-pie` (nested folder).

## Source code location (GitHub)

Repository: **https://github.com/apache/echarts-examples**

| Path | Content |
|------|---------|
| `public/examples/ts/{exampleId}.ts` | **Authoritative example source** (TypeScript) |
| `public/examples/js/` | Generated — **do not edit** |
| `public/data/` | Shared JSON data assets |

Example file metadata (top of `.ts`): `title`, `category` for gallery grouping.

Local dev (from repo README): edit TS files → build → gallery at port 3002; add `&local=1` to editor URL when using local ECharts build.

## Agent workflow: from requirement to code

### 1. Identify chart type

Map user intent → gallery category (bar, line, pie, scatter, candlestick, map/geo, gauge, graph, custom, …).

### 2. Find closest example

- Open https://echarts.apache.org/examples/en/index.html and search/browse, **or**
- Guess ID: `{type}-{variant}` (`line-simple`, `bar-background`, `heatmap-cartesian`)
- Open editor: `https://echarts.apache.org/examples/en/editor.html?c={id}`

If ID wrong, use gallery search or GitHub code search in `echarts-examples` for keywords (e.g. `stack`, `dataZoom`, `visualMap`).

### 3. Extract from editor (three tabs)

| Tab | Use |
|-----|-----|
| **Option** | Copy `option` object — adapt data field names |
| **Full Code** | Copy **tree-shakable imports** + `echarts.use([...])` for your bundler |
| **Preview** | Visual sanity check |

### 4. Adapt to project

- Replace inline `data` with API/`dataset` as needed
- Register only required components (from Full Code)
- Wire `resize` / `dispose` for SPA frameworks
- Run `setOption` with series `name` if data will update

### 5. Verify against handbook

For concepts (not copy-paste): link handbook section — e.g. [Event and Action](https://echarts.apache.org/handbook/en/concepts/event/), [Visual Mapping](https://echarts.apache.org/handbook/en/concepts/visual-map/).

## Linking examples in docs / comments

When leaving references for humans or future agents:

```markdown
Based on official example [line-simple](https://echarts.apache.org/examples/en/editor.html?c=line-simple&edit=1&reset=1).
Source: https://github.com/apache/echarts-examples/blob/master/public/examples/ts/line-simple.ts
```

## Related repositories

| Repo | Role |
|------|------|
| [apache/echarts](https://github.com/apache/echarts) | Core library |
| [apache/echarts-examples](https://github.com/apache/echarts-examples) | Gallery examples |
| [apache/echarts-doc](https://github.com/apache/echarts-doc) | Handbook + option doc source |
| [apache/echarts-website](https://github.com/apache/echarts-website) | Site assembly |
| [apache/echarts-custom-series](https://github.com/apache/echarts-custom-series) | ECharts 6 custom series (violin, contour, …) |

## Cheat sheet: common example IDs

| Need | Start with example ID |
|------|------------------------|
| Basic line | `line-simple` |
| Stacked bar | `bar-stack` |
| Pie / donut | `pie-simple`, `pie-doughnut` |
| Time axis | `line-aqi`, `dynamic-data2` |
| Data zoom | `line-tooltip-touch`, `area-stack` |
| Map / geo | browse geo category in gallery |
| Candlestick / stock | search "candlestick" in gallery (v6 enhanced) |
| Theme / dark | handbook v6 + `setTheme` |

Always confirm in editor — IDs evolve with releases.

## Anti-patterns

- Do **not** copy outdated Stack Overflow options without checking option.html
- Do **not** edit `public/examples/js/` in echarts-examples
- Do **not** skip `echarts.use` when using `echarts/core`
- Do **not** embed dozens of iframes from gallery in docs (performance — handbook warns for doc authors)
