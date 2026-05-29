# Message, dialog, notification, loading bar

Sources: [Message](https://github.com/tusen-ai/naive-ui/blob/main/src/message/demos/enUS/index.demo-entry.md) · [Dialog](https://github.com/tusen-ai/naive-ui/blob/main/src/dialog/demos/enUS/index.demo-entry.md) · [Discrete API](https://github.com/tusen-ai/naive-ui/blob/main/src/discrete/demos/enUS/index.demo-entry.md)

## Architecture

Imperative APIs require a **provider** component ancestor:

| API | Provider | Hook |
|-----|----------|------|
| Message | `NMessageProvider` | `useMessage()` |
| Dialog | `NDialogProvider` | `useDialog()` |
| Notification | `NNotificationProvider` | `useNotification()` |
| Loading bar | `NLoadingBarProvider` | `useLoadingBar()` |
| Modal | `NModalProvider` | `useModal()` |

Call hooks only inside `setup()` of components rendered **under** the provider.

## Message

```vue
<script setup lang="ts">
import { useMessage } from 'naive-ui'

const message = useMessage()

function save() {
  message.loading('Saving…', { duration: 0 })
  // message.destroyAll() or reactive.destroy()
  message.success('Saved')
  message.error('Failed')
}
</script>
```

Provider props: `placement`, `max`, `duration`, `closable`, `keep-alive-on-hover`.

## Dialog

```vue
<script setup lang="ts">
import { useDialog } from 'naive-ui'

const dialog = useDialog()

function confirmDelete() {
  dialog.warning({
    title: 'Delete?',
    content: 'This cannot be undone.',
    positiveText: 'Delete',
    negativeText: 'Cancel',
    onPositiveClick: async () => {
      await api.delete()
      return true // close dialog
    },
  })
}
</script>
```

Returning `false` from `onPositiveClick` / `onNegativeClick` / `onClose` prevents closing.

Types: `dialog.info`, `success`, `warning`, `error`, `create`.

## Notification

```ts
const notification = useNotification()
notification.success({ title: 'Done', content: 'Record created', duration: 3000 })
```

Placement and max count configured on `NNotificationProvider`.

## Loading bar (top progress)

```ts
const loadingBar = useLoadingBar()
loadingBar.start()
loadingBar.finish()
loadingBar.error()
```

Often used in router `beforeEach` / `afterEach`.

## Discrete API (outside setup)

When you must call from non-Vue context (axios interceptor, Pinia action without setup):

```ts
import { createDiscreteApi } from 'naive-ui'
import { darkTheme } from 'naive-ui'

const { message, dialog, notification, loadingBar } = createDiscreteApi(
  ['message', 'dialog', 'notification', 'loadingBar'],
  {
    configProviderProps: { theme: darkTheme },
  },
)

export { message, dialog }
```

Caveats (from official docs):
- **Do not** call `createDiscreteApi` inside `setup()`
- Discrete API does **not** inherit app's `NConfigProvider` — pass `configProviderProps` manually
- Avoid mixing discrete API and provider-based API for the same surface

## Anti-patterns

| Wrong | Right |
|-------|-------|
| `useMessage()` in `main.ts` without provider | Wrap app with `NMessageProvider` or discrete API |
| Multiple conflicting message systems | One provider tree or discrete only |
| Forgetting `return true` after async dialog action | Return `false` to keep open on validation failure |
