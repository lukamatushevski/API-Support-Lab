# Ticket 01: "Your API is broken!"

**Type:** reproduced in Postman against Postman Echo

## Report

> Your API is broken!
>
> `curl -X GET 'https://postman-echo.com/basic-auth'`

## Diagnosis

1. Imported the cURL into Postman and sent it unchanged: `401`.
2. `4xx`, so I checked the request first. `401` means authentication.
3. The cURL has no `-H 'Authorization: ...'` and no username or password.

Response `Date` header: `Sat, 26 Dec 2026 13:40:46 GMT`.

## Fix

Added Basic Auth with the correct username and password and sent it again: `200`.

## Result

- **Cause:** credentials missing from the merchant's request.
- **Side:** merchant's request.
- **Escalation:** not needed. The API works once the request is corrected.

## Reply

> Hello! The API is working. Your request returned `401` because it doesn't include a username and password. Please add Basic Auth to the request and try again. Please don't send us the password itself.

**In the collection:** `Login check - no credentials`, `Login check`
