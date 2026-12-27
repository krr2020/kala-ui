---
"@kala-ui/react": patch
---

Fix a long selected label spilling past the Select trigger border and pushing the chevron outside. The trigger truncated its value through `*:data-[slot=select-value]`, but `SelectValue` never set `data-slot`, so nothing matched. `SelectValue` now renders `data-slot="select-value"` like every other Select part, the trigger's child rule is `truncate` (an ellipsis — the previous `line-clamp-1` only hard-clipped under the trigger's `whitespace-nowrap`), and the `*:data-[slot=select-value]:flex` / `items-center` / `gap-2` utilities are dropped because their `display: flex` overrode the clamp. Item children that are not plain text should bring their own row layout (for example a `flex items-center gap-1` span around an icon and label).
