# Ticket 05: Three merchants get 503

**Type:** written scenario

## Report

Since 14:05 UTC, three merchants have been getting `503` on `POST /payments`. One of them sent a request ID: `req_81x`.

## Diagnosis

1. `503` is a `5xx`, so the problem is on the payment system's side.
2. Three merchants at the same time makes a mistake in one merchant's request unlikely.
3. Support can't fix this, so it goes to engineering.

## Escalation

```
Summary:     POST /payments returns 503 since 14:05 UTC
Scope:       3 merchants affected
Request ID:  req_81x (one merchant)
Time:        from 14:05 UTC
Endpoint:    POST /payments
Response:    503
Missing:     request IDs from the other two merchants, payload, error message
Request:     please check the server logs for req_81x and confirm
             whether other merchants are affected
```

## Reply to the merchants

> Hello! The problem is on our side, and your request doesn't need changes. Our engineers are looking into it. Before you retry a payment, please check its status, and use the same `Idempotency-Key` so the customer isn't charged twice.
