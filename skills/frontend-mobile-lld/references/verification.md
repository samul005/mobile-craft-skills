# Browser verification against the spec

Use the browser agent. Example prompt style (from Antigravity docs): `/browser Open http://localhost:3000, switch to a 390px viewport, check [flow], report console errors.`

## 1. Widths
Test 360, 390, 768, 1280. Screenshot each.
- No horizontal scroll: `document.documentElement.scrollWidth <= window.innerWidth`
- Overflow offenders: `[...document.querySelectorAll('*')].filter(e => e.getBoundingClientRect().right > innerWidth)`
- Small targets: `[...document.querySelectorAll('a,button,input,select,textarea,[role=button]')].filter(e => {const r=e.getBoundingClientRect(); return r.width && (r.width<44 || r.height<44)})` (inline links in text may be exempt)

## 2. Force every state in the spec
- Loading: throttle network, confirm indicator timing and no layout jump.
- Empty: return no data.
- Error: block the request or return an error; confirm message, field focus, retry, input kept.
- Offline: toggle offline; confirm behavior.
- Long content: paste very long names and translated-length text.
- Zoom 200% and larger text.

## 3. Interaction and a11y
- Keyboard only: Tab order matches spec, visible focus, Escape closes overlays, focus returns.
- Every gesture-only action has a tap alternative.
- Forms: correct keyboard type, autofill works, on-screen keyboard does not hide submit.
- Console: no errors, no failed requests.
- Optional: run an automated accessibility check and fix what it finds; automated tools do not catch everything.

## 4. Report (always)
| Spec item | Expected | Observed | Pass/Fail | Notes |
|---|---|---|---|---|
Then list: widths tested, states tested, states NOT tested, deviations from spec (with reason), open issues, placeholders left. Update the spec to match the final build.
