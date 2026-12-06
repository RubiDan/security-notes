# security notes

My notes and write-ups while learning offensive security. Right now this is mostly PortSwigger Web Security Academy lab solutions plus some reverse engineering, and I'll add more topics as I go.

## PortSwigger labs

### SQL injection
- [Retrieve hidden data](portswigger/01-sql-injection/01-sqli-retrieve-hidden-data.md) — Apprentice
- [Login bypass](portswigger/01-sql-injection/02-login-bypass.md) — Apprentice
- [Determine number of columns](portswigger/01-sql-injection/03-determine-number-of-columns.md) — Practitioner
- [Find a column containing text](portswigger/01-sql-injection/04-find-column-containing-text.md) — Practitioner
- [Retrieve data from other tables](portswigger/01-sql-injection/05-retrieve-data-from-other-tables.md) — Practitioner

### Authentication
- [Username enumeration via different responses](portswigger/02-authentication/01-username-enumeration-via-different-responses.md) — Apprentice
- [2FA simple bypass](portswigger/02-authentication/02-2fa-simple-bypass.md) — Apprentice
- [Password reset broken logic](portswigger/02-authentication/03-password-reset-broken-logic.md) — Apprentice

### Path traversal
- [File path traversal, simple case](portswigger/03-path-traversal/01-simple-case.md) — Apprentice

### OS command injection
- [OS command injection, simple case](portswigger/04-os-command-injection/01-simple-case.md) — Apprentice

### Business logic
- [Excessive trust in client-side controls](portswigger/05-business-logic/01-excessive-trust-in-client-side-controls.md) — Apprentice
- [High-level logic vulnerability](portswigger/05-business-logic/02-high-level-logic-vulnerability.md) — Apprentice

## Reverse engineering

### Crackmes
- [MyFirst.exe – patching a password check in x64dbg](reverse-engineering/01-crackmes/01-myfirst-patch-jump.md) — x64dbg, jump patching

## Note
These write-ups are based on deliberately vulnerable practice labs and course exercises, for educational purposes only.