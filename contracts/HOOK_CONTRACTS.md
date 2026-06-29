# HOOK_CONTRACTS.md
## Persona D9 — The Forward Engineer | Cross-Persona Hook Contracts

**Version:** 1.0.0
**Status:** Draft
**Date:** 2026-06-28
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Master Strategy:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\skills-hooks-plugins-strategy\STRATEGY.md`
**Security Architecture Mapping:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\skills-hooks-plugins-strategy\INITIATIVE_03_SHELLSAGE_AUGMENTATION.md`
**Governance Nexus Mapping:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\skills-hooks-plugins-strategy\INITIATIVE_07_GOVERNANCENEXUS_AUGMENTATION.md`

---

## 1. Hook Architecture

Hooks are **typed, versioned, event-driven integration contracts** that define how D9 The Forward Engineer delegates findings, escalates risks, and coordinates with other personas and initiatives. Every hook is:
- **Idempotent**: Same payload fired twice produces identical ledger entries
- **Observable**: Every fire is logged to P2 with Ed25519 signing
- **Recoverable**: Failed hooks queue to dead-letter with retry policy
- **Privacy-aware**: Code and specs redacted per memory layer rules

```mermaid
graph LR
    subgraph Hooks["🔗 D9 Hook Contracts — 5 Hooks"]
        H1[d9_to_d2_security_v1]
        H2[d9_to_d7_compliance_v1]
        H3[d9_to_g3_knowledge_v1]
        H4[d9_to_d1_quality_v1]
        H5[d9_to_p1_intent_v1]
    end

    D9 --> H1 --> D2["🔧 D2 Security Architect"]
    D9 --> H2 --> D7["🧪 D7 Test Automator"]
    D9 --> H3 --> G3["📚 G3 The Synthesist"]
    D9 --> H4 --> D1["📊 D1 Quality Engineer"]
    D9 --> H5 --> P1["🎯 P1 The Router"]
```

---

## 2. Hook Contract: `d9_to_d2_security_v1`

### 2.1 Contract Header

```yaml
hook:
  id: "d9_to_d2_security_v1"
  name: "D9 Generated Code → D2 Security Architect Review"
  version: "1.0.0"
  type: "persona_delegation"
  status: "active"
  owner: "D9 The Forward Engineer"
  consumer: "D2 The Security Architect"
  classification: "internal_security"
```

### 2.2 Trigger

```yaml
trigger:
  condition: "ARM-01 generates security-critical code OR ARM-04 finds vulnerability OR CVSS >= 7.0 detected OR CWE pattern found OR authn/authz implementation required OR cryptography implementation required"
  event_type: "security_review_required"
  source_arms: ["ARM-01", "ARM-04"]
  debounce:
    window_ms: 300000
    max_batch_size: 50
    key: "module_id"
  filter: "security_scan_status IN ['warn', 'fail'] OR security_requirements.authn_required = true OR security_requirements.encryption_required = true"
```

### 2.3 Participants

```yaml
participants:
  - id: "D9"
    role: "producer"
    type: "persona"
    required: true
  - id: "D2"
    role: "consumer"
    type: "persona"
    required: true
  - id: "P2"
    role: "ledger"
    type: "persona"
    required: true
  - id: "P3"
    role: "verifier"
    type: "persona"
    required: false
  - id: "Bandit"
    role: "orchestrator"
    type: "plugin"
    required: false
    condition: "finding.language == 'python'"
  - id: "Semgrep"
    role: "orchestrator"
    type: "plugin"
    required: false
    condition: "finding.language IN ['python', 'typescript', 'java', 'go']"
```

### 2.4 Input Schema (D9 → D2)

```yaml
input_schema:
  schema_id: "d9_to_d2_security_v1.input"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - trigger_timestamp: "ISO 8601"
    - session_id: "UUID"
    - module_id: "string"
    - target_language: "enum [python, typescript, java, go, rust, csharp]"
    - generated_code:
        - file_path: "string"
          language: "string"
          lines: "int"
          complexity: "float"
          security_relevant: "boolean"
    - security_findings:
        - finding_id: "UUID"
          severity: "enum [critical, high, medium, low, info]"
          cvss_score: "float 0.0-10.0"
          cvss_vector: "string"
          cwe_id: "string (nullable)"
          cve_id: "string (nullable)"
          title: "string"
          description: "string"
          file_path: "string"
          line_number: "int"
          fix_suggestion: "string"
          arm_id: "string"
          tool_id: "string"
          confidence: "float 0.0-1.0"
    - security_requirements:
        - owasp_level: "enum [top10, asvs_level1, asvs_level2, asvs_level3]"
        - cwe_categories: "array[string]"
        - compliance_framework: "enum [soc2, iso27001, gdpr, hipaa, pci_dss]"
        - authn_required: "boolean"
        - authz_required: "boolean"
        - encryption_required: "boolean"
    - d9_priority: "enum [p0, p1, p2, p3]"
    - d9_rationale: "string"
  optional_fields:
    - owasp_compliance_score: "float 0.0-1.0"
    - cwe_coverage: "float 0.0-1.0"
    - dependency_vulns: "int"
    - secrets_found: "int"
    - estimated_remediation_effort_hours: "float"
    - similar_findings_count: "int"
```

### 2.5 Output Schema (D2 → D9)

```yaml
output_schema:
  schema_id: "d9_to_d2_security_v1.output"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - response_timestamp: "ISO 8601"
    - session_id: "UUID"
    - remediation_plan_id: "UUID"
    - status: "enum [accepted, partially_accepted, rejected, needs_clarification]"
    - remediations:
        - finding_id: "UUID"
          remediation_id: "UUID"
          type: "enum [code_fix, config_change, architecture_change, process_change, compensating_control]"
          description: "string"
          implementation_steps: ["string"]
          estimated_effort_hours: "float"
          owner: "string (team or persona)"
          due_date: "ISO 8601"
          verification_method: "string"
    - d2_rationale: "string"
    - next_review_date: "ISO 8601"
  optional_fields:
    - rejected_findings:
        - finding_id: "UUID"
          reason: "string"
          suggested_research: "string"
    - additional_findings: ["object"]
    - escalation_to_g1: "boolean"
    - ledger_hash: "string"
```

### 2.6 Data Transform

```yaml
transform:
  input_to_output:
    - "cvss_score >= 7.0 → remediation.type = code_fix OR architecture_change"
    - "cwe_id != null → lookup D2 CWE remediation knowledge base → auto-populate implementation_steps"
    - "security_requirements.encryption_required = true → remediation.type = code_fix + config_change"
    - "d9_priority = p0 → remediation.due_date = trigger_timestamp + 24 hours"
    - "d9_priority = p1 → remediation.due_date = trigger_timestamp + 72 hours"
    - "secrets_found > 0 → add process_change to remediations (secret management policy)"
```

### 2.7 Quality & SLA

```yaml
quality:
  timeout_ms: 300000
  processing_sla: 86400000
  retry:
    policy: "exponential_backoff"
    max_attempts: 5
    base_delay_ms: 1000
    max_delay_ms: 30000
  circuit_breaker:
    threshold: 3
    fallback: "enqueue_to_dlq + alert D5 + notify G1"
  batching:
    enabled: true
    max_batch_size: 50
    max_wait_ms: 300000
```

### 2.8 Compliance & Audit

```yaml
compliance:
  audit_level: "full_payload"
  required_signatures: ["D9", "D2", "P2"]
  pii_handling: "code_snippets_redacted_if_contain_secrets"
  retention_days: 2555
  encryption: "AES-256-GCM for payload at rest; TLS 1.3 for payload in transit"
```

### 2.9 Error Handling

```yaml
error_handling:
  d2_unavailable:
    - retry: 5× exponential backoff
    - fallback: "enqueue to DLQ; alert D5; notify G1"
  d2_rejects_finding:
    - action: "flag for P3 verification"
    - fallback: "if P3 confirms finding, escalate to G1 binding"
  d2_requests_clarification:
    - action: "D9 arm re-executes with expanded security context or additional evidence"
    - timeout: "48 hours for D9 response"
  ledger_failure:
    - action: "abort hook; alert P2 + D5 + G1"
    - fallback: "no delegation without ledger entry"
```

---

## 3. Hook Contract: `d9_to_d7_compliance_v1`

### 3.1 Contract Header

```yaml
hook:
  id: "d9_to_d7_compliance_v1"
  name: "D9 Test Suite → D7 Test Automator Compliance Validation"
  version: "1.0.0"
  type: "persona_delegation"
  status: "active"
  owner: "D9 The Forward Engineer"
  consumer: "D7 Test Automator"
  classification: "internal_compliance"
```

### 3.2 Trigger

```yaml
trigger:
  condition: "ARM-02 generates test suite OR test coverage < 80% OR compliance framework requires validation OR D7 requests compliance evidence"
  event_type: "compliance_validation_required"
  source_arms: ["ARM-01", "ARM-02"]
  debounce:
    window_ms: 300000
    max_batch_size: 30
    key: "module_id"
  filter: "test_suite_generated = true OR coverage_percent < 80 OR compliance_framework != null"
```

### 3.3 Participants

```yaml
participants:
  - id: "D9"
    role: "producer"
    type: "persona"
    required: true
  - id: "D7"
    role: "consumer"
    type: "persona"
    required: true
  - id: "P2"
    role: "ledger"
    type: "persona"
    required: true
  - id: "P3"
    role: "verifier"
    type: "persona"
    required: false
  - id: "Playwright"
    role: "orchestrator"
    type: "plugin"
    required: false
    condition: "e2e_tests_generated = true"
  - id: "Temporal"
    role: "orchestrator"
    type: "plugin"
    required: false
    condition: "compliance_framework IN [sox, pci_dss, hipaa]"
```

### 3.4 Input Schema (D9 → D7)

```yaml
input_schema:
  schema_id: "d9_to_d7_compliance_v1.input"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - trigger_timestamp: "ISO 8601"
    - session_id: "UUID"
    - module_id: "string"
    - test_suite:
        - test_files: ["string"]
        - test_framework: "enum [pytest, jest, junit, go_test, cargo_test, xunit]"
        - test_count: "int"
        - unit_tests: "int"
        - integration_tests: "int"
        - e2e_tests: "int"
        - property_tests: "int"
        - contract_tests: "int"
    - test_results:
        - total: "int"
        - passed: "int"
        - failed: "int"
        - skipped: "int"
        - flaky: "int"
    - coverage:
        - line: "float"
        - branch: "float"
        - condition: "float"
        - path: "float"
    - mutation_score: "float"
    - compliance_framework: "enum [soc2, iso27001, gdpr, hipaa, pci_dss, none]"
    - d9_priority: "enum [p0, p1, p2, p3]"
  optional_fields:
    - code_under_test: ["string"]
    - security_scan_results: "object"
    - performance_benchmarks: "object"
    - previous_compliance_reports: ["UUID"]
```

### 3.5 Output Schema (D7 → D9)

```yaml
output_schema:
  schema_id: "d9_to_d7_compliance_v1.output"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - response_timestamp: "ISO 8601"
    - session_id: "UUID"
    - compliance_report_id: "UUID"
    - status: "enum [compliant, non_compliant, partially_compliant, needs_evidence]"
    - findings:
        - category: "string"
          severity: "enum [critical, high, medium, low]"
          description: "string"
          requirement: "string"
          evidence_required: "string"
          remediation: "string"
    - coverage_verdict: "enum [pass, fail]"
    - test_quality_verdict: "enum [pass, fail]"
    - d7_rationale: "string"
    - next_review_date: "ISO 8601"
  optional_fields:
    - additional_tests_required: ["string"]
    - evidence_gap_count: "int"
    - escalation_to_g1: "boolean"
    - ledger_hash: "string"
```

### 3.6 Data Transform

```yaml
transform:
  input_to_output:
    - "coverage.line < 80 → coverage_verdict = fail, additional_tests_required = [gap_analysis]"
    - "mutation_score < 60 → test_quality_verdict = fail, additional_tests_required = [mutation_resistant_tests]"
    - "compliance_framework = pci_dss → evidence_required = [access_logs, encryption_audit, penetration_test]"
    - "flaky > 0 → findings += {category: 'test_reliability', severity: 'medium'}"
    - "d9_priority = p0 → next_review_date = trigger_timestamp + 24 hours"
```

### 3.7 Quality & SLA

```yaml
quality:
  timeout_ms: 300000
  processing_sla: 172800000
  retry:
    policy: "exponential_backoff"
    max_attempts: 5
    base_delay_ms: 1000
    max_delay_ms: 30000
  circuit_breaker:
    threshold: 3
    fallback: "enqueue_to_dlq + alert D5 + notify G1"
```

### 3.8 Compliance & Audit

```yaml
compliance:
  audit_level: "full_payload"
  required_signatures: ["D9", "D7", "P2"]
  pii_handling: "test_fixtures_redacted_if_contain_pii"
  retention_days: 2555
  encryption: "AES-256-GCM + TLS 1.3"
```

### 3.9 Error Handling

```yaml
error_handling:
  d7_unavailable:
    - retry: 5× exponential backoff
    - fallback: "enqueue to DLQ; alert D5; notify G1"
  d7_needs_evidence:
    - action: "D9 regenerates missing tests or collects evidence"
    - timeout: "72 hours for D9 response"
  ledger_failure:
    - action: "abort hook; alert P2 + D5 + G1"
    - fallback: "no delegation without ledger entry"
```

---

## 4. Hook Contract: `d9_to_g3_knowledge_v1`

### 4.1 Contract Header

```yaml
hook:
  id: "d9_to_g3_knowledge_v1"
  name: "D9 Code Patterns → G3 Synthesist Knowledge Base"
  version: "1.0.0"
  type: "persona_delegation"
  status: "active"
  owner: "D9 The Forward Engineer"
  consumer: "G3 The Synthesist"
  classification: "internal_knowledge"
```

### 4.2 Trigger

```yaml
trigger:
  condition: "ARM-01 generates novel pattern OR ARM-03 designs new API pattern OR pattern novelty > 0.9 OR G3 requests pattern extraction"
  event_type: "knowledge_extraction"
  source_arms: ["ARM-01", "ARM-03"]
  debounce:
    window_ms: 600000
    max_batch_size: 20
    key: "pattern_key"
  filter: "code_quality_score > 0.9 AND security_scan_status = 'pass' AND coverage_percent > 80"
```

### 4.3 Participants

```yaml
participants:
  - id: "D9"
    role: "producer"
    type: "persona"
    required: true
  - id: "G3"
    role: "consumer"
    type: "persona"
    required: true
  - id: "P2"
    role: "ledger"
    type: "persona"
    required: true
  - id: "P3"
    role: "verifier"
    type: "persona"
    required: false
  - id: "Neo4j"
    role: "orchestrator"
    type: "plugin"
    required: true
  - id: "LangChain"
    role: "orchestrator"
    type: "plugin"
    required: false
```

### 4.4 Input Schema (D9 → G3)

```yaml
input_schema:
  schema_id: "d9_to_g3_knowledge_v1.input"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - trigger_timestamp: "ISO 8601"
    - session_id: "UUID"
    - pattern_key: "string"
    - pattern_type: "enum [code_pattern, api_pattern, security_pattern, test_pattern, schema_pattern]"
    - pattern_summary:
        - name: "string"
        - description: "string"
        - language: "enum [python, typescript, java, go, rust, csharp]"
        - framework: "string"
        - design_patterns: ["string"]
        - modules: ["string"]
    - quality_metrics:
        - code_quality_score: "float"
        - coverage_percent: "float"
        - security_score: "float"
        - complexity_avg: "float"
    - context:
        - domain: "string"
        - spec_id: "UUID"
        - module_id: "string"
        - use_case: "string"
    - d9_confidence: "float 0.0-1.0"
  optional_fields:
    - related_patterns: ["string"]
    - anti_patterns_avoided: ["string"]
    - dependencies: ["string"]
```

### 4.5 Output Schema (G3 → D9)

```yaml
output_schema:
  schema_id: "d9_to_g3_knowledge_v1.output"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - response_timestamp: "ISO 8601"
    - session_id: "UUID"
    - pattern_id: "UUID"
    - status: "enum [accepted, rejected, needs_refinement]"
    - knowledge_graph_entry:
        - node_id: "string"
        - relationships: ["string"]
        - category: "string"
    - g3_rationale: "string"
    - reuse_recommendations:
        - contexts: ["string"]
        - variations: ["string"]
  optional_fields:
    - similar_patterns: ["UUID"]
    - refinement_suggestions: ["string"]
    - ledger_hash: "string"
```

### 4.6 Data Transform

```yaml
transform:
  input_to_output:
    - "pattern_type = code_pattern → knowledge_graph_entry.category = 'engineering_pattern'"
    - "pattern_type = api_pattern → knowledge_graph_entry.category = 'api_design_pattern'"
    - "security_score > 0.95 → reuse_recommendations.contexts += 'security_critical'"
    - "coverage_percent > 90 → reuse_recommendations.contexts += 'production_ready'"
    - "g3_confidence < 0.8 → status = needs_refinement"
```

### 4.7 Quality & SLA

```yaml
quality:
  timeout_ms: 300000
  processing_sla: 604800000
  retry:
    policy: "exponential_backoff"
    max_attempts: 3
    base_delay_ms: 1000
    max_delay_ms: 30000
  circuit_breaker:
    threshold: 3
    fallback: "queue to knowledge backlog + alert D5"
```

### 4.8 Compliance & Audit

```yaml
compliance:
  audit_level: "metadata"
  required_signatures: ["D9", "G3", "P2"]
  pii_handling: "no code in payload; only patterns and metrics"
  retention_days: 1825
  encryption: "AES-256-GCM + TLS 1.3"
```

### 4.9 Error Handling

```yaml
error_handling:
  g3_unavailable:
    - retry: 3× exponential backoff
    - fallback: "queue to knowledge backlog; retry on next G3 availability"
  g3_rejects_pattern:
    - action: "flag for refinement; if 3 rejections, archive pattern"
    - fallback: "pattern remains in D9 LTM only"
  ledger_failure:
    - action: "abort hook; alert P2 + D5"
    - fallback: "no knowledge extraction without ledger entry"
```

---

## 5. Hook Contract: `d9_to_d1_quality_v1`

### 5.1 Contract Header

```yaml
hook:
  id: "d9_to_d1_quality_v1"
  name: "D9 Code Quality → D1 Quality Engineer Six Sigma Analysis"
  version: "1.0.0"
  type: "persona_delegation"
  status: "active"
  owner: "D9 The Forward Engineer"
  consumer: "D1 Quality Engineer"
  classification: "internal_quality"
```

### 5.2 Trigger

```yaml
trigger:
  condition: "Coverage < 80% OR quality score < 0.7 OR complexity > 10 OR mutation score < 60% OR flaky tests > 0 OR D1 requests quality audit"
  event_type: "quality_analysis_required"
  source_arms: ["ARM-01", "ARM-02"]
  debounce:
    window_ms: 600000
    max_batch_size: 20
    key: "module_id"
  filter: "code_quality_score < 0.7 OR coverage_percent < 80 OR mutation_score < 60 OR flaky_count > 0"
```

### 5.3 Participants

```yaml
participants:
  - id: "D9"
    role: "producer"
    type: "persona"
    required: true
  - id: "D1"
    role: "consumer"
    type: "persona"
    required: true
  - id: "P2"
    role: "ledger"
    type: "persona"
    required: true
  - id: "P3"
    role: "verifier"
    type: "persona"
    required: false
  - id: "Prometheus"
    role: "orchestrator"
    type: "plugin"
    required: true
  - id: "Grafana"
    role: "orchestrator"
    type: "plugin"
    required: true
```

### 5.4 Input Schema (D9 → D1)

```yaml
input_schema:
  schema_id: "d9_to_d1_quality_v1.input"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - trigger_timestamp: "ISO 8601"
    - session_id: "UUID"
    - module_id: "string"
    - quality_metrics:
        - code_quality_score: "float"
        - coverage_line: "float"
        - coverage_branch: "float"
        - coverage_condition: "float"
        - coverage_path: "float"
        - mutation_score: "float"
        - cyclomatic_complexity_max: "float"
        - cognitive_complexity_max: "float"
        - lines_of_code: "int"
        - lines_of_tests: "int"
        - test_count: "int"
        - flaky_count: "int"
        - avg_test_duration_ms: "float"
    - lint_results:
        - errors: "int"
        - warnings: "int"
        - style_violations: "int"
    - security_findings:
        - critical: "int"
        - high: "int"
        - medium: "int"
        - low: "int"
    - d9_priority: "enum [p0, p1, p2, p3]"
  optional_fields:
    - previous_quality_baseline: "object"
    - performance_benchmarks: "object"
    - historical_trend: "array[object]"
```

### 5.5 Output Schema (D1 → D9)

```yaml
output_schema:
  schema_id: "d9_to_d1_quality_v1.output"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - response_timestamp: "ISO 8601"
    - session_id: "UUID"
    - quality_analysis_id: "UUID"
    - status: "enum [pass, fail, marginal]"
    - six_sigma_analysis:
        - dmaic_phase: "enum [define, measure, analyze, improve, control]"
        - control_charts: "object"
        - process_capability: "float"
        - defects_per_million: "float"
    - findings:
        - category: "string"
          severity: "enum [critical, high, medium, low]"
          description: "string"
          recommendation: "string"
          expected_improvement: "float"
    - d1_rationale: "string"
    - next_review_date: "ISO 8601"
  optional_fields:
    - improvement_plan: "object"
    - spc_thresholds: "object"
    - escalation_to_g1: "boolean"
    - ledger_hash: "string"
```

### 5.6 Data Transform

```yaml
transform:
  input_to_output:
    - "coverage_line < 60 → status = fail, dmaic_phase = improve"
    - "mutation_score < 40 → status = fail, findings += {category: 'test_quality', severity: 'critical'}"
    - "flaky_count > 3 → status = marginal, findings += {category: 'test_reliability', severity: 'high'}"
    - "cyclomatic_complexity_max > 15 → findings += {category: 'complexity', severity: 'high', recommendation: 'Extract methods'}"
    - "d9_priority = p0 → next_review_date = trigger_timestamp + 24 hours"
```

### 5.7 Quality & SLA

```yaml
quality:
  timeout_ms: 300000
  processing_sla: 172800000
  retry:
    policy: "exponential_backoff"
    max_attempts: 5
    base_delay_ms: 1000
    max_delay_ms: 30000
  circuit_breaker:
    threshold: 3
    fallback: "enqueue_to_dlq + alert D5 + notify G1"
```

### 5.8 Compliance & Audit

```yaml
compliance:
  audit_level: "full_payload"
  required_signatures: ["D9", "D1", "P2"]
  pii_handling: "metrics_only; no code or specs"
  retention_days: 2555
  encryption: "AES-256-GCM + TLS 1.3"
```

### 5.9 Error Handling

```yaml
error_handling:
  d1_unavailable:
    - retry: 5× exponential backoff
    - fallback: "enqueue to DLQ; alert D5; notify G1"
  d1_requests_improvement:
    - action: "D9 applies D1 recommendations and regenerates"
    - timeout: "72 hours for D9 response"
  ledger_failure:
    - action: "abort hook; alert P2 + D5 + G1"
    - fallback: "no delegation without ledger entry"
```

---

## 6. Hook Contract: `d9_to_p1_intent_v1`

### 6.1 Contract Header

```yaml
hook:
  id: "d9_to_p1_intent_v1"
  name: "D9 Intent Clarification → P1 Router"
  version: "1.0.0"
  type: "platform_routing"
  status: "active"
  owner: "D9 The Forward Engineer"
  consumer: "P1 The Router"
  classification: "internal_platform"
```

### 6.2 Trigger

```yaml
trigger:
  condition: "Specification ambiguity detected OR intent classification confidence < 0.8 OR multi-persona routing required OR P1 requests clarification"
  event_type: "intent_clarification"
  source_arms: ["ARM-01", "ARM-02", "ARM-03", "ARM-04"]
  debounce:
    window_ms: 60000
    max_batch_size: 10
    key: "spec_id"
  filter: "ambiguity_score > 0.3 OR confidence < 0.8"
```

### 6.3 Participants

```yaml
participants:
  - id: "D9"
    role: "producer"
    type: "persona"
    required: true
  - id: "P1"
    role: "consumer"
    type: "persona"
    required: true
  - id: "P2"
    role: "ledger"
    type: "persona"
    required: true
  - id: "P3"
    role: "verifier"
    type: "persona"
    required: false
```

### 6.4 Input Schema (D9 → P1)

```yaml
input_schema:
  schema_id: "d9_to_p1_intent_v1.input"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - trigger_timestamp: "ISO 8601"
    - session_id: "UUID"
    - spec_id: "string"
    - spec_content: "string (truncated to 2000 chars)"
    - ambiguity_score: "float 0.0-1.0"
    - candidate_intents:
        - intent: "string"
          confidence: "float"
          suggested_persona: "string"
    - context:
        - domain: "string"
        - complexity: "enum [simple, medium, complex]"
        - security_critical: "boolean"
        - compliance_required: "boolean"
  optional_fields:
    - previous_clarifications: ["object"]
    - customer_segment: "string"
    - estimated_effort: "string"
```

### 6.5 Output Schema (P1 → D9)

```yaml
output_schema:
  schema_id: "d9_to_p1_intent_v1.output"
  format: "JSON"
  required_fields:
    - hook_id: "string"
    - response_timestamp: "ISO 8601"
    - session_id: "UUID"
    - clarified_intent: "string"
    - target_persona: "string"
    - confidence: "float 0.0-1.0"
    - routing_decision:
        - primary: "string"
        - secondary: ["string"]
        - rationale: "string"
    - p1_rationale: "string"
  optional_fields:
    - additional_questions: ["string"]
    - fallback_action: "string"
    - ledger_hash: "string"
```

### 6.6 Data Transform

```yaml
transform:
  input_to_output:
    - "ambiguity_score > 0.7 → additional_questions += ['Can you clarify the specific requirements?']"
    - "security_critical = true AND confidence < 0.9 → target_persona = D2, secondary += [D9]"
    - "compliance_required = true → target_persona = D7, secondary += [D9, D1]"
    - "complexity = simple → target_persona = D9, no secondary"
    - "complexity = complex → secondary += [G3, D8]"
```

### 6.7 Quality & SLA

```yaml
quality:
  timeout_ms: 30000
  processing_sla: 10000
  retry:
    policy: "exponential_backoff"
    max_attempts: 3
    base_delay_ms: 500
    max_delay_ms: 5000
  circuit_breaker:
    threshold: 3
    fallback: "route_to_d9_with_default_config + alert D5"
```

### 6.8 Compliance & Audit

```yaml
compliance:
  audit_level: "metadata"
  required_signatures: ["D9", "P1", "P2"]
  pii_handling: "spec_content truncated; no customer data"
  retention_days: 365
  encryption: "TLS 1.3"
```

### 6.9 Error Handling

```yaml
error_handling:
  p1_unavailable:
    - retry: 3× exponential backoff
    - fallback: "route to D9 with default configuration; log to D5"
  p1_requests_more_info:
    - action: "D9 requests clarification from customer or upstream system"
    - timeout: "24 hours for response"
  ledger_failure:
    - action: "abort hook; alert P2 + D5"
    - fallback: "no routing without ledger entry"
```

---

## 7. Hook Cross-Reference Matrix

| Hook | Producer | Primary Consumer | Validator | Ledger | Orchestrator | Critical Condition |
|------|----------|-----------------|-----------|--------|-------------|-------------------|
| `d9_to_d2_security_v1` | D9 | D2 | P3 (opt) | P2 | Bandit, Semgrep | CVSS >= 7.0 OR security-critical code |
| `d9_to_d7_compliance_v1` | D9 | D7 | P3 (opt) | P2 | Playwright, Temporal | Coverage < 80% OR compliance framework gap |
| `d9_to_g3_knowledge_v1` | D9 | G3 | P3 (opt) | P2 | Neo4j, LangChain | Pattern novelty > 0.9 AND quality > 0.9 |
| `d9_to_d1_quality_v1` | D9 | D1 | P3 (opt) | P2 | Prometheus, Grafana | Quality score < 0.7 OR mutation < 60% |
| `d9_to_p1_intent_v1` | D9 | P1 | P3 (opt) | P2 | None | Confidence < 0.8 OR ambiguity > 0.3 |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Engineering Critical — Governance Critical
**Next Review:** 2026-07-28
