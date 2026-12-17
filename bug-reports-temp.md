# Sample Bug Reports

Portfolio project by Simant Dhakal (December 2026). Sample defect reports written in the format I use for POS and eCommerce checkout testing. These are sample reports for portfolio purposes.

## BUG-01: Checkout total does not update after applying a discount code
- **Severity:** High
- **Priority:** High
- **Environment:** Flutter POS / eCommerce app, Android test device, staging build, cashier test account
- **Steps to reproduce:**
  1. Add two items to the cart and note the total.
  2. Enter a valid 10% discount code and tap Apply.
  3. Observe the discount line and the checkout total.
- **Expected result:** A discount line appears and the checkout total is reduced by 10% before payment.
- **Actual result:** A success message for the code appears, but the checkout total stays at the original amount. The discount is only reflected after leaving and reopening the cart.
- **Impact:** Customers can be charged the wrong amount, and cashiers cannot trust the total shown at checkout.

## BUG-02: Payment succeeds but order status stays Pending
- **Severity:** Critical
- **Priority:** High
- **Environment:** Flutter POS app, Android test device, staging build with test payment gateway
- **Steps to reproduce:**
  1. Add an item to the cart and proceed to checkout.
  2. Pay with a valid test card and wait for the payment success confirmation.
  3. Open the order list and check the status of the new order.
- **Expected result:** Order status changes to Paid / Completed immediately after successful payment.
- **Actual result:** Payment is confirmed by the gateway, but the order status remains Pending. Staff cannot tell whether the order was paid.
- **Impact:** Risk of duplicate payment requests, delayed fulfilment, and manual reconciliation work for support.

## BUG-03: Refund can be issued twice for the same order
- **Severity:** Critical
- **Priority:** High
- **Environment:** Flutter POS app, Android test device, staging build, manager test account
- **Steps to reproduce:**
  1. Open a completed, paid order.
  2. Issue a full refund and confirm it succeeds.
  3. Open the same order again and choose Refund a second time.
- **Expected result:** The Refund option is disabled or blocked after the first full refund, with a message that the order was already refunded.
- **Actual result:** A second full refund can be submitted for the same order.
- **Impact:** Direct financial loss and incorrect sales / refund reporting.
