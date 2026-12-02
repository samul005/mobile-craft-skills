# Screen spec template (copy per screen)

```markdown
## Screen spec: [Screen name]

### 1. Purpose
- User: [who]  - Goal: [one sentence]  - Primary action: [one]
- Why this layout: [reason, e.g. "one column because users hold the phone in one hand"]

### 2. Route and navigation
- Route: /path   (own URL so Back, refresh, share work)
- Entry from: [screens]   Exit to: [screens]
- Back button does: [exact behavior]   Unsaved changes: [warn / autosave]

### 3. Layout (mobile first)
Mobile 360-390px (base):
[ASCII wireframe, top to bottom]
+------------------+
| Header           |
| Title            |
| Content          |
| [Primary action] |
+------------------+
Tablet >= 768px: [what changes]
Desktop >= 1280px: [what changes]
- DOM order = reading order = tab order: [list regions in order]
- Sticky/fixed elements: [which, plus safe-area padding]
- Scroll: [page scroll / inner scroll regions]

### 4. Components used
| Component | Variant | Existing/New | Notes |
|---|---|---|---|

### 5. Tokens used
| Token | Where | Why |
|---|---|---|
| space-4 | card padding | |
| tap-primary | main button height | 48px target |

### 6. Content
| Element | Copy | Max length | Overflow rule |
|---|---|---|---|
| Title | "..." | 40 chars | wrap, 2 lines max then ellipsis |
Rules: sentence case, buttons say what they do, no filler words, real copy not lorem ipsum.

### 7. Data
| Field | Source | Required | Format | If missing |
|---|---|---|---|---|
Fetch on: [load / action]. Cache/refresh: [rule]. Pagination: [none / infinite / button].

### 8. State matrix
(see state-matrix.md; one table per data-driven element)

### 9. Interactions
| Trigger | Response | Timing | Fallback for no-touch/no-gesture |
|---|---|---|---|
| Tap "Save changes" | disable + spinner after 400ms, then success toast | <=100ms to react | keyboard Enter |

### 10. Forms (if any)
| Field | Label | type | autocomplete | inputmode | enterkeyhint | Validation | Error copy |
|---|---|---|---|---|---|---|---|
Submit button text: [verb phrase].  Keyboard must not hide submit: [how].

### 11. Accessibility
- Landmarks and heading outline: [h1 > h2 ...]
- Focus order and initial focus: [where]
- Labels / aria: [list]
- Announcements (live regions) for async results: [list]
- Touch targets: all >= 44px (primary 48)
- Zoom: works at 200% and with larger system text

### 12. Performance
- LCP element: [which]   Reserved space for late content: [width/height or aspect-ratio]
- Images: [format, sizes, lazy except LCP]   Targets: LCP <= 2.5s, INP <= 200ms, CLS <= 0.1

### 13. Edge cases
- Empty / 1 item / 100+ items / very long text / long translated text / missing image / offline / slow / permission denied / session expired

### 14. Acceptance criteria (testable)
1. At 390px there is no horizontal scroll.
2. [Action] results in [outcome] within [time].
3. Every state in section 8 can be reached and looks as specified.
```
