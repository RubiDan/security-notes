# 2fa-simple-bypass

- **Source:** [PortSwigger](https://portswigger.net/web-security/authentication/multi-factor/lab-2fa-simple-bypass)
- **Level:** Apprentice
- **Vulnerability class:** Authentication
- **Date:** 2026-11-29

## Goal
This lab's two-factor authentication can be bypassed. You have already obtained a valid username and password, but do not have access to the user's 2FA verification code. To solve the lab, access Carlos's account page.

Your credentials: `wiener:peter`
Victim's credentials: `carlos:montoya`

## What I tried
First I logged in with my own account (`wiener:peter`) to understand the flow. After the password step the app asked for a 4-digit 2FA code, which I read from the email client. Once logged in, the URL was `/my-account?id=wiener`.

Then I logged in with the victim's credentials (`carlos:montoya`). After the password step the app sent me to the 2FA page at `/login2`, asking for a 4-digit code I don't have.

![2FA code prompt at /login2](images/Email-client-02.jpg)

Instead of entering a code, I changed the URL directly to:

```
/my-account?id=carlos
```

This loaded Carlos's account page without completing the 2FA step, and the lab was solved.

## Solution
Log in as `carlos:montoya`, and when the app asks for the 2FA code at `/login2`, browse directly to `/my-account?id=carlos` to skip it.

## Root cause
The 2FA step is not enforced on the server. After the password is verified, the session is already allowed to reach account pages, so the second factor can be skipped by navigating straight to `/my-account`.

## Fix
Keep the session in a "pending 2FA" state after the password step, and refuse access to any authenticated page until the 2FA code has been verified server-side.

## What I learned
That 2FA only protects anything if every protected page checks it was completed. If the second step is just another page in the flow and isn't enforced server-side, you can bypass it by going straight to the post-login URL.