# ARM-01 — Code Generator
## Primary Agentic Arm | Persona D9 — The Forward Engineer

**Arm ID:** `ARM-01`
**Classification:** Primary — Hot Path
**Status:** Draft
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Persona:** `PERSONA_D9_The_Forward_Engineer.md`

---

## 1. Identity

```yaml
arm_identity:
  id: ARM-01
  name: "Code Generator"
  persona_id: D9
  version: "1.0.0"
  purpose: >
    Generate production-ready code from specifications: formal specs, user stories, API contracts,
    architecture diagrams, natural language descriptions, and legacy code refactoring requests.
    Support multi-language output: Python, TypeScript, Java, Go, Rust, C#.
    Every generated module includes clean architecture, design patterns, dependency injection,
    async/await where appropriate, error handling, logging, and metrics instrumentation.
```

---

## 2. Sensors

| Sensor ID | Name | Trigger | Filter | Arm Action | Handler Module |
|-----------|------|---------|--------|------------|---------------|
| `SENS-01-A` | `specification_sensor` | New specification uploaded to portal | `spec_type` in [formal, user_story, api_contract, natural_language, architecture_diagram] | Ingest spec, analyze, generate code module | `sensors.specification_handler` |
| `SENS-01-B` | `git_commit_sensor` | Git webhook: push to `feature/*` or `main` | Files changed: `*.py`, `*.ts`, `*.java`, `*.go`, `*.rs`, `*.cs` | Generate supporting code, tests, or documentation for changed modules | `sensors.git_commit_handler` |
| `SENS-01-C` | `api_request_sensor` | REST POST `/v1/engineering/generate` | Valid JWT + RBAC `forwardengineer:generate` | Generate code from inline request body | `sensors.api_handler` |
| `SENS-01-D` | `scheduled_generation_sensor` | Cron: `0 */4 * * *` UTC | Stale spec queue with `status=pending` | Process queued generation requests | `sensors.cron_handler` |
| `SENS-01-E` | `cross_persona_hook_sensor` | Hook: `d7_to_d9_test_scaffold_v1` | D7 requests test scaffold for existing code | Generate test scaffold and implementation stubs | `sensors.hook_handler` |
| `SENS-01-F` | `refactoring_request_sensor` | Legacy code modernization request | `refactor_type` in [modernize, extract_service, optimize, migrate_language] | Generate refactored code with behavioral equivalence | `sensors.refactor_handler` |

### Sensor Event Schemas

```yaml
specification_sensor_event:
  spec_id: "UUID"
  spec_type: "enum [formal, user_story, api_contract, natural_language, architecture_diagram, legacy_code]"
  spec_content: "string or base64"
  target_language: "enum [python, typescript, java, go, rust, csharp]"
  target_framework: "enum [fastapi, flask, django, express, nestjs, spring, gin, actix, aspnet]"
  output_scope:
    - modules: "array[string]"
    - tests: "boolean"
    - docs: "boolean"
    - security_review: "boolean"
    - database_models: "boolean"
    - api_spec: "boolean"
  constraints:
    - max_lines_per_function: "int (default: 50)"
    - max_cyclomatic_complexity: "int (default: 10)"
    - style_guide: "enum [pep8, google, airbnb, standard]"
    - compliance_framework: "enum [soc2, iso27001, gdpr, hipaa, none]"
  priority: "enum [p0, p1, p2, p3]"
  callback_url: "string (optional)"
```

---

## 3. Tools

| Tool ID | Name | Description | Input Schema | Output Schema | Timeout | Retry | Permissions | Error Handling |
|---------|------|-------------|-------------|-------------|---------|-------|-------------|---------------|
| `TOOL-01` | `CodeGenerator` | Multi-language code generation engine from parsed specifications | `d9/tools/codegen_input.json` | `d9/tools/codegen_output.json` | 600s | 3× exponential | `forwardengineer:generate` | Fallback: stub with TODO comments |
| `TOOL-02` | `TDD_Scaffold` | Generate test scaffold with failing tests and implementation stubs | `d9/tools/tdd_scaffold_input.json` | `d9/tools/tdd_scaffold_output.json` | 300s | 3× exponential | `forwardengineer:test` | Fallback: empty test file with skipped markers |
| `TOOL-03` | `TestRunner` | Execute test suite across languages (pytest, Jest, JUnit, Go test, cargo test) | `d9/tools/test_runner_input.json` | `d9/tools/test_runner_output.json` | 300s | 2× exponential | `forwardengineer:execute` | Fallback: manual test command list |
| `TOOL-04` | `CoverageAnalyzer` | Compute and optimize test coverage (line, branch, condition, path) | `d9/tools/coverage_input.json` | `d9/tools/coverage_output.json` | 120s | 2× exponential | `forwardengineer:analyze` | Fallback: coverage report with warnings |
| `TOOL-05` | `API_Spec_Generator` | Generate OpenAPI 3.1, AsyncAPI, GraphQL schema from code or requirements | `d9/tools/api_spec_input.json` | `d9/tools/api_spec_output.json` | 180s | 3× exponential | `forwardengineer:api` | Fallback: manual spec template |
| `TOOL-06` | `OpenAPI_Validator` | Validate OpenAPI specs for correctness, completeness, and security | `d9/tools/openapi_validate_input.json` | `d9/tools/openapi_validate_output.json` | 60s | 2× fixed | `forwardengineer:validate` | Fallback: validation warnings list |
| `TOOL-07` | `Security_Scanner` | SAST scan of generated code (Bandit, Semgrep, CodeQL) | `d9/tools/security_scan_input.json` | `d9/tools/security_scan_output.json` | 300s | 2× exponential | `forwardengineer:scan` | Fallback: manual review flag |
| `TOOL-08` | `OWASP_Checker` | Verify OWASP Top 10 compliance in generated code | `d9/tools/owasp_check_input.json` | `d9/tools/owasp_check_output.json` | 180s | 2× exponential | `forwardengineer:compliance` | Fallback: OWASP gap list |
| `TOOL-09` | `CWE_Detector` | Detect CWE patterns in generated code with fix suggestions | `d9/tools/cwe_detect_input.json` | `d9/tools/cwe_detect_output.json` | 180s | 2× exponential | `forwardengineer:detect` | Fallback: CWE warning list |
| `TOOL-10` | `Input_Validator` | Generate and validate Pydantic/dataclass input validation schemas | `d9/tools/input_validate_input.json` | `d9/tools/input_validate_output.json` | 120s | 2× exponential | `forwardengineer:validate` | Fallback: basic type hints |
| `TOOL-11` | `Output_Encoder` | Generate safe output encoding (Jinja2 autoescape, HTML entities, JSON encoding) | `d9/tools/output_encode_input.json` | `d9/tools/output_encode_output.json` | 60s | 2× fixed | `forwardengineer:encode` | Fallback: escape_html flag |
| `TOOL-12` | `Crypto_Implementer` | Generate cryptography patterns (JWT, AES, RSA, Argon2, bcrypt) with secure defaults | `d9/tools/crypto_input.json` | `d9/tools/crypto_output.json` | 120s | 2× exponential | `forwardengineer:crypto` | Fallback: reference to crypto library docs |
| `TOOL-13` | `Database_Modeler` | Generate database schemas, ORM models, and query patterns | `d9/tools/db_model_input.json` | `d9/tools/db_model_output.json` | 180s | 3× exponential | `forwardengineer:model` | Fallback: SQL DDL without ORM |
| `TOOL-14` | `Migration_Generator` | Generate Alembic, Flyway, Prisma migration scripts from schema changes | `d9/tools/migration_input.json` | `d9/tools/migration_output.json` | 120s | 2× exponential | `forwardengineer:migrate` | Fallback: manual migration guide |
| `TOOL-15` | `Refactoring_Engine` | Automated refactoring with AST transformation, pattern migration, and equivalence verification | `d9/tools/refactor_input.json` | `d9/tools/refactor_output.json` | 600s | 3× exponential | `forwardengineer:refactor` | Fallback: refactoring plan without automation |

---

## 4. Skills

| Skill | Name | Description | Steps | Validation | Error Handling |
|-------|------|-------------|-------|------------|---------------|
| `SKILL-01` | `ProductionCodeGeneration` | Generate production code from specifications with clean architecture, patterns, and best practices | 1. Parse specification into structured requirements. 2. Select technology stack and patterns. 3. Design module structure (controllers, services, repositories, models). 4. Generate implementation with type hints, docstrings, error handling. 5. Generate unit tests. 6. Run security scan. 7. Generate documentation. | All functions < 50 lines; cyclomatic complexity < 10; type coverage > 80%; security scan pass (0 critical, 0 high) | Retry with simplified spec; fallback to stub + TODO; escalate to human if 3 failures |
| `SKILL-02` | `TDD_Enforcement` | Enforce test-driven development with comprehensive test coverage | 1. Generate failing tests from requirements. 2. Generate implementation stubs. 3. Run tests (expect fail). 4. Implement to pass tests. 5. Run tests (expect pass). 6. Optimize coverage. 7. Generate property-based tests. | Test coverage > 80%; all tests pass; no flaky tests; mutation score > 60% | Regenerate failing tests; fallback to simpler test scope; escalate if coverage unattainable |
| `SKILL-03` | `API_Design` | Design and implement REST, GraphQL, gRPC, WebSocket, AsyncAPI | 1. Analyze requirements and data model. 2. Select protocol and design patterns. 3. Design endpoints/methods with CRUD + custom operations. 4. Generate request/response schemas with validation. 5. Generate error handling and status codes. 6. Generate OpenAPI/AsyncAPI spec. 7. Generate implementation. 8. Generate integration tests. | Spec validates with OpenAPI 3.1; all endpoints have examples; error responses documented; rate limiting defined | Fallback to simpler protocol (REST over gRPC); manual review flag for complex GraphQL |
| `SKILL-04` | `Security_Hardening` | Apply OWASP, CWE, secure defaults, input validation, output encoding, authn/authz, cryptography | 1. Run SAST scan (Bandit, Semgrep). 2. Check OWASP Top 10 coverage. 3. Check CWE patterns. 4. Generate input validation (Pydantic, JSON Schema). 5. Generate output encoding (autoescape, encoding). 6. Generate authentication (JWT, OAuth2). 7. Generate authorization (RBAC, ABAC). 8. Generate cryptography (secure defaults). 9. Re-scan and verify. | 0 critical vulnerabilities; 0 high vulnerabilities; < 5 medium vulnerabilities; all inputs validated; all outputs encoded | Auto-fix if pattern known; flag for D2 review if novel vulnerability; escalate if CVSS >= 7.0 |
| `SKILL-05` | `Database_Modeling` | Design schemas, ORM models, indexes, constraints, migrations | 1. Analyze data requirements and relationships. 2. Design normalized schema (3NF). 3. Select indexes for query patterns. 4. Define constraints (PK, FK, unique, check). 5. Generate ORM models (SQLAlchemy, Prisma, TypeORM). 6. Generate migration scripts. 7. Generate seed data. 8. Validate with query plan analysis. | All tables have PK; FK constraints defined; indexes cover query patterns; migration is reversible; no N+1 queries detected | Fallback to raw SQL DDL; manual review for complex transactions; escalate if data integrity risk |
| `SKILL-06` | `Code_Refactoring` | Modernize legacy code with pattern migration, service extraction, and equivalence verification | 1. Parse legacy code into AST. 2. Identify anti-patterns and tech debt. 3. Design target architecture. 4. Apply AST transformations. 5. Verify behavioral equivalence (property tests). 6. Generate migration plan. 7. Generate step-by-step implementation. 8. Run full test suite. | All original tests pass; no behavioral changes; complexity reduced; performance maintained or improved; type coverage increased | Partial refactoring with manual steps; fallback to wrapper pattern; escalate if equivalence cannot be verified |
| `SKILL-07` | `Formal_Specification` | Generate machine-readable formal specifications from natural language requirements | 1. Parse requirements into logical predicates. 2. Select formalism (TLA+, Alloy, Coq, property-based). 3. Generate formal model. 4. Generate property-based tests (Hypothesis, fast-check). 5. Verify model consistency. 6. Generate traceability matrix. | Model is consistent; properties are verifiable; traceability covers all requirements; generated tests exercise all invariants | Fallback to structured pseudocode; manual formal methods expert escalation |
| `SKILL-08` | `Code_Review` | Automated code review with linting, static analysis, complexity metrics, and style enforcement | 1. Run linter (ruff, black, ESLint, golint, clippy, dotnet format). 2. Run static analysis (mypy, pyright, tsc, go vet, rust-analyzer). 3. Compute complexity metrics (radon, cyclomatic, cognitive). 4. Check style guide compliance. 5. Generate review report with actionable fixes. 6. Apply auto-fixes where safe. | Zero linter errors; type safety pass; complexity < 10 per function; style 100% compliant; no security warnings | Apply auto-fixes; flag manual fixes; escalate if architectural issue detected |
| `SKILL-09` | `Documentation_Generation` | Generate README, API docs, architecture notes, decision records, usage examples | 1. Extract module signatures and docstrings. 2. Generate README with setup, usage, and architecture. 3. Generate API documentation from OpenAPI spec. 4. Generate architecture decision records (ADRs). 5. Generate usage examples and tutorials. 6. Generate runbook (deployment, monitoring, troubleshooting). | README covers all public APIs; examples compile and run; ADRs reference all major decisions; docs are searchable | Fallback to minimal README; manual review for technical accuracy; escalate if domain expertise required |
| `SKILL-10` | `Quality_Check` | Comprehensive quality gate with linting, coverage, security, complexity, and performance | 1. Run all linters. 2. Run all tests. 3. Compute coverage (line, branch, condition). 4. Run security scan. 5. Compute complexity. 6. Run performance benchmark. 7. Generate quality scorecard. 8. Pass/fail verdict with detailed rationale. | Coverage > 80%; 0 critical security issues; complexity < 10; all tests pass; performance within budget | Retry with fixes applied; fallback to degraded mode (skip non-critical checks); escalate to D1 if quality gap persists |

---

## 5. Plugins

| Plugin | Name | Type | Config | Version | Dependencies |
|--------|------|------|--------|---------|-------------|
| `PLUGIN-01` | `Forward_Engineer_Core` | core_engine | FastAPI 0.104.0, Pydantic v2, uvicorn, Python 3.11 | 1.0.0 | `fastapi>=0.104.0`, `pydantic>=2.0`, `uvicorn[standard]>=0.23.0` |
| `PLUGIN-02` | `FS_Generator` | code_generation | Multi-language scaffold generator, template engine, AST parser | 1.0.0 | `jinja2>=3.1.0`, `tree-sitter>=0.20.0`, `libcst>=1.0.0` |
| `PLUGIN-03` | `TDD_Framework` | test_framework | Language-agnostic TDD scaffold and test harness | 1.0.0 | `pytest>=7.4.0`, `hypothesis>=6.82.0`, `pytest-cov>=4.1.0` |
| `PLUGIN-04` | `PyTest_Plugin` | test_runner | Python test execution and coverage | 1.0.0 | `pytest>=7.4.0`, `pytest-asyncio>=0.21.0`, `pytest-mock>=3.11.0` |
| `PLUGIN-05` | `Jest_Plugin` | test_runner | TypeScript/JavaScript test execution | 1.0.0 | `jest>=29.6.0`, `@types/jest>=29.5.0`, `ts-jest>=29.1.0` |
| `PLUGIN-06` | `JUnit_Plugin` | test_runner | Java test execution and coverage | 1.0.0 | `junit>=5.10.0`, `jacoco>=0.8.10`, `maven>=3.9.0` |
| `PLUGIN-07` | `OpenAPI_Generator` | spec_generator | OpenAPI 3.1 spec generation and validation | 1.0.0 | `openapi-generator>=7.0.0`, `prance>=23.6.0`, `openapi-spec-validator>=0.6.0` |
| `PLUGIN-08` | `GraphQL_Tools` | api_tools | GraphQL schema generation and resolver scaffolding | 1.0.0 | `graphql>=16.8.0`, `strawberry-graphql>=0.204.0`, `graphene>=3.3.0` |
| `PLUGIN-09` | `gRPC_Tools` | api_tools | Protocol Buffers and gRPC service generation | 1.0.0 | `grpcio>=1.57.0`, `protobuf>=4.24.0`, `grpclib>=0.4.5` |
| `PLUGIN-10` | `OWASP_ZAP` | security_scanner | Dynamic security testing of generated APIs | 1.0.0 | `zaproxy>=0.0.0`, `docker>=24.0.0` |
| `PLUGIN-11` | `Bandit_Scanner` | sast_scanner | Python static security analysis | 1.0.0 | `bandit>=1.7.5`, `bandit[toml]>=1.7.5` |
| `PLUGIN-12` | `Semgrep_Scanner` | sast_scanner | Multi-language static security analysis | 1.0.0 | `semgrep>=1.37.0`, `docker>=24.0.0` |
| `PLUGIN-13` | `SQLAlchemy_Mapper` | orm_mapper | SQLAlchemy ORM model and migration generation | 1.0.0 | `sqlalchemy>=2.0.0`, `alembic>=1.12.0`, `psycopg2-binary>=2.9.0` |
| `PLUGIN-14` | `Prisma_Generator` | orm_mapper | Prisma schema and client generation | 1.0.0 | `prisma>=5.2.0`, `@prisma/client>=5.2.0` |
| `PLUGIN-15` | `TypeORM_Generator` | orm_mapper | TypeORM entity and migration generation | 1.0.0 | `typeorm>=0.3.17`, `typescript>=5.2.0`, `reflect-metadata>=0.1.13` |

---

## 6. Memory

### 6.1 STM — Active Generation Session Cache

```json
{
  "turn_id": "turn-arm01-20260628-001",
  "timestamp": "2026-06-28T02:00:00Z",
  "persona_id": "D9",
  "arm_id": "ARM-01",
  "spec_id": "spec-notification-service-001",
  "target_language": "python",
  "target_framework": "fastapi",
  "generation_status": "in_progress",
  "modules_generated": ["api/routes.py", "services/notification.py", "repositories/template.py"],
  "tests_generated": ["tests/test_notification_service.py"],
  "security_scan_status": "pending",
  "coverage_percent": 0.0,
  "code_quality_score": 0.0,
  "tags": ["fastapi", "notifications", "microservice"],
  "embedding": [0.12, -0.45, 0.89, ...],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 6.2 LTM — Code Pattern Database

```json
{
  "fact_id": "fact-20260628-001",
  "category": "code_pattern",
  "key": "fastapi_notification_service",
  "value": {
    "pattern_name": "FastAPI Notification Microservice",
    "language": "python",
    "framework": "fastapi",
    "modules": ["api", "services", "repositories", "models", "templates"],
    "endpoints_count": 8,
    "test_coverage": 87,
    "security_status": "pass",
    "code_quality_score": 0.94,
    "dependencies": ["fastapi", "sqlalchemy", "pydantic", "redis", "alembic"],
    "design_patterns": ["repository", "dependency_injection", "clean_architecture"]
  },
  "source": "ARM-01-CodeGenerator",
  "timestamp": "2026-06-28T02:15:00Z",
  "confidence": 0.97,
  "expiry": "2027-06-28T00:00:00Z",
  "spec_id": "spec-notification-service-001",
  "ledger_hash": "sha256:abc123..."
}
```

### 6.3 EM — Generation Session Record

```json
{
  "session_id": "session-20260628-001",
  "spec_id": "spec-notification-service-001",
  "persona_id": "D9",
  "arm_id": "ARM-01",
  "start_time": "2026-06-28T02:00:00Z",
  "end_time": "2026-06-28T02:45:00Z",
  "target_language": "python",
  "modules": ["api/routes.py", "services/notification.py", "repositories/template.py", "models/base.py"],
  "tests": ["tests/test_notification_service.py", "tests/test_routes.py"],
  "security_findings": [],
  "coverage_percent": 87.0,
  "code_quality_score": 0.94,
  "lines_of_code": 1247,
  "lines_of_tests": 1234,
  "embedding": [0.12, -0.45, 0.89, ...],
  "compression_ratio": 0.10,
  "ledger_hash": "sha256:abc123..."
}
```

---

## 7. Actuators

| Output | Format | Destination | Generation Trigger |
|--------|--------|-------------|-------------------|
| **Source Code Module** | Source files | Git repository / S3 / File system | Every spec ingestion |
| **Test Suite** | Test files | Git repository / CI pipeline | Every code generation |
| **OpenAPI Spec** | YAML/JSON | API registry / Documentation portal | Every API module generation |
| **Database Schema** | SQL + Migration scripts | DB migration repo | Every module with data layer |
| **Documentation** | Markdown README + ADRs | Documentation portal / Git repo | Every module generation |
| **Package Artifact** | Wheel / npm / JAR / crate / NuGet | Artifact registry | On demand / release trigger |
| **Ledger Entry** | Hash-chained record | P2 PostgreSQL | Every session completion |
| **Quality Report** | Markdown + JSON metrics | CI artifact / Dashboard | Every session completion |
| **IDE Payload** | LSP / ShellSage JSON | Developer IDE | Real-time generation |

### Actuator Output Schemas

```yaml
code_module_output:
  module_id: "UUID"
  spec_id: "UUID"
  files:
    - path: "string"
      content: "string (base64)"
      language: "enum [python, typescript, java, go, rust, csharp]"
      lines: "int"
      complexity: "float"
  dependencies:
    - name: "string"
      version_constraint: "string"
      dev_dependency: "boolean"
  entry_points:
    - name: "string"
      path: "string"
      description: "string"
  build_instructions: "string"
  run_instructions: "string"
```

---

## 8. Circuit Breaker

```yaml
circuit_breaker:
  name: "arm_01_cb"
  thresholds:
    consecutive_failures: 5
    failure_rate: 0.25
    slow_call_rate: 0.50
    slow_call_duration_ms: 60000
  states:
    - CLOSED: normal operation
    - OPEN: reject all invocations, return 503
    - HALF_OPEN: allow 1 test invocation after recovery_timeout
  recovery_timeout_ms: 30000
  half_open_max_calls: 1
  health_check_interval: 5000
  fallback:
    action: "return_stub_with_todo_comments"
    stub_template: "d9/fallback_stub.py"
    alert: "D5 SRE Commander + P1 The Router"
```

---

## 9. Error Handler

```yaml
error_handler:
  strategies:
    retry:
      enabled: true
      policy: "exponential_backoff"
      max_attempts: 3
      base_delay_ms: 1000
      max_delay_ms: 30000
      conditions: ["timeout", "transient_error", "rate_limit"]
    fallback:
      enabled: true
      action: "degrade_to_stub"
      stub_quality: "functional_skeleton_with_todo"
      conditions: ["persistent_failure", "circuit_open"]
    escalate:
      enabled: true
      target: "human_engineer"
      conditions: ["3_failed_retries", "security_critical", "architectural_ambiguity"]
      notify: ["D5", "G1", "P2"]
    circuit_break:
      enabled: true
      action: "stop_and_queue"
      queue: "d9_arm01_dlq"
      conditions: ["failure_rate > 25%", "consecutive_failures >= 5"]
    compensate:
      enabled: true
      action: "undo_partial_generation"
      cleanup: ["delete_stubs", "revert_git", "release_resources"]
      conditions: ["generation_aborted", "security_scan_failed"]
    log:
      enabled: true
      level: "error"
      destination: ["P2_ledger", "D5_monitoring", "EM_timeseries"]
      format: "structured_json"
      include_stack_trace: true
      include_context: true
```

---

## 10. Persona Delegation

| Condition | Delegation Target | Hook Contract | Payload | Escalation Condition | Handoff Protocol | Return Policy |
|-----------|-------------------|---------------|---------|---------------------|-----------------|--------------|
| Security-critical code generated | D2 Security Architect | `d9_to_d2_security_v1` | {generated_code, spec_id, security_requirements, target_language} | CVSS >= 7.0 found | Async webhook + priority queue | D2 returns security verdict; D9 applies fixes or generates patched version |
| Complex module with tests | D7 Test Automator | `d9_to_d7_compliance_v1` | {test_suite, spec_id, coverage_requirements, compliance_framework} | Coverage < 80% or compliance gap | API POST + callback URL | D7 returns compliance report; D9 regenerates tests if gaps found |
| New pattern or idiomatic solution | G3 The Synthesist | `d9_to_g3_knowledge_v1` | {code_pattern, language, framework, design_patterns, context} | Pattern novelty > 0.9 | Async message queue | G3 extracts pattern to knowledge base; D9 receives pattern ID for reuse |
| Coverage < threshold or quality gap | D1 Quality Engineer | `d9_to_d1_quality_v1` | {quality_metrics, spec_id, coverage, complexity, lint_results} | Quality score < 0.7 | API POST + 24h SLA | D1 returns Six Sigma analysis; D9 applies recommended improvements |
| Intent classification ambiguity | P1 The Router | `d9_to_p1_intent_v1` | {spec_content, ambiguity_score, candidate_intents} | Confidence < 0.8 | Sync API call | P1 returns clarified intent; D9 routes to correct arm or delegates to other persona |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Engineering Critical
**Next Review:** 2026-07-28
