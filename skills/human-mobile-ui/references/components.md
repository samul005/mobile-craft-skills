# Reusable components

Build each once, reuse everywhere. Use tokens from `tokens.css`. Variants live in the component, never in a page.

## Button
```css
.btn {
  display: inline-flex; align-items: center; justify-content: center; gap: var(--space-2);
  min-height: var(--tap); padding: 0 var(--space-5);
  border: 1px solid transparent; border-radius: var(--radius-control);
  background: var(--color-accent); color: #fff;
  font-weight: 600; text-decoration: none; cursor: pointer;
  transition: background-color var(--dur) var(--ease);
}
.btn--primary { min-height: var(--tap-primary); }
.btn--ghost { background: transparent; color: var(--color-text); border-color: var(--color-line); }
.btn[disabled] { opacity: .5; cursor: not-allowed; }
```
Label rule: say what happens ("Save changes", "Send message"). Not "Submit" or "OK".

## Icon button (small icon, big hit area)
```css
.icon-btn { display: inline-grid; place-items: center; min-width: var(--tap); min-height: var(--tap); background: none; border: 0; }
.icon-btn svg { width: 24px; height: 24px; }
```
Always add `aria-label`.

## Input with visible label
```html
<label class="field">
  <span class="field__label">Email</span>
  <input type="email" autocomplete="email" inputmode="email" required>
  <span class="field__hint">We only use this to reply.</span>
</label>
```
```css
.field { display: grid; gap: var(--space-2); }
.field input { min-height: var(--tap-primary); padding: 0 var(--space-4);
  border: 1px solid var(--color-line); border-radius: var(--radius-control); background: var(--color-surface); }
```
Use the real `type`, `autocomplete` and `inputmode` so phone keyboards fit the field. Placeholder is a format hint only, never the label.

## Navigation (mobile menu -> desktop bar)
```html
<header class="site-header">
  <a class="brand" href="/">Brand</a>
  <button class="icon-btn nav-toggle" aria-expanded="false" aria-controls="nav" aria-label="Menu">...</button>
  <nav id="nav" class="nav" hidden>...</nav>
</header>
```
```css
.site-header { position: sticky; top: 0; display: flex; align-items: center; justify-content: space-between;
  padding: var(--space-2) var(--gutter); background: var(--color-bg); border-bottom: 1px solid var(--color-line); }
.nav a { display: block; min-height: var(--tap); padding: var(--space-3) 0; }
@media (min-width: 48em) {
  .nav-toggle { display: none; }
  .nav[hidden] { display: flex; gap: var(--space-5); }   /* show bar on desktop */
}
```
JS: toggle `hidden` and `aria-expanded`; close on Escape and on link tap. Test open/close in the browser at 390px.

## Card / list row
Use cards only when items are truly separate things. For lists, prefer rows with a divider.
```css
.row { display: grid; grid-template-columns: 1fr auto; align-items: center; gap: var(--space-3);
  min-height: var(--tap-primary); padding: var(--space-3) 0; border-bottom: 1px solid var(--color-line); }
```
Make the whole row tappable (one link/button covering it), not a tiny arrow.

## Section
```css
.section { padding-block: var(--space-7); }
@media (min-width: 48em) { .section { padding-block: var(--space-8); } }
```
Vary padding and layout between sections on purpose. Do not give every section the same shape.

## Bottom action bar (mobile)
```css
.action-bar { position: fixed; inset: auto 0 0 0; display: flex; gap: var(--space-3);
  padding: var(--space-3) var(--gutter) calc(var(--space-3) + env(safe-area-inset-bottom, 0px));
  background: var(--color-surface); border-top: 1px solid var(--color-line); }
```
Add bottom padding to the page so content is not hidden behind the bar.

## Responsive grid (no breakpoints needed)
```css
.grid { display: grid; gap: var(--space-5); grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr)); }
```
