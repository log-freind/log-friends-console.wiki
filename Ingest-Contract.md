# Ingest Contract

SDK sends HTTP JSON batch requests to:

```text
POST /ingest
```

Console returns counts only:

```json
{
  "received": 100,
  "stored": 97,
  "failed": 3
}
```

Malformed entries are separated into failed ingest storage without failing the whole batch.

## LOG_EVENT

`LOG_EVENT.eventName` follows the SDK contract:

```text
^[a-z][a-zA-Z0-9]*$
```

It is required and must use camelCase.
