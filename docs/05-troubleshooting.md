# API troubleshooting

## First decision

| Response | Start with |
|---|---|
| `4xx` | The request: URL, headers, body |
| `5xx` | The server: scope, time, logs, escalation |
| No response | DNS, connection, timeout |

This is a starting point, not a verdict. A `401` can also happen because the provider revoked the key.

## 401, 403 or 404

- `401`: the server doesn't know who you are. Check the key or token.
- `403`: it knows you, but you don't have permission. If `GET /payments` works and `POST /refunds` returns `403` with the same key, a new key won't help. Check the permissions.
- `404`: the address or record doesn't exist. `/paymets` is a `404`, not a `422`: the body was never checked.

## Timeout

1. Don't tell the merchant that the payment failed. The result is unknown.
2. Check the transaction status.
3. If a retry is needed, use the same `Idempotency-Key`.

## Webhook didn't arrive

1. Was the payment successful, and was the webhook sent? Check the delivery log.
2. Was it sent to the right URL?
3. What did the merchant's server answer?

## Reproduce, fix, confirm

1. Import the merchant's cURL.
2. Send it unchanged and get the same error.
3. Change one thing.
4. Send again and confirm.
5. Reply to the merchant, or [escalate](../escalation-template.md).
