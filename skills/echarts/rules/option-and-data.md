# Option, dataset, and dynamic data

Sources: [Dataset](https://echarts.apache.org/handbook/en/concepts/dataset/) · [Dynamic data](https://echarts.apache.org/handbook/en/how-to/data/dynamic-data/) · [Option reference](https://echarts.apache.org/option.html)

## Option mental model

`option` is a declarative config object passed to `setOption`. Main areas:

| Area | Role |
|------|------|
| `title`, `legend`, `tooltip`, `toolbox` | Chrome / UI |
| `grid`, `polar`, `geo`, `calendar`, `matrix` | Coordinate systems (ECharts 6: matrix) |
| `xAxis`, `yAxis`, `radiusAxis`, … | Axes (paired with grid/polar) |
| `dataset` | Table-oriented data + transforms |
| `series[]` | Actual charts (`type: 'bar' \| 'line' \| 'pie' \| ...`) |
| `visualMap`, `dataZoom`, `brush` | Interaction & encoding |
| `animation`, `color`, `theme` | Presentation |

Minimal bar (axis + series data inline):

```ts
chart.setOption({
  tooltip: {},
  xAxis: { type: 'category', data: ['Mon', 'Tue', 'Wed'] },
  yAxis: { type: 'value' },
  series: [{ name: 'Sales', type: 'bar', data: [120, 200, 150] }],
});
```

## setOption merge behavior

```ts
chart.setOption(option);                    // merge with previous
chart.setOption(option, { notMerge: true }); // replace
chart.setOption(option, { lazyUpdate: true }); // batch updates
```

When updating asynchronously, **always set `name` on series** so ECharts can match and update the right series:

```ts
chart.setOption({
  series: [{ name: 'Sales', type: 'bar', data: newValues }],
});
```

## Dataset (recommended for tables)

Decouple data from series — good for multiple series from one table:

```ts
chart.setOption({
  dataset: {
    source: [
      ['product', '2015', '2016', '2017'],
      ['Matcha', 43.3, 85.8, 93.7],
      ['Milk', 83.1, 73.4, 55.1],
    ],
  },
  xAxis: { type: 'category' },
  yAxis: {},
  series: [{ type: 'bar' }, { type: 'bar' }, { type: 'bar' }],
});
```

`encode` maps dataset columns to `x`/`y`/`tooltip` dimensions. Supports `transform` (filter, sort) — see handbook **Data Transform**.

## Async loading pattern

```ts
const chart = echarts.init(dom);

chart.showLoading();

fetch('/api/metrics')
  .then((r) => r.json())
  .then((data) => {
    chart.hideLoading();
    chart.setOption({
      xAxis: { data: data.categories },
      series: [{ name: 'Sales', type: 'line', data: data.values }],
    });
  });
```

You can call `setOption` once with empty data for layout, then again when data arrives.

## Dynamic update

Polling or websockets: only send changed fragments via `setOption`; ECharts diffs and animates when possible.

```ts
setInterval(() => {
  chart.setOption({
    series: [{ name: 'Live', type: 'line', data: fetchLatest() }],
  });
}, 1000);
```

## Handbook how-to index (common charts)

Use these paths under `https://echarts.apache.org/handbook/en/how-to/chart-types/`:

- **Bar**: basic, stacked, racing, waterfall
- **Line**: basic, stacked, area, smooth, step
- **Pie**: basic, ring, rose
- **Scatter**: basic (+ jitter/beeswarm in v6)

**Components**: geo / SVG map, visualMap, legend, dataZoom.

For exact `option` fields, cross-check [option.html](https://echarts.apache.org/option.html) — handbook teaches patterns; option doc is authoritative.

## Theme (ECharts 6+)

```ts
chart.setTheme(isDark ? 'dark' : 'default');
```

Register custom themes with `echarts.registerTheme`. Dynamic switching avoids dispose/re-init — see [v6 features](https://echarts.apache.org/handbook/en/basics/release-note/v6-feature/).
