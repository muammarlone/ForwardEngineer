# ARM-04 — Security Hardener
## Secondary Agentic Arm | Persona D9 — The Forward Engineer

**Arm ID:** `ARM-04`
**Classification:** Secondary — Supporting
**Status:** Draft
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Persona:** `PERSONA_D9_The_Forward_Engineer.md`

---

## 1. Identity

```yaml
arm_identity:
  id: ARM-04
  name: "Security Hardener"
  persona_id: D9
  version: "1.0.0"
  purpose: >
    Harden generated code against security vulnerabilities. Apply OWASP Top 10, CWE patterns,
    secure defaults, input validation, output encoding, authentication, authorization, and cryptography.
    Generate security patches with vulnerability analysis, fix implementation, test cases, and verification steps.
    Prevent vulnerabilities at generation time rather than detecting them post-hoc.
```

---

## 2. Sensors

| Sensor ID | Name | Trigger | Filter | Arm Action | Handler Module |
|-----------|------|---------|--------|------------|---------------|
| `SENS-04-A` | `security_scan_sensor` | ARM-01 completes code generation | `security_review=true` in output_scope | Run full security scan on generated code | `sensors.security_scan_handler` |
| `SENS-04-B` | `sast_findings_sensor` | Bandit/Semgrep/OWASP ZAP findings | Severity in [critical, high, medium] | Analyze findings, generate fix, implement patch | `sensors.sast_findings_handler` |
| `SENS-04-C` | `dast_findings_sensor` | OWASP ZAP dynamic scan results | Risk in [high, medium] | Generate remediation code, update validation, regenerate tests | `sensors.dast_findings_handler` |
| `SENS-04-D` | `dependency_vuln_sensor` | Dependency check (npm audit, safety, OWASP DC) | CVE severity >= medium | Generate dependency update, compatibility tests, migration guide | `sensors.dependency_vuln_handler` |
| `SENS-04-E` | `manual_security_request_sensor` | API POST `/v1/engineering/security` | Valid JWT + RBAC `forwardengineer:security` | Perform security hardening on provided code | `sensors.manual_security_handler` |
| `SENS-04-F` | `cross_persona_security_sensor` | Hook: `d2_to_d9_security_implement_v1` | D2 requests implementation of security fix | Implement security pattern or fix per D2 specification | `sensors.hook_security_handler` |
| `SENS-04-G` | `pre_commit_security_sensor` | Git pre-commit hook triggers | Files changed contain security-sensitive patterns (auth, crypto, SQL) | Validate security patterns in changed code | `sensors.pre_commit_security_handler` |
| `SENS-04-H` | `scheduled_security_audit_sensor` | Cron: `0 3 * * *` UTC | All D9-managed repositories | Run comprehensive security audit, generate report | `sensors.scheduled_audit_handler` |

### Sensor Event Schemas

```yaml
security_sensor_event:
  spec_id: "UUID"
  module_id: "UUID"
  target_language: "enum [python, typescript, java, go, rust, csharp]"
  security_requirements:
    - owasp_level: "enum [top10, asvs_level1, asvs_level2, asvs_level3]"
    - cwe_categories: "array[string]"
    - compliance_framework: "enum [soc2, iso27001, gdpr, hipaa, pci_dss, none]"
    - authn_required: "boolean"
    - authz_required: "boolean"
    - encryption_required: "boolean"
    - input_validation_required: "boolean"
    - output_encoding_required: "boolean"
  code_under_review: "array[string] (paths to source files)"
  existing_findings: "array[object] (optional)"
  priority: "enum [p0, p1, p2, p3]"
```

---

## 3. Tools

| Tool ID | Name | Description | Input Schema | Output Schema | Timeout | Retry | Permissions | Error Handling |
|---------|------|-------------|-------------|-------------|---------|-------|-------------|---------------|
| `TOOL-07` | `Security_Scanner` | SAST scan of generated code (Bandit, Semgrep, CodeQL) | `d9/tools/security_scan_input.json` | `d9/tools/security_scan_output.json` | 300s | 2× exponential | `forwardengineer:scan` | Fallback: manual review flag |
| `TOOL-08` | `OWASP_Checker` | Verify OWASP Top 10 / ASVS compliance in generated code | `d9/tools/owasp_check_input.json` | `d9/tools/owasp_check_output.json` | 180s | 2× exponential | `forwardengineer:compliance` | Fallback: OWASP gap list |
| `TOOL-09` | `CWE_Detector` | Detect CWE patterns with CVSS scoring and fix suggestions | `d9/tools/cwe_detect_input.json` | `d9/tools/cwe_detect_output.json` | 180s | 2× exponential | `forwardengineer:detect` | Fallback: CWE warning list |
| `TOOL-10` | `Input_Validator` | Generate Pydantic/dataclass/JSON Schema input validation with security constraints | `d9/tools/input_validate_input.json` | `d9/tools/input_validate_output.json` | 120s | 2× exponential | `forwardengineer:validate` | Fallback: basic type hints with length checks |
| `TOOL-11` | `Output_Encoder` | Generate safe output encoding (Jinja2 autoescape, HTML entities, JSON encoding, CSP headers) | `d9/tools/output_encode_input.json` | `d9/tools/output_encode_output.json` | 60s | 2× fixed | `forwardengineer:encode` | Fallback: escape flag + manual review |
| `TOOL-12` | `Crypto_Implementer` | Generate cryptography patterns (JWT RS256, AES-256-GCM, Argon2, bcrypt, ECDH) with secure defaults | `d9/tools/crypto_input.json` | `d9/tools/crypto_output.json` | 120s | 2× exponential | `forwardengineer:crypto` | Fallback: reference to secure crypto library |
| `TOOL-15` | `Refactoring_Engine` | Refactor code to eliminate vulnerability patterns while preserving behavior | `d9/tools/refactor_input.json` | `d9/tools/refactor_output.json` | 600s | 3× exponential | `forwardengineer:refactor` | Fallback: manual remediation guide |

### Additional Security-Specific Tool References

| Tool ID | Name | Description | Input Schema | Output Schema | Timeout | Retry | Permissions | Error Handling |
|---------|------|-------------|-------------|-------------|---------|-------|-------------|---------------|
| `TOOL-27` | `Dependency_Auditor` | Audit dependencies for known CVEs (safety, npm audit, OWASP Dependency-Check) | `d9/tools/dependency_audit_input.json` | `d9/tools/dependency_audit_output.json` | 180s | 2× exponential | `forwardengineer:audit` | Fallback: manual dependency review |
| `TOOL-28` | `Secret_Scanner` | Detect secrets in code and test fixtures (truffleHog, gitLeaks, detect-secrets) | `d9/tools/secret_scan_input.json` | `d9/tools/secret_scan_output.json` | 120s | 2× fixed | `forwardengineer:secret` | Fallback: manual secret review flag |
| `TOOL-29` | `Authn_Generator` | Generate authentication patterns (JWT, OAuth2, SAML, OIDC) with secure config | `d9/tools/authn_input.json` | `d9/tools/authn_output.json` | 180s | 2× exponential | `forwardengineer:authn` | Fallback: reference to auth framework docs |
| `TOOL-30` | `Authz_Generator` | Generate authorization patterns (RBAC, ABAC, ReBAC, policy) with secure config | `d9/tools/authz_input.json` | `d9/tools/authz_output.json` | 180s | 2× exponential | `forwardengineer:authz` | Fallback: basic RBAC stub |
| `TOOL-31` | `CSP_Generator` | Generate Content Security Policy headers and configurations | `d9/tools/csp_input.json` | `d9/tools/csp_output.json` | 60s | 2× fixed | `forwardengineer:csp` | Fallback: strict CSP default |
| `TOOL-32` | `Secure_Defaults_Configurator` | Generate secure configuration defaults (headers, cookies, CORS, TLS) | `d9/tools/secure_defaults_input.json` | `d9/tools/secure_defaults_output.json` | 60s | 2× fixed | `forwardengineer:defaults` | Fallback: OWASP secure headers list |

---

## 4. Skills

| Skill | Name | Description | Steps | Validation | Error Handling |
|-------|------|-------------|-------|------------|---------------|
| `SKILL-04` | `Security_Hardening` | Apply OWASP, CWE, secure defaults, input validation, output encoding, authn/authz, cryptography | 1. Run SAST scan (Bandit, Semgrep). 2. Check OWASP Top 10 / ASVS coverage. 3. Check CWE patterns with CVSS scoring. 4. Generate input validation with security constraints (length, regex, sanitize). 5. Generate output encoding (autoescape, encoding, CSP). 6. Generate authentication (JWT RS256, OAuth2 PKCE). 7. Generate authorization (RBAC with principle of least privilege). 8. Generate cryptography (secure defaults, key rotation). 9. Run dependency audit. 10. Scan for secrets. 11. Re-scan and verify 0 critical/high findings. | 0 critical vulnerabilities; 0 high vulnerabilities; < 5 medium vulnerabilities; all inputs validated; all outputs encoded; secrets scan clean; dependencies clean | Auto-fix if pattern known; flag for D2 review if novel vulnerability; escalate to G2 if CVSS >= 7.0 for Red Team validation |
| `SKILL-08` | `Code_Review` | Security-focused code review with vulnerability detection and secure pattern enforcement | 1. Parse code into AST. 2. Check for injection patterns (SQLi, XSS, command injection, LDAP injection). 3. Check for insecure deserialization. 4. Check for broken authentication patterns. 5. Check for sensitive data exposure. 6. Check for XXE, SSRF, path traversal. 7. Check for insecure cryptography. 8. Generate security review report with CVSS scoring. 9. Generate fix patches. | No injection vulnerabilities; no broken auth; no sensitive data exposure; no insecure crypto; all findings have CVSS and fix | Auto-generate fix patches; flag for D2 if CVSS >= 7.0; escalate to G2 for adversarial validation |
| `SKILL-10` | `Quality_Check` | Validate security quality with vulnerability scan, compliance check, and verification | 1. Run all SAST tools. 2. Run dependency audit. 3. Run secret scan. 4. Check OWASP compliance. 5. Check CWE coverage. 6. Verify all fixes with test cases. 7. Generate security scorecard. | 0 critical/high findings; dependency audit clean; secrets scan clean; OWASP compliance pass; all fixes have tests | Retry with fixes; fallback to manual remediation guide; escalate to D2 if vulnerabilities persist |

---

## 5. Plugins

| Plugin | Name | Type | Config | Version | Dependencies |
|--------|------|------|--------|---------|-------------|
| `PLUGIN-01` | `Forward_Engineer_Core` | core_engine | FastAPI 0.104.0, Pydantic v2, uvicorn | 1.0.0 | `fastapi>=0.104.0`, `pydantic>=2.0`, `uvicorn[standard]>=0.23.0` |
| `PLUGIN-10` | `OWASP_ZAP` | security_scanner | Dynamic security testing of APIs and web apps | 1.0.0 | `zaproxy>=0.0.0`, `docker>=24.0.0` |
| `PLUGIN-11` | `Bandit_Scanner` | sast_scanner | Python static security analysis | 1.0.0 | `bandit>=1.7.5`, `bandit[toml]>=1.7.5` |
| `PLUGIN-12` | `Semgrep_Scanner` | sast_scanner | Multi-language static security analysis | 1.0.0 | `semgrep>=1.37.0`, `docker>=24.0.0` |
| `PLUGIN-13` | `SQLAlchemy_Mapper` | orm_mapper | SQLAlchemy ORM for SQL injection prevention | 1.0.0 | `sqlalchemy>=2.0.0`, `alembic>=1.12.0`, `psycopg2-binary>=2.9.0` |
| `PLUGIN-14` | `Prisma_Generator` | orm_mapper | Prisma for type-safe database access | 1.0.0 | `prisma>=5.2.0`, `@prisma/client>=5.2.0` |
| `PLUGIN-15` | `TypeORM_Generator` | orm_mapper | TypeORM for secure database access | 1.0.0 | `typeorm>=0.3.17`, `typescript>=5.2.0`, `reflect-metadata>=0.1.13` |

---

## 6. Memory

### 6.1 STM — Active Security Session Cache

```json
{
  "turn_id": "turn-arm04-20260628-001",
  "timestamp": "2026-06-28T02:00:00Z",
  "persona_id": "D9",
  "arm_id": "ARM-04",
  "module_id": "module-notification-service-001",
  "security_session_status": "in_progress",
  "sast_scan_status": "completed",
  "dast_scan_status": "pending",
  "dependency_audit_status": "completed",
  "secret_scan_status": "completed",
  "findings": {
    "critical": 0,
    "high": 0,
    "medium": 2,
    "low": 5,
    "info": 8
  },
  "owasp_compliance": "pass",
  "cwe_coverage": 0.95,
  "patches_generated": 2,
  "tags": ["security", "fastapi", "notifications"],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 6.2 LTM — Security Pattern Database

```json
{
  "fact_id": "fact-20260628-004",
  "category": "security_pattern",
  "key": "fastapi_notification_service_security",
  "value": {
    "pattern_name": "FastAPI Notification Service Security Hardening",
    "language": "python",
    "framework": "fastapi",
    "input_validation": "pydantic_v2_with_constraints",
    "output_encoding": "jinja2_autoescape_json_response",
    "authentication": "jwt_rs256_with_refresh_token",
    "authorization": "rbac_with_least_privilege",
    "cryptography": "aes_256_gcm_for_sensitive_data",
    "rate_limiting": "redis_token_bucket_100rpm",
    "sql_injection_prevention": "sqlalchemy_orm_no_raw_sql",
    "xss_prevention": "csp_headers_autoescape",
    "csrf_prevention": "samesite_strict_csrf_token",
    "secret_management": "vault_with_dynamic_credentials",
    "dependency_policy": "pin_and_audit_weekly",
    "findings_history": [
      {"cwe": "CWE-89", "status": "prevented", "method": "orm_only"},
      {"cwe": "CWE-79", "status": "prevented", "method": "autoescape"},
      {"cwe": "CWE-287", "status": "prevented", "method": "jwt_rbac"}
    ]
  },
  "source": "ARM-04-SecurityHardener",
  "timestamp": "2026-06-28T02:15:00Z",
  "confidence": 0.98,
  "expiry": "2027-06-28T00:00:00Z",
  "module_id": "module-notification-service-001",
  "ledger_hash": "sha256:jkl012..."
}
```

### 6.3 EM — Security Session Record

```json
{
  "session_id": "session-20260628-004",
  "module_id": "module-notification-service-001",
  "persona_id": "D9",
  "arm_id": "ARM-04",
  "start_time": "2026-06-28T02:00:00Z",
  "end_time": "2026-06-28T02:30:00Z",
  "scans": ["sast_bandit", "sast_semgrep", "dast_zap", "dependency_audit", "secret_scan"],
  "findings": {
    "critical": 0,
    "high": 0,
    "medium": 2,
    "low": 5,
    "info": 8
  },
  "patches_generated": 2,
  "patches_applied": 2,
  "verification_tests": 5,
  "verification_passed": 5,
  "owasp_compliance": "pass",
  "cwe_coverage": 0.95,
  "dependency_vulns": 0,
  "secrets_found": 0,
  "embedding": [0.78, -0.45, 0.12, ...],
  "compression_ratio": 0.10,
  "ledger_hash": "sha256:jkl012..."
}
```

---

## 7. Actuators

| Output | Format | Destination | Generation Trigger |
|--------|--------|-------------|-------------------|
| **Security Patch** | Diff patch + test cases | Git PR / Security ticket | Every vulnerability finding |
| **Security Report** | Markdown + JSON (CVSS 3.1) | Security dashboard / P2 ledger | Every security scan |
| **Hardened Code** | Source files with security patterns | Git repository | Every code generation with security review |
| **Verification Script** | Python/Bash test script | CI pipeline | Every patch application |
| **Dependency Update** | Updated requirements/package files | Git PR / Dependency bot | Every dependency vulnerability |
| **CSP Configuration** | YAML/JSON headers | Infrastructure repo | Every web-facing module |
| **Auth Configuration** | JWT/OAuth2 config files | Secret management / Git | Every authenticated module |
| **Security Scorecard** | Markdown + JSON | CI artifact / Dashboard | Every security session completion |
| **Ledger Entry** | Hash-chained record | P2 PostgreSQL | Every session completion |

---

## 8. Circuit Breaker

```yaml
circuit_breaker:
  name: "arm_04_cb"
  thresholds:
    consecutive_failures: 3
    failure_rate: 0.20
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
    action: "return_security_report_with_manual_review_flag"
    report_template: "d9/fallback_security_report.md"
    alert: "D5 SRE Commander + D2 Security Architect"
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
      conditions: ["timeout", "transient_error", "scanner_unavailable"]
    fallback:
      enabled: true
      action: "degrade_to_security_report_with_manual_review"
      report_quality: "comprehensive_findings_with_cvss_and_manual_steps"
      conditions: ["persistent_failure", "circuit_open"]
    escalate:
      enabled: true
      target: "D2 Security Architect"
      conditions: ["3_failed_retries", "cvss >= 7.0", "novel_vulnerability_pattern"]
      notify: ["D5", "G2", "P2", "G1"]
    circuit_break:
      enabled: true
      action: "stop_and_queue"
      queue: "d9_arm04_dlq"
      conditions: ["failure_rate > 20%", "consecutive_failures >= 3"]
    compensate:
      enabled: true
      action: "revert_security_changes"
      cleanup: ["revert_patches", "restore_original_code", "release_scanner_resources"]
      conditions: ["security_scan_aborted", "false_positive_cascade"]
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
| CVSS >= 7.0 or critical vulnerability | D2 Security Architect | `d9_to_d2_security_v1` | {findings, cvss, cwe, code_snippets, patches, verification_tests} | Exploit confirmed or zero-day suspected | Async webhook + P0 priority | D2 returns security verdict and remediation plan; D9 implements fixes |
| Novel vulnerability pattern | G2 The Red Team | `d9_to_d2_security_v1` (via D2) | {vulnerability_details, code_pattern, attack_scenario} | No CWE mapping or CVSS disputed | Async webhook + research queue | G2 validates attack path; D9 receives validation and updated fix |
| Compliance framework gap | D7 Test Automator | `d9_to_d7_compliance_v1` | {security_evidence, compliance_framework, gap_description, module_id} | Framework = SOX, HIPAA, PCI-DSS | API POST + 48h SLA | D7 returns compliance validation; D9 generates missing evidence |
| Security knowledge pattern | G3 The Synthesist | `d9_to_g3_knowledge_v1` | {security_pattern, language, prevention_method, cwe, context} | Pattern novelty > 0.9 | Async message queue | G3 extracts pattern to knowledge base; D9 receives pattern ID for reuse |
| Quality analysis of security posture | D1 Quality Engineer | `d9_to_d1_quality_v1` | {security_metrics, false_positive_rate, scan_coverage, module_id} | False positive rate > 30% | API POST + 24h SLA | D1 returns quality analysis; D9 adjusts scanner thresholds |
| Intent ambiguity for security requirements | P1 The Router | `d9_to_p1_intent_v1` | {security_requirements, candidate_frameworks, risk_level} | Confidence < 0.8 | Sync API call | P1 returns clarified intent; D9 selects correct security framework |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Security Sensitive — Engineering Critical
**Next Review:** 2026-07-28
