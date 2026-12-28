Read the [Notes](./notes.md) for conceptual understanding of the underlying technical design decisions.

# cdc-pipeline-failure-modes
What breaks in a CDC pipeline, and how to recover: schema drift, duplicates, replay and deletes. Postgres → Debezium → Kafka → Snowflake → dbt, on synthetic data.

### Architecture and Tooling
- Source: Postgres with logical replication (wal_level=logical). Synthetic data.
- CDC: Debezium Postgres connector capturing row-level inserts/updates/deletes from WAL (log-based, not polling).
- Streaming: Kafka topics per table (Docker Compose locally: Postgres, Kafka, Debezium/Kafka Connect). 
- Schema registry: JSON with schema evolution notes.
- Sink: Kafka Connect Snowflake sink into raw staging tables in Snowflake (trial account), preserving CDC metadata (op type, before/after, source timestamp, offset).
- Semantic layer (dbt):
  Staging models: deduplicate CDC events to latest state per primary key; handle deletes (tombstones/soft-delete flag); type casting, renaming.
  Intermediate/marts: submission completion, backlog, processing latency — metric definitions documented in dbt YAML (semantic layer).
- Tests: unique, not_null, relationships, accepted_values, source freshness; custom test for duplicate-event leakage.
- Docs: dbt docs generated; lineage graph screenshot in README.
- Orchestration: Dagster asset for dbt runs

### Failure modes
- Schema evolution mid-stream (add column in Postgres → Debezium/Kafka/Snowflake behavior).
- Out-of-order and duplicate events; idempotent merge logic in dbt staging.
- At-least-once delivery vs exactly-once claims; where dedupe actually happens.
- Replay/backfill from Kafka offsets after a downstream bug; recovery time measured.
- Delete handling and late-arriving updates vs metric correctness.
