---
name: compact-single-screen
description: Use this skill whenever you design or build a tool, utility, calculator, converter, generator, form step, settings screen, dashboard card, or any website/app screen for phones where the user wants it to fit on one screen without scrolling ("no scroll", "fit the screen", "compact", "everything visible", "mobile compact", "don't fill the whole screen"). Applies the Compact Single-Screen layout + Progressive Disclosure pattern - the core task and primary action always visible, secondary options one tap away behind clear controls (split button, segmented control, dropdown, bottom sheet, accordion), a flexible main area, and safe fallbacks for zoom, large text, landscape and small phones. Asks the user about anything unclear BEFORE planning or coding.
---

# Compact Single-Screen + Progressive Disclosure

Pattern: ONE phone screen holds the whole core task. The main thing (upload, input, preview, result, primary action) is always visible. Everything secondary (formats, quality, advanced settings, help) is behind ONE clear control with a sensible default. The user finishes the task without scrolling the page.

## Use this skill when
- Building any tool or task screen for phones: converters, compressors, calculators, generators, quick forms, status/summary screens, editors-lite.
- The user says: no scroll, compact, fit the screen, everything in one screen, too much space used.
- An existing mobile screen is too tall, with big drop zones, many stacked rows or always-open option lists.

## Do not use (or use only inside sections) when
- Content IS the product and is meant to scroll: articles, feeds, long lists, tables, chat, long legal text. Keep the page scrolling; still use progressive disclosure inside it.
- Long forms (about 7+ fields): use a stepper (one step per screen). That is staged disclosure, not single-screen.

## Honest trade-off (read this)
"Fits one screen" is a goal for TASK screens, not a law. Accessibility wins: users who zoom or enlarge text must still reach everything, so the layout must be allowed to scroll in those cases. Never force the fit with `overflow: hidden` on the page. See `references/overflow-and-accessibility.md`.

## Workflow

### 0. Clarify first (HARD GATE - before any plan, spec, design or code)
Read `references/clarify-first.md` and run its check. If ANYTHING is unclear, missing, conflicting or needs a choice that is the user's to make, ask the user numbered questions with concrete options, then STOP and wait. Do not decide on your own, do not write an "Assumptions" list and continue, do not start work while waiting. After the answers, write a short Confirmed brief, then continue. If a new doubt appears later, pause and ask again. Only items the user explicitly delegated ("you decide") may be chosen by you, and each goes in the Decisions log.

### 1. State the core task
One sentence: "The user wants to ___ and ends by ___." Everything on screen must serve it.

### 2. Inventory and classify every element
List every control, text, image and option. Classify each:
- P0 Always visible: needed on every use of the core task, plus the primary action, results, errors and current status.
- P1 One tap away: needed sometimes (format, quality, units, sort). Goes behind a disclosure control.
- P2 Two taps or more: rare or advanced settings, help, about. Goes in a settings sheet or "More".
- P3 Remove: decoration, duplicate labels, marketing copy, anything that does not serve the task.

### 3. Build the screen budget
Use `references/screen-budget.md`. Count how many 48px rows fit at the SMALLEST target screen. If P0 does not fit, reclaim space in this order: remove, merge (put the caption inside the preview card), compress (smaller header), convert (button group to segmented control or dropdown), defer (bottom sheet), stage (stepper). Never shrink touch targets or text to make things fit.

### 4. Choose a disclosure pattern for each P1/P2 item
Use `references/progressive-disclosure-patterns.md` (option count and frequency decide the pattern). Every hidden option needs a good default, and the trigger must show the current value.

### 5. Build the app-shell layout
Use `references/layout-recipes.md`: header / flexible main / action bar, `svh` height, safe-area padding, a flexible preview region, a short-height fallback.

### 6. Add the overflow and accessibility fallbacks
Use `references/overflow-and-accessibility.md`.

### 7. Verify in the browser (mandatory)
Use `references/verification.md`: several phone sizes, landscape, forced states, large text, keyboard open, open sheets and dropdowns. Do not say "fits one screen" from code alone.

### 8. Report
Screen budget table (planned vs measured), sizes tested, what is hidden and where, defaults chosen, deviations, Decisions log. Say which sizes did NOT fit and what happens there.

## Hard rules
1. The primary action is always visible, never below the fold.
2. Every hidden option has a good default AND the trigger shows the current value ("Download JPG", "Quality 80%").
3. Each secondary option has ONE way to reach it (no duplicate entry points).
4. Triggers use text labels. Icon-only only for universal icons (close), with an accessible name.
5. Never hide: primary action, results, errors, required inputs, current status, price or legal info, destructive confirmations.
6. If a collapsed section contains an error, open it automatically.
7. Touch targets stay 44px minimum (primary 48). Inputs stay 16px or more. Remove content before shrinking these.
8. Use `svh`/`dvh` (with `vh` fallback), never plain `100vh` alone.
9. Photo/preview/result areas are flexible: they take the leftover height and fit inside it.
10. Sheets and dialogs: focus trap, visible Close, Escape, focus returns to the trigger.

## Hard numbers (verified against sources)
| Topic | Rule |
|---|---|
| Touch target | 44x44 CSS px default, 48 primary. WCAG 2.2 AA floor is 24x24; Apple 44pt; Material 48dp |
| Segmented control | No more than about 5 segments on iPhone (Apple HIG). Use equal-width segments, same kind of labels |
| Split button | Use when one action is the clear default with about 1-4 close variants. Arrow visually separated from label; text label; low discoverability if hidden (NN/g) |
| Viewport height | `100vh` is taller than the visible area while mobile toolbars show. `svh` = toolbars shown (safe for fit-on-screen), `dvh` = follows toolbars |
| Reflow | WCAG 1.4.10: no two-direction scrolling at 320 CSS px width. Vertical scrolling is allowed |
| Mobile dialogs | Common design systems turn modals into bottom sheets on phones; keep focus trap, visible close, focus return |
| Real phone sizes | About 360 CSS px wide is the most common mobile viewport; 390x844 (about 19% of iPhone traffic), 375x667 (iPhone SE, about 6%) |

## Pairing
- `human-mobile-ui`: tokens, human look, mobile rules.
- `frontend-mobile-lld`: write the screen spec and state matrix; put this skill's budget and disclosure decisions into that spec.

## Files
- `references/clarify-first.md` - ask-before-acting protocol and question bank. Read FIRST.
- `references/screen-budget.md` - test sizes, row math, space-reclaim order.
- `references/progressive-disclosure-patterns.md` - what to hide, which pattern, rules.
- `references/layout-recipes.md` - CSS app shell and recipes.
- `references/overflow-and-accessibility.md` - what happens when it does not fit.
- `references/tool-templates.md` - wireframes for common tool types.
- `references/verification.md` - browser checks and report.
- `assets/example-image-compressor.md` - worked example.

## Final checklist
- [ ] Core task is one sentence and every element serves it.
- [ ] Every element classified P0-P3; P3 removed.
- [ ] Budget fits at 360x640 (stress) and typical sizes.
- [ ] Primary action visible without scrolling.
- [ ] Each hidden option: default, visible current value, one entry point, text trigger.
- [ ] Preview/result area flexible; nothing uses fixed pixel heights for content.
- [ ] No `overflow: hidden` on html/body; zoom and large text still reach everything.
- [ ] Sheets and dropdowns tested open near the bottom of the screen.
