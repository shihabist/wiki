# ClickHouse — From Zero to Deep Dive (Docker + MergeTree & ReplacingMergeTree)

A practical, end-to-end guide for installing ClickHouse with Docker, securing it, creating databases and tables, and going deep on the **MergeTree** family — especially **ReplacingMergeTree**.

---

## Table of Contents
1. [Why ClickHouse?](#why-clickhouse)
2. [What ClickHouse Is (and Isn’t)](#what-clickhouse-is-and-isnt)
3. [Quickstart: Run in Docker](#quickstart-run-in-docker)
   - [Single command](#single-command)
   - [Persist data](#persist-data)
   - [Set a password (recommended)](#set-a-password-recommended)
   - [docker-compose.yml](#docker-composeyml)
   - [Troubleshooting container start](#troubleshooting-container-start)
4. [Connect to ClickHouse](#connect-to-clickhouse)
   - [clickhouse-client](#clickhouse-client)
   - [HTTP via curl](#http-via-curl)
5. [Basic SQL Cheat Sheet](#basic-sql-cheat-sheet)
6. [Table Engines Overview](#table-engines-overview)
7. [MergeTree Deep Dive](#mergetree-deep-dive)
   - [Data layout: parts, columns, marks, primary index](#data-layout-parts-columns-marks-primary-index)
   - [ORDER BY, PARTITION BY, PRIMARY KEY](#order-by-partition-by-primary-key)
   - [Background merges](#background-merges)
   - [FINAL vs OPTIMIZE](#final-vs-optimize)
   - [Monitoring merges & parts](#monitoring-merges--parts)
   - [Performance knobs](#performance-knobs)
8. [ReplacingMergeTree — Deep Dive](#replacingmergetree--deep-dive)
   - [How deduplication works](#how-deduplication-works)
   - [Determinism: version column](#determinism-version-column)
   - [Soft deletes and TTL](#soft-deletes-and-ttl)
   - [Query patterns without FINAL](#query-patterns-without-final)
   - [Full worked example](#full-worked-example)
   - [Common pitfalls](#common-pitfalls)
9. [Operational Extras](#operational-extras)
   - [Backups and restore](#backups-and-restore)
   - [User management & security](#user-management--security)
10. [Appendix: Useful System Queries](#appendix-useful-system-queries)

---

## Why ClickHouse?

ClickHouse is a **blazing-fast columnar OLAP database** designed for **analytics**: time-series, event data, logs, metrics, clickstreams, BI dashboards, and ad-hoc analysis across billions of rows.

**Strengths**
- **Speed:** Vectorized execution + columnar compression.
- **Scalability:** Handles large datasets on a single node; can scale out.
- **Cost-effective:** Excellent performance on commodity hardware.
- **Rich SQL:** Window functions, arrays, maps, JSON, aggregates, materialized views.

**Trade-offs**
- Not an OLTP RDBMS. **Updates/transactions across many rows are not its focus.**
- Data is **append-only**; updates/deletes are simulated and eventually consolidated via merges (see ReplacingMergeTree).

---

## What ClickHouse Is (and Isn’t)

- **Is:** OLAP database optimized for read-heavy analytical workloads.
- **Isn’t:** A traditional transactional system (no multi-row ACID across tables like PostgreSQL).

---

## Quickstart: Run in Docker

### Single command

```bash
docker run -d \
  --name clickhouse \
  --ulimit nofile=262144:262144 \
  -p 8123:8123 \   # HTTP
  -p 9000:9000 \   # Native TCP
  clickhouse/clickhouse-server
```
> With this command the default user has **no password** (empty).

### Persist data

```bash
docker run -d \
  --name clickhouse \
  --ulimit nofile=262144:262144 \
  -p 8123:8123 -p 9000:9000 \
  -v ~/clickhouse_data:/var/lib/clickhouse \
  -v ~/clickhouse_logs:/var/log/clickhouse-server \
  clickhouse/clickhouse-server
```

### Set a password (recommended)

Use environment variables (simplest; avoids editing XML):

```bash
docker run -d \
  --name clickhouse \
  --ulimit nofile=262144:262144 \
  -p 8123:8123 -p 9000:9000 \
  -e CLICKHOUSE_USER=default \
  -e CLICKHOUSE_PASSWORD='StrongPass123' \
  -v ~/clickhouse_data:/var/lib/clickhouse \
  -v ~/clickhouse_logs:/var/log/clickhouse-server \
  clickhouse/clickhouse-server
```

Then test:
```bash
curl -u default:StrongPass123 'http://localhost:8123/?query=SELECT%201'
```

### docker-compose.yml

```yaml
version: "3.8"

services:
  clickhouse:
    image: clickhouse/clickhouse-server
    container_name: clickhouse
    ports:
      - "8123:8123"   # HTTP
      - "9000:9000"   # Native TCP
    environment:
      CLICKHOUSE_USER: default
      CLICKHOUSE_PASSWORD: StrongPass123
    ulimits:
      nofile:
        soft: 262144
        hard: 262144
    volumes:
      - ./clickhouse_data:/var/lib/clickhouse
      - ./clickhouse_logs:/var/log/clickhouse-server
```

### Troubleshooting container start

- `docker logs clickhouse` shows startup errors.
- **Exit code 232** often indicates **bad XML**. Prefer env vars to avoid editing `/etc/clickhouse-server/users.xml`.
- Error like `SAXParseException: Tag mismatch in '/tmp/users.xml'` → your XML has a tag mismatch. Fix or switch to env vars and recreate the container.
- Warning `Delay accounting is not enabled` is harmless.

---

## Connect to ClickHouse

### clickhouse-client

Use the client inside the container:
```bash
docker exec -it clickhouse clickhouse-client
```
Or from host if installed:
```bash
clickhouse-client -h 127.0.0.1 -u default --password 'StrongPass123'
```

### HTTP via curl

```bash
curl -u default:StrongPass123 'http://localhost:8123/?query=SELECT%201'
```

---

## Basic SQL Cheat Sheet

```sql
-- Databases
SHOW DATABASES;
CREATE DATABASE testdb;
USE testdb;

-- A simple MergeTree table
CREATE TABLE events
(
  id UInt64,
  ts DateTime,
  src String
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(ts)
ORDER BY (ts, id);

-- Insert & query
INSERT INTO events VALUES (1, now(), 'app'), (2, now(), 'api');
SELECT * FROM events ORDER BY ts LIMIT 10;
```

---

## Table Engines Overview

- **MergeTree family:** `MergeTree`, `ReplacingMergeTree`, `SummingMergeTree`, `AggregatingMergeTree`, `CollapsingMergeTree`, `VersionedCollapsingMergeTree`, `GraphiteMergeTree`.
- **Other engines:** `Log`, `StripeLog`, `TinyLog` (simple write-optimized), `Memory` (in-RAM), `File` (CSV/Parquet, etc.), `Kafka` (ingest), `Buffer` (write buffering), `Distributed` (fan-out to shards), `View/MaterializedView` (virtual/derived tables).

For analytics at scale, **MergeTree** family is the default choice.

---

## MergeTree Deep Dive

### Data layout: parts, columns, marks, primary index

- Inserts create **immutable parts** (directories on disk).  
- Each column is stored separately with compression (`.bin`) and **marks** (`.mrk`) for fast seeks.  
- A **sparse primary index** (`primary.idx`) allows skipping large ranges during reads.

### ORDER BY, PARTITION BY, PRIMARY KEY

- `ORDER BY` defines **sorting key** and drives read speed & merge behavior.
- `PARTITION BY` splits data into separate directories (e.g., by month); merges happen **within a partition**.
- `PRIMARY KEY` defaults to `ORDER BY` (can be a prefix).

Example:
```sql
CREATE TABLE metrics
(
  event_date Date,
  user_id    UInt64,
  metric     Float64
)
ENGINE = MergeTree
PARTITION BY toYYYYMM(event_date)
ORDER BY (event_date, user_id);
```

### Background merges

- ClickHouse merges small parts into larger ones in background threads.  
- Benefits: fewer parts, better compression and read performance.  
- Merges are **where special engines apply extra logic** (like Replacing/Summing).

### FINAL vs OPTIMIZE

- `SELECT ... FINAL` → applies engine-specific collapsing at **query time** (CPU-intensive).
- `OPTIMIZE TABLE tbl FINAL` → triggers a **major merge** per partition; after it finishes, regular selects see the collapsed result.

### Monitoring merges & parts

```sql
SELECT partition, name, rows, bytes_on_disk
FROM system.parts
WHERE table = 'metrics' AND active
ORDER BY partition, name;

SELECT * FROM system.merges WHERE table = 'metrics';
```

### Performance knobs

- `index_granularity` (default 8192): rows per mark. Smaller → more precise reads, slightly bigger metadata.
- Merge parallelism: `background_merges_mutations_concurrency`.
- Avoid “part storms”: tune ingestion batch size and `parts_to_throw_insert` thresholds.

---

## ReplacingMergeTree — Deep Dive

### How deduplication works

`ReplacingMergeTree` keeps **one winner row per key** **during merges**:
- Duplicates are rows with the same **`ORDER BY` key** (and within the same partition).
- Winner selection:
  - With **version column** → **max(version)** wins.
  - Without version → the “last” row encountered wins (not deterministic).

### Determinism: version column

Always prefer a version column for predictable results:
```sql
CREATE TABLE users
(
  id UInt32,
  name String,
  age UInt32,
  version UInt32
)
ENGINE = ReplacingMergeTree(version)
ORDER BY id;
```

### Soft deletes and TTL

Mark latest row as deleted:
```sql
ALTER TABLE users ADD COLUMN IF NOT EXISTS deleted UInt8 DEFAULT 0;

-- Later delete
INSERT INTO users VALUES (1,'Alice',26,3,1);  -- deleted=1
```
> Deleted rows are **retained** as the latest version; merges do **not** physically purge them.

Purge strategy:
- **TTL**:
  ```sql
  ALTER TABLE users
    MODIFY TTL deleted = 1 ? now() : toDateTime('2100-01-01');
  ```
- **Mutation (heavy)**:
  ```sql
  ALTER TABLE users DELETE WHERE deleted = 1;
  ```

### Query patterns without FINAL

On hot paths, avoid `FINAL`. Use aggregates to compute “latest”:
```sql
SELECT
  id,
  argMax(name, version) AS name,
  argMax(age,  version) AS age
FROM users
GROUP BY id;
```
Or maintain a **serving table** via **Materialized View** that keeps only latest rows.

### Full worked example

```sql
CREATE DATABASE IF NOT EXISTS demo;
USE demo;

CREATE TABLE user_profile
(
  id UInt32,
  name String,
  age UInt32,
  version UInt32,
  deleted UInt8 DEFAULT 0
)
ENGINE = ReplacingMergeTree(version)
PARTITION BY intDiv(id, 100000)      -- bucket to balance partitions
ORDER BY id;

-- initial load
INSERT INTO user_profile VALUES
(1,'Alice',25,1,0),
(2,'Bob',30,1,0),
(3,'Charlie',35,1,0);

-- updates: new versions
INSERT INTO user_profile VALUES
(1,'Alice',26,2,0),
(2,'Bob',31,2,0);

-- soft delete
INSERT INTO user_profile VALUES
(3,'Charlie',36,2,1);

-- Before merges, duplicates exist:
SELECT * FROM user_profile ORDER BY id;      -- may show multiple versions

-- Latest view now (query-time collapse):
SELECT * FROM user_profile FINAL ORDER BY id;

-- Persist collapse to disk (per partition):
OPTIMIZE TABLE user_profile FINAL;

-- Alternatives without FINAL (faster for big scans):
SELECT id,
       argMax(name, version) AS name,
       argMax(age,  version) AS age,
       maxIf(version, deleted = 1) AS deleted_version
FROM user_profile
GROUP BY id
ORDER BY id;
```

### Common pitfalls

- **No version column:** results are non-deterministic during merges. Always add `version`.
- **Expecting immediate updates:** dedup happens **eventually** (on merges). Use `FINAL` sparingly or MV/argMax for current view.
- **Cross-partition duplicates:** collapsing doesn’t cross partitions. Choose partitioning so duplicates land in the same partition.
- **`FINAL` on huge tables:** expensive; avoid on critical paths.
- **Equal versions:** tie is arbitrary — ensure strictly increasing version per key.

---

## Operational Extras

### Backups and restore

```sql
-- Local backup
BACKUP TABLE demo.user_profile TO Disk('backups', 'user_profile_backup');

-- Or to S3-like storage (configure disk in config.xml)
-- RESTORE
RESTORE TABLE demo.user_profile FROM Disk('backups', 'user_profile_backup');
```

### User management & security

Create a non-default user with limited grants:
```sql
CREATE USER analyst IDENTIFIED BY 'AnotherPass!';
GRANT SELECT ON demo.* TO analyst;
REVOKE ALL ON *.* FROM analyst;  -- be explicit in prod
```

Runtime checks:
```sql
SHOW USERS;
SHOW GRANTS FOR analyst;
```

Prefer env vars for container bootstrap. If you must edit `users.xml`, ensure proper XML and restart the container.

---

## Appendix: Useful System Queries

```sql
-- Parts and sizes
SELECT database, table, partition, name, rows, bytes_on_disk
FROM system.parts
WHERE active
ORDER BY database, table, partition;

-- Ongoing merges
SELECT * FROM system.merges ORDER BY create_time DESC;

-- Mutations (DELETE/UPDATE operations)
SELECT database, table, mutation_id, command, create_time, is_done, latest_failed_part
FROM system.mutations
ORDER BY create_time DESC;

-- Disk/volume usage
SELECT name, path, free_space, total_space FROM system.disks;

-- Queries in flight
SELECT query_id, user, type, query, read_rows, elapsed FROM system.processes;

-- Table settings
SHOW CREATE TABLE demo.user_profile;
```

---

### Final Notes
- Use **ReplacingMergeTree(version)** for deterministic “latest row wins” behavior.
- Use **`FINAL`** for correctness in diagnostics, **not** as a default in production.
- For “latest snapshot” serving, prefer **Materialized Views** or `argMax` queries.
- Keep partitions aligned with your deduplication needs.
- Monitor parts and merges; tune ingestion to avoid tiny-part storms.

Happy analyzing! 🚀
