# Progressive disclosure patterns

Definition (Nielsen Norman Group): defer advanced or rarely used features to a secondary UI, so the main screen stays simple and users see only what they need first.
Staged disclosure is different: it splits a sequence into steps (wizard). Use it for long forms, not for options on a single task screen.

## Rules (from NN/g guidance)
1. Get the split right: P0 up front, P1/P2 behind. If users need something in most sessions, it is P0.
2. Make it obvious how to reach the secondary level: visible control, text label, visual cue (arrow, "More options").
3. One way to reach each secondary option. Do not add several buttons that open the same thing.
4. Hidden options need reasonable defaults, so the app does the right thing even if the user never opens them.
5. Hidden things go undiscovered. Show the current value on the trigger and use clear wording.
6. Do not hide what people need to finish the task or to notice a problem.

## Never hide
Primary action, results, errors and warnings, required inputs, current status (loading, saved, offline), price/fees/legal info, destructive confirmations, anything the user must verify before submitting.

## Pattern chooser
| Situation | Use | Notes |
|---|---|---|
| 2-5 mutually exclusive choices, used often, short labels | Segmented control | Equal widths; max about 5 on iPhone; options are same type (all text); not for page navigation |
| One default action plus about 1-4 close variants of that action (Download as JPG/WebP/PNG) | Split button | Label does the default; separate arrow opens the variants; text label; arrow clearly separated; show current variant in the label; first menu item mirrors the default |
| 6+ choices, or long labels | Native select or dropdown menu; on phones a bottom-sheet picker | Native select gives the OS picker for free |
| A group of advanced settings | "Options"/"Settings" button opening a bottom sheet | Trigger shows a summary: "Options - 80% - JPG" |
| Extra explanation, details, FAQ | Accordion or `<details>` | Closed by default; clear summary text; auto-open if it contains an error |
| Real sequence of questions/steps | Stepper (staged disclosure) | One decision per step; keep entered data on Back |
| Few rare extras | Overflow "More" menu | Max one per screen; trigger has an accessible name |
| Help text for a field | Inline hint, or an "i"/"Help" button opening a sheet | No hover-only tooltips on touch |

## Choosing between segmented control and split button (common case)
- User must SEE which format is chosen and switches often -> segmented control (one tap, costs one row).
- Format is a "secondary" decision and the default is right most of the time -> split button (saves a row, costs an extra tap).
- If unsure, ask the user (clarify-first). Do not pick silently.

## Bottom sheet rules
- Use dialog semantics: focus moves in, is trapped while open, Escape closes, focus returns to the trigger.
- A visible Close button (first in order). Backdrop tap may also close.
- Dragging the sheet handle needs a non-drag alternative (WCAG 2.5.7): the Close button covers it.
- Targets inside >= 44px. Content scrolls INSIDE the sheet; the sheet has a max height (about 85svh, design default) so the Close button stays reachable.
- Do not nest sheets.
- Apply or live-update: say which. Prefer live-update with a visible result for simple choices; use an explicit "Apply" only for settings that cost time to apply.

## Dropdown/menu rules
- Opens in the direction that has room (up near the bottom of the screen). Test it near the bottom edge.
- Menu items >= 44px high. Selected item marked by more than color.
- Menu closes after selection; the trigger updates to show the new value.

## Persist choices
Remember the last chosen option (storage) when it is a preference, not a one-off. Say so if it is not obvious.

## Anti-patterns
- Hiding the primary task in a hamburger menu.
- Icon-only triggers with no label (mystery meat).
- The same setting reachable from two places.
- Collapsing an accordion that holds an error.
- Defaults that are bad for most users.
- Disclosure controls that look like decoration (low contrast, tiny).
