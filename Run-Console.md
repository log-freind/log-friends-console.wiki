# Run Console

## Run

Start PostgreSQL/TimescaleDB first, then run the Console repository:

```bash
git clone https://github.com/log-freind/log-friends-console.git
cd log-friends-console
./gradlew bootRun
```

Console runs at:

```text
http://localhost:8082
```

## Database Configuration

| Environment variable | Default |
|---|---|
| `POSTGRES_HOST` | `localhost` |
| `POSTGRES_PORT` | `5432` |
| `POSTGRES_DB` | `logfriends_platform` |
| `POSTGRES_USER` | `logfriends` |
| `POSTGRES_PASSWORD` | `logfriends` |
