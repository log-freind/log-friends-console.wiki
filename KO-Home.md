# Log Friends Console

`log-friends-console`은 SDK가 보낸 HTTP JSON batch를 받고, Raw Event를 TimescaleDB/PostgreSQL 테이블에 저장하며, Agent, LogSpec, 통계, Log Catalog 흐름을 제공한다.

언어: [English](Home) | **한국어** | [日本語](JA-Home) | [简体中文](ZH-Home) | [Español](ES-Home) | [Português](PT-Home)

```text
log-friends-sdk
  -> POST /ingest
  -> log-friends-console
  -> Raw Event tables
  -> Console scheduler / Log Catalog
```

먼저 볼 문서:

1. [Console 실행](Run-Console)
2. [Ingest 계약](Ingest-Contract)
3. [저장과 통계](Storage-And-Stats)
4. [Log Catalog](Log-Catalog)

Console은 ingest 검증, Raw Event 저장, 실패 분리, 내부 통계 스케줄러, Agent metadata, LogSpec snapshot, Log Catalog 응답 조립, Field Request를 책임진다.
