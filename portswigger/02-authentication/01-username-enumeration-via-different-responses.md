# username-enumeration-via-different-responses

- **Source:** [PortSwigger](https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)
- **Level:** Apprentice
- **Vulnerability class:** Authentication
- **Date:** 2026-11-29

## Goal
Enumerate a valid username, brute-force this user's password, then access their account page, using Burp Intruder.

## What I tried
I sent the login request to Burp Intruder and used a Sniper attack.

First I enumerated the username: I set the payload position on the `username` field and ran the usernames list. I sorted the results by response length, and one response stood out as longer than the rest — the username `accounting`. A different response for a valid username is what makes enumeration possible.

Then I brute-forced the password: I set `username=accounting`, moved the payload position to the `password` field, and ran the passwords list. Again I sorted by response length, and the odd one out was the correct password, `michelle`.

## Solution
Username `accounting`, password `michelle`. I logged in and reached the account page.
![Lab solved](images/username-enumeration-02.jpg)


## Root cause
Two issues:
- The application returns a different response for a valid username than for an invalid one, which lets an attacker tell which usernames exist.
- There is no limit on failed login attempts, so the password can be brute-forced.

## Fix
- Return an identical response for valid and invalid usernames (same text, same status code).
- Lock the account or rate-limit after a number of failed attempts.

## What I learned
How to use Burp Intruder to enumerate a valid username by spotting a difference in the responses, and then brute-force that user's password from a wordlist.