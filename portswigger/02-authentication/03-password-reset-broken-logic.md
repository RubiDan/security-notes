# password-reset-broken-logic

- **Source:** [PortSwigger](https://portswigger.net/web-security/authentication/other-mechanisms/lab-password-reset-broken-logic)
- **Level:** Apprentice
- **Vulnerability class:** Authentication
- **Date:** 2026-12-01

## Goal
This lab's password reset functionality is vulnerable. To solve the lab, reset Carlos's password, then log in and access his "My account" page.
Your credentials: `wiener:peter`
Victim's username: `carlos`

## What I tried
First I used "Forgot password?" for my own account, `wiener`, and opened the reset link from the email client.

I entered `123456` as the new password and intercepted the submit request in Burp. The request contained the reset token, the username `wiener`, and the new password. I changed the username to `carlos` and forwarded it.

The server accepted the request, so Carlos's password was changed to `123456`. I then logged in as `carlos` with that password and reached his account page.

## Solution
Start a password reset for `wiener`, open the reset link, and when submitting the new password, intercept the request in Burp and change `username=wiener` to `username=carlos`. Carlos's password is now set to the value you chose.

## Root cause
The server doesn't check that the reset token belongs to the user named in the request. It trusts the `username` field, so a valid token issued for `wiener` can be used to reset `carlos`'s password.

## Fix
Tie the reset token to the user who requested it, and reset the password only for that user — ignore any username sent in the request, and reject the token if it doesn't match.

## What I learned
- How to intercept and edit a request in Burp before it reaches the server.
- That a password reset is only safe if the token is bound to a specific user. If the server trusts a username field instead, an attacker can reset someone else's password with their own valid token.