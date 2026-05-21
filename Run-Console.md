# Run Console

## Docker

```bash
cd /Users/choeseonghyeon/Desktop/log-friends
docker compose -f docker-compose.infra.yml up -d
docker compose -f docker-compose.platform.yml up -d --build
```

Console runs at:

```text
http://localhost:8082
```

## Local

```bash
cd /Users/choeseonghyeon/Desktop/log-friends/log-friends-console
./gradlew bootRun
```

## Database Configuration

| Environment variable | Default |
|---|---|
| `POSTGRES_HOST` | `localhost` |
| `POSTGRES_PORT` | `5432` |
| `POSTGRES_DB` | `logfriends_platform` |
| `POSTGRES_USER` | `logfriends` |
| `POSTGRES_PASSWORD` | `logfriends` |
