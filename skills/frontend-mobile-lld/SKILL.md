---
name: frontend-mobile-lld
description: Use this skill whenever the user wants a detailed (low-level) design, spec, handoff or "LLD" for a mobile or responsive web UI, OR wants a screen, flow, form, or component built carefully for phones. Triggers include low level design, LLD, detailed design, component spec, screen spec, state design, UI/UX spec, design handoff, mobile web, responsive, forms, loading/empty/error states, accessibility, and "build this screen properly". Produces a precise written spec (layout per width, components, tokens, states, interactions, forms, accessibility, performance, acceptance tests) BEFORE coding, then implements and verifies in the browser against that spec.
---

# Frontend Mobile Web - Low-Level Design (LLD)

LLD = the detailed, component-level design. High-level design says WHICH screens and flows exist. LLD says HOW each screen and component is built: structure, exact states, tokens, behavior, data, accessibility, responsive rules. Goal: a developer (or you) never has to guess.

## Use this skill when
- The user asks for a spec, handoff, detailed design or LLD of a UI.
- Building any non-trivial screen, flow, form or reusable component for mobile web.
- A UI "works on desktop but not on phone", or has missing loading/empty/error states.

## Do not use this skill when
- Pure backend/architecture questions (that is system LLD for classes and APIs, not UI).
- A one-line CSS tweak. Just fix it, but still check it at 390px.

## Pairing
- `clarify-first`: Run before gathering HLD inputs if scope, stack, or user goals are unclear.
- `human-mobile-ui`: If installed, use its `tokens.css`, component patterns, and "human look" rules. This skill adds the specification and state layer on top. Do not duplicate tokens; reference them.
- `compact-single-screen`: Use when the screen is a single-viewport tool or utility, and put its budget and disclosure decisions into the screen spec.

## Workflow

### 1. Gather HLD inputs (do not stall)
Need: screen list, user goal per screen, main action, stack (React/Vue/plain), existing design system. If something is missing, write a 3-5 line "Assumptions" block and continue. Ask only about true blockers (one question at a time).

### 2. Flow and screen inventory
For each screen: name, URL/route, entry points, exits, primary action, what Back does. Each distinct screen gets its own URL so Back, refresh and sharing work.

### 3. Write the screen spec
Use `references/screen-spec-template.md`. One spec per screen. Layouts are written for ~360-390px FIRST, then what changes at wider widths. Use tokens, not raw values (`space-4`, not `16px`). Explain the why for non-obvious choices.

### 4. Write component specs (only for NEW components)
Use `references/component-spec-template.md`. Reuse existing components first. Variants live in the component, never in the page.

### 5. Fill the state matrix
Every element that depends on data, input or network gets every state from `references/state-matrix.md` (default, focus, active, disabled, loading, empty, error, success, offline, partial, long content). "Not applicable" must be written down, not skipped.

### 6. Apply the rule sets
- Forms: `references/forms-and-input.md`
- Touch, gestures, motion, navigation: `references/interaction-and-gestures.md`
- Speed budget and layout stability: `references/performance-budget.md`

### 7. Spec review gate
Run the checklist at the bottom of this file. For a large feature, show the user a short summary of the spec and get a go-ahead. For a small component, continue without waiting.

### 8. Implement from the spec
Mobile-first CSS, semantic HTML (`<form>`, `<label>`, `<button>`, `<nav>`, `<main>`), tokens only. If the spec is wrong or incomplete, fix the SPEC first, then the code.

### 9. Verify in the browser against the spec (mandatory)
Follow `references/verification.md`. Test widths 360, 390, 768, 1280 and force each state (slow network, offline, empty, error). Do not say "done" from code alone.

### 10. Close the loop
Update the spec to match what was built. Report: spec path, widths and states tested, deviations from spec with reasons, open issues, placeholders. Never claim a state or width was tested if it was not.

## Principles
1. Do not assume. If it is not in the spec, someone will guess.
2. Tokens, not values.
3. Show all states, not just the happy path.
4. Describe the why.
5. Every rule must be testable. Prefer numbers ("44px min", "LCP <= 2.5s") over adjectives ("big", "fast").

## Hard numbers (verified against official or standards sources)
| Topic | Rule |
|---|---|
| Touch target | Default 44x44 CSS px; primary actions 48. WCAG 2.2 AA floor is 24x24 (SC 2.5.8); 44 is the AAA level (SC 2.5.5); Apple 44pt; Material 48dp |
| Input text size | 16px or more, else iOS Safari zooms on focus |
| Core Web Vitals "good" (75th percentile) | LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1 |
| Response-time feel (Nielsen) | 0.1 s feels instant; 1 s keeps flow; 10 s is the attention limit |
| Gestures | Anything done by a path-based or multi-finger gesture needs a single-tap alternative (WCAG 2.5.1, level A). Anything done by dragging needs a non-drag alternative (WCAG 2.5.7, level AA) |

## Spec review checklist
- [ ] Every screen has route, entry, exit, primary action, Back behavior.
- [ ] Layout described for 360-390px first, then wider.
- [ ] All tokens named; no raw hex/px in the spec except tokens table.
- [ ] State matrix complete for each data/input/network element.
- [ ] Forms follow `forms-and-input.md` (labels, type, autocomplete, inputmode, button text).
- [ ] No gesture-only or drag-only action without a tap alternative.
- [ ] Focus order, labels, headings, announcements written.
- [ ] LCP element and reserved space for late content named.
- [ ] Copy written for success, empty and error (not "Something went wrong").
- [ ] Acceptance criteria are testable.

## Files
- `references/screen-spec-template.md` - screen LLD template.
- `references/component-spec-template.md` - component LLD template.
- `references/state-matrix.md` - states, loading timing, error and empty rules.
- `references/forms-and-input.md` - mobile form rules.
- `references/interaction-and-gestures.md` - touch, gestures, motion, navigation.
- `references/performance-budget.md` - speed and layout stability.
- `references/verification.md` - browser verification steps and report format.
- `assets/example-login-screen-spec.md` - a worked example.
