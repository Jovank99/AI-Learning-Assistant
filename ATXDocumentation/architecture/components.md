# Components

[← README](../README.md) · [system-overview](system-overview.md) · [dependencies](dependencies.md) · [api-reference](../reference/api-reference.md) · [structural diagrams](../diagrams/structural.md)

## Table of Contents
- [Component Catalogue](#component-catalogue)
- [Frontend SPA](#frontend-spa)
- [Authorizers](#authorizers)
- [Router Lambdas](#router-lambdas)
- [Text Generation](#text-generation)
- [Data Ingestion](#data-ingestion)
- [Chat-Log Export](#chat-log-export)
- [File & Message Utility Lambdas](#file--message-utility-lambdas)
- [Cognito Triggers](#cognito-triggers)
- [Deployment-time Components](#deployment-time-components)

## Component Catalogue

| Component | Runtime | Trigger | Memory / Timeout | VPC | DB Credential | Source |
|-----------|---------|---------|------------------|-----|---------------|--------|
| `studentFunction` | Node 24 | API GW `/student/*` | 512 MB / 300 s | Yes | `app_rw` via proxy | `cdk/lambda/lib/studentFunction.js` |
| `instructorFunction` | Node 24 | API GW `/instructor/*` | 512 / 300 | Yes | `app_rw` | `cdk/lambda/lib/instructorFunction.js` |
| `adminFunction` | Node 24 | API GW `/admin/*` | 512 / 300 | Yes | `app_tc` | `cdk/lambda/adminFunction/adminFunction.js` |
| `student/instructor/adminLambdaAuthorizer` | Node 24 | API GW token authorizer | 512 / 300 | Yes | — | `cdk/lambda/*AuthorizerFunction/` |
| `TextGenLambdaDockerFunc` | Python 3.12 image | API GW `POST /student/text_generation` | 1024 / 300 | Yes | `app_rw` | `cdk/text_generation/src/` |
| `DataIngestLambdaDockerFunc` | Python 3.12 image | S3 ObjectCreated/Removed/RestoreCompleted | 512 / 600 | Yes | **master** (admin proxy) | `cdk/data_ingestion/src/` |
| `SQSTriggerDockerFunc` | Python 3.12 image | SQS FIFO (batch 1) | 512 / 300 | Yes | `app_rw` | `cdk/sqsTrigger/src/main.py` |
| `sqsFunction` | Node 24 | API GW `POST /instructor/course_messages` | 128 / 300 | Yes | `app_rw` | `cdk/lambda/lib/sqsFunction.js` |
| `NotificationFunction` | Python 3.12 | AppSync `Mutation.sendNotification`; API GW `POST /instructor/events_notify` | 128 / 300 | Yes | — | `cdk/lambda/eventNotification/` |
| `AuthHandler` | Node 24 | AppSync Lambda authorizer | default | No | — | `cdk/lambda/lib/appsync.js` |
| `GeneratePreSignedURLFunc` | Python 3.12 | API GW | 128 / 300 | No | — | `cdk/lambda/generatePreSignedURL/` |
| `GetFilesFunction` | Python 3.12 | API GW | 128 / 300 | Yes | `app_rw` | `cdk/lambda/getFilesFunction/` |
| `DeleteFileFunc` | Python 3.12 | API GW | 128 / 300 | Yes | `app_rw` | `cdk/lambda/deleteFile/` |
| `DeleteModuleFunc` | Python 3.12 | API GW | 128 / 300 | No | — | `cdk/lambda/deleteModule/` |
| `DeleteLastMessage` | Python 3.12 | API GW | 128 / 300 | Yes | `app_rw` | `cdk/lambda/deleteLastMessage/` |
| `GetChatLogsFunction` | Python 3.12 | API GW | 128 / 300 | Yes | — | `cdk/lambda/getChatLogsFunction/` |
| `preSignupLambda` | Node 24 | Cognito PreSignUp | 128 / 300 | Yes | — | `cdk/lambda/lib/preSignup.js` |
| `addStudentOnSignUp` | Node 24 | Cognito PostConfirmation | 128 / 300 | Yes | `app_tc` | `cdk/lambda/lib/addStudentOnSignUp.js` |
| `adjustUserRoles` | Node 24 | Cognito PostAuthentication | 512 / 300 | Yes | `app_tc` | `cdk/lambda/lib/adjustUserRoles.js` |
| `EcrImageWaiterFunc` | **Node 22** | CFN custom resource | default / 900 s | No | — | `cdk/lambda/ecrImageWaiter/index.js` |
| `initializerFunction` (TriggerFunction) | **Node 22** | CDK trigger (every deploy) | 512 / 300 | Yes | master | `cdk/lambda/db_setup/` |
| *(dead)* `getPresignedURL.py` | — | not wired | — | — | — | `cdk/lambda/getPresignedURL/` |
| *(dead)* `initializer.py` | — | replaced by `db_setup` | — | — | — | `cdk/lambda/initializer/` |

## Frontend SPA
- Entry `frontend/src/main.jsx` → `App.jsx` configures Amplify (REST endpoint + Cognito, `allowGuestAccess: false`).
- Routing (`App.jsx:95-123`): `/` (Login or redirect), `/home/*` (role-based homepage), `/student_chat/*`, `/student_course/*`, `/course/*`.
- Role resolution uses `accessToken.payload["cognito:groups"]`; instructors can toggle `isInstructorAsStudent` through `UserContext`.
- API calls use `fetch` with `Authorization: <idToken>` built from `fetchAuthSession()`; no shared API client.
- Detailed component inventory: [specialized/ui-components.md](../specialized/ui-components.md).

## Authorizers
All three share identical structure (`initializeConnection` loads Cognito IDs from Secrets Manager, creates `CognitoJwtVerifier` with `tokenUse: "id"` and a group list). On success they return an `Allow` policy for `arn:...:{apiId}/{stage}*` and `context.userId = sub`. See [interfaces](../reference/interfaces.md#lambda-authorizer-contract).

## Router Lambdas
Responsibilities:
1. Resolve caller email via `AdminGetUser(USER_POOL, requestContext.authorizer.userId)` (student/instructor only).
2. Reject if any of `email`/`student_email`/`user_email` (student) or `email`/`instructor_email` (instructor) query params differ from the caller's email.
3. Lazily initialize a global `postgres` connection via `lib.js` / `libadmin.js`.
4. `switch (event.httpMethod + " " + event.resource)` to route; each case validates required query params and runs tagged-template SQL (parameterized by postgres.js).
5. Write engagement events to `User_Engagement_Log` (module access, session creation/deletion, message creation, prompt updates, student deletion).

## Text Generation
`cdk/text_generation/src/main.py` `handler`:
1. Load SSM parameters (LLM ID, embedding model ID, table name), create `BedrockEmbeddings`, ensure DynamoDB table exists (`create_dynamodb_history_table`).
2. Validate `course_id`, `session_id`, `module_id`; load course `system_prompt` and module name (topic) from RDS.
3. Build `ChatBedrock` LLM, PGVector retriever (collection = `module_id`) wrapped in `create_history_aware_retriever`.
4. `get_response` → `create_stuff_documents_chain` + `create_retrieval_chain` wrapped by `RunnableWithMessageHistory` (DynamoDB).
5. `get_llm_output` detects `COMPETENCY ACHIEVED`, strips it, appends congratulation + other-module recommendations, returns `llm_verdict`.
6. `update_session_name` asks `BedrockLLM` for a ≤30-character title after the first exchange.

## Data Ingestion
`cdk/data_ingestion/src/main.py` `handler` per S3 record:
1. Parse key `{course_id}/{module_id}/{documents}/{file}.{ext}`.
2. On `ObjectCreated:*` upsert `Module_Files` row.
3. `update_vectorstore_from_s3` → `store_module_data` → `process_documents`: list **all** files under the module prefix, for each: download, PyMuPDF per-page text (Textract OCR if <30 chars), write page `.txt` to embedding bucket, `SemanticChunker` split, delete page file; then LangChain `index(..., cleanup="full", source_id_key="source")` to sync PGVector via `SQLRecordManager`.

## Chat-Log Export
`sqsFunction` (insert `chatlogs_notifications` row with `completion=false`, send FIFO message) → `SQSTriggerDockerFunc` (`query_chat_logs` join across 7 tables → CSV in `/tmp` → `s3://chatlogs/{course}/{email}/{timestamp}.csv` → set `completion=true` → POST GraphQL `sendNotification` mutation via `httpx`) → AppSync pushes to browser subscription `onNotify(request_id)` opened by `InstructorHomepage.jsx:108`.

## File & Message Utility Lambdas
- `GeneratePreSignedURLFunc`: validates extension against 8 allowed document types, returns 5-minute PUT URL for `{course}/{module}/documents/{name}.{ext}`.
- `GetFilesFunction`: lists module documents and returns presigned GET URLs + `Module_Files.metadata`.
- `DeleteFileFunc`: deletes object + `Module_Files` row (S3 removal event triggers re-index).
- `DeleteModuleFunc`: deletes all objects under `{course}/{module}/` (paginated).
- `DeleteLastMessage`: pops last two entries from DynamoDB `History` and deletes the last two `Messages` rows.
- `GetChatLogsFunction`: lists `{course}/{instructor_email}/` CSVs with presigned GET URLs.

## Cognito Triggers
- `preSignup`: allows sign-up only for domains listed in SSM `/AILA/AllowedEmailDomains`.
- `addStudentOnSignUp`: adds the user to the Cognito group matching `Users.roles[0]` or `student`.
- `adjustUserRoles`: reconciles Cognito groups ⇄ DB roles on every authentication.

## Deployment-time Components
- `EcrImageWaiterFunc` — see [infrastructure](../specialized/infrastructure.md#ecr-image-waiter).
- `db_setup` — see [database-schema](../specialized/database-schema.md#migration-and-role-bootstrap).
