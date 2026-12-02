# Screen budget

Goal: know BEFORE building whether the P0 elements fit, at the smallest phone you target.

## Test sizes (CSS px, portrait)
| Size | Why |
|---|---|
| 320 x 568 | Narrowest width to support (WCAG reflow is defined at 320 CSS px wide) |
| 360 x 640 | STRESS size: small visible height after browser toolbars. This is a design default, not a statistic |
| 375 x 667 | iPhone SE class (about 6% of iPhone traffic in one dataset) |
| 360 x 800 | Common Android size; 360 wide is the most common mobile viewport width |
| 390 x 844 | Most common iPhone size in the same dataset (about 19%) |
| 412 x 915 | Larger Android (Pixel class) |
| 844 x 390 | Landscape phone (single screen usually impossible; see overflow file) |
Heights above are device viewport heights. The VISIBLE height in a real browser is smaller while the address bar and toolbars are shown. Use `svh` and test in a real browser, not only an emulator.

## Row math
Row cost = control height + gap. Defaults: 48px control + 12px gap = 60px.
Available = H - header - action bar - safe-area - vertical padding.
Rows that fit = floor(Available / 60) (rows of fixed-height controls; the flexible preview takes what is left).

Example with ASSUMED numbers (replace with real ones): H = 640, header 56, action bar 72, padding 16 -> Available = 496. If the flexible preview needs at least 180, the controls get 316 -> 5 rows of 60. So at most 5 stacked controls fit; the 6th must be merged, converted or deferred.

## Budget table (put this in the spec and the final report)
| Region | Height rule | Min | Planned at 360x640 | Measured |
|---|---|---|---|---|
| Header | fixed 48-56 | 48 | 56 | |
| Main (flexible) | 1fr | 180 | 288 | |
| Option rows | n x 60 | - | 2 x 60 | |
| Action bar | auto + safe-area | 64 | 72 | |
| Total | <= visible height | | 536 | |

## Reclaim order (stop as soon as it fits)
1. Remove P3 (decoration, duplicate titles, helper text that repeats the label).
2. Merge: caption/meta inside the preview card; two small related controls side by side; label inside the trigger ("Format: JPG").
3. Compress: header 56 -> 48, no hero, no big drop zone (a compact button instead on phones).
4. Convert: a stack of buttons -> segmented control (<= 5) or dropdown/split button.
5. Defer: P1/P2 into a bottom sheet or accordion.
6. Stage: split the task into steps (only for real sequences).

Never: shrink touch targets below 44px, drop input text below 16px, hide the primary action, or hide errors.
