# Excessive trust in client-side controls

**Source:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/logic-flaws/examples/lab-logic-flaws-excessive-trust-in-client-side-controls)
**Level:** Apprentice
**Vulnerability class:** Business logic
**Date:** 2026-12-05

## Goal
The shop's purchasing workflow doesn't properly validate user input.
The goal is to buy a "Lightweight l33t leather jacket" ($1337) for less
than its real price. I had a user account (`wiener:peter`) with $100 of
store credit.

## What I tried
1. I logged in, opened the jacket's product page and used Burp Suite to
   look for a price parameter in the product page traffic. I didn't find one.
2. Then I looked at what the browser sends when an item is added to the cart.
   I turned on Burp Proxy intercept and clicked **Add to cart**.
3. The intercepted `POST /cart` request had the price in its body, next to
   `productId` and `quantity`. The value was in cents (`price=133700`).
4. I changed `price` to `100` ($1.00) and forwarded the request.
5. The jacket appeared in the cart at $1.00. That was within my store credit,
   so I placed the order and the lab was solved.

## Solution
Intercept the `POST /cart` request sent by "Add to cart", change the `price`
parameter to a value below the available store credit, forward the request,
and complete the checkout.

## Root cause
The server trusts the price that the client sends in the add-to-cart request.
It doesn't check that value against the product's real price on the server,
not when the item is added and not at checkout. Anyone with an intercepting
proxy can change the request, so a value the server never checks can be
set to anything.

## Fix
- Don't accept the price from the client at all. The client should send only
  `productId` and `quantity`.
- Look up the price on the server from the product catalog (database) using
  `productId`.
- Work out the order total again on the server at checkout, and validate
  `quantity` too (positive whole number, sensible upper limit).

## What I learned
- Anything the client sends can be changed, including hidden fields and
  values the UI doesn't let you edit. Client-side controls are only a
  convenience; they are not security.
- With logic flaws it isn't enough to look at one request. Follow the whole
  workflow (view product → add to cart → checkout) and check what data
  each step sends.
- Watch out for units: here the price was in cents, not dollars.
- Burp Proxy intercept is the basic tool for testing whether the server
  validates what the client sends.