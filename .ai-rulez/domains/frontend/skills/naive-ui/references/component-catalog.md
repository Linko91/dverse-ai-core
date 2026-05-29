# Naive UI component catalog

90+ tree-shakable components. Official browse: https://www.naiveui.com/en-US/os-theme/components/button (sidebar lists all).

Component slug = URL path segment (`data-table`, `date-picker`). GitHub folder matches.

## General & layout

| Component | Slug | Notes |
|-----------|------|-------|
| `NConfigProvider` | `config-provider` | Theme, locale, overrides |
| `NGlobalStyle` | `global-style` | Global CSS with theme |
| `NEl` | `element` | Polymorphic element |
| `NAffix` | `affix` | Fixed on scroll (`listen-to`) |
| `NAnchor` | `anchor` | In-page anchors |
| `NBackTop` | `back-top` | Scroll to top |
| `NDivider` | `divider` | |
| `NGradientText` | `gradient-text` | |
| `NIcon` | `icon` | Wraps xicons component |
| `NSpace` | `space` | Flex gap layout |
| `NLayout` family | `layout` | Header/sider/content/footer |
| `NGrid` / `NGridItem` | `grid` | Responsive grid |
| `NScrollbar` | `scrollbar` | |

## Typography

`NA`, `NBlockquote`, `NH1`–`NH6`, `NHr`, `NLi`, `NOl`, `NP`, `NText`, `NUl`, `NCode`, `NEllipsis`, `NPerformantEllipsis`

## Button & input

| Component | Slug |
|-----------|------|
| `NButton` | `button` |
| `NButtonGroup` | `button-group` |
| `NInput` | `input` |
| `NInputNumber` | `input-number` |
| `NInputGroup` | `input-group` |
| `NAutoComplete` | `auto-complete` |
| `NMention` | `mention` |
| `NDynamicInput` | `dynamic-input` |
| `NDynamicTags` | `dynamic-tags` |
| `NSelect` | `select` |
| `NCascader` | `cascader` |
| `NColorPicker` | `color-picker` |
| `NDatePicker` | `date-picker` |
| `NTimePicker` | `time-picker` |
| `NCheckbox` / `NCheckboxGroup` | `checkbox` |
| `NRadio` / `NRadioGroup` | `radio` |
| `NSwitch` | `switch` |
| `NRate` | `rate` |
| `NSlider` | `slider` |
| `NTransfer` | `transfer` |
| `NUpload` | `upload` |
| `NForm` / `NFormItem` / `NFormItemGi` | `form` |

## Data display

| Component | Slug |
|-----------|------|
| `NDataTable` | `data-table` |
| `NTable` | `table` |
| `NTag` / `NDynamicTags` | `tag` |
| `NTree` | `tree` |
| `NTreeSelect` | `tree-select` |
| `NList` | `list` |
| `NDescriptions` | `descriptions` |
| `NStatistic` | `statistic` |
| `NTimeline` | `timeline` |
| `NCalendar` | `calendar` |
| `NImage` | `image` |
| `NCarousel` | `carousel` |
| `NEmpty` | `empty` |
| `NThing` | `thing` |
| `NTime` | `time` |
| `NCountdown` | `countdown` |
| `NNumberAnimation` | `number-animation` |
| `NEquation` | `equation` (KaTeX) |

## Navigation & feedback

| Component | Slug |
|-----------|------|
| `NMenu` | `menu` |
| `NBreadcrumb` | `breadcrumb` |
| `NDropdown` | `dropdown` |
| `NPagination` | `pagination` |
| `NSteps` | `steps` |
| `NTabs` | `tabs` |
| `NAlert` | `alert` |
| `NBadge` | `badge` |
| `NCard` | `card` |
| `NCollapse` | `collapse` |
| `NPopover` | `popover` |
| `NPopconfirm` | `popconfirm` |
| `NPopselect` | `popselect` |
| `NTooltip` | `tooltip` |
| `NModal` | `modal` |
| `NDrawer` | `drawer` |
| `NResult` | `result` |
| `NSpin` | `spin` |
| `NProgress` | `progress` |
| `NSkeleton` | `skeleton` |
| `NLog` | `log` |

## Providers (no visual — wrap app)

`NMessageProvider`, `NDialogProvider`, `NNotificationProvider`, `NLoadingBarProvider`, `NModalProvider`

## Charts & misc

`NChart` (if enabled in version — check docs), `NWatermark`, `NFloatButton`, `NHeatmap` — verify on site for your version.

## Discrete / composables

Not components — `createDiscreteApi`, `useMessage`, `useDialog`, `useNotification`, `useLoadingBar`, `useModal`, `useOsTheme`, `useThemeVars`

## Picking the right component

| Need | Use |
|------|-----|
| Spreadsheet-like grid | `NDataTable` |
| Simple static table | `NTable` |
| File upload | `NUpload` |
| Confirm action | `useDialog` or `NPopconfirm` |
| Toast | `useMessage` |
| Side panel | `NDrawer` |
| Full-screen overlay form | `NModal` |
| App sidebar nav | `NMenu` + layout |
| Settings form | `NForm` + inputs |
