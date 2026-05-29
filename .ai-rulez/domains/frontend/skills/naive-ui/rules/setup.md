# Setup and tooling

Sources: [README](https://github.com/tusen-ai/naive-ui/blob/main/README.md) · [www.naiveui.com](https://www.naiveui.com/)

## Install

```bash
npm i -D naive-ui
npm i -D vfonts
# Icons (pick one or more packs from https://www.xicons.org)
npm i -D @vicons/ionicons5 @vicons/antd @vicons/material
```

Peer: **Vue 3**.

## Global registration (simplest)

```ts
// main.ts
import { createApp } from 'vue'
import naive from 'naive-ui'
import App from './App.vue'

createApp(App).use(naive).mount('#app')
```

All components registered; bundle size largest. Prefer on-demand for production apps.

## On-demand (Vite) — recommended

```bash
npm i -D unplugin-vue-components unplugin-auto-import
```

```ts
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { NaiveUiResolver } from 'unplugin-vue-components/resolvers'

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({
      imports: ['vue', { 'naive-ui': ['useDialog', 'useMessage', 'useNotification', 'useLoadingBar', 'useModal'] }],
      dts: 'src/auto-imports.d.ts',
    }),
    Components({
      resolvers: [NaiveUiResolver()],
      dts: 'src/components.d.ts',
    }),
  ],
})
```

Manual import (full control):

```ts
import { NButton, NDataTable } from 'naive-ui'
```

## Fonts

```ts
// main.ts — choose one family
import 'vfonts/Lato.css'
// import 'vfonts/FiraCode.css'
```

Legacy `naive-ui/lib|es/styles/index.css` and bundled fonts were **removed** — do not import them.

## Icons (xicons)

```vue
<script setup lang="ts">
import { NIcon } from 'naive-ui'
import { CheckmarkCircle } from '@vicons/ionicons5'
</script>

<template>
  <NIcon size="20" :component="CheckmarkCircle" />
</template>
```

Pass icon component via `:component` or default slot pattern from docs.

## Nuxt

Use `@css-render/vue3-ssr` for SSR style collection when needed (see Naive UI SSR guide on site). Typical pattern:

- `naive-ui` + `unplugin-vue-components` in `nuxt.config`
- `NaiveUiResolver` in components config
- `NConfigProvider` in `app.vue` with theme/locale

Check [awesome-naive](https://github.com/naive-ui/awesome-naive) for `nuxtjs-naive-ui` module if the project uses it.

## App shell template

```vue
<!-- App.vue -->
<script setup lang="ts">
import {
  NConfigProvider,
  NMessageProvider,
  NDialogProvider,
  NNotificationProvider,
  NLoadingBarProvider,
} from 'naive-ui'
import { dateEnUS, enUS } from 'naive-ui'
import AppContent from './AppContent.vue'
</script>

<template>
  <NConfigProvider :locale="enUS" :date-locale="dateEnUS">
    <NLoadingBarProvider>
      <NDialogProvider>
        <NNotificationProvider>
          <NMessageProvider>
            <AppContent />
          </NMessageProvider>
        </NNotificationProvider>
      </NDialogProvider>
    </NLoadingBarProvider>
  </NConfigProvider>
</template>
```

Order of providers matters only for nesting; all feedback providers should wrap routes that call their hooks.

## Do not

- Import CSS from `naive-ui/dist` (not needed)
- Use removed `naive-ui/icons/*` — use xicons
- Call `useMessage()` in `main.ts` without `NMessageProvider` in the tree
