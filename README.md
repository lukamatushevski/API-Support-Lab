# API Support Lab

Hands-on REST API and Postman practice for an **Application / Technical Support Engineer** role, built around payment scenarios: failed requests, refunds, duplicate charges and webhooks that never arrive.

The focus is what support does with an API every day: reproduce the merchant's request, read the response, decide whose side the problem is on, then fix it or escalate it with the right details.

Everything runs against public test APIs. Merchants, transactions and tokens are made up.

## What's in this repo

| Path | Contents |
|---|---|
| [`postman/`](postman/) | Postman collection (14 requests with tests) and environment |
| [`tickets/`](tickets/) | Five support tickets: symptom, diagnosis, fix, reply |
| [`docs/`](docs/) | Short notes on HTTP, JSON, REST concepts, Postman and troubleshooting |
| [`escalation-template.md`](escalation-template.md) | What to collect before escalating to engineering |
| [`interview-questions.md`](interview-questions.md) | Common API questions with short answers |

## Tickets

| # | Symptom | Root cause | Type |
|---|---|---|---|
| [01](tickets/ticket-01-401-missing-credentials.md) | "Your API is broken!" | No `Authorization` header, `401` | Reproduced in Postman |
| [02](tickets/ticket-02-invalid-json-body.md) | Refund request is not accepted | Text value without quotes, invalid JSON | Reproduced in Postman |
| [03](tickets/ticket-03-filter-ignored.md) | "Pagination doesn't work, but I get `200`" | Wrong parameter names, silently ignored | Reproduced in Postman |
| [04](tickets/ticket-04-webhook-404.md) | Customer paid, order still unpaid | Webhook URL doesn't exist on the shop's server | Written scenario |
| [05](tickets/ticket-05-503-escalation.md) | Three merchants get `503` | Server side, needs escalation | Written scenario |

## Run the collection

1. In Postman, click **Import** and select both files from [`postman/`](postman/).
2. Choose the **API Support Lab** environment in the top right corner.
3. Open a request and click **Send**, or run the whole collection.

Some requests fail on purpose (`401`, `404`, `503`). Their tests expect that status, so a pass means the error was reproduced.

| Folder | What it shows |
|---|---|
| 1. Reading data | Path vs query parameters, filtering, pagination |
| 2. Errors and silent failures | `404` vs an empty list, ignored parameters, `503` |
| 3. Authentication | Missing credentials vs Basic Auth, missing Bearer token |
| 4. Payments and refunds | JSON body, Bearer token, `Idempotency-Key`, environment variable |

## Key takeaways

- **The status code gives the first direction.** `4xx`: start with the request. `5xx`: start with the server.
- **`200` doesn't prove it worked.** An API can ignore a wrong parameter, or an echo service can return `200` for a body it couldn't parse. Read the response too.
- **A timeout is not a failure.** The result is unknown. Check the transaction status before retrying, and retry with the same `Idempotency-Key`.
- **Name the side.** "Server side" is unclear when a webhook is involved, because the merchant has a server too.
- **Never share a full token.** If one appears in a ticket or screenshot, it has to be revoked and replaced.

## Tools

Postman (collections, environments, tests, Console, cURL import) · Browser DevTools · cURL · JSON · webhook.site · JSONPlaceholder · Postman Echo · httpbin
