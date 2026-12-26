# JSON

```json
{
  "id": 7001,
  "merchant": {
    "name": "Coffee Lab",
    "contact": { "email": "info@coffeelab.example" }
  },
  "attempts": [
    { "status": "failed", "error_code": "TIMEOUT" },
    { "status": "success", "error_code": null }
  ]
}
```

- `{ }` is an **object**: one record with named fields.
- `[ ]` is an **array**: a list. Counting starts at 0.

## Finding a value

| Path | Result |
|---|---|
| `merchant.contact.email` | `"info@coffeelab.example"` |
| `attempts[0].error_code` | `"TIMEOUT"` |
| `attempts[1].status` | `"success"` |
| `attempts.status` | `undefined`: a list needs an index first |

The path contains only the boxes you open, from the outside in. Neighbouring fields such as `id` are not part of it.

A quick way to practise is the browser console: assign the JSON to a variable and type the path.

## Common mistakes in a request body

| Wrong | Right | Why |
|---|---|---|
| `"currency": GEL` | `"currency": "GEL"` | Text needs quotes |
| `currency: "GEL"` | `"currency": "GEL"` | Field names need quotes |
| `"amount": 80,}` | `"amount": 80}` | No comma after the last field |

Numbers, `true`, `false` and `null` have no quotes.

## Reading a long response

1. First character: `{` is one object, `[` is a list.
2. Look for `status`, `error`, `message`, `id`.
3. Search for the field or transaction ID with `Ctrl+F`.
4. Check which object it sits in. A payment and its refund can each have a `status`.
