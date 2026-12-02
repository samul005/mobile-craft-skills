# Component spec template (copy per NEW component)

```markdown
## Component: [Name]

### Purpose and when NOT to use it
[one paragraph; name the component to use instead in the "not" cases]

### Anatomy
1. Container  2. [Part]  3. [Part]   (label each part; say which are optional)

### API (props / attributes)
| Name | Type | Default | Required | Notes |
|---|---|---|---|---|

### Variants and sizes
| Variant | Use for | Differences |
|---|---|---|
Sizes must keep the touch target >= 44px on touch screens.

### States
default | focus-visible | pressed | disabled | loading | error | success | selected | read-only
(Write what each looks like and which tokens change. Hover only as an enhancement inside `@media (hover: hover)`.)

### Tokens
| Property | Token |
|---|---|
| background | color-surface |
| padding | space-3 / space-4 |
| radius | radius-control |
| min height | tap |

### Responsive behavior
[mobile base, then wider; use container queries if the component sits in varying widths]

### Accessibility
- Element/role: [prefer native: button, a, input, details]
- Keyboard: [keys and results]
- Name: [visible label or aria-label]
- State exposure: [aria-expanded, aria-invalid, aria-busy, aria-describedby]
- Focus: visible ring, logical order, restore focus when an overlay closes

### Content rules
[max length, truncation, icon-only needs accessible name]

### Events / callbacks
[onPress, onChange ... with payloads]

### Do / Don't
- Do: ...
- Don't: ...

### Test cases
1. Renders at 360px without overflow.
2. Every state reachable and visually distinct without relying on color alone.
3. Works with keyboard only.
```
