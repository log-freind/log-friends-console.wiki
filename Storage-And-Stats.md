# Storage And Stats

## Raw Event Tables

| eventType | Table |
|---|---|
| `LOG` | `logs` |
| `HTTP` | `http_events` |
| `JDBC` | `jdbc_events` |
| `METHOD_TRACE` | `method_traces` |
| `LOG_EVENT` | `custom_events` |

Invalid ingest entries are stored in `ingest_failed_events`.

## Derived Statistics

The first-phase scheduler:

- runs every 1 minute
- recalculates the recent 5 minute window
- upserts `event_stats` by `(agent_id, event_type, window_start)`
- skips statistics for unregistered workers
- does not backfill old Raw Events
