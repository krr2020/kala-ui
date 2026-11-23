# @kala-ui/react-app

## 0.1.0-beta.19

### Patch Changes

- Updated dependencies [39e8d74]
  - @kala-ui/react@1.0.0-beta.18

## 0.1.0-beta.18

### Patch Changes

- fixes for new changes
- Updated dependencies
  - @kala-ui/react@1.0.0-beta.16

## 0.1.0-beta.17

### Patch Changes

- Fix **DataTable** mobile cards to wrap title and stacked cell content in a `div` instead of `p`, avoiding invalid `<p>` inside `<p>` DOM nesting (React hydration warnings) when cells render block text components.

## 0.1.0-beta.16

### Patch Changes

- Fix data table
- Updated dependencies
  - @kala-ui/react@1.0.0-beta.15
  - @kala-ui/react-hooks@0.1.0-beta.2

## 0.1.0-beta.14

### Minor Changes

- df449c1: feat(data-table): mobile layout modes with per-column roles.
  
  `DataTable` gains `mobile?: "scroll" | "stack" | "cards"` (default `"scroll"`, today's table + horizontal overflow) and `mobileBreakpoint` (default 768). Below the breakpoint, `cards` collapses marked columns into title/badge/meta lines and `stack` renders every visible column as a label-value row; selection, row click, toolbar, pagination, loading and empty states all keep working, and the layout is SSR-safe (desktop-first render).
  
  ```tsx
  <DataTable
    mobile="cards"
    columns={[
      { id: "name", header: "Name", accessorKey: "name", mobile: "title" },
      { id: "status", header: "Status", accessorKey: "status", mobile: "badge" },
      { id: "roll", header: "Roll No", accessorKey: "roll", mobile: "hidden" },
    ]}
  />
  ```
  
  BREAKING: `ColumnDef.hideOnMobile` is removed. Migrate `hideOnMobile: true` to `mobile: "hidden"`. Unmarked columns stay visible on mobile as stacked label-value rows instead of disappearing.

### Patch Changes

- data table to support mobile list view
- Updated dependencies
  - @kala-ui/react@1.0.0-beta.13

## 0.1.0-beta.13

### Patch Changes

- CHnages for drawer
- Updated dependencies [ce1117a]
- Updated dependencies [8711f3b]
- Updated dependencies
  - @kala-ui/react@1.0.0-beta.12

## 0.1.0-beta.12

### Patch Changes

- Updated dependencies
- Updated dependencies
  - @kala-ui/react@1.0.0-beta.11

## 0.1.0-beta.11

### Patch Changes

- Updated dependencies
  - @kala-ui/react@0.1.0-beta.10

## 0.1.0-beta.10

### Patch Changes

- Fixes
- Updated dependencies
  - @kala-ui/react@0.1.0-beta.9

## 0.1.0-beta.9

### Patch Changes

- Updated dependencies
  - @kala-ui/react@0.1.0-beta.8

## 0.1.0-beta.8

### Patch Changes

- Updated dependencies
  - @kala-ui/react@0.1.0-beta.7

## 0.1.0-beta.7

### Patch Changes

- Updated dependencies [8382731]
  - @kala-ui/react@0.1.0-beta.6

## 0.1.0-beta.6

### Patch Changes

- new changes
- Updated dependencies
  - @kala-ui/react@0.1.0-beta.5
  - @kala-ui/react-hooks@0.1.0-beta.1

## 0.1.0-beta.5

### Patch Changes

- Updated dependencies [5ecd609]
- Updated dependencies [ed367cc]
  - @kala-ui/react@0.1.0-beta.4

## 0.1.0-beta.4

### Patch Changes

- Updated dependencies
  - @kala-ui/react@0.1.0-beta.3

## 0.1.0-beta.3

### Minor Changes

- NavLink: optional anchor mode. Passing `href` renders a real `<a>` (default button behavior unchanged otherwise) so top-level navigation targets keep native middle-click/clone-tab semantics. In anchor mode: `active` sets `aria-current="page"`; button-only props (`type`, `disabled`) are never spread onto the anchor (`disabled` degrades to `aria-disabled` + pointer-events styling); a plain left-click is preventDefaulted for client-side routing while modifier/middle clicks stay native. Nested-collapse (chevron toggle) remains button-mode-only.

## 0.1.0-beta.2

### Patch Changes

- Updated dependencies
  - @kala-ui/react@0.1.0-beta.2

## 0.1.0-beta.1

### Minor Changes

- b5cd997: Add stable `data-kala-component` identification attributes to every component root.
  
  Every component (and each compound part, e.g. `dialog-content`, `card-header`, `data-table-toolbar`) now renders `data-kala-component="<kebab-name>"` on its root element. This is a guaranteed-stable public API for DevTools debugging, e2e selectors, and targeted consumer CSS overrides.
  
  - No styling or behavior changes — the attribute is identification only.
  - The ad-hoc `data-comp` markers previously used by a few components were migrated to `data-kala-component` (update any selectors that queried `[data-comp='...']`).
  - shadcn-compatible `data-slot` attributes are unchanged.

### Patch Changes

- Updated dependencies [b5cd997]
  - @kala-ui/react@0.1.0-beta.1

## 0.1.0-beta.0

### Added

- New package splitting Kala UI along architectural lines: standard UI primitives live in `@kala-ui/react`; this package holds the app-level composites.
- **Application chrome**: `AppShell`, `Header`, `Sidebar`, `Footer`, `Navigation`, `NavLink` (+ `isActivePath` helper).
- **Data composites**: `DataTable` (sorting, filtering, pagination, selection, bulk actions, server-side mode), `Dnd` sortable lists/boards (dnd-kit).
- **Charts**: theme-aware ApexCharts wrappers — `AreaChart`, `BarChart`, `LineChart`, `DonutChart`, `RadialBarChart`, `SparklineChart`.
- **Widgets**: `MetricCard`, `SessionCard`, `UserMenuDropdown`, `SocialLoginButton`, `SocialLoginButtons`.
- Utilities-only stylesheet (`@kala-ui/react-app/styles`) — theme, tokens, preflight and helpers ship once via `@kala-ui/react/styles`.
- React Server Component support: every component module is emitted with a `"use client"` banner; `dist/lib` stays server-safe.
