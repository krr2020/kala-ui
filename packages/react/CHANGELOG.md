# Changelog

## 1.0.0-beta.18

### Patch Changes

- 39e8d74: Drawer: `DrawerContent` no longer wraps children in an implicit `DrawerBody`. Compose `DrawerHeader` / `DrawerBody` / `DrawerFooter` as direct children of `DrawerContent` — the body is the sole scroll container (`flex-1 min-h-0 overflow-y-auto`) and the footer pins to the panel's bottom edge via normal flex flow (`mt-auto`), fixing the dead space that previously appeared below short drawer content. Removed the `DrawerFooter` `sticky` prop and the inert sticky header/footer classes (header/footer are siblings of the scroll body, so they never scroll out of view).

## 1.0.0-beta.16

### Patch Changes

- fixes for new changes

## 1.0.0-beta.15

### Patch Changes

- Fix data table
- Updated dependencies
  - @kala-ui/react-hooks@0.1.0-beta.2

## 1.0.0-beta.13

### Patch Changes

- data table to support mobile list view

## 1.0.0-beta.12

### Patch Changes

- ce1117a: Fix responsive dialog sizing when consumer stylesheets emit overlapping utilities. Desktop dialogs stay centered and fit their content, with independent dialog widths for sm (24rem), md (32rem), lg (42rem), and xl (56rem), rather than page-container widths. Mobile dialogs and the explicit full size fill the viewport with square corners, even when consumer styles add a radius. Consumers no longer need sizing overrides.
- 8711f3b: Tabs: scroll the newly active trigger into view (`scrollIntoView` with nearest alignment) so partially clipped tabs in a horizontally scrolling tab list become fully visible when activated by click or keyboard navigation.
- CHnages for drawer

## 1.0.0-beta.11

### Major Changes

- Make drawers open from the right by default and keep drawer headers and footers available while content scrolls. Drawer headers now include an accessible close button by default, with alignment and visibility controls; footers can opt out of sticking to the bottom.

### Patch Changes

- Fix drawer

## 0.1.0-beta.10

### Patch Changes

- Fix z index

## 0.1.0-beta.9

### Patch Changes

- Fixes

## 0.1.0-beta.8

### Patch Changes

- Fix AA contrast issues

## 0.1.0-beta.7

### Patch Changes

- Fix Input suffix adornments swallowing clicks on interactive children (e.g. DataTable's Clear search button): the pointer-events-none wrapper now re-enables pointer events on nested buttons and links while decorative icons stay click-through.

## 0.1.0-beta.6

### Patch Changes

- 8382731: Fix dialog content spilling past the card when taller than the 90vh cap, and ship the scroll layout contract: `DialogContent` now clips with `overflow-hidden` (nothing can render outside the card bounds), `DialogHeader`/`DialogFooter` are always `shrink-0` (pinned, never compressed or scrolled away — the now-redundant `fixed` prop on both is removed; delete any `fixed` props when upgrading), and `DialogBody` is the one blessed scrollable region (`flex min-h-0 flex-1 flex-col gap-4 overflow-y-auto px-6 py-4`). Long content scrolls inside the body while header and footer stay pinned; single-`<form>` compositions with their own inner `overflow-y-auto` region keep working unchanged, and the mobile full-screen variant is untouched.

## 0.1.0-beta.5

### Patch Changes

- new changes
- Updated dependencies
  - @kala-ui/react-hooks@0.1.0-beta.1

## 0.1.0-beta.4

### Minor Changes

- 5ecd609: Add design-extension tokens for per-project theming: `--font-heading` (two-font systems, consumed by `Heading` via the new `font-heading` utility), `--kala-radius-input` (inputs/selects can now diverge from control radius; falls back to `--kala-radius-control`), and motion tokens `--kala-duration-fast/base/slow` + `--kala-ease` wired through Tailwind's default transition chain so every `transition-*` utility retunes from one override. Also export the cva style configs via the new `@kala-ui/react/config` subpath for wrapper composition.
- ed367cc: Adds the `slotStyles` per-part styling contract to the web package, mirroring `@kala-ui/react-native` — users can now override and restyle every part of a component, including previously unreachable internal chrome (close buttons, chevrons, stepper buttons, loading spinners, skeleton arms).
  
  - Full-family coverage: every component family in the web package now accepts `slotStyles={{ root: ..., <part>: ... }}` (layout primitives, form controls, overlays/menus, feedback/data display, and identity/text families alike), including previously unreachable internal chrome (close buttons, chevrons, stepper buttons, loading spinners, skeleton arms).
  - A slot value is either a Tailwind class string or an inline-style object. Precedence is uniform: library defaults → legacy `className`/`style` → slot entry (slots win).
  - Exported helpers `applySlot` / `mergeStyle` and types `SlotStyle` / `SlotStyles` from the package root for downstream composite libraries.
  - Per-part base classes now live in `src/config/<name>.ts` style tables (`dialogStyles`, `tooltipStyles`, `tagStyles`, `bannerStyles`, `emptyStateStyles`, `numberInputStyles`, `tagInputStyles`, `timePickerStyles`, `datePickerStyles`, `fileUploadStyles`, `avatarGroupStyles`, `progressStyles`, plus new part keys on the existing button/alert/popover/select tables) — the config table doubles as the per-family slot vocabulary reference, and component files keep component code only.
  - Absent `slotStyles`, rendered output is unchanged.
  
  Follow-ups staged separately: `@kala-ui/react-app` composites adoption and normalizing `data-slot` names to the unprefixed vocabulary.

## 0.1.0-beta.3

### Patch Changes

- Fix Toast (Sonner Toaster) not following the active kala-ui theme — toasts stayed light when a dark theme was selected. The toaster now derives its theme from `useTheme().resolvedTheme` (`dark` and `high-contrast-dark` map to sonner `dark`, everything else to `light`, `system` resolved through `prefers-color-scheme`). An explicit `theme` prop still wins, and rendering without a `<ThemeProvider>` keeps the light default.

## 0.1.0-beta.2

### Patch Changes

- **TabsTrigger** now spaces icon + label children with a built-in `gap-1.5` on its content wrapper — previously the wrapper span swallowed any gap utility set on the trigger, so icon-and-text tabs rendered with zero spacing. Consumers no longer need `gap-*` on `TabsTrigger` for icon spacing.

## 0.1.0-beta.1

### Minor Changes

- b5cd997: Add stable `data-kala-component` identification attributes to every component root.
  
  Every component (and each compound part, e.g. `dialog-content`, `card-header`, `data-table-toolbar`) now renders `data-kala-component="<kebab-name>"` on its root element. This is a guaranteed-stable public API for DevTools debugging, e2e selectors, and targeted consumer CSS overrides.
  
  - No styling or behavior changes — the attribute is identification only.
  - The ad-hoc `data-comp` markers previously used by a few components were migrated to `data-kala-component` (update any selectors that queried `[data-comp='...']`).
  - shadcn-compatible `data-slot` attributes are unchanged.

## 0.1.0-beta.0

### Minor Changes

- 2b8adc2: Kala UI 0.1.0 — token-driven theming, full a11y coverage, React 19 APIs, and a hardened component catalog (100+ components, 3,500+ tests).
  
  #### Breaking changes
  
  - **Package split**: `@kala-ui/react` now ships the ~90 standard UI components only. The 15 app-level composites (`AppShell`, `Header`, `Footer`, `Sidebar`, `Navigation`, `NavLink`, `DataTable`, `Dnd`, all `Chart` components, `MetricCard`, `SessionCard`, `UserMenuDropdown`, `SocialLoginButton(s)`) moved to the new **`@kala-ui/react-app`** package, which depends on core. Import both packages and `@import "@kala-ui/react-app/styles"` after the core stylesheet. `isActivePath` moved to `@kala-ui/react-app`; `FormSkeleton`/`FieldGroupSkeleton` are exported from `/field` instead of `/skeleton`. See `docs/MIGRATION-0.1.md`.
  - **Theming**: Tailwind v4-native `globals.css` (`@theme`/`@custom-variant dark`); `@kala-ui/design-tokens` package, `tailwind-base` config export, `tailwind.config.ts`, and the `--overlay`/`--border-strong`/`--radius` token removals. Tokens are whole color values overridable on `:root`/`.dark`; alpha via `color-mix`. Custom helper classes renamed to `kala-*` and defined once in `styles/helpers.css`.
  - **`"use client"` directives** are emitted in both packages' dist — every component and hook server-renders in React Server Component apps without a manual client boundary.
  - **React 19 ref-as-prop**: all components accept `ref` directly (no more `forwardRef` objects).
  - **AppShell**: `navbar.collapsed`/`aside.collapsed` config removed in favor of breakpoint-correct off-canvas layout (`breakpoint` + width only).
  - **Button**: `asChild` now renders the child disabled correctly instead of dropping the attribute.
  - **Field** is context-based (`Field` + `FieldControl` wires `aria-describedby`/`aria-invalid`); **List** `as` prop removed (always renders an `li` wrapper); **List `lineClamp`** uses static utilities; **Avatar `alt` is required**; **Banner** default role is `status`.
  - **Text colors** normalized to `primary|secondary|destructive|success|warning|info|muted`; **variants×colors** standardized across form/display components; unified `size` scale; standardized `onValueChange` void callbacks; `useUncontrolled` dual (value/defaultValue) semantics.
  - **Charts** lazy-load apexcharts (no eager bundle import); chart colors resolve live CSS vars with SSR fallbacks.
  - **Hooks**: `useClickOutside(handler, { events, ignore })` options API returning a stable ref; `useScrollLock` reference-counted; `useHover`/`useElementSize`/`useIntersection` return callback refs (late-mount and node-swap safe); `useInterval.active` is reactive state; `useIdle` preserves `initialState`; React 19 `RefObject<T | null>` types.
  - Removed dead exports: `src/primitives/command` duplicate palette, `lib/animations`, `lib/use-mobile`.
  
  #### Added
  
  - `ThemeProvider`/`useTheme` (class strategy, localStorage, system preference) and six built-in themes (light, neutral, accent, dark, high-contrast-light, high-contrast-dark).
  - `FieldControl`, `Dialog size="full"`, `ErrorBoundary resetKeys` + default fallback, `Collapse id/className/style`, `TreeView` ARIA APG tree with roving tabindex, keyboard-navigable `Rating` (half steps), `useTableState` controlled `page`, `isActivePath` helper.
  - Storybook test-runner visual regression harness (smoke for every story, image snapshots for core components in light + dark), GitHub Actions CI, and a Next.js App Router consumer integration gate.
  
  #### Fixed
  
  - DateRangePicker closes after the second day click (react-day-picker v10 range semantics); DatePicker/ColorInput/TimePicker controlled-open, alignment, and scroll-into-view behavior; MultiSelect search reset and combobox a11y; TagInput IME composition guard; NumberInput float drift; FileUpload `accept` matching and same-file re-selection; Input suffix icon click-through; Alert re-render on children change; Navigation/Sidebar active-link prefix matching; sonner theme follows tokens.

### Patch Changes

- Updated dependencies [2b8adc2]
  - @kala-ui/react-hooks@0.1.0-beta.4

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

### 0.0.1-beta.8 - 2026-08

### Added
- **DataTable**: Server-side data fetching support with callbacks
  - `onSortChange` callback for server-side sorting
  - `onFilterChange` callback for server-side filtering
  - `pagination.onChange` callback for server-side pagination
  - `searchable.onChange` callback for server-side search
  - Pagination now respects `pagination.total` prop for accurate page counts
  - New Storybook example: "Server-Side Data Fetching"
  - Updated documentation with server-side examples

### 0.0.1 - 2025-01-06

#### Added
- Initial release of Kala UI React component library
- 65+ accessible components built with Radix UI primitives
- Tailwind CSS integration with design tokens
- Full TypeScript support
- Storybook documentation
- Comprehensive test coverage

#### Components
- Accordion
- Alert
- Alert Dialog
- Avatar
- Badge
- Banner
- Button
- Calendar
- Command
- Combobox
- Charts
- Checkbox
- Date Picker
- Dialog
- Drawer
- Dropdown Menu
- Empty State
- Field
- File Upload
- Footer
- Header
- Input
- Input Group
- Input OTP
- Label
- List
- Navigation
- DND
- Menubar
- Navigation Menu
- Page Transition
- Pagination
- Steps
- Slider
- Toast
- Popover
- Progress
- Radio Group
- Resizable
- Select
- Separator
- Scroll Area
- Skeleton
- Skeleton Fade
- Skip to Content
- Social Login Button
- Social Login Buttons
- Sparkline Chart
- Spinner
- Switch
- Table
- Table Skeleton
- Data Table
- Tabs
- Tag Input
- Textarea
- Tooltip
- Toggle
- Password Strength Indicator
- Card
- Metric Card
- Multi Select
- Sidebar
- Breadcrumbs
- User Menu Dropdown
- Session Card
- Loading
- Error Boundary

#### Features
- Accessibility-first design with Radix UI primitives
- Dark mode support via CSS variables
- Modular component architecture
- Customizable via Tailwind CSS
- Type-safe with TypeScript
- Comprehensive testing with Vitest

#### Documentation
- Interactive Storybook stories
- Component usage examples
- Props documentation
