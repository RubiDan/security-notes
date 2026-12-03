# os-command-injection-simple

- **Source:** [PortSwigger](https://portswigger.net/web-security/os-command-injection/lab-simple)
- **Level:** Apprentice
- **Vulnerability class:** OS command injection
- **Date:** 2026-12-02

## Goal
This lab contains an OS command injection vulnerability in the product stock checker. The application executes a shell command containing user-supplied product and store IDs, and returns the raw output from the command in its response. To solve the lab, execute the `whoami` command to determine the name of the current user.

## What I tried
I opened a product page and found a "Check stock" button at the bottom of the page. I opened Burp, intercepted the request sent when I clicked it, and forwarded it to Repeater.
The request had two parameters, `productId` and `storeId`. I changed `productId` to:

```
& whoami &
```

The `&` characters separate shell commands, so `whoami` runs alongside the original stock command, and its output comes back in the response. I forwarded the request and the response showed the current user, which solved the lab.

## Solution
```
productId=%26whoami%26&storeId=2
```

(`%26` is the URL-encoded `&`.)

## Root cause
The server builds a shell command using the `productId` and `storeId` values and runs it without checking them.
Because shell characters like `&` aren't blocked, the input can add extra commands to the one the server meant to run.

## Fix
- Don't build shell commands from user input. Use the language's built-in APIs to get the stock instead of calling the shell.
- If a command call is unavoidable, validate the input strictly (for example, allow digits only for an ID) and never pass it straight to a shell.

## What I learned
What OS command injection is, and how shell separators like `&` let you run your own command (`whoami`) through a parameter that the server passes to the shell.