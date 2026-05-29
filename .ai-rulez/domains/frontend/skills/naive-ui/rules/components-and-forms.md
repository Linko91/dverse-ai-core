# Components, layout, and forms

Sources: [Form API](https://github.com/tusen-ai/naive-ui/blob/main/src/form/demos/enUS/index.demo-entry.md) · [vue3 migration notes](https://github.com/tusen-ai/naive-ui/blob/main/vue3.md)

## Layout building blocks

| Component | Use |
|-----------|-----|
| `NSpace` | Flex gap between items (`vertical`, `align`, `justify`) |
| `NGrid` / `NGridItem` | Responsive grid (`cols`, `x-gap`, breakpoints from provider) |
| `NLayout`, `NLayoutHeader`, `NLayoutSider`, `NLayoutContent`, `NLayoutFooter` | App shell |
| `NCard` | Grouped content with header/footer slots |
| `NDivider` | Section separator |
| `NScrollbar` | Custom scroll areas |

Example page skeleton:

```vue
<template>
  <NLayout has-sider style="height: 100vh">
    <NLayoutSider bordered collapse-mode="width" :collapsed-width="64" :width="240">
      <NMenu :options="menuOptions" />
    </NLayoutSider>
    <NLayout>
      <NLayoutHeader bordered>
        <NSpace align="center" justify="space-between" style="padding: 0 16px; height: 64px">
          <span>App</span>
          <NButton quaternary circle />
        </NSpace>
      </NLayoutHeader>
      <NLayoutContent content-style="padding: 24px">
        <slot />
      </NLayoutContent>
    </NLayout>
  </NLayout>
</template>
```

## Form pattern (standard)

```vue
<script setup lang="ts">
import { ref } from 'vue'
import { NForm, NFormItem, NInput, NButton } from 'naive-ui'
import type { FormInst, FormRules } from 'naive-ui'

const formRef = ref<FormInst | null>(null)
const model = ref({ email: '', age: null as number | null })

const rules: FormRules = {
  email: [
    { required: true, message: 'Email required', trigger: 'blur' },
    { type: 'email', message: 'Invalid email', trigger: ['blur', 'input'] },
  ],
  age: [
    { required: true, type: 'number', message: 'Age required', trigger: ['blur', 'change'] },
  ],
}

async function submit() {
  await formRef.value?.validate()
  // API call...
}
</script>

<template>
  <NForm ref="formRef" :model="model" :rules="rules" label-placement="top">
    <NFormItem path="email" label="Email">
      <NInput v-model:value="model.email" />
    </NFormItem>
    <NFormItem path="age" label="Age">
      <NInputNumber v-model:value="model.age" />
    </NFormItem>
    <NButton type="primary" @click="submit">Save</NButton>
  </NForm>
</template>
```

Key points:
- `path` on `NFormItem` matches `model` keys
- Rules use [async-validator](https://github.com/yiminghe/async-validator) semantics
- **Numeric fields:** rule must include `type: 'number'`
- `formRef.validate()` / `restoreValidation()` for programmatic control
- `NFormItemGi` = form item + grid item for multi-column forms

## Input family v-model

| Component | Binding |
|-----------|---------|
| `NInput`, `NInputNumber`, `NSelect`, `NDatePicker`, … | `v-model:value` |
| `NCheckbox`, `NSwitch` | `v-model:checked` |
| `NCheckboxGroup`, `NRadioGroup` | `v-model:value` |
| `NTabs` | `v-model:value` (active tab) |
| `NTree`, `NTreeSelect` | `v-model:selected-keys`, `v-model:checked-keys`, `v-model:expanded-keys` |

Events: prefer `on-update:value` over deprecated `on-change`.

## Select / remote options

```vue
<NSelect
  v-model:value="value"
  filterable
  :options="options"
  :loading="loading"
  @search="handleSearch"
/>
```

Options shape: `{ label: string, value: string | number, disabled?: boolean }`.

## Button types

`type`: `default` | `primary` | `info` | `success` | `warning` | `error`  
`ghost`, `dashed`, `text`, `quaternary`, `circle`, `round`, `loading`, `disabled`.

Use `NButtonGroup` for grouped actions.

## Menu + router

```ts
import type { MenuOption } from 'naive-ui'
import { RouterLink } from 'vue-router'

const menuOptions: MenuOption[] = [
  { label: () => h(RouterLink, { to: '/' }, 'Home'), key: 'home' },
  { label: 'Settings', key: 'settings' },
]
```

Menu uses `key` (not `name`) for items. `on-update:value` when selection changes.

## Modal (declarative)

```vue
<NModal v-model:show="show" preset="dialog" title="Confirm" positive-text="OK" negative-text="Cancel"
  @positive-click="onOk" @negative-click="onCancel">
  Content
</NModal>
```

For imperative flows use `useDialog()` — see [feedback-providers.md](feedback-providers.md).

## Popover / tooltip

- Slot `#trigger` (not `#activator`)
- `v-model:show` for controlled visibility

## Performance

- Data components use **virtual scroll** by default where applicable
- Prefer `NPerformantEllipsis` in tables when documented (tradeoffs in DataTable column `ellipsis-component`)
