# Documentation and source code workflow

## Official site (primary)

Base: **https://www.naiveui.com/**

### URL template

```
https://www.naiveui.com/{locale}/{theme}/docs/{docSlug}
https://www.naiveui.com/{locale}/{theme}/components/{componentSlug}
```

| Segment | Values | Example |
|---------|--------|---------|
| `locale` | `en-US`, `zh-CN` | `en-US` |
| `theme` | `os-theme`, `light`, `dark` | `os-theme` (matches OS light/dark) |
| `docSlug` | kebab-case | `introduction`, `installation`, `import-on-demand`, `customize-theme`, `usage-sfc` |
| `componentSlug` | kebab-case | `button`, `data-table`, `config-provider`, `form` |

### Entry points (user-provided)

- Introduction: https://www.naiveui.com/en-US/os-theme/docs/introduction
- Components example: https://www.naiveui.com/en-US/os-theme/components/button

### What each doc page contains

- Live **demos** (interactive)
- **API** tables: Props, Slots, Methods, Events
- TypeScript types exported from `naive-ui`

### Theme config on site

Use the site's **Theme Editor** / Naive UI config panel to export `theme-overrides` JSON, then paste into `NConfigProvider`.

## GitHub repository (secondary — API truth)

Repo: **https://github.com/tusen-ai/naive-ui**

| Path | Content |
|------|---------|
| `src/{component}/demos/enUS/*.vue` | Demo source |
| `src/{component}/demos/enUS/index.demo-entry.md` | **Full API reference** (markdown) |
| `src/{component}/styles/*.ts` | Theme tokens per component |
| `vue3.md` | v2→v3 migration, v-model renames |
| `demo/` | Site demo app |
| `playground/` | Local dev |

### Fetch API when site is slow

```
https://raw.githubusercontent.com/tusen-ai/naive-ui/main/src/{folder}/demos/enUS/index.demo-entry.md
```

Folder names use kebab-case matching component: `data-table`, `config-provider`, `date-picker`.

### Demo entry workflow

1. User asks for feature (e.g. "DataTable server filter")
2. Open `src/data-table/demos/enUS/index.demo-entry.md` → list demos (`ajax-usage.vue`, `controlled-filter.vue`, …)
3. Open matching `.vue` file in same folder for copy-paste starting point
4. Adapt props to project (TypeScript types from `naive-ui`)

## Community

- [awesome-naive](https://github.com/naive-ui/awesome-naive) — Nuxt module, templates, plugins
- [Discord](https://discord.gg/Pqv7Mev5Dd)
- [xicons](https://www.xicons.org) — icon packs
- [vfonts](https://www.npmjs.com/package/vfonts) — font packages

## Cross-reference map (common doc slugs)

| Topic | docSlug |
|-------|---------|
| Install | `installation` |
| On-demand import | `import-on-demand` |
| SFC usage | `usage-sfc` |
| Theme | `customize-theme` |
| SSR | `ssr` |
| Fonts | `fonts` |
| Internationalization | `i18n` |
| Custom components | `customize-component` |
| Discrete API | `discrete` |

If a slug 404s, search the site sidebar or grep `echarts-doc`-style in repo `demo/pages`.

## Version

Pin `naive-ui` to a stable version in production. Check [CHANGELOG.en-US.md](https://github.com/tusen-ai/naive-ui/blob/main/CHANGELOG.en-US.md) before upgrading.
