# Touch, gestures, motion, navigation

## Touch
- Targets >= 44x44 CSS px (primary 48). Spacing >= 8px between neighboring targets.
- Small icon, big hit area: 24px icon + padding.
- No hover-only controls. Put hover polish in `@media (hover: hover)`.
- Pressed feedback within ~100 ms.
- Place the primary action where a thumb reaches (lower half) when it fits the flow; this is a design heuristic, not a rule.

## Gestures (WCAG)
- Path-based gestures (swipe, flick) and multi-finger gestures (pinch, two-finger scroll) need a single-tap alternative (SC 2.5.1, level A). Example from W3C: a map that supports pinch-zoom also has plus/minus buttons.
- Dragging needs a non-drag alternative (SC 2.5.7, level AA). Examples from W3C: a range slider also lets you tap the track or type a value; drag-to-reorder also has "Move up / Move down" buttons.
- So: swipe-to-delete needs a visible Delete in a menu; carousels need next/previous buttons; pull-to-refresh needs a Refresh button.
- Do not hijack the browser's own scroll/back gestures.

## Motion
- Motion shows what changed (open, close, confirm). Do not decorate every section.
- Durations: small feedback 100-200 ms, panels 200-300 ms (design defaults, tune per brand).
- Respect `prefers-reduced-motion`: replace movement with instant change or fade.
- Animate `transform` and `opacity` only, to avoid layout cost.

## Navigation
- Each screen has a URL. Back returns to the previous screen and previous scroll position.
- Modals/sheets: trap focus, close with Escape and a visible Close button, restore focus to the trigger.
- Bottom sheets and fixed bars add `env(safe-area-inset-bottom)` padding.
- Keep top-level navigation to a small number of items; hide the rest in a menu on mobile.
- Show where the user is (current page indicator that is not color alone).

## Feedback
- Every tap gets a visible response. Async results are announced to screen readers (`aria-live="polite"`; errors may use `role="alert"`).
