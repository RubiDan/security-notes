# Inconsistent security controls

- **Source:** [PortSwigger](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-inconsistent-security-controls)
- **Level:** Apprentice
- **Vulnerability class:** Business logic
- **Date:** 2026-12-07

## Goal
Because of a logic flaw, any user can reach admin functionality that should
only be available to employees of the company (DontWannaCry). The goal is to
access the admin panel and delete the user `carlos`.

## What I tried
1. First I needed to find the admin panel. In Burp Suite Pro, content
   discovery (Target → Site map → Engagement tools → Discover content) could
   find hidden paths, but I use the Community edition, which doesn't have it.
   So I guessed common paths by hand.
2. `/administration` returned "Not found", but `/admin` existed and returned:
   "Admin interface only available if logged in as a DontWannaCry user".
3. Registering a new account requires confirming the email address. I don't
   have a `@dontwannacry.com` address, so I registered with the address from
   the lab's email client (`...@exploit-<id>.exploit-server.net`).
4. The confirmation email arrived in the email client. I clicked the link and
   got "Account registration successful!".
5. I logged in with the new account. On the "My account" page I could change
   my email address, so I changed it to `attacker@dontwannacry.com`.
   The change was applied immediately, without any confirmation email.
6. I opened `/admin` again. This time I had access to the admin panel, and I
   deleted `carlos`, which solved the lab.

![Admin panel](images/admin-panel-03.jpg)

## Solution
1. Register an account using the email client's address and confirm it
   through the link in the email.
2. Log in, and on "My account" change the email to any address ending in
   `@dontwannacry.com`.
3. Go to `/admin` and delete the user `carlos`.

## Root cause
The application decides who gets admin access only by the domain of the
user's email address (`@dontwannacry.com`). The controls on that email address
are inconsistent: when you register, the server makes you prove that you own
the address, but when you change it later, it accepts any new address without
checking it. So an attacker can register with an address they own, then switch
to a company address they don't own and get the access that comes with it.

## Fix
- Apply the same check every time the email address is set: when a user
  changes their email, send a confirmation link to the new address and only
  apply the change after it is confirmed.
- Don't give admin rights based on the email domain. Use roles stored on the
  server (for example, an `is_admin` flag or a role table), assigned
  explicitly, and check that role on every admin request.
- Not every company employee should be an admin. Give admin access only to
  the people who actually need it (least privilege).

## What I learned
- A security check is only as strong as its weakest path. Here, registration
  verified the email address but the "change email" feature didn't, so the
  verification could be bypassed.
- Access decisions based on user-controlled data (like an email address) are
  dangerous, even when the data looks verified.
- How to look for hidden admin pages by guessing common paths (`/admin`)
  when automated content discovery isn't available.