# Ticket 02: Refund request is not accepted

**Type:** reproduced in Postman against Postman Echo

## Report

A merchant sends this refund request and it isn't processed:

```
curl -X POST 'https://postman-echo.com/post' -H 'Authorization: Bearer test-token-5' -H 'Content-Type: application/json' -d '{"transaction_id": 4800, "amount": 15, "reason": wrong_amount}'
```

## Diagnosis

1. Imported the cURL and sent it unchanged.
2. The status was `200`, but the response had `"json": null`: the server received the text but couldn't read it as JSON.
3. Checked the body: `wrong_amount` is text and has no quotes.

Postman Echo is a test service, so it returns `200` here. A real payment API would normally return `400`.

`"json": null` can have another cause. If `content-length` is `0`, the body wasn't sent at all.

## Fix

Changed `wrong_amount` to `"wrong_amount"` and sent it again:

```json
"json": {
  "transaction_id": 4800,
  "amount": 15,
  "reason": "wrong_amount"
}
```

I kept the merchant's transaction ID (4800) instead of my own Postman variable. Otherwise I would have tested a different transaction.

## Result

- **Cause:** invalid JSON in the request body.
- **Side:** merchant's request.
- **Escalation:** not needed.

## Reply

> Hello! The request body isn't valid JSON: the value of `reason` needs quotes, `"reason": "wrong_amount"`. After this change the body is read correctly. Your message also contained your access token. Please revoke it and create a new one.

**In the collection:** `Merchant refund - broken`, `Merchant refund`
