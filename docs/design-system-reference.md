# Design System Reference

- **Generated:** 2026-12-01
- **MCP server:** `zui` (serverInfo name `zui-mcp`, serverInfo version `0.0.1`), `https://dot-ui-mcp-50047012895.development.catalystappsail.in/mcp`
- **Package versions used:** Not retrievable. None of `@zui/components-react`, `@zui/view-react`, `@zui/behaviour`, `@zui/behaviour-react`, `@zui/config`, `@zui/css` is installed in this environment (the repository is empty and the `@zui` registry is not reachable), so no installed version could be read and no name could be confirmed against a package.
- **What the server states about versions (not installed versions):** `guide/installation` says the packages are temporary pre-releases published under the tag `temp`; `@zui/view` and `@zui/view-*` are `1.0.0-temp.N`, the other packages `0.1.0-temp.N`. `guide/migrate` says "`@temp`, up to `1.0.0-temp.17`".
- **Sources:** the `zui` MCP server only (tools `zui_get`, `zui_search`, `zui_theme`). Package confirmation: not done (see above). Where a value is not served by the server, this file says "Not documented".

## 1. Overview

zui is an internal component library: React is the validated target and Vue, Svelte, Angular, plain HTML and web components are generated from the same anatomy (`guide/components`). Components come in four tiers: primitives, molecules, organisms and patterns. Tokens are CSS variables named `--dot-*`.

How the packages relate (from `guide/behaviour` and `guide/installation`):

| Package | Role as documented |
|---|---|
| `@zui/view-react` | The components for React: markup and props, no state of its own. Holds no CSS. |
| `@zui/css` | All styles and tokens as CSS; `@zui/css/nxt.css` is the design system. |
| `@zui/behaviour` | Framework-free state machines: generic behaviours and one recipe per ready component. |
| `@zui/behaviour-react` | The glue between a recipe and React (hooks, `bind`). |
| `@zui/components-react` | Ready components: each view bound to its recipe, with the config of the nearest `DotProvider`. Re-exports every view; the plain view is at `@zui/components-react/view`. |
| `@zui/config` | Listed as a peer of ready components. Its own content is Not documented by the server. The `DotProvider` config is described as giving defaults for props, `classNames`, `styles`, `slotProps`, `slots`, strings, an icons map, the layer root, language and direction, and behaviour options. |

Rules the server states: one `DotProvider` at the root; customize in the order props, `Flex` layout, theme tokens, `classNames`/`styles` on parts, inline `style` last; never import another UI library (`mcp/rules`).

## 2. Components

Source for every entry: `zui_get` with `detail: "full"`, framework `react`. The server returns 117 components. "States" lists the props the server groups as state, plus the `data-dot-*` flags it documents. "Usage rules / accessibility" quotes the server's `Needs`, `Guarantees` and `Does not do` lists, which the server labels as "extra words from the maintainers, not a promise". "Related components" lists only other component names that appear in that component's own description or prop text; otherwise "Not documented". Enum lists longer than 14 values (for example `icon`) are not reproduced.

| Component | Tier |
|---|---|
| `Accordion` | molecule |
| `AlertDialog` | organism |
| `AppShell` | pattern |
| `AttachmentGroup` | molecule |
| `AttachmentThumbnail` | molecule |
| `Avatar` | primitive |
| `AvatarGroup` | molecule |
| `AvatarItem` | molecule |
| `Backdrop` | primitive |
| `Badge` | primitive |
| `Band` | primitive |
| `Banner` | molecule |
| `Board` | pattern |
| `Box` | primitive |
| `Breadcrumb` | molecule |
| `BulkActionBar` | pattern |
| `Button` | primitive |
| `ButtonGroup` | molecule |
| `Calendar` | molecule |
| `Card` | molecule |
| `Cascader` | organism |
| `Checkbox` | primitive |
| `CheckboxGroup` | molecule |
| `Chip` | molecule |
| `Code` | primitive |
| `CodeBlock` | molecule |
| `ColumnManager` | pattern |
| `Combobox` | organism |
| `CommandPalette` | pattern |
| `CommentThread` | organism |
| `ControlShell` | primitive |
| `Conversation` | pattern |
| `CopyButton` | molecule |
| `DataList` | organism |
| `DataTableToolbar` | pattern |
| `DatePicker` | organism |
| `Dialog` | organism |
| `Divider` | primitive |
| `DotProvider` | primitive |
| `DropIndicator` | primitive |
| `EmptyState` | molecule |
| `EntityPicker` | pattern |
| `ErrorText` | primitive |
| `FieldLabel` | primitive |
| `FieldWrapper` | primitive |
| `Fieldset` | molecule |
| `FilterBuilder` | pattern |
| `FilterPanel` | pattern |
| `Flex` | primitive |
| `FlexItem` | primitive |
| `Grid` | primitive |
| `GridItem` | primitive |
| `HelperText` | primitive |
| `Highlight` | molecule |
| `HoverCard` | molecule |
| `Icon` | primitive |
| `IconButton` | primitive |
| `Image` | primitive |
| `InlineEdit` | molecule |
| `Input` | primitive |
| `ItemCard` | molecule |
| `Kanban` | pattern |
| `Kbd` | primitive |
| `KbdGroup` | molecule |
| `Link` | primitive |
| `ListItem` | molecule |
| `Listbox` | molecule |
| `Menu` | molecule |
| `Message` | molecule |
| `MetaList` | molecule |
| `Meter` | primitive |
| `NotificationCenter` | pattern |
| `NumberField` | molecule |
| `PageHeader` | pattern |
| `Pagination` | molecule |
| `Panel` | organism |
| `Popover` | molecule |
| `Pressable` | primitive |
| `ProfileCard` | molecule |
| `Progress` | primitive |
| `Radio` | primitive |
| `RadioGroup` | molecule |
| `Rating` | primitive |
| `RecordItem` | molecule |
| `RecordList` | organism |
| `Repeater` | pattern |
| `ScrollArea` | primitive |
| `Segment` | molecule |
| `Select` | organism |
| `SideNav` | organism |
| `Skeleton` | primitive |
| `Slider` | molecule |
| `Spinner` | primitive |
| `SplitButton` | organism |
| `Splitter` | molecule |
| `Stat` | molecule |
| `Stepper` | molecule |
| `Surface` | primitive |
| `Switch` | primitive |
| `Table` | organism |
| `Tabs` | molecule |
| `TagInput` | molecule |
| `Textarea` | primitive |
| `TimeField` | molecule |
| `Timeline` | molecule |
| `Toast` | molecule |
| `ToastRegion` | molecule |
| `ToggleButton` | primitive |
| `ToggleButtonGroup` | molecule |
| `Toolbar` | molecule |
| `Tooltip` | molecule |
| `Tree` | organism |
| `Typography` | primitive |
| `UploadField` | molecule |
| `ViewSwitcher` | pattern |
| `VisuallyHidden` | primitive |
| `Wizard` | pattern |

### Accordion

- **Import:** `import { Accordion } from "@zui/view-react"`; ready: `import { Accordion } from "@zui/components-react"` (recipe `disclosure`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A list of entries, each a heading with a button that opens and closes its panel.
- **Variants and options:** `variant` `default` | `contained` | `separated` | `solid` [default "default"]; `size` `sm` | `md` [default "md"]; `indicatorPlacement` `start` | `end` [default "end"]; `id` (string)
- **Content and text props:** `headingLevel` `1` | `2` | `3` | `4` | `5` | `6` [default "3"]
- **States:** props `value` (list of string); `isDisabled` (boolean); flags written: `data-dot-disabled`, `data-dot-expanded`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, item, event }
- **Ready component:** change callbacks: onValueChange: toggle. Extra props: defaultValue, isCollapsible, isMultiple, stateReducer.
- **Usage rules / accessibility:** Needs: one of id | Does not do: keyboard: Tab, Enter and Space are native on the button; Up, Down, Home and End are the host's (AccordionHost); holding the open state: the app keeps value; single-open: the app decides which values to keep; uncontrolled use: there is no defaultValue, it is always controlled; +2 more
- **Related components:** Not documented

### AlertDialog

- **Import:** `import { AlertDialog } from "@zui/view-react"`; ready: `import { AlertDialog } from "@zui/components-react"` (recipe `alertDialog`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A modal message that needs an answer before the user goes on, such as confirming a delete.
- **Variants and options:** `id` (string); `size` `sm` | `md` [default "sm"]; `tone` `danger` | `warning` | `info` [default "info"]
- **Content and text props:** `icon` 680 values (list not reproduced here; read it with zui_get); `titleText` (string); `descriptionText` (string); `confirmText` (string); `cancelText` (string); `children`
- **States:** props `isOpen` (boolean); `isClosing` (boolean); `isContained` (boolean); `isConfirming` (boolean); flags written: `data-dot-open`, `data-dot-closing`, `data-dot-loading`, `data-dot-confirming`
- **Callbacks:** `onConfirm` { event }; `onCancel` { event }
- **Ready component:** Extra props: closeOnConfirm, closeOnEscape, defaultOpen, dismissOnOutsidePress, exitDuration, initialFocus, isModal, portalContainer, presenceStateReducer, stateReducer, onOpenChange, trigger.
- **Usage rules / accessibility:** Guarantees (maintainer notes): the surface is role alertdialog and modal (from Panel isAlert); with an id, the title names it and the description describes it; no built-in text: every label and title is a prop | Does not do: holding state: the app keeps isOpen and isConfirming; focusing the least destructive button when it opens, trapping focus or returning it; closing on Escape; locking page scroll; +1 more
- **Related components:** named in its documentation: `Panel`

### AppShell

- **Import:** `import { AppShell } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: pattern
- **Purpose:** The page frame: header, side navigation, main area, side panel and footer.
- **Variants and options:** `navMode` `side` | `overlay` [default "side"]; `navWidth` `narrow` | `medium` | `wide` [default "medium"]; `asideWidth` `narrow` | `medium` | `wide` [default "medium"]; `padding` `none` | `sm` | `md` | `lg` [default "md"]; `isHeaderSticky` (boolean) [default true]
- **Content and text props:** `headerContent`; `navContent`; `asideContent`; `footerContent`; `children`; `asideLabel` (string)
- **States:** props `isNavCollapsed` (boolean); `isNavOpen` (boolean); flags written: `data-dot-collapsed`, `data-dot-open`, `data-dot-nav-collapsed`, `data-dot-nav-open`, `data-dot-sticky`
- **Callbacks:** `onNavOpenChange (pairs with isNavOpen)` { isNavOpen, reason, event }
- **Usage rules / accessibility:** Does not do: measuring the screen: set navMode to overlay under your breakpoint; drawing navigation: put a SideNav in navContent; closing the overlay with Escape or trapping focus: the app does that; routing or scroll restoration
- **Related components:** named in its documentation: `SideNav`

### AttachmentGroup

- **Import:** `import { AttachmentGroup } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A named group that lays a set of AttachmentThumbnail tiles out in a row or a stack, for example the files waiting under a chat box or the files of a ticket.
- **Variants and options:** `orientation` `horizontal` | `vertical` [default "horizontal"]; `spacing` `sm` | `md` | `lg` [default "md"]
- **Content and text props:** `children`
- **States:** props `isWrapped` (boolean); flags written: `data-dot-wrapped`
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby | Guarantees (maintainer notes): the root is a group named by aria-label or aria-labelledby | Does not do: scrolling, snapping or fading the row; moving focus between tiles; holding state
- **Related components:** named in its documentation: `AttachmentThumbnail`

### AttachmentThumbnail

- **Import:** `import { AttachmentThumbnail } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A small tile for one file: a thumbnail or a file type badge, the file name, its size, and optional open, download and remove buttons with upload progress and failure words.
- **Variants and options:** `status` `idle` | `uploading` | `processing` | `ready` | `failed` [default "ready"]; `size` `xs` | `sm` | `md` | `lg` [default "md"]; `orientation` `vertical` | `horizontal` [default "vertical"]; `pressArea` `name` | `tile` [default "name"]
- **Content and text props:** `fileSize` (string); `fileType` (string); `src` (string); `loadingContent`; `progressLabel` (string); `errorText` (string); `removeLabel` (string); `downloadLabel` (string)
- **States:** props `loadingStatus` `idle` | `loading` | `loaded` | `error`; `progress` (number); `isSelected` (boolean); `isDisabled` (boolean); `canOpen` (boolean); `canDownload` (boolean); `canRemove` (boolean); flags written: `data-dot-selected`, `data-dot-disabled`
- **Callbacks:** `onOpen` { event }; `onDownload` { event }; `onRemove` { event }; `onLoadingStatusChange (pairs with loadingStatus)` { loadingStatus, reason, event }
- **Usage rules / accessibility:** Needs: one of removeLabel; one of downloadLabel; one of progressLabel | Guarantees (maintainer notes): the group is named by fileName and every button by its label with {fileName} filled in | Does not do: uploading, opening or downloading a file; tracking whether the preview loaded; selecting itself; formatting the file size; +1 more
- **Related components:** named in its documentation: `Skeleton`

### Avatar

- **Import:** `import { Avatar } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A small picture or set of initials that stands for a person or a thing.
- **Variants and options:** `name` (string); `size` `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl` | `5xl` | `6xl` [default "3xl"]; `shape` `circle` | `square` [default "circle"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "neutral"]; `presence` `online` | `away` | `busy` | `offline`; `badgeTone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "accent"]; `badgeSize` `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl` | `5xl` | `6xl` [default "xl"]; `badgePlacement` `block-start-inline-start` | `block-start-inline-end` | `block-end-inline-start` | `block-end-inline-end` [default "block-start-inline-end"]; `statusPlacement` `block-start-inline-start` | `block-start-inline-end` | `block-end-inline-start` | `block-end-inline-end` [default "block-end-inline-end"]
- **Content and text props:** `src` (string); `alt` (string); `fallbackText` (string); `statusContent`; `statusLabel` (string); `fallbackIcon` 680 values (list not reproduced here; read it with zui_get) [default "user"]; `badgeIcon` 680 values (list not reproduced here; read it with zui_get); `badgeLabel` (string)
- **States:** props `loadingStatus` `idle` | `loading` | `loaded` | `error`
- **Callbacks:** `onLoadingStatusChange (pairs with loadingStatus)` { loadingStatus, reason, event }
- **Usage rules / accessibility:** Needs: one of statusLabel, statusContent | Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable.; the status dot has a text label, not only a colour; the icon badge is hidden from assistive tech unless badgeLabel names it | Does not do: being a button (no keyboard action or button role); grouping or stacking avatars; loading the picture itself or holding the loading state
- **Related components:** named in its documentation: `Icon`, `Image`

### AvatarGroup

- **Import:** `import { AvatarGroup } from "@zui/view-react"`; ready: `import { AvatarGroup } from "@zui/components-react"` (recipe `avatarGroup`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A row of overlapping faces with a +N button for the people who do not fit.
- **Variants and options:** `size` `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` [default "3xl"]; `shape` `circle` | `square` [default "circle"]; `spacing` `sm` | `md` | `lg` [default "md"]; `anchorX` (number); `offset` `none` | `xs` | `sm` | `md` | `lg`; `anchorY` (number); `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom"]; `id` (string)
- **Content and text props:** `overflowText` (string); `overflowLabel` (string); `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string); `overflowContent`
- **States:** props `maxVisible` (number); `total` (number); `isOpen` (boolean); flags written: `data-dot-open`
- **Callbacks:** `onBack` { event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Ready component:** change callbacks: onOpenChange: trigger, escape, outside, close, swipe. Extra props: defaultOpen, dismissOnFocusOut, dismissOnOutsidePress, exitDuration, initialFocus, isModal, portalContainer, presenceStateReducer, stateReducer.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of overflowLabel | Does not do: opening, closing or placing the hidden-people layer; holding state
- **Related components:** named in its documentation: `Avatar`, `AvatarItem`, `DotProvider`, `HoverCard`, `Popover`, `Tooltip`

### AvatarItem

- **Import:** `import { AvatarItem } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** An avatar next to a name, an optional second line and optional end content.
- **Variants and options:** `name` (string); `size` `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl` | `5xl` | `6xl` [default "3xl"]; `presence` `online` | `away` | `busy` | `offline`
- **Content and text props:** `description` (string); `descriptionContent`; `src` (string); `statusContent`; `statusLabel` (string)
- **States:** Not documented
- **Usage rules / accessibility:** Guarantees (maintainer notes): the row is not focusable and has no role of its own | Does not do: being clickable or selectable; holding state
- **Related components:** named in its documentation: `Avatar`

### Backdrop

- **Import:** `import { Backdrop } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** The dimmed overlay behind a dialog, drawer or menu: a layer fixed over the whole viewport that dims the page and takes the click.
- **Variants and options:** `isDimmed` (boolean) [default true]
- **States:** props `isOpen` (boolean) [default true]; flags written: `data-dot-open`, `data-dot-dimmed`
- **Callbacks:** `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Usage rules / accessibility:** Guarantees (maintainer notes): the layer is decorative: aria-hidden, no role, no name, not focusable | Does not do: holding state: the app keeps isOpen; closing on Escape; trapping or moving focus; locking page scroll; +1 more
- **Related components:** Not documented

### Badge

- **Import:** `import { Badge } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A small label that shows a status or a count.
- **Variants and options:** `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "neutral"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `soft` | `solid` | `outline` | `ghost` [default "soft"]
- **Content and text props:** `children`
- **States:** props `hasDot` (boolean)
- **Usage rules / accessibility:** Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable.; the status dot is hidden from assistive tech | Does not do: being a button (no keyboard action or button role); counting
- **Related components:** Not documented

### Band

- **Import:** `import { Band } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A horizontal strip across the top of the content, with a start region and an end region.
- **Variants and options:** `variant` `global` | `primary` | `secondary` [default "primary"]; `isSticky` (boolean); `border` `none` | `block-start` | `end` | `block-end` | `start` | `all` [default "block-end"]
- **States:** no state props; flags written: `data-dot-sticky`
- **Usage rules / accessibility:** Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable. | Does not do: choosing the rule colour (a token does); holding state
- **Related components:** Not documented

### Banner

- **Import:** `import { Banner } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A message bar that tells the user something about the page or a task, for example a saved change or a problem to fix.
- **Variants and options:** `tone` `info` | `success` | `warning` | `danger` | `neutral` | `accent`; `variant` `banner` | `section` | `inline`; `closeIconLabel` (string); `actionLabel` (string)
- **Content and text props:** `title` (string); `description` (string); `iconLabel` (string)
- **States:** Not documented
- **Callbacks:** `onAction` { event }; `onRemove` { event }
- **Usage rules / accessibility:** Does not do: removing itself; timers or auto-hide; positioning on the page
- **Related components:** Not documented

### Board

- **Import:** `import { Board } from "@zui/view-react"`; ready: `import { Board } from "@zui/components-react"` (recipe `board`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A board of columns, or lanes when vertical, each with a title, a count, buttons, status rows and the items the app draws.
- **Variants and options:** `orientation` `horizontal` | `vertical` [default "horizontal"]; `connectorShape` `elbow` | `straight` | `curve` [default "elbow"]; `columnWidth` `narrow` | `medium` | `wide` [default "medium"]; `density` `compact` | `default` [default "default"]; `id` (string)
- **Content and text props:** `value` (list of string); `highlightedValue` (string); `addLabel` (string); `collapseLabel` (string); `emptyText` (string); `loadingText` (string); `errorText` (string); `retryText` (string); `statusLabel` (string); `draggedValue` (string); `dropTargetValue` (string)
- **States:** props `hasConnectors` (boolean); `isDisabled` (boolean); `isReadOnly` (boolean); `canAdd` (boolean); `isCollapsible` (boolean); `dropIndex` (number); `dropOffset` (number); flags written: `data-dot-disabled`, `data-dot-readonly`, `data-dot-collapsed`, `data-dot-loading`, `data-dot-empty`, `data-dot-dragging`, `data-dot-drop-target`, `data-dot-open`
- **Callbacks:** `onAdd` { value, event }; `onToggle` { value, isCollapsed, event }; `onRetry` { value, event }
- **Ready component:** change callbacks: onHighlightedValueChange: no reason list; onValueChange: no reason list. Extra props: announceStateReducer, columnTitleText, defaultHighlightedValue, defaultValue, load, loadText, locale, stateReducer, typeaheadTimeout, onLoadError.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of addLabel; one of collapseLabel | Guarantees (maintainer notes): connectors and the drop line are hidden from assistive tech; the open item is marked by the app's items, for example with aria-current; the collapse button says aria-expanded and aria-controls the column body | Does not do: opening items or loading columns (the ready Board does); measuring the connector geometry (the ready Board does; the view takes numbers); moving items between columns (the ready Kanban does); drawing the items (use any component, for example ItemCard); +1 more
- **Related components:** Not documented

### Box

- **Import:** `import { Box } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A plain wrapper that sets space, size, background, border, corner radius and shadow around its children.
- **Variants and options:** `padding` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `paddingInline` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `paddingBlock` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `paddingBlockStart` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `paddingBlockEnd` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `paddingStart` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `paddingEnd` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `margin` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `marginInline` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `marginBlock` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `marginBlockStart` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `marginBlockEnd` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `marginStart` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `marginEnd` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `width` `auto` | `full`; `height` `auto` | `full`; `background` `none` | `canvas` | `subtle` | `muted` | `surface` | `surface-raised` | `inverse` | `overlay`; `borderColor` `none` | `subtle` | `default` | `strong` | `accent`; `border` `none` | `solid`; `borderBlockStart` `none` | `solid`; `borderBlockEnd` `none` | `solid`; `borderStart` `none` | `solid`; `borderEnd` `none` | `solid`; `radius` `none` | `chip` | `control` | `card` | `dialog` | `pill`; `shadow` `xs` | `sm` | `md` | `lg` | `xl`; `display` `block` | `inline` | `inline-block` | `contents` | `none`; `overflow` `visible` | `hidden` | `auto`; `position` `static` | `relative` | `absolute` | `sticky`; `inset` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `insetBlockStart` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `insetBlockEnd` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `insetStart` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `insetEnd` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`; `minWidth` `auto` | `full` | `xs` | `sm` | `md` | `lg` | `xl`; `maxWidth` `auto` | `full` | `xs` | `sm` | `md` | `lg` | `xl`; `minHeight` `auto` | `full` | `xs` | `sm` | `md` | `lg` | `xl`; `maxHeight` `auto` | `full` | `xs` | `sm` | `md` | `lg` | `xl`; `hasBrowserStyle` (boolean)
- **Content and text props:** `children`
- **States:** no state props; flags written: `data-dot-browser-style`
- **Usage rules / accessibility:** Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable.; a ul or ol gets role list while the browser style is reset, because some browsers drop the list role of a list with no bullets; a role the owning component writes wins | Does not do: laying out its children (use Flex inside); a card look with default border, radius and background (use Surface); holding state; a border on a fieldset when hasBrowserStyle is set: the box border model stays, so the fieldset keeps no browser border; +1 more
- **Related components:** named in its documentation: `Flex`, `ListItem`, `Surface`, `Typography`

### Breadcrumb

- **Import:** `import { Breadcrumb } from "@zui/view-react"`; ready: `import { Breadcrumb } from "@zui/components-react"` (recipe `breadcrumb`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A trail of places that shows where the user is in a deep structure and lets them go back up.
- **Variants and options:** `separator` `slash` | `dash` | `chevron` [default "slash"]; `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `offset` `none` | `xs` | `sm` | `md` | `lg`; `id` (string)
- **Content and text props:** `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string); `overflowLabel` (string)
- **States:** props `value` (string); `maxVisible` (number); `visibleStart` (number) [default 1]; `visibleEnd` (number) [default 2]; `isExpanded` (boolean); `openMenuValue` (string); flags written: `data-dot-expanded`, `data-dot-disabled`, `data-dot-current`, `data-dot-open`
- **Callbacks:** `onBack` { event }; `onValueChange (pairs with value)` { value, reason, event }; `onExpandedChange (pairs with isExpanded)` { isExpanded, reason, hiddenCount, firstHiddenValue, event }; `onOpenMenuValueChange (pairs with openMenuValue)` { openMenuValue, reason, event }
- **Ready component:** change callbacks: onValueChange: item, select; onExpandedChange: trigger; onOpenMenuValueChange: trigger, select, item, escape, outside, swipe, close. Extra props: autoCollapse, defaultExpanded, defaultOpenMenuValue, openMenuStateReducer, stateReducer.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of overflowLabel | Does not do: holding state: the app keeps isExpanded and openMenuValue; keyboard navigation inside a crumb menu or moving focus after expand: the host's; measuring the width or hiding crumbs by breakpoint
- **Related components:** named in its documentation: `Divider`, `DotProvider`, `HoverCard`, `Menu`, `Popover`, `Tooltip`

### BulkActionBar

- **Import:** `import { BulkActionBar } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: pattern
- **Purpose:** A floating bar that shows while rows are selected: the selection count, an optional select-all action, the app's actions and a clear button.
- **Variants and options:** `position` `sticky` | `fixed` | `static` [default "sticky"]; `size` `sm` | `md` [default "md"]; `id` (string)
- **Content and text props:** `countText` (string); `selectAllText` (string); `clearLabel` (string); `children`
- **States:** props `selectedTotal` (number); `total` (number); `isOpen` (boolean); flags written: `data-dot-open`
- **Callbacks:** `onClear` { event }; `onSelectAll` { event }
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of clearLabel | Does not do: keeping the selection: the app does; moving focus into the bar when it opens
- **Related components:** Not documented

### Button

- **Import:** `import { Button } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A button with variant, size, tone and shape, optional start and end content, and a loading state.
- **Variants and options:** `variant` `solid` | `soft` | `outline` | `ghost` | `link` [default "outline"]; `size` `xs` | `sm` | `md` | `lg` [default "md"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `shape` `rounded` | `pill` [default "rounded"]; `width` `auto` | `full` [default "auto"]; `loadingPlacement` `start` | `end` | `overlay` [default "overlay"]; `type` `button` | `submit` | `reset` [default "button"]; `elementKind` `button` | `link` | `other`
- **Content and text props:** `loadingLabel` (string); `children`
- **States:** props `isDisabled` (boolean); `isLoading` (boolean); flags written: `data-dot-disabled`, `data-dot-loading`
- **Usage rules / accessibility:** Guarantees (maintainer notes): it is a native button: it stays focusable while loading, and type defaults to button so it never submits a form by accident; the start and end content are hidden from assistive tech; the spinner has a name only when loadingLabel is set; otherwise it is hidden and aria-busy carries the state | Does not do: submitting or resetting a form itself; tooltips; focus management; keyboard handling beyond the native button
- **Related components:** Not documented

### ButtonGroup

- **Import:** `import { ButtonGroup } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A named row or stack of related action buttons, such as Save, Save as draft and Cancel, or a bar of joined buttons that share one border.
- **Variants and options:** `orientation` `horizontal` | `vertical` [default "horizontal"]; `gap` `none` | `xs` | `sm` | `md` [default "sm"]; `isAttached` (boolean); `width` `auto` | `full` [default "auto"]; `size` `xs` | `sm` | `md` | `lg` [default "md"]; `variant` `solid` | `soft` | `outline` | `ghost` [default "outline"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`
- **Content and text props:** `children`
- **States:** props `isWrapped` (boolean); `isDisabled` (boolean); flags written: `data-dot-disabled`, `data-dot-wrapped`, `data-dot-attached`
- **Callbacks:** `onAction` { value, event }
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby | Guarantees (maintainer notes): the root is a group named by aria-label or aria-labelledby; each button keeps its own role and keyboard; attached buttons keep their own focus ring above their neighbours | Does not do: choosing one button (use ToggleButtonGroup or Segment); moving focus with arrow keys (use Toolbar); changing the size or variant of buttons passed as children
- **Related components:** named in its documentation: `Button`, `IconButton`, `SplitButton`

### Calendar

- **Import:** `import { Calendar } from "@zui/view-react"`; ready: `import { Calendar } from "@zui/components-react"` (recipe `dateGrid`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A month grid for picking days: one day, many days, or a start and an end.
- **Variants and options:** `selectionMode` `single` | `multiple` | `range` [default "single"]; `firstDayOfWeek` `sun` | `mon` | `tue` | `wed` | `thu` | `fri` | `sat` [default "sun"]; `min` (string); `max` (string); `size` `sm` | `md` | `lg` [default "md"]; `selectedShape` `circle` | `square` [default "circle"]; `id` (string)
- **Content and text props:** `today` (string); `disabledDates` (list of string); `weekdayLabels` (list of string); `monthLabels` (list of string); `titleText` (string); `prevLabel` (string); `nextLabel` (string); `footerContent`
- **States:** props `value` (list of string); `month` (string); `view` `day` | `month` | `year` [default "day"]; `highlightedValue` (string); `isDisabled` (boolean); `isReadOnly` (boolean); flags written: `data-dot-disabled`, `data-dot-readonly`, `data-dot-selected`, `data-dot-today`, `data-dot-outside-month`, `data-dot-unavailable`, `data-dot-range-start`, `data-dot-range-end`, `data-dot-in-range`, `data-dot-highlighted`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, item, event }; `onMonthChange (pairs with month)` { month, reason, event }; `onViewChange (pairs with view)` { view, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select; onMonthChange: prev, next, select, key; onViewChange: trigger, select; onHighlightedValueChange: hover, key. Extra props: defaultHighlightedValue, defaultMonth, defaultValue, defaultView, now, stateReducer.
- **Usage rules / accessibility:** Needs: one of id; one of prevLabel; one of nextLabel | Does not do: holding state: the app keeps value, month, view and highlightedValue; keyboard navigation: the view writes no keys; the ready Calendar (or your own host) moves the highlight with arrows, Page keys, Home and End; reading the clock or formatting dates: the app gives today, weekdayLabels and monthLabels
- **Related components:** Not documented

### Card

- **Import:** `import { Card } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A framed block of related content: optional media, a header with title, description and actions, a body and a footer.
- **Variants and options:** `titleLevel` `2` | `3` | `4` | `5` | `6` [default "3"]; `variant` `outline` | `soft` [default "outline"]; `shadow` `xs` | `sm` | `md`; `padding` `sm` | `md` | `lg` [default "md"]; `selectionMode` `none` | `single` | `multiple` [default "none"]; `isDisabled` (boolean); `href` (string)
- **Content and text props:** `titleText` (string); `descriptionText` (string); `headerContent`; `actionContent`; `mediaContent`; `footerContent`; `actionLabel` (string); `children`
- **States:** props `isActionable` (boolean); `isSelected` (boolean); flags written: `data-dot-selected`, `data-dot-disabled`
- **Callbacks:** `onAction` { event }; `onSelectedChange (pairs with isSelected)` { isSelected, reason, event }
- **Usage rules / accessibility:** Needs: one of actionLabel, aria-label, aria-labelledby | Guarantees (maintainer notes): a selectable card action is a toggle button: aria-pressed says the state, and the app holds isSelected | Does not do: holding the selection or navigating (the app does both); loading or sizing the picture; a grid of cards (use Grid with minItemWidth); a card that opens in place (use Accordion or Panel)
- **Related components:** named in its documentation: `Box`

### Cascader

- **Import:** `import { Cascader } from "@zui/view-react"`; ready: `import { Cascader } from "@zui/components-react"` (recipe `cascader`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A field that picks a value from nested levels, shown side by side or one level at a time, with the chosen path in the field.
- **Variants and options:** `id` (string); `layout` `columns` | `drilldown` [default "columns"]; `isInline` (boolean); `isMultiple` (boolean); `separator` `slash` | `dash` | `chevron` [default "chevron"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` [default "outline"]; `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom-start"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `offset` `none` | `xs` | `sm` | `md` | `lg`
- **Content and text props:** `activePath` (list of string); `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string); `placeholder` (string); `searchPlaceholderText` (string); `rootText` (string); `emptyText`; `label`; `helperText`; `errorText`; `footerContent`; `optionalText` (string); `requiredText` (string); `searchLabel` (string); `clearLabel` (string); `removeLabel` (string); `loadingLabel` (string); `statusLabel` (string); `backLabel` (string); `triggerLabel` (string); `overflowLabel` (string)
- **States:** props `value` (list of string); `inputValue` (string); `highlightedValue` (string); `isOpen` (boolean); `canSearch` (boolean); `canClear` (boolean); `isLoading` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); `loadingLevel` (number); `maxVisible` (number) [default 3]; flags written: `data-dot-open`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-loading`, `data-dot-inline`, `data-dot-multiple`
- **Callbacks:** `onBack` { event }; `onTrailSelect` { value, reason, event }; `onValueChange (pairs with value)` { value, reason, item, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Ready component:** change callbacks: onValueChange: select, remove, clear; onInputValueChange: input, clear; onHighlightedValueChange: hover, key; onOpenChange: trigger, select, escape, outside, close, swipe; onActivePathChange: no reason list. Extra props: autoHighlight, defaultActivePath, defaultHighlightedValue, defaultInputValue, defaultOpen, defaultValue, filter, filterStateReducer, load, loadStateReducer, locale, loop, matchMode, minLength, openStateReducer, pathStateReducer, stateReducer, onLoadError.
- **Usage rules / accessibility:** Needs: one of id; one of clearLabel; one of searchLabel; one of removeLabel; one of backLabel | Guarantees (maintainer notes): the combobox role and ARIA sit on exactly one element: the trigger button; no built-in text: every label and message comes from a prop | Does not do: walking the tree: the app passes the open levels; search filtering; lazy loading of children; opening or closing; +5 more
- **Related components:** named in its documentation: `HoverCard`, `Listbox`, `Popover`, `Select`, `Tooltip`

### Checkbox

- **Import:** `import { Checkbox } from "@zui/view-react"`; ready: `import { Checkbox } from "@zui/components-react"` (recipe `toggle`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: primitive
- **Purpose:** A labelled checkbox on a visually hidden native checkbox, with a box that shows a check or a dash, optional helper text and an optional error message.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `variant` `ghost` | `outline` [default "ghost"]; `requiredMark` `show` | `hide` [default "show"]; `id` (string)
- **Content and text props:** `optionalText` (string); `requiredText` (string); `label`; `helperText`; `errorText`
- **States:** props `isSelected` (boolean); `isIndeterminate` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); flags written: `data-dot-selected`, `data-dot-indeterminate`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-value`
- **Callbacks:** `onPointerDown` { event }; `onMouseEnter` { event }; `onMouseLeave` { event }; `onSelectedChange (pairs with isSelected)` { isSelected, reason, event }
- **Ready component:** change callbacks: onSelectedChange: toggle. Extra props: defaultSelected, stateReducer.
- **Usage rules / accessibility:** Needs: one of id; one of label, aria-label, aria-labelledby | Guarantees (maintainer notes): the box and the indicator are hidden from assistive tech | Does not do: holding checked state; working out select-all from a list of rows; setting the native indeterminate property; blocking a change while read-only; +2 more
- **Related components:** Not documented

### CheckboxGroup

- **Import:** `import { CheckboxGroup } from "@zui/view-react"`; ready: `import { CheckboxGroup } from "@zui/components-react"` (recipe `checkboxGroup`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A labelled group of checkboxes, drawn from a list of items.
- **Variants and options:** `orientation` `vertical` | `horizontal` [default "vertical"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `ghost` | `outline` [default "ghost"]; `layout` `stack` | `grid` [default "stack"]; `columns` `1` | `2` | `3` | `4` | `5` | `6` | `12`; `minItemWidth` `narrow` | `medium` | `wide` | `wider` | `widest`; `name` (string); `id` (string)
- **Content and text props:** `requiredText` (string); `optionalText` (string); `label`; `helperText`; `errorText`; `children`
- **States:** props `value` (list of string); `isDisabled` (boolean); `isInvalid` (boolean); `isRequired` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-required`, `data-dot-selected`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, event }
- **Ready component:** change callbacks: onValueChange: toggle. Extra props: defaultValue, stateReducer.
- **Usage rules / accessibility:** Needs: one of id; one of label, aria-label, aria-labelledby | Does not do: holding the value: the app keeps it; keyboard beyond the native one; validation; a read-only state
- **Related components:** named in its documentation: `Checkbox`

### Chip

- **Import:** `import { Chip } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A removable tag: a text with an icon delete trigger, toned by meaning.
- **Variants and options:** `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "info"]; `isInvalid` (boolean); `size` `sm` | `md` | `lg` [default "md"]; `variant` `soft` | `solid` | `outline` | `ghost` [default "soft"]; `shape` `rounded` | `pill` [default "pill"]
- **Content and text props:** `value` (string); `icon` 680 values (list not reproduced here; read it with zui_get); `removeLabel` (string); `children`
- **States:** props `canRemove` (boolean) [default true]; `isDisabled` (boolean); `isSelected` (boolean); `isHighlighted` (boolean); flags written: `data-dot-invalid`, `data-dot-disabled`, `data-dot-selected`, `data-dot-highlighted`
- **Callbacks:** `onRemove` { value, event }; `onSelectedChange (pairs with isSelected)` { isSelected, reason, event }
- **Usage rules / accessibility:** Needs: one of removeLabel | Guarantees (maintainer notes): the cross icon is hidden from assistive tech; a toggle never loses aria-pressed: isSelected unset writes none, false writes "false", true writes "true"; a button never holds another button: role, tabIndex and aria-pressed go on the toggle part, not on the root that holds the delete trigger | Does not do: removing itself; keyboard handling (the toggle part is role button and tabIndex 0 but has no Enter or Space handling: the app adds onKeyDown for a toggle chip, and a later behaviour package will); giving a role to a plain chip: a chip that is not a toggle and has onClick has no role and no tab stop, so a keyboard or screen reader user cannot reach the click (set isSelected to make it a toggle, or add role and tabIndex yourself); blocking a click on a disabled toggle (aria-disabled only says it)
- **Related components:** named in its documentation: `Select`

### Code

- **Import:** `import { Code } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A short piece of code inside a sentence, such as a file name, a command or a prop name, in a monospace font on a soft chip.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `variant` `soft` | `outline` | `ghost` [default "soft"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`
- **Content and text props:** `children`
- **States:** no state props; flags written: `data-dot-code-size`
- **Usage rules / accessibility:** Guarantees (maintainer notes): the view adds no role, no aria and no tabindex: screen readers read the text in place | Does not do: syntax highlighting; copying; line breaks or line numbers (use CodeBlock)
- **Related components:** named in its documentation: `CodeBlock`

### CodeBlock

- **Import:** `import { CodeBlock } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A block of code with a header (file name, language, copy button), optional line numbers and a scrolling body.
- **Variants and options:** `maxBlockSize` `none` | `list` [default "none"]; `size` `sm` | `md` [default "md"]
- **Content and text props:** `code` (string); `language` (string); `title` (string); `label` (string); `copyLabel` (string); `copiedLabel` (string); `children`
- **States:** props `hasLineNumbers` (boolean); `startLine` (number) [default 1]; `lineCount` (number); `isWrapped` (boolean); `hasCopyButton` (boolean) [default true]; `isCopied` (boolean); flags written: `data-dot-copied`, `data-dot-wrapped`
- **Callbacks:** `onCopy` { event }
- **Usage rules / accessibility:** Needs: one of label, title, language, aria-label, aria-labelledby | Guarantees (maintainer notes): the line numbers are hidden from screen readers and are not selected when the code is copied by hand; the scrolling region can be reached and scrolled with the keyboard | Does not do: syntax highlighting; writing to the clipboard; splitting highlighted children into lines; choosing the language
- **Related components:** Not documented

### ColumnManager

- **Import:** `import { ColumnManager } from "@zui/view-react"`; ready: `import { ColumnManager } from "@zui/components-react"` (recipe `columnManager`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A list of table columns where people choose which ones show, pin some and change the order.
- **Variants and options:** `id` (string); `size` `sm` | `md` [default "md"]
- **Content and text props:** `columnOrder` (list of string); `searchPlaceholderText` (string); `searchLabel` (string); `clearSearchLabel` (string); `resetText` (string); `countText` (string); `pinLabel` (string); `handleLabel` (string); `statusLabel` (string); `emptyText` (string)
- **States:** props `hiddenColumnIds` (list of string); `pinnedColumnIds` (list of string); `draggingColumnId` (string); `canSearch` (boolean); `inputValue` (string); `canReorder` (boolean) [default true]; flags written: `data-dot-empty`, `data-dot-pinned`, `data-dot-disabled`, `data-dot-dragging`
- **Callbacks:** `onReset` { event }; `onHiddenColumnIdsChange (pairs with hiddenColumnIds)` { hiddenColumnIds, reason, item, event }; `onPinnedColumnIdsChange (pairs with pinnedColumnIds)` { pinnedColumnIds, reason, item, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }; `onDraggingColumnIdChange (pairs with draggingColumnId)` { draggingColumnId, reason, event }
- **Ready component:** change callbacks: onHiddenColumnIdsChange: toggle; onPinnedColumnIdsChange: toggle; onInputValueChange: input, clear; onDraggingColumnIdChange: toggle, drop, escape; onColumnOrderChange: no reason list. Extra props: defaultColumnOrder, defaultDraggingColumnId, defaultHiddenColumnIds, defaultInputValue, defaultPinnedColumnIds, draggingStateReducer, inputStateReducer, orderStateReducer, pinnedStateReducer, stateReducer.
- **Usage rules / accessibility:** Does not do: pointer dragging: the app sets draggingColumnId and columnOrder from its own drag; changing the table: pass the lists on to the Table; holding state: the ready component holds the lists and the order
- **Related components:** named in its documentation: `Table`

### Combobox

- **Import:** `import { Combobox } from "@zui/view-react"`; ready: `import { Combobox } from "@zui/components-react"` (recipe `combobox`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** An editable text field with a popup list of options that match the text.
- **Variants and options:** `id` (string); `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `offset` `none` | `xs` | `sm` | `md` | `lg`; `anchorX` (number); `anchorY` (number); `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` | `ghost` [default "outline"]; `shape` `rounded` | `pill` [default "rounded"]; `border` `all` | `block-end` | `start` | `none` [default "all"]
- **Content and text props:** `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string); `placeholder` (string); `optionalText` (string); `requiredText` (string); `emptyText`; `loadingLabel` (string); `statusLabel` (string); `clearLabel` (string); `triggerLabel` (string); `label`; `helperText`; `errorText`
- **States:** props `value` (list of string); `inputValue` (string); `highlightedValue` (string); `isOpen` (boolean); `hasArrow` (boolean); `canClear` (boolean); `hasMatchHighlight` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); `isRequired` (boolean); `isReadOnly` (boolean); `isLoading` (boolean); flags written: `data-dot-open`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-loading`
- **Callbacks:** `onBack` { event }; `onValueChange (pairs with value)` { value, reason, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Ready component:** change callbacks: onValueChange: select, remove, clear; onInputValueChange: input, clear; onHighlightedValueChange: hover, key; onOpenChange: trigger, select, escape, outside, close, swipe. Extra props: accumulate, announceStateReducer, autoHighlight, defaultHighlightedValue, defaultInputValue, defaultOpen, defaultValue, filter, filterStateReducer, load, loadDebounce, locale, loop, matchMode, minLength, openStateReducer, stateReducer, statusText, onLoadError.
- **Usage rules / accessibility:** Needs: one of id; one of label, aria-label, aria-labelledby; one of triggerLabel; one of clearLabel | Guarantees (maintainer notes): the combobox role and ARIA sit on exactly one element: the text input; focus stays in the input: the trigger and the clear button are out of the tab order; no built-in text: every label and message comes from a prop | Does not do: filtering options; opening or closing by itself; choosing values; keyboard handling; +5 more
- **Related components:** named in its documentation: `DotProvider`, `Highlight`, `HoverCard`, `Listbox`, `Popover`, `Select`, `Tooltip`

### CommandPalette

- **Import:** `import { CommandPalette } from "@zui/view-react"`; ready: `import { CommandPalette } from "@zui/components-react"` (recipe `commandPalette`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A search box over a dimmed page that finds and runs commands: a list of grouped results with icons and shortcut hints, and a footer of key hints.
- **Variants and options:** `id` (string); `isContained` (boolean); `size` `sm` | `md` | `lg` [default "md"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]
- **Content and text props:** `placeholder` (string); `searchLabel` (string); `resultsLabel` (string); `clearLabel` (string); `loadingLabel` (string); `statusLabel` (string); `emptyText`
- **States:** props `isOpen` (boolean); `isClosing` (boolean); `highlightedValue` (string); `inputValue` (string); `canClear` (boolean); `hasMatchHighlight` (boolean) [default true]; `isLoading` (boolean); flags written: `data-dot-open`, `data-dot-closing`, `data-dot-loading`, `data-dot-empty`, `data-dot-contained`
- **Callbacks:** `onSelect` { value, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onOpenChange: dismiss, escape, select, shortcut, swipe, trigger; onInputValueChange: input, clear; onHighlightedValueChange: hover, key. Extra props: accumulate, announceStateReducer, autoHighlight, clearOnClose, closeOnEscape, closeOnSelect, defaultHighlightedValue, defaultInputValue, defaultOpen, dismissOnOutsidePress, exitDuration, filter, filterStateReducer, initialFocus, isModal, listStateReducer, load, loadDebounce, locale, loop, matchMode, minLength, portalContainer, presenceStateReducer, shortcutKey, stateReducer, statusText, onLoadError, trigger.
- **Usage rules / accessibility:** Needs: one of id; one of aria-label, aria-labelledby; one of searchLabel | Guarantees (maintainer notes): no built-in text: every label, hint and message is a prop | Does not do: filtering or ranking the results: the app passes the rows to show; moving the highlight, running the command, or closing on Enter or Escape: the app handles keys on the input (native onKeyDown); opening on a shortcut such as Ctrl K (the ready CommandPalette does it with the option shortcutKey); trapping focus, moving focus in or returning it to the opener; +2 more
- **Related components:** Not documented

### CommentThread

- **Import:** `import { CommentThread } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: organism
- **Purpose:** A discussion of comments and replies, each with the author, time, text and actions such as Reply, Edit, Delete and Like.
- **Variants and options:** `size` `sm` | `md` [default "md"]; `variant` `ghost` | `outline` [default "ghost"]; `id` (string)
- **Content and text props:** `label` (string); `editedText` (string); `savingText` (string); `retryText` (string); `sentText` (string); `deliveredText` (string); `readText` (string); `moreRepliesText` (string); `fewerRepliesText` (string); `footerContent`
- **States:** props `expandedValue` (list of string); `highlightedValue` (string); `replyLimit` (number); flags written: `data-dot-highlighted`, `data-dot-expanded`, `data-dot-pressed`, `data-dot-disabled`
- **Callbacks:** `onAction` { value, action, event }; `onExpandedValueChange (pairs with expandedValue)` { expandedValue, reason, item, event }
- **Usage rules / accessibility:** Needs: one of label | Does not do: holding state: the app keeps items, expandedValue and highlightedValue; posting, editing or deleting comments: onAction says which action was pressed; a reply box: pass one as footerContent; relative times: the app formats time and gives dateTime
- **Related components:** named in its documentation: `Avatar`

### ControlShell

- **Import:** `import { ControlShell } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** The box around a field-shaped control.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` | `ghost` [default "outline"]; `shape` `rounded` | `pill` [default "rounded"]; `border` `all` | `block-end` | `start` | `none` [default "all"]
- **Content and text props:** `children`
- **States:** props `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); `isOpen` (boolean); `hasValue` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-open`
- **Usage rules / accessibility:** Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable. | Does not do: focusing the control inside it; validation; opening or closing; holding state
- **Related components:** named in its documentation: `Input`, `Select`

### Conversation

- **Import:** `import { Conversation } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: pattern
- **Purpose:** The frame of a chat: an optional header, a scrolling list of messages and a composer area at the bottom.
- **Variants and options:** `maxBlockSize` `none` | `list` [default "none"]
- **Content and text props:** `label` (string); `loadingText` (string); `jumpText` (string); `headerContent`; `footerContent`; `emptyText`; `children`
- **States:** props `isEmpty` (boolean); `isLoading` (boolean); `isJumpVisible` (boolean); flags written: `data-dot-empty`, `data-dot-loading`
- **Callbacks:** `onJump` { event }
- **Usage rules / accessibility:** Needs: one of label, aria-label, aria-labelledby | Guarantees (maintainer notes): new messages are announced politely in order without taking focus | Does not do: holding or loading messages; scrolling to the newest message or keeping the scroll position; sending messages or reading the composer; deciding when to show the jump button
- **Related components:** named in its documentation: `Message`, `Textarea`

### CopyButton

- **Import:** `import { CopyButton } from "@zui/view-react"`; ready: `import { CopyButton } from "@zui/components-react"` (recipe `copyButton`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** An icon button that asks the app to copy something, then shows a check while the app says it is copied.
- **Variants and options:** `size` `xs` | `sm` | `md` | `lg` [default "sm"]; `variant` `solid` | `soft` | `outline` | `ghost` [default "ghost"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `shape` `rounded` | `pill` [default "rounded"]
- **Content and text props:** `buttonLabel` (string); `copiedLabel` (string); `icon` 680 values (list not reproduced here; read it with zui_get) [default "copy"]; `copiedIcon` 680 values (list not reproduced here; read it with zui_get) [default "check"]
- **States:** props `isCopied` (boolean); `isDisabled` (boolean); flags written: `data-dot-copied`, `data-dot-disabled`
- **Callbacks:** `onCopy` { event }; `onCopiedChange (pairs with isCopied)` { isCopied, reason, event }
- **Ready component:** change callbacks: onCopiedChange: activate, timeout. Extra props: defaultCopied, resetDelay, stateReducer, value.
- **Usage rules / accessibility:** Needs: one of buttonLabel, aria-label, aria-labelledby | Does not do: writing to the clipboard; the timer that clears isCopied; knowing what text is copied
- **Related components:** named in its documentation: `IconButton`

### DataList

- **Import:** `import { DataList } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: organism
- **Purpose:** A read-only list of facts: a label and its value, in a real description list.
- **Variants and options:** `orientation` `vertical` | `horizontal` [default "vertical"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `plain` | `outline` | `soft` [default "plain"]; `columnCount` (number) [default 1]; `lineClamp` (number); `id` (string)
- **Content and text props:** `emptyText` (string)
- **States:** props `hasDividers` (boolean); `isLoading` (boolean); flags written: `data-dot-loading`, `data-dot-empty`, `data-dot-value`
- **Usage rules / accessibility:** Does not do: formatting dates or numbers; copying a value; showing a tooltip; fetching data; +1 more
- **Related components:** Not documented

### DataTableToolbar

- **Import:** `import { DataTableToolbar } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: pattern
- **Purpose:** The bar above a table: a title and count, a search box, a filter button with the number of active filters, the active filters as removable chips with a clear button, a view switcher spot, a column button and the page actions.
- **Variants and options:** `searchVariant` `outline` | `ghost` [default "outline"]; `size` `sm` | `md` [default "md"]
- **Content and text props:** `children`; `countContent`; `searchPlaceholderText` (string); `searchLabel` (string); `clearSearchLabel` (string); `filterText` (string); `clearFiltersText` (string); `removeFilterLabel` (string); `columnsLabel` (string); `viewContent`; `actionsContent`
- **States:** props `inputValue` (string); `filterCount` (number); `isDisabled` (boolean); flags written: `data-dot-disabled`
- **Callbacks:** `onFilterClick` { event }; `onFilterRemove` { value, event }; `onColumnsClick` { event }; `onClearFilters` { event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }
- **Usage rules / accessibility:** Needs: one of searchLabel; one of columnsLabel | Does not do: filtering or searching the rows: the app does it; drawing the filter panel or the column manager: open your own on onFilterClick and onColumnsClick
- **Related components:** named in its documentation: `Badge`, `Button`, `ViewSwitcher`

### DatePicker

- **Import:** `import { DatePicker } from "@zui/view-react"`; ready: `import { DatePicker } from "@zui/components-react"` (recipe `datePicker`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A field for one date with a calendar that opens under it.
- **Variants and options:** `id` (string); `name` (string); `selectionMode` `single` | `range` [default "single"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` [default "outline"]; `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom-start"]; `min` (string); `max` (string); `firstDayOfWeek` `sun` | `mon` | `tue` | `wed` | `thu` | `fri` | `sat` [default "sun"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `anchorX` (number); `offset` `none` | `xs` | `sm` | `md` | `lg`; `anchorY` (number)
- **Content and text props:** `label`; `placeholder` (string); `helperText`; `errorText`; `clearLabel` (string); `today` (string); `disabledDates` (list of string); `titleText` (string); `weekdayLabels` (list of string); `monthLabels` (list of string); `prevLabel` (string); `nextLabel` (string); `footerContent`; `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string)
- **States:** props `value` (string); `rangeValue` (list of string); `inputValue` (string); `isRequired` (boolean); `isInvalid` (boolean); `isDisabled` (boolean); `isReadOnly` (boolean); `canClear` (boolean); `isOpen` (boolean); `isClosing` (boolean); `month` (string); `view` `day` | `month` | `year` [default "day"]; `highlightedValue` (string); `hasArrow` (boolean); flags written: `data-dot-disabled`, `data-dot-readonly`, `data-dot-invalid`, `data-dot-required`, `data-dot-open`, `data-dot-closing`
- **Callbacks:** `onBack` { event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }; `onValueChange (pairs with value)` { value, reason, event }; `onRangeValueChange (pairs with rangeValue)` { rangeValue, reason, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onMonthChange (pairs with month)` { month, reason, event }; `onViewChange (pairs with view)` { view, reason, event }
- **Ready component:** change callbacks: onOpenChange: trigger, select, escape, outside, close, swipe; onValueChange: select, input, clear; onRangeValueChange: select, input, clear; onInputValueChange: input, clear, select, invalid; onHighlightedValueChange: hover, key; onMonthChange: prev, next, select, input, key; onViewChange: trigger. Extra props: defaultHighlightedValue, defaultInputValue, defaultMonth, defaultOpen, defaultRangeValue, defaultValue, defaultView, exitDuration, inputStateReducer, locale, now, openStateReducer, portalContainer, presenceStateReducer, stateReducer.
- **Usage rules / accessibility:** Needs: one of id; one of label, aria-label; one of clearLabel | Does not do: holding state: the app keeps value, inputValue, isOpen, month and highlightedValue; keyboard navigation, focus moves and parsing typed text: the app does them; reading the clock or a locale
- **Related components:** named in its documentation: `Calendar`, `DotProvider`, `HoverCard`, `Input`, `Popover`, `Tooltip`

### Dialog

- **Import:** `import { Dialog } from "@zui/view-react"`; ready: `import { Dialog } from "@zui/components-react"` (recipe `dialog`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A centred modal window for a focused task: a title, a body and footer buttons.
- **Variants and options:** `id` (string); `size` `sm` | `md` | `lg` | `xl` [default "md"]; `padding` `none` | `sm` | `md` | `lg` [default "md"]
- **Content and text props:** `titleText` (string); `descriptionText` (string); `headerContent`; `footerContent`; `closeLabel` (string); `children`
- **States:** props `isOpen` (boolean); `isClosing` (boolean); `isContained` (boolean); `hasCloseButton` (boolean) [default true]; `canDismiss` (boolean) [default true]; flags written: `data-dot-open`, `data-dot-closing`
- **Callbacks:** `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Ready component:** change callbacks: onOpenChange: close, dismiss, escape. Extra props: closeOnEscape, defaultOpen, dismissOnOutsidePress, exitDuration, initialFocus, isModal, portalContainer, presenceStateReducer, stateReducer, trigger.
- **Usage rules / accessibility:** Guarantees (maintainer notes): the surface is role dialog and modal (from Panel); with an id, the title names it and the description describes it; no built-in text: every label and title is a prop | Does not do: holding state: the app keeps isOpen; trapping focus, moving focus in or returning it to the opener; closing on Escape; locking page scroll; +2 more
- **Related components:** named in its documentation: `Panel`

### Divider

- **Import:** `import { Divider } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A line that splits content into groups, across or up and down, with an optional short label such as "Or".
- **Variants and options:** `variant` `line` | `slash` | `dash` | `dot` | `icon` [default "line"]; `orientation` `horizontal` | `vertical` [default "horizontal"]; `labelPlacement` `start` | `center` | `end` [default "center"]; `strength` `subtle` | `default` | `strong` [default "default"]
- **Content and text props:** `icon` 680 values (list not reproduced here; read it with zui_get); `label` (string)
- **States:** props `isDecorative` (boolean); flags written: `data-dot-decorative`
- **Usage rules / accessibility:** Guarantees (maintainer notes): the divider is never focusable and has no tab stop | Does not do: holding state; being clickable; drawing a dashed or dotted line (a dash variant is one short mark, not a dashed line); a label that is not text
- **Related components:** Not documented

### DotProvider

- **Import:** `import { DotProvider } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A wrapper that marks a subtree as a dot scope and sets appearance, accent, density, motion, font family, dir and lang for everything inside it.
- **Variants and options:** `appearance` `light` | `dark` | `system`; `accent` `blue` | `green` | `orange` | `red` | `yellow`; `density` `compact` | `regular` | `comfortable`; `motion` `full` | `reduced`
- **Content and text props:** `fontFamily` (string); `fontFamilyMono` (string); `children`
- **States:** Not documented
- **Usage rules / accessibility:** Does not do: resolving system appearance; loading tokens; context or defaults for children (the ready provider in the components packages carries the look to a nested ready provider); styling; +1 more
- **Related components:** Not documented

### DropIndicator

- **Import:** `import { DropIndicator } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A thin accent line that shows where a moved item will land.
- **Variants and options:** `orientation` `horizontal` | `vertical` [default "horizontal"]
- **States:** Not documented
- **Usage rules / accessibility:** Guarantees (maintainer notes): the line is never read by assistive tech and never focusable | Does not do: holding state; moving items; being clickable
- **Related components:** Not documented

### EmptyState

- **Import:** `import { EmptyState } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A centered block that tells the user there is nothing to show yet, with an optional icon, title, description and actions.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]
- **Content and text props:** `icon` 680 values (list not reproduced here; read it with zui_get); `titleText` (string); `descriptionText` (string); `headingLevel` `1` | `2` | `3` | `4` | `5` | `6` [default "2"]; `actionContent`
- **States:** Not documented
- **Usage rules / accessibility:** Does not do: handling keyboard or focus; holding state; showing a loading or an error state
- **Related components:** Not documented

### EntityPicker

- **Import:** `import { EntityPicker } from "@zui/view-react"`; ready: `import { EntityPicker } from "@zui/components-react"` (recipe `entityPicker`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A field to search and pick people or records, with avatar rows, groups such as Recent, and chips for many.
- **Variants and options:** `id` (string); `isMultiple` (boolean); `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` [default "outline"]; `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `offset` `none` | `xs` | `sm` | `md` | `lg`
- **Content and text props:** `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string); `placeholder` (string); `emptyText`; `label`; `helperText`; `errorText`; `optionalText` (string); `requiredText` (string); `loadingLabel` (string); `statusLabel` (string); `clearLabel` (string); `removeLabel` (string); `triggerLabel` (string)
- **States:** props `value` (list of string); `inputValue` (string); `highlightedValue` (string); `isOpen` (boolean); `canClear` (boolean); `isLoading` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); flags written: `data-dot-open`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-loading`, `data-dot-empty`, `data-dot-multiple`, `data-dot-selected`, `data-dot-highlighted`
- **Callbacks:** `onBack` { event }; `onValueChange (pairs with value)` { value, reason, item, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Ready component:** change callbacks: onValueChange: select, remove, clear; onInputValueChange: input, clear; onHighlightedValueChange: hover, key; onOpenChange: trigger, select, escape, outside, close, swipe. Extra props: accumulate, announceStateReducer, autoHighlight, defaultHighlightedValue, defaultInputValue, defaultOpen, defaultValue, filter, filterStateReducer, load, loadDebounce, locale, loop, matchMode, minLength, openStateReducer, stateReducer, statusText, onLoadError.
- **Usage rules / accessibility:** Needs: one of id; one of label, aria-label, aria-labelledby; one of triggerLabel; one of clearLabel; one of removeLabel | Guarantees (maintainer notes): the combobox role and ARIA sit on exactly one element: the input; no built-in text: every label and message comes from a prop | Does not do: opening or closing; filtering or fetching the rows; choosing or removing values; keyboard handling (moving the highlight); +4 more
- **Related components:** named in its documentation: `HoverCard`, `Popover`, `Select`, `Tooltip`

### ErrorText

- **Import:** `import { ErrorText } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** The error message of an invalid form control, in the danger colour with a mark so colour is never the only sign.
- **Variants and options:** `controlId` (string); `size` `caption` | `label-md` | `body-md` [default "caption"]
- **Content and text props:** `cueText` (string); `children`
- **States:** props `hasCue` (boolean) [default true]
- **Usage rules / accessibility:** Guarantees (maintainer notes): has the id <id>-error so the control can use aria-describedby; the cue mark is hidden from assistive tech | Does not do: deciding when the control is invalid; setting aria-invalid or aria-describedby on the control; announcing itself (add aria-live in your own markup if the message appears after the first render)
- **Related components:** named in its documentation: `Typography`

### FieldLabel

- **Import:** `import { FieldLabel } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** The visible name of a form control: a native label that points at the control, with an optional required mark and an optional hint.
- **Variants and options:** `htmlFor` (string); `size` `caption` | `label-md` | `body-md` | `body-lg` | `heading-h5` [default "body-md"]; `weight` `regular` | `medium` | `semibold` | `bold` [default "regular"]
- **Content and text props:** `optionalText` (string); `requiredText` (string); `children`
- **States:** props `isRequired` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-required`
- **Usage rules / accessibility:** Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable.; points at the control with for, and has the id <id>-label so the control can use aria-labelledby; the required mark and the optional hint are hidden from assistive tech | Does not do: setting required on the control; generating an id; moving focus
- **Related components:** named in its documentation: `Typography`

### FieldWrapper

- **Import:** `import { FieldWrapper } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** The frame around a form control: an optional label above, the control in the middle, then optional helper text and an error message.
- **Variants and options:** `controlId` (string)
- **Content and text props:** `optionalText` (string); `requiredText` (string); `label`; `helperText`; `errorText`; `children`
- **States:** props `isDisabled` (boolean); `isInvalid` (boolean); `isRequired` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-required`
- **Callbacks:** `onClick` { event }
- **Usage rules / accessibility:** Does not do: drawing or focusing the control; validation; holding state
- **Related components:** named in its documentation: `Input`, `NumberField`, `TagInput`, `Textarea`

### Fieldset

- **Import:** `import { Fieldset } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A group of related fields with a legend, an optional description and an error message.
- **Variants and options:** `layout` `stack` | `grid` [default "stack"]; `columns` `1` | `2` | `3` | `4` | `5` | `6` | `12` [default "2"]; `minItemWidth` `narrow` | `medium` | `wide` | `wider` | `widest`; `gap` `sm` | `md` | `lg` [default "md"]; `variant` `ghost` | `outline` [default "ghost"]; `id` (string)
- **Content and text props:** `requiredText` (string); `optionalText` (string); `legend`; `description`; `errorText`; `children`
- **States:** props `isDisabled` (boolean); `isInvalid` (boolean); `isRequired` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-required`
- **Usage rules / accessibility:** Needs: one of id; one of legend, aria-label, aria-labelledby | Does not do: validation; holding the values of its fields; keyboard beyond the native one
- **Related components:** named in its documentation: `CheckboxGroup`, `Grid`, `Input`, `RadioGroup`, `Select`, `Switch`

### FilterBuilder

- **Import:** `import { FilterBuilder } from "@zui/view-react"`; ready: `import { FilterBuilder } from "@zui/components-react"` (recipe `filterBuilder`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A query builder: rows of conditions, each with a field, an operator and a value, joined by and or or, with one level of groups.
- **Variants and options:** `id` (string); `size` `sm` | `md` [default "sm"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]
- **Content and text props:** `highlightedFieldValue` (string); `highlightedOperatorValue` (string); `whereText` (string); `andText` (string); `orText` (string); `addConditionText` (string); `addGroupText` (string); `conditionLabel` (string); `removeLabel` (string); `fieldLabel` (string); `operatorLabel` (string); `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string)
- **States:** props `conjunction` `and` | `or` [default "and"]; `openFieldId` (string); `openOperatorId` (string); `canAddGroup` (boolean) [default true]; `maxConditions` (number); `isDisabled` (boolean); flags written: `data-dot-disabled`, `data-dot-in-group`, `data-dot-group-start`, `data-dot-group-end`, `data-dot-open`
- **Callbacks:** `onBack` { event }; `onConditionsChange (pairs with conditions)` { conditions, item, reason, event }; `onItemsChange (pairs with items)` { items, conditions, item, reason, event }; `onConjunctionChange (pairs with conjunction)` { conjunction, item, reason, event }; `onOpenFieldIdChange (pairs with openFieldId)` { openFieldId, item, reason, event }; `onOpenOperatorIdChange (pairs with openOperatorId)` { openOperatorId, item, reason, event }
- **Ready component:** change callbacks: onConditionsChange: add, remove, select, edit; onItemsChange: add; onConjunctionChange: toggle; onOpenFieldIdChange: trigger, key, select, escape, outside, close, swipe; onOpenOperatorIdChange: trigger, key, select, escape, outside, close, swipe. Extra props: conjunctionStateReducer, defaultConditions, defaultConjunction, defaultItems, defaultOpenFieldId, defaultOpenOperatorId, itemsStateReducer, openFieldIdStateReducer, openOperatorIdStateReducer, stateReducer.
- **Usage rules / accessibility:** Does not do: drawing value editors: fill content.value for each row; running the filter; holding which row is open
- **Related components:** named in its documentation: `HoverCard`, `Tooltip`

### FilterPanel

- **Import:** `import { FilterPanel } from "@zui/view-react"`; ready: `import { FilterPanel } from "@zui/components-react"` (recipe `filterPanel`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** Faceted filters: sections that open and close, each a checkbox or radio list with counts, a search box, show more and a clear button, and a footer with clear all and apply.
- **Variants and options:** `id` (string); `headingLevel` `2` | `3` | `4` | `5` | `6` [default "3"]; `size` `sm` | `md` [default "md"]
- **Content and text props:** `searchSectionValue` (string); `label` (string); `searchPlaceholderText` (string); `searchLabel` (string); `clearSearchLabel` (string); `showMoreText` (string); `showLessText` (string); `clearText` (string); `clearAllText` (string); `applyText` (string); `emptyText` (string)
- **States:** props `value` (list of string); `expandedValue` (list of string); `showAllValue` (list of string); `inputValue` (string); `isDisabled` (boolean); `hasFooter` (boolean) [default true]; flags written: `data-dot-disabled`, `data-dot-expanded`, `data-dot-empty`, `data-dot-selected`
- **Callbacks:** `onApply` { value, event }; `onValueChange (pairs with value)` { value, reason, item, event }; `onExpandedValueChange (pairs with expandedValue)` { expandedValue, reason, item, event }; `onShowAllValueChange (pairs with showAllValue)` { showAllValue, reason, item, event }; `onInputValueChange (pairs with inputValue)` { inputValue, searchSectionValue, reason, event }
- **Ready component:** change callbacks: onValueChange: toggle, select, clear; onExpandedValueChange: toggle; onShowAllValueChange: toggle; onInputValueChange: input, clear; onSearchSectionValueChange: no reason list. Extra props: defaultExpandedValue, defaultInputValue, defaultSearchSectionValue, defaultShowAllValue, defaultValue, expandedStateReducer, inputStateReducer, searchSectionStateReducer, showAllStateReducer, stateReducer.
- **Usage rules / accessibility:** Does not do: filtering your data or fetching counts; holding which sections are open; choosing between the same option value in two sections
- **Related components:** Not documented

### Flex

- **Import:** `import { Flex } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A flexbox box with the axis named: direction, alignment, distribution, wrap and a gap size, each written as a data-dot attribute on the dot-flex box.
- **Variants and options:** `direction` `row` | `row-reverse` | `column` | `column-reverse` [default "row"]; `align` `start` | `center` | `end` | `stretch` | `baseline` | `last-baseline`; `justify` `start` | `center` | `end` | `between` | `around` | `evenly`; `alignContent` `start` | `center` | `end` | `between` | `around` | `stretch`; `gap` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` [default "md"]; `wrap` `nowrap` | `wrap` | `wrap-reverse` [default "nowrap"]; `rowGap` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl`; `columnGap` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl`; `display` `flex` | `inline-flex` [default "flex"]; `hasBrowserStyle` (boolean)
- **Content and text props:** `children`
- **States:** no state props; flags written: `data-dot-browser-style`
- **Usage rules / accessibility:** Guarantees (maintainer notes): a ul or ol gets role list while the browser style is reset; a role the app passes wins | Does not do: sizing against siblings (use FlexItem for that); responsive values; plain wrapping with no layout: use Box when you do not need flex
- **Related components:** named in its documentation: `FlexItem`, `Typography`

### FlexItem

- **Import:** `import { FlexItem } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** One child of a Flex box with its own say in the layout: how much free space it takes, how much it gives up and where it sits across the line.
- **Variants and options:** `grow` `0` | `1`; `shrink` `0` | `1`; `alignSelf` `start` | `center` | `end` | `stretch` | `baseline` | `last-baseline`; `canShrinkBelowContent` (boolean)
- **Content and text props:** `children`
- **States:** no state props; flags written: `data-dot-shrink-below-content`
- **Usage rules / accessibility:** Guarantees (maintainer notes): it has no role and no focus of its own; a role, aria-label and tabIndex set by the app pass through to the root | Does not do: laying out its own children (use a Flex inside it); any effect outside a flex box: the props do nothing when the parent is not a Flex; responsive values; steps outside the lists (use classNames.root with your own CSS)
- **Related components:** named in its documentation: `Flex`

### Grid

- **Import:** `import { Grid } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A two-dimensional layout box: put children in equal columns, or let them fill as many columns as fit.
- **Variants and options:** `columns` `1` | `2` | `3` | `4` | `5` | `6` | `12` [default "1"]; `rows` `1` | `2` | `3` | `4` | `5` | `6`; `minItemWidth` `narrow` | `medium` | `wide` | `wider` | `widest`; `gap` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` [default "md"]; `align` `start` | `center` | `end` | `stretch` | `baseline`; `rowGap` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl`; `justify` `start` | `center` | `end` | `stretch`; `columnGap` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl`; `flow` `row` | `column` | `dense` | `row-dense` | `column-dense`; `display` `grid` | `inline-grid` [default "grid"]; `hasBrowserStyle` (boolean)
- **Content and text props:** `children`
- **States:** no state props; flags written: `data-dot-browser-style`
- **Usage rules / accessibility:** Guarantees (maintainer notes): it has no role and no focus of its own; a ul or ol root gets role list while the browser style is off, and a role, aria-label and tabIndex set by the app pass through | Does not do: placing a child in a named area or at a given line (use classNames.root with your own CSS); reordering children: the reading order and Tab order stay the order of the children; responsive values per window width (use minItemWidth); holding state
- **Related components:** named in its documentation: `Flex`, `GridItem`

### GridItem

- **Import:** `import { GridItem } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** One child of a Grid with its own say in the layout: how many columns and rows it spans and how it sits inside its cell.
- **Variants and options:** `columnSpan` `1` | `2` | `3` | `4` | `5` | `6` | `12` | `full`; `rowSpan` `1` | `2` | `3` | `4` | `5` | `6`; `alignSelf` `start` | `center` | `end` | `stretch` | `baseline`; `justifySelf` `start` | `center` | `end` | `stretch`; `canShrinkBelowContent` (boolean)
- **Content and text props:** `children`
- **States:** no state props; flags written: `data-dot-shrink-below-content`
- **Usage rules / accessibility:** Guarantees (maintainer notes): it has no role and no focus of its own; a role, aria-label and tabIndex set by the app pass through to the root | Does not do: laying out its own children (use a Flex or Grid inside it); any effect outside a grid: the props do nothing when the parent is not a Grid; choosing the start line of the item (it follows the flow of the Grid); steps outside the lists (use classNames.root with your own CSS)
- **Related components:** named in its documentation: `Grid`

### HelperText

- **Import:** `import { HelperText } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A short line of help under a form control.
- **Variants and options:** `controlId` (string); `size` `caption` | `label-md` | `body-md` [default "caption"]
- **Content and text props:** `children`
- **States:** props `isDisabled` (boolean); flags written: `data-dot-disabled`
- **Usage rules / accessibility:** Guarantees (maintainer notes): has the id <id>-helper so the control can use aria-describedby | Does not do: setting aria-describedby on the control; generating an id; hiding itself when the control is invalid
- **Related components:** named in its documentation: `Typography`

### Highlight

- **Import:** `import { Highlight } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A text with the words that match a list of terms drawn as marks, each term with its own Typography look, part name and element.
- **Variants and options:** none documented as look, layout or form props
- **Content and text props:** `text` (string)
- **States:** Not documented
- **Usage rules / accessibility:** Guarantees (maintainer notes): a match is the native element of its term (mark by default): the view adds no role and no aria | Does not do: search or typing; keyboard and focus; counting matches
- **Related components:** named in its documentation: `Typography`

### HoverCard

- **Import:** `import { HoverCard } from "@zui/view-react"`; ready: `import { HoverCard } from "@zui/components-react"` (recipe `hoverCard`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A rich preview card shown next to a link or name while the pointer rests on it, built on Popover.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `offset` `none` | `xs` | `sm` | `md` | `lg`; `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom"]; `anchorX` (number); `anchorY` (number); `id` (string)
- **Content and text props:** `children`
- **States:** props `hasArrow` (boolean); `isOpen` (boolean); `isClosing` (boolean); `openDelay` (number) [default 700]; `closeDelay` (number) [default 300]; flags written: `data-dot-open`, `data-dot-closing`
- **Callbacks:** `onMouseEnter` { event }; `onMouseLeave` { event }; `onFocus` { event }; `onBlur` { event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Ready component:** change callbacks: onOpenChange: hover, focus, blur, escape, outside. Extra props: defaultOpen, exitDuration, presenceStateReducer, stateReducer, trigger.
- **Usage rules / accessibility:** Guarantees (maintainer notes): not modal: no focus trap and no inert page; no role on the root and it is not a tab stop; the trigger gets no role from the card; the arrow is hidden from assistive tech | Does not do: hover and focus timing, the delays, and closing on Escape; positioning (the app places it; the arrow is the composed Popover's own part); opening on touch: a hover card never opens by touch, so give the same content another way; fetching what it shows; +1 more
- **Related components:** named in its documentation: `DotProvider`, `Popover`, `ProfileCard`

### Icon

- **Import:** `import { Icon } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A box that sizes and colours one glyph.
- **Variants and options:** `name` 680 values (list not reproduced here; read it with zui_get); `size` `12` | `14` | `16` | `20` | `24`; `tone` `neutral` | `info` | `success` | `warning` | `danger` | `accent`; `emphasis` `default` | `muted`
- **Content and text props:** `iconLabel` (string); `children`
- **States:** Not documented
- **Usage rules / accessibility:** Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable.; without an aria-label the icon is hidden from assistive tech | Does not do: inventing glyphs (a name picks one from @zui/icons); being clickable
- **Related components:** named in its documentation: `Box`

### IconButton

- **Import:** `import { IconButton } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A native button that shows only an icon and always carries an accessible label.
- **Variants and options:** `variant` `solid` | `soft` | `outline` | `ghost` [default "ghost"]; `size` `xs` | `sm` | `md` | `lg` [default "md"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `shape` `rounded` | `pill` [default "rounded"]; `type` `button` | `submit` | `reset` [default "button"]; `elementKind` `button` | `link` | `other`
- **Content and text props:** `loadingLabel` (string); `icon` 680 values (list not reproduced here; read it with zui_get); `children`
- **States:** props `isDisabled` (boolean); `isLoading` (boolean); flags written: `data-dot-disabled`, `data-dot-loading`
- **Usage rules / accessibility:** Guarantees (maintainer notes): always has an accessible name (aria-label) and a title; the icon is hidden from assistive tech | Does not do: tooltips beyond the native title; focus management
- **Related components:** Not documented

### Image

- **Import:** `import { Image } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A picture in a frame.
- **Variants and options:** `objectFit` `cover` | `contain` | `fill` | `none` | `scale-down` [default "cover"]; `aspectRatio` (number); `radius` `none` | `chip` | `control` | `card` | `dialog` | `pill`
- **Content and text props:** `loadingContent`; `errorContent`
- **States:** props `loadingStatus` `idle` | `loading` | `loaded` | `error`; flags written: `data-dot-value`
- **Callbacks:** `onLoadingStatusChange (pairs with loadingStatus)` { loadingStatus, reason, event }
- **Usage rules / accessibility:** Needs: one of alt | Does not do: holding loading state (the app sets loadingStatus); choosing a file for light or dark (the app passes src or a source); keyboard handling or focus
- **Related components:** Not documented

### InlineEdit

- **Import:** `import { InlineEdit } from "@zui/view-react"`; ready: `import { InlineEdit } from "@zui/components-react"` (recipe `inlineEdit`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** Text you can click to edit in place: the read view turns into an input with confirm and cancel buttons.
- **Variants and options:** `id` (string); `size` `sm` | `md` | `lg` [default "md"]
- **Content and text props:** `placeholder` (string); `confirmLabel` (string); `cancelLabel` (string); `editLabel` (string); `label`; `errorText`; `valueContent`
- **States:** props `value` (string); `draftValue` (string); `isEditing` (boolean); `isInvalid` (boolean); `isDisabled` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); `hasActions` (boolean) [default true]; flags written: `data-dot-editing`, `data-dot-empty`, `data-dot-invalid`, `data-dot-disabled`, `data-dot-readonly`, `data-dot-required`
- **Callbacks:** `onConfirm` { event }; `onEditingChange (pairs with isEditing)` { isEditing, reason, event }; `onDraftValueChange (pairs with draftValue)` { draftValue, reason, event }; `onValueChange (pairs with value)` { value, reason, event }
- **Ready component:** change callbacks: onEditingChange: edit, escape, close, key, activate, blur; onDraftValueChange: input, reset; onValueChange: activate, key, blur. Extra props: blurAction, defaultDraftValue, defaultEditing, defaultValue, draftStateReducer, stateReducer, valueStateReducer.
- **Usage rules / accessibility:** Needs: one of id; one of editLabel; one of confirmLabel; one of cancelLabel | Guarantees (maintainer notes): no built-in text: every label and message comes from a prop | Does not do: Enter and Escape keys (the ready InlineEdit does); moving focus into the input and back; validation; saving
- **Related components:** Not documented

### Input

- **Import:** `import { Input } from "@zui/view-react"`; ready: `import { Input } from "@zui/components-react"` (recipe `input`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: primitive
- **Purpose:** A text field: an optional label above a bordered control (the native input with optional start and end content and a clear button), then optional helper text and an error message.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` | `ghost` [default "outline"]; `border` `all` | `block-end` | `start` | `none` [default "all"]; `id` (string); `type` (string)
- **Content and text props:** `optionalText` (string); `requiredText` (string); `startIcon` 680 values (list not reproduced here; read it with zui_get); `hasSearchIcon` (boolean); `clearLabel` (string); `revealLabel` (string); `label`; `helperText`; `errorText`
- **States:** props `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); `canClear` (boolean); `isClearing` (boolean); `canReveal` (boolean); `isRevealed` (boolean); `value` (string); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-clearing`, `data-dot-revealed`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, event }; `onRevealedChange (pairs with isRevealed)` { isRevealed, reason, event }
- **Ready component:** change callbacks: onValueChange: input, clear; onRevealedChange: reveal. Extra props: defaultValue, shouldSelectOnFocus, stateReducer.
- **Usage rules / accessibility:** Needs: one of clearLabel; one of revealLabel; one of id | Guarantees (maintainer notes): the clear icon is hidden from assistive tech | Does not do: clearing the value; holding the value; validation; focus management
- **Related components:** named in its documentation: `Icon`

### ItemCard

- **Import:** `import { ItemCard } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A small card for one item of a board or a list, such as a ticket or a business unit: a title, a line of meta values, a status badge and counters.
- **Variants and options:** `titleLevel` `2` | `3` | `4` | `5` | `6` [default "3"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "neutral"]; `variant` `outline` | `soft` [default "outline"]; `padding` `sm` | `md` | `lg` [default "sm"]
- **Content and text props:** `titleText` (string); `metaItems` (list of string); `statusText` (string); `actionLabel` (string); `href` (string); `actionContent`; `children`
- **States:** props `isCurrent` (boolean); `isHighlighted` (boolean); `isActionable` (boolean); `isDisabled` (boolean); flags written: `data-dot-current`, `data-dot-disabled`, `data-dot-highlighted`, `data-dot-value`
- **Callbacks:** `onAction` { event }
- **Usage rules / accessibility:** Guarantees (maintainer notes): isCurrent writes aria-current on the card | Does not do: holding state; moving the card (a board does); opening anything by itself (the action is the app's)
- **Related components:** named in its documentation: `Card`, `MetaList`

### Kanban

- **Import:** `import { Kanban } from "@zui/view-react"`; ready: `import { Kanban } from "@zui/components-react"` (recipe `kanban`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A board of columns, or lanes when vertical, each with a title, a count, an add button and the cards the app draws.
- **Variants and options:** `orientation` `horizontal` | `vertical` [default "horizontal"]; `columnWidth` `narrow` | `medium` | `wide` [default "medium"]; `density` `compact` | `default` [default "default"]; `id` (string)
- **Content and text props:** `emptyText` (string); `addLabel` (string); `collapseLabel` (string); `statusLabel` (string); `collapsedValue` (list of string); `draggedValue` (string); `dropTargetValue` (string)
- **States:** props `canAdd` (boolean); `isCollapsible` (boolean); `isDisabled` (boolean); `isReadOnly` (boolean); `dropIndex` (number); `dropOffset` (number); flags written: `data-dot-disabled`, `data-dot-readonly`
- **Callbacks:** `onAdd` { value, event }; `onToggle` { value, isCollapsed, event }
- **Ready component:** change callbacks: onCardsChange: no reason list; onCollapsedValueChange: no reason list; onGrabbedCardIdChange: no reason list. Extra props: announceStateReducer, canDrag, canDrop, cardLabel, cardRoleDescription, defaultCards, defaultCollapsedValue, defaultGrabbedCardId, moveText, stateReducer, cards, grabbedCardId.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of addLabel; one of collapseLabel | Guarantees (maintainer notes): the collapse button says aria-expanded and aria-controls the column body, and hides the body while the column is collapsed | Does not do: drag and drop; moving cards between columns; keyboard moves and the live announcements for them (the kanban behaviour and the ready Kanban do them); counting the cards (the app sets count); +1 more
- **Related components:** named in its documentation: `Board`

### Kbd

- **Import:** `import { Kbd } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** One keyboard key drawn as a keycap, such as Ctrl, a letter or a symbol.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `variant` `raised` | `flat` | `subtle` [default "raised"]
- **Content and text props:** `children`
- **States:** Not documented
- **Usage rules / accessibility:** Guarantees (maintainer notes): the view adds no role, no aria and no tabindex: screen readers read the text of the key | Does not do: listening for keys; focus or keyboard handling; showing the symbol that fits the operating system
- **Related components:** named in its documentation: `VisuallyHidden`

### KbdGroup

- **Import:** `import { KbdGroup } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A key combination such as Ctrl + K: one outer kbd that holds one Kbd per key, with optional text between the keys.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `variant` `raised` | `flat` | `subtle` [default "raised"]
- **Content and text props:** `keys` (string); `separatorText` (string); `children`
- **States:** Not documented
- **Usage rules / accessibility:** Guarantees (maintainer notes): the view adds no role, no aria and no tabindex: screen readers read the keys and the separator text in order | Does not do: listening for keys; focus or keyboard handling; showing the symbol that fits the operating system
- **Related components:** named in its documentation: `Kbd`

### Link

- **Import:** `import { Link } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A link that takes the reader to another page or place.
- **Variants and options:** `elementKind` `button` | `link` | `other`; `variant` `accent` | `quiet` [default "accent"]; `underline` `hover` | `always` | `none` [default "hover"]
- **Content and text props:** `href` (string); `hasExternalIcon` (boolean); `externalLabel` (string); `children`
- **States:** props `isExternal` (boolean)
- **Usage rules / accessibility:** Guarantees (maintainer notes): it is a native anchor: with href it has the link role, takes focus with Tab and follows with Enter; without href it is an anchor with no role and no focus: a placeholder; the start and end content are hidden from assistive tech | Does not do: holding state; routing (it writes a plain href; a router link is out of scope); visited or disabled looks; setting target or rel other than through isExternal
- **Related components:** Not documented

### ListItem

- **Import:** `import { ListItem } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A list row as a native button, with a text, an optional description and start and end content.
- **Variants and options:** `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `elementKind` `button` | `link` | `other`; `isMultiple` (boolean)
- **Content and text props:** `value` (string); `description` (string); `descriptionContent`; `icon` 680 values (list not reproduced here; read it with zui_get); `endText` (string); `endIcon` 680 values (list not reproduced here; read it with zui_get); `children`
- **States:** props `isSelected` (boolean); `isDisabled` (boolean); `isHighlighted` (boolean); `isExpanded` (boolean); `hasChildren` (boolean); `hasCheckmark` (boolean); `position` (number); `setSize` (number); flags written: `data-dot-disabled`, `data-dot-selected`, `data-dot-highlighted`, `data-dot-expanded`, `data-dot-multiple`
- **Usage rules / accessibility:** Does not do: holding selected state; moving focus between rows; choosing a value
- **Related components:** named in its documentation: `Listbox`, `Menu`, `Select`, `Tree`

### Listbox

- **Import:** `import { Listbox } from "@zui/view-react"`; ready: `import { Listbox } from "@zui/components-react"` (recipe `listbox`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A list of options in groups, with selected and highlighted marks, an empty message, a loading state and a load more button.
- **Variants and options:** `isMultiple` (boolean); `orientation` `vertical` | `horizontal` [default "vertical"]
- **Content and text props:** `expandedValue` (string); `loadMoreText` (string); `emptyText`; `inputValue` (string); `loadingLabel` (string); `statusLabel` (string)
- **States:** props `value` (list of string); `highlightedValue` (string); `isLoading` (boolean); `isLoadingMore` (boolean); `hasMore` (boolean); `hasCheckmark` (boolean) [default true]; `hasMatchHighlight` (boolean); flags written: `data-dot-loading`, `data-dot-loading-more`, `data-dot-empty`, `data-dot-multiple`, `data-dot-disabled`, `data-dot-selected`, `data-dot-highlighted`, `data-dot-expanded`
- **Callbacks:** `onLoadMore` { event }; `onValueChange (pairs with value)` { value, reason, item, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select; onHighlightedValueChange: hover, key, focus. Extra props: defaultHighlightedValue, defaultValue, dir, locale, loop, stateReducer, typeaheadTimeout.
- **Usage rules / accessibility:** Needs: one of loadMoreText | Guarantees (maintainer notes): each option carries role, aria-selected, aria-setsize and aria-posinset; the spinner, the load more button and the status sit outside the listbox element: axe fails aria-required-children for them inside role=listbox | Does not do: selecting; tracking the highlighted option; filtering; keyboard navigation; +5 more
- **Related components:** named in its documentation: `Highlight`

### Menu

- **Import:** `import { Menu } from "@zui/view-react"`; ready: `import { Menu } from "@zui/components-react"` (recipe `menu`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A popup list of actions in groups, with optional group headings, icons, descriptions, disabled rows and a highlighted row.
- **Variants and options:** `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom"]; `submenuVariant` `flyout` | `inline` [default "flyout"]; `submenuPlacement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "end"]; `id` (string); `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `offset` `none` | `xs` | `sm` | `md` | `lg`; `anchorX` (number); `anchorY` (number)
- **Content and text props:** `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string)
- **States:** props `isOpen` (boolean); `expandedValue` (list of string); `highlightedValue` (string); `hasArrow` (boolean); flags written: `data-dot-open`, `data-dot-disabled`, `data-dot-highlighted`
- **Callbacks:** `onBack` { event }; `onSelect` { value, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onExpandedValueChange (pairs with expandedValue)` { expandedValue, item, reason, event }
- **Ready component:** change callbacks: onOpenChange: select, item, escape, outside, close, swipe; onHighlightedValueChange: hover, key; onExpandedValueChange: item, key. Extra props: defaultExpandedValue, defaultHighlightedValue, defaultOpen, dir, expandedStateReducer, listStateReducer, locale, loop, stateReducer, submenuCloseDelay, submenuOpenDelay, typeaheadTimeout, trigger.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of id | Guarantees (maintainer notes): each row carries role menuitem, an id (when id is set) and tabIndex -1; a disabled row carries aria-disabled; no built-in text: labels and group headings come from items; a flyout row carries aria-haspopup menu and aria-expanded; an inline row carries aria-expanded only; aria-controls names the flyout list while it is open | Does not do: holding state: the app keeps isOpen and highlightedValue; keyboard navigation: arrows, Home, End, Enter, Space, Escape and Tab are the host's (the view only writes the hooks); typeahead; moving focus: not on open, and not back to the opener on close; +6 more
- **Related components:** named in its documentation: `DotProvider`, `HoverCard`, `Popover`, `Tooltip`

### Message

- **Import:** `import { Message } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** One chat message: a bubble with an avatar, the author, the time and a delivery status.
- **Variants and options:** `align` `start` | `end` [default "start"]; `variant` `soft` | `solid` | `outline` | `ghost` [default "soft"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "neutral"]; `size` `sm` | `md` [default "md"]; `status` `sending` | `sent` | `delivered` | `read` | `failed`
- **Content and text props:** `author` (string); `metaText` (string); `dateTime` (string); `avatarSrc` (string); `avatarName` (string); `statusText` (string); `retryText` (string); `footerContent`; `children`
- **States:** props `isContinuation` (boolean); flags written: `data-dot-continuation`
- **Callbacks:** `onRetry` { event }
- **Usage rules / accessibility:** Does not do: formatting times or grouping messages into continuations; sending, retrying or storing messages; scrolling or loading history (use Conversation)
- **Related components:** Not documented

### MetaList

- **Import:** `import { MetaList } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A short line of meta values such as a ticket number, a team and a date, with a small mark between them.
- **Variants and options:** `separator` `dot` | `dash` | `slash` [default "dot"]
- **Content and text props:** `items` (list of string)
- **States:** no state props; flags written: `data-dot-value`
- **Usage rules / accessibility:** Guarantees (maintainer notes): the separator is hidden from assistive tech | Does not do: holding state; being clickable; sorting or shortening the values
- **Related components:** Not documented

### Meter

- **Import:** `import { Meter } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A read-only gauge that shows a measured value inside a known range, with optional low, high and best-value zones, bound marks and a blocky segmented look.
- **Variants and options:** `min` (number); `max` (number); `size` `sm` | `md` | `lg` [default "md"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`
- **Content and text props:** `label` (string); `valueText` (string)
- **States:** props `value` (number); `low` (number); `high` (number); `optimum` (number); `hasValueText` (boolean); `segments` (number); flags written: `data-dot-tone`
- **Usage rules / accessibility:** Guarantees (maintainer notes): zone is never colour alone: aria-valuetext is always written and hasValueText shows it; put the level in valueText, for example "Strong"; the app must name the meter: pass label, aria-label or aria-labelledby; the meter is never focusable and has no tab stop | Does not do: progress of a task (use Progress); formatting numbers or units (pass valueText); being edited or clicked; holding state
- **Related components:** named in its documentation: `Progress`

### NotificationCenter

- **Import:** `import { NotificationCenter } from "@zui/view-react"`; ready: `import { NotificationCenter } from "@zui/components-react"` (recipe `notificationCenter`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A bell button with an unread count that opens a panel of recent notifications: a header with the title and a mark-all-read action, an optional filter row, the list, and a view-all link.
- **Variants and options:** `placement` `bottom-end` | `bottom-start` [default "bottom-end"]; `size` `sm` | `md` [default "md"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `id` (string)
- **Content and text props:** `readIds` (list of string); `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string); `triggerLabel` (string); `titleText` (string); `markAllReadText` (string); `viewAllText` (string); `viewAllHref` (string); `unreadLabel` (string); `loadingLabel` (string); `statusLabel` (string); `emptyText`; `tabsContent`
- **States:** props `unreadTotal` (number); `maxCount` (number) [default 99]; `isOpen` (boolean); `isLoading` (boolean); flags written: `data-dot-open`, `data-dot-loading`
- **Callbacks:** `onBack` { event }; `onMarkAllRead` { event }; `onItemSelect` { value, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Ready component:** change callbacks: onOpenChange: trigger, escape, outside, close, swipe; onReadIdsChange: no reason list. Extra props: announceStateReducer, defaultOpen, defaultReadIds, dismissOnFocusOut, dismissOnOutsidePress, exitDuration, initialFocus, isModal, portalContainer, presenceStateReducer, readIdsStateReducer, stateReducer, statusText.
- **Usage rules / accessibility:** Needs: one of id; one of triggerLabel | Guarantees (maintainer notes): the bell name says the count, so the badge is hidden from screen readers | Does not do: keeping the open state or the read state: the app does; fetching notifications or closing on Escape and outside click (the behaviour layer does)
- **Related components:** named in its documentation: `DotProvider`, `HoverCard`, `Popover`, `Tabs`, `Tooltip`

### NumberField

- **Import:** `import { NumberField } from "@zui/view-react"`; ready: `import { NumberField } from "@zui/components-react"` (recipe `numberField`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A text field for a number with a decrement and an increment button.
- **Variants and options:** `min` (number); `max` (number); `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` [default "outline"]; `border` `all` | `block-end` | `start` | `none` [default "all"]; `buttonLayout` `sides` | `stacked` [default "sides"]; `id` (string); `name` (string); `autoComplete` (string); `form` (string)
- **Content and text props:** `clearLabel` (string); `label`; `helperText`; `errorText`; `optionalText` (string); `requiredText` (string); `unitText` (string); `decrementLabel` (string); `incrementLabel` (string); `placeholder` (string); `enterKeyHint` (string)
- **States:** props `value` (string); `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); `canClear` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, event }
- **Ready component:** change callbacks: onValueChange: input, clear, increment, decrement. Extra props: defaultValue, largeStep, shouldStepOnWheel, stateReducer, step.
- **Usage rules / accessibility:** Needs: one of decrementLabel; one of incrementLabel; one of id | Guarantees (maintainer notes): the text input has the spinbutton role, with aria-valuenow (only when the value is a plain number), aria-valuemin and aria-valuemax; the label, unit, helper text and error text are tied to the input by id and read as its name and description; an invalid field shows the error as words with a cue and sets aria-invalid, never colour alone | Does not do: holding the value: the app keeps it and writes it back after each onValueChange; parsing, formatting or rounding the number; stepping the number: the callback sends the current value, the app adds or subtracts its own step and keeps it between min and max; arrow, page, home and end keys, and hold to repeat: the app adds them with onKeyDown and slotProps
- **Related components:** named in its documentation: `Input`

### PageHeader

- **Import:** `import { PageHeader } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: pattern
- **Purpose:** The top of a page: an optional breadcrumb, a back button, the title, status badges, a description, actions and a tabs row.
- **Variants and options:** `headingLevel` `1` | `2` | `3` | `4` | `5` | `6` [default "1"]; `isSticky` (boolean); `size` `sm` | `md` [default "md"]
- **Content and text props:** `children`; `description` (string); `descriptionContent`; `breadcrumbContent`; `metaContent`; `actionsContent`; `tabsContent`; `backLabel` (string)
- **States:** props `hasBackButton` (boolean); `hasDivider` (boolean); flags written: `data-dot-sticky`
- **Callbacks:** `onBack` { event }
- **Usage rules / accessibility:** Does not do: going back: onBack tells the app; drawing a breadcrumb or tabs of its own; holding state
- **Related components:** named in its documentation: `Button`, `Menu`, `SplitButton`, `Tabs`

### Pagination

- **Import:** `import { Pagination } from "@zui/view-react"`; ready: `import { Pagination } from "@zui/components-react"` (recipe `pagination`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A bar to move between pages of records: a count text, an optional page size select and previous and next arrows with the page text between them.
- **Variants and options:** `recordSelectId` (string)
- **Content and text props:** `countText`; `recordSelectPlaceholder` (string); `recordSearchLabel` (string); `recordSearchPlaceholder` (string); `recordEmptyText`; `recordClearLabel` (string); `recordClearAllText` (string); `pageSizeOptions` (list of number); `previousArrowLabel` (string); `nextArrowLabel` (string); `pageText`; `recordLabel` (string)
- **States:** props `hasRecordSearch` (boolean); `hasRecordClear` (boolean); `recordValue` (list of string); `pageSize` (number); `isRecordOpen` (boolean); `recordInputValue` (string); `recordHighlightedValue` (string); `page` (number); `pageCount` (number); `isNextArrowDisabled` (boolean); `isPreviousArrowDisabled` (boolean); flags written: `data-dot-record-open`
- **Callbacks:** `onPreviousClick` { event }; `onNextClick` { event }; `onRecordOpenChange (pairs with isRecordOpen)` { isRecordOpen, isOpen, reason, event }; `onRecordValueChange (pairs with recordValue)` { value, reason, item, event }; `onPageSizeChange (pairs with pageSize)` { pageSize, reason, event }; `onRecordInputValueChange (pairs with recordInputValue)` { inputValue, reason, event }; `onRecordHighlightedValueChange (pairs with recordHighlightedValue)` { highlightedValue, reason, event }; `onPageChange (pairs with page)` { page, reason, event }
- **Ready component:** change callbacks: onRecordOpenChange: trigger, select, escape, outside; onRecordValueChange: select, remove, clear; onPageSizeChange: select, remove, clear; onRecordInputValueChange: input, clear; onRecordHighlightedValueChange: hover, key; onPageChange: prev, next. Extra props: defaultPage, defaultPageSize, defaultRecordOpen, pageSizeStateReducer, recordOpenStateReducer, stateReducer.
- **Usage rules / accessibility:** Needs: one of previousArrowLabel; one of nextArrowLabel | Does not do: changing the page: the app owns the page and the page size, and writes the new page and texts back; counting records or building the page text
- **Related components:** Not documented

### Panel

- **Import:** `import { Panel } from "@zui/view-react"`; ready: `import { Panel } from "@zui/components-react"` (recipe `dialog`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A panel that opens over the page from any edge, any corner or the center, with an optional scrim, header, body and footer.
- **Variants and options:** `side` `start` | `end` | `block-start` | `block-end` | `center` [default "end"]; `align` `start` | `end`; `width` `sm` | `md` | `lg` | `auto` [default "md"]; `height` `short` | `medium` | `tall`; `isPeek` (boolean); `isContained` (boolean); `canDismiss` (boolean) [default true]; `padding` `none` | `sm` | `md` | `lg` [default "md"]; `collapsedHeight` `short` | `medium` | `tall`
- **Content and text props:** `titleText` (string); `descriptionText` (string); `headerContent`; `footerContent`; `closeLabel` (string); `collapseLabel` (string); `maximizeLabel` (string); `children`
- **States:** props `isOpen` (boolean); `isClosing` (boolean); `isAlert` (boolean); `hasCloseButton` (boolean) [default true]; `isCollapsible` (boolean); `isCollapsed` (boolean); `isMaximizable` (boolean); `isMaximized` (boolean); `isDraggable` (boolean); `isResizable` (boolean); `hasGrabber` (boolean) [default true]; flags written: `data-dot-open`, `data-dot-closing`, `data-dot-collapsed`, `data-dot-maximized`, `data-dot-draggable`, `data-dot-dismissible`, `data-dot-peek`, `data-dot-contained`
- **Callbacks:** `onOpenChange (pairs with isOpen)` { isOpen, reason, event }; `onCollapsedChange (pairs with isCollapsed)` { isCollapsed, reason, event }; `onMaximizedChange (pairs with isMaximized)` { isMaximized, reason, event }
- **Ready component:** change callbacks: onOpenChange: close, dismiss, escape; onCollapsedChange: toggle; onMaximizedChange: toggle. Extra props: closeOnEscape, defaultOpen, dismissOnOutsidePress, exitDuration, initialFocus, isModal, portalContainer, presenceStateReducer, stateReducer, trigger.
- **Usage rules / accessibility:** Needs: one of closeLabel; one of collapseLabel; one of titleText, aria-label, aria-labelledby; one of maximizeLabel | Guarantees (maintainer notes): with isAlert the surface is role alertdialog and modal; the surface is role dialog with aria-modal while the scrim is drawn; the title names it when the panel has an id; with an id on the Panel and descriptionText set, the surface carries aria-describedby that points at the description line; app ids come first | Does not do: holding state: the app keeps isOpen, isCollapsed and isMaximized; dragging and resizing: the app moves the panel and sets the size; closing on Escape; trapping focus, moving focus in or returning it to the opener; +4 more
- **Related components:** Not documented

### Popover

- **Import:** `import { Popover } from "@zui/view-react"`; ready: `import { Popover } from "@zui/components-react"` (recipe `popover`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A bordered, elevated surface drawn in place.
- **Variants and options:** `padding` `none` | `sm` | `md` | `lg` [default "none"]; `width` `auto` | `trigger` | `sm` | `md` | `lg` [default "auto"]; `size` `sm` | `md` | `lg`; `maxWidth` `auto` | `sm` | `md` | `lg`; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` | `inverse`; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `offset` `none` | `xs` | `sm` | `md` | `lg`; `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end`; `anchorX` (number); `anchorY` (number); `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]
- **Content and text props:** `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string); `children`
- **States:** props `hasArrow` (boolean); `isOpen` (boolean); `isClosing` (boolean); flags written: `data-dot-open`, `data-dot-closing`
- **Callbacks:** `onBack` { event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }
- **Ready component:** change callbacks: onOpenChange: close, swipe. Extra props: defaultOpen, dismissOnFocusOut, dismissOnOutsidePress, exitDuration, initialFocus, isModal, portalContainer, presenceStateReducer, stateReducer, trigger.
- **Usage rules / accessibility:** Needs: one of sheetCloseLabel | Guarantees (maintainer notes): the arrow is hidden from assistive tech | Does not do: opening and closing (isOpen only decides whether hidden is written); positioning (the host measures, flips and moves the panel; the view only writes the props); the backdrop, the swipe gesture and the choice between sheet and popover (the behaviour package does them; the view draws the sheet when presentation is sheet); ending the exit animation (whoever sets isClosing clears it); +4 more
- **Related components:** named in its documentation: `DotProvider`, `HoverCard`, `Menu`, `Surface`, `Tooltip`

### Pressable

- **Import:** `import { Pressable } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A bare button that only does behaviour: reset, focus ring, press feedback and disabled.
- **Variants and options:** `type` `button` | `submit` | `reset` [default "button"]; `elementKind` `button` | `link` | `other`
- **Content and text props:** `children`
- **States:** props `isDisabled` (boolean); `isLoading` (boolean); `isSelected` (boolean); flags written: `data-dot-disabled`, `data-dot-loading`, `data-dot-selected`
- **Callbacks:** `onSelectedChange (pairs with isSelected)` { isSelected, reason, event }
- **Usage rules / accessibility:** Guarantees (maintainer notes): a toggle never loses aria-pressed: isSelected unset writes none, false writes "false", true writes "true" | Does not do: colours and sizes; holding pressed or selected state (it only shows isSelected); focus management
- **Related components:** Not documented

### ProfileCard

- **Import:** `import { ProfileCard } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A card that sums up a person or record: picture, name, role, status, a few facts and actions.
- **Variants and options:** `name` (string); `nameLevel` `h2` | `h3` | `h4` | `h5` | `h6` [default "h3"]; `presence` `online` | `away` | `busy` | `offline`; `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `ghost` [default "outline"]; `id` (string)
- **Content and text props:** `title` (string); `subtitle` (string); `src` (string); `avatarFallbackText` (string); `presenceLabel` (string); `statusText` (string); `statusContent`; `actionContent`; `children`
- **States:** props `isLoading` (boolean); flags written: `data-dot-loading`, `data-dot-value`
- **Usage rules / accessibility:** Guarantees (maintainer notes): the facts are a native description list: no role, one dt and one dd per fact; isLoading hides the headings, status, facts and actions and writes aria-busy | Does not do: fetching the person or the record; updating presence; handling the actions (the app's buttons do)
- **Related components:** named in its documentation: `HoverCard`

### Progress

- **Import:** `import { Progress } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A bar that shows how far a task has got, such as an upload, an import or a setup, or that work is going on when the amount is unknown.
- **Variants and options:** `max` (number); `size` `sm` | `md` | `lg` [default "md"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "accent"]
- **Content and text props:** `label` (string)
- **States:** props `value` (number); `hasValueText` (boolean); `isIndeterminate` (boolean); flags written: `data-dot-indeterminate`
- **Usage rules / accessibility:** Guarantees (maintainer notes): tone is extra meaning only: put the status in the label text, for example "Upload failed", or turn on hasValueText to write the share as text; the app must name the bar: pass label, aria-label or aria-labelledby; the bar is never focusable and has no tab stop | Does not do: circular progress (use Spinner for a ring); steps or a wizard; a buffer segment (a second, lighter fill); being clickable; +1 more
- **Related components:** Not documented

### Radio

- **Import:** `import { Radio } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A labelled radio on a visually hidden native radio, with a round control that shows an inner dot, optional helper text and an optional error message.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `variant` `ghost` | `outline` [default "ghost"]; `requiredMark` `show` | `hide` [default "show"]; `id` (string)
- **Content and text props:** `optionalText` (string); `requiredText` (string); `label`; `helperText`; `errorText`
- **States:** props `isSelected` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); flags written: `data-dot-selected`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-value`
- **Callbacks:** `onPointerDown` { event }; `onMouseEnter` { event }; `onMouseLeave` { event }; `onSelectedChange (pairs with isSelected)` { isSelected, reason, event }
- **Usage rules / accessibility:** Needs: one of id; one of label, aria-label, aria-labelledby | Guarantees (maintainer notes): the circle and the dot are hidden from assistive tech | Does not do: holding selected state; clearing the other radios of a group; blocking a change while read-only; generating an id; +1 more
- **Related components:** Not documented

### RadioGroup

- **Import:** `import { RadioGroup } from "@zui/view-react"`; ready: `import { RadioGroup } from "@zui/components-react"` (recipe `radioGroup`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A labelled group of radios, drawn from a list of items.
- **Variants and options:** `orientation` `vertical` | `horizontal` [default "vertical"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `ghost` | `outline` [default "ghost"]; `layout` `stack` | `grid` [default "stack"]; `columns` `1` | `2` | `3` | `4` | `5` | `6` | `12`; `minItemWidth` `narrow` | `medium` | `wide` | `wider` | `widest`; `name` (string); `id` (string)
- **Content and text props:** `requiredText` (string); `optionalText` (string); `label`; `helperText`; `errorText`; `children`
- **States:** props `value` (string); `isDisabled` (boolean); `isInvalid` (boolean); `isRequired` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-required`, `data-dot-selected`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, event }
- **Ready component:** change callbacks: onValueChange: select. Extra props: defaultValue, stateReducer.
- **Usage rules / accessibility:** Needs: one of id; one of label, aria-label, aria-labelledby | Does not do: holding the value: the app keeps it; keyboard beyond the native one; validation; a read-only state
- **Related components:** named in its documentation: `Radio`

### Rating

- **Import:** `import { Rating } from "@zui/view-react"`; ready: `import { Rating } from "@zui/components-react"` (recipe `rating`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: primitive
- **Purpose:** A star rating: pick a value out of max, with optional half steps, or show a rating read-only.
- **Variants and options:** `max` (number) [default 5]; `canPickHalf` (boolean); `size` `sm` | `md` | `lg` [default "md"]; `tone` `warning` | `accent` | `neutral` [default "warning"]; `name` (string); `id` (string)
- **Content and text props:** `icon` 680 values (list not reproduced here; read it with zui_get) [default "star"]; `filledIcon` 680 values (list not reproduced here; read it with zui_get) [default "star-filled"]; `itemText` (string); `valueText` (string)
- **States:** props `value` (number) [default 0]; `highlightedValue` (number); `isReadOnly` (boolean); `isDisabled` (boolean); `isRequired` (boolean); flags written: `data-dot-readonly`, `data-dot-disabled`, `data-dot-required`, `data-dot-allow-half`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select, key; onHighlightedValueChange: hover, key. Extra props: defaultHighlightedValue, defaultValue, dir, stateReducer.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of valueText; one of itemText; one of name, id | Does not do: holding the value; clearing a rating by clicking the picked star again; tracking the pointer for a hover preview: the app sets highlightedValue
- **Related components:** Not documented

### RecordItem

- **Import:** `import { RecordItem } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** One row of a feed of records, such as a conversation or a notification: a title button, optional avatar, meta text, preview, status badge and trailing action buttons.
- **Variants and options:** `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "neutral"]; `density` `classic` | `compact` [default "classic"]; `variant` `ghost` | `outline` | `soft` [default "ghost"]; `size` `sm` | `md` [default "md"]; `elementKind` `button` | `link` | `other`; `pressArea` `title` | `row` [default "title"]; `id` (string)
- **Content and text props:** `description` (string); `descriptionContent`; `metaText` (string); `statusText` (string); `avatarName` (string); `avatarSrc` (string); `mediaIcon` 680 values (list not reproduced here; read it with zui_get); `thumbnailSrc` (string); `unreadLabel` (string); `value` (string); `children`
- **States:** props `isUnread` (boolean); `isCurrent` (boolean); `isDisabled` (boolean); flags written: `data-dot-unread`, `data-dot-current`, `data-dot-disabled`
- **Callbacks:** `onAction` { value, event }
- **Usage rules / accessibility:** Guarantees (maintainer notes): unread and current are never colour only: hidden words, a dot, a bolder title and aria-current | Does not do: holding which record is open; marking a record as read; moving focus between rows; formatting the meta time
- **Related components:** named in its documentation: `RecordList`

### RecordList

- **Import:** `import { RecordList } from "@zui/view-react"`; ready: `import { RecordList } from "@zui/components-react"` (recipe `recordList`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A feed of records, such as a conversation list or a notification panel: RecordItem rows in groups, with an empty message, a loading state and a load more button.
- **Variants and options:** `density` `classic` | `compact` [default "classic"]; `pressArea` `title` | `row` [default "title"]; `variant` `ghost` | `outline` | `soft` [default "ghost"]; `size` `sm` | `md` [default "md"]; `hasDividers` (boolean); `id` (string)
- **Content and text props:** `unreadLabel` (string); `emptyText`; `loadingLabel` (string); `loadMoreText` (string); `children`
- **States:** props `currentValue` (string); `isLoading` (boolean); `isLoadingMore` (boolean); `hasMore` (boolean); flags written: `data-dot-loading`, `data-dot-loading-more`, `data-dot-empty`, `data-dot-dividers`, `data-dot-unread`, `data-dot-disabled`, `data-dot-current`
- **Callbacks:** `onItemAction` { value, actionValue, event }; `onLoadMore` { event }; `onCurrentValueChange (pairs with currentValue)` { currentValue, reason, event }
- **Ready component:** change callbacks: onCurrentValueChange: item. Extra props: defaultCurrentValue, defaultHighlightedValue, dir, locale, stateReducer, typeaheadTimeout.
- **Usage rules / accessibility:** Guarantees (maintainer notes): one native list per group, so a screen reader counts the rows; a group with a label is named by it when id is set | Does not do: holding which record is open; loading the next page by itself; moving focus between rows
- **Related components:** named in its documentation: `Conversation`, `RecordItem`

### Repeater

- **Import:** `import { Repeater } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: pattern
- **Purpose:** Rows of fields for line items, under column headers, with add and remove buttons, row errors and a footer for totals.
- **Variants and options:** `layout` `table` | `stack` [default "table"]; `size` `sm` | `md` | `lg` [default "md"]; `id` (string)
- **Content and text props:** `numberText` (string); `addText` (string); `removeText` (string); `emptyText` (string); `requiredText` (string); `label`; `errorText`; `footerContent`
- **States:** props `hasRowNumbers` (boolean); `canAdd` (boolean) [default true]; `maxRows` (number); `minRows` (number) [default 0]; `isReadOnly` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); flags written: `data-dot-readonly`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-empty`, `data-dot-required`
- **Callbacks:** `onAdd` { event }; `onRemove` { value, index, event }
- **Usage rules / accessibility:** Needs: one of label, aria-label, aria-labelledby; one of id; one of removeText; one of numberText | Does not do: holding the rows; validation; moving focus after an add or a remove; sums or totals; +1 more
- **Related components:** Not documented

### ScrollArea

- **Import:** `import { ScrollArea } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A sized box whose content scrolls, with a keyboard-reachable named scrolling region and styled scrollbars.
- **Variants and options:** `orientation` `vertical` | `horizontal` | `both` [default "vertical"]; `scrollbarVisibility` `auto` | `always` | `hover` | `scroll` [default "auto"]; `scrollbarSize` `thin` | `regular` | `thick` [default "regular"]; `edge` `line` | `none` [default "line"]; `maxBlockSize` `list` | `none` [default "list"]
- **Content and text props:** `label` (string); `children`
- **States:** props `hasOverflowStart` (boolean); `hasOverflowEnd` (boolean); `isScrolling` (boolean); flags written: `data-dot-scrolling`
- **Callbacks:** `onScroll` { event }
- **Usage rules / accessibility:** Needs: one of label, aria-labelledby | Guarantees (maintainer notes): the scrolling region is always a tab stop, so the keyboard can scroll it; the scrollbars, thumbs and corner are hidden from assistive technology; native scrolling stays the real control | Does not do: holding state; measuring the content or placing the thumb (the app does it); dragging the thumb; scrolling to a position
- **Related components:** Not documented

### Segment

- **Import:** `import { Segment } from "@zui/view-react"`; ready: `import { Segment } from "@zui/components-react"` (recipe `toggleGroup`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A row of cells where the app shows which are picked: a radio row (one pick) or a row of toggle buttons (many picks).
- **Variants and options:** `isAttached` (boolean); `selectionMode` `single` | `multiple` [default "single"]; `orientation` `horizontal` | `vertical` [default "horizontal"]; `width` `auto` | `full` [default "auto"]; `variant` `outline` | `soft` | `ghost` | `solid` [default "outline"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `size` `sm` | `md` | `lg` [default "md"]
- **Content and text props:** `children`
- **States:** props `value` (list of string); `highlightedValue` (string); flags written: `data-dot-empty`, `data-dot-attached`, `data-dot-disabled`, `data-dot-selected`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, item, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select, toggle; onHighlightedValueChange: key, focus, select. Extra props: defaultHighlightedValue, defaultValue, dir, loop, selectionFollowsFocus, stateReducer.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby | Guarantees (maintainer notes): single mode: the root is a radiogroup and each cell is a radio with aria-checked; multiple mode: the root is a group and each cell is a toggle button with aria-pressed | Does not do: holding state: the app keeps the picked value and sets it from onValueChange; keyboard in the view: the one tab stop is written (roving tabIndex); the arrow keys, Home, End, and the highlight they move are the behaviour layer's
- **Related components:** Not documented

### Select

- **Import:** `import { Select } from "@zui/view-react"`; ready: `import { Select } from "@zui/components-react"` (recipe `select`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A drop-down to pick one or many options, with optional search, clear button, label, helper and error text.
- **Variants and options:** `id` (string); `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom"]; `isMultiple` (boolean); `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` | `ghost` [default "outline"]; `shape` `rounded` | `pill` [default "rounded"]; `border` `all` | `block-end` | `start` | `none` [default "all"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `name` (string); `form` (string); `anchorX` (number); `anchorY` (number); `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `offset` `none` | `xs` | `sm` | `md` | `lg`
- **Content and text props:** `loadMoreText` (string); `placeholder` (string); `searchPlaceholder` (string); `searchLabel` (string); `searchIcon` 680 values (list not reproduced here; read it with zui_get); `clearSearchLabel` (string); `optionalText` (string); `requiredText` (string); `emptyText`; `loadingLabel` (string); `statusLabel` (string); `clearLabel` (string); `removeLabel` (string); `clearAllText` (string); `headerContent`; `footerContent`; `label`; `helperText`; `errorText`; `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string)
- **States:** props `value` (list of string); `highlightedValue` (string); `isOpen` (boolean); `canSearch` (boolean); `canClear` (boolean); `canClearSearch` (boolean); `isClearing` (boolean); `hasCheckmark` (boolean) [default true]; `isDisabled` (boolean); `isInvalid` (boolean); `isRequired` (boolean); `isReadOnly` (boolean); `isLoading` (boolean); `isLoadingMore` (boolean); `hasMore` (boolean); `inputValue` (string); `hasArrow` (boolean); flags written: `data-dot-open`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-loading`, `data-dot-loading-more`, `data-dot-clearing`, `data-dot-multiple`
- **Callbacks:** `onBack` { event }; `onLoadMore` { event }; `onScroll` { event }; `onValueChange (pairs with value)` { value, reason, item, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select, remove, clear; onHighlightedValueChange: hover, key; onOpenChange: trigger, select, escape, outside, close, swipe; onInputValueChange: input, clear. Extra props: announceStateReducer, autoHighlight, clearAfter, debounce, defaultHighlightedValue, defaultInputValue, defaultOpen, defaultValue, dir, filter, filterStateReducer, locale, loop, matchMode, minLength, openStateReducer, stateReducer, statusText, typeaheadTimeout.
- **Usage rules / accessibility:** Needs: one of id; one of clearLabel; one of searchLabel; one of clearSearchLabel; one of removeLabel | Guarantees (maintainer notes): the combobox role and ARIA sit on exactly one element: the trigger button; no built-in text: every label and message comes from a prop | Does not do: opening or closing; filtering options; choosing or removing values; keyboard handling; +6 more
- **Related components:** named in its documentation: `Button`, `DotProvider`, `HoverCard`, `Icon`, `Listbox`, `Menu`, `Popover`, `Tooltip`

### SideNav

- **Import:** `import { SideNav } from "@zui/view-react"`; ready: `import { SideNav } from "@zui/components-react"` (recipe `sideNav`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** Sidebar navigation: sections of links with icons and counts, nested rows, the current page, and a collapsed icon rail.
- **Variants and options:** `size` `sm` | `md` [default "md"]; `id` (string)
- **Content and text props:** `label` (string); `headerContent`; `footerContent`
- **States:** props `value` (string); `expandedValue` (list of string); `isCollapsed` (boolean); `tooltipValue` (string); flags written: `data-dot-collapsed`, `data-dot-expanded`, `data-dot-disabled`, `data-dot-current`, `data-dot-active`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, item, event }; `onExpandedValueChange (pairs with expandedValue)` { expandedValue, reason, item, event }; `onTooltipValueChange (pairs with tooltipValue)` { tooltipValue, reason, event }
- **Ready component:** change callbacks: onValueChange: item; onExpandedValueChange: toggle; onTooltipValueChange: hover, focus, blur. Extra props: defaultCollapsed, defaultExpandedValue, defaultTooltipValue, defaultValue, expandedStateReducer, stateReducer, tooltipStateReducer, valueStateReducer, onCollapsedChange.
- **Usage rules / accessibility:** Needs: one of label, aria-labelledby | Does not do: routing: onValueChange gives the row and the app navigates; opening or closing the rail: the app sets isCollapsed; deciding which row has the tooltip: the app sets tooltipValue from onTooltipValueChange; arrow keys: Tab and Enter are native; +1 more
- **Related components:** Not documented

### Skeleton

- **Import:** `import { Skeleton } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A grey placeholder shown while content loads.
- **Variants and options:** `shape` `text` | `rect` | `circle` [default "text"]; `animation` `pulse` | `wave` | `none` [default "pulse"]
- **Content and text props:** `children`
- **States:** props `isLoading` (boolean) [default true]; `lines` (number) [default 1]; flags written: `data-dot-loading`
- **Usage rules / accessibility:** Does not do: holding state; hiding itself after a delay
- **Related components:** Not documented

### Slider

- **Import:** `import { Slider } from "@zui/view-react"`; ready: `import { Slider } from "@zui/components-react"` (recipe `slider`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** Picks a number, or a range of numbers, by moving a thumb along a track.
- **Variants and options:** `min` (number); `max` (number); `step` (number) [default 1]; `dir` `ltr` | `rtl`; `orientation` `horizontal` | `vertical` [default "horizontal"]; `size` `sm` | `md` | `lg` [default "md"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `id` (string)
- **Content and text props:** `thumbLabels` (list of string); `valueTexts` (list of string); `label` (string); `valueText` (string); `helperText`; `errorText`
- **States:** props `value` (list of number); `largeStep` (number); `hasValueText` (boolean); `isDisabled` (boolean); `isReadOnly` (boolean); `isInvalid` (boolean); `draggedThumb` (number); flags written: `data-dot-disabled`, `data-dot-readonly`, `data-dot-invalid`, `data-dot-in-range`
- **Callbacks:** `onValueChangeEnd` { value, reason, event }; `onThumbPointerDown` { index, event }; `onValueChange (pairs with value)` { value, reason, event }
- **Ready component:** change callbacks: onValueChange: drag, increment, decrement, first, last; onValueChangeEnd: increment, decrement, first, last. Extra props: defaultValue, minStepsBetween, stateReducer.
- **Usage rules / accessibility:** Needs: one of label, thumbLabels, aria-label, aria-labelledby | Guarantees (maintainer notes): every thumb is a slider with aria-valuemin, aria-valuemax and aria-valuenow; a range thumb stops at its neighbour; every thumb is named: thumbLabels, then label, then aria-label; the builder warns when none is given; the value is never shown by colour alone: aria-valuetext and the value text carry it | Does not do: moving the thumbs by pointer (behaviour package); snapping to marks (the behaviour package); formatting numbers (pass valueTexts); typing an exact value (use NumberField); +1 more
- **Related components:** named in its documentation: `NumberField`

### Spinner

- **Import:** `import { Spinner } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A turning ring: something is loading, time unknown.
- **Variants and options:** `size` `xs` | `sm` | `md` | `lg` [default "md"]
- **States:** Not documented
- **Usage rules / accessibility:** Guarantees (maintainer notes): never writes aria-valuenow: progress is unknown | Does not do: showing a value or percentage; hiding or showing itself (the caller decides when to draw it); colours of its own (it uses the current text colour)
- **Related components:** Not documented

### SplitButton

- **Import:** `import { SplitButton } from "@zui/view-react"`; ready: `import { SplitButton } from "@zui/components-react"` (recipe `splitButton`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** One main action button joined to a small chevron button that opens a menu of related actions.
- **Variants and options:** `variant` `solid` | `outline` [default "outline"]; `size` `xs` | `sm` | `md` | `lg` [default "md"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `shape` `rounded` | `pill` [default "rounded"]; `width` `auto` | `full` [default "auto"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `offset` `none` | `xs` | `sm` | `md` | `lg`; `id` (string)
- **Content and text props:** `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string); `menuLabel` (string); `children`
- **States:** props `isDisabled` (boolean); `isLoading` (boolean); `hasSeparator` (boolean) [default true]; `isOpen` (boolean); `shouldOpenOnHover` (boolean); `openDelay` (number); `highlightedValue` (string); `expandedValue` (list of string); flags written: `data-dot-disabled`, `data-dot-loading`, `data-dot-open`
- **Callbacks:** `onBack` { event }; `onClick` { event }; `onSelect` { value, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onExpandedValueChange (pairs with expandedValue)` { expandedValue, item, reason, event }
- **Ready component:** change callbacks: onOpenChange: trigger, select, close, swipe; onHighlightedValueChange: hover, key; onExpandedValueChange: item, key. Extra props: defaultExpandedValue, defaultHighlightedValue, defaultOpen, dir, expandedStateReducer, listStateReducer, locale, loop, stateReducer, submenuCloseDelay, submenuOpenDelay, typeaheadTimeout.
- **Usage rules / accessibility:** Needs: one of menuLabel | Guarantees (maintainer notes): the pair has the group role; the chevron button carries aria-haspopup menu and aria-expanded, and its name comes from menuLabel; the chevron button is aria-controls of the menu list when id is set; no built-in text: the label, the menu rows and menuLabel come from the app | Does not do: holding state: the app keeps isOpen; opening on hover or after openDelay: shouldOpenOnHover and openDelay are values for the app; keyboard: ArrowDown, Enter and Space on the chevron button open the menu and Escape closes it and returns focus to the chevron button, all in the app's code; moving focus into the menu or back to the chevron button; +3 more
- **Related components:** named in its documentation: `Button`, `DotProvider`, `HoverCard`, `Menu`, `Popover`, `Tooltip`

### Splitter

- **Import:** `import { Splitter } from "@zui/view-react"`; ready: `import { Splitter } from "@zui/components-react"` (recipe `splitter`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** Lays out two or more panes side by side or stacked, with a draggable handle between each pair.
- **Variants and options:** `orientation` `horizontal` | `vertical` [default "horizontal"]; `size` `sm` | `md` | `lg` [default "md"]; `id` (string)
- **Content and text props:** `sizes` (list of number); `handleLabel` (string)
- **States:** props `hasGrip` (boolean); `isDisabled` (boolean); `isResizing` (boolean); flags written: `data-dot-disabled`, `data-dot-resizing`, `data-dot-empty`, `data-dot-collapsed`
- **Callbacks:** `onResizeStart` { index, event }
- **Ready component:** change callbacks: onCollapsedValueChange: no reason list; onSizesChange: no reason list. Extra props: defaultCollapsedValue, defaultSizes, dir, largeStep, stateReducer, step, collapsedValue, onResizeEnd.
- **Usage rules / accessibility:** Needs: one of handleLabel | Guarantees (maintainer notes): every handle is a separator with aria-valuenow, aria-valuemin, aria-valuemax and aria-controls pointing at the pane before it; aria-orientation of a handle is the opposite of the layout (side by side panes have vertical handles); the handle line, its focus ring and its active look hold in forced-colors mode | Does not do: dragging, key steps or collapsing (the ready Splitter or the behaviour package; the view only gives onResizeStart and the key events of its root); remembering sizes between visits; measuring the container; holding state
- **Related components:** Not documented

### Stat

- **Import:** `import { Stat } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** One statistic: a label, its value, the change since the last period with a trend arrow, and small helper text.
- **Variants and options:** `id` (string); `trend` `up` | `down` | `flat`; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` [default "neutral"]; `size` `sm` | `md` | `lg` [default "md"]
- **Content and text props:** `label` (string); `labelContent`; `valueText` (string); `valueContent`; `deltaText` (string); `deltaContent`; `trendLabel` (string); `helperText`
- **States:** props `isLoading` (boolean); flags written: `data-dot-loading`
- **Usage rules / accessibility:** Needs: one of label, aria-label, aria-labelledby; one of trendLabel | Does not do: formatting or rounding numbers; picking the tone from the trend; updating the value live
- **Related components:** named in its documentation: `Badge`

### Stepper

- **Import:** `import { Stepper } from "@zui/view-react"`; ready: `import { Stepper } from "@zui/components-react"` (recipe `stepper`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** An ordered list of steps with a status, to show where the user is in a flow, like the stops on a bus route.
- **Variants and options:** `orientation` `horizontal` | `vertical` [default "horizontal"]; `size` `sm` | `md` | `lg` [default "md"]
- **Content and text props:** `completeLabel` (string); `errorLabel` (string)
- **States:** props `step` (string); `isReadOnly` (boolean); flags written: `data-dot-readonly`, `data-dot-current`, `data-dot-disabled`
- **Callbacks:** `onStepChange (pairs with step)` { step, reason, event }
- **Ready component:** change callbacks: onStepChange: select; onBlockChange: no reason list; onCompletedChange: no reason list. Extra props: defaultBlock, defaultCompleted, defaultStep, isLinear, stateReducer, validateStep, block, completed.
- **Usage rules / accessibility:** Needs: one of errorLabel; one of completeLabel | Does not do: holding state: the app keeps step and sets it from onStepChange; moving between steps with Back and Continue buttons: the host's; checking that a step may be left: the host's
- **Related components:** Not documented

### Surface

- **Import:** `import { Surface } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A bounded box with a border, rounded corners, a background and an optional shadow.
- **Variants and options:** `border` `none` | `transparent` | `default` | `subtle` | `region` | `control` | `seam` | `floating` [default "default"]; `radius` `none` | `chip` | `control` | `card` | `dialog` | `pill` [default "card"]; `background` `none` | `surface` | `subtle` | `hover-soft` [default "surface"]; `shadow` `xs` | `sm` | `md` | `lg` | `xl`; `padding` `none` | `2xs` | `xs` | `sm` | `md` | `lg` | `xl` | `2xl` | `3xl` | `4xl`
- **Content and text props:** `children`
- **States:** Not documented
- **Usage rules / accessibility:** Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable. | Does not do: layout; opening, closing or positioning; holding state
- **Related components:** Not documented

### Switch

- **Import:** `import { Switch } from "@zui/view-react"`; ready: `import { Switch } from "@zui/components-react"` (recipe `toggle`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: primitive
- **Purpose:** A labelled on/off switch on a visually hidden native checkbox, with a control (the track), a thumb, optional helper text and an optional error message.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `id` (string)
- **Content and text props:** `optionalText` (string); `requiredText` (string); `label`; `helperText`; `errorText`
- **States:** props `isSelected` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); flags written: `data-dot-selected`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`
- **Callbacks:** `onPointerDown` { event }; `onMouseEnter` { event }; `onMouseLeave` { event }; `onSelectedChange (pairs with isSelected)` { isSelected, reason, event }
- **Ready component:** change callbacks: onSelectedChange: toggle. Extra props: defaultSelected, stateReducer.
- **Usage rules / accessibility:** Needs: one of id | Guarantees (maintainer notes): the control (track) and thumb are hidden from assistive tech | Does not do: holding checked state; blocking a change while read-only; generating an id; focus management; +1 more
- **Related components:** Not documented

### Table

- **Import:** `import { Table } from "@zui/view-react"`; ready: `import { Table } from "@zui/components-react"` (recipe `table`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A native data table drawn only from props: columns, rows (plain or rich cells), sort, widths, pins, hidden columns, groups, row action buttons (in a column or in a bar on row hover), row selection, empty and loading states, a page bar (the default way to reach more rows) or a load more button, and the column menu.
- **Variants and options:** `id` (string); `isStriped` (boolean); `hasStickyHeader` (boolean); `overflow` `truncate` | `wrap` [default "truncate"]; `resizingColumnId` (string); `paging` `pages` | `load-more` [default "pages"]; `rowActionsPlacement` `column` | `hover` [default "hover"]; `selectionMode` `none` | `single` | `multiple` [default "none"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `sheetHandle` `none` | `grabber` [default "grabber"]
- **Content and text props:** `label`; `pinnedColumnIds` (list of string); `hiddenColumnIds` (list of string); `pageSizeOptions` (list of number); `countText`; `pageText`; `pageSizeText` (string); `prevPageLabel` (string); `nextPageLabel` (string); `paginationLabel` (string); `loadMoreText` (string); `emptyText`; `emptyIcon` 680 values (list not reproduced here; read it with zui_get); `emptyDescriptionText` (string); `emptyActionContent`; `loadingLabel` (string); `columnMenuLabel` (string); `rowActionsLabel` (string); `selectAllLabel` (string); `selectRowLabel` (string); `expandRowLabel` (string); `rowMenuLabel` (string); `sheetTitleText` (string); `sheetCloseLabel` (string); `sortAscendingText` (string); `sortDescendingText` (string); `clearSortText` (string); `pinColumnText` (string); `unpinColumnText` (string); `filterByText` (string)
- **States:** props `collapsedGroupIds` (list of string); `activeRowId` (string); `openMenuColumnId` (string); `page` (number); `pageSize` (number); `isPageSizeOpen` (boolean); `rowCount` (number); `isLoading` (boolean); `isLoadingMore` (boolean); `hasMore` (boolean); `loadingRows` (number); `selectedRowIds` (list of string); `expandedRowIds` (list of string); `openRowMenuId` (string); flags written: `data-dot-loading`, `data-dot-loading-more`, `data-dot-striped`, `data-dot-sticky-header`, `data-dot-dragging`, `data-dot-sorted`, `data-dot-pinned`, `data-dot-open`, `data-dot-expanded`, `data-dot-active`, `data-dot-selected`, `data-dot-kind`, `data-dot-tone`, `data-dot-disabled`
- **Callbacks:** `onRowMenuSelect` { rowId, value, event }; `onColumnMenuSelect` { columnId, value, event }; `onLoadMore` { event }; `onResizeStart` { columnId, event }; `onRowAction` { rowId, actionId, event }; `onScroll` { event }; `onSelectedRowIdsChange (pairs with selectedRowIds)` { selectedRowIds, reason, event }; `onExpandedRowIdsChange (pairs with expandedRowIds)` { expandedRowIds, reason, event }; `onOpenRowMenuIdChange (pairs with openRowMenuId)` { openRowMenuId, reason, event }; `onSortChange (pairs with sort)` { sort, reason, event }; `onColumnWidthsChange (pairs with columnWidths)` { columnWidths, reason, event }; `onCollapsedGroupIdsChange (pairs with collapsedGroupIds)` { collapsedGroupIds, reason, event }; `onOpenMenuColumnIdChange (pairs with openMenuColumnId)` { openMenuColumnId, reason, event }; `onPageChange (pairs with page)` { page, reason, event }; `onPageSizeChange (pairs with pageSize)` { pageSize, reason, event }; `onPageSizeOpenChange (pairs with isPageSizeOpen)` { isRecordOpen, isOpen, reason, event }; `onActiveRowIdChange (pairs with activeRowId)` { activeRowId, reason, event }
- **Ready component:** change callbacks: onSelectedRowIdsChange: toggle, select, clear; onExpandedRowIdsChange: toggle, key; onOpenRowMenuIdChange: trigger, select, escape, outside, swipe, close; onSortChange: trigger; onColumnWidthsChange: reset; onCollapsedGroupIdsChange: toggle; onOpenMenuColumnIdChange: trigger, select, escape, outside; onPageChange: prev, next; onPageSizeChange: select, remove, clear; onPageSizeOpenChange: trigger, select, escape, outside; onActiveRowIdChange: item. Extra props: activeStateReducer, collapsedStateReducer, defaultActiveRowId, defaultCollapsedGroupIds, defaultExpandedRowIds, defaultOpenMenuColumnId, defaultOpenRowMenuId, defaultSelectedRowIds, defaultSort, expandedStateReducer, menuStateReducer, rowMenuStateReducer, sortStateReducer, stateReducer.
- **Usage rules / accessibility:** Needs: one of label, aria-label, aria-labelledby; one of id, aria-label, aria-labelledby; one of columnMenuLabel; one of selectRowLabel; one of paginationLabel; one of rowActionsLabel; one of selectAllLabel; one of expandRowLabel; one of rowMenuLabel; one of loadMoreText | Does not do: holding state; moving, hiding or pinning columns by itself; editing cells; holding the selection (the page keeps selectedRowIds); +3 more
- **Related components:** named in its documentation: `DotProvider`, `HoverCard`, `Menu`, `Popover`, `Tooltip`

### Tabs

- **Import:** `import { Tabs } from "@zui/view-react"`; ready: `import { Tabs } from "@zui/components-react"` (recipe `tabs`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A row of tabs that shows one panel at a time.
- **Variants and options:** `variant` `underline` | `pill` | `outline` [default "pill"]; `size` `sm` | `md` [default "md"]; `orientation` `horizontal` | `vertical` [default "horizontal"]; `width` `auto` | `full` [default "auto"]; `overflowMode` `scroll` | `menu` [default "scroll"]; `id` (string)
- **Content and text props:** `overflowLabel` (string); `prevLabel` (string); `nextLabel` (string); `children`
- **States:** props `value` (string); `maxVisible` (number); `isOpen` (boolean); `highlightedValue` (string); `hasScrollButtons` (boolean); `canScrollStart` (boolean); `canScrollEnd` (boolean); flags written: `data-dot-open`, `data-dot-disabled`, `data-dot-selected`
- **Callbacks:** `onScrollRequest` { side, event }; `onValueChange (pairs with value)` { value, reason, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select; onOpenChange: trigger, select, escape, outside; onHighlightedValueChange: hover, key. Extra props: activation, defaultHighlightedValue, defaultOpen, defaultValue, dir, locale, loop, openStateReducer, stateReducer, typeaheadTimeout.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of id; one of prevLabel; one of nextLabel; one of overflowLabel | Does not do: holding state: the app keeps value, isOpen and highlightedValue; keyboard navigation: arrows, Home, End, Enter and Space are the host's; scrolling or measuring the list
- **Related components:** Not documented

### TagInput

- **Import:** `import { TagInput } from "@zui/view-react"`; ready: `import { TagInput } from "@zui/components-react"` (recipe `tagInput`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A field of removable chips and a text input, for a list of short values such as recipients or labels.
- **Variants and options:** `id` (string); `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` | `ghost` [default "outline"]; `shape` `rounded` | `pill` [default "rounded"]; `border` `all` | `block-end` | `start` | `none` [default "all"]
- **Content and text props:** `editingValue` (string); `draggedValue` (string); `label`; `helperText`; `errorText`; `placeholder` (string); `removeLabel` (string); `clearLabel` (string); `optionalText` (string); `requiredText` (string)
- **States:** props `value` (list of string); `inputValue` (string); `highlightedValue` (string); `isDraggable` (boolean); `canClear` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-draggable`, `data-dot-editing`, `data-dot-dragging`, `data-dot-highlighted`
- **Callbacks:** `onClick` { event }; `onFocus` { event }; `onBlur` { event }; `onValueChange (pairs with value)` { value, reason, item, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: add, remove, clear, edit, drag; onInputValueChange: input; onHighlightedValueChange: focus, hover, key. Extra props: addKeys, allowDuplicates, defaultHighlightedValue, defaultInputValue, defaultValue, highlightStateReducer, inputStateReducer, maxItems, stateReducer.
- **Usage rules / accessibility:** Needs: one of id; one of removeLabel; one of clearLabel | Does not do: adding a chip on Enter or comma, splitting pasted text or refusing duplicates; moving focus or the highlight between chips; editing a chip in place or reordering by drag
- **Related components:** named in its documentation: `Input`, `Select`

### Textarea

- **Import:** `import { Textarea } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A multi-line text field: an optional label above a bordered text area, then an optional character count, helper text and an error message.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` | `ghost` [default "outline"]; `border` `all` | `block-end` | `start` | `none` [default "all"]; `resize` `none` | `vertical` | `horizontal` | `both` [default "vertical"]; `maxLength` (number); `id` (string)
- **Content and text props:** `requiredText` (string); `optionalText` (string); `label`; `helperText`; `errorText`
- **States:** props `minRows` (number) [default 3]; `maxRows` (number); `value` (string); `isRequired` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isDisabled` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-resize`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, event }
- **Usage rules / accessibility:** Guarantees (maintainer notes): the mirror is hidden from assistive tech | Does not do: holding the value; validation; checking the length (the native maxlength stops typing); growing without a value prop
- **Related components:** named in its documentation: `Input`

### TimeField

- **Import:** `import { TimeField } from "@zui/view-react"`; ready: `import { TimeField } from "@zui/components-react"` (recipe `timeField`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A field for a time of day with a list of times that opens under it.
- **Variants and options:** `step` (number) [default 30]; `min` (string); `max` (string); `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "bottom-start"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` [default "outline"]; `id` (string); `name` (string); `offset` `none` | `xs` | `sm` | `md` | `lg`; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `presentation` `auto` | `popover` | `sheet` [default "auto"]; `sheetHandle` `none` | `grabber` [default "grabber"]; `anchorY` (number); `anchorX` (number)
- **Content and text props:** `clearLabel` (string); `placeholder` (string); `label`; `helperText`; `errorText`; `sheetTitleText` (string); `sheetCloseLabel` (string); `sheetBackLabel` (string)
- **States:** props `value` (string); `inputValue` (string); `isTwelveHour` (boolean); `highlightedValue` (string); `isOpen` (boolean); `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); `canClear` (boolean); `hasArrow` (boolean); flags written: `data-dot-open`, `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`
- **Callbacks:** `onBack` { event }; `onValueChange (pairs with value)` { value, reason, event }; `onInputValueChange (pairs with inputValue)` { inputValue, reason, event }; `onOpenChange (pairs with isOpen)` { isOpen, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select, increment, decrement, input, clear; onInputValueChange: input, clear, select, increment, decrement, invalid; onOpenChange: trigger, select, escape, outside, close, swipe; onHighlightedValueChange: hover, key. Extra props: defaultHighlightedValue, defaultInputValue, defaultOpen, defaultValue, inputStateReducer, locale, loop, openStateReducer, portalContainer, stateReducer.
- **Usage rules / accessibility:** Needs: one of id; one of label, aria-label; one of clearLabel | Does not do: holding state: the app keeps value, inputValue, isOpen and highlightedValue; keyboard navigation and parsing typed text: the app does both; reading the clock or a locale
- **Related components:** named in its documentation: `DotProvider`, `HoverCard`, `Input`, `Popover`, `Tooltip`

### Timeline

- **Import:** `import { Timeline } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A vertical or horizontal list of dated events with a mark and a line, for activity history, order tracking and release notes.
- **Variants and options:** `orientation` `vertical` | `horizontal` [default "vertical"]; `align` `start` | `alternate` [default "start"]; `indicator` `dot` | `icon` | `number` | `avatar` [default "dot"]; `datePosition` `start` | `block-start` | `block-end` [default "block-start"]; `size` `sm` | `md` | `lg` [default "md"]; `id` (string)
- **Content and text props:** `completeLabel` (string); `errorLabel` (string); `currentLabel` (string); `expandLabel` (string)
- **States:** props `expandedValue` (list of string); `isCurrentBusy` (boolean) [default true]; flags written: `data-dot-current`, `data-dot-expanded`, `data-dot-loading`
- **Callbacks:** `onExpandedValueChange (pairs with expandedValue)` { expandedValue, item, reason, event }
- **Usage rules / accessibility:** Needs: one of completeLabel; one of errorLabel; one of currentLabel; one of expandLabel | Does not do: navigation between events: use Stepper; expanding by itself: the app keeps expandedValue and sets it from onExpandedValueChange; formatting dates: the app passes the text; choosing the current event: each item sets its own status
- **Related components:** named in its documentation: `Spinner`, `Stepper`

### Toast

- **Import:** `import { Toast } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: molecule
- **Purpose:** A short message card that tells the user what just happened, for example a saved file or a failed upload.
- **Variants and options:** `tone` `info` | `success` | `warning` | `danger` | `neutral` | `accent` [default "info"]; `stackIndex` (number)
- **Content and text props:** `title` (string); `description` (string); `closeLabel` (string); `actionLabel` (string)
- **States:** props `isClosing` (boolean); `isPaused` (boolean); `isSilent` (boolean); flags written: `data-dot-closing`, `data-dot-paused`
- **Callbacks:** `onAction` { event }; `onRemove` { event }
- **Usage rules / accessibility:** Does not do: holding state; timers or auto-hide; removing itself; positioning on the screen (ToastRegion does that); +1 more
- **Related components:** named in its documentation: `Banner`, `ToastRegion`

### ToastRegion

- **Import:** `import { ToastRegion } from "@zui/view-react"`; ready: `import { ToastRegion } from "@zui/components-react"` (recipe `toast`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** The fixed area at a screen corner or edge that holds the toasts.
- **Variants and options:** `placement` `top-start` | `top` | `top-end` | `bottom-start` | `bottom` | `bottom-end` [default "top-end"]; `padding` `none` | `sm` | `md` | `lg`; `maxVisible` (number)
- **Content and text props:** `politeMessage` (string); `assertiveMessage` (string); `children`
- **States:** props `isExpanded` (boolean); flags written: `data-dot-expanded`, `data-dot-closing`
- **Callbacks:** `onRemove` { value, event }; `onAction` { value, event }
- **Ready component:** change callbacks: onToastsChange: no reason list. Extra props: announceStateReducer, closeDelay, defaultExpanded, defaultToasts, dismissOnAction, duration, exitDuration, expandedStateReducer, openDelay, stateReducer, toaster, onExpandedChange.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby | Does not do: holding the list of toasts (the ready component does); adding, removing or timing toasts; expanding on hover or focus (the app sets isExpanded)
- **Related components:** named in its documentation: `Toast`

### ToggleButton

- **Import:** `import { ToggleButton } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A button that is on or off.
- **Variants and options:** `variant` `solid` | `soft` | `outline` | `ghost` [default "outline"]; `size` `xs` | `sm` | `md` | `lg` [default "md"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `shape` `rounded` | `pill` [default "rounded"]; `width` `auto` | `full` [default "auto"]; `loadingPlacement` `start` | `end` | `overlay` [default "overlay"]; `type` `button` | `submit` | `reset` [default "button"]
- **Content and text props:** `loadingLabel` (string); `children`
- **States:** props `isDisabled` (boolean); `isLoading` (boolean); `isSelected` (boolean); flags written: `data-dot-disabled`, `data-dot-loading`, `data-dot-selected`
- **Callbacks:** `onSelectedChange (pairs with isSelected)` { isSelected, reason, event }
- **Usage rules / accessibility:** Guarantees (maintainer notes): aria-pressed is always written, true or false, never left out; it is a native button: it stays focusable while loading, and type defaults to button so it never submits a form by accident; the start and end content are hidden from assistive tech | Does not do: holding state: the app keeps isSelected and sets it from onSelectedChange; submitting or resetting a form itself; tooltips; focus management; +1 more
- **Related components:** Not documented

### ToggleButtonGroup

- **Import:** `import { ToggleButtonGroup } from "@zui/view-react"`; ready: `import { ToggleButtonGroup } from "@zui/components-react"` (recipe `toggleGroup`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A row or column of separate toggle buttons with a gap between them, where the app shows which are on.
- **Variants and options:** `selectionMode` `single` | `multiple` [default "single"]; `orientation` `horizontal` | `vertical` [default "horizontal"]; `gap` `xs` | `sm` | `md` [default "xs"]; `width` `auto` | `full` [default "auto"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `outline` | `soft` | `ghost` | `solid` [default "outline"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`
- **Content and text props:** `children`
- **States:** props `value` (list of string); `highlightedValue` (string); flags written: `data-dot-empty`, `data-dot-disabled`, `data-dot-selected`
- **Callbacks:** `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onValueChange (pairs with value)` { value, reason, item, event }
- **Ready component:** change callbacks: onHighlightedValueChange: key, focus, select; onValueChange: select, toggle. Extra props: defaultHighlightedValue, defaultValue, dir, loop, selectionFollowsFocus, stateReducer.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby | Guarantees (maintainer notes): the root is a group in both modes and every button writes aria-pressed true or false | Does not do: holding state: the app keeps the value and sets it from onValueChange; keyboard in the view: the one tab stop is written (roving tabIndex); the arrow keys, Home, End, and the highlight they move are the behaviour layer's
- **Related components:** named in its documentation: `ToggleButton`

### Toolbar

- **Import:** `import { Toolbar } from "@zui/view-react"`; ready: `import { Toolbar } from "@zui/components-react"` (recipe `toolbar`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A row of actions and toggles grouped under one tab stop, with dividers between groups, start and end content, and a menu for the items that do not fit.
- **Variants and options:** `orientation` `horizontal` | `vertical` [default "horizontal"]; `size` `sm` | `md` | `lg` [default "md"]; `variant` `ghost` | `soft` | `outline` | `solid` [default "ghost"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `id` (string)
- **Content and text props:** `overflowLabel` (string)
- **States:** props `highlightedValue` (string); `hasDividers` (boolean) [default true]; `maxVisible` (number); `isOverflowOpen` (boolean); `overflowHighlightedValue` (string); flags written: `data-dot-empty`, `data-dot-disabled`, `data-dot-selected`
- **Callbacks:** `onAction` { value, isSelected, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }; `onOverflowOpenChange (pairs with isOverflowOpen)` { isOverflowOpen, isOpen, reason, event }; `onOverflowHighlightedValueChange (pairs with overflowHighlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onHighlightedValueChange: key, focus, hover, select; onOverflowOpenChange: trigger, select, escape, outside; onOverflowHighlightedValueChange: hover, key. Extra props: defaultHighlightedValue, defaultOverflowOpen, dir, loop, overflowOpenStateReducer, stateReducer.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby; one of overflowLabel | Guarantees (maintainer notes): the toolbar has role toolbar and a name from aria-label or aria-labelledby; the builder warns when both are missing; a toggle item has aria-pressed; a plain item has none; every item has a name: its label, which an icon-only item keeps as aria-label | Does not do: moving focus with arrow keys (behaviour package); measuring the width and moving items into the overflow by itself (set maxVisible); holding state
- **Related components:** Not documented

### Tooltip

- **Import:** `import { Tooltip } from "@zui/view-react"`; ready: `import { Tooltip } from "@zui/components-react"` (recipe `tooltip`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A short hint panel drawn in place, built on Popover.
- **Variants and options:** `size` `sm` | `md` | `lg` [default "sm"]; `maxWidth` `auto` | `sm` | `md` | `lg` [default "md"]; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info` | `inverse` [default "inverse"]; `strategy` `fixed` | `absolute` | `static` [default "fixed"]; `offset` `none` | `xs` | `sm` | `md` | `lg`; `placement` `top` | `top-start` | `top-end` | `bottom` | `bottom-start` | `bottom-end` | `left` | `left-start` | `left-end` | `right` | `right-start` | `right-end` | `start` | `end` [default "top"]; `anchorX` (number); `anchorY` (number); `id` (string)
- **Content and text props:** `children`
- **States:** props `hasArrow` (boolean) [default true]; `isOpen` (boolean); `isClosing` (boolean); flags written: `data-dot-open`, `data-dot-closing`
- **Ready component:** Extra props: closeDelay, defaultOpen, exitDuration, openDelay, presenceStateReducer, stateReducer, onOpenChange, trigger.
- **Usage rules / accessibility:** Guarantees (maintainer notes): the root has role tooltip and is not focusable (no tabIndex); the arrow is hidden from assistive tech | Does not do: opening and closing on hover or focus, and the show and hide delay; closing on Escape; positioning (the app places it; the arrow is the composed Popover's own part); portals; +2 more
- **Related components:** named in its documentation: `DotProvider`, `Popover`

### Tree

- **Import:** `import { Tree } from "@zui/view-react"`; ready: `import { Tree } from "@zui/components-react"` (recipe `tree`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: organism
- **Purpose:** A list of items in a hierarchy that open and close, with optional single or multiple selection.
- **Variants and options:** `selectionMode` `none` | `single` | `multiple` [default "none"]; `size` `sm` | `md` | `lg` [default "md"]; `id` (string)
- **Content and text props:** `label` (string)
- **States:** props `value` (list of string); `expandedValue` (list of string); `highlightedValue` (string); `hasGuideLines` (boolean); `isDisabled` (boolean); flags written: `data-dot-disabled`, `data-dot-expanded`, `data-dot-selected`, `data-dot-indeterminate`, `data-dot-loading`, `data-dot-highlighted`
- **Callbacks:** `onAction` { value, item, event }; `onValueChange (pairs with value)` { value, reason, item, event }; `onExpandedValueChange (pairs with expandedValue)` { expandedValue, reason, item, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select, toggle, key; onExpandedValueChange: toggle, key; onHighlightedValueChange: hover, key, toggle, select, focus. Extra props: defaultExpandedValue, defaultHighlightedValue, defaultValue, dir, expandedStateReducer, locale, stateReducer, typeaheadTimeout.
- **Usage rules / accessibility:** Needs: one of label, aria-labelledby | Does not do: keyboard: Up, Down, Left, Right, Home, End, type-ahead and Space are the host's (StatefulTree); Tab reaches only the highlighted row; moving focus or holding any state: the app keeps value, expandedValue and highlightedValue; loading children: set isLoading on the row while the app fetches; drag and drop or renaming rows; +1 more
- **Related components:** Not documented

### Typography

- **Import:** `import { Typography } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** A run of text with its size, weight, colour, alignment and clipping named as props.
- **Variants and options:** `size` `caption` | `label-md` | `body-md` | `body-lg` | `heading-h5` | `heading-h4` | `heading-h3` | `heading-h2` | `heading-h1` | `inherit` [default "body-md"]; `weight` `regular` | `medium` | `semibold` | `bold` | `inherit` [default "regular"]; `emphasis` `strong` | `default` | `secondary` | `muted` | `disabled` | `inverse` | `inherit`; `tone` `neutral` | `accent` | `danger` | `success` | `warning` | `info`; `align` `start` | `center` | `end`; `lineClamp` `1` | `2` | `3` | `4` | `5` | `6`; `overflow` `wrap` | `nowrap` | `truncate`; `textTransform` `none` | `uppercase`; `family` `sans` | `mono`; `fontStyle` `normal` | `italic`; `decoration` `none` | `strikethrough`; `isInvalid` (boolean); `htmlFor` (string)
- **Content and text props:** `children`
- **States:** props `isDisabled` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`
- **Usage rules / accessibility:** Guarantees (maintainer notes): onClick here is for the pointer only; for an action a keyboard user can reach, wrap it in Pressable. | Does not do: choosing its own element from a level or role (set slots.root); colour as the only signal: danger text needs words or an icon; tooltips for cut text (pass title)
- **Related components:** Not documented

### UploadField

- **Import:** `import { UploadField } from "@zui/view-react"`; ready: `import { UploadField } from "@zui/components-react"` (recipe `uploadField`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: molecule
- **Purpose:** A field for choosing files: a drop area with a browse button and the list of chosen files.
- **Variants and options:** `id` (string); `size` `sm` | `md` | `lg` [default "md"]; `fileVariant` `tile` | `card` [default "card"]; `variant` `outline` | `soft` [default "outline"]; `shape` `rounded` | `pill` [default "rounded"]; `border` `all` | `block-end` | `start` | `none` [default "all"]
- **Content and text props:** `children`; `label`; `helperText`; `errorText`; `triggerLabel` (string); `removeLabel` (string); `progressLabel` (string); `optionalText` (string); `requiredText` (string)
- **States:** props `isMultiple` (boolean); `hasDropArea` (boolean) [default true]; `isDisabled` (boolean); `isInvalid` (boolean); `isReadOnly` (boolean); `isRequired` (boolean); `isDragOver` (boolean); `isLoading` (boolean); flags written: `data-dot-disabled`, `data-dot-invalid`, `data-dot-readonly`, `data-dot-required`, `data-dot-drag-over`, `data-dot-loading`
- **Callbacks:** `onDragEnter` { event }; `onDragOver` { event }; `onDragLeave` { event }; `onDrop` { event }; `onPaste` { event }; `onValueChange (pairs with value)` { value, name, sizeText, progress, errorText, reason, item, event }
- **Ready component:** change callbacks: onValueChange: select, drop, paste, remove; onFilesChange: no reason list. Extra props: defaultDragOver, defaultFiles, maxFiles, maxSize, sizeText, stateReducer, files, onDragOverChange, onReject.
- **Usage rules / accessibility:** Needs: one of id; one of removeLabel; one of triggerLabel | Does not do: reading the picked or dropped files, building the items or clearing the native input; uploading, checking size or type, or showing progress by itself; announcing added, failed or finished files, or moving focus after a remove
- **Related components:** named in its documentation: `Input`, `TagInput`

### ViewSwitcher

- **Import:** `import { ViewSwitcher } from "@zui/view-react"`; ready: `import { ViewSwitcher } from "@zui/components-react"` (recipe `viewSwitcher`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A row of toggle buttons that picks how a collection is shown, for example as a list, a board or a grid.
- **Variants and options:** `size` `sm` | `md` [default "md"]
- **States:** props `value` (string); `isIconOnly` (boolean); `highlightedValue` (string); flags written: `data-dot-empty`, `data-dot-disabled`, `data-dot-selected`
- **Callbacks:** `onValueChange (pairs with value)` { value, reason, event }; `onHighlightedValueChange (pairs with highlightedValue)` { highlightedValue, reason, event }
- **Ready component:** change callbacks: onValueChange: select; onHighlightedValueChange: key, focus, select. Extra props: defaultHighlightedValue, defaultValue, dir, loop, stateReducer.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby | Guarantees (maintainer notes): an icon-only button is named by its item label | Does not do: keeping the current view: value comes from the app; drawing the list, board or grid itself; arrow keys, Home, End and the highlight: the behaviour layer does them
- **Related components:** Not documented

### VisuallyHidden

- **Import:** `import { VisuallyHidden } from "@zui/view-react"`
- **Package / tier:** `@zui/view-react`; tier: primitive
- **Purpose:** Text that is not seen but is still read by a screen reader.
- **Variants and options:** none documented as look, layout or form props
- **Content and text props:** `children`
- **States:** Not documented
- **Usage rules / accessibility:** Does not do: holding state; taking focus; hiding text from a screen reader
- **Related components:** Not documented

### Wizard

- **Import:** `import { Wizard } from "@zui/view-react"`; ready: `import { Wizard } from "@zui/components-react"` (recipe `wizard`)
- **Package / tier:** `@zui/view-react` and `@zui/components-react`; tier: pattern
- **Purpose:** A flow of steps: a stepper that shows where the user is, the current step content, and a footer with Back and Next, or Finish on the last step.
- **Variants and options:** `layout` `horizontal` | `vertical` [default "horizontal"]; `size` `sm` | `md` [default "md"]
- **Content and text props:** `currentValue` (string); `backText` (string); `nextText` (string); `finishText` (string); `submittingLabel` (string); `completeLabel` (string); `errorLabel` (string); `children`
- **States:** props `isNextDisabled` (boolean); `isSubmitting` (boolean); flags written: `data-dot-submitting`
- **Callbacks:** `onBack` { event }; `onNext` { event }; `onFinish` { event }; `onStepSelect` { value, event }
- **Ready component:** change callbacks: onBlockChange: no reason list; onCompletedChange: no reason list; onCurrentValueChange: no reason list. Extra props: defaultBlock, defaultCompleted, defaultCurrentValue, isLinear, stateReducer, validateStep, block, completed.
- **Usage rules / accessibility:** Needs: one of aria-label, aria-labelledby | Guarantees (maintainer notes): the step content region is named by the current step label | Does not do: keeping the current step: currentValue comes from the app; checking a step before moving on: the app does it and sets isNextDisabled
- **Related components:** Not documented

## 3. Tokens

The server lists token names only; values are not served (`zui_theme`). It reports 3102 `--dot-*` tokens in total, including component tokens. Tiers (`guide/tokens`): primitives `--dot-base-*` (raw values, no component reads them), semantic tokens, and component hooks `--dot-<component>-*` (override hooks, for example `--dot-chip-bg`). Families named by the server: `inset`, `inline`, `stack`, `size`, `text`, `elevation`, `radius`, `motion`. All tokens are declared on `.dot-provider`, never on `:root`.

### Colors
- Raw palette: `--dot-base-color-<hue>-<step>` for hues black, white, neutral, blue, green, orange, pink, purple, red, teal, yellow, plus `--dot-base-color-overlay-black` and `--dot-base-color-overlay-neutral-950`. Not used directly by components.
- Accent (follows the `accent` switch): `--dot-accent-100` `--dot-accent-200` `--dot-accent-300` `--dot-accent-400` `--dot-accent-50` `--dot-accent-500` `--dot-accent-600` `--dot-accent-700` `--dot-accent-800` `--dot-accent-900` `--dot-accent-950` `--dot-accent-bg` `--dot-accent-bg-hover` `--dot-accent-bg-pressed` `--dot-accent-bg-subtle` `--dot-accent-bg-subtle-hover` `--dot-accent-border` `--dot-accent-fg` `--dot-accent-fg-strong` `--dot-accent-fill` `--dot-accent-fill-hover` `--dot-accent-fill-pressed` `--dot-accent-on` `--dot-accent-text`
- Tone (meaning colors; per-hue sets for blue, green, neutral, orange, red, yellow): `--dot-tone-bg` `--dot-tone-bg-hover` `--dot-tone-bg-pressed` `--dot-tone-bg-subtle` `--dot-tone-bg-subtle-hover` `--dot-tone-border` `--dot-tone-icon` `--dot-tone-on` `--dot-tone-text` and `--dot-tone-<hue>-bg`, `-bg-hover`, `-border`, `-fg`, `-on-solid`, `-solid`.
- Status sets: `--dot-danger-*`, `--dot-success-*`, `--dot-warning-*`, `--dot-info-*`, each with `bg`, `bg-hover`, `bg-pressed`, `bg-subtle`, `bg-subtle-hover`, `border`, `icon`, `text`.
- Backgrounds: `--dot-bg-canvas` `--dot-bg-disabled` `--dot-bg-highlight` `--dot-bg-hover` `--dot-bg-inverse` `--dot-bg-inverse-hover` `--dot-bg-inverse-pressed` `--dot-bg-muted` `--dot-bg-overlay` `--dot-bg-pressed` `--dot-bg-selected` `--dot-bg-subtle` `--dot-bg-surface` `--dot-bg-surface-raised`
- Borders: `--dot-border-accent` `--dot-border-default` `--dot-border-focus` `--dot-border-strong` `--dot-border-subtle` `--dot-border-width-default` `--dot-border-width-focus` `--dot-border-width-strong`
- Text colors: `--dot-text-color-disabled` `--dot-text-default` `--dot-text-disabled` `--dot-text-inverse` `--dot-text-link` `--dot-text-link-hover` `--dot-text-muted-color` `--dot-text-on-accent` `--dot-text-on-danger` `--dot-text-on-info` `--dot-text-on-success` `--dot-text-on-warning` `--dot-text-primary` `--dot-text-secondary` `--dot-text-tertiary`
- Surface: `--dot-surface-bg-soft-hover` `--dot-surface-bg-subtle` `--dot-surface-bg-surface` `--dot-surface-border-control-color` `--dot-surface-border-default-color` `--dot-surface-border-floating-color` `--dot-surface-border-region-color` `--dot-surface-border-seam-color` `--dot-surface-border-subtle-color` `--dot-surface-border-transparent-color` `--dot-surface-border-width`
- Purpose of each token is not described by the server beyond its name; "Not documented" for any further meaning.

### Typography
- Font family: `--dot-base-font-family-sans` (default Zoho Puvi, then Inter and system sans-serif; `guide/font`), `--dot-base-font-family-mono` (JetBrains Mono, then system monospace). Do not set `--dot-text-*-font-family` one by one.
- Base sizes: `--dot-base-font-size-10` `--dot-base-font-size-11` `--dot-base-font-size-12` `--dot-base-font-size-13` `--dot-base-font-size-14` `--dot-base-font-size-16` `--dot-base-font-size-20` `--dot-base-font-size-24` `--dot-base-font-size-32` `--dot-base-font-size-40` `--dot-base-font-size-7` (names only; the pixel values are Not documented because the server does not serve values).
- Base weights: `--dot-base-font-weight-bold` `--dot-base-font-weight-medium` `--dot-base-font-weight-regular` `--dot-base-font-weight-semibold`; text weights: `--dot-text-bold-font-weight` `--dot-text-medium-font-weight` `--dot-text-regular-font-weight` `--dot-text-semibold-font-weight`.
- Base line heights: `--dot-base-line-height-12` `--dot-base-line-height-16` `--dot-base-line-height-20` `--dot-base-line-height-24` `--dot-base-line-height-28` `--dot-base-line-height-32` `--dot-base-line-height-40` `--dot-base-line-height-48` `--dot-base-line-height-8`; letter spacing: `--dot-base-letter-spacing-normal` `--dot-base-letter-spacing-overline`.
- Text styles (each has `-font-size`, `-line-height`, `-letter-spacing` and mostly `-font-weight`/`-font-family`): `badge` `body` `body-l` `body-lg` `body-md` `body-s` `body-s-strong` `body-strong` `body-xs` `caption` `display` `display-l` `display-xl` `heading-h1` `heading-h2` `heading-h3` `heading-h4` `heading-h5` `label-md` `mono` `overline` `overline-l` `title-l` `title-m` `title-s` `title-xs`.
- Other text tokens: `--dot-text-clamp-1` to `--dot-text-clamp-6`, `--dot-text-uppercase-text-transform`, `--dot-text-italic-font-style`, `--dot-text-strikethrough-decoration`.

### Spacing
- `--dot-inset-*` (padding): `--dot-inset-2xl` `--dot-inset-2xs` `--dot-inset-3xl` `--dot-inset-4xl` `--dot-inset-lg` `--dot-inset-md` `--dot-inset-sm` `--dot-inset-xl` `--dot-inset-xs`
- `--dot-stack-*` (vertical gaps): `--dot-stack-2xl` `--dot-stack-2xs` `--dot-stack-3xl` `--dot-stack-lg` `--dot-stack-md` `--dot-stack-sm` `--dot-stack-xl` `--dot-stack-xs`
- `--dot-inline-*` (horizontal gaps): `--dot-inline-2xl` `--dot-inline-2xs` `--dot-inline-3xl` `--dot-inline-lg` `--dot-inline-md` `--dot-inline-sm` `--dot-inline-xl` `--dot-inline-xs`
- Per `mcp/rules`: `padding` reads `inset-*`; `gap` reads `inline-*` or `stack-*`; `row-gap` reads `stack-*`; `column-gap` reads `inline-*`.
- Sizes (`--dot-size-*`): families `control`, `field`, `row`, `bar`, `mark`, `frame`, `layout`, `floating`, `icon`: `--dot-size-bar` `--dot-size-bar-lg` `--dot-size-control` `--dot-size-control-lg` `--dot-size-control-sm` `--dot-size-control-xl` `--dot-size-control-xs` `--dot-size-field` `--dot-size-floating-lg` `--dot-size-floating-md` `--dot-size-floating-sm` `--dot-size-frame-2xl` `--dot-size-frame-3xl` `--dot-size-frame-4xl` `--dot-size-frame-5xl` `--dot-size-frame-6xl` `--dot-size-frame-lg` `--dot-size-frame-md` `--dot-size-frame-sm` `--dot-size-frame-xl` `--dot-size-frame-xs` `--dot-size-icon-lg` `--dot-size-icon-md` `--dot-size-icon-sm` `--dot-size-icon-xl` `--dot-size-icon-xs` `--dot-size-layout-lg` `--dot-size-layout-md` `--dot-size-layout-sm` `--dot-size-layout-xl` `--dot-size-layout-xs` `--dot-size-mark-2xl` `--dot-size-mark-3xl` `--dot-size-mark-lg` `--dot-size-mark-md` `--dot-size-mark-sm` `--dot-size-mark-xl` `--dot-size-mark-xs` `--dot-size-row`

### Radius
`--dot-radius-2xl` `--dot-radius-3xl` `--dot-radius-full` `--dot-radius-lg` `--dot-radius-md` `--dot-radius-none` `--dot-radius-sm` `--dot-radius-xl` `--dot-radius-xs`; also surface radii `--dot-surface-radius-card` `--dot-surface-radius-chip` `--dot-surface-radius-control` `--dot-surface-radius-dialog` `--dot-surface-radius-pill`. Per `mcp/rules`, `border-radius` reads `radius-*`.

### Shadow (elevation)
`--dot-elevation-1` `--dot-elevation-2` `--dot-elevation-3` `--dot-elevation-4` `--dot-elevation-5` `--dot-elevation-drawer` `--dot-elevation-scroll` `--dot-elevation-scroll-x` `--dot-elevation-sunken`; also `--dot-box-shadow-lg` `--dot-box-shadow-md` `--dot-box-shadow-sm` `--dot-box-shadow-xl` `--dot-box-shadow-xs` `--dot-surface-shadow-lg` `--dot-surface-shadow-md` `--dot-surface-shadow-sm` `--dot-surface-shadow-xl` `--dot-surface-shadow-xs`.

### Motion
`--dot-motion-enter-duration` `--dot-motion-enter-easing` `--dot-motion-exit-duration` `--dot-motion-exit-easing` `--dot-motion-expand-duration` `--dot-motion-expand-easing` `--dot-motion-expressive-duration` `--dot-motion-expressive-easing` `--dot-motion-expressive-spring` `--dot-motion-hover-duration` `--dot-motion-hover-easing` `--dot-motion-loop-ambient-duration` `--dot-motion-loop-ambient-easing` `--dot-motion-loop-pulse-duration` `--dot-motion-loop-pulse-easing` `--dot-motion-loop-spin-duration` `--dot-motion-loop-spin-easing` `--dot-motion-page-duration` `--dot-motion-page-easing` `--dot-motion-press-duration` `--dot-motion-press-easing` `--dot-motion-stagger`. Base: `--dot-base-duration-100` `--dot-base-duration-1000` `--dot-base-duration-150` `--dot-base-duration-200` `--dot-base-duration-2000` `--dot-base-duration-2400` `--dot-base-duration-300` `--dot-base-duration-400` `--dot-base-duration-50` `--dot-base-duration-500` `--dot-base-duration-600` `--dot-base-easing-accelerate` `--dot-base-easing-decelerate` `--dot-base-easing-emphasized` `--dot-base-easing-expressive` `--dot-base-easing-linear` `--dot-base-easing-overshoot` `--dot-base-easing-pulse` `--dot-base-easing-standard` `--dot-base-easing-symmetric`. Switch: `motion` on `DotProvider` (`full` | `reduced`).

### Layering
`--dot-z-index-base` `--dot-z-index-dropdown` `--dot-z-index-modal` `--dot-z-index-overlay` `--dot-z-index-popover` `--dot-z-index-raised` `--dot-z-index-sticky` `--dot-z-index-toast` `--dot-z-index-tooltip`. `DotProvider` also has a `portalRoot` part; popups open in the layer root of the provider (`guide/behaviour`).

### Categories without tokens
- No `--dot-focus-*`, `--dot-neutral-*` or `--dot-overlay-*` token families exist (the server returned 0 tokens for each). A focus border exists as `--dot-border-focus` and `--dot-border-width-focus`; neutral appears as `--dot-tone-neutral-*`; overlay appears as `--dot-bg-overlay` and base overlay colors.
- Token values: Not documented (not served).

## 4. Patterns

The server has no guide for page or interaction patterns. It documents guides: `mcp/rules`, `guide/components`, `guide/tokens`, `guide/a11y`, `guide/css`, `guide/font`, `guide/icons`, `guide/installation`, `guide/behaviour`, `guide/api-naming`, `guide/callbacks`, `guide/lint`, `guide/preview`, `guide/migrate`. What it does document is the components of tier "pattern" (app-level blocks built from the rest):

- `AppShell` — The page frame: header, side navigation, main area, side panel and footer.
- `Board` — A board of columns, or lanes when vertical, each with a title, a count, buttons, status rows and the items the app draws.
- `BulkActionBar` — A floating bar that shows while rows are selected: the selection count, an optional select-all action, the app's actions and a clear button.
- `ColumnManager` — A list of table columns where people choose which ones show, pin some and change the order.
- `CommandPalette` — A search box over a dimmed page that finds and runs commands: a list of grouped results with icons and shortcut hints, and a footer of key hints.
- `Conversation` — The frame of a chat: an optional header, a scrolling list of messages and a composer area at the bottom.
- `DataTableToolbar` — The bar above a table: a title and count, a search box, a filter button with the number of active filters, the active filters as removable chips with a clear button, a view switcher spot, a column button and the page actions.
- `EntityPicker` — A field to search and pick people or records, with avatar rows, groups such as Recent, and chips for many.
- `FilterBuilder` — A query builder: rows of conditions, each with a field, an operator and a value, joined by and or or, with one level of groups.
- `FilterPanel` — Faceted filters: sections that open and close, each a checkbox or radio list with counts, a search box, show more and a clear button, and a footer with clear all and apply.
- `Kanban` — A board of columns, or lanes when vertical, each with a title, a count, an add button and the cards the app draws.
- `NotificationCenter` — A bell button with an unread count that opens a panel of recent notifications: a header with the title and a mark-all-read action, an optional filter row, the list, and a view-all link.
- `PageHeader` — The top of a page: an optional breadcrumb, a back button, the title, status badges, a description, actions and a tabs row.
- `Repeater` — Rows of fields for line items, under column headers, with add and remove buttons, row errors and a footer for totals.
- `ViewSwitcher` — A row of toggle buttons that picks how a collection is shown, for example as a list, a board or a grid.
- `Wizard` — A flow of steps: a stepper that shows where the user is, the current step content, and a footer with Back and Next, or Finish on the last step.

By topic requested:
- Forms: no form pattern guide. Documented pieces: `FieldWrapper`, `FieldLabel`, `HelperText`, `ErrorText`, `Fieldset`, `Input`, `Select`, `Combobox`, `Repeater`, `Wizard`. Pattern guidance: Not documented.
- Settings pages: Not documented.
- Panels: `Panel` (organism) and the `AppShell` side panel region. Pattern guidance beyond the component entries: Not documented.
- Confirmations: `AlertDialog` ("such as confirming a delete"). Pattern guidance beyond the component entry: Not documented.
- Notifications: `Toast`, `ToastRegion`, `NotificationCenter`, `Banner`. Pattern guidance: Not documented.
- Empty states: `EmptyState`; `Table` also documents empty and loading states. Pattern guidance: Not documented.
- Popups: pass `strategy="fixed"` in apps; list or picker popups take `presentation` (`auto` bottom sheet below 600 px wide, `popover`, `sheet`) (`mcp/rules`, `guide/behaviour`).
- Name every icon-only control with a text prop (`guide/a11y`).

## 5. Theming

- Themes are the `DotProvider` switches plus `--dot-*` overrides written once on `.dot-provider`; never as CSS on each component (`zui_theme`, `guide/tokens`).
- Switches: `appearance` `light` | `dark` | `system`; `accent` `blue` | `green` | `orange` | `red` | `yellow`; `density` `compact` | `regular` | `comfortable`; `motion` `full` | `reduced`; `fontFamily`; `fontFamilyMono`. They are written as `data-dot-appearance`, `data-dot-accent`, `data-dot-density`, `data-dot-motion` on the root. Defaults when not set: appearance light tokens, accent blue, density regular, motion follows the system setting.
- Modes: dark mode is declared on `.dot-provider[data-dot-appearance="dark"]`.
- A nested provider declares defaults again (nearest wins); a ready provider inside another that sets no look prop keeps the parent's look.
- Named themes: none. The server says "zui has no named themes or looks yet". One optional look file is named in `guide/css`: `@zui/css/presets/liquid-glass.css`; its contents are Not documented. Import one design system at a time (`@zui/css/nxt.css`).
- Other CSS entry points named: `@zui/css/base.css`, `@zui/css/mechanics.css`, `@zui/css/utilities/*.css` (`bg`, `border`, `shadow`, `motion`).

## 6. Left navigation

The system includes it: `SideNav` (organism, `@zui/view-react`): "Sidebar navigation: sections of links with icons and counts, nested rows, the current page, and a collapsed icon rail.". `AppShell` (pattern) has a `navContent` region and `navMode` `side` | `overlay` and takes a `SideNav`. See the `SideNav` and `AppShell` entries above. It does not rely on a separate library according to the server; no other navigation library is named.

## 7. Gaps

Checked against the 117 exact names the server lists. "No component" means no exact-name match; near matches are named.

- Data table: no component named `DataTable`; `Table` (organism) and `DataTableToolbar` (pattern) exist.
- Confirmation dialog: no `ConfirmDialog`; `AlertDialog` exists.
- Side panel: no `SidePanel` or `PeekPanel`; `Panel` exists (opens from any edge, corner or center). A `--dot-panel-peek-shadow` token exists.
- Toast: exists (`Toast`, `ToastRegion`).
- Form section: no `FormSection` or `SectionCard`; `Fieldset`, `FieldWrapper` and `Card` exist.
- Status badge: no `StatusBadge` or `StatusPill`; `Badge`, `Chip` and `Avatar` exist.
- Searchable picker: no `SearchablePicker`; `Select` (with search), `Combobox`, `EntityPicker`, `Cascader` exist. No `RecordCombobox` or `StyledSelect`.
- Also no component named: `SaveCancelActions`, `PropertyField`, `PortalMenu`, `AvatarImage`.
- Not in the list and not found by `zui_search` keyword: a chart component (query "chart" and "charts": no match), a carousel (no match), virtualized list (no match). No color picker or rich text editor appears in the list.
- Danger action button: `Button` has `tone` with `danger`; see Validation.

## 8. Validation against 00-design.md

Source read: `00-design.md` (uploaded copy, not edited). Server data is from the `zui` MCP server only; nothing was confirmed against installed packages (none installed). Differences are reported, not resolved. Statuses: Found, Not found, Different.

### Components named in section 3 of 00-design.md

| 00-design.md name | Status | Exact name on the server |
|---|---|---|
| Tabs | Found | `Tabs` |
| Button — primary, secondary or ghost | Different | `Button` exists; its `variant` is `solid` \| `soft` \| `outline` \| `ghost` \| `link`. `ghost` matches; `primary` and `secondary` are not variant names |
| SaveCancelActions | Not found | none |
| Input | Found | `Input` |
| StyledSelect | Not found | `Select` exists |
| RecordCombobox | Not found | `Combobox` exists; `RecordList` and `RecordItem` also exist |
| FieldLabel | Found | `FieldLabel` |
| PropertyField | Not found | none |
| SectionCard | Not found | `Card` exists |
| StatusPill | Not found | `Badge` and `Chip` exist |
| PortalMenu | Not found | `Menu` exists |
| ConfirmDialog | Not found | `AlertDialog` exists (`tone` `danger` \| `warning` \| `info`) |
| Action toast | Different | `Toast` and `ToastRegion` |
| PeekPanel | Not found | `Panel` exists |
| AvatarImage | Not found | `Avatar` exists; `Image` also exists |
| EmptyState | Found | `EmptyState` |
| DOT KIT icon library | Different | `Icon`, `IconButton`; `guide/icons` names `@zui/icons` (680 glyphs) |
| DataTable | Not found | `Table` exists; `DataTableToolbar` also exists |
| Unified Left Navigation (ZUnify Nav Bar) | Different | The server includes `SideNav` and `AppShell` (`navContent`); `00-design.md` says the sidebar is not a DOT KIT component |

### Other checks

- **Button danger palette: Different.** `00-design.md` says there is no red Button. The server documents `Button` `tone` as `neutral` \| `accent` \| `danger` \| `success` \| `warning` \| `info`, so a `danger` tone exists.
- **Font: Found, with a difference.** The server's default font is Zoho Puvi (then Inter and system sans-serif), set through `--dot-base-font-family-sans`, which can be overridden or set with the `fontFamily` prop of `DotProvider`. Weights: Different. Tokens exist for `regular`, `medium`, `semibold` and `bold` (`--dot-base-font-weight-regular`, `-medium`, `-semibold`, `-bold`); `00-design.md` lists only medium, semibold, bold. `guide/font` also names Puvi faces 300, 400, 500, 600, 700, 800.
- **Radius tokens: Found** (`--dot-radius-none`, `-xs`, `-sm`, `-md`, `-lg`, `-xl`, `-2xl`, `-3xl`, `-full`). **Motion tokens: Found** (`--dot-motion-*`, `--dot-base-duration-*`, `--dot-base-easing-*`). **Layering levels: Found** (`--dot-z-index-base`, `-raised`, `-sticky`, `-dropdown`, `-overlay`, `-modal`, `-popover`, `-toast`, `-tooltip`). Shadow tokens also exist (`--dot-elevation-1` to `-5` and others).
- **`--dot-accent-bg-subtle`: Found.** Naming pattern the server shows: `--dot-<family>-<role>[-<state>]` for global tokens (for example `--dot-accent-bg-subtle-hover`, `--dot-tone-bg-subtle`, `--dot-bg-surface`) and `--dot-<component>-<part>-<thing>` for component hooks.
- **Type size range: Different, not fully confirmable.** The server lists base size tokens `--dot-base-font-size-7`, `-10`, `-11`, `-12`, `-13`, `-14`, `-16`, `-20`, `-24`, `-32`, `-40`. Their pixel values are Not documented (the server serves names only), so 11px to 20px with 13px as baseline is neither confirmed nor refuted. Sizes named beyond that range exist as tokens (`7`, `10`, `24`, `32`, `40`).
