# SKILL_REGISTRY.md
## Persona D9 — The Forward Engineer | Skill Definitions

**Version:** 1.0.0
**Status:** Draft
**Date:** 2026-06-28
**Owner:** D9 The Forward Engineer
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Master Strategy:** `C:\KimiWork Projects\GAI-OBSERVE-DESIGN\skills-hooks-plugins-strategy\STRATEGY.md`

---

## 1. Skill Registry Overview

All skills leveraged by D9 arms are defined in this document. Each skill has a trigger, input/output contract, procedure, quality gates, error handling, evidence requirements, and usage examples. Skills are mapped from the master strategy's skill registry to D9-specific use cases.

---

## 2. Skill Definitions

### ProductionCodeGeneration

```yaml
skill:
  name: "ProductionCodeGeneration"
  description: "Generate production code from specifications with clean architecture, design patterns, and best practices across Python, TypeScript, Java, Go, Rust, and C#"
  owner: "D9 The Forward Engineer"
  trigger: "specification_ingestion OR code_generation_request OR refactoring_request"
  input:
    schema: "CodeGenerationRequest"
    fields:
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
  output:
    schema: "CodeGenerationResponse"
    fields:
      module_id: "UUID"
      files: "array[CodeFile]"
      dependencies: "array[Dependency]"
      build_instructions: "string"
      run_instructions: "string"
      code_quality_score: "float 0.0-1.0"
      estimated_coverage: "float 0.0-100.0"
      security_scan_status: "enum [pass, warn, fail]"
  procedure:
    - "Parse specification into structured requirements using NLP and formal methods"
    - "Select technology stack and architectural patterns based on constraints and domain"
    - "Design module structure (controllers, services, repositories, models, utilities)"
    - "Generate implementation with type hints, docstrings, error handling, logging, and metrics"
    - "Generate unit tests for each public function and method"
    - "Run security scan (Bandit, Semgrep) on generated code"
    - "Generate documentation (README, API docs, architecture notes)"
    - "Compute code quality score and estimated coverage"
  quality_gates:
    - "All functions < 50 lines of code"
    - "Cyclomatic complexity < 10 per function"
    - "Type coverage > 80%"
    - "Security scan: 0 critical, 0 high vulnerabilities"
    - "All public APIs have docstrings"
    - "All dependencies are pinned with version constraints"
  error_handling:
    on_spec_ambiguity: "request clarification from P1 Router or escalate to G3 Synthesist"
    on_generation_failure: "retry with simplified spec; fallback to stub + TODO comments; escalate to human after 3 failures"
    on_security_findings: "auto-fix if pattern known; flag for D2 review if novel; escalate if CVSS >= 7.0"
  evidence:
    - "Generated source code files"
    - "Security scan reports"
    - "Code quality metrics"
    - "Dependency manifest"
  example:
    request: "{spec_id: 'spec-notification-service-001', spec_type: 'user_story', spec_content: 'As a user, I want to send notifications via email, SMS, and push...', target_language: 'python', target_framework: 'fastapi', output_scope: {modules: ['api', 'services', 'repositories'], tests: true, docs: true, security_review: true, database_models: true, api_spec: true}}"
    response: "{module_id: 'mod-001', files: [{path: 'api/routes.py', content: '...'}, {path: 'services/notification.py', content: '...'}], code_quality_score: 0.94, estimated_coverage: 87.0, security_scan_status: 'pass'}"
```

---

### TDD_Enforcement

```yaml
skill:
  name: "TDD_Enforcement"
  description: "Enforce test-driven development with unit tests, integration tests, E2E tests, property-based tests, and contract tests. Optimize coverage and mutation score."
  owner: "D9 The Forward Engineer"
  trigger: "code_generation_complete OR test_request OR coverage_threshold_breach"
  input:
    schema: "TDDRequest"
    fields:
      module_id: "UUID"
      code_under_test: "array[string]"
      target_language: "enum [python, typescript, java, go, rust, csharp]"
      test_framework: "enum [pytest, jest, junit, go_test, cargo_test, xunit]"
      test_depth:
        unit: "boolean"
        integration: "boolean"
        e2e: "boolean"
        property_based: "boolean"
        contract: "boolean"
      coverage_target: "float (default: 80.0)"
      mutation_target: "float (default: 60.0)"
  output:
    schema: "TDDResponse"
    fields:
      test_files: "array[TestFile]"
      fixture_files: "array[FixtureFile]"
      test_results:
        total: "int"
        passed: "int"
        failed: "int"
        skipped: "int"
        flaky: "int"
      coverage:
        line: "float"
        branch: "float"
        condition: "float"
        path: "float"
      mutation_score: "float"
      quality_verdict: "enum [pass, fail, partial]"
  procedure:
    - "Parse code under test to identify testable units (functions, classes, endpoints)"
    - "Generate failing unit tests from requirements and docstrings"
    - "Generate implementation stubs if not existing"
    - "Run tests expecting failure (Red phase)"
    - "Implement or fix code to pass tests (Green phase)"
    - "Run tests expecting success"
    - "Generate integration tests for module boundaries"
    - "Generate E2E tests for critical user flows"
    - "Generate property-based tests with Hypothesis/fast-check for complex logic"
    - "Generate contract tests with Pact for API endpoints"
    - "Optimize coverage to meet target by generating additional tests for gaps"
    - "Run mutation testing to verify test quality"
    - "Detect and fix flaky tests with statistical analysis"
  quality_gates:
    - "Test coverage >= target (default 80%)"
    - "All tests pass deterministically"
    - "Zero flaky tests (pass rate > 95% across 10 runs)"
    - "Mutation score >= target (default 60%)"
    - "Average test duration < 100ms per test"
    - "Test suite completes < 5 minutes"
    - "No secrets in test fixtures"
    - "All mocks are verified and have assertions"
  error_handling:
    on_test_failure: "analyze failure type; regenerate test if test error; fix implementation if code error"
    on_coverage_gap: "identify uncovered lines; generate targeted tests; escalate to D7 if coverage unattainable"
    on_flaky_test: "isolate and fix non-determinism; retry with different strategies; flag for manual review if persists"
  evidence:
    - "Test source files"
    - "Coverage reports (HTML, XML, JSON)"
    - "Mutation test reports"
    - "Flaky test detection logs"
    - "CI pipeline execution records"
  example:
    request: "{module_id: 'mod-001', code_under_test: ['services/notification.py', 'api/routes.py'], target_language: 'python', test_framework: 'pytest', test_depth: {unit: true, integration: true, e2e: true, property_based: true, contract: true}, coverage_target: 80.0, mutation_target: 60.0}"
    response: "{test_files: [{path: 'tests/test_notification.py', content: '...'}], test_results: {total: 72, passed: 72, failed: 0, skipped: 0, flaky: 0}, coverage: {line: 87.0, branch: 82.0, condition: 78.0, path: 65.0}, mutation_score: 64.0, quality_verdict: 'pass'}"
```

---

### API_Design

```yaml
skill:
  name: "API_Design"
  description: "Design and implement REST, GraphQL, gRPC, WebSocket, and AsyncAPI with OpenAPI specs, examples, error handling, and rate limiting"
  owner: "D9 The Forward Engineer"
  trigger: "api_specification_request OR service_requires_api OR api_change_detected"
  input:
    schema: "APIDesignRequest"
    fields:
      spec_id: "UUID"
      api_type: "enum [rest, graphql, grpc, websocket, asyncapi]"
      domain: "string"
      operations: "array[APIOperation]"
      authn: "enum [none, jwt, oauth2, api_key, mtls]"
      authz: "enum [none, rbac, abac, policy]"
      rate_limiting: "object"
      target_language: "enum [python, typescript, java, go, rust, csharp]"
      target_framework: "enum [fastapi, express, nestjs, spring, gin, actix, aspnet]"
      backward_compatible: "boolean"
  output:
    schema: "APIDesignResponse"
    fields:
      spec_file: "CodeFile"
      implementation_files: "array[CodeFile]"
      test_files: "array[TestFile]"
      validation_status: "enum [valid, invalid, warnings]"
      endpoints_count: "int"
      schemas_count: "int"
      examples_count: "int"
      security_score: "float 0.0-1.0"
      performance_p95_ms: "int"
  procedure:
    - "Analyze domain requirements and data model"
    - "Select protocol based on use case (query-heavy = GraphQL, real-time = WebSocket, microservices = gRPC)"
    - "Design resource model and endpoint/method structure"
    - "Design request/response schemas with Pydantic/JSON Schema/Protobuf"
    - "Design error handling with standardized error responses and status codes"
    - "Design authentication and authorization mechanisms"
    - "Design rate limiting and caching strategy"
    - "Generate OpenAPI 3.1 / AsyncAPI 2.6 / GraphQL SDL / .proto specification"
    - "Generate implementation (routes, controllers, services, middleware)"
    - "Generate integration tests for all endpoints"
    - "Validate spec with official validator and security best practices"
  quality_gates:
    - "Spec validates with OpenAPI 3.1 / AsyncAPI 2.6 / GraphQL spec"
    - "All endpoints have request/response examples"
    - "All error responses are documented with schemas"
    - "Rate limiting is defined and configured"
    - "Authentication and authorization are implemented"
    - "Backward compatible if required (no breaking changes without version bump)"
    - "P95 latency < 200ms for read operations"
  error_handling:
    on_domain_ambiguity: "delegate to G3 Synthesist for domain model clarification"
    on_protocol_selection_dispute: "fallback to REST as default; flag for architecture review"
    on_spec_validation_failure: "fix spec errors and regenerate; escalate to manual review if complex"
  evidence:
    - "OpenAPI/AsyncAPI/GraphQL/.proto specification files"
    - "API implementation source files"
    - "Integration test files"
    - "Validation reports"
    - "Performance benchmark results"
  example:
    request: "{spec_id: 'spec-api-001', api_type: 'rest', domain: 'notifications', operations: [{name: 'send_notification', method: 'POST', path: '/notifications', request_schema: '{recipient, channel, template, data}', response_schema: '{id, status, scheduled_at}'}], authn: 'jwt', authz: 'rbac', rate_limiting: {strategy: 'token_bucket', rpm: 100}, target_language: 'python', target_framework: 'fastapi', backward_compatible: true}"
    response: "{spec_file: {path: 'openapi.yaml', content: '...'}, implementation_files: [{path: 'api/routes.py', content: '...'}], endpoints_count: 8, schemas_count: 12, examples_count: 23, security_score: 0.98, performance_p95_ms: 120}"
```

---

### Security_Hardening

```yaml
skill:
  name: "Security_Hardening"
  description: "Apply OWASP Top 10, CWE patterns, secure defaults, input validation, output encoding, authn/authz, and cryptography to generated code"
  owner: "D9 The Forward Engineer"
  trigger: "code_generation_complete OR security_scan_request OR vulnerability_detected OR d2_security_implement_hook"
  input:
    schema: "SecurityHardeningRequest"
    fields:
      module_id: "UUID"
      source_files: "array[string]"
      target_language: "enum [python, typescript, java, go, rust, csharp]"
      security_requirements:
        owasp_level: "enum [top10, asvs_level1, asvs_level2, asvs_level3]"
        cwe_categories: "array[string]"
        compliance_framework: "enum [soc2, iso27001, gdpr, hipaa, pci_dss, none]"
        authn_required: "boolean"
        authz_required: "boolean"
        encryption_required: "boolean"
        input_validation_required: "boolean"
        output_encoding_required: "boolean"
  output:
    schema: "SecurityHardeningResponse"
    fields:
      hardened_files: "array[CodeFile]"
      patches: "array[Patch]"
      security_report:
        findings: "array[SecurityFinding]"
        owasp_compliance: "enum [pass, fail, partial]"
        cwe_coverage: "float 0.0-1.0"
        dependency_vulns: "int"
        secrets_found: "int"
      verification_tests: "array[TestFile]"
      score: "float 0.0-1.0"
  procedure:
    - "Run SAST scan (Bandit, Semgrep) on all source files"
    - "Check OWASP Top 10 / ASVS compliance with pattern matching"
    - "Check CWE patterns with CVSS scoring and fix suggestions"
    - "Generate input validation with Pydantic/dataclass/JSON Schema including security constraints (length, regex, sanitize)"
    - "Generate output encoding (Jinja2 autoescape, HTML entities, JSON encoding, CSP headers)"
    - "Generate authentication (JWT RS256 with refresh tokens, OAuth2 PKCE)"
    - "Generate authorization (RBAC with principle of least privilege, ABAC policies)"
    - "Generate cryptography (AES-256-GCM, Argon2, bcrypt, HMAC-SHA256) with secure defaults and key rotation"
    - "Run dependency audit (safety, npm audit, OWASP Dependency-Check)"
    - "Scan for secrets in code and test fixtures (truffleHog, detect-secrets)"
    - "Re-scan and verify 0 critical/high findings"
    - "Generate verification tests for all security fixes"
  quality_gates:
    - "0 critical vulnerabilities"
    - "0 high vulnerabilities"
    - "< 5 medium vulnerabilities"
    - "All inputs validated with type and constraint checks"
    - "All outputs encoded with appropriate escaping"
    - "Secrets scan: 0 findings"
    - "Dependency audit: 0 known CVEs >= medium"
    - "OWASP compliance: pass"
    - "CWE coverage >= 90%"
  error_handling:
    on_critical_vulnerability: "auto-fix if known pattern; immediately escalate to D2 if CVSS >= 7.0 or novel"
    on_high_vulnerability: "auto-fix if known pattern; flag for D2 review within 24h"
    on_dependency_vuln: "generate updated dependency manifest with compatibility tests; flag for D2 if breaking change"
    on_secret_found: "immediately remove secret; rotate if exposed; regenerate with Vault integration; alert D2 + P2"
  evidence:
    - "Hardened source code files"
    - "Security patch diffs"
    - "SAST scan reports (Bandit, Semgrep)"
    - "OWASP compliance report"
    - "CWE detection report"
    - "Dependency audit report"
    - "Secrets scan report"
    - "Verification test results"
  example:
    request: "{module_id: 'mod-001', source_files: ['api/routes.py', 'services/notification.py'], target_language: 'python', security_requirements: {owasp_level: 'top10', cwe_categories: ['CWE-89', 'CWE-79', 'CWE-287'], compliance_framework: 'gdpr', authn_required: true, authz_required: true, encryption_required: true, input_validation_required: true, output_encoding_required: true}}"
    response: "{hardened_files: [{path: 'api/routes.py', content: '...'}], patches: [{file: 'api/routes.py', diff: '...'}], security_report: {findings: [], owasp_compliance: 'pass', cwe_coverage: 0.95, dependency_vulns: 0, secrets_found: 0}, score: 0.98}"
```

---

### Database_Modeling

```yaml
skill:
  name: "Database_Modeling"
  description: "Design database schemas, ORM models, indexes, constraints, and migration scripts with query optimization and data integrity"
  owner: "D9 The Forward Engineer"
  trigger: "data_layer_required OR schema_change_request OR performance_optimization_request"
  input:
    schema: "DatabaseModelingRequest"
    fields:
      module_id: "UUID"
      data_model: "ER diagram description or JSON schema"
      target_database: "enum [postgresql, mysql, sqlite, mongodb]"
      target_orm: "enum [sqlalchemy, prisma, typeorm, django_orm, mongodb_pymongo]"
      target_language: "enum [python, typescript, java, go, rust, csharp]"
      normalization: "enum [1nf, 2nf, 3nf, denormalized]"
      indexing_strategy: "enum [auto, manual, hybrid]"
      migration_required: "boolean"
  output:
    schema: "DatabaseModelingResponse"
    fields:
      schema_sql: "CodeFile"
      orm_models: "array[CodeFile]"
      migration_files: "array[CodeFile]"
      indexes: "array[Index]"
      constraints: "array[Constraint]"
      query_optimizations: "array[QueryOptimization]"
      seed_data: "array[CodeFile]"
  procedure:
    - "Analyze data requirements, relationships, and cardinality"
    - "Design normalized schema (3NF default) with tables, columns, and types"
    - "Select indexes based on query patterns (primary, foreign, composite, partial)"
    - "Define constraints (PK, FK, unique, check, not null)"
    - "Generate ORM models with type-safe definitions and relationships"
    - "Generate migration scripts (Alembic, Flyway, Prisma Migrate, TypeORM) with rollback support"
    - "Generate seed data for development and testing"
    - "Validate with query plan analysis for common access patterns"
    - "Check for N+1 query anti-patterns and eager loading recommendations"
  quality_gates:
    - "All tables have primary keys"
    - "All foreign keys have defined constraints with ON DELETE/UPDATE actions"
    - "Indexes cover all WHERE, JOIN, and ORDER BY patterns"
    - "Migrations are reversible (down script provided)"
    - "No N+1 query patterns in generated ORM usage"
    - "Data types are appropriate for domain (no TEXT for dates, no VARCHAR for enums)"
  error_handling:
    on_complex_transaction: "flag for manual review; generate partial schema with notes"
    on_migration_conflict: "generate merge migration; flag for D3 Delivery Captain review"
    on_orm_limitation: "fallback to raw SQL with type-safe wrappers; document limitation"
  evidence:
    - "SQL DDL files"
    - "ORM model files"
    - "Migration scripts (up/down)"
    - "Query plan analysis results"
    - "Seed data files"
  example:
    request: "{module_id: 'mod-001', data_model: 'notifications, templates, schedules, channels, users with relationships', target_database: 'postgresql', target_orm: 'sqlalchemy', target_language: 'python', normalization: '3nf', indexing_strategy: 'hybrid', migration_required: true}"
    response: "{schema_sql: {path: 'schema.sql', content: '...'}, orm_models: [{path: 'models/notification.py', content: '...'}], migration_files: [{path: 'alembic/versions/001_initial.py', content: '...'}], indexes: [{table: 'notifications', columns: ['scheduled_at'], type: 'btree'}], constraints: [{table: 'notifications', type: 'foreign_key', definition: 'FOREIGN KEY (template_id) REFERENCES templates(id) ON DELETE SET NULL'}]}"
```

---

### Code_Refactoring

```yaml
skill:
  name: "Code_Refactoring"
  description: "Modernize legacy code with AST transformation, pattern migration, service extraction, and behavioral equivalence verification"
  owner: "D9 The Forward Engineer"
  trigger: "legacy_code_modernization_request OR tech_debt_threshold_breach OR pattern_migration_request"
  input:
    schema: "RefactoringRequest"
    fields:
      module_id: "UUID"
      source_files: "array[string]"
      target_language: "enum [python, typescript, java, go, rust, csharp]"
      refactoring_type: "enum [modernize, extract_service, optimize, migrate_language, remove_duplicate, rename, security_fix]"
      target_pattern: "string (optional)"
      preserve_behavior: "boolean (default: true)"
      test_files: "array[string]"
  output:
    schema: "RefactoringResponse"
    fields:
      refactored_files: "array[RefactoredFile]"
      behavioral_equivalence:
        verified: "boolean"
        method: "string"
        confidence: "float"
      complexity_before: "ComplexityMetrics"
      complexity_after: "ComplexityMetrics"
      migration_plan: "string"
  procedure:
    - "Parse legacy code into Abstract Syntax Tree (AST)"
    - "Identify anti-patterns and tech debt (code smells, complexity, duplication)"
    - "Design target architecture and migration strategy"
    - "Apply AST transformations (extract method, inline variable, replace conditional with polymorphism)"
    - "Verify behavioral equivalence with property tests, mutation tests, or test suite comparison"
    - "Generate migration plan with step-by-step implementation guide"
    - "Run full test suite to ensure no regressions"
    - "Generate before/after complexity comparison report"
  quality_gates:
    - "All original tests pass after refactoring"
    - "No behavioral changes (verified by equivalence checking)"
    - "Cyclomatic complexity reduced or maintained"
    - "Cognitive complexity reduced or maintained"
    - "Type coverage increased or maintained"
    - "No new security vulnerabilities introduced"
  error_handling:
    on_equivalence_failure: "revert changes; generate partial refactoring with manual steps; flag for human review"
    on_test_regression: "analyze failing tests; fix if test was brittle; revert if behavior changed"
    on_merge_conflict: "generate conflict resolution guide; flag for manual review"
  evidence:
    - "Refactored source files with diffs"
    - "Behavioral equivalence verification report"
    - "Complexity before/after comparison"
    - "Migration plan document"
    - "Test execution results"
  example:
    request: "{module_id: 'mod-legacy-001', source_files: ['legacy/auth.py', 'legacy/user_service.py'], target_language: 'python', refactoring_type: 'modernize', preserve_behavior: true, test_files: ['tests/test_auth.py']}"
    response: "{refactored_files: [{path: 'auth.py', original_content: '...', new_content: '...', diff: '...'}], behavioral_equivalence: {verified: true, method: 'test_suite_comparison', confidence: 0.97}, complexity_before: {cyclomatic: 45, cognitive: 38, lines: 1200}, complexity_after: {cyclomatic: 28, cognitive: 22, lines: 950}, migration_plan: '...'}"
```

---

### Formal_Specification

```yaml
skill:
  name: "Formal_Specification"
  description: "Generate machine-readable formal specifications from natural language requirements with property-based tests and verification"
  owner: "D9 The Forward Engineer"
  trigger: "formal_specification_request OR critical_system_design OR compliance_verification_required"
  input:
    schema: "FormalSpecRequest"
    fields:
      spec_id: "UUID"
      requirements: "array[string]"
      formalism: "enum [tla_plus, alloy, coq, property_based, contract_based]"
      target_language: "enum [python, typescript, java, go, rust, csharp]"
      verification_scope: "enum [safety, liveness, both]"
  output:
    schema: "FormalSpecResponse"
    fields:
      formal_model: "CodeFile"
      property_tests: "array[TestFile]"
      traceability_matrix: "array[TraceabilityEntry]"
      consistency_verdict: "enum [consistent, inconsistent, unknown]"
      verification_coverage: "float 0.0-1.0"
  procedure:
    - "Parse natural language requirements into logical predicates and invariants"
    - "Select formalism based on system properties (TLA+ for distributed, Alloy for relational, Coq for functional correctness)"
    - "Generate formal model with states, transitions, and invariants"
    - "Generate property-based tests (Hypothesis, fast-check) from invariants"
    - "Verify model consistency with model checker or theorem prover"
    - "Generate traceability matrix mapping requirements to formal properties"
    - "Document assumptions and limitations"
  quality_gates:
    - "Formal model is syntactically valid"
    - "Model is consistent (no contradictions)"
    - "All requirements are traceable to at least one formal property"
    - "Property tests exercise all invariants"
    - "Verification coverage >= 90%"
  error_handling:
    on_inconsistency: "report contradictions with counterexamples; suggest requirement relaxation or clarification"
    on_unverifiable_property: "fallback to testing with increased sample size; flag for formal methods expert review"
    on_formalism_limitation: "select alternative formalism; document trade-offs"
  evidence:
    - "Formal model files (TLA+, Alloy, Coq)"
    - "Property test files"
    - "Traceability matrix"
    - "Model checker output"
    - "Counterexample reports"
  example:
    request: "{spec_id: 'spec-formal-001', requirements: ['The system must ensure exactly-once delivery', 'Messages must be processed in order', 'No message loss is allowed'], formalism: 'tla_plus', target_language: 'python', verification_scope: 'both'}"
    response: "{formal_model: {path: 'specs/notification_system.tla', content: '...'}, property_tests: [{path: 'tests/test_delivery_properties.py', content: '...'}], traceability_matrix: [{requirement: 'exactly-once delivery', property: 'DeliveryInvariant', verified: true}], consistency_verdict: 'consistent', verification_coverage: 0.95}"
```

---

### Code_Review

```yaml
skill:
  name: "Code_Review"
  description: "Automated code review with linting, static analysis, complexity metrics, style enforcement, and security pattern checking"
  owner: "D9 The Forward Engineer"
  trigger: "code_generation_complete OR pull_request_created OR scheduled_review"
  input:
    schema: "CodeReviewRequest"
    fields:
      module_id: "UUID"
      source_files: "array[string]"
      target_language: "enum [python, typescript, java, go, rust, csharp]"
      style_guide: "enum [pep8, google, airbnb, standard, custom]"
      review_focus: "array[enum [linting, types, complexity, security, performance, documentation]]"
  output:
    schema: "CodeReviewResponse"
    fields:
      review_report: "ReviewReport"
      auto_fixes: "array[Patch]"
      manual_fixes_required: "array[ManualFix]"
      score: "float 0.0-1.0"
      verdict: "enum [approved, approved_with_comments, changes_requested]"
  procedure:
    - "Run linter (ruff, black, ESLint, golint, clippy, dotnet format)"
    - "Run static type checker (mypy, pyright, tsc, go vet, rust-analyzer)"
    - "Compute complexity metrics (radon, cyclomatic, cognitive)"
    - "Check style guide compliance"
    - "Check security patterns (injection, auth, crypto)"
    - "Check performance anti-patterns (N+1, memory leaks, blocking I/O)"
    - "Check documentation completeness (docstrings, comments, README)"
    - "Generate review report with actionable fixes"
    - "Apply auto-fixes where safe (formatting, import sorting, simple refactors)"
    - "Flag manual fixes for human review"
  quality_gates:
    - "Zero linter errors (warnings allowed with justification)"
    - "Type safety passes (no unhandled Any types)"
    - "Cyclomatic complexity < 10 per function"
    - "Cognitive complexity < 15 per function"
    - "Style guide compliance 100%"
    - "No security warnings (Bandit/Semgrep high/critical)"
    - "All public APIs have docstrings"
  error_handling:
    on_linter_failure: "apply auto-fixes; report remaining issues with line numbers and suggestions"
    on_type_error: "generate type stub or cast if safe; flag for manual annotation if complex"
    on_complexity_exceeded: "suggest extraction; generate refactored version if automated"
  evidence:
    - "Review report markdown"
    - "Auto-fix patch files"
    - "Linter output logs"
    - "Type checker output logs"
    - "Complexity metrics JSON"
  example:
    request: "{module_id: 'mod-001', source_files: ['api/routes.py', 'services/notification.py'], target_language: 'python', style_guide: 'pep8', review_focus: ['linting', 'types', 'complexity', 'security']}"
    response: "{review_report: {issues: 3, warnings: 12, style_violations: 0}, auto_fixes: [{file: 'api/routes.py', diff: '...'}], manual_fixes_required: [{file: 'services/notification.py', line: 42, issue: 'Cyclomatic complexity 15, consider extracting method'}], score: 0.92, verdict: 'approved_with_comments'}"
```

---

### Documentation_Generation

```yaml
skill:
  name: "Documentation_Generation"
  description: "Generate README, API docs, architecture notes, decision records, usage examples, and runbooks from code and specifications"
  owner: "D9 The Forward Engineer"
  trigger: "code_generation_complete OR documentation_request OR release_preparation"
  input:
    schema: "DocumentationRequest"
    fields:
      module_id: "UUID"
      source_files: "array[string]"
      spec_content: "string"
      doc_types: "array[enum [readme, api_docs, architecture_notes, adr, runbook, examples, tutorial]]"
      target_audience: "enum [developers, operators, executives, regulators]"
      format: "enum [markdown, html, pdf, docx]"
  output:
    schema: "DocumentationResponse"
    fields:
      documents: "array[Document]"
      word_count: "int"
      sections: "array[string]"
      code_examples: "array[CodeExample]"
      search_index: "object"
  procedure:
    - "Extract module signatures, docstrings, and type annotations from source code"
    - "Generate README with setup, usage, architecture, and dependencies"
    - "Generate API documentation from OpenAPI spec or docstrings"
    - "Generate Architecture Decision Records (ADRs) for major design choices"
    - "Generate usage examples that compile and run"
    - "Generate runbook with deployment, monitoring, and troubleshooting steps"
    - "Generate tutorials for onboarding new developers"
    - "Create search index for documentation portal"
  quality_gates:
    - "README covers all public APIs with examples"
    - "All code examples compile and execute successfully"
    - "ADRs reference all major architectural decisions"
    - "Documentation is searchable and indexed"
    - "Runbook covers deployment, monitoring, and common failures"
    - "Audience-appropriate depth (technical for developers, high-level for executives)"
  error_handling:
    on_missing_docstrings: "generate docstrings from type signatures and parameter names; flag for manual review"
    on_example_failure: "fix example to match current API; flag if breaking change detected"
    on_domain_accuracy_question: "flag for G3 or domain expert review"
  evidence:
    - "Generated markdown/HTML/PDF files"
    - "Code example execution logs"
    - "Documentation coverage metrics"
    - "Search index files"
  example:
    request: "{module_id: 'mod-001', source_files: ['api/routes.py', 'services/notification.py'], spec_content: 'Notification service specification...', doc_types: ['readme', 'api_docs', 'adr', 'runbook'], target_audience: 'developers', format: 'markdown'}"
    response: "{documents: [{path: 'README.md', content: '...'}, {path: 'docs/API.md', content: '...'}, {path: 'docs/adr/001-microservice.md', content: '...'}], word_count: 4500, sections: ['Overview', 'Setup', 'API Reference', 'Architecture', 'Deployment', 'Monitoring'], code_examples: [{language: 'python', code: '...', output: '...'}]}"
```

---

### Quality_Check

```yaml
skill:
  name: "Quality_Check"
  description: "Comprehensive quality gate with linting, test coverage, security scan, complexity analysis, and performance benchmarking"
  owner: "D9 The Forward Engineer"
  trigger: "code_generation_complete OR ci_pipeline_trigger OR quality_audit_request"
  input:
    schema: "QualityCheckRequest"
    fields:
      module_id: "UUID"
      source_files: "array[string]"
      test_files: "array[string]"
      target_language: "enum [python, typescript, java, go, rust, csharp]"
      quality_rules:
        coverage_target: "float (default: 80.0)"
        complexity_threshold: "int (default: 10)"
        security_threshold: "enum [none, low, medium, high, critical]"
        performance_budget_ms: "int (default: 200)"
  output:
    schema: "QualityCheckResponse"
    fields:
      scorecard: "QualityScorecard"
      verdict: "enum [pass, fail, partial]"
      gaps: "array[QualityGap]"
      recommendations: "array[string]"
  procedure:
    - "Run all configured linters and formatters"
    - "Run full test suite and collect coverage (line, branch, condition)"
    - "Run security scan (SAST + dependency audit + secrets)"
    - "Compute complexity metrics (cyclomatic, cognitive, Halstead)"
    - "Run performance benchmark on critical paths"
    - "Check documentation completeness"
    - "Generate quality scorecard with weighted scoring"
    - "Pass/fail verdict with detailed rationale and remediation steps"
  quality_gates:
    - "Coverage >= target (default 80%)"
    - "0 critical security issues"
    - "0 high security issues"
    - "Cyclomatic complexity < threshold per function"
    - "All tests pass deterministically"
    - "P95 latency < performance budget"
    - "Documentation completeness >= 90%"
  error_handling:
    on_coverage_gap: "generate additional tests; if gap persists, flag for D7 review"
    on_security_failure: "auto-fix if pattern known; escalate to D2 if CVSS >= 7.0"
    on_complexity_exceeded: "suggest refactor; generate refactored version if automated"
    on_performance_regression: "profile and optimize; flag for D5 SRE review if infrastructure-related"
  evidence:
    - "Quality scorecard JSON"
    - "Linter output logs"
    - "Coverage reports"
    - "Security scan reports"
    - "Complexity metrics JSON"
    - "Performance benchmark results"
  example:
    request: "{module_id: 'mod-001', source_files: ['api/routes.py', 'services/notification.py'], test_files: ['tests/test_notification.py'], target_language: 'python', quality_rules: {coverage_target: 80.0, complexity_threshold: 10, security_threshold: 'medium', performance_budget_ms: 200}}"
    response: "{scorecard: {coverage: 87.0, security: 100, complexity: 95, performance: 88, documentation: 92, overall: 92.4}, verdict: 'pass', gaps: [{type: 'path_coverage', current: 65, target: 80, recommendation: 'Add tests for error paths in api/routes.py'}], recommendations: ['Consider adding property-based tests for edge cases', 'Document retry logic in runbook']}"
```

---

## 3. Skill-to-Arm Mapping

| Skill | ARM-01 | ARM-02 | ARM-03 | ARM-04 | Primary Use |
|-------|--------|--------|--------|--------|-------------|
| ProductionCodeGeneration | ✅ | — | — | — | Generate production code from specs |
| TDD_Enforcement | ✅ | ✅ | — | — | Enforce TDD with tests and coverage |
| API_Design | — | — | ✅ | — | Design and implement APIs |
| Security_Hardening | ✅ | — | — | ✅ | Apply security patterns and fixes |
| Database_Modeling | ✅ | — | ✅ | — | Design schemas and migrations |
| Code_Refactoring | ✅ | — | — | ✅ | Modernize and refactor legacy code |
| Formal_Specification | ✅ | — | — | — | Generate formal specs and property tests |
| Code_Review | ✅ | ✅ | ✅ | ✅ | Automated review across all arms |
| Documentation_Generation | ✅ | ✅ | ✅ | ✅ | Generate docs across all arms |
| Quality_Check | ✅ | ✅ | ✅ | ✅ | Quality gates across all arms |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Next Review:** 2026-07-28
**Classification:** Internal — Skill Registry
