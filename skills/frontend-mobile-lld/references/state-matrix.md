# State matrix

Fill one row per state for every element that depends on data, input or network. Write "N/A - reason" if a state truly does not apply.

| State | Specify |
|---|---|
| Default | what shows |
| Focus-visible | visible ring (not color alone), never removed |
| Pressed/active | immediate feedback (<= 100 ms) |
| Disabled | looks disabled AND explains why if the reason is not obvious |
| Loading | see timing rules below |
| Empty | what, why, and the next action |
| Error | what went wrong, how to fix, retry action |
| Success | confirmation using the same verb as the action ("Saved") |
| Offline / slow | what still works, what is queued, how it recovers |
| Partial | some data missing: show what exists, mark what is missing |
| Long content | wrap, truncate with ellipsis, or expand; never overflow the screen |
| Zoom 200% / large system text | layout still works, no clipped text |

## Loading timing rules
Based on the three response-time limits from Nielsen Norman Group: 0.1 s feels instant, 1 s keeps the user's flow, 10 s is the limit of attention.
- Under ~0.1 s: show nothing, just the result.
- Up to ~1 s: no special indicator, or a subtle transition.
- About 1-10 s: spinner for actions, skeleton for known content layouts.
- Over ~10 s: progress bar (percent if known) plus an honest estimate; let the user leave and come back.
- Every loading state needs a timeout that turns into a real error state with a retry button.
Source note: sources differ on the grace delay before showing an indicator. A newer Nielsen article suggests about 1 s; an engineering write-up suggests 300-500 ms. Default in specs: show the indicator after 400 ms and keep it visible at least 500 ms so it does not flicker. This default is a design choice, not a standard. State the chosen numbers in the spec.
- Skeletons must match the final layout size so content does not shift (protects CLS).
- Evidence that skeletons feel faster than spinners is mixed; use them for familiar layouts, not as a rule.

## Error copy rules
- Say what happened and how to fix it. No blame ("You entered..."), no vague "Something went wrong".
- Name the field and the fix: "Enter a valid email like name@example.com".
- Keep the user's input. Do not clear the form on error.
- Errors in forms: inline next to the field, plus a summary at the top for several errors; move focus to the first error or the summary on submit.
- Network errors: say if it is the connection or the server; offer Retry.

## Empty state rules
- Say why it is empty ("No orders yet") and give one action ("Browse products").
- Filtered-zero: say which filters are active and offer "Clear filters".
- First-use empty: explain the value in one sentence, not a tutorial.
