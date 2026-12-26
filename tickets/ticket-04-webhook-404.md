# Ticket 04: Customer paid, order is still unpaid

**Type:** written scenario

## Report

> The customer paid 50 GEL and the money was taken, but the order on my site is still unpaid. What is going on?

## Log

```
transaction 4521: success
webhook → POST https://shop.example/webhook → 404
```

## Diagnosis

1. The transaction is `success`, so the payment itself is fine.
2. The webhook was sent, so the payment system did its part.
3. The shop's server answered `404`. The host works, because it answered. The path `/webhook` doesn't exist there.

If the answer were `500`, the address would exist and the shop's developer would need to check the shop's error log instead.

## Result

- **Cause:** the webhook URL is wrong, or it was changed or removed on the shop's side.
- **Side:** merchant's server.
- **Escalation:** not needed. The merchant's developer needs to correct the URL.

## Reply

> Hello! The payment was successful and the money is safe. We sent your site an automatic notification about it, but the address we have for you doesn't exist on your site, so the order wasn't updated. Please ask your developer to check whether `https://shop.example/webhook` is the correct address.

The order of the reply: the money first, then what went wrong, then what to do.
