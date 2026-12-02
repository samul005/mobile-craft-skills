# When it does not fit, and accessibility

## Why the fit is a goal, not a law
- WCAG 1.4.10 (Reflow, AA): content must work at 320 CSS px width without scrolling in two directions. Vertical scrolling is fine. So a user zooming to 400% on a desktop gets a narrow, taller layout, and that layout MUST scroll vertically.
- WCAG 1.4.4 (Resize text, AA): text can be enlarged to 200% without loss of content or function.
- Therefore: never `overflow: hidden` on `html`/`body` to force the fit, never fixed pixel heights for text containers, never clip the primary action.

## Overflow policy (in order)
1. Typical case: everything fits, no scrolling.
2. Large text / zoom / small height: the flexible main region scrolls INSIDE itself; header and primary action stay reachable.
3. Very short height (landscape, split screen; about <= 480px): release the pinned layout, let the whole page scroll (see layout recipe 5), or switch to two columns.
4. Content that is naturally long (results, lists): it lives in the flexible region and scrolls there. Everything else stays compact.

## Keyboard (on-screen) open
- Focused field and the primary action must stay reachable. Test with the keyboard open on a small phone.
- Viewport units may not react to the on-screen keyboard the same way in every browser. Test real behavior, and let the page scroll the focused field into view.

## Landscape
Single screen is usually impossible (height about 390px). Allow scroll or a two-column layout. Do not lock orientation.

## Screen reader and keyboard
- Disclosure trigger: `<button aria-expanded="false" aria-controls="id">`; update `aria-expanded`.
- Split button: main button + arrow button with `aria-haspopup="menu"` and an accessible name ("Choose download format").
- Segmented control: a radio group (`role="radiogroup"`, native radios styled) with a group label.
- Dialog/sheet: `role="dialog"` (or `<dialog>`), `aria-modal`, labelled by its title; focus trap; Escape closes; focus returns to the trigger.
- Announce async changes (new preview size, errors) with `aria-live="polite"` (errors may use `role="alert"`).
- Tab order = visual order: header, main controls, preview, action bar.
- Visible focus ring on every control. Touch targets 44px+.
- Do not rely on colour alone for selected state.

## Dragging and gestures
Anything done by dragging (sheet handle, reorder) needs a tap alternative (WCAG 2.5.7). Swipe-only actions need a visible button.

## Motion
Sheet and menu open/close: short (about 200ms), and instant when `prefers-reduced-motion` is set.
