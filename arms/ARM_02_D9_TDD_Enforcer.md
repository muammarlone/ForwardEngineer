# ARM-02 — TDD Enforcer
## Primary Agentic Arm | Persona D9 — The Forward Engineer

**Arm ID:** `ARM-02`
**Classification:** Primary — Hot Path
**Status:** Draft
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Persona:** `PERSONA_D9_The_Forward_Engineer.md`

---

## 1. Identity

```yaml
arm_identity:
  id: ARM-02
  name: "TDD Enforcer"
  persona_id: D9
  version: "1.0.0"
  purpose: >
    Enforce test-driven development across all generated code. Every function has a unit test.
    Every module has integration tests. Every system has E2E tests. Generate property-based tests
    with Hypothesis/fast-check. Generate contract tests with Pact. Optimize coverage to >80%.
    Validate test quality (mutation score, flaky test detection, deterministic execution).
```

---

## 2. Sensors

| Sensor ID | Name | Trigger | Filter | Arm Action | Handler Module |
|-----------|------|---------|--------|------------|---------------|
| `SENS-02-A` | `code_generation_sensor` | ARM-01 completes code generation | `tests_required=true` in output_scope | Generate full test suite for generated module | `sensors.code_generation_handler` |
| `SENS-02-B` | `ci_test_failure_sensor` | CI pipeline reports test failure | Repository matches D9-managed code | Analyze failure, regenerate test or fix implementation | `sensors.test_failure_handler` |
| `SENS-02-C` | `coverage_threshold_sensor` | Coverage report shows < 80% | Module has `d9_managed=true` flag | Generate additional tests to close coverage gaps | `sensors.coverage_handler` |
| `SENS-02-D` | `api_test_sensor` | ARM-03 completes API design | All API endpoints need contract tests | Generate Pact/contract tests for API endpoints | `sensors.api_test_handler` |
| `SENS-02-E` | `scheduled_regression_sensor` | Cron: `0 1 * * *` UTC | All D9-managed repositories | Run full regression suite, flag flaky tests | `sensors.regression_handler` |
| `SENS-02-F` | `manual_test_request_sensor` | API POST `/v1/engineering/tdd` | Valid JWT + RBAC `forwardengineer:test` | Generate TDD scaffold for user-provided spec | `sensors.manual_test_handler` |
| `SENS-02-G` | `mutation_test_sensor` | Mutation score < 60% | Module has `d9_managed=true` flag | Generate mutation-resistant tests | `sensors.mutation_handler` |
| `SENS-02-H` | `property_test_sensor` | Complex business logic detected | Functions with >3 branches or >2 loops | Generate property-based tests with Hypothesis | `sensors.property_test_handler` |

### Sensor Event Schemas

```yaml
tdd_sensor_event:
  spec_id: "UUID"
  module_id: "UUID"
  target_language: "enum [python, typescript, java, go, rust, csharp]"
  test_depth:
    - unit: "boolean"
    - integration: "boolean"
    - e2e: "boolean"
    - property_based: "boolean"
    - contract: "boolean"
  coverage_target: "float (default: 80.0)"
  mutation_target: "float (default: 60.0)"
  existing_tests: "array[string] (optional — paths to existing test files)"
  code_under_test: "array[string] (paths to source files)"
  dependencies: "array[string]"
  priority: "enum [p0, p1, p2, p3]"
```

---

## 3. Tools

| Tool ID | Name | Description | Input Schema | Output Schema | Timeout | Retry | Permissions | Error Handling |
|---------|------|-------------|-------------|-------------|---------|-------|-------------|---------------|
| `TOOL-02` | `TDD_Scaffold` | Generate test scaffold with failing tests and implementation stubs | `d9/tools/tdd_scaffold_input.json` | `d9/tools/tdd_scaffold_output.json` | 300s | 3× exponential | `forwardengineer:test` | Fallback: empty test file with skipped markers |
| `TOOL-03` | `TestRunner` | Execute test suite across languages (pytest, Jest, JUnit, Go test, cargo test) | `d9/tools/test_runner_input.json` | `d9/tools/test_runner_output.json` | 300s | 2× exponential | `forwardengineer:execute` | Fallback: manual test command list |
| `TOOL-04` | `CoverageAnalyzer` | Compute and optimize test coverage (line, branch, condition, path) | `d9/tools/coverage_input.json` | `d9/tools/coverage_output.json` | 120s | 2× exponential | `forwardengineer:analyze` | Fallback: coverage report with warnings |
| `TOOL-07` | `Security_Scanner` | SAST scan of test code (no secrets in tests, no vulnerable mocks) | `d9/tools/security_scan_input.json` | `d9/tools/security_scan_output.json` | 300s | 2× exponential | `forwardengineer:scan` | Fallback: manual review flag |
| `TOOL-09` | `CWE_Detector` | Detect CWE patterns in test fixtures and mock data | `d9/tools/cwe_detect_input.json` | `d9/tools/cwe_detect_output.json` | 180s | 2× exponential | `forwardengineer:detect` | Fallback: CWE warning list |
| `TOOL-13` | `Database_Modeler` | Generate test database fixtures and seed data | `d9/tools/db_model_input.json` | `d9/tools/db_model_output.json` | 180s | 3× exponential | `forwardengineer:model` | Fallback: in-memory SQLite fixtures |
| `TOOL-15` | `Refactoring_Engine` | Refactor tests for readability, speed, and determinism | `d9/tools/refactor_input.json` | `d9/tools/refactor_output.json` | 600s | 3× exponential | `forwardengineer:refactor` | Fallback: test improvement suggestions |

### Additional Test-Specific Tool References

| Tool ID | Name | Description | Input Schema | Output Schema | Timeout | Retry | Permissions | Error Handling |
|---------|------|-------------|-------------|-------------|---------|-------|-------------|---------------|
| `TOOL-16` | `Property_Test_Generator` | Generate Hypothesis/fast-check property-based tests | `d9/tools/property_test_input.json` | `d9/tools/property_test_output.json` | 180s | 2× exponential | `forwardengineer:property` | Fallback: example-based tests |
| `TOOL-17` | `Contract_Test_Generator` | Generate Pact/contract tests for API endpoints | `d9/tools/contract_test_input.json` | `d9/tools/contract_test_output.json` | 180s | 2× exponential | `forwardengineer:contract` | Fallback: integration test stubs |
| `TOOL-18` | `Mutation_Test_Engine` | Run mutation testing and generate mutation-resistant tests | `d9/tools/mutation_input.json` | `d9/tools/mutation_output.json` | 600s | 2× exponential | `forwardengineer:mutation` | Fallback: coverage analysis only |
| `TOOL-19` | `Flaky_Test_Detector` | Detect non-deterministic tests with statistical analysis | `d9/tools/flaky_detect_input.json` | `d9/tools/flaky_detect_output.json` | 300s | 2× exponential | `forwardengineer:detect` | Fallback: manual test review flag |
| `TOOL-20` | `Benchmark_Generator` | Generate performance benchmarks and regression tests | `d9/tools/benchmark_input.json` | `d9/tools/benchmark_output.json` | 120s | 2× exponential | `forwardengineer:benchmark` | Fallback: manual benchmark guide |

---

## 4. Skills

| Skill | Name | Description | Steps | Validation | Error Handling |
|-------|------|-------------|-------|------------|---------------|
| `SKILL-02` | `TDD_Enforcement` | Enforce test-driven development with comprehensive test coverage | 1. Analyze code under test (AST parsing). 2. Identify testable units (functions, classes, endpoints). 3. Generate failing tests from requirements/contracts. 4. Generate implementation stubs. 5. Run tests (expect fail). 6. Implement or fix code to pass tests. 7. Run tests (expect pass). 8. Generate property-based tests for edge cases. 9. Generate contract tests for APIs. 10. Optimize coverage to target. 11. Run mutation testing. 12. Detect and fix flaky tests. | Test coverage >= target; all tests pass; mutation score >= target; zero flaky tests; deterministic execution < 5s per test file | Regenerate failing tests; fallback to simpler test scope; escalate to D7 if coverage unattainable |
| `SKILL-08` | `Code_Review` | Review test code for quality, anti-patterns, and security | 1. Parse test files into AST. 2. Check for test anti-patterns (sleep, random without seed, shared mutable state). 3. Check for secrets in test fixtures. 4. Verify mock boundaries. 5. Check assertion quality (not just `assertTrue(True)`). 6. Verify test independence. 7. Generate review report. | No secrets in tests; no sleep statements; all mocks verified; assertions are meaningful; tests are independent | Auto-fix anti-patterns; flag secrets for D2 review; escalate architectural test issues |
| `SKILL-10` | `Quality_Check` | Validate test suite quality with coverage, mutation, and performance gates | 1. Run full test suite. 2. Compute line/branch/condition coverage. 3. Run mutation tests. 4. Detect flaky tests (10 runs). 5. Benchmark test execution time. 6. Generate quality scorecard. 7. Pass/fail verdict. | Coverage >= 80%; mutation >= 60%; flaky = 0; avg test duration < 100ms; suite completes < 5 min | Retry with additional tests; fallback to manual test list; escalate to D1/D7 if quality gap persists |

---

## 5. Plugins

| Plugin | Name | Type | Config | Version | Dependencies |
|--------|------|------|--------|---------|-------------|
| `PLUGIN-03` | `TDD_Framework` | test_framework | Language-agnostic TDD scaffold and test harness | 1.0.0 | `pytest>=7.4.0`, `hypothesis>=6.82.0`, `pytest-cov>=4.1.0` |
| `PLUGIN-04` | `PyTest_Plugin` | test_runner | Python test execution and coverage | 1.0.0 | `pytest>=7.4.0`, `pytest-asyncio>=0.21.0`, `pytest-mock>=3.11.0`, `pytest-xdist>=3.3.0` |
| `PLUGIN-05` | `Jest_Plugin` | test_runner | TypeScript/JavaScript test execution | 1.0.0 | `jest>=29.6.0`, `@types/jest>=29.5.0`, `ts-jest>=29.1.0`, `jest-coverage-threshold>=29.6.0` |
| `PLUGIN-06` | `JUnit_Plugin` | test_runner | Java test execution and coverage | 1.0.0 | `junit>=5.10.0`, `jacoco>=0.8.10`, `maven>=3.9.0`, `gradle>=8.3.0` |
| `PLUGIN-11` | `Bandit_Scanner` | sast_scanner | Python static security analysis of test code | 1.0.0 | `bandit>=1.7.5`, `bandit[toml]>=1.7.5` |
| `PLUGIN-12` | `Semgrep_Scanner` | sast_scanner | Multi-language static security analysis of test code | 1.0.0 | `semgrep>=1.37.0`, `docker>=24.0.0` |

---

## 6. Memory

### 6.1 STM — Active Test Session Cache

```json
{
  "turn_id": "turn-arm02-20260628-001",
  "timestamp": "2026-06-28T02:00:00Z",
  "persona_id": "D9",
  "arm_id": "ARM-02",
  "module_id": "module-notification-service-001",
  "test_session_status": "in_progress",
  "tests_generated": ["tests/test_notification_service.py", "tests/test_routes.py"],
  "tests_executed": ["tests/test_notification_service.py"],
  "tests_passed": 42,
  "tests_failed": 3,
  "coverage_line": 87.0,
  "coverage_branch": 82.0,
  "coverage_condition": 78.0,
  "mutation_score": 64.0,
  "flaky_tests": [],
  "execution_time_ms": 4500,
  "tags": ["pytest", "fastapi", "notifications"],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 6.2 LTM — Test Pattern Database

```json
{
  "fact_id": "fact-20260628-002",
  "category": "test_pattern",
  "key": "fastapi_notification_service_tests",
  "value": {
    "pattern_name": "FastAPI Notification Service Test Suite",
    "language": "python",
    "framework": "pytest",
    "test_count": 72,
    "unit_tests": 47,
    "integration_tests": 12,
    "e2e_tests": 8,
    "property_tests": 5,
    "coverage_line": 87,
    "coverage_branch": 82,
    "mutation_score": 64,
    "test_patterns": ["fixture_factory", "parametrize", "mock_external_services", "async_test_client"],
    "common_edge_cases": ["empty_recipient_list", "max_template_size", "concurrent_send", "retry_exhaustion"]
  },
  "source": "ARM-02-TDD_Enforcer",
  "timestamp": "2026-06-28T02:15:00Z",
  "confidence": 0.95,
  "expiry": "2027-06-28T00:00:00Z",
  "module_id": "module-notification-service-001",
  "ledger_hash": "sha256:def456..."
}
```

### 6.3 EM — Test Session Record

```json
{
  "session_id": "session-20260628-002",
  "module_id": "module-notification-service-001",
  "persona_id": "D9",
  "arm_id": "ARM-02",
  "start_time": "2026-06-28T02:00:00Z",
  "end_time": "2026-06-28T02:15:00Z",
  "test_types": ["unit", "integration", "e2e", "property"],
  "test_results": {
    "total": 72,
    "passed": 72,
    "failed": 0,
    "skipped": 0,
    "flaky": 0
  },
  "coverage": {
    "line": 87.0,
    "branch": 82.0,
    "condition": 78.0,
    "path": 65.0
  },
  "mutation_score": 64.0,
  "execution_time_ms": 4500,
  "embedding": [0.34, -0.12, 0.77, ...],
  "compression_ratio": 0.10,
  "ledger_hash": "sha256:def456..."
}
```

---

## 7. Actuators

| Output | Format | Destination | Generation Trigger |
|--------|--------|-------------|-------------------|
| **Test Suite** | Test files (pytest, Jest, JUnit, Go test, cargo test) | Git repository / CI pipeline | Every code generation or test request |
| **Coverage Report** | HTML + JSON + XML (Cobertura, lcov) | CI artifact / Dashboard | Every test execution |
| **Mutation Report** | HTML + JSON | CI artifact / Dashboard | Every mutation test run |
| **Flaky Test Report** | Markdown + JSON | Developer notification / Git issue | When flaky tests detected |
| **TDD Scaffold** | Test files + Implementation stubs | Developer IDE / Git branch | On TDD scaffold request |
| **Contract Test Spec** | Pact JSON | Pact broker / CI pipeline | Every API endpoint test |
| **Property Test Suite** | Hypothesis/fast-check files | Git repository / CI pipeline | When complex logic detected |
| **Benchmark Suite** | Benchmark files + results | CI artifact / Performance dashboard | On performance-critical module |
| **Quality Scorecard** | Markdown + JSON | CI artifact / Dashboard | Every test session completion |
| **Ledger Entry** | Hash-chained record | P2 PostgreSQL | Every session completion |

---

## 8. Circuit Breaker

```yaml
circuit_breaker:
  name: "arm_02_cb"
  thresholds:
    consecutive_failures: 5
    failure_rate: 0.25
    slow_call_rate: 0.50
    slow_call_duration_ms: 300000
  states:
    - CLOSED: normal operation
    - OPEN: reject all invocations, return 503
    - HALF_OPEN: allow 1 test invocation after recovery_timeout
  recovery_timeout_ms: 30000
  half_open_max_calls: 1
  health_check_interval: 5000
  fallback:
    action: "return_manual_test_guide"
    guide_template: "d9/fallback_test_guide.md"
    alert: "D5 SRE Commander + D7 Test Automator"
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
      conditions: ["timeout", "transient_error", "test_dependency_unavailable"]
    fallback:
      enabled: true
      action: "degrade_to_manual_test_guide"
      guide_quality: "comprehensive_test_plan_with_examples"
      conditions: ["persistent_failure", "circuit_open"]
    escalate:
      enabled: true
      target: "D7 Test Automator"
      conditions: ["3_failed_retries", "coverage_unattainable", "mutation_score_critical"]
      notify: ["D5", "D1", "P2"]
    circuit_break:
      enabled: true
      action: "stop_and_queue"
      queue: "d9_arm02_dlq"
      conditions: ["failure_rate > 25%", "consecutive_failures >= 5"]
    compensate:
      enabled: true
      action: "revert_test_changes"
      cleanup: ["delete_generated_tests", "restore_original_tests", "release_ci_resources"]
      conditions: ["test_generation_aborted", "ci_pipeline_broken"]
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
| Coverage < 80% after 3 attempts | D7 Test Automator | `d9_to_d7_compliance_v1` | {test_suite, coverage_gap, module_id, target_language} | Coverage gap > 30% | Async webhook + priority queue | D7 returns compliance strategy; D9 regenerates tests per strategy |
| Quality score < 0.7 | D1 Quality Engineer | `d9_to_d1_quality_v1` | {test_metrics, module_id, complexity, mutation_score, flaky_count} | Mutation score < 40% or >5 flaky tests | API POST + 24h SLA | D1 returns Six Sigma analysis; D9 applies recommended test improvements |
| Security issue in test fixtures | D2 Security Architect | `d9_to_d2_security_v1` | {test_fixtures, secrets_detected, mock_boundaries, module_id} | Secrets detected or unsafe mocking | Sync API + 2h SLA | D2 returns security review; D9 sanitizes fixtures and regenerates |
| New testing pattern discovered | G3 The Synthesist | `d9_to_g3_knowledge_v1` | {test_pattern, language, testing_framework, edge_cases, context} | Pattern novelty > 0.9 | Async message queue | G3 extracts pattern to knowledge base; D9 receives pattern ID for reuse |
| Compliance framework gap | D7 Test Automator | `d9_to_d7_compliance_v1` | {compliance_framework, test_evidence, gap_description, module_id} | Framework = SOX, HIPAA, PCI-DSS | API POST + 48h SLA | D7 returns compliance validation; D9 generates missing evidence |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Engineering Critical
**Next Review:** 2026-07-28
