# Worked example: image compressor/converter ("Mobile 2")

## Core task
"The user wants to shrink an image and save it in a chosen format, ending with a download."

## Clarify-first answers (example; in real work these come from the user)
Phone-first tool; desktop should also work; default format JPG; quality default 80%; no page scroll in the normal case; remember last format: yes.

## Inventory and classification
| Element | Class | Where |
|---|---|---|
| Upload image | P0 | compact button at top (phone); drop zone enhancement on desktop only |
| Preview | P0 | flexible card |
| "Compressed 80% - 57 KB" | P0 | caption inside the preview card (merged, saves a row) |
| Download | P0 | primary split button, bottom |
| Format (JPG/WebP/PNG) | P1 | split button menu; current format in the label |
| Quality slider | P2 | "Quality 80%" row opens a sheet (not in the first drawing; only if the user wants it) |
| Big drag & drop box | P3 on phones | removed (drag-drop is a desktop enhancement; tap opens the file picker) |

## Wireframe (360x640)
```
+------------------------+
| Compress image         |  header 56
| [ Upload image ]       |  48
| +--------------------+ |
| |  preview (flexible)| |
| |                    | |
| | Compressed 80% 57KB| |  caption inside
| +--------------------+ |
| [ Download JPG |  v  ] |  72 action bar (split button)
+------------------------+
```

## Budget at 360x640
Header 56 + upload 48 + gaps 24 + action bar 72 + padding 16 = 216 -> preview gets about 424px. Fits.

## Disclosure spec
- Split button: label "Download JPG" downloads the current format. Arrow (separate, labelled "Choose download format") opens a menu: JPG, WebP, PNG (>= 44px items). Choosing an item updates the label and saves the choice; it does NOT download by itself (second tap downloads). Default JPG.
- Alternative if the user wants formats always visible: a 3-segment control above the action bar (costs one 48px row; budget still fits at 360x640).

## States
Empty (no image): preview shows "Choose an image to start" + the Upload button works; Download disabled with a visible reason ("Upload an image first"). Loading: show progress after about 400 ms. Error (unsupported file): inline message under the Upload button, focus stays put, previous image kept. Success: caption updates, announced politely.

## Acceptance
1. At 360x640 the page does not scroll and Download is visible.
2. A tall portrait photo fits inside the preview (object-fit: contain).
3. Format menu opens upward, is not clipped, closes after selection, label updates.
4. At 200% text the main region scrolls inside; Download stays reachable.
5. Keyboard-only: upload, change format, download.
