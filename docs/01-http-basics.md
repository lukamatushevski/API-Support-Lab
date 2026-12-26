# HTTP basics

## What happens when a request is sent

1. **DNS** turns the host name into an IP address.
2. The client **connects** to that IP (encrypted with `https`).
3. The client sends a **request**.
4. The server processes it.
5. The server returns a **response** with a **status code**.

If there is a status code, something on the other side answered. If there isn't one, the path broke earlier or the answer never came back.

| Browser shows | Where it stopped |
|---|---|
| `DNS_PROBE_FINISHED_NXDOMAIN` | DNS: the name was not found |
| `ERR_CONNECTION_...` | The connection failed |
| `500` | The request arrived, the server failed |

## Parts of a URL

`https://api.shop.example/transactions?status=failed`

| Part | Name |
|---|---|
| `https` | Protocol |
| `api.shop.example` | Host |
| `/transactions` | Path |
| `status=failed` | Query parameter |

## Methods

| Method | Use |
|---|---|
| `GET` | Read |
| `POST` | Create |
| `PUT` | Replace the whole record |
| `PATCH` | Change some fields |
| `DELETE` | Delete |

Typing a URL in the browser always sends `GET`. That is one reason support needs Postman.

## Status codes

| Code | Meaning | First check |
|---|---|---|
| `200` / `201` / `204` | OK / created / done, no body | Empty body with `204` is normal |
| `304` | Not modified, use the cached copy | Not an error |
| `400` | Bad request | Body format, required fields |
| `401` | Not authenticated | Key or token: missing, wrong, expired? |
| `403` | Authenticated, but not allowed | Permissions |
| `404` | Address or record not found | URL spelling, ID |
| `409` | Conflict with the current state | Was it already done? |
| `422` | Format is fine, a value is not | Values, e.g. a negative amount |
| `429` | Too many requests | Slow down, check the limit |
| `500` | Server error | Server logs |
| `502` | Gateway got a bad answer from the server behind it | Server side |
| `503` | Temporarily unavailable | How many merchants are affected? |
| `504` | Gateway waited too long | Result unknown: check the status first |

APIs differ (some use `400` where others use `422`), so check the documentation.

## Headers and body

Headers describe the request, for example `Authorization` and `Content-Type`. The body carries the data. `GET` normally has no body.
