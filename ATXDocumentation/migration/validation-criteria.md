# Validation Criteria

[← README](../README.md) · [component-order](component-order.md) · [test-specifications](test-specifications.md) · [remediation-plan](../technical-debt/remediation-plan.md)

Criteria for declaring a migration wave (see [component-order](component-order.md#wave-plan)) successful. Each criterion is verifiable statically or through the tests in [test-specifications](test-specifications.md).

## Table of Contents
- [Global Criteria](#global-criteria)
- [Per-Wave Criteria](#per-wave-criteria)
- [Functional Equivalence Checks](#functional-equivalence-checks)
- [Non-Functional Criteria](#non-functional-criteria)
- [Rollback Triggers](#rollback-triggers)

## Global Criteria

| # | Criterion | How to verify |
|---|-----------|---------------|
| G1 | `npx tsc` and `npx cdk synth` succeed for all 6 stacks | CI |
| G2 | `cdk diff` shows only intended changes; overridden logical IDs unchanged | CI review |
| G3 | All OpenAPI operations still resolve to an existing Lambda logical ID | INF-06 |
| G4 | Frontend `npm run build` and `npm run lint` succeed (max-warnings 0) | CI |
| G5 | Container images build; ECR scan has 0 CRITICAL findings (existing gate) | CodeBuild |
| G6 | Dependency scan of resolved versions shows no CRITICAL/HIGH | `npm audit`, `pip-audit` |
| G7 | No new hard-coded secrets; no removal of existing security controls (WAF, authorizers, BlockPublicAccess, encryption) | Review |
| G8 | All tests from the relevant sections of test-specifications pass | CI |

## Per-Wave Criteria

| Wave | Exit criteria |
|------|---------------|
| 0 Baseline | ≥1 CDK assertion test per stack; unit tests TG-01…TG-07, ING-01…ING-03, COG-01…COG-06, AUTH-01…AUTH-04 green against **current** code (documenting current behaviour, incl. known bugs as `xfail`) |
| 1 Hygiene | `grep -r "aws-sdk\"" package.json` empty in `frontend/`, `cdk/`; `@aws-cdk/aws-appsync-alpha` absent; `uuid` declared; dead files removed; `data_ingestion/requirements.txt` fully pinned; builds still pass |
| 2 Runtimes | INF-01 passes (no `nodejs22.x`); Powertools layer ARN is V3; layer zips reproducible from manifests; `aws-cdk-lib` ≥ 2.260.0 |
| 3 Dependency CVEs | G6 passes; ESLint 9 config committed; Vite ≥ 6.4.5 |
| 4 Security | SEC-01…SEC-07 pass; INF-02, INF-03, INF-08 pass; AUTH-05, AUTH-06 pass; access codes from CSPRNG |
| 5 Reliability | TG-09, TG-10, ING-06, ING-07, EXP-04, ADM-05, ADM-06 pass; INF-07, INF-10 pass |
| 6 Architecture | All STU/INS/ADM contract tests pass unchanged against refactored handlers; query count for INS-09 is constant w.r.t. sessions |
| 7 Frontend majors | FE-01…FE-07 pass in Playwright; no console errors; bundle builds without `global` shim |

## Functional Equivalence Checks
Behaviour that must be preserved exactly unless intentionally changed:

| Area | Invariant |
|------|-----------|
| Competency | Marker string `COMPETENCY ACHIEVED`; verdict true ⇒ score 100; no downgrade from 100 |
| Session naming | Generated only after first full exchange; ≤ 30 characters |
| Enrolment | Requires `course_student_access = TRUE`; creates one `Student_Modules` per module |
| Module creation | Fans out `Student_Modules` to all existing enrolments |
| Analytics | Counts only users whose roles contain `student` |
| Role sync | Rules in [behavioral §4](../diagrams/behavioral.md#4-login-role-synchronisation) |
| Ingestion | Vector collection = `module_id`; `source` metadata = embedding-bucket S3 URI of original filename |
| File types | Same 8 allowed extensions |
| Chat-log CSV | Same 8 columns and ordering (`user_id, module_name, session_id, time_sent`) |
| Access code format | `XXXX-XXXX-XXXX-XXXX`, alphabet `A-Z0-9` |
| Response shapes | As in [data-models — Response DTOs](../reference/data-models.md#response-dtos) |

## Non-Functional Criteria

| Aspect | Criterion |
|--------|-----------|
| Latency | Chat turn p95 not worse than baseline (measure before Wave 4) |
| Cost | Ingestion Bedrock/Textract calls per upload ≤ baseline (should drop after incremental indexing) |
| Availability | No downtime for RDS TLS enablement (clients first, then enforce) |
| Security posture | No High findings from [security-patterns](../analysis/security-patterns.md#findings-cwe-mapped) remain open |
| Observability | Alarms exist for Lambda errors, API 5xx, SQS age/DLQ, RDS CPU credits |

## Rollback Triggers
- Any 5xx rate increase on REST stage above baseline after deploy.
- Authorizer `Unauthorized` rate spike for valid users.
- Ingestion failures (DLQ / error logs) for previously supported file types.
- Chat responses missing `llm_verdict` or `session_name`.
- Secrets rotation leaving any function unable to connect.
Rollback path: redeploy previous CDK version; repoint container Lambdas to prior image digest.
