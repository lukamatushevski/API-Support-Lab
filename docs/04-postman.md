# Postman

| Feature | Use in support |
|---|---|
| Params | Fill in a table, Postman builds the URL |
| Authorization | Add Basic Auth or a Bearer token without writing the header by hand |
| Body → raw → JSON | Send data with `POST` |
| Collection | Save requests instead of rebuilding them |
| Environment | Keep a value once and use it as `{{name}}` |
| Scripts → Post-response | Check the response automatically |
| Console | See what was actually sent |
| cURL import | Repeat a merchant's request in one paste |

## Why the refund uses a variable

The transaction ID appears twice in a refund: in the body and in the `Idempotency-Key`. Changing one by hand and forgetting the other would refund the wrong transaction. With `{{transaction_id}}`, it changes in one place.

## A basic test

```javascript
pm.test("Status is 200", function () {
  pm.response.to.have.status(200);
});
```

If the test expects `201` and the API returns `200`, the test fails, but the API may be fine. Check the expectation too.

## Reading cURL

```
curl -X POST 'https://postman-echo.com/post' -H 'Authorization: Bearer test-token-3' -H 'Content-Type: application/json' -d '{"amount": 80, "currency": "GEL"}'
```

| Part | Meaning |
|---|---|
| `-X` | Method |
| `-H` | Header |
| `-d` | Data (body) |

To import it, paste the whole command into the URL field.

## Easy to miss

- The response panel shows the **last** request sent. After a change, click **Send** again.
- `content-length: 0` means the body was empty.
- When reproducing a merchant's problem, keep the merchant's values, not your own variables.
