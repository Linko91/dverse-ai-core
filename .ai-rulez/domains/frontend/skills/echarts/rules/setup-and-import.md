# Setup and import

Sources: [Download](https://echarts.apache.org/handbook/en/basics/download/) · [Import](https://echarts.apache.org/handbook/en/basics/import/) · [Get started](https://echarts.apache.org/handbook/en/get-started/)

## Installation options

| Method | Command / URL | When |
|--------|---------------|------|
| npm (recommended) | `npm install echarts` | Bundled apps |
| CDN | jsDelivr / unpkg `echarts/dist/echarts.min.js` | Prototypes, no bundler |
| GitHub release | `dist/echarts.js` from [releases](https://github.com/apache/echarts/releases) | Offline / vendored |
| Custom build | [Online builder](https://echarts.apache.org/builder.html) | Minimal feature set |

## Full import (simplest)

```ts
import * as echarts from 'echarts';

const chart = echarts.init(dom);
chart.setOption({ /* ... */ });
```

Includes all charts, components, and both renderers — largest bundle.

## Tree-shakable import (production)

```ts
import * as echarts from 'echarts/core';
import { BarChart, LineChart } from 'echarts/charts';
import {
  GridComponent,
  TooltipComponent,
  TitleComponent,
  LegendComponent,
} from 'echarts/components';
import { CanvasRenderer } from 'echarts/renderers';
// import { SVGRenderer } from 'echarts/renderers';

echarts.use([
  BarChart,
  LineChart,
  GridComponent,
  TooltipComponent,
  TitleComponent,
  LegendComponent,
  CanvasRenderer,
]);
```

Rules:
- Every **series type** and **component** used in `option` must be registered via `echarts.use`.
- You **must** register at least one renderer: `CanvasRenderer` and/or `SVGRenderer`.
- Optional features: `import { LabelLayout, UniversalTransition } from 'echarts/features'`.

Generate the exact list from the official example editor → **Full Code** tab for your chart.

## TypeScript strict option type

```ts
import type { ComposeOption } from 'echarts/core';
import type { BarSeriesOption, LineSeriesOption } from 'echarts/charts';
import type {
  GridComponentOption,
  TooltipComponentOption,
} from 'echarts/components';

type ECOption = ComposeOption<
  BarSeriesOption | LineSeriesOption | GridComponentOption | TooltipComponentOption
>;

const option: ECOption = { /* ... */ };
```

## Renderer selection

```ts
// Default Canvas
echarts.init(dom);

// SVG — lower memory, sharp when zooming; prefer many small charts / mobile
echarts.init(dom, null, { renderer: 'svg' });
```

With tree-shaking, register only the renderer you import.

Guidance: [Canvas vs SVG](https://echarts.apache.org/handbook/en/best-practices/canvas-vs-svg/) — large datasets (~1k+ points) often favor Canvas; many chart instances favor SVG.

## Init parameters

```ts
echarts.init(
  container,           // HTMLElement — must exist with size
  theme?,              // string | object — e.g. 'dark', registered theme name
  {
    renderer?: 'canvas' | 'svg',
    width?: number,
    height?: number,
    locale?: string,
    devicePixelRatio?: number,
  }
);
```

See [Chart container and size](https://echarts.apache.org/handbook/en/concepts/chart-size/).

## CDN quick include

```html
<script src="https://cdn.jsdelivr.net/npm/echarts@5/dist/echarts.min.js"></script>
<script>
  var chart = echarts.init(document.getElementById('main'));
</script>
```

Pin a major version in production; check [migration guides](https://echarts.apache.org/handbook/en/basics/release-note/) when upgrading v5 → v6.
