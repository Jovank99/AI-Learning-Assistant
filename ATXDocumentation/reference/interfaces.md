# Interfaces & Contracts

[← README](../README.md) · [program-structure](program-structure.md) · [api-reference](api-reference.md) · [data-models](data-models.md)

The codebase is predominantly JavaScript and Python; formal interface/abstract types are rare. This document captures the **implicit contracts** between components.

## Table of Contents
- [Type Hierarchies](#type-hierarchies)
- [Lambda Authorizer Contract](#lambda-authorizer-contract)
- [API Gateway Proxy Contract](#api-gateway-proxy-contract)
- [Router Lambda Internal Contract](#router-lambda-internal-contract)
- [DB Connection Contract](#db-connection-contract)
- [Secrets Contract](#secrets-contract)
- [S3 Key Conventions](#s3-key-conventions)
- [SQS Message Contract](#sqs-message-contract)
- [AppSync Contract](#appsync-contract)
- [Text Generation Contract](#text-generation-contract)
- [Cognito Trigger Contract](#cognito-trigger-contract)
- [Custom Resource Contract](#custom-resource-contract)
- [Frontend Context Contracts](#frontend-context-contracts)

## Type Hierarchies

| Type | Extends / Implements | File |
|------|----------------------|------|
| `VpcStack`, `DatabaseStack`, `CICDStack`, `ApiGatewayStack`, `DBFlowStack`, `AmplifyStack` | `aws-cdk-lib.Stack` | `cdk/lib/*.ts` |
| `CICDStackProps` | `cdk.StackProps` | `cdk/lib/cicd-stack.ts:17` |
| `LambdaConfig` | interface | `cdk/lib/cicd-stack.ts:11` |
| `LLM_evaluation` | `pydantic.BaseModel` | `text_generation/src/helpers/chat.py:11` |

## Lambda Authorizer Contract
**Input** (TOKEN authorizer): `{ type:"TOKEN", authorizationToken: "<Cognito ID token>", methodArn: "arn:aws:execute-api:{region}:{acct}:{apiId}/{stage}/{METHOD}/{path}" }`

**Validation:** `CognitoJwtVerifier.create({ userPoolId, clientId, tokenUse:"id", groups })`

| Authorizer | `groups` |
|------------|----------|
| student | `['student','instructor','admin']` |
| instructor | `['instructor','admin']` |
| admin | `'admin'` |

**Output:**
```json
{
  "principalId": "<sub>",
  "policyDocument": { "Version": "2012-10-17",
    "Statement": [{ "Action": "execute-api:Invoke", "Effect": "Allow",
                    "Resource": "arn:aws:execute-api:{region}:{acct}:{apiId}/{stage}*" }] },
  "context": { "userId": "<sub>" }
}
```
Failure: `throw new Error("Unauthorized")` → 401 via gateway response. ⚠ `Statement` accumulates across warm invocations (module-level object).

## API Gateway Proxy Contract
All REST Lambdas use `aws_proxy`. Fields consumed: `httpMethod`, `resource`, `queryStringParameters` (may be `null`), `body` (JSON string), `requestContext.authorizer.userId`. Responses: `{ statusCode, headers: {CORS *}, body: string }`.

## Router Lambda Internal Contract
1. `pathData = event.httpMethod + " " + event.resource` must match a `case`.
2. Identity: `AdminGetUser(USER_POOL, userId)` → `email`.
3. Guard (student): reject 401 if any of `email`, `student_email`, `user_email` ≠ caller email.
   Guard (instructor): reject if `email` or `instructor_email` ≠ caller email.
   Admin router has **no** guard beyond the authorizer.
4. All other IDs (`course_id`, `module_id`, `concept_id`, `session_id`) are trusted as provided.

## DB Connection Contract
- Node: `initializeConnection(secretName, proxyEndpoint)` → `global.sqlConnection` (postgres.js tagged-template client). Queries use `sql\`... ${param}\`` → parameterized.
- Python: `connect_to_db()` returns a cached `psycopg2` connection; queries use `%s` placeholders; caller commits/rolls back.
- PGVector: SQLAlchemy URL `postgresql+psycopg://user:pass@host:port/db`, `use_jsonb=True`, collection name = `module_id`.

## Secrets Contract

| Secret | Shape | Writer | Readers |
|--------|-------|--------|---------|
| `AILASecrets` (pre-existing) | `{ DB_Username }` | Operator | `DatabaseStack` |
| `{id}-AILA/credentials/rdsDbCredential` | RDS-generated `{username,password,host,port,dbname,engine,...}` | RDS | db_setup, DataIngest, admin proxy |
| `{id}-AILA/userCredentials/rdsDbCredential` | base + `{username:"app_rw", password}` | db_setup | Router Lambdas, TextGen, Python Lambdas, SQSTrigger |
| `{id}-AILA/userCredentials/TableCreator` | base + `{username:"app_tc", password}` | db_setup | adminFunction, Cognito triggers |
| `{id}-AILA_Cognito_Secrets` | `{VITE_COGNITO_USER_POOL_ID, VITE_COGNITO_USER_POOL_CLIENT_ID, VITE_AWS_REGION, VITE_IDENTITY_POOL_ID}` | CDK | Authorizers |

## S3 Key Conventions

| Bucket | Key pattern | Producer | Consumer |
|--------|-------------|----------|----------|
| DataIngestionBucket | `{course_id}/{module_id}/documents/{file_name}.{ext}` | Browser (presigned PUT) | DataIngest, GetFiles, DeleteFile, DeleteModule |
| embeddingStorageBucket | `{course_id}/{module_id}/documents/{filename}_page_{n}.txt` (transient) | DataIngest | DataIngest |
| chatlogsBucket | `{course_id}/{instructor_email}/{YYYY-MM-DD HH:MM:SS}.csv` | SQSTrigger | GetChatLogs |

Allowed extensions: `pdf, docx, pptx, txt, xlsx, xps, mobi, cbz`.

## SQS Message Contract
`MessageBody = {"instructor_email","course_id","request_id"}`; `MessageGroupId = course_id`; `MessageDeduplicationId = "{email}-{course_id}-{request_id}"`.

## AppSync Contract
```graphql
type Mutation { sendNotification(message: String!, request_id: String!): Notification }
type Subscription { onNotify(request_id: String!): Notification @aws_subscribe(mutations: ["sendNotification"]) }
type Query { getNotifications: [Notification] }   # no resolver
type Notification { message: String, request_id: String }
```
Resolver: `NotificationFunction` echoes `{request_id, message}`.

## Text Generation Contract
Request: `POST /student/text_generation?course_id&session_id&module_id&session_name`, body `{"message_content": "<text>"}` (empty → initial greeting).
Response 200: `{"session_name": str, "llm_output": str, "llm_verdict": bool}`; 400 for missing params/invalid module; 500 on LLM/DB errors.

## Cognito Trigger Contract
Triggers receive `{userName, userPoolId, request.userAttributes, ...}` and must **return the event** (or throw to block). `preSignup` throws to block; `addStudentOnSignUp` returns a non-event object on error (contract violation); `adjustUserRoles` always returns the event.

## Custom Resource Contract
`EcrImageWaiter` properties: `RepositoryName`, `ImageTag`, `MaxRetries` (default 60; stack passes 28), `RetryDelaySeconds` (30), `CodeBuildProjectName`, `TriggerBuildOnMissing` ("true"). Responds `SUCCESS`/`FAILED` via HTTPS PUT to `ResponseURL`.

## Frontend Context Contracts

| Context | Value | Provider |
|---------|-------|----------|
| `UserContext` | `{ isInstructorAsStudent: boolean, setIsInstructorAsStudent(fn) }` | `App.jsx` |
| `NotificationContext` | `{ notifications: {[courseId]: boolean}, setNotificationForCourse(courseId, flag) }` | `NotificationProvider` |

Environment contract (`import.meta.env`): `VITE_API_ENDPOINT`, `VITE_AWS_REGION`, `VITE_COGNITO_USER_POOL_ID`, `VITE_COGNITO_USER_POOL_CLIENT_ID`, `VITE_IDENTITY_POOL_ID`, `VITE_GRAPHQL_WS_URL`, `VITE_API_KEY` (not supplied by AmplifyStack).
