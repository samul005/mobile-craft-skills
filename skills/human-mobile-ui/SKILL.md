---
name: human-mobile-ui
description: Use this skill whenever you build, restyle or review ANY web UI - website, landing page, dashboard, web app screen, form, navigation, or reusable component - especially when the user mentions mobile, responsive, compact, "looks AI-made", polished, human-designed, or reusable components. Enforces mobile-first layout, safe touch sizes, a reusable token and component system, a human-looking design process, and mandatory browser verification at phone widths before you say "done".
---

# Human Mobile-First UI

Goal: UI that works on a phone first, reuses one component system, and does not read as "generated".

## Use this skill when
- Creating or editing pages, layouts, components, forms, navbars, dashboards, landing pages.
- The user says: responsive, mobile, compact, reusable, clean, polished, "not AI-looking".
- Reviewing an existing UI that breaks on small screens.

## Do not use this skill when
- The task has no UI (backend, CLI, data scripts).
- The user gave a full design system or Figma spec that conflicts with these defaults. Their spec wins; keep the mobile and verification rules.

## Workflow (follow in order)

### 1. Set direction BEFORE writing code
Decide, or ask the user for, these five things:
1. What is this and who uses it? (one sentence)
2. The one main action on the screen.
3. One reference site or screenshot to borrow structure from.
4. A token plan: 4-6 named colors, 1-2 fonts with roles, spacing scale, radius rule.
5. One memorable element. Everything else stays quiet.

Copy `references/tokens.css` into the project and fill it with the token plan. Then read `references/ai-tells.md` and check the plan: if it equals what you would produce for any similar site, change at least one part and say what you changed.

### 2. Build mobile-first
- Write base CSS for a ~360-390px screen. Add `min-width` media queries (or container queries) only to upgrade layouts for wider screens. Never write desktop first and shrink.
- Single column by default. Grids appear only when width allows.
- Obey the "Mobile rules" below.

### 3. Reuse components
- Build each primitive once (button, input, card, nav, section, sheet) using `references/components.md` and the tokens.
- Pages compose these components. Do not restyle a button inside a page.
- If you need a variant, add it to the component, not to the page.

### 4. Verify in the browser (mandatory)
Use a real browser tool (such as `/browser` in Antigravity, Playwright MCP, or Chrome DevTools MCP). Do not report done from code alone. Example prompt:
`Open http://localhost:3000, switch to a 390px viewport, verify the navigation opens and closes, report console errors.`

Check at widths 360, 390, 768, 1280. At each width take a screenshot and confirm:
- No horizontal scroll. Console test: `document.documentElement.scrollWidth <= window.innerWidth`.
- Find overflow offenders: `[...document.querySelectorAll('*')].filter(e => e.getBoundingClientRect().right > innerWidth)`
- Tap targets: `[...document.querySelectorAll('a,button,input,select,textarea,[role=button]')].filter(e => {const r=e.getBoundingClientRect(); return r.width && (r.width<44 || r.height<44)})` (inline text links inside paragraphs can be exempt).
- Nav, forms, dialogs work by tap and by keyboard (visible focus ring).
- No console errors, no failed requests.
Fix what you find, re-run, and only then continue.

### 5. Human polish pass
- Replace every placeholder with real content, or list it as a placeholder in your report.
- Remove one decoration that does not help the user.
- Read all text aloud. Rewrite anything that sounds like marketing filler.
- Check that spacing rhythm differs between sections (not identical padding everywhere).

### 6. Report honestly
List: widths tested, screenshots, issues fixed, issues left, placeholders remaining. Do not claim "fully responsive" for widths you did not test.

## Mobile rules (sourced numbers)
| Rule | Value | Why |
|---|---|---|
| Viewport meta | `width=device-width, initial-scale=1, viewport-fit=cover`. Never `user-scalable=no` or `maximum-scale=1` | Disabling zoom hurts accessibility |
| Touch target | Default 44x44 CSS px, primary actions 48x48 | Apple HIG 44pt; Material 48dp; WCAG 2.5.5 (AAA) 44px; WCAG 2.5.8 (AA) minimum is only 24px |
| Small icons | Keep icon small, grow hit area with padding (24px icon + 12px padding = 48px) | Looks light, taps easily |
| Input font size | 16px or more | iOS Safari auto-zooms inputs below 16px |
| Full-height sections | `min-height: 100svh` (fallback `100vh` first). Use `dvh` only when you want it to follow the toolbar | `100vh` is taller than the visible area when mobile toolbars are shown. The on-screen keyboard does not change these units |
| Hover | Never hide controls behind hover only. Use `@media (hover: hover)` for hover-only polish | Touch screens have no reliable hover |
| Body text | At least 16px, line length under 80 characters, fluid sizes with `clamp()` | Readability |
| Images/video | `max-width:100%; height:auto`, set width and height attributes to avoid layout shift | Prevents overflow and jumping |
| Safe areas | Pad fixed bars with `env(safe-area-inset-bottom, 0px)` | Notches and home bars |
| Motion | Wrap non-essential animation in `prefers-reduced-motion: no-preference` | Accessibility |

Support note: `svh/lvh/dvh` work in Chrome 108+, Firefox 101+, Safari 15.4+.

## Human-made look (summary)
Details in `references/ai-tells.md`. Short version:
- Choose fonts, colors and layout for THIS subject, not defaults.
- One memorable element, quiet everything else.
- Vary card sizes and section rhythm. Do not chop all content into identical rounded cards.
- No fade-and-slide-up on every section. One deliberate motion moment at most; motion that answers a tap is fine.
- Plain, specific copy. Buttons say what happens ("Save changes", not "Submit").

## Pairing
- `clarify-first`: Run before setting direction if purpose, audience, or brand choices are unclear.
- `frontend-mobile-lld`: Use when a screen needs a full low-level spec and 11-state matrix before coding.
- `compact-single-screen`: Use when building a tool or utility screen that must fit a single mobile viewport without scrolling.

## Files in this skill
- `references/tokens.css` - tokens + safe base CSS (copy into project).
- `references/components.md` - reusable component patterns (button, input, nav, card, bottom bar).
- `references/ai-tells.md` - checklist of generic "AI look" patterns and what to do instead.
