# DataTable, tree, pagination

Source: [DataTable API](https://github.com/tusen-ai/naive-ui/blob/main/src/data-table/demos/enUS/index.demo-entry.md)

## DataTable basics

```vue
<script setup lang="ts">
import { h } from 'vue'
import { NDataTable, NButton, NTag } from 'naive-ui'
import type { DataTableColumns } from 'naive-ui'

type Row = { id: number; name: string; status: string }

const columns: DataTableColumns<Row> = [
  { title: 'ID', key: 'id', width: 80 },
  { title: 'Name', key: 'name', ellipsis: { tooltip: true } },
  {
    title: 'Status',
    key: 'status',
    render: (row) => h(NTag, { type: row.status === 'ok' ? 'success' : 'warning' }, () => row.status),
  },
  {
    title: 'Actions',
    key: 'actions',
    render: (row) => h(NButton, { size: 'small', onClick: () => edit(row) }, () => 'Edit'),
  },
]

const data: Row[] = [/* rows */]
</script>

<template>
  <NDataTable
    :columns="columns"
    :data="data"
    :row-key="(row) => row.id"
    :pagination="{ pageSize: 10 }"
    bordered
    striped
  />
</template>
```

## Rules

1. **`row-key` is required** when rows have selection, expand, or tree — must be unique.
2. **`columns[].key`** must be unique per column.
3. Use `render(row, index)` for custom cells; return VNodes (`h()` or JSX).
4. **Pagination:** without `remote`, page count comes from `data.length`. With server paging, set `remote` and handle `on-update:page` / `on-update:page-size`.
5. **Filter/sort:** `on-update:filters`, `on-update:sorter`; use controlled mode for server-side tables.

## Server-side (async) table

```vue
<NDataTable
  remote
  :loading="loading"
  :columns="columns"
  :data="data"
  :pagination="pagination"
  @update:page="fetchPage"
  @update:page-size="fetchPageSize"
  @update:sorter="fetchSort"
  @update:filters="fetchFilters"
/>
```

## Selection column

```ts
{ type: 'selection', multiple: true }
// checked-row-keys + on-update:checked-row-keys
```

## Expandable rows

```ts
{ type: 'expand', renderExpand: (row) => h(DetailPanel, { row }) }
```

## Tree data

- Nested `children` on rows (configurable `children-key`)
- `default-expand-all`, `expanded-row-keys`, `on-update:expanded-keys`
- `on-load` for async children

## Virtual scroll

For large datasets:

```vue
<NDataTable
  virtual-scroll
  :max-height="480"
  :columns="columns"
  :data="bigData"
  :row-key="(r) => r.id"
/>
```

For horizontal virtual: `virtual-scroll-x` + column `width` on every column + `scroll-x` — see official `virtual-x` demo.

## Export

`tableRef.downloadCsv({ fileName: 'export.csv' })` — expose ref via `ref` on `NDataTable`.

## Related components

| Component | When |
|-----------|------|
| `NTable` | Simple HTML table without data features |
| `NPagination` | Standalone pager |
| `NTree` / `NTreeSelect` | Hierarchical pickers |
| `NList` | Feed / log style lists |
| `NDescriptions` | Read-only field grids |

## Tree (standalone)

```vue
<NTree
  block-line
  :data="treeData"
  key-field="key"
  label-field="label"
  children-field="children"
  v-model:selected-keys="selected"
  v-model:expanded-keys="expanded"
  selectable
/>
```

Keys must be unique strings (or numbers per API).
