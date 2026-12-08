# Component Migration Order

[← README](../README.md) · [test-specifications](test-specifications.md) · [validation-criteria](validation-criteria.md) · [remediation-plan](../technical-debt/remediation-plan.md) · [modules](../reference/modules.md)

Order is derived from the dependency graph (leaves first) and risk (lowest blast radius first). It applies both to the recommended modernization (SDK/runtime/security) and to a full re-implementation.

## Table of Contents
- [Guiding Principles](#guiding-principles)
- [Wave Plan](#wave-plan)
- [Dependency-Ordered Component List](#dependency-ordered-component-list)
- [Re-implementation Order](#re-implementation-order)
- [Cut-over Considerations](#cut-over-considerations)

## Guiding Principles
1. Establish a safety net (tests + `cdk synth`/`cdk diff` baselines) before changing behaviour.
2. Remove before you migrate: delete unused packages and dead code first.
3. Change leaf components before shared ones (`lib.js` is shared by 5 functions).
4. Keep the OpenAPI contract and Lambda logical IDs stable during waves 1–3.
5. Security fixes that change API semantics (S2, S3) ship with matching frontend changes.

## Wave Plan

| Wave | Scope | Components | Depends on | Complexity |
|------|-------|-----------|-----------|------------|
| 0 | Baseline | CDK assertion tests, Python unit tests for pure functions, OpenAPI route inventory test | — | Moderate |
| 1 | Hygiene | Remove unused npm/pip deps, dead files, `aws-appsync-alpha`, `aws-sdk` v2 (both packages); declare `uuid`; pin `data_ingestion` requirements | Wave 0 | Low |
| 2 | Runtimes | `EcrImageWaiterFunc` + `TriggerFunction` + `nodePgMigrateLayer` → Node 24; Powertools v3 layer; rebuild layer zips from manifests; `aws-cdk-lib` ≥ 2.260 + aligned amplify-alpha | Wave 1 | Low–Moderate |
| 3 | Dependency CVEs | Python bumps (langchain-core, aiohttp, urllib3, pillow), Vite ≥ 6.4.5, ESLint 9 | Wave 1 | Low–Moderate |
| 4 | Security | AppSync auth; TLS to RDS; ownership checks (shared helper); server-side scoring; ingestion DB role; logging scrub; IAM scoping; `crypto` access codes | Waves 0–2 | Significant |
| 5 | Reliability | Bounded LLM retries, SQS DLQ, process all S3 records, DynamoDB table in CDK, fix admin error paths, Textract IAM | Wave 4 | Moderate |
| 6 | Architecture | Split routers, shared Python layer, incremental ingestion, JOIN-based queries + indexes, LangChain LCEL | Wave 5 | Significant |
| 7 | Frontend majors | React 19 → MUI 7 → React Router 7 → Tailwind 4; API client extraction | Wave 4 (API changes) | Significant |

## Dependency-Ordered Component List
Leaves (no internal dependents) first.

| Order | Component | Internal dependents | Notes |
|-------|-----------|---------------------|-------|
| 1 | `cdk/graphql/schema.graphql` | AppSync | Stable |
| 2 | `db_setup` + migrations | All DB users | Add new migrations (indexes, roles) here |
| 3 | `lambda/ecrImageWaiter` | Container Lambda creation | Node 24 |
| 4 | Authorizers ×3 | All REST routes | Consolidate into one parameterized module |
| 5 | `lambda/lib/lib.js`, `libadmin.js` | 6 Node functions | Add TLS; merge |
| 6 | Cognito triggers (`preSignup`, `addStudentOnSignUp`, `adjustUserRoles`) | Login flow | Fix return contract |
| 7 | Python utility Lambdas (presign, getFiles, deleteFile, deleteModule, deleteLastMessage, getChatLogs, eventNotification) | Frontend | Shared layer + ownership checks |
| 8 | `sqsFunction` → `SQSTrigger` → `NotificationFunction` | Chat-log export | Change together with AppSync auth |
| 9 | `data_ingestion` | `text_generation` (vector data) | Incremental indexing; keep collection naming |
| 10 | `text_generation` | Frontend chat | Server-side scoring |
| 11 | `studentFunction`, `instructorFunction`, `adminFunction` | Frontend | Ownership checks; split |
| 12 | CDK stacks (`ApiGatewayStack` split into Auth/API/AI/Storage constructs) | — | Keep logical IDs or migrate OpenAPI refs together |
| 13 | Frontend | — | Last; consumes all APIs |

## Re-implementation Order
For a full rewrite (e.g., different language/framework), rebuild in this order to preserve data compatibility:
1. Database schema (`000_initial_schema.js`) and PGVector collection naming (`collection = module_id`, record-manager namespace `pgvector/{module_id}`).
2. Identity: Cognito pool, groups, triggers, role reconciliation rules.
3. Admin domain: courses, instructor elevation, instructor enrolment.
4. Instructor domain: concepts, modules (+ Student_Modules fan-out), files, prompt, access codes, students, analytics.
5. Ingestion pipeline (S3 key convention `{course}/{module}/documents/{file}.{ext}`).
6. Student domain: enrolment, sessions, messages, scoring.
7. Text generation (prompt template, competency marker `COMPETENCY ACHIEVED`, session naming).
8. Chat-log export + notifications.
9. Frontend.

## Cut-over Considerations
- **Logical IDs**: OpenAPI integrations reference `studentFunction`, `instructorFunction`, `adminFunction`, `TextGenLambdaDockerFunc`, `DeleteLastMessage`, `GeneratePreSignedURLFunc`, `GetFilesFunction`, `GetChatLogsFunction`, `DeleteFileFunc`, `DeleteModuleFunc`, `sqsFunction`, `NotificationFunction`, and authorizers `studentLambdaAuthorizer`, `instructorLambdaAuthorizer`, `adminLambdaAuthorizer`.
- **Secrets rotation**: `db_setup` rotates `app_rw`/`app_tc` passwords on each deploy; warm Lambdas holding old connections continue until recycled (RDS Proxy re-auth).
- **DynamoDB table name**: changing the SSM value orphans existing chat history unless migrated.
- **Container images**: CloudFormation references `:latest`; pin image digests during migration to allow rollback.
- **RDS TLS**: enable proxy `requireTLS` only after all clients send TLS.
