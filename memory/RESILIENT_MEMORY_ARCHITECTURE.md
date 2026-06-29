# RESILIENT_MEMORY_ARCHITECTURE.md
## Persona D9 — The Forward Engineer | 3-Layer Resilient Memory

**Version:** 1.0.0
**Status:** Draft
**Date:** 2026-06-28
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Backend Standards:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\architecture.md`
**Related:** Initiative 04 (KnowledgeWorker) + Initiative 05 (Memory Architecture) patterns

---

## 1. Memory Architecture Philosophy

D9 The Forward Engineer operates in a **high-volume, high-velocity** domain where every code generation, test suite, API design, and security hardening session must be retained for reuse, audit, and learning. The memory architecture follows the **Initiative 04/05 resilient memory patterns** with engineering-specific adaptations.

```mermaid
graph TB
    subgraph Memory_Architecture["🧠 D9 3-Layer Resilient Memory"]
        subgraph Layer1["Layer 1: Short-Term Memory (STM)"]
            STM[Redis + pgvector<br/>128-dim embeddings<br/>TTL: 24h active / 7d recent]
        end
        subgraph Layer2["Layer 2: Long-Term Memory (LTM)"]
            LTM[PostgreSQL JSONB<br/>Code Pattern DB<br/>Test Pattern DB<br/>API Pattern DB<br/>Security Pattern DB]
        end
        subgraph Layer3["Layer 3: Episodic Memory (EM)"]
            EM[TimescaleDB<br/>Generation Sessions<br/>Test Sessions<br/>Security Sessions<br/>API Design Sessions]
        end
    end

    Sensor --> STM
    STM -->|Write, Compress, Sync| LTM
    LTM -->|Aggregate, Archive| EM
    EM -->|Retrieve, Pattern Match| ARM[Arms]
    ARM -->|Query| STM
    ARM -->|Query| LTM
    ARM -->|Query| EM
```

---

## 2. Layer 1: Short-Term Memory (STM)

### 2.1 Technology Stack

| Component | Technology | Purpose | Standard |
|-----------|------------|---------|----------|
| Cache | Redis 7.x | Active generation session cache, test execution state, security scan progress | GAI-OBSERVE standard |
| Vector Store | pgvector (PostgreSQL 15) | Semantic search for code patterns, similarity matching, RAG | GAI-OBSERVE standard |
| Embedding Model | sentence-transformers (`all-MiniLM-L6-v2`) | 128-dim embeddings for code patterns, specifications, error messages | GAI-OBSERVE standard |
| TTL | Redis EXPIRE | Active: 24h; Recent: 7d | GAI-OBSERVE standard |

### 2.2 STM Schema

```json
{
  "turn_id": "string",
  "timestamp": "ISO 8601",
  "persona_id": "D9",
  "arm_id": "enum [ARM-01, ARM-02, ARM-03, ARM-04]",
  "session_id": "UUID",
  "spec_id": "string",
  "module_id": "string",
  "target_language": "enum [python, typescript, java, go, rust, csharp]",
  "target_framework": "enum [fastapi, flask, django, express, nestjs, spring, gin, actix, aspnet]",
  "generation_status": "enum [in_progress, completed, failed, aborted]",
  "files_generated": ["string"],
  "test_status": "enum [pending, running, passed, failed]",
  "coverage_percent": "float 0.0-100.0",
  "security_scan_status": "enum [pending, pass, warn, fail]",
  "code_quality_score": "float 0.0-1.0",
  "tags": ["string"],
  "embedding": ["float"],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 2.3 STM Special Collections

| Collection | Key Pattern | TTL | Purpose | Example |
|------------|-------------|-----|---------|---------|
| `d9:stm:active_sessions` | `session:{session_id}` | 24h | Active generation session state | `session-arm01-20260628-001` |
| `d9:stm:code_cache` | `code:{module_id}:{file_path}` | 24h | Recently generated code cache | `code-mod001:api/routes.py` |
| `d9:stm:test_cache` | `test:{module_id}:{test_file}` | 24h | Recently generated test cache | `test-mod001:test_notification.py` |
| `d9:stm:spec_cache` | `spec:{spec_id}` | 7d | Specification cache | `spec-notification-service-001` |
| `d9:stm:pattern_cache` | `pattern:{language}:{framework}` | 7d | Code pattern semantic cache | `pattern:python:fastapi` |
| `d9:stm:embeddings` | `emb:{turn_id}` | 7d | 128-dim embeddings for similarity | `emb-turn-20260628-001` |

### 2.4 STM Resilience Patterns

```yaml
stm_resilience:
  write_pattern:
    - action: "write"
      destination: "Redis primary"
      replication: "Redis replica (1 sync + 1 async)"
      persistence: "AOF everysec + RDB every 15 min"
    - action: "compress"
      trigger: "session_close"
      target: "LTM"
      transform: "STM record → LTM JSONB fact"
    - action: "sync"
      trigger: "every 5 min + session_close"
      target: "LTM"
      conflict_resolution: "last-write-wins (generation status)"
    - action: "prune"
      trigger: "TTL expiry"
      policy: "Redis auto-expire"
      backup: "archive to EM before expiry if not yet synced"
  circuit_breaker:
    redis_unavailable: "fallback to in-memory LRU cache (max 1000 items)"
    pgvector_unavailable: "skip semantic search, use exact match on tags"
```

### 2.5 STM Privacy Rules

| Data Field | STM Treatment | Rationale |
|------------|--------------|-----------|
| `spec_content` | **Full text** | Required for real-time generation and regeneration |
| `generated_code` | **Full text** | Required for immediate test execution and compilation |
| `test_results` | **Full text** | Required for coverage analysis and CI feedback |
| `secrets_detected` | **Redacted** (hashed) | Never store raw secrets; only store hash and metadata |
| `dependency_manifest` | **Full text** | Required for vulnerability audit and reproducibility |
| `source_ip` | **Never stored** | Not relevant for code generation |

---

## 3. Layer 2: Long-Term Memory (LTM)

### 3.1 Technology Stack

| Component | Technology | Purpose | Standard |
|-----------|------------|---------|----------|
| Database | PostgreSQL 15 | JSONB document store, relational joins, code pattern queries | GAI-OBSERVE standard |
| Driver | asyncpg | Async PostgreSQL driver | GAI-OBSERVE standard |
| ORM | SQLAlchemy 2.0 | Declarative models, async sessions | GAI-OBSERVE standard |
| Migrations | Alembic | Schema versioning | GAI-OBSERVE standard |
| Filesystem | MinIO / S3 | Large artifacts (generated code archives, test coverage HTML) | GAI-OBSERVE standard |

### 3.2 LTM Schema

```json
{
  "fact_id": "UUID",
  "category": "enum [code_pattern, test_pattern, api_pattern, security_pattern, schema_design, refactoring_history, formal_spec, quality_baseline]",
  "key": "string",
  "value": "JSONB object",
  "source": "string (arm_id + tool_id + skill_id)",
  "timestamp": "ISO 8601",
  "confidence": "float 0.0-1.0",
  "expiry": "ISO 8601 (nullable)",
  "spec_id": "string",
  "module_id": "string",
  "target_language": "string",
  "target_framework": "string",
  "ledger_hash": "string (P2 reference)"
}
```

### 3.3 LTM Collections (PostgreSQL Tables)

| Table | Purpose | Schema | Retention |
|-------|---------|--------|-----------|
| `d9_ltm_code_patterns` | Reusable code patterns by language/framework | `fact_id, key, value, source, timestamp, confidence, spec_id, module_id, target_language, target_framework, lines_of_code, complexity, test_coverage, security_score` | 7 years |
| `d9_ltm_test_patterns` | Reusable test patterns and fixtures | `fact_id, key, value, source, timestamp, confidence, module_id, target_language, test_framework, coverage, mutation_score` | 7 years |
| `d9_ltm_api_patterns` | API design patterns and OpenAPI specs | `fact_id, key, value, source, timestamp, confidence, spec_id, api_type, endpoints_count, schemas_count, security_score` | 7 years |
| `d9_ltm_security_patterns` | Security hardening patterns and fixes | `fact_id, key, value, source, timestamp, confidence, module_id, cwe_id, owasp_category, fix_type, verification_status` | 7 years |
| `d9_ltm_schema_designs` | Database schema designs and migrations | `fact_id, key, value, source, timestamp, confidence, spec_id, database, orm, tables_count, indexes_count` | 7 years |
| `d9_ltm_refactoring_history` | Refactoring transformations and equivalence data | `fact_id, key, value, source, timestamp, confidence, module_id, refactoring_type, complexity_before, complexity_after, behavioral_equivalence_verified` | 3 years |
| `d9_ltm_quality_baselines` | Quality benchmarks per language/framework | `fact_id, key, value, source, timestamp, confidence, target_language, coverage_avg, complexity_avg, security_score_avg, performance_p95_avg` | 5 years |

### 3.4 LTM Sync & CRDT Patterns

```yaml
ltm_resilience:
  write_pattern:
    - action: "append_only"
      table: "all_d9_ltm_*"
      policy: "INSERT only; UPDATE via new row with version"
      version_field: "fact_version"
    - action: "crdt_merge"
      trigger: "concurrent code generation for same pattern"
      resolution: "max(confidence), max(coverage), max(security_score), union(tags)"
      conflict_table: "d9_ltm_code_patterns"
    - action: "sync"
      trigger: "STM session_close + every 5 min"
      source: "STM Redis"
      target: "LTM PostgreSQL"
      transform: "STM record → LTM JSONB fact"
    - action: "prune"
      trigger: "expiry date reached"
      policy: "soft delete (mark as archived) → hard delete after 30 days"
      archive_target: "EM TimescaleDB"
  crdt_example:
    - "ARM-01 generates FastAPI pattern with coverage 87%, confidence 0.94"
    - "ARM-01 generates same pattern with coverage 91%, confidence 0.96"
    - "CRDT merge: coverage = 91, confidence = 0.96, tags = union(tags_1, tags_2)"
```

### 3.5 LTM Privacy Rules

| Data Field | LTM Treatment | Rationale |
|------------|--------------|-----------|
| `generated_code` | **S3 reference only** | Large files stored in MinIO; metadata and patterns in JSONB |
| `spec_content` | **S3 reference only** | Specifications stored in artifact store; summaries in JSONB |
| `secrets_detected` | **SHA-256 hashed + redacted** | Never store raw secrets; only hashes and metadata |
| `customer_name` | **Never stored** | Completely excluded from LTM |
| `api_keys` | **Never stored** | Completely excluded from LTM |
| `source_ip` | **Never stored** | Not relevant for code generation |

---

## 4. Layer 3: Episodic Memory (EM)

### 4.1 Technology Stack

| Component | Technology | Purpose | Standard |
|-----------|------------|---------|----------|
| Database | TimescaleDB 2.x (PostgreSQL extension) | Time-series hypertables for generation sessions | GAI-OBSERVE standard |
| Driver | asyncpg | Async PostgreSQL driver | GAI-OBSERVE standard |
| Compression | TimescaleDB native | Segment-wise compression (15× typical, 10× minimum) | GAI-OBSERVE standard |
| Retention | TimescaleDB retention policy | Auto-drop after retention period | GAI-OBSERVE standard |

### 4.2 EM Schema

```json
{
  "session_id": "UUID",
  "spec_id": "string",
  "persona_id": "D9",
  "arm_id": "enum [ARM-01, ARM-02, ARM-03, ARM-04]",
  "start_time": "ISO 8601",
  "end_time": "ISO 8601",
  "target_language": "string",
  "target_framework": "string",
  "files_generated": ["string"],
  "tests_generated": ["string"],
  "security_findings": {
    "critical": "int",
    "high": "int",
    "medium": "int",
    "low": "int",
    "info": "int"
  },
  "coverage_percent": "float",
  "code_quality_score": "float",
  "lines_of_code": "int",
  "lines_of_tests": "int",
  "execution_time_ms": "int",
  "embedding": ["float (512-dim sentence-transformer)"],
  "compression_ratio": "float",
  "ledger_hash": "string (P2 reference)"
}
```

### 4.3 EM Hypertables

| Hypertable | Chunk Interval | Retention | Compression | Purpose |
|------------|---------------|-----------|-------------|---------|
| `d9_em_generation_sessions` | 1 day | 3 years | After 7 days | Full code generation session records |
| `d9_em_test_sessions` | 1 day | 3 years | After 7 days | Test execution and coverage sessions |
| `d9_em_security_sessions` | 1 day | 3 years | After 7 days | Security scan and hardening sessions |
| `d9_em_api_design_sessions` | 1 day | 3 years | After 7 days | API design and implementation sessions |
| `d9_em_quality_sessions` | 1 hour | 1 year | After 1 day | Time-series quality metrics per session |
| `d9_em_sensor_events` | 1 hour | 90 days | After 1 day | Raw sensor event log |

### 4.4 EM Retrieval Patterns

```yaml
em_retrieval:
  pattern_1:
    name: "language + framework + time_range"
    query: "SELECT * FROM d9_em_generation_sessions WHERE target_language = $1 AND target_framework = $2 AND start_time BETWEEN $3 AND $4"
    use_case: "Show all FastAPI generation sessions in Q2 2026"
  pattern_2:
    name: "code_pattern_similarity"
    query: "SELECT * FROM d9_em_generation_sessions ORDER BY embedding <-> $1 LIMIT 10"
    use_case: "Find similar generation sessions to current specification"
  pattern_3:
    name: "coverage_trend"
    query: "SELECT time_bucket('1 day', start_time) as day, AVG(coverage_percent) FROM d9_em_test_sessions GROUP BY day"
    use_case: "Trend of average test coverage over time"
  pattern_4:
    name: "security_findings_timeline"
    query: "SELECT time_bucket('1 week', start_time) as week, SUM(critical) + SUM(high) as total_severe FROM d9_em_security_sessions GROUP BY week"
    use_case: "Trend of severe security findings per week"
  pattern_5:
    name: "lines_of_code_vs_tests"
    query: "SELECT time_bucket('1 week', start_time) as week, AVG(lines_of_code), AVG(lines_of_tests) FROM d9_em_generation_sessions GROUP BY week"
    use_case: "Code-to-test ratio trend over time"
```

### 4.5 EM Privacy Rules

| Data Field | EM Treatment | Rationale |
|------------|-------------|-----------|
| `generated_code` | **LTM references only** | No duplicate code in EM; references to S3/MinIO |
| `spec_content` | **LTM references only** | No duplicate specifications in EM |
| `test_results` | **Aggregated** | Pass/fail counts only; no individual test output |
| `security_findings` | **Aggregated counts** | Severity counts only; no vulnerability details |
| `source_ip` | **Never stored** | Not relevant |
| `customer_context` | **Never stored** | Completely excluded |

---

## 5. Memory Hooks & Resilience

### 5.1 Memory Hooks (Same as Initiative 04/05)

```yaml
memory_hooks:
  write_hook:
    trigger: "STM write event"
    action: "Replicate to Redis replica + async flush to LTM"
    retry: "exponential backoff, max 3"
    fallback: "local disk queue"
  read_hook:
    trigger: "Arm query event"
    action: "STM first, LTM if miss, EM if aggregate"
    cache: "Redis LRU for hot LTM queries"
  compress_hook:
    trigger: "STM TTL expiry or session_close"
    action: "Compress STM → LTM; compress LTM → EM"
    algorithm: "TimescaleDB native + JSONB minification"
    target_ratio: "10:1 minimum"
  sync_hook:
    trigger: "Every 5 minutes + graceful shutdown"
    action: "Sync STM → LTM; verify EM integrity"
    verification: "SHA-256 checksum comparison"
  prune_hook:
    trigger: "Retention policy expiry"
    action: "Soft delete → archive → hard delete"
    audit: "P2 ledger record for every deletion"
```

### 5.2 Special: Code Pattern Reuse Across Specifications

```mermaid
sequenceDiagram
    participant ARM01 as ARM-01
    participant ARM02 as ARM-02
    participant LTM as LTM PostgreSQL
    participant EM as EM TimescaleDB

    ARM01->>LTM: Write: FastAPI notification pattern, coverage 87%
    ARM02->>LTM: Write: pytest test pattern for notifications, coverage 91%
    LTM->>LTM: CRDT merge: max(coverage), union(patterns), update confidence
    LTM->>EM: Write correlation event: {pattern_reuse_count, first_seen, last_seen}
    EM->>ARM01: Query: "Which patterns have coverage > 85% for FastAPI?"
    EM-->>ARM01: [notification_pattern, auth_pattern, crud_pattern]
    ARM01->>ARM01: Reuse proven patterns for new specification
```

### 5.3 Special: Test Coverage Pattern Recognition

| Pattern | Detection Method | Action | Memory Layer |
|---------|-----------------|--------|------------|
| **Coverage regression** | EM time-series comparison | Alert D1; trigger ARM-02 TDD Enforcer | EM |
| **Same vulnerability across modules** | LTM aggregation on `cwe_id` | Escalate to D2; generate fleet-wide patch | LTM → EM |
| **Novel pattern not in LTM** | No embedding match in `d9_ltm_code_patterns` | Deep research swarm; create new skill; alert G3 | STM → LTM |
| **Performance degradation trend** | EM time-series analysis | Alert D5; suggest ARM-01 optimization | EM |
| **Repeated generation failure** | STM `generation_status=failed` + LTM history | Alert D3; flag for process improvement | STM + LTM |

---

## 6. Memory Resilience Metrics

| Metric | Target | Measurement | Owner |
|--------|--------|-------------|-------|
| STM write latency | < 10 ms | Redis `INFO stats` | D5 |
| STM read latency | < 5 ms | Redis `LATENCY DOCTOR` | D5 |
| STM → LTM sync lag | < 5 min | Custom Prometheus metric | D5 |
| LTM query latency (p99) | < 100 ms | PostgreSQL `pg_stat_statements` | D5 |
| EM time-series query (p99) | < 500 ms | TimescaleDB `chunk_stats` | D5 |
| Compression ratio | > 10× | TimescaleDB `hypertable_compression_stats` | D5 |
| Memory hook reliability | 99.9% | Prometheus counter `d9_memory_hooks_total` | D5 |
| STM data redaction rate | 100% | Audit log verification | G1 + P2 |
| LTM anonymization rate | 100% | Hash verification script | G1 + P2 |
| EM aggregation rate | 100% | No raw code or specs in EM | G1 + P2 |

---

## 7. Disaster Recovery

| Scenario | Recovery Plan | RPO | RTO | Owner |
|----------|-------------|-----|-----|-------|
| Redis primary failure | Promote replica; replay AOF | 1s | 30s | D5 |
| PostgreSQL primary failure | Failover to standby; verify LTM consistency | 5 min | 5 min | D5 |
| TimescaleDB failure | Restore from backup; replay WAL | 15 min | 15 min | D5 |
| Full data center failure | Restore from cross-region backup | 1 hour | 4 hours | D5 |
| Data corruption | Rollback to last verified snapshot; replay ledger | 1 hour | 2 hours | P2 + D5 |
| Privacy breach | Isolate affected memory layers; rotate secrets; re-hash | 0 | 1 hour | G1 + D2 + P2 |
| Code pattern corruption | Restore from S3/MinIO backup; re-index LTM | 15 min | 30 min | D5 + D9 |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Engineering Critical — Privacy Critical
**Next Review:** 2026-07-28
