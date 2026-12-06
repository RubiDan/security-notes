# High-level logic vulnerability

- **Source:** [PortSwigger](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-high-level)
- **Level:** Apprentice
- **Vulnerability class:** Business logic
- **Date:** 2026-12-06

## Goal
The shop's purchasing workflow doesn't properly validate user input.
The goal is to buy a "Lightweight l33t leather jacket" ($1337) for less
than its real price. I had a user account (`wiener:peter`) with $100 of
store credit.

## What I tried
1. I tried the same approach as in the previous lab (changing the price in
   the add-to-cart request), but this time the `POST /cart` request had no
   `price` parameter. It only sent `productId`, `quantity` and `redir`.
2. The UI only allows positive quantities, so I used Burp to send the
   add-to-cart request for the jacket with `quantity=-1`. The server accepted
   it, and the cart total became -$1337.
3. When I tried to check out, the site rejected the order, because the total
   can't be negative.
4. Since the server accepts negative quantities, I tried combining items:
   one jacket at full price, plus a negative quantity of a cheaper product.
   The negative line lowers the total.
5. I adjusted the negative quantity until the total was a small positive
   amount below my $100 store credit, then placed the order. The lab was solved.

![The order](images/high-level-logic-02.jpg)

## Solution
1. Add one "Lightweight l33t leather jacket" to the cart normally.
2. Intercept the `POST /cart` request for another, cheaper product and set
   `quantity` to a negative number.
3. Choose the negative quantity so that the cart total ends up between $0 and
   $100 (the available store credit).
4. Check out.

## Root cause
Only the client side limits the quantity to positive values. The server
accepts any integer in `quantity`, including negative numbers, and adds
negative line totals to the cart. The checkout only checks that the overall
total isn't negative and fits the store credit. It doesn't check that each
item in the cart makes sense, so a negative item can cancel out most of the
price of a real one.

## Fix
- Validate `quantity` on the server: reject anything that isn't a positive
  integer, and set a reasonable upper limit.
- At checkout, validate each line item again, not just the final total
  (no negative quantities or negative line prices).
- Never rely on client-side validation (HTML input limits, JavaScript) for
  security. It only improves the user experience.

## What I learned
- Validating the final total isn't enough. If the individual values that
  make it up aren't validated, they can be combined to reach any total.
- When one attack is blocked (no `price` parameter), look for other inputs
  that affect the same result. Here `quantity` affected the price indirectly.
- Test inputs with values the developers probably didn't expect: negative
  numbers, zero, very large numbers.