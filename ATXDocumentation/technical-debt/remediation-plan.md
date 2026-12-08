# Remediation Plan

[← README](../README.md) · [Root report](../technical-debt-report.md) · [summary](summary.md) · [outdated-components](outdated-components.md) · [component-order](../migration/component-order.md)

Priorities follow the fixed order: **High** = EOL/deprecated/outdated runtimes and frameworks (plus exploitable security defects), **Medium** = outdated dependencies, **Low** = code quality and architecture. Effort is expressed qualitatively only.

## Table of Contents
- [Phase 1 — High Priority](#phase-1--high-priority)
- [Phase 2 — Medium Priority](#phase-2--medium-priority)
- [Phase 3 — Low Priority](#phase-3--low-priority)
- [AWS Transformation Mapping](#aws-transformation-mapping)
- [Definition of Done](#definition-of-done)

## Phase 1 — High Priority

| # | Action | Addresses | Effort | Requirements / Notes |
|---|--------|-----------|--------|----------------------|
| 1.1 | Remove `aws-sdk` v2 from `frontend/package.json` and `cdk/package.json`; delete dead `handleAuth.js`, `useAuth.js`, `getSignedRequest.js`, `sigV4Client.js` (or port to `aws-amplify` `fetchAuthSession().credentials` + `@smithy/signature-v4` if SigV4 is needed) | R1, R2, A6 | Low effort | Run **AWS/nodejs-aws-sdk-v2-to-v3**; verify no remaining `require('aws-sdk')` |
| 1.2 | Upgrade `EcrImageWaiterFunc`, DB `TriggerFunction` and `nodePgMigrateLayer` to `NODEJS_24_X`; replace `url.parse` with `new URL()` | R3 | Low effort | Run **AWS/lambda-nodejs-runtime-upgrade**; rebuild `node-pg-migrate.zip` for Node 24 |
| 1.3 | Fix AppSync auth: switch default auth to `AWS_IAM` (server mutation) + Cognito user pool (browser subscription), or make `appsync.js` validate a Cognito JWT | S1 | Moderate effort | Grant `appsync:GraphQL` to SQSTrigger role; SigV4-sign the `httpx` call; update `InstructorHomepage.jsx` header |
| 1.4 | Move competency scoring server-side: `TextGenLambdaDockerFunc` updates `Student_Modules` when `llm_verdict` is true; remove or restrict `POST /student/update_module_score` | S2 | Moderate effort | Requires TextGen to resolve `user_id` from the authorizer context |
| 1.5 | Add resource ownership checks: verify caller's enrolment (`Enrolments.enrolment_type`) for every `course_id`; verify `session_id` → `Student_Modules` → `Enrolments.user_id` = caller | S3 | Significant effort | Centralize in a shared `authorize(courseId, role)` helper; apply to Node routers and all Python Lambdas. Use **AWS/security-issue-fixer** with findings S1–S3 (CWE-306, CWE-639, CWE-862) |
| 1.6 | Enable TLS to RDS: `rds.force_ssl=1`, `requireTLS: true` on proxies, `ssl: 'require'` in `postgres`, `sslmode=require` in psycopg | S4 | Moderate effort | Bundle RDS CA bundle in layers/images |
| 1.7 | Replace Powertools v2 layer ARN with v3 (`AWSLambdaPowertoolsPythonV3-python312-x86_64`) | R4 | Low effort | v3 `Logger` API is compatible for current usage |
| 1.8 | Remove `@aws-cdk/aws-appsync-alpha`; align `@aws-cdk/aws-amplify-alpha` with `aws-cdk-lib` version | R5, R6 | Low effort | `cdk synth` diff should be empty for AppSync |
| 1.9 | Migrate ESLint 8 → 9 flat config | R7 | Low effort | `eslint.config.js` with `eslint-plugin-react`, `react-hooks` 5 |
| 1.10 | Remove `PyPDF2`, `react-beautiful-dnd` | R8, R9 | Low effort | Not imported |
| 1.11 | Replace `langchain_classic` chains with LCEL equivalents (`RunnablePassthrough`, `create_retrieval_chain` from current packages) or LangGraph | R10 | Moderate effort | Keep behaviour: history-aware rephrase → retrieve → answer |

## Phase 2 — Medium Priority

| # | Action | Addresses | Effort |
|---|--------|-----------|--------|
| 2.1 | Pin `data_ingestion` dependencies with pip-tools (`requirements.in` → `requirements.txt`), mirroring the other images | D7 | Low effort |
| 2.2 | Bump Python: `langchain-core` ≥ 1.3.3, `aiohttp` ≥ 3.14.4, `urllib3` ≥ 2.8.0; remove `pillow`, `numpy`, `sqlalchemy`, `psycopg` from sqsTrigger; pin `pillow` ≥ 13.0.0 if still required by ingestion | D1, D4, D5, D6, D14 | Low effort |
| 2.3 | Upgrade `aws-cdk-lib` to ≥ 2.260.0 and `aws-cdk` CLI to a matching release | D3 | Low effort |
| 2.4 | Remove unused frontend packages (`axios`, `@aws-sdk/*`, `@smithy/*`, `amazon-cognito-identity-js`, `crypto-js`, `prism`, `u`); declare `uuid` explicitly | D2, D9, D12 | Low effort |
| 2.5 | Build Lambda layers from pinned `package.json`/`requirements.txt` in CI instead of committing zips | D8 | Moderate effort |
| 2.6 | Rebuild authorizer responses per invocation; scope resource to `event.methodArn` or a role prefix; remove event logging | S5, S8 | Low effort |
| 2.7 | Generate access codes with `crypto.randomInt` | S6 | Low effort |
| 2.8 | Give ingestion its own least-privilege DB role (`app_ingest`: `Module_Files` + vector tables) instead of master | S7 | Moderate effort |
| 2.9 | Disable `dataTraceEnabled`; scrub PII from logs | S8 | Low effort |
| 2.10 | Fix admin error paths (`adminFunction.js:311,324,384`) and Python `queryStringParameters` `None` handling | S9 | Low effort |
| 2.11 | Bound the LLM retry loop (e.g., 3 attempts with backoff) | S10 | Low effort |
| 2.12 | Grant `textract:DetectDocumentText` to ingestion role | S11 | Low effort |
| 2.13 | Frontend major upgrades (staged): React 19 → MUI 7 → React Router 7 → Vite 6/7 → Tailwind 4 | R11 | Significant effort |
| 2.14 | Evaluate newer Bedrock models; parameterize IAM policy from the SSM value | R12 | Moderate effort |

## Phase 3 — Low Priority

| # | Action | Addresses | Effort |
|---|--------|-----------|--------|
| 3.1 | Generate a baseline unit/integration test suite (**AWS/unit-test-generation**) before refactors | A8 | Moderate effort |
| 3.2 | Split router Lambdas into per-domain handlers with a shared data-access module; introduce a response/CORS helper | A1, A2 | Significant effort |
| 3.3 | Publish a shared Python layer (`aila_common`: secrets, DB, responses, auth) | A2 | Moderate effort |
| 3.4 | Incremental ingestion: process only the changed key, use `cleanup="incremental"` per source, handle all S3 records | A3 | Moderate effort |
| 3.5 | Define the DynamoDB history table in CDK with a stack-prefixed name; remove runtime `create_table` | A4 | Low effort |
| 3.6 | Replace N+1 queries with JOINs; add indexes on FK columns (`Messages.session_id`, `Sessions.student_module_id`, `Student_Modules.enrolment_id`, `Enrolments.user_id`, `Course_Modules.concept_id`, `Course_Concepts.course_id`) | A5 | Low effort |
| 3.7 | Delete dead code (`initializer.py`, `getPresignedURL.py`, `GET /session/messages`, `download_text_gen_dependencies.py`, commented blocks) | A6 | Low effort |
| 3.8 | Fix OpenAPI validator keys and enable `all` validator on body-bearing routes | A7 | Low effort |
| 3.9 | Restrict S3 CORS to the Amplify domain; set bounded log retention | A9 | Low effort |
| 3.10 | `@types/node` 24, TypeScript 5.9, Jest 30 | R13 | Low effort |

## AWS Transformation Mapping

| Transformation | Covers | When |
|----------------|--------|------|
| `AWS/nodejs-aws-sdk-v2-to-v3` | 1.1 | First — smallest blast radius |
| `AWS/lambda-nodejs-runtime-upgrade` | 1.2 | With 1.1 |
| `AWS/security-issue-fixer` | 1.3–1.6, 2.6–2.9 (supply findings S1–S8 with CWE IDs and file/line from this report) | After tests exist for affected routes, or with careful manual review |
| `AWS/unit-test-generation` | 3.1 | Before large refactors (3.2–3.4) |
| *(optional)* `AWS/aws-health-lifecycle-analysis` | Account-level runtime lifecycle check | Any time |
| *(optional)* `AWS/python-version-upgrade` | Python 3.12 → 3.13/3.14 | When planning the next runtime cycle |

## Definition of Done
See [migration/validation-criteria.md](../migration/validation-criteria.md). Minimum: `cdk synth` succeeds; no `aws-sdk` v2 references; no `nodejs22.x`; CVE scan shows no CRITICAL/HIGH in resolved dependencies; authorization tests for S1–S3 pass.
