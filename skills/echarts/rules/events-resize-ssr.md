# Events, resize, lifecycle, SSR

Sources: [Event and Action](https://echarts.apache.org/handbook/en/concepts/event/) · [Chart size](https://echarts.apache.org/handbook/en/concepts/chart-size/) · [Server-side rendering](https://echarts.apache.org/handbook/en/how-to/cross-platform/server/)

## Lifecycle

```ts
const chart = echarts.init(container);

// ... setOption, listeners ...

// Container size changed (window or flex layout)
chart.resize();
// or explicit:
chart.resize({ width: 800, height: 400 });

// Container removed from DOM (SPA route change) — required
chart.dispose();
```

- Call `init` only when container has **computed non-zero size**
- If the DOM node is destroyed and re-created, **dispose** old instance before `init` on new node — `getInstanceByDom` will not restore charts on a fresh node
- Use `ResizeObserver` when size changes without `window.resize` (sidebars, panels)

```ts
const ro = new ResizeObserver(() => chart.resize());
ro.observe(container);
// on cleanup: ro.disconnect(); chart.dispose();
```

## Loading state

```ts
chart.showLoading();
// fetch data...
chart.hideLoading();
chart.setOption(option);
```

## Events

```ts
chart.on('click', (params) => {
  console.log(params.name, params.seriesName, params.dataIndex);
});

// Filter by component
chart.on('click', 'series', handler);
chart.on('click', 'series.line', handler);
chart.on('click', { seriesName: 'Sales' }, handler);
```

Component actions (legend, dataZoom) emit named events — e.g. `legendselectchanged`, `datazoom`. List: [events.html](https://echarts.apache.org/api.html#events) in API doc.

Programmatic actions:

```ts
chart.dispatchAction({
  type: 'highlight',
  seriesIndex: 0,
  dataIndex: 1,
});
```

### Blank canvas clicks

ECharts events fire on graphic elements. For clicks on empty area:

```ts
chart.getZr().on('click', (event) => {
  if (!event.target) {
    // clicked blank area
  }
});
```

## Server-side rendering (Node)

Prefer **SVG SSR** (5.3+):

```ts
import * as echarts from 'echarts';

const chart = echarts.init(null, null, {
  renderer: 'svg',
  ssr: true,
  width: 400,
  height: 300,
});

chart.setOption({ /* ... */ });
const svgStr = chart.renderToSVGString();
chart.dispose();
```

Return `svgStr` in HTTP response (`Content-Type: application/xml`) or save to file.

- No container DOM in SSR
- Set explicit `width` / `height`
- `animation: false` if CSS animation in SVG is unwanted
- For **full interaction** on client: SSR first screen + lazy-load `echarts` and re-init with `animation: 0` on client

**Lightweight hydration** (5.5+): `echarts/ssr/client` (~4KB) for legend toggle / highlight without full ECharts — see handbook SSR page.

**Canvas SSR**: use `node-canvas` + `echarts.setCanvasCreator` / `setPlatformAPI` — prefer when output must be PNG.

## Security

Follow [Security Guidelines](https://echarts.apache.org/handbook/en/best-practices/security/) when embedding user-controlled strings in `option` (tooltips, labels) — treat as HTML/text context appropriately.
