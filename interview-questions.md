# API interview questions

**What is the difference between 401 and 403?**
`401`: the server doesn't know who you are, because the credentials are missing, wrong or expired. `403`: it knows who you are, but you don't have permission. Like a club: `401` is not getting past the door without ID, `403` is being inside but not allowed into the VIP lounge.

**What is the difference between 4xx and 5xx?**
`4xx` points to the request, `5xx` points to the server. It tells me where to look first.

**404 or 422 for a typo in the URL?**
`404`. The address doesn't exist, so the body is never checked. `422` means the address and format are fine but a value isn't.

**Why use Postman if you have a browser?**
The address bar only sends `GET`. Postman can send any method with headers, authentication and a body, and it shows the full response.

**A merchant got a timeout on a payment. Should they retry?**
Not immediately. A timeout means the result is unknown. Check the transaction status first, and if a retry is needed, use the same `Idempotency-Key` so the customer isn't charged twice.

**What is a webhook?**
An automatic `POST` from one server to another when something happens. A shop uses it to learn that a payment succeeded, even if the customer closed the browser.

**A customer paid, but the order is still unpaid. What do you check?**
The transaction status, then the webhook delivery log: was it sent, to which URL, and what did the shop's server answer?

**What is the difference between a path and a query parameter?**
`/refunds/88` is one specific refund. `/refunds?status=pending` is a filtered list.

**A filter returns 200 but doesn't filter. Why?**
The parameter name may be wrong. Some APIs ignore unknown parameters without an error, so I compare the name with the documentation.

**What do you collect before escalating?**
Request ID, time with time zone, method and endpoint, payload without secrets, response with the error message, and how many merchants are affected.

**A merchant sent a screenshot with a token. What do you do?**
Ask them to revoke it and create a new one. Deleting the screenshot isn't enough, because it may already have been seen.
