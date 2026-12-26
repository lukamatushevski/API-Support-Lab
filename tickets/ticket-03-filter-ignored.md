# Ticket 03: "Pagination doesn't work, but I get 200"

**Type:** reproduced in Postman against JSONPlaceholder

## Report

> I ask for page 2 with 2 records, but I get all of them. There is no error.
>
> `GET https://jsonplaceholder.typicode.com/comments?postId=2&page=2&limit=2`

## Diagnosis

1. Sent the request unchanged: `200` and 5 comments, IDs 6 to 10.
2. `postId=2` worked, because every comment belongs to post 2. `page` and `limit` had no effect.
3. This API calls these parameters `_page` and `_limit`. It ignored the unknown names without an error.

## Fix

```
GET https://jsonplaceholder.typicode.com/comments?postId=2&_page=2&_limit=2
```

Result: 2 comments, IDs 8 and 9.

## Result

- **Cause:** wrong parameter names.
- **Side:** merchant's request.
- **Escalation:** not needed.

## Reply

> Hello! The pagination parameters are named `_page` and `_limit`, with an underscore. The API ignores names it doesn't know, so you received the full list. Please use `?postId=2&_page=2&_limit=2`.

**In the collection:** `Wrong parameter names`, `Get comments - page 2`
