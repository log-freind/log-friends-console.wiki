# Log Friends Console

`log-friends-console` receives SDK HTTP JSON batches, stores Raw Events in TimescaleDB/PostgreSQL tables, and serves Agent, LogSpec, statistics, and Log Catalog workflows.

Language: **English** | [한국어](KO-Home) | [日本語](JA-Home) | [简体中文](ZH-Home) | [Español](ES-Home) | [Português](PT-Home)

## Current Flow

```text
log-friends-sdk
  -> POST /ingest
  -> log-friends-console
  -> Raw Event tables
  -> Console scheduler / Log Catalog
```

The current ingest path receives HTTP JSON batches and stores them through the Console.

## Start Here

1. [Run Console](Run-Console)
2. [Ingest Contract](Ingest-Contract)
3. [Storage And Stats](Storage-And-Stats)
4. [Log Catalog](Log-Catalog)

## Responsibility Boundary

Console owns ingest validation, Raw Event storage, failed ingest separation, internal statistics scheduling, Agent metadata, LogSpec snapshots, Log Catalog response assembly, and Field Requests.
