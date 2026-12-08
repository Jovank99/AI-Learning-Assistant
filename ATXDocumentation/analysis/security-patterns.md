# Security Patterns

[← README](../README.md) · [architecture diagrams — security boundaries](../diagrams/architecture.md#security-boundaries) · [tech-debt](tech-debt.md) · [remediation-plan](../technical-debt/remediation-plan.md)

## Table of Contents
- [Controls Present](#controls-present)
- [Authentication](#authentication)
- [Authorization](#authorization)
- [Data Protection](#data-protection)
- [Input Handling](#input-handling)
- [Secrets & Configuration](#secrets--configuration)
- [Logging & Monitoring](#logging--monitoring)
- [Findings (CWE-mapped)](#findings-cwe-mapped)

## Controls Present

| Control | Implementation | Location |
|---------|----------------|----------|
| User authentication | Cognito User Pool, email verification code, password ≥10 chars with upper/lower/digit/symbol, email-only recovery | `api-gateway-stack.ts:155-179` |
| Sign-up domain allowlist | PreSignUp trigger reading SSM | `lambda/lib/preSignup.js` |
| Token verification | `aws-jwt-verify` `CognitoJwtVerifier` (ID token, client ID, group check) | `*AuthorizerFunction.js` |
| Role-based path gating | 3 Lambda authorizers bound per path in OpenAPI | `OpenAPI_Swagger_Definition.yaml` |
| Caller-identity check | Caller email (via `AdminGetUser`) compared with email query params | `studentFunction.js:31-47`, `instructorFunction.js:30-45` |
| Edge protection | WAFv2: AWS Common Rule Set, SQLi Rule Set, IP rate limit 1000/5 min | `api-gateway-stack.ts:1698+` |
| API throttling | Stage method throttling 100 rps / burst 200 | `api-gateway-stack.ts` deployOptions |
| SQL injection prevention | postgres.js tagged templates; psycopg2 parameters; dynamic identifiers quoted in db_setup | all DB code |
| S3 hardening | Block Public Access, `enforceSSL: true`, presigned URLs with 300 s expiry, content-type bound on upload | `api-gateway-stack.ts`, `generatePreSignedURL.py` |
| Upload type allowlist | 8 extensions with MIME mapping | `generatePreSignedURL.py` |
| Encryption at rest | RDS `storageEncrypted`, S3 default SSE, DynamoDB default | `database-stack.ts:98` |
| Network isolation | RDS in isolated subnets, not publicly accessible; Lambdas in VPC; VPC endpoints | `vpc-stack.ts`, `database-stack.ts` |
| Least-privilege DB users | `app_rw` (DML) and `app_tc` (DML + CREATE) roles; passwords rotated on deploy with `crypto.randomBytes` | `db_setup/index.js` |
| Supply-chain gate | ECR scan on push; CodeBuild blocks on CRITICAL findings | `cicd-stack.ts` |
| Deletion protection | RDS `deletionProtection: true`, buckets `RETAIN` | `database-stack.ts:94` |

## Authentication
- Frontend obtains tokens via Amplify v6 `signIn` / `fetchAuthSession`; sends the **ID token** (not access token) in `Authorization`.
- `App.jsx` derives role from `accessToken.payload["cognito:groups"]` client-side; server enforces via authorizers.
- `Login.jsx:67` re-verifies tokens in the browser with `aws-jwt-verify` — no security value, adds bundle size.
- Identity Pool permits **unauthenticated identities** (`api-gateway-stack.ts:195`) mapped to a role with no policies — low risk but unnecessary.
- AppSync uses a Lambda authorizer that **always authorizes** (`lambda/lib/appsync.js:3`).

## Authorization

| Layer | What is checked | What is not checked |
|-------|-----------------|---------------------|
| API GW authorizer | Valid ID token; group membership for path prefix | Resource ownership |
| Router Lambdas | Email params = caller email | `course_id`, `module_id`, `concept_id`, `session_id`, `file_*` ownership/enrolment |
| Python Lambdas | Nothing beyond authorizer | Everything |
| TextGen | Nothing beyond authorizer | Session/course ownership; enrolment |
| Admin router | Nothing beyond authorizer | (acceptable for admin) |

Consequences:
- Any instructor can read analytics, students, messages, prompts, access codes, files, and chat-log exports of **any** course, and modify/delete any concept/module/file.
- Any authenticated user (student group) can read or delete messages of any session ID, chat against any course/module, and mark any module complete for themselves.
- Authorizer policies grant `{apiId}/{stage}*` (all methods/paths); combined with default 300 s authorizer caching this is acceptable only because each path uses a different authorizer.

## Data Protection

| Aspect | State | Severity |
|--------|-------|----------|
| TLS client → API | HTTPS (API GW) | OK |
| TLS Lambda → RDS | **Disabled** (`force_ssl=0`, `requireTLS:false`, `ssl:false`) | High |
| PII in logs | Student emails, full events (incl. tokens in authorizer), system prompts, presign events (`log_event=True`) | Medium |
| API GW data trace | `dataTraceEnabled: true` logs full request/response bodies | Medium |
| Log retention | RDS logs `INFINITE`; Lambda default (never expire) | Low |
| S3 CORS | `allowedOrigins: ["*"]`, all methods | Low |
| Chat data in DynamoDB | No TTL, default encryption | Low |
| Chat-log CSV key contains instructor email | Email in S3 key/path | Low |

## Input Handling
- Query parameters are used directly; no schema validation (OpenAPI validator misconfigured).
- `file_name` for presigned upload is not sanitized; S3 keys can include `/` segments, allowing writes to arbitrary prefixes within the bucket (still constrained to the bucket).
- `parse_s3_file_path` expects exactly 4 segments; other keys raise and abort the invocation.
- LLM prompt injection: course `system_prompt` and student messages are concatenated into the system/human prompt without guardrails; no Bedrock Guardrails configured.
- `react-markdown` renders LLM output (safe by default — no raw HTML); no `dangerouslySetInnerHTML` found.

## Secrets & Configuration
- No hard-coded credentials found. Placeholder secret values (`applicationUsername` / `applicationPassword`) are overwritten by `db_setup` on deploy.
- `SecretValue.unsafePlainText` used for Cognito IDs (non-sensitive values).
- IAM: `secretsmanager:GetSecretValue` (and `PutSecretValue` for two roles) granted on `secret:*` account-wide; `AmazonS3FullAccess` on the DB setup role; `iam:AddUserToGroup` on all IAM users/groups for the Cognito role (unused by code).
- Access codes generated with `Math.random()` in both `instructorFunction.js:74` and `AdminCreateCourse.jsx:25-33`.

## Logging & Monitoring
- AppSync X-Ray enabled; API GW metrics and ERROR logging; VPC flow logs; RDS enhanced monitoring 60 s.
- No CloudWatch alarms, no Lambda tracing, no structured audit trail beyond `User_Engagement_Log`.

## Findings (CWE-mapped)
Input for `AWS/security-issue-fixer`.

| ID | CWE | Severity | File:Line | Description |
|----|-----|----------|-----------|-------------|
| S1 | CWE-306 Missing Authentication | High | `cdk/lambda/lib/appsync.js:3` | AppSync Lambda authorizer returns `isAuthorized: true` unconditionally |
| S2 | CWE-602 Client-Side Enforcement of Server-Side Security | High | `cdk/lambda/lib/studentFunction.js:961`; `frontend/src/pages/student/StudentChat.jsx:303` | Module score set from client `llm_verdict` |
| S3a | CWE-639 Authorization Bypass Through User-Controlled Key | High | `cdk/lambda/lib/studentFunction.js:600` (`get_messages`), `:912` (`update_session_name`) | No session ownership check |
| S3b | CWE-639 | High | `cdk/lambda/deleteLastMessage/deleteLastMessage.py:116` | Deletes messages for any `session_id` |
| S3c | CWE-639 | High | `cdk/text_generation/src/main.py:175` | Chat against any course/module/session |
| S3d | CWE-862 Missing Authorization | High | `cdk/lambda/lib/instructorFunction.js` (routes at :162, :268, :327, :383, :713, :806, :835, :863, :891, :919, :951, :1005, :1038, :1095) | No enrolment check for `course_id` / `module_id` / `concept_id` |
| S3e | CWE-862 | High | `cdk/lambda/getChatLogsFunction/getChatLogsFunction.py:63`, `generatePreSignedURL.py:26`, `getFilesFunction.py:139`, `deleteFile.py:81`, `deleteModule.py:12` | No course ownership / caller-email check |
| S4 | CWE-319 Cleartext Transmission | High | `cdk/lib/database-stack.ts:64,148,155,165`; `cdk/lambda/lib/lib.js:21`; `cdk/lambda/adminFunction/libadmin.js:22` | DB TLS disabled |
| S5 | CWE-284 Improper Access Control | Medium | `cdk/lambda/studentAuthorizerFunction/studentAuthorizerFunction.js:10-17,60-62` (same in admin/instructor) | Module-level mutable policy; wildcard resource |
| S6 | CWE-338 Weak PRNG | Medium | `cdk/lambda/lib/instructorFunction.js:74`; `frontend/src/pages/admin/AdminCreateCourse.jsx:29` | Access codes from `Math.random()` |
| S7 | CWE-250 Execution with Unnecessary Privileges | Medium | `cdk/lib/api-gateway-stack.ts:1157` | Ingestion uses RDS master credentials |
| S8 | CWE-532 Sensitive Info in Log File | Medium | `studentAuthorizerFunction.js:45`; `api-gateway-stack.ts:257`; `generatePreSignedURL.py:25` | Tokens/PII logged |
| S12 | CWE-732 Over-broad permissions | Medium | `cdk/lib/dbFlow-stack.ts:71`; `api-gateway-stack.ts` (`secret:*`, `iam:AddUserToGroup`) | Excessive IAM scope |
| S13 | CWE-942 Permissive CORS | Low | `api-gateway-stack.ts:80,1091,1581`; all Lambda responses | `*` origins |
| S14 | CWE-22-like key injection | Low | `generatePreSignedURL.py` (`file_name`) | Unsanitized S3 key segment |
