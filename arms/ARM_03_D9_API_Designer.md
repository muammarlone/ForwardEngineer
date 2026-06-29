# ARM-03 — API Designer
## Secondary Agentic Arm | Persona D9 — The Forward Engineer

**Arm ID:** `ARM-03`
**Classification:** Secondary — Supporting
**Status:** Draft
**Parent:** `AGENTIC_ARMS_OVERVIEW.md`
**Persona:** `PERSONA_D9_The_Forward_Engineer.md`

---

## 1. Identity

```yaml
arm_identity:
  id: ARM-03
  name: "API Designer"
  persona_id: D9
  version: "1.0.0"
  purpose: >
    Design and implement APIs across protocols: REST, GraphQL, gRPC, WebSocket, AsyncAPI.
    Generate OpenAPI 3.1 specifications with examples, error responses, rate limiting, and authentication.
    Implement full API stacks: routes, controllers, services, models, validation, authn/authz.
    Ensure API consistency, backward compatibility, and developer experience.
```

---

## 2. Sensors

| Sensor ID | Name | Trigger | Filter | Arm Action | Handler Module |
|-----------|------|---------|--------|------------|---------------|
| `SENS-03-A` | `api_spec_request_sensor` | New API specification request | `api_type` in [rest, graphql, grpc, websocket, asyncapi] | Design and generate API specification | `sensors.api_spec_handler` |
| `SENS-03-B` | `code_gen_api_sensor` | ARM-01 generates service requiring API | `api_spec_required=true` in output_scope | Generate full API implementation for service | `sensors.code_gen_api_handler` |
| `SENS-03-C` | `api_change_sensor` | Git webhook: API-related files changed | Files: `openapi.yaml`, `*.proto`, `*.graphql`, `routes/*` | Validate backward compatibility, regenerate client SDKs | `sensors.api_change_handler` |
| `SENS-03-D` | `manual_api_design_sensor` | API POST `/v1/engineering/api` | Valid JWT + RBAC `forwardengineer:api` | Design API from inline request body | `sensors.manual_api_handler` |
| `SENS-03-E` | `contract_test_api_sensor` | ARM-02 generates contract tests | Pact broker missing consumer/provider contract | Generate API contract spec for Pact | `sensors.contract_api_handler` |
| `SENS-03-F` | `performance_api_sensor` | API latency > threshold | API managed by D9 | Optimize API design, add caching, pagination | `sensors.performance_api_handler` |
| `SENS-03-G` | `deprecated_api_sensor` | Scheduled scan for deprecated endpoints | APIs with `deprecated=true` or no traffic > 90 days | Generate deprecation plan and migration guide | `sensors.deprecation_handler` |
| `SENS-03-H` | `cross_persona_api_sensor` | Hook: `g3_to_d9_api_pattern_v1` | G3 requests API pattern implementation | Implement API pattern from knowledge base | `sensors.hook_api_handler` |

### Sensor Event Schemas

```yaml
api_design_sensor_event:
  spec_id: "UUID"
  api_type: "enum [rest, graphql, grpc, websocket, asyncapi]"
  domain: "string"
  operations:
    - name: "string"
      method: "enum [GET, POST, PUT, PATCH, DELETE, SUBSCRIBE, MUTATION, QUERY]"
      path: "string"
      description: "string"
      request_schema: "JSONSchema or Protobuf or GraphQL type"
      response_schema: "JSONSchema or Protobuf or GraphQL type"
      error_schemas: "array[JSONSchema]"
      examples: "array[object]"
  authn: "enum [none, jwt, oauth2, api_key, mtls]"
  authz: "enum [none, rbac, abac, policy]"
  rate_limiting:
    - strategy: "enum [token_bucket, fixed_window, sliding_window]"
      requests_per_minute: "int"
      burst: "int"
  target_language: "enum [python, typescript, java, go, rust, csharp]"
  target_framework: "enum [fastapi, express, nestjs, spring, gin, actix, aspnet]"
  backward_compatibility: "boolean"
  existing_api_version: "string (semver, optional)"
```

---

## 3. Tools

| Tool ID | Name | Description | Input Schema | Output Schema | Timeout | Retry | Permissions | Error Handling |
|---------|------|-------------|-------------|-------------|---------|-------|-------------|---------------|
| `TOOL-05` | `API_Spec_Generator` | Generate OpenAPI 3.1, AsyncAPI, GraphQL schema from requirements or code | `d9/tools/api_spec_input.json` | `d9/tools/api_spec_output.json` | 180s | 3× exponential | `forwardengineer:api` | Fallback: manual spec template |
| `TOOL-06` | `OpenAPI_Validator` | Validate OpenAPI specs for correctness, completeness, and security | `d9/tools/openapi_validate_input.json` | `d9/tools/openapi_validate_output.json` | 60s | 2× fixed | `forwardengineer:validate` | Fallback: validation warnings list |
| `TOOL-07` | `Security_Scanner` | SAST scan of API implementation (injection, auth bypass, mass assignment) | `d9/tools/security_scan_input.json` | `d9/tools/security_scan_output.json` | 300s | 2× exponential | `forwardengineer:scan` | Fallback: manual review flag |
| `TOOL-08` | `OWASP_Checker` | Verify OWASP API Security Top 10 compliance | `d9/tools/owasp_check_input.json` | `d9/tools/owasp_check_output.json` | 180s | 2× exponential | `forwardengineer:compliance` | Fallback: OWASP API gap list |
| `TOOL-10` | `Input_Validator` | Generate Pydantic/dataclass/JSON Schema input validation for API endpoints | `d9/tools/input_validate_input.json` | `d9/tools/input_validate_output.json` | 120s | 2× exponential | `forwardengineer:validate` | Fallback: basic type hints |
| `TOOL-11` | `Output_Encoder` | Generate safe output encoding for API responses (JSON encoding, content-type) | `d9/tools/output_encode_input.json` | `d9/tools/output_encode_output.json` | 60s | 2× fixed | `forwardengineer:encode` | Fallback: JSON encoding |
| `TOOL-12` | `Crypto_Implementer` | Generate API authentication (JWT, OAuth2, API key) with secure defaults | `d9/tools/crypto_input.json` | `d9/tools/crypto_output.json` | 120s | 2× exponential | `forwardengineer:crypto` | Fallback: reference to auth library docs |
| `TOOL-13` | `Database_Modeler` | Generate API data models, ORM integration, and query optimization | `d9/tools/db_model_input.json` | `d9/tools/db_model_output.json` | 180s | 3× exponential | `forwardengineer:model` | Fallback: raw SQL DDL |
| `TOOL-15` | `Refactoring_Engine` | Refactor API implementations for performance, consistency, and standards | `d9/tools/refactor_input.json` | `d9/tools/refactor_output.json` | 600s | 3× exponential | `forwardengineer:refactor` | Fallback: refactoring plan |

### Additional API-Specific Tool References

| Tool ID | Name | Description | Input Schema | Output Schema | Timeout | Retry | Permissions | Error Handling |
|---------|------|-------------|-------------|-------------|---------|-------|-------------|---------------|
| `TOOL-21` | `GraphQL_Resolver_Generator` | Generate GraphQL resolvers, type definitions, and DataLoader patterns | `d9/tools/graphql_resolver_input.json` | `d9/tools/graphql_resolver_output.json` | 180s | 2× exponential | `forwardengineer:graphql` | Fallback: resolver stubs |
| `TOOL-22` | `gRPC_Service_Generator` | Generate Protocol Buffers, gRPC services, and client stubs | `d9/tools/grpc_service_input.json` | `d9/tools/grpc_service_output.json` | 180s | 2× exponential | `forwardengineer:grpc` | Fallback: proto definition only |
| `TOOL-23` | `WebSocket_Handler_Generator` | Generate WebSocket event handlers, connection management, and broadcasting | `d9/tools/websocket_input.json` | `d9/tools/websocket_output.json` | 180s | 2× exponential | `forwardengineer:websocket` | Fallback: basic event handler |
| `TOOL-24` | `Rate_Limit_Configurator` | Generate rate limiting configuration (Redis token bucket, sliding window) | `d9/tools/rate_limit_input.json` | `d9/tools/rate_limit_output.json` | 60s | 2× fixed | `forwardengineer:ratelimit` | Fallback: basic fixed window config |
| `TOOL-25` | `API_Client_SDK_Generator` | Generate client SDKs (TypeScript, Python, Java, Go) from OpenAPI spec | `d9/tools/sdk_input.json` | `d9/tools/sdk_output.json` | 180s | 2× exponential | `forwardengineer:sdk` | Fallback: curl examples |
| `TOOL-26` | `Backward_Compatibility_Checker` | Check API backward compatibility between versions | `d9/tools/backward_compat_input.json` | `d9/tools/backward_compat_output.json` | 120s | 2× fixed | `forwardengineer:compat` | Fallback: manual review flag |

---

## 4. Skills

| Skill | Name | Description | Steps | Validation | Error Handling |
|-------|------|-------------|-------|------------|---------------|
| `SKILL-03` | `API_Design` | Design and implement REST, GraphQL, gRPC, WebSocket, AsyncAPI with OpenAPI specs | 1. Analyze domain requirements and data model. 2. Select protocol based on use case. 3. Design resource model and endpoint structure. 4. Design request/response schemas with validation. 5. Design error handling and status codes. 6. Design authentication and authorization. 7. Design rate limiting and caching. 8. Generate OpenAPI/AsyncAPI/GraphQL schema. 9. Generate implementation (routes, controllers, services). 10. Generate integration tests. 11. Validate spec and implementation. | Spec validates with OpenAPI 3.1; all endpoints have examples; error responses documented; rate limiting defined; authn/authz implemented; backward compatible if required | Fallback to simpler protocol (REST over gRPC); manual review flag for complex GraphQL; escalate to G3 if domain ambiguity |
| `SKILL-09` | `Documentation_Generation` | Generate API documentation, developer guides, and migration docs | 1. Extract API endpoints from OpenAPI spec. 2. Generate interactive API docs (Swagger UI, Redoc). 3. Generate developer onboarding guide. 4. Generate changelog and migration guides. 5. Generate Postman collection. 6. Generate code examples in all supported languages. | All endpoints documented; all examples compile and run; changelog covers all breaking changes; docs are searchable | Fallback to minimal API reference; manual review for domain accuracy |
| `SKILL-10` | `Quality_Check` | Validate API quality with spec validation, security, performance, and consistency gates | 1. Validate OpenAPI spec with official validator. 2. Run security scan on API implementation. 3. Check OWASP API Security Top 10. 4. Run performance benchmark on critical endpoints. 5. Check backward compatibility. 6. Generate quality scorecard. | Spec is valid; 0 critical security issues; latency p95 < 200ms; backward compatible if required; consistent naming conventions | Retry with fixes; fallback to manual spec review; escalate to D2 if security gap |

---

## 5. Plugins

| Plugin | Name | Type | Config | Version | Dependencies |
|--------|------|------|--------|---------|-------------|
| `PLUGIN-01` | `Forward_Engineer_Core` | core_engine | FastAPI 0.104.0, Pydantic v2, uvicorn | 1.0.0 | `fastapi>=0.104.0`, `pydantic>=2.0`, `uvicorn[standard]>=0.23.0` |
| `PLUGIN-07` | `OpenAPI_Generator` | spec_generator | OpenAPI 3.1 spec generation and validation | 1.0.0 | `openapi-generator>=7.0.0`, `prance>=23.6.0`, `openapi-spec-validator>=0.6.0` |
| `PLUGIN-08` | `GraphQL_Tools` | api_tools | GraphQL schema generation and resolver scaffolding | 1.0.0 | `graphql>=16.8.0`, `strawberry-graphql>=0.204.0`, `graphene>=3.3.0` |
| `PLUGIN-09` | `gRPC_Tools` | api_tools | Protocol Buffers and gRPC service generation | 1.0.0 | `grpcio>=1.57.0`, `protobuf>=4.24.0`, `grpclib>=0.4.5` |
| `PLUGIN-10` | `OWASP_ZAP` | security_scanner | Dynamic API security testing | 1.0.0 | `zaproxy>=0.0.0`, `docker>=24.0.0` |
| `PLUGIN-11` | `Bandit_Scanner` | sast_scanner | Python static security analysis of API code | 1.0.0 | `bandit>=1.7.5`, `bandit[toml]>=1.7.5` |
| `PLUGIN-12` | `Semgrep_Scanner` | sast_scanner | Multi-language static security analysis of API code | 1.0.0 | `semgrep>=1.37.0`, `docker>=24.0.0` |
| `PLUGIN-13` | `SQLAlchemy_Mapper` | orm_mapper | SQLAlchemy ORM model generation for API data layer | 1.0.0 | `sqlalchemy>=2.0.0`, `alembic>=1.12.0`, `psycopg2-binary>=2.9.0` |
| `PLUGIN-14` | `Prisma_Generator` | orm_mapper | Prisma schema and client generation for API data layer | 1.0.0 | `prisma>=5.2.0`, `@prisma/client>=5.2.0` |
| `PLUGIN-15` | `TypeORM_Generator` | orm_mapper | TypeORM entity generation for API data layer | 1.0.0 | `typeorm>=0.3.17`, `typescript>=5.2.0`, `reflect-metadata>=0.1.13` |

---

## 6. Memory

### 6.1 STM — Active API Design Session Cache

```json
{
  "turn_id": "turn-arm03-20260628-001",
  "timestamp": "2026-06-28T02:00:00Z",
  "persona_id": "D9",
  "arm_id": "ARM-03",
  "spec_id": "spec-notification-api-001",
  "api_type": "rest",
  "target_language": "python",
  "target_framework": "fastapi",
  "design_status": "in_progress",
  "endpoints_designed": 8,
  "schemas_defined": 12,
  "open_api_spec_url": "s3://d9-specs/notification-api-001/openapi.yaml",
  "authn_strategy": "jwt_rs256",
  "authz_strategy": "rbac",
  "rate_limiting": "token_bucket_100rpm",
  "backward_compatible": true,
  "tags": ["fastapi", "rest", "notifications", "openapi"],
  "embedding": [0.56, -0.23, 0.91, ...],
  "ttl_active_seconds": 86400,
  "ttl_recent_seconds": 604800
}
```

### 6.2 LTM — API Pattern Database

```json
{
  "fact_id": "fact-20260628-003",
  "category": "api_pattern",
  "key": "fastapi_notification_rest_api",
  "value": {
    "pattern_name": "FastAPI REST Notification API",
    "api_type": "rest",
    "language": "python",
    "framework": "fastapi",
    "endpoints": [
      {"method": "POST", "path": "/notifications", "auth": "jwt", "rate_limit": 100},
      {"method": "POST", "path": "/notifications/schedule", "auth": "jwt", "rate_limit": 50},
      {"method": "DELETE", "path": "/notifications/{id}", "auth": "jwt", "rate_limit": 100},
      {"method": "GET", "path": "/templates", "auth": "jwt", "rate_limit": 200},
      {"method": "POST", "path": "/templates", "auth": "jwt+admin", "rate_limit": 50},
      {"method": "PUT", "path": "/templates/{id}", "auth": "jwt+admin", "rate_limit": 50},
      {"method": "DELETE", "path": "/templates/{id}", "auth": "jwt+admin", "rate_limit": 50},
      {"method": "POST", "path": "/notifications/batch", "auth": "jwt", "rate_limit": 20}
    ],
    "schemas": 12,
    "examples": 23,
    "error_responses": [400, 401, 403, 404, 429, 500],
    "security_score": 0.98,
    "performance_p95_ms": 120
  },
  "source": "ARM-03-API_Designer",
  "timestamp": "2026-06-28T02:15:00Z",
  "confidence": 0.96,
  "expiry": "2027-06-28T00:00:00Z",
  "spec_id": "spec-notification-api-001",
  "ledger_hash": "sha256:ghi789..."
}
```

### 6.3 EM — API Design Session Record

```json
{
  "session_id": "session-20260628-003",
  "spec_id": "spec-notification-api-001",
  "persona_id": "D9",
  "arm_id": "ARM-03",
  "start_time": "2026-06-28T02:00:00Z",
  "end_time": "2026-06-28T02:45:00Z",
  "api_type": "rest",
  "endpoints": 8,
  "schemas": 12,
  "examples": 23,
  "open_api_spec_lines": 247,
  "implementation_lines": 847,
  "test_lines": 456,
  "security_findings": 0,
  "performance_p95_ms": 120,
  "backward_compatible": true,
  "embedding": [0.56, -0.23, 0.91, ...],
  "compression_ratio": 0.10,
  "ledger_hash": "sha256:ghi789..."
}
```

---

## 7. Actuators

| Output | Format | Destination | Generation Trigger |
|--------|--------|-------------|-------------------|
| **OpenAPI Specification** | YAML/JSON (OpenAPI 3.1) | API registry / Documentation portal | Every API design request |
| **GraphQL Schema** | `.graphql` SDL | Schema registry / Client | Every GraphQL design request |
| **Protocol Buffers** | `.proto` | Proto registry / gRPC | Every gRPC design request |
| **AsyncAPI Spec** | YAML/JSON (AsyncAPI 2.6) | Event registry | Every AsyncAPI design request |
| **API Implementation** | Source files (routes, controllers, services) | Git repository | Every API design request |
| **Client SDK** | TypeScript / Python / Java / Go | Package registry | On SDK generation request |
| **Postman Collection** | JSON | Developer portal / CI | Every REST API design |
| **Integration Tests** | Test files | Git repository / CI | Every API implementation |
| **Rate Limit Config** | YAML/JSON | Infrastructure repo / Redis | Every API design |
| **Ledger Entry** | Hash-chained record | P2 PostgreSQL | Every session completion |

---

## 8. Circuit Breaker

```yaml
circuit_breaker:
  name: "arm_03_cb"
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
    action: "return_openapi_stub"
    stub_template: "d9/fallback_openapi.yaml"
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
      conditions: ["timeout", "transient_error", "spec_validation_retry"]
    fallback:
      enabled: true
      action: "degrade_to_openapi_stub"
      stub_quality: "minimal_valid_openapi_3_1_with_todo"
      conditions: ["persistent_failure", "circuit_open"]
    escalate:
      enabled: true
      target: "G3 The Synthesist"
      conditions: ["domain_ambiguity", "protocol_selection_dispute", "3_failed_retries"]
      notify: ["D5", "P1", "P2"]
    circuit_break:
      enabled: true
      action: "stop_and_queue"
      queue: "d9_arm03_dlq"
      conditions: ["failure_rate > 20%", "consecutive_failures >= 3"]
    compensate:
      enabled: true
      action: "revert_api_changes"
      cleanup: ["delete_openapi_spec", "revert_routes", "restore_previous_version"]
      conditions: ["api_design_aborted", "backward_compatibility_broken"]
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
| API security concerns | D2 Security Architect | `d9_to_d2_security_v1` | {api_spec, implementation, authn_strategy, authz_strategy, endpoints} | Auth bypass risk or broken auth | Async webhook + priority queue | D2 returns security review; D9 applies hardening |
| Domain knowledge gap | G3 The Synthesist | `d9_to_g3_knowledge_v1` | {api_domain, operations, data_model, context} | Domain ambiguity score > 0.7 | Async message queue | G3 returns domain model; D9 designs API per domain model |
| API quality concerns | D1 Quality Engineer | `d9_to_d1_quality_v1` | {api_metrics, latency, consistency, error_rate, spec_completeness} | P95 latency > 500ms or spec incomplete | API POST + 24h SLA | D1 returns quality analysis; D9 optimizes API design |
| Compliance framework requirement | D7 Test Automator | `d9_to_d7_compliance_v1` | {api_spec, compliance_framework, test_requirements} | SOX/PCI/HIPAA API compliance gap | API POST + 48h SLA | D7 returns compliance validation; D9 generates missing evidence |
| Intent routing ambiguity | P1 The Router | `d9_to_p1_intent_v1` | {api_requirements, candidate_protocols, use_case_description} | Confidence < 0.8 | Sync API call | P1 returns clarified intent; D9 selects correct protocol |

---

**Document Owner:** GAI-OBSERVE Advisory Architecture Team
**Classification:** Internal — Engineering Critical
**Next Review:** 2026-07-28
