# Lab Assignment: Registration Page

## AI Accessibility Audit Reflection

### Issues Flagged:
1. Missing "Skip to Main Content" link (WCAG 2.4.1).
2. Missing `autocomplete` attributes on form inputs (WCAG 1.3.5).
3. Missing clear instructions/requirements for password field (WCAG 3.3.2).

### Changes Made:
1. Added `<a href="#main-content">Skip to main content</a>` at the top of `<body>` and assigned `id="main-content"` to `<main>`.
2. Added `autocomplete` attributes (`name`, `email`, `username`, `new-password`) to inputs.
3. Added helper text (`<small>`) specifying the password length requirement.