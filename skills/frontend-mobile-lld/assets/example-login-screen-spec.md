# Worked example: Sign-in screen spec (shortened)

Example for learning the format. Colors/copy are illustrative placeholders.

## Screen spec: Sign in

### 1. Purpose
- User: returning customer on a phone. Goal: get into their account fast. Primary action: Sign in.
- Why one column: one-handed use; fewer decisions.

### 2. Route and navigation
- Route: /sign-in. Entry: any protected page, header link. Exit: /account (success), /reset-password, /sign-up.
- Back: returns to previous page (sign-in is not a modal).

### 3. Layout
Mobile 360-390px:
+--------------------+
| Brand (link home)  |
| h1 Sign in         |
| Email              |
| Password  [Show]   |
| Forgot password?   |
| [ Sign in ]        |
| Create an account  |
+--------------------+
>= 768px: same single column, max width 28rem, centered. No extra decoration needed.
- DOM/tab order: brand, email, password, show-password, forgot link, Sign in, create-account link.

### 4. Components
| Component | Variant | Existing/New |
|---|---|---|
| Field (label+input+hint+error) | text/email/password | existing |
| Button | primary, 48px | existing |
| Link | inline | existing |

### 5. Tokens
space-4 between fields; tap-primary for input and button height; color-accent for the button; radius-control.

### 6. Content
- Title: "Sign in". Button: "Sign in". Links: "Forgot password?", "Create an account".
- Error copy: "Enter a valid email like name@example.com", "That email and password don't match. Check them or reset your password."

### 8. State matrix (Sign in button)
| State | Spec |
|---|---|
| Default | enabled, even when fields are empty |
| Pressed | darker background immediately |
| Loading | after 400 ms show spinner, label stays "Sign in", repeat taps ignored, shown at least 500 ms |
| Error (wrong credentials) | inline message above button, `role="alert"`, email and password kept, focus to password |
| Error (network) | "Can't reach the server. Check your connection and try again." + Retry |
| Success | navigate to /account |
| Offline | same as network error |

### 10. Forms
| Field | Label | type | autocomplete | inputmode | enterkeyhint | Validation |
|---|---|---|---|---|---|---|
| Email | Email | email | username | - | next | format on blur and submit |
| Password | Password | password | current-password | - | go | required on submit; show/hide toggle; paste allowed |
Submit text: "Sign in". Keyboard must not hide the button: verify on a small phone; scroll button into view on focus.

### 11. Accessibility
- One h1. Labels visible. Show-password toggle is a button with `aria-pressed` and an accessible name.
- Errors linked with `aria-describedby`; first error receives focus on submit.

### 12. Performance
- LCP element: the h1 (no hero image). CLS: error message area reserves no space but appears below fields without moving the button off-screen; test.

### 14. Acceptance criteria
1. No horizontal scroll at 360px.
2. Email field opens the email keyboard; password manager can autofill.
3. Wrong password shows the specified message, keeps input, focuses password.
4. Keyboard-only: complete sign-in with Tab and Enter.
5. All targets >= 44px.
