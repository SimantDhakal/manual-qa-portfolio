# Manual Test Cases — POS and eCommerce Checkout

Portfolio project by Simant Dhakal (December 2026). Test cases for a point-of-sale / eCommerce checkout flow.

| ID | Area | Scenario | Steps summary | Expected result | Priority |
|---|---|---|---|---|---|
| TC-01 | Login | Login success | Enter valid cashier email and password, tap Login | User is signed in and the home / POS screen loads with the correct role | High |
| TC-02 | Login | Login failure | Enter valid email with an incorrect password, tap Login | Clear error message is shown, user stays on login screen, no session is created | High |
| TC-03 | Cart | Add to cart | Search for a product and tap Add to Cart | Item appears in the cart with correct name, price and quantity 1; cart total updates | High |
| TC-04 | Cart | Quantity change | Increase quantity from 1 to 3, then decrease back to 1 | Line total and cart total recalculate correctly each time; quantity cannot go below 1 using the minus control | High |
| TC-05 | Discount | Discount code valid | Add items, enter a valid discount code, tap Apply | Discount amount is shown and the checkout total is reduced correctly | High |
| TC-06 | Discount | Discount code invalid | Enter an expired or unknown discount code, tap Apply | Error message explains the code is invalid or expired; total does not change | Medium |
| TC-07 | Payment | Payment success | Check out with a valid test card and confirm payment | Payment succeeds, order status becomes Paid / Completed, confirmation screen and order number are shown | High |
| TC-08 | Payment | Payment declined | Check out with a card that will be declined | Decline message is shown, order is not marked paid, cart contents are kept so the user can retry | High |
| TC-09 | Refund | Refund a completed order | Open a paid order, choose Refund, confirm the amount | Refund is recorded once, order status updates to Refunded, refund amount matches the original payment | High |
| TC-10 | Receipt | Receipt print | Complete a sale and tap Print Receipt | Receipt prints with store details, items, taxes, total, payment method and order number | Medium |
| TC-11 | Offline | Offline sale sync | Turn on airplane mode, complete a cash sale, then reconnect | Sale is saved locally while offline and syncs to the server after reconnecting, with no duplicate order | High |
| TC-12 | Barcode | Barcode scan | Scan a known product barcode at the POS | Correct product is added to the cart with the correct price | Medium |
| TC-13 | Session | Session timeout | Sign in, leave the app idle past the timeout period, then try an action | User is asked to sign in again and no sale can be completed on the expired session | Medium |
| TC-14 | Permissions | Role permissions | Sign in as a cashier and try to open admin-only settings such as user management | Access is blocked or the option is hidden; cashier can still complete normal sales | High |
| TC-15 | Cart | Empty cart checkout (boundary) | Open checkout with an empty cart | Checkout / Pay button is disabled or a message says the cart is empty; no order is created | Medium |

## Regression checklist (summary)
- Login, add to cart, discount, payment success and refund (TC-01, TC-03, TC-05, TC-07, TC-09) are re-run before every release.
- Boundary checks: quantity 0, empty cart, expired discount code, declined card.
- Offline behaviour is checked whenever sync or payment code changes.
