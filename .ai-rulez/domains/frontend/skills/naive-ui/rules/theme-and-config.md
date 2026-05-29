# Theme, locale, and NConfigProvider

Sources: [Config Provider API](https://github.com/tusen-ai/naive-ui/blob/main/src/config-provider/demos/enUS/index.demo-entry.md) · [Docs: customize theme](https://www.naiveui.com/en-US/os-theme/docs/customize-theme)

## NConfigProvider

Central hub for theme, locale, date locale, component defaults, and CSS variable injection.

```vue
<script setup lang="ts">
import { NConfigProvider, darkTheme, lightTheme } from 'naive-ui'
import { enUS, dateEnUS } from 'naive-ui'
import type { GlobalThemeOverrides } from 'naive-ui'

const overrides: GlobalThemeOverrides = {
  common: {
    primaryColor: '#2080f0',
    borderRadius: '8px',
  },
  Button: {
    textColorPrimary: '#fff',
  },
}
</script>

<template>
  <NConfigProvider
    :theme="darkTheme"
    :theme-overrides="overrides"
    :locale="enUS"
    :date-locale="dateEnUS"
  >
    <slot />
  </NConfigProvider>
</template>
```

| Prop | Purpose |
|------|---------|
| `theme` | `lightTheme`, `darkTheme`, or custom `Theme` from `createTheme` |
| `theme-overrides` | Per-component token overrides (`GlobalThemeOverrides`) |
| `locale` | UI strings (`enUS`, `zhCN`, …) |
| `date-locale` | Date/time formatting for pickers |
| `component-options` | Global default size/renderers per component family |
| `preflight-style-disabled` | Disable Naive reset if you own global CSS |
| `inline-theme-disabled` | SSR / cleaner devtools — less inline CSS vars |
| `style-mount-target` | Where to mount injected style nodes |
| `cls-prefix` | Change `n-` class prefix (non-reactive) |

Nested providers inherit unless a prop is explicitly set; child `theme-overrides` merge with parent.

## Theme overrides structure

Overrides are **typed** by component name (PascalCase keys):

```ts
const themeOverrides: GlobalThemeOverrides = {
  common: { /* shared tokens */ },
  Button: { /* ... */ },
  DataTable: { /* ... */ },
  Card: { /* ... */ },
}
```

Use [theme editor on naiveui.com](https://www.naiveui.com/) (Theme Config section) to generate overrides, then paste into project.

## Dark mode and OS theme

```vue
<script setup lang="ts">
import { computed } from 'vue'
import { darkTheme, lightTheme, NConfigProvider } from 'naive-ui'
import { useOsTheme } from 'naive-ui'

const osTheme = useOsTheme()
const theme = computed(() => (osTheme.value === 'dark' ? darkTheme : null))
</script>

<template>
  <NConfigProvider :theme="theme">
    <!-- null theme = default light -->
  </NConfigProvider>
</template>
```

Docs route `os-theme` matches system appearance. For manual toggle, swap `darkTheme` / `null` or `lightTheme` in a store.

## Locale

```ts
import { enUS, zhCN, dateEnUS, dateZhCN } from 'naive-ui'

// :locale="zhCN" :date-locale="dateZhCN"
```

Import only the locales you need for tree-shaking.

## Global component defaults

```ts
const componentOptions = {
  DataTable: { size: 'small' as const },
  Button: { size: 'medium' as const },
}
```

```vue
<NConfigProvider :component-options="componentOptions">
```

## createTheme (advanced)

For brand themes beyond overrides, use `createTheme` from `naive-ui` (see customize-theme doc). Most apps only need `theme-overrides` on `lightTheme` / `darkTheme`.

## SSR notes

- Set `inline-theme-disabled` when you want CSS variables in a stylesheet
- Use `style-mount-target` to control where styles attach
- Nuxt/SSR: collect critical styles per Naive UI SSR guide

## Related components

- `NGlobalStyle` — global styles reactive to theme (when preflight disabled)
- `NDivider`, layout components inherit theme tokens automatically
