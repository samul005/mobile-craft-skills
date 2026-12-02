# Mobile form rules

Sources: Google web.dev sign-in form best practices and Chrome modern web guidance (forms).

## Structure
- Use a real `<form>`, `<label for>`, and `<button>`. Not div-based fake forms or fake buttons.
- Visible `<label>` for every field. Placeholder is only a format hint, never the label (people forget what the field was after typing).
- Put labels above inputs. It keeps one layout across mobile and desktop and gives full-width inputs.
- Do not ask for the same thing twice (no double email/password entry). Use a show-password toggle instead.
- Prefer one "Full name" field (`autocomplete="name"`) over split first/last unless the business needs it.
- Give inputs a stable `name`/`id` so autofill and password managers work.

## Right keyboard and autofill
| Data | Markup |
|---|---|
| Email | `type="email"` `autocomplete="email"` (on sign-in use `autocomplete="username"`) |
| Phone | `type="tel"` `autocomplete="tel"` |
| PIN / numeric code | `inputmode="numeric"` `autocomplete="one-time-code"` for OTP |
| Current password | `type="password"` `autocomplete="current-password"` |
| New password | `autocomplete="new-password"` |
| URL | `type="url"` |
| Search | `type="search"` `enterkeyhint="search"` |
Set `enterkeyhint` so the Enter key label matches the action (next, done, go, search).
Every input, select and textarea should have an appropriate `autocomplete` value.
Allow pasting into password fields.

## Sizes
- Input font size >= 16px (iOS zoom). Input height 48px, spacing between fields >= 12px.
- Touch targets for checkboxes/radios: give the whole label row a >= 44px hit area.

## Validation
- Validate in real time AND before submit; use native types where possible.
- Show errors after the field loses focus (blur) or on submit, not while the user is still typing the first time.
- Clear an error as soon as the input becomes valid.
- Never disable the submit button just because fields are empty. Users tap it repeatedly and think it is broken. If you must disable it, explain what is missing.
- After submit starts: disable the button or ignore repeat taps, show loading per state-matrix timing.

## Buttons
- The label says what it does: "Create account", "Sign in", "Save changes". Not "Submit", "Continue" or "OK".

## Mobile keyboard
- Test that the on-screen keyboard does not cover the submit button or the focused field. Scroll the focused field into view; consider a sticky submit area that respects the keyboard.
- Note: `dvh`/`svh` units do not react to the virtual keyboard.

## Multi-step forms
- Each step has a heading and a clear button label for what comes next; show step count only if the steps are real.
- Keep entered data when going Back.
