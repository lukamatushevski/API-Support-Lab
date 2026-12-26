# REST API concepts

## Endpoints and parameters

An endpoint is a method plus a path.

| Request | Meaning |
|---|---|
| `GET /refunds` | List refunds |
| `GET /refunds/88` | One refund (path parameter) |
| `GET /refunds?status=pending` | Filtered list (query parameter) |
| `POST /refunds` | Create a refund |

A missing record can look different. In JSONPlaceholder, `/users/999` returns `404`, while `/users?id=999` returns `200` with `[]`.

## Authentication

| Header | Type |
|---|---|
| `Authorization: Basic cG9z...` | Username and password in Base64 |
| `Authorization: Bearer ...` | Token |
| `X-API-Key: ...` | API key (the header name depends on the API) |

Base64 is not encryption. Anyone can decode it, so a screenshot with a `Basic` header exposes the password.

Logging in to a website and calling an API are separate. A working password does not prove that the API key is valid.

## Pagination

With 120 records, `?page=3&limit=50` returns 20 records: 101 to 120. Parameter names differ between APIs. JSONPlaceholder uses `_page` and `_limit`.

## Idempotency

A merchant sends a payment and gets a timeout. Was the customer charged? Unknown.

With an `Idempotency-Key`, the server can recognise a repeat:

- **Retry of the same operation:** same key. The server returns the first result instead of charging again.
- **New purchase:** new key, even if the amount is the same.

A key should identify the operation. `refund-4521` works. An amount such as `35.5` does not, because another refund can have the same amount.

## Webhooks

With a normal API call, the client asks. With a webhook, the server sends a `POST` by itself when something happens.

1. The customer pays.
2. The payment system marks the transaction `success`.
3. The payment system sends `POST` to the shop's webhook URL.
4. The shop's server answers `200` and marks the order as paid.

The customer's browser is not involved, so the shop finds out even if the customer closes the page.

**Exercise:** I opened a test address on webhook.site to play the shop, then sent this from another tab to play the payment system:

```json
{ "event": "payment.success", "transaction_id": 4521 }
```

The `POST` appeared on the shop's side without any action there.

| Shop's answer | Meaning |
|---|---|
| `200` | Received |
| `404` | The URL doesn't exist on the shop's server |
| `500` | The URL exists, the shop's code failed |
| Timeout | The shop's server didn't answer in time |
