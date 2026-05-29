# v-model and event patterns (Vue 3)

Derived from [vue3.md migration](https://github.com/tusen-ai/naive-ui/blob/main/vue3.md). Naive UI uses **explicit `v-model` modifiers** and **`on-update:*`** events.

## General rule

| Old (avoid) | Current |
|-------------|---------|
| `v-model` on inputs | `v-model:value` |
| `on-change` | `on-update:value` (or specific field) |
| `on-show` / `on-hide` | `on-update:show` |
| Menu `name` | `key` |
| Dropdown option `value` | `key` |

## By component

| Component | v-model | Notes |
|-----------|---------|-------|
| Input, Select, AutoComplete, DatePicker, TimePicker, InputNumber, Cascader, Transfer, DynamicInput, DynamicTags, Popselect, Slider, Mention | `v-model:value` | |
| Checkbox, Switch, Tag (checkable) | `v-model:checked` | |
| CheckboxGroup, RadioGroup | `v-model:value` | Values are `string` or `null` |
| Collapse | `v-model:expanded-names` | |
| Tabs | `v-model:value` | Active tab name |
| Tree | `v-model:selected-keys`, `v-model:checked-keys`, `v-model:expanded-keys` | |
| Modal, Drawer | `v-model:show` | |
| Popover | `v-model:show` | Trigger slot: `#trigger` |
| DataTable | `v-model:checked-row-keys`, `v-model:expanded-row-keys` | Plus pagination/filter/sorter via `on-update:*` |
| Pagination | page via `on-update:page`, size via `on-update:page-size` | |

## DataTable controlled state

```vue
<NDataTable
  v-model:checked-row-keys="checkedKeys"
  :pagination="pagination"
  @update:page="page = $event"
  @update:page-size="pageSize = $event"
  @update:sorter="handleSorter"
  @update:filters="handleFilters"
/>
```

## Dialog / drawer visibility

```vue
<NModal v-model:show="visible" />
<NDrawer v-model:show="drawerVisible" />
```

## Form model (separate from v-model on form)

`NForm` uses `:model="object"` — children bind fields via `v-model:value` on inputs matching `NFormItem` `path`.

## TypeScript

Import component prop types from `naive-ui`:

```ts
import type { SelectOption, DataTableColumns, FormRules } from 'naive-ui'
```

Use `FormInst` for form ref, `DataTableInst` for table ref methods (`downloadCsv`, `scrollTo`, …).
