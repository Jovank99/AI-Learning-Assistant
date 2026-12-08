# Architectural & Design Patterns

[← README](../README.md) · [system-overview](system-overview.md) · [components](components.md) · [complexity-analysis](../analysis/complexity-analysis.md)

## Table of Contents
- [Architectural Styles](#architectural-styles)
- [Design Patterns](#design-patterns)
- [Anti-Patterns Identified](#anti-patterns-identified)

## Architectural Styles

| Style | Where | Notes |
|-------|-------|-------|
| Serverless / FaaS | Entire backend | No long-running servers |
| Event-driven | S3 → ingestion Lambda; SQS → export Lambda; AppSync pub/sub | Loose coupling for long-running work |
| API-first (contract-first) | `OpenAPI_Swagger_Definition.yaml` imported via `AWS::Include` | Contract drives API Gateway resources |
| Retrieval-Augmented Generation | `text_generation` + `data_ingestion` | History-aware retriever over PGVector |
| Infrastructure as Code | CDK stacks | Multi-stack with constructor-injected dependencies |
| SPA with BFF-less direct API calls | `frontend/` | Each page builds its own `fetch` URL |

## Design Patterns

| Pattern | Implementation | Location |
|---------|----------------|----------|
| **Front Controller / Command Router** | `switch(httpMethod + " " + resource)` | `studentFunction.js:75`, `instructorFunction.js:82`, `adminFunction.js:34` |
| **Lazy Singleton (connection caching)** | `global.sqlConnection`, module-level `connection`/`db_secret` in Python | `lib.js:25`, every Python `connect_to_db()` |
| **Gatekeeper / Lambda Authorizer** | JWT verify + group filter → IAM policy | `*AuthorizerFunction.js` |
| **Custom Resource (Polling Waiter)** | Poll ECR, trigger CodeBuild, respond to CFN pre-signed URL | `ecrImageWaiter/index.js` |
| **Database Migration (baseline + forward-only)** | node-pg-migrate; baseline legacy schema when `Users` exists without `pgmigrations` | `db_setup/index.js:44-96` |
| **Credential Rotation on Deploy** | Random passwords for `app_rw`/`app_tc` written to Secrets Manager | `db_setup/index.js:98-195` |
| **Chain of Responsibility (LangChain LCEL)** | history-aware retriever → stuff chain → retrieval chain → message history wrapper | `chat.py:208-219` |
| **Record Manager / Incremental Index** | `SQLRecordManager` + `index(cleanup="full")` | `data_ingestion/src/helpers/helper.py:91-94`, `documents.py:281-297` |
| **Queue-based Load Levelling** | FIFO SQS with `MessageGroupId=course_id`, dedup id | `sqsFunction.js:43-48` |
| **Publish/Subscribe** | AppSync `@aws_subscribe(mutations: ["sendNotification"])` | `schema.graphql:2-3` |
| **Presigned URL (Valet Key)** | Upload/download without proxying bytes | `generatePreSignedURL.py`, `getFilesFunction.py`, `getChatLogsFunction.py` |
| **Context Provider** | `UserContext`, `NotificationContext` | `App.jsx:25`, `NotificationContext.jsx` |
| **Logical-ID Override (contract binding)** | `node.defaultChild.overrideLogicalId(...)` to match OpenAPI `Fn::Sub` | `api-gateway-stack.ts` (17 sites) |

## Anti-Patterns Identified

| Anti-pattern | Evidence | Severity | Recommendation |
|--------------|----------|----------|----------------|
| **God Function** | `instructorFunction.js` (24 routes, 1,273 lines), `studentFunction.js` (16 routes, 1,050 lines) | Low | Split per route or use a router library; extract a data-access layer |
| **Copy-Paste Programming** | Identical `get_secret`/`connect_to_db` in 8 Python files; identical authorizers ×3; identical CORS header blocks repeated >60 times | Low | Shared Python layer / Node module; response helper |
| **Trusting the Client** | `update_module_score` takes `llm_verdict` from query string (`studentFunction.js:961`) | High | Persist verdict server-side inside `text_generation` |
| **Authorization by Parameter Equality** | Email query param compared to caller; resource IDs unchecked | High | Derive identity from token only; check enrolment for every resource ID |
| **Mutable Shared State across Invocations** | `responseStruct` module-level in authorizers | Medium | Build response per invocation |
| **Unbounded Retry** | `while not response:` (`chat.py:224`) | Medium | Bounded retries with backoff |
| **Full Rebuild on Every Event** | Ingestion re-processes the whole module per S3 event (`documents.py:240-297`) | Low | Process only the changed object; use record manager incremental mode |
| **Runtime Infrastructure Creation** | DynamoDB table created from Lambda (`chat.py:16-60`) | Low | Define table in CDK |
| **Dual Source of Truth** | Messages in DynamoDB and RDS; roles in Cognito and RDS | Low | Single authoritative store with projections |
| **N+1 Queries** | `student_modules_messages` loops modules → sessions → messages (`instructorFunction.js:1137-1170`) | Low | Single JOIN query |
| **Dead Code / Lava Flow** | `initializer.py`, `getPresignedURL.py`, `handleAuth.js` chain, `GET /session/messages`, commented engagement-log inserts | Low | Remove |
| **Magic Strings** | Role names, engagement types, path strings, model IDs scattered | Low | Central constants |
| **Large UI Components** | `Login.jsx` 946 lines, `StudentChat.jsx` 746 lines, `InstructorEditCourse.jsx` 597 lines | Low | Extract hooks/services |
