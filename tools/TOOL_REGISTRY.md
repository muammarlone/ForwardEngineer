# TOOL_REGISTRY.md
## Persona D9 — The Forward Engineer | Complete Tool Registry

**Version:** 1.0.0
**Status:** Draft
**Date:** 2026-06-28
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Backend Standards:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\architecture.md`

---

## 1. Registry Overview

This document defines all 15 tools available to D9 The Forward Engineer's agentic arms. Each tool is a discrete, executable capability with a defined interface, auth model, and error-handling contract. Tools are bound to one or more arms via the arm manifest.

```mermaid
graph LR
    subgraph D9_Tools["🔧 D9 Tool Registry — 15 Tools"]
        direction TB
        CODEGEN[Code Generation<br/>CodeGenerator, TDD_Scaffold, Refactoring_Engine]
        TEST[Test & Coverage<br/>TestRunner, CoverageAnalyzer]
        API[API & Spec<br/>API_Spec_Generator, OpenAPI_Validator]
        SEC[Security<br/>Security_Scanner, OWASP_Checker, CWE_Detector]
        DATA[Data & Validation<br/>Input_Validator, Output_Encoder, Crypto_Implementer]
        DB[Database<br/>Database_Modeler, Migration_Generator]
    end
```

---

## 2. Code Generation Tools

### TOOL-01: `CodeGenerator`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-01` |
| **Name** | `CodeGenerator` |
| **Description** | Multi-language production code generation engine from parsed specifications. Supports Python, TypeScript, Java, Go, Rust, C#. Generates clean architecture with dependency injection, async/await, error handling, logging, and metrics. |
| **Owner** | ARM-01 (Code Generator) |
| **Execution Mode** | Local (Python + LLM + template engine) |
| **Input Schema** | `d9/tools/codegen_input.json` |
| **Output Schema** | `d9/tools/codegen_output.json` |
| **Side Effects** | File writes to Git working tree or S3; dependency resolution calls; AST generation |
| **Auth** | JWT RS256 + RBAC `forwardengineer:generate` |
| **Rate Limits** | Max 10 concurrent generations; max 2 per language |
| **Timeout** | 600 seconds (10 minutes) |
| **Retry** | 3× exponential backoff (base 1s, max 30s) |
| **Permissions** | `forwardengineer:generate`, `forwardengineer:read_spec` |
| **Error Handling** | Fallback: return stub with TODO comments; alert D5 + P1 |

```yaml
tool_contract:
  id: TOOL-01
  input:
    spec_id: "UUID"
    spec_type: "enum [formal, user_story, api_contract, natural_language, architecture_diagram, legacy_code]"
    spec_content: "string or base64"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    target_framework: "enum [fastapi, flask, django, express, nestjs, spring, gin, actix, aspnet]"
    output_scope:
      modules: "array[string]"
      tests: "boolean"
      docs: "boolean"
      security_review: "boolean"
      database_models: "boolean"
      api_spec: "boolean"
    constraints:
      max_lines_per_function: "int (default: 50)"
      max_cyclomatic_complexity: "int (default: 10)"
      style_guide: "enum [pep8, google, airbnb, standard]"
    priority: "enum [p0, p1, p2, p3]"
  output:
    module_id: "UUID"
    files:
      - path: "string"
        content: "string (base64)"
        language: "string"
        lines: "int"
        complexity: "float"
    dependencies:
      - name: "string"
        version_constraint: "string"
        dev_dependency: "boolean"
    build_instructions: "string"
    run_instructions: "string"
    code_quality_score: "float 0.0-1.0"
    estimated_coverage: "float 0.0-100.0"
```

---

### TOOL-02: `TDD_Scaffold`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-02` |
| **Name** | `TDD_Scaffold` |
| **Description** | Generate test-driven development scaffold with failing tests and implementation stubs. Supports pytest, Jest, JUnit, Go test, cargo test. Includes fixtures, mocks, and parametrize patterns. |
| **Owner** | ARM-02 (TDD Enforcer) |
| **Execution Mode** | Local (Python + Jinja2 + AST analysis) |
| **Input Schema** | `d9/tools/tdd_scaffold_input.json` |
| **Output Schema** | `d9/tools/tdd_scaffold_output.json` |
| **Side Effects** | File writes to test directory; CI pipeline trigger |
| **Auth** | JWT RS256 + RBAC `forwardengineer:test` |
| **Rate Limits** | Max 15 concurrent scaffolds |
| **Timeout** | 300 seconds (5 minutes) |
| **Retry** | 3× exponential backoff (base 1s, max 30s) |
| **Permissions** | `forwardengineer:test`, `forwardengineer:write` |
| **Error Handling** | Fallback: empty test file with `pytest.skip` markers; alert D7 |

```yaml
tool_contract:
  id: TOOL-02
  input:
    spec_id: "UUID"
    module_id: "UUID"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    test_framework: "enum [pytest, jest, junit, go_test, cargo_test, xunit]"
    test_depth:
      unit: "boolean"
      integration: "boolean"
      e2e: "boolean"
      property_based: "boolean"
      contract: "boolean"
    code_under_test: "array[string]"
    fixtures_required: "array[string]"
  output:
    test_files:
      - path: "string"
        content: "string (base64)"
        test_count: "int"
        expected_failures: "int"
    fixture_files:
      - path: "string"
        content: "string (base64)"
    mock_configurations: "array[object]"
    coverage_estimate: "float 0.0-100.0"
```

---

### TOOL-03: `TestRunner`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-03` |
| **Name** | `TestRunner` |
| **Description** | Execute test suites across languages with coverage collection, parallel execution, and flaky test detection. Integrates with pytest, Jest, JUnit, Go test, cargo test. |
| **Owner** | ARM-02 (TDD Enforcer) |
| **Execution Mode** | Local (subprocess + test framework CLI) |
| **Input Schema** | `d9/tools/test_runner_input.json` |
| **Output Schema** | `d9/tools/test_runner_output.json` |
| **Side Effects** | Temp files for coverage; CI pipeline status update |
| **Auth** | JWT RS256 + RBAC `forwardengineer:execute` |
| **Rate Limits** | Max 8 concurrent test runs |
| **Timeout** | 300 seconds (5 minutes) |
| **Retry** | 2× exponential backoff (base 2s, max 30s) |
| **Permissions** | `forwardengineer:execute`, `forwardengineer:read` |
| **Error Handling** | Fallback: return manual test command list; alert D5 |

```yaml
tool_contract:
  id: TOOL-03
  input:
    module_id: "UUID"
    test_files: "array[string]"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    test_framework: "enum [pytest, jest, junit, go_test, cargo_test, xunit]"
    parallel: "boolean (default: true)"
    coverage: "boolean (default: true)"
    timeout_per_test: "int (default: 30s)"
    retries_for_flaky: "int (default: 3)"
  output:
    test_results:
      total: "int"
      passed: "int"
      failed: "int"
      skipped: "int"
      flaky: "int"
      duration_ms: "int"
    coverage:
      line: "float 0.0-100.0"
      branch: "float 0.0-100.0"
      condition: "float 0.0-100.0"
      path: "float 0.0-100.0"
    failed_tests:
      - name: "string"
        error: "string"
        stack_trace: "string"
        duration_ms: "int"
    flaky_tests:
      - name: "string"
        pass_rate: "float"
        runs: "int"
```

---

### TOOL-04: `CoverageAnalyzer`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-04` |
| **Name** | `CoverageAnalyzer` |
| **Description** | Compute and optimize test coverage (line, branch, condition, path) with gap analysis and automated test generation recommendations. |
| **Owner** | ARM-02 (TDD Enforcer) |
| **Execution Mode** | Local (Python + coverage.py + lcov) |
| **Input Schema** | `d9/tools/coverage_input.json` |
| **Output Schema** | `d9/tools/coverage_output.json` |
| **Side Effects** | Coverage HTML/XML reports; CI artifact upload |
| **Auth** | JWT RS256 + RBAC `forwardengineer:analyze` |
| **Rate Limits** | Max 10 concurrent analyses |
| **Timeout** | 120 seconds (2 minutes) |
| **Retry** | 2× exponential backoff (base 1s, max 15s) |
| **Permissions** | `forwardengineer:analyze`, `forwardengineer:read` |
| **Error Handling** | Fallback: coverage report with warnings; alert D5 |

```yaml
tool_contract:
  id: TOOL-04
  input:
    module_id: "UUID"
    source_files: "array[string]"
    test_files: "array[string]"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    coverage_type: "enum [line, branch, condition, path, all]"
    target_percent: "float (default: 80.0)"
  output:
    coverage_summary:
      line: "float 0.0-100.0"
      branch: "float 0.0-100.0"
      condition: "float 0.0-100.0"
      path: "float 0.0-100.0"
      overall: "float 0.0-100.0"
    uncovered_lines:
      - file: "string"
        lines: "array[int]"
        functions: "array[string]"
    gaps:
      - type: "enum [line, branch, condition, path]"
        severity: "enum [critical, high, medium, low]"
        recommendation: "string"
    report_uri: "string"
```

---

### TOOL-05: `API_Spec_Generator`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-05` |
| **Name** | `API_Spec_Generator` |
| **Description** | Generate OpenAPI 3.1, AsyncAPI 2.6, GraphQL SDL, and gRPC `.proto` files from requirements or existing code. Includes examples, error schemas, and security schemes. |
| **Owner** | ARM-03 (API Designer) |
| **Execution Mode** | Local (Python + openapi-generator + Jinja2) |
| **Input Schema** | `d9/tools/api_spec_input.json` |
| **Output Schema** | `d9/tools/api_spec_output.json` |
| **Side Effects** | Spec file writes; API registry update |
| **Auth** | JWT RS256 + RBAC `forwardengineer:api` |
| **Rate Limits** | Max 5 concurrent spec generations |
| **Timeout** | 180 seconds (3 minutes) |
| **Retry** | 3× exponential backoff (base 1s, max 30s) |
| **Permissions** | `forwardengineer:api`, `forwardengineer:write` |
| **Error Handling** | Fallback: manual spec template; alert D5 |

```yaml
tool_contract:
  id: TOOL-05
  input:
    spec_id: "UUID"
    api_type: "enum [rest, graphql, grpc, websocket, asyncapi]"
    domain: "string"
    operations:
      - name: "string"
        method: "enum [GET, POST, PUT, PATCH, DELETE, SUBSCRIBE, MUTATION, QUERY]"
        path: "string"
        request_schema: "JSONSchema"
        response_schema: "JSONSchema"
        error_schemas: "array[JSONSchema]"
        examples: "array[object]"
    authn: "enum [none, jwt, oauth2, api_key, mtls]"
    authz: "enum [none, rbac, abac, policy]"
    rate_limiting: "object"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
  output:
    spec_file:
      path: "string"
      content: "string (base64)"
      format: "enum [yaml, json, proto, graphql]"
    validation_status: "enum [valid, invalid, warnings]"
    errors: "array[string]"
    endpoints_count: "int"
    schemas_count: "int"
    examples_count: "int"
```

---

### TOOL-06: `OpenAPI_Validator`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-06` |
| **Name** | `OpenAPI_Validator` |
| **Description** | Validate OpenAPI 3.1 specifications for correctness, completeness, security best practices, and compliance with OpenAPI Specification. |
| **Owner** | ARM-03 (API Designer) |
| **Execution Mode** | Local (Python + prance + openapi-spec-validator) |
| **Input Schema** | `d9/tools/openapi_validate_input.json` |
| **Output Schema** | `d9/tools/openapi_validate_output.json` |
| **Side Effects** | Validation report write; CI status update |
| **Auth** | JWT RS256 + RBAC `forwardengineer:validate` |
| **Rate Limits** | Max 20 concurrent validations |
| **Timeout** | 60 seconds |
| **Retry** | 2× fixed interval (5s) |
| **Permissions** | `forwardengineer:validate`, `forwardengineer:read` |
| **Error Handling** | Fallback: validation warnings list; alert D5 |

```yaml
tool_contract:
  id: TOOL-06
  input:
    spec_path: "string"
    spec_content: "string (base64, optional)"
    validation_rules:
      - "structural"
      - "semantic"
      - "security"
      - "examples"
      - "completeness"
  output:
    valid: "boolean"
    errors: "array[string]"
    warnings: "array[string]"
    security_issues: "array[string]"
    missing_fields: "array[string]"
    score: "float 0.0-1.0"
```

---

### TOOL-07: `Security_Scanner`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-07` |
| **Name** | `Security_Scanner` |
| **Description** | SAST scan of generated code using Bandit (Python), Semgrep (multi-language), and CodeQL (GitHub). Detects injection, insecure deserialization, broken auth, and more. |
| **Owner** | ARM-04 (Security Hardener), ARM-01 (Code Generator) |
| **Execution Mode** | Local (Docker containers for scanners) |
| **Input Schema** | `d9/tools/security_scan_input.json` |
| **Output Schema** | `d9/tools/security_scan_output.json` |
| **Side Effects** | Scanner report files; CI security gate update |
| **Auth** | JWT RS256 + RBAC `forwardengineer:scan` |
| **Rate Limits** | Max 6 concurrent scans |
| **Timeout** | 300 seconds (5 minutes) |
| **Retry** | 2× exponential backoff (base 2s, max 30s) |
| **Permissions** | `forwardengineer:scan`, `forwardengineer:read` |
| **Error Handling** | Fallback: manual review flag; alert D2 + D5 |

```yaml
tool_contract:
  id: TOOL-07
  input:
    module_id: "UUID"
    source_files: "array[string]"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    scanners: "array[enum [bandit, semgrep, codeql, trivy, brakeman]]"
    severity_threshold: "enum [info, low, medium, high, critical]"
  output:
    findings:
      - id: "string"
        scanner: "string"
        severity: "enum [info, low, medium, high, critical]"
        confidence: "enum [low, medium, high]"
        cwe_id: "string (nullable)"
        title: "string"
        description: "string"
        file_path: "string"
        line_number: "int"
        fix_suggestion: "string"
    summary:
      total: "int"
      critical: "int"
      high: "int"
      medium: "int"
      low: "int"
      info: "int"
    pass: "boolean"
```

---

### TOOL-08: `OWASP_Checker`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-08` |
| **Name** | `OWASP_Checker` |
| **Description** | Verify OWASP Top 10 and ASVS compliance in generated code and API implementations. Maps findings to OWASP categories with remediation guidance. |
| **Owner** | ARM-04 (Security Hardener) |
| **Execution Mode** | Local (Python + OWASP knowledge base + pattern matching) |
| **Input Schema** | `d9/tools/owasp_check_input.json` |
| **Output Schema** | `d9/tools/owasp_check_output.json` |
| **Side Effects** | Compliance report write; governance dashboard update |
| **Auth** | JWT RS256 + RBAC `forwardengineer:compliance` |
| **Rate Limits** | Max 10 concurrent checks |
| **Timeout** | 180 seconds (3 minutes) |
| **Retry** | 2× exponential backoff (base 1s, max 15s) |
| **Permissions** | `forwardengineer:compliance`, `forwardengineer:read` |
| **Error Handling** | Fallback: OWASP gap list; alert D2 |

```yaml
tool_contract:
  id: TOOL-08
  input:
    module_id: "UUID"
    source_files: "array[string]"
    api_spec: "string (optional, path to OpenAPI spec)"
    owasp_level: "enum [top10, asvs_level1, asvs_level2, asvs_level3]"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
  output:
    compliance_status: "enum [pass, fail, partial]"
    owasp_categories:
      - category: "string"
        status: "enum [pass, fail, partial, not_applicable]"
        findings: "array[string]"
        remediation: "string"
    asvs_requirements:
      - requirement_id: "string"
        status: "enum [pass, fail, partial]"
        evidence: "string"
    score: "float 0.0-1.0"
```

---

### TOOL-09: `CWE_Detector`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-09` |
| **Name** | `CWE_Detector` |
| **Description** | Detect Common Weakness Enumeration (CWE) patterns in generated code with CVSS scoring, fix suggestions, and secure alternative implementations. |
| **Owner** | ARM-04 (Security Hardener) |
| **Execution Mode** | Local (Python + CWE knowledge base + AST analysis) |
| **Input Schema** | `d9/tools/cwe_detect_input.json` |
| **Output Schema** | `d9/tools/cwe_detect_output.json` |
| **Side Effects** | CWE report write; vulnerability ticket creation |
| **Auth** | JWT RS256 + RBAC `forwardengineer:detect` |
| **Rate Limits** | Max 10 concurrent detections |
| **Timeout** | 180 seconds (3 minutes) |
| **Retry** | 2× exponential backoff (base 1s, max 15s) |
| **Permissions** | `forwardengineer:detect`, `forwardengineer:read` |
| **Error Handling** | Fallback: CWE warning list; alert D2 |

```yaml
tool_contract:
  id: TOOL-09
  input:
    module_id: "UUID"
    source_files: "array[string]"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    cwe_categories: "array[string] (optional)"
    cvss_scoring: "boolean (default: true)"
  output:
    findings:
      - cwe_id: "string"
        cwe_name: "string"
        severity: "enum [info, low, medium, high, critical]"
        cvss_score: "float 0.0-10.0"
        file_path: "string"
        line_number: "int"
        code_snippet: "string"
        fix_suggestion: "string"
        secure_alternative: "string"
    summary:
      total: "int"
      by_severity:
        critical: "int"
        high: "int"
        medium: "int"
        low: "int"
```

---

### TOOL-10: `Input_Validator`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-10` |
| **Name** | `Input_Validator` |
| **Description** | Generate and validate Pydantic v2, dataclass, JSON Schema, and language-native input validation schemas with security constraints (length, regex, range, sanitization). |
| **Owner** | ARM-01 (Code Generator), ARM-04 (Security Hardener) |
| **Execution Mode** | Local (Python + Pydantic v2 + jsonschema) |
| **Input Schema** | `d9/tools/input_validate_input.json` |
| **Output Schema** | `d9/tools/input_validate_output.json` |
| **Side Effects** | Validation schema file writes; type stub generation |
| **Auth** | JWT RS256 + RBAC `forwardengineer:validate` |
| **Rate Limits** | Max 15 concurrent validations |
| **Timeout** | 120 seconds (2 minutes) |
| **Retry** | 2× exponential backoff (base 1s, max 15s) |
| **Permissions** | `forwardengineer:validate`, `forwardengineer:write` |
| **Error Handling** | Fallback: basic type hints with length checks; alert D5 |

```yaml
tool_contract:
  id: TOOL-10
  input:
    module_id: "UUID"
    data_model: "JSONSchema or object description"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    target_framework: "enum [pydantic, dataclasses, zod, joi, jakarta, go_validator, serde, fluent_validation]"
    security_constraints:
      - max_length: "int"
      - min_length: "int"
      - regex: "string"
      - sanitize: "boolean"
      - sql_safe: "boolean"
      - xss_safe: "boolean"
  output:
    validation_schema:
      path: "string"
      content: "string (base64)"
    generated_types:
      - name: "string"
        type: "string"
        constraints: "array[string]"
    validation_tests:
      - path: "string"
        content: "string (base64)"
```

---

### TOOL-11: `Output_Encoder`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-11` |
| **Name** | `Output_Encoder` |
| **Description** | Generate safe output encoding configurations: Jinja2 autoescape, HTML entity encoding, JSON encoding, Content Security Policy headers, and response sanitization. |
| **Owner** | ARM-04 (Security Hardener) |
| **Execution Mode** | Local (Python + Jinja2 + html library) |
| **Input Schema** | `d9/tools/output_encode_input.json` |
| **Output Schema** | `d9/tools/output_encode_output.json` |
| **Side Effects** | Encoding config file writes; security header config updates |
| **Auth** | JWT RS256 + RBAC `forwardengineer:encode` |
| **Rate Limits** | Max 15 concurrent encodings |
| **Timeout** | 60 seconds |
| **Retry** | 2× fixed interval (3s) |
| **Permissions** | `forwardengineer:encode`, `forwardengineer:write` |
| **Error Handling** | Fallback: escape_html flag + manual review; alert D5 |

```yaml
tool_contract:
  id: TOOL-11
  input:
    module_id: "UUID"
    output_type: "enum [html, json, xml, csv, text, binary]"
    template_engine: "enum [jinja2, handlebars, ejs, razor, django]"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    csp_required: "boolean (default: true)"
    xss_prevention: "boolean (default: true)"
  output:
    encoding_config:
      path: "string"
      content: "string (base64)"
    csp_policy: "string (nullable)"
    escape_functions:
      - name: "string"
        implementation: "string"
    validation_tests:
      - path: "string"
        content: "string (base64)"
```

---

### TOOL-12: `Crypto_Implementer`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-12` |
| **Name** | `Crypto_Implementer` |
| **Description** | Generate cryptography patterns with secure defaults: JWT (RS256, ES256), AES-256-GCM, RSA-4096, ECDH, Argon2, bcrypt, HMAC-SHA256. Includes key rotation, secure random generation, and constant-time comparison. |
| **Owner** | ARM-04 (Security Hardener) |
| **Execution Mode** | Local (Python + cryptography library + PyJWT) |
| **Input Schema** | `d9/tools/crypto_input.json` |
| **Output Schema** | `d9/tools/crypto_output.json` |
| **Side Effects** | Crypto module file writes; key generation scripts; Vault integration config |
| **Auth** | JWT RS256 + RBAC `forwardengineer:crypto` + Vault token |
| **Rate Limits** | Max 5 concurrent crypto implementations |
| **Timeout** | 120 seconds (2 minutes) |
| **Retry** | 2× exponential backoff (base 1s, max 15s) |
| **Permissions** | `forwardengineer:crypto`, `vault:read`, `vault:write` |
| **Error Handling** | Fallback: reference to secure crypto library docs; alert D2 + D5 |

```yaml
tool_contract:
  id: TOOL-12
  input:
    module_id: "UUID"
    crypto_requirements:
      - authn: "enum [jwt, oauth2, saml, api_key]"
      - encryption: "enum [aes_256_gcm, chacha20_poly1305, rsa_4096]"
      - hashing: "enum [argon2, bcrypt, scrypt, pbkdf2]"
      - signing: "enum [hmac_sha256, rsa_sha256, ecdsa_sha256]"
      - key_rotation: "boolean (default: true)"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    compliance: "enum [fips_140_2, fips_140_3, none]"
  output:
    crypto_module:
      path: "string"
      content: "string (base64)"
    key_management:
      generation_script: "string"
      rotation_policy: "string"
      vault_integration: "object"
    tests:
      - path: "string"
        content: "string (base64)"
    security_notes: "string"
```

---

### TOOL-13: `Database_Modeler`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-13` |
| **Name** | `Database_Modeler` |
| **Description** | Generate database schemas, ORM models (SQLAlchemy, Prisma, TypeORM), indexes, constraints, and query optimization hints. Supports PostgreSQL, MySQL, SQLite, MongoDB. |
| **Owner** | ARM-01 (Code Generator), ARM-03 (API Designer) |
| **Execution Mode** | Local (Python + SQLAlchemy + Jinja2) |
| **Input Schema** | `d9/tools/db_model_input.json` |
| **Output Schema** | `d9/tools/db_model_output.json` |
| **Side Effects** | Schema file writes; migration script generation; ORM model file writes |
| **Auth** | JWT RS256 + RBAC `forwardengineer:model` |
| **Rate Limits** | Max 8 concurrent modelings |
| **Timeout** | 180 seconds (3 minutes) |
| **Retry** | 3× exponential backoff (base 1s, max 30s) |
| **Permissions** | `forwardengineer:model`, `forwardengineer:write` |
| **Error Handling** | Fallback: raw SQL DDL without ORM; alert D5 |

```yaml
tool_contract:
  id: TOOL-13
  input:
    module_id: "UUID"
    data_model: "ER diagram description or JSON schema"
    target_database: "enum [postgresql, mysql, sqlite, mongodb]"
    target_orm: "enum [sqlalchemy, prisma, typeorm, django_orm, mongodb_pymongo]"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    normalization: "enum [1nf, 2nf, 3nf, denormalized]"
    indexing_strategy: "enum [auto, manual, hybrid]"
  output:
    schema_sql:
      path: "string"
      content: "string (base64)"
    orm_models:
      - path: "string"
        content: "string (base64)"
    indexes:
      - table: "string"
        columns: "array[string]"
        type: "enum [btree, hash, gin, gist, brin]"
    constraints:
      - table: "string"
        type: "enum [primary_key, foreign_key, unique, check]"
        definition: "string"
    query_optimizations:
      - query_pattern: "string"
        recommendation: "string"
```

---

### TOOL-14: `Migration_Generator`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-14` |
| **Name** | `Migration_Generator` |
| **Description** | Generate database migration scripts from schema changes: Alembic (Python), Flyway (SQL), Prisma Migrate, TypeORM migrations, Django migrations. Includes rollback scripts and data migration helpers. |
| **Owner** | ARM-01 (Code Generator) |
| **Execution Mode** | Local (Python + Alembic + Jinja2) |
| **Input Schema** | `d9/tools/migration_input.json` |
| **Output Schema** | `d9/tools/migration_output.json` |
| **Side Effects** | Migration file writes; migration registry update |
| **Auth** | JWT RS256 + RBAC `forwardengineer:migrate` |
| **Rate Limits** | Max 10 concurrent generations |
| **Timeout** | 120 seconds (2 minutes) |
| **Retry** | 2× exponential backoff (base 1s, max 15s) |
| **Permissions** | `forwardengineer:migrate`, `forwardengineer:write` |
| **Error Handling** | Fallback: manual migration guide; alert D5 |

```yaml
tool_contract:
  id: TOOL-14
  input:
    module_id: "UUID"
    previous_schema: "string (path or base64)"
    new_schema: "string (path or base64)"
    target_migration_tool: "enum [alembic, flyway, prisma_migrate, typeorm_migration, django_migration]"
    target_database: "enum [postgresql, mysql, sqlite, mongodb]"
    data_migration_required: "boolean (default: false)"
  output:
    migration_files:
      - path: "string"
        content: "string (base64)"
        direction: "enum [up, down]"
    migration_registry:
      version: "string"
      applied_at: "ISO 8601 (nullable)"
    data_migration_helpers:
      - path: "string"
        content: "string (base64)"
    verification_script:
      path: "string"
      content: "string (base64)"
```

---

### TOOL-15: `Refactoring_Engine`

| Field | Value |
|-------|-------|
| **Tool ID** | `TOOL-15` |
| **Name** | `Refactoring_Engine` |
| **Description** | Automated refactoring with AST transformation, pattern migration, service extraction, and behavioral equivalence verification. Supports Python (libcst), TypeScript (ts-morph), Java (JavaParser), Go (gopls), Rust (rustc_ast), C# (Roslyn). |
| **Owner** | ARM-01 (Code Generator), ARM-02 (TDD Enforcer), ARM-04 (Security Hardener) |
| **Execution Mode** | Local (Python + libcst + tree-sitter + custom transformers) |
| **Input Schema** | `d9/tools/refactor_input.json` |
| **Output Schema** | `d9/tools/refactor_output.json` |
| **Side Effects** | File modifications in Git working tree; backup creation; test re-execution |
| **Auth** | JWT RS256 + RBAC `forwardengineer:refactor` |
| **Rate Limits** | Max 4 concurrent refactorings (CPU-intensive) |
| **Timeout** | 600 seconds (10 minutes) |
| **Retry** | 3× exponential backoff (base 2s, max 60s) |
| **Permissions** | `forwardengineer:refactor`, `forwardengineer:write`, `forwardengineer:execute` |
| **Error Handling** | Fallback: refactoring plan without automation; alert D5 + D3 |

```yaml
tool_contract:
  id: TOOL-15
  input:
    module_id: "UUID"
    source_files: "array[string]"
    target_language: "enum [python, typescript, java, go, rust, csharp]"
    refactoring_type: "enum [modernize, extract_service, optimize, migrate_language, remove_duplicate, rename, security_fix]"
    target_pattern: "string (optional)"
    preserve_behavior: "boolean (default: true)"
    test_files: "array[string]"
  output:
    refactored_files:
      - path: "string"
        original_content: "string (base64)"
        new_content: "string (base64)"
        diff: "string"
    behavioral_equivalence:
      verified: "boolean"
      method: "enum [property_tests, mutation_tests, test_suite_comparison, manual]"
      confidence: "float 0.0-1.0"
    complexity_before:
      cyclomatic: "float"
      cognitive: "float"
      lines: "int"
    complexity_after:
      cyclomatic: "float"
      cognitive: "float"
      lines: "int"
    migration_plan: "string (markdown)"
```

---

## 3. Tool Binding Matrix

| Tool | ARM-01 | ARM-02 | ARM-03 | ARM-04 | Total |
|------|--------|--------|--------|--------|-------|
| `CodeGenerator` | ✅ | — | — | — | 1 |
| `TDD_Scaffold` | ✅ | ✅ | — | — | 2 |
| `TestRunner` | ✅ | ✅ | — | — | 2 |
| `CoverageAnalyzer` | ✅ | ✅ | — | — | 2 |
| `API_Spec_Generator` | — | — | ✅ | — | 1 |
| `OpenAPI_Validator` | — | — | ✅ | — | 1 |
| `Security_Scanner` | ✅ | ✅ | — | ✅ | 3 |
| `OWASP_Checker` | — | — | — | ✅ | 1 |
| `CWE_Detector` | — | — | — | ✅ | 1 |
| `Input_Validator` | ✅ | — | ✅ | ✅ | 3 |
| `Output_Encoder` | — | — | — | ✅ | 1 |
| `Crypto_Implementer` | — | — | ✅ | ✅ | 2 |
| `Database_Modeler` | ✅ | — | ✅ | — | 2 |
| `Migration_Generator` | ✅ | — | — | — | 1 |
| `Refactoring_Engine` | ✅ | ✅ | — | ✅ | 3 |
| **Total per arm** | **10** | **6** | **5** | **6** | **15** |

---

## 4. Tool Health & Monitoring

| Tool | Health Check Endpoint | Expected Response | Owner (SRE) |
|------|----------------------|-------------------|-------------|
| `CodeGenerator` | `GET /v1/tools/codegenerator/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `TDD_Scaffold` | `GET /v1/tools/tdd_scaffold/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `TestRunner` | `GET /v1/tools/test_runner/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `CoverageAnalyzer` | `GET /v1/tools/coverage/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `API_Spec_Generator` | `GET /v1/tools/api_spec/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `OpenAPI_Validator` | `GET /v1/tools/openapi_validator/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `Security_Scanner` | `GET /v1/tools/security_scanner/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `OWASP_Checker` | `GET /v1/tools/owasp_checker/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `CWE_Detector` | `GET /v1/tools/cwe_detector/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `Input_Validator` | `GET /v1/tools/input_validator/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `Output_Encoder` | `GET /v1/tools/output_encoder/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `Crypto_Implementer` | `GET /v1/tools/crypto/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `Database_Modeler` | `GET /v1/tools/db_modeler/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `Migration_Generator` | `GET /v1/tools/migration/health` | `{"status":"ok","version":"1.0.0"}` | D5 |
| `Refactoring_Engine` | `GET /v1/tools/refactoring/health` | `{"status":"ok","version":"1.0.0"}` | D5 |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Engineering Critical
**Next Review:** 2026-07-28
