---
name: naive-ui
description: Build and debug Vue 3 apps with Naive UI (90+ tree-shakable components, TypeScript theme overrides, no CSS import). Use whenever the user mentions naive-ui, Naive UI, n-button, NConfigProvider, NDataTable, NForm, dark mode theme, useMessage, useDialog, discrete API, xicons, vfonts, or UI from www.naiveui.com — even if they only say "add a modal", "fix the table filter", or "style the dashboard with a component library".
metadata:
  tags: naive-ui, vue3, ui, components, typescript, design-system
---

## When to use

Use this skill for [Naive UI](https://www.naiveui.com/) — a Vue 3 component library ([GitHub: tusen-ai/naive-ui](https://github.com/tusen-ai/naive-ui)): 90+ components, type-safe themes, virtual lists on data components, no required CSS import.

Pair with project **vue** / **vue-best-practices** skills for Composition API, `<script setup>`, and Pinia — this skill covers Naive UI specifics only.

## Documentation map (memorize)

| Resource | URL pattern |
|----------|-------------|
| Site home | https://www.naiveui.com/ |
| Docs (your theme) | `https://www.naiveui.com/en-US/os-theme/docs/{slug}` |
| Components | `https://www.naiveui.com/en-US/os-theme/components/{name}` |
| Example: intro | https://www.naiveui.com/en-US/os-theme/docs/introduction |
| Example: button | https://www.naiveui.com/en-US/os-theme/components/button |
| Locales | `en-US` \| `zh-CN` |
| Theme routes | `os-theme` (follows OS), `light`, `dark` |
| API source (offline) | `https://github.com/tusen-ai/naive-ui/blob/main/src/{component}/demos/enUS/index.demo-entry.md` |
| Awesome list | https://github.com/naive-ui/awesome-naive |

**Agent workflow:** open the component page on naiveui.com → read Props / Slots / Methods → copy from **demo** snippets → cross-check `index.demo-entry.md` on GitHub if the SPA does not load.

## Quick start

```bash
npm i -D naive-ui vfonts
npm i -D @vicons/ionicons5   # or another xicons pack — https://www.xicons.org
```

```vue
<script setup lang="ts">
import { NConfigProvider, NButton, darkTheme } from 'naive-ui'
import type { GlobalThemeOverrides } from 'naive-ui'

const themeOverrides: GlobalThemeOverrides = {
  common: { primaryColor: '#18a058' },
}
</script>

<template>
  <NConfigProvider :theme="darkTheme" :theme-overrides="themeOverrides">
    <NButton type="primary">Submit</NButton>
  </NConfigProvider>
</template>
```

No `import 'naive-ui/dist/...css'` — styles are injected by components.

## How to use this skill

| Task | Read |
|------|------|
| Install, Vite, Nuxt, auto-import | [rules/setup.md](rules/setup.md) |
| Theme, locale, dark / OS theme | [rules/theme-and-config.md](rules/theme-and-config.md) |
| v-model, naming, forms, layout | [rules/components-and-forms.md](rules/components-and-forms.md) |
| Message, dialog, notification, loading | [rules/feedback-providers.md](rules/feedback-providers.md) |
| DataTable, tree, virtual scroll | [rules/data-display.md](rules/data-display.md) |
| Doc URLs, GitHub API files | [rules/docs-and-source.md](rules/docs-and-source.md) |
| Full component index | [references/component-catalog.md](references/component-catalog.md) |
| v-model migration cheatsheet | [references/v-model-patterns.md](references/v-model-patterns.md) |

## Core principles

1. **Wrap the app** in `NConfigProvider` (theme, locale, `theme-overrides`, optional `preflight-style-disabled`).
2. **Provider pattern** for imperative APIs: `NMessageProvider`, `NDialogProvider`, `NNotificationProvider`, `NLoadingBarProvider`, `NModalProvider` — call `useMessage()` / `useDialog()` only inside descendants (or use `createDiscreteApi` outside setup).
3. **Controlled updates use `v-model:*`** — Naive UI migrated from bare `v-model` (see [references/v-model-patterns.md](references/v-model-patterns.md)).
4. **Icons via xicons** — not built-in icon packs; render with `NIcon` + Vue component from `@vicons/*`.
5. **Fonts via vfonts** — e.g. `import 'vfonts/Lato.css'`; do not import removed legacy `naive-ui/.../styles/fonts`.
6. **Prefer official demos** over inventing prop names; DataTable and Form have large APIs.
7. **TypeScript** — import `GlobalThemeOverrides`, `FormRules`, column types from `naive-ui`.

## Component naming

| Context | Convention | Example |
|---------|------------|---------|
| Template (recommended) | `N` + PascalCase | `<NDataTable />`, `<NFormItem>` |
| Template (legacy docs) | `n-` + kebab | `<n-data-table />` |
| Script | named imports | `import { NButton, useMessage } from 'naive-ui'` |

## Common pitfalls

| Symptom | Fix |
|---------|-----|
| `useMessage is not defined` / no effect | Wrap app (or route layout) with `NMessageProvider` |
| Theme not applied | `NConfigProvider` must wrap the subtree; check `theme` + `theme-overrides` |
| `v-model` not updating | Use correct modifier: `v-model:value`, `v-model:checked`, etc. |
| DataTable selection broken | Set `row-key`; each row needs unique key |
| Huge bundle | Use unplugin resolver or manual named imports (tree-shaking) |
| Styles missing in SSR | See Naive UI SSR docs; consider `inline-theme-disabled` / `style-mount-target` on provider |
| Number form rule fails | Add `type: 'number'` to rule when value is numeric |

## Regenerate project rules

```bash
ai-rulez validate && ai-rulez generate
```
