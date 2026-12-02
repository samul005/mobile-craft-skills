# Verification (mandatory, in the browser)

Use the browser agent. Example prompt style: `/browser Open http://localhost:3000, switch to a 360x640 viewport, run the fit check, take a screenshot, report console errors.`

## 1. Sizes
Run at 320x568, 360x640, 375x667, 360x800, 390x844, 412x915, and landscape 844x390.

## 2. Fit check (console)
```js
(() => {
  const de = document.documentElement;
  const action = document.querySelector('.app__actions, [data-primary-action]');
  const main = document.querySelector('.app__main');
  return {
    viewport: [innerWidth, innerHeight],
    pageScrolls: de.scrollHeight > innerHeight,         // want false at typical sizes
    horizontalScroll: de.scrollWidth > innerWidth,      // want false at every size
    primaryActionVisible: action ? action.getBoundingClientRect().bottom <= innerHeight : 'no action found',
    mainScrollsInside: main ? main.scrollHeight > main.clientHeight : 'no main found'  // want false at typical sizes
  };
})()
```
Pass at 360x640 and larger: pageScrolls false, horizontalScroll false, primaryActionVisible true, mainScrollsInside false (in the normal state).
Smaller/landscape sizes may scroll; that is allowed, but the primary action must stay reachable.

## 3. Force the hard states
- Empty state and filled state (screen must not jump).
- Tall portrait photo AND very wide photo in the preview.
- Long file name, long translated text, error message shown.
- Text size 200% and browser zoom (content reachable, no two-direction scroll).
- On-screen keyboard open on a field.
- Dropdown/split-button menu open near the bottom: not clipped, opens upward if needed.
- Bottom sheet open: Close button visible, content scrolls inside, focus trapped, Escape closes, focus returns.
- Offline / slow / failed action: error visible, not hidden in a collapsed section.

## 4. Interaction and accessibility
- Every hidden option reachable in <= 2 taps, one entry point each.
- Trigger shows the current value after changing it.
- Keyboard only: logical order, visible focus, menus operable with arrow keys and Escape.
- Targets >= 44px: run the small-target check from `human-mobile-ui` verification.
- No console errors.

## 5. Report (always)
| Check | Size/state | Expected | Observed | Pass/Fail |
|---|---|---|---|---|
Then: budget table (planned vs measured), sizes that did NOT fit and why, what is hidden and where, defaults, Decisions log. Say which states you did not test.
