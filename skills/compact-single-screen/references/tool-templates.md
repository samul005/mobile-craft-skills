# Templates for common tool types (mobile, 360-390px)

Each template: P0 always visible, P1/P2 hidden with a pattern. Adapt; do not copy blindly. Check the budget.

## 1. File tool (compressor, converter, resizer)
```
[ Upload image ]            P0 (compact button; drop zone only on desktop)
[ Preview (flexible)   ]    P0, caption inside: "Compressed 80% - 57 KB"
[ Quality: 80% v ]          P1 (row or sheet), default 80%
[ Download JPG | v ]        P0 primary, split button, formats = P1
```
Patterns: split button for formats, optional segmented control if formats must stay visible.

## 2. Calculator / unit or currency converter (EMI, BMI, units)
```
[ Amount input   ]  P0
[ From v ] [ To v ] P0 (two selects on one row if they fit)
[ Result (large) ]  P0, live-updating, announced
[ Options v ]       P1 (rounding, advanced inputs) in a sheet
[ Copy ] [ Reset ]  P0/P1
```

## 3. Generator (QR code, password, hashtag, text formatter)
```
[ Input           ]  P0
[ Output preview  ]  P0, flexible
[ Options: Size - Color - Style ]  P1 in a bottom sheet, trigger shows a summary
[ Copy / Download ]  P0 primary
```

## 4. Form step (login, signup step, booking, checkout step)
```
Step 2 of 4 - Delivery   header
[ field ] [ field ] [ field ]   max about 3-4 fields per step
[ Continue ]  primary, label says what happens
```
More than about 7 fields total: stepper (staged disclosure). Keep data on Back. Address/payment: right keyboard types and autofill (see forms rules in frontend-mobile-lld).

## 5. Light editor (crop, filters, trim)
```
[ Canvas (flexible)          ]  P0
[ Tool tabs: Crop Filter Text ]  P0, segmented/tab row (<= 5)
[ Active tool's controls ]       P1, ONE tool's controls shown at a time
[ Save ]                         primary
```
Undo/redo visible if edits are destructive.

## 6. Status / dashboard summary
```
[ Key number + status ]  P0
[ 2-3 most-used actions ] P0
[ Details > ]  P1: opens a sheet or next screen
```
No more than about 3 metrics on first view.

## 7. Search / list (list is allowed to scroll)
```
[ Search ] [ Filters (n) ]   P0 (filters open a sheet; trigger shows the active count)
[ List (scrolls)         ]
```
The list scrolls; the controls above stay compact.

## 8. Settings screen
Group rows; each row shows its current value on the right; a row opens a sheet or sub-screen. Do not show all options inline.
