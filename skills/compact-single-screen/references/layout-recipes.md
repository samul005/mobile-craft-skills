# Layout recipes (CSS)

Use tokens from `human-mobile-ui/references/tokens.css` if available (`--space-*`, `--tap`, `--tap-primary`, `--radius-*`). Otherwise define the same names.

Required in `<head>`: `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">` (never block zoom).

## 1. App shell: header / flexible main / action bar
```html
<div class="app">
  <header class="app__header"><h1>Compress image</h1></header>
  <main class="app__main">
    <button class="btn btn--ghost" type="button">Upload image</button>
    <figure class="preview">
      <img alt="Compressed preview" src="...">
      <figcaption>Compressed 80% - 57 KB</figcaption>
    </figure>
  </main>
  <footer class="app__actions">
    <!-- primary action, always visible -->
  </footer>
</div>
```
```css
html, body { margin: 0; }              /* never overflow:hidden here */
.app {
  display: grid;
  grid-template-rows: auto minmax(0, 1fr) auto;   /* header, flexible main, action bar */
  height: 100vh;                       /* fallback */
  height: 100svh;                      /* toolbars-shown height: safe for fit-on-screen */
}
.app__header { padding: var(--space-3) var(--gutter); min-height: 48px; display: flex; align-items: center; }
.app__main {
  min-height: 0;                       /* lets the flexible child shrink */
  display: grid; align-content: start; gap: var(--space-3);
  grid-template-rows: auto minmax(0, 1fr);   /* control row, then flexible preview */
  padding: 0 var(--gutter);
  overflow: auto;                      /* internal scroll ONLY if content truly cannot fit (zoom, large text) */
  overscroll-behavior: contain;
}
.app__actions {
  padding: var(--space-3) var(--gutter) calc(var(--space-3) + env(safe-area-inset-bottom, 0px));
  border-top: 1px solid var(--color-line);
}
```
Why `svh`: it is the height with browser toolbars shown, so the layout never hides under them. `dvh` follows the toolbars and can make the layout jump; use it only if you accept that.

## 2. Flexible preview (image, chart, result)
The preview takes leftover height and fits inside it, never fixed pixel heights.
```css
.preview { position: relative; min-height: 120px; margin: 0; border: 1px solid var(--color-line);
           border-radius: var(--radius-surface); overflow: hidden; background: var(--color-surface); }
.preview img { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: contain; }
.preview figcaption {                  /* meta lives INSIDE the card: saves a row */
  position: absolute; inset: auto 0 0 0; padding: var(--space-2) var(--space-3);
  font-size: 0.8125rem; background: color-mix(in srgb, var(--color-bg) 85%, transparent);
}
```
Empty state of the preview: show a short hint and the upload action, same size, no layout jump.
Set `min-height` so the preview never collapses to nothing; if it would, the budget is wrong (reclaim space).

## 3. Two small controls on one row
```css
.row2 { display: grid; grid-template-columns: 1fr 1fr; gap: var(--space-3); }
```
Only when both labels fit at 320px width without truncation; otherwise stack.

## 4. Primary action bar with a split button
```html
<div class="split">
  <button class="btn btn--primary split__main" type="button">Download JPG</button>
  <button class="btn btn--primary split__arrow" type="button"
          aria-haspopup="menu" aria-expanded="false" aria-label="Choose download format">...</button>
</div>
```
```css
.split { display: flex; }
.split__main { flex: 1; border-top-right-radius: 0; border-bottom-right-radius: 0; }
.split__arrow { min-width: var(--tap-primary); border-top-left-radius: 0; border-bottom-left-radius: 0;
                border-left: 1px solid rgb(255 255 255 / .4); }   /* visible divider */
```
The menu opens upward from the action bar (it sits at the bottom). Menu items >= 44px.

## 5. Short-height fallback (landscape, split screen, big text)
```css
@media (max-height: 480px) {
  .app { height: auto; min-height: 100svh; }   /* let the page scroll */
  .app__main { overflow: visible; }
}
@media (orientation: landscape) and (max-height: 480px) and (min-width: 600px) {
  .app__main { grid-template-columns: 1fr 1fr; grid-template-rows: none; }  /* controls | preview */
}
```

## 6. Compact header
48-56px, one line title, optional back/close at the left. No hero, no tagline, no duplicate title in the main area.

## 7. Compact sizes that stay accessible
- Controls 48px high, inputs 16px text, gaps 12px; section gaps 16-24px.
- Captions can be small (about 13px) but never carry the only copy of important info.
- Compress by removing and merging, not by shrinking.
