# Complexity Analysis

[← README](../README.md) · [code-metrics](code-metrics.md) · [maintenance-burden](../technical-debt/maintenance-burden.md) · [patterns](../architecture/patterns.md)

## Table of Contents
- [Complexity Hotspots](#complexity-hotspots)
- [Backend Hotspot Detail](#backend-hotspot-detail)
- [Frontend Hotspot Detail](#frontend-hotspot-detail)
- [Infrastructure Complexity](#infrastructure-complexity)
- [Performance Hotspots](#performance-hotspots)
- [Concurrency & Threading](#concurrency--threading)
- [Duplication Map](#duplication-map)

## Complexity Hotspots

| Rank | Unit | Lines | Decision pts | Complexity | Change risk |
|------|------|-------|--------------|-----------|-------------|
| 1 | `instructorFunction.handler` | ~1,260 | 179 | High | High — 24 routes share scope |
| 2 | `studentFunction.handler` | ~1,040 | 141 | High | High |
| 3 | `adminFunction.handler` | ~530 | 73 | Medium | Medium — contains known bugs |
| 4 | `ApiGatewayStack.constructor` | ~1,730 | 27 | Medium (size, not branching) | High — every resource in one scope |
| 5 | `Login` component | ~900 | 62 | Medium | Medium |
| 6 | `StudentChat` component | ~700 | 68 | Medium | High — chat orchestration in UI |
| 7 | `chat.get_llm_output` / `update_session_name` | ~60 / ~90 | 12 / 14 | Medium | Medium — fragile string parsing |
| 8 | `text_generation.main.handler` | ~200 | 20 | Medium | Medium — 9 near-identical error returns |
| 9 | `adjustUserRoles.handler` | ~75 | 10 | Medium | High — affects authorization |
| 10 | `CICDStack` build spec | ~90 | n/a | Medium | Medium — escaped shell generation |

## Backend Hotspot Detail

### `instructorFunction.js`
- Single `async` handler; inner helpers (`formatNames`, `generateAccessCode`) re-created per invocation.
- `GET /instructor/analytics` issues 4 aggregate queries with 4–6 LEFT JOINs each, then merges in JS with `Array.find` (O(n²) on modules).
- `GET /instructor/student_modules_messages` nested loops: modules × sessions × messages queries (N+1²).
- `POST /instructor/create_module` inserts `Student_Modules` per enrolment with `Promise.all` (unbounded parallel queries).

### `studentFunction.js`
- `GET /student/module`, `POST /student/create_session`, `DELETE /student/delete_session`, `POST /student/create_message`, `POST /student/create_ai_message` each repeat: user lookup → enrolment lookup → main query → engagement log insert (4 round-trips, no transaction).

### `text_generation`
- Per-invocation construction of LLM, retriever, PGVector client (new SQLAlchemy engine every call), and LangChain chains — no caching across warm invocations except embeddings and SSM values.
- `create_dynamodb_history_table` lists **all** DynamoDB tables in the account on every invocation.
- `get_llm_output` sentence-splitting regex with look-behinds; index arithmetic bug (`i-1`).

### `data_ingestion`
- `process_documents` is O(files × pages) per event with network I/O per page (S3 put/get/delete) and per sentence (embeddings in `SemanticChunker`).
- `store_doc_texts` keeps the temp file open via `NamedTemporaryFile(delete=False)` and calls `fitz.open` on its name inside the context manager (works on Linux).

## Frontend Hotspot Detail

| Component | Concern |
|-----------|---------|
| `Login.jsx` | Sign-in, sign-up, confirm, forgot-password, new-password flows in one component with ~20 `useState` hooks |
| `StudentChat.jsx` | 6-step promise chain per message (create session → create message → text generation → update name + score → create AI message) — partial failures leave inconsistent state |
| `InstructorHomepage.jsx` | Routing, WebSocket lifecycle, notification polling and course table in one module |
| `InstructorEditCourse.jsx` / `FileManagement.jsx` | Coordinates S3 uploads, deletions, metadata updates across 5 endpoints |

## Infrastructure Complexity
- `api-gateway-stack.ts` creates ~22 Lambdas, 3 buckets, Cognito, AppSync, WAF, SQS in one class; IAM policies repeated per function.
- OpenAPI ↔ CDK coupling via 17 `overrideLogicalId` calls.
- Two VPC modes (new vs. existing Control Tower VPC) in one constructor with hard-coded values.
- Three RDS Proxies (one per credential) on a `t3.micro` instance.

## Performance Hotspots

| Hotspot | Effect | Suggestion |
|---------|--------|-----------|
| Full module re-index per S3 event | Bedrock + Textract cost, long Lambda runs (600 s timeout) | Index only changed object |
| SemanticChunker | One embedding call per sentence group | Recursive character splitter or batch embeddings |
| `ListTables` on every chat call | Extra latency, throttling risk | Define table in CDK |
| New PGVector engine per chat call | Connection churn through RDS Proxy | Cache vector store at module scope |
| N+1 queries (`student_modules_messages`) | Latency grows with sessions | Single JOIN |
| Missing FK indexes | Sequential scans on `Messages`, `Sessions`, `Student_Modules` | Add btree indexes |
| `db.t3.micro` hosting OLTP + vectors | CPU credit exhaustion under load | Right-size; consider separate vector store |
| `time.sleep(1)` before AppSync mutation | Fixed latency in export | Client subscribes before job submission |
| 300 s timeouts on simple CRUD Lambdas | Long-hanging failures | Lower to API GW's 29 s ceiling |

## Concurrency & Threading
- Lambdas are single-threaded per invocation; module-level caches (`global.sqlConnection`, Python `connection`) are safe under Lambda's one-request-per-container model.
- Authorizer module-level `responseStruct` is mutated per request — not a race, but state leaks across sequential invocations.
- `Promise.all` used for bulk inserts (unbounded parallelism against the proxy).
- SQS FIFO with `MessageGroupId = course_id` serializes exports per course.
- No reserved concurrency on any function — Bedrock-heavy functions can scale beyond Bedrock quotas.
- DynamoDB history writes and RDS message inserts are not coordinated (no transaction / saga).

## Duplication Map

| Pattern | Instances | Files |
|---------|-----------|-------|
| Secrets + psycopg2 connect | 7 | `text_generation/main.py`, `data_ingestion/main.py`, `sqsTrigger/main.py`, `deleteFile.py`, `deleteLastMessage.py`, `getFilesFunction.py`, `initializer.py` |
| `get_vectorstore` | 2 | `text_generation/helpers/helper.py`, `data_ingestion/helpers/helper.py` |
| `list_files_in_s3_prefix` + `generate_presigned_url` | 2 | `getFilesFunction.py`, `getChatLogsFunction.py` |
| JWT authorizer | 3 | `*AuthorizerFunction.js` |
| `initializeConnection` (Node) | 2 | `lib.js`, `libadmin.js` |
| `generateAccessCode` | 2 | `instructorFunction.js`, `AdminCreateCourse.jsx` |
| `titleCase` / `courseTitleCase` | 20 | frontend pages |
| CORS response headers | >60 | all handlers |
| Lambda IAM statements (secrets/logs/ENI) | ~10 | `api-gateway-stack.ts`, `dbFlow-stack.ts` |
