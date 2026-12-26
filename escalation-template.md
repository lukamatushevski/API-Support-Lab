# Escalation template

```
Summary:         what fails, since when
Scope:           one merchant, several or all
Request ID:
Time:            with time zone, preferably UTC
Endpoint:        method + path
Payload:         without tokens or card data
Response:        status code + error message
Already checked:
Missing:         what is still unknown
Request:         what engineering should do
```

- **Request ID** comes first: it points to one exact entry in the logs. A transaction ID is different, because one payment can have several requests.
- **Time zone** matters. Georgia is UTC+4, so a time without a zone can send an engineer to logs that are 4 hours off.
- **Scope** shows how urgent it is.

Filled-in example: [ticket 05](tickets/ticket-05-503-escalation.md).
