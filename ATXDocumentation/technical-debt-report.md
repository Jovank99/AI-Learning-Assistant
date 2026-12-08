# Technical Debt Report — AI Learning Assistant (AILA)

## 🎯 AWS Transformation Recommendation

### **RECOMMENDED TRANSFORMATIONS: AWS/nodejs-aws-sdk-v2-to-v3, AWS/lambda-nodejs-runtime-upgrade, AWS/security-issue-fixer, AWS/unit-test-generation**

Both `frontend/package.json` and `cdk/package.json` declare the end-of-support AWS SDK for JavaScript v2 (`aws-sdk` 2.1691.0 / 2.1692.0), and two Lambda functions (`EcrImageWaiterFunc`, the DB migration `TriggerFunction`) plus the `node-pg-migrate` layer are pinned to `NODEJS_22_X` while the rest of the fleet already runs `NODEJS_24_X`. Static review also surfaced several authorization defects (an always-allow AppSync authorizer, client-controlled competency scoring, and missing course/session ownership checks — CWE-639/862/306) that can be fed as findings into `AWS/security-issue-fixer`. The repository has effectively zero automated tests (one empty Jest stub), so `AWS/unit-test-generation` should follow to create a safety net before deeper refactoring.

> Optional follow-ups: `AWS/aws-health-lifecycle-analysis` (account-level Lambda runtime lifecycle check) and `AWS/python-version-upgrade` (Lambda Python 3.12 → 3.13/3.14 when planning ahead; 3.12 is still supported, so this is not urgent).

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Severity Legend](#severity-legend)
3. [Prioritized Findings](#prioritized-findings)
   - [1. EOL / Deprecated / Outdated Runtimes & Frameworks](#1-eol--deprecated--outdated-runtimes--frameworks)
   - [2. Outdated Dependencies](#2-outdated-dependencies)
   - [3. Code Quality, Security & Architectural Issues](#3-code-quality-security--architectural-issues)
4. [Navigation to Detailed Sections](#navigation-to-detailed-sections)

---

## Executive Summary

AILA is a serverless, RAG-based tutoring platform built on AWS CDK (TypeScript), Node.js and Python Lambda functions, Amazon RDS PostgreSQL (with pgvector), Amazon Bedrock, and a React 18 + Vite single-page application hosted on AWS Amplify. The codebase is moderately sized (~24,900 physical lines (~23,000 non-blank) including a 4,293-line OpenAPI definition) and is **not** a large codebase.

| Area | Status | Headline |
|------|--------|----------|
| Runtimes | 🟠 Mixed | Lambda Node.js 22 (2 functions + layer) lags the Node.js 24 baseline; Python 3.12 is current; Powertools for Python **v2** layer is past end-of-support |
| AWS SDKs | 🔴 EOL | AWS SDK for JavaScript **v2** declared in both packages (v2 reached end-of-support) |
| Frontend frameworks | 🟠 Aging | React 18, MUI 5, React Router 6, Vite 5, ESLint 8 (EOL), Tailwind 3, `react-beautiful-dnd` (archived) |
| CDK | 🟠 Aging | `aws-cdk-lib` 2.236.0 has known HIGH CVEs; alpha modules mismatched (`aws-appsync-alpha` 2.59 is unused/superseded) |
| Python deps | 🔴 Vulnerable | `pillow` 12.1.0 (CRITICAL CVEs), `aiohttp` 3.13.3, `urllib3` 2.6.3, `langchain-core` 1.2.9, `PyPDF2` 3.0.1 (deprecated) |
| Security design | 🔴 Weak spots | Always-allow AppSync authorizer, client-trusted grading, IDOR on course/session IDs, DB TLS disabled |
| Testing | 🔴 None | Single empty Jest test; no Python or frontend tests |
| Maintainability | 🟠 | Monolithic switch-based Lambda routers (1,273 / 1,050 / 536 lines), copy-pasted DB/secret helpers in 8 Python files, ~900-line React components |

**Counts by severity:** High: 14 · Medium: 18 · Low: 15 (see [technical-debt/summary.md](technical-debt/summary.md)).

---

## Severity Legend

| Indicator | Severity | Meaning (fixed priority order) |
|-----------|----------|--------------------------------|
| 🔴 | **High** | EOL / deprecated / outdated runtimes and frameworks; exploitable security defects |
| 🟠 | **Medium** | Outdated runtime/production dependencies |
| 🟡 | **Low** | Outdated developer/build dependencies; code quality and architecture issues |

> Security defects are listed in section 3 (code issues) but carry **High** severity where they are directly exploitable.

---

## Prioritized Findings

### 1. EOL / Deprecated / Outdated Runtimes & Frameworks

| # | Severity | Component | Current | Evidence | Recommended Target |
|---|----------|-----------|---------|----------|--------------------|
| R1 | 🔴 High | AWS SDK for JavaScript v2 (frontend) | `aws-sdk` ^2.1659.0 (lock 2.1691.0) | `frontend/package.json`; used only by dead code `frontend/src/functions/handleAuth.js:2` | Remove; use `aws-amplify` v6 / `@aws-sdk/*` v3 (**AWS/nodejs-aws-sdk-v2-to-v3**) |
| R2 | 🔴 High | AWS SDK for JavaScript v2 (CDK) | `aws-sdk` ^2.1692.0 | `cdk/package.json` (no import in CDK sources) | Remove dependency (**AWS/nodejs-aws-sdk-v2-to-v3**) |
| R3 | 🔴 High | Lambda runtime Node.js 22 | `NODEJS_22_X` | `cdk/lib/api-gateway-stack.ts:922` (EcrImageWaiter), `cdk/lib/dbFlow-stack.ts:80,88` (layer + TriggerFunction) | `NODEJS_24_X` (**AWS/lambda-nodejs-runtime-upgrade**) |
| R4 | 🔴 High | Powertools for AWS Lambda (Python) **v2** layer | `AWSLambdaPowertoolsPythonV2:78` | `cdk/lib/api-gateway-stack.ts:123` | Powertools v3 layer (`AWSLambdaPowertoolsPythonV3-python312-*`) |
| R5 | 🔴 High | `@aws-cdk/aws-appsync-alpha` | 2.59.0-alpha.0 | `cdk/package.json` — unused; stack uses stable `aws-cdk-lib/aws-appsync` | Remove |
| R6 | 🔴 High | `@aws-cdk/aws-amplify-alpha` | 2.146.0-alpha.0 vs `aws-cdk-lib` 2.236.0 | `cdk/lib/amplify-stack.ts:1-4` | Align alpha version with `aws-cdk-lib` release |
| R7 | 🔴 High | ESLint 8 (EOL) | 8.57.0 | `frontend/package.json`, `frontend/.eslintrc.cjs` | ESLint 9 flat config |
| R8 | 🔴 High | `PyPDF2` (deprecated project, merged into `pypdf`) | 3.0.1 | `cdk/sqsTrigger/requirements.in` (not imported) | Remove (unused) |
| R9 | 🔴 High | `react-beautiful-dnd` (archived by Atlassian) | 13.1.1 | `frontend/package.json` (not imported) | Remove, or `@hello-pangea/dnd` if DnD is needed |
| R10 | 🔴 High | LangChain "classic" legacy chains | `langchain-classic` 1.0.1 | `text_generation/src/helpers/chat.py:5-6`, `vectorstore.py:5` | LCEL / LangGraph equivalents in `langchain` 1.x |
| R11 | 🟠 Medium | React 18 / MUI 5 / React Router 6 / Vite 5 / Tailwind 3 | 18.3.1 / 5.16.7 / 6.26.2 / 5.4.8 / 3.4.10 | `frontend/package-lock.json` | React 19, MUI 7, React Router 7, Vite 6.4+/7, Tailwind 4 (staged) |
| R12 | 🟠 Medium | Bedrock model `meta.llama3-70b-instruct-v1:0` | Llama 3 (first gen) | `cdk/lib/api-gateway-stack.ts:890,1025` | Evaluate current-generation Bedrock models; verify model lifecycle status in the target Region |
| R13 | 🟡 Low | `@types/node` 20.12.7 in CDK while Lambda runtimes are Node 24 | 20.12.7 | `cdk/package.json` | `@types/node` 24.x |

### 2. Outdated Dependencies

Resolved versions were read from lockfiles / compiled requirements and checked against a CVE database snapshot (2026-12-08).

| # | Severity | Package | Resolved | Known Issues | Safe Target (min) |
|---|----------|---------|----------|--------------|-------------------|
| D1 | 🟠 Medium | `pillow` (sqsTrigger, data_ingestion) | 12.1.0 | 5 CRITICAL + 37 HIGH (heap overflows) | ≥ 13.0.0 — or remove (unused in sqsTrigger) |
| D2 | 🟠 Medium | `axios` (frontend) | 1.7.7 | 13 HIGH (SSRF, prototype pollution, DoS) | ≥ 1.20.0 — or remove (not imported) |
| D3 | 🟠 Medium | `aws-cdk-lib` | 2.236.0 | CVE-2026-11417, CVE-2026-13760 (HIGH), GHSA-464c-974j-9xm6 | ≥ 2.260.0 |
| D4 | 🟠 Medium | `langchain-core` (text_generation) | 1.2.9 | CVE-2026-44843, CVE-2026-34070 (HIGH) | ≥ 1.3.3 |
| D5 | 🟠 Medium | `aiohttp` (text_generation, transitive) | 3.13.3 | 12 HIGH (DoS, smuggling) | ≥ 3.14.4 |
| D6 | 🟠 Medium | `urllib3` (all Python images) | 2.6.3 | CVE-2026-97687, CVE-2026-44432 (HIGH) | ≥ 2.8.0 |
| D7 | 🟠 Medium | `data_ingestion/requirements.txt` — **unpinned** | n/a | Non-reproducible builds; CVE status unknowable | Adopt `requirements.in` + pinned `requirements.txt` like the other images |
| D8 | 🟠 Medium | Prebuilt layer zips (`aws-jwt-verify.zip`, `postgres.zip`, `psycopg2.zip`, `node-pg-migrate.zip`) | Unknown | Opaque binaries committed to git; no SBOM | Build layers from pinned manifests in CI |
| D9 | 🟠 Medium | `uuid` (frontend) — **phantom dependency** | transitive | Imported in 3 files but not declared in `package.json` | Declare explicitly |
| D10 | 🟡 Low | `vite` (dev server) | 5.4.8 | 1 HIGH (Windows) + many MEDIUM dev-server bypasses | ≥ 6.4.5 |
| D11 | 🟡 Low | `@babel/runtime` (transitive) | 7.25.6 | CVE-2025-27789 (MEDIUM) | ≥ 7.26.10 |
| D12 | 🟡 Low | Unused frontend deps | — | `@aws-sdk/client-bedrock-agent-runtime`, `@aws-sdk/client-s3`, `@aws-sdk/client-cognito-identity`, `@aws-sdk/credential-provider-node`, `@smithy/*`, `amazon-cognito-identity-js`, `axios`, `prism`, `u`, `react-beautiful-dnd` | Remove |
| D13 | 🟡 Low | Unused CDK deps | — | `aws-sdk`, `readline-sync`, `postgres` (root & cdk), `@aws-cdk/aws-appsync-alpha` | Remove |
| D14 | 🟡 Low | Unused Python deps in sqsTrigger | — | `numpy`, `Pillow`, `PyPDF2`, `sqlalchemy`, `psycopg[binary,pool]` | Remove to shrink image and attack surface |

Full inventory: [technical-debt/outdated-components.md](technical-debt/outdated-components.md) · [analysis/dependency-analysis.md](analysis/dependency-analysis.md)

### 3. Code Quality, Security & Architectural Issues

| # | Severity | Issue | Evidence | Impact |
|---|----------|-------|----------|--------|
| S1 | 🔴 High | AppSync Lambda authorizer always returns `isAuthorized: true` | `cdk/lambda/lib/appsync.js:3` | Anyone with the GraphQL URL can call `sendNotification` / subscribe |
| S2 | 🔴 High | Competency score set from a **client-supplied** `llm_verdict` | `cdk/lambda/lib/studentFunction.js:948-961`, `frontend/src/pages/student/StudentChat.jsx:303` | Students can mark any module 100% complete |
| S3 | 🔴 High | Missing resource ownership checks (IDOR, CWE-639) on `course_id`, `module_id`, `session_id` | `studentFunction.js` (`get_messages`, `update_session_name`), `instructorFunction.js` (all course-scoped routes), `deleteLastMessage.py`, `text_generation/src/main.py`, `getChatLogsFunction.py`, `generatePreSignedURL.py`, `deleteFile.py`, `deleteModule.py` | Any instructor can edit any course; any student can read/alter other sessions by ID |
| S4 | 🔴 High | Database TLS disabled end-to-end | `cdk/lib/database-stack.ts:64,148,155,165`, `cdk/lambda/lib/lib.js:21`, `adminFunction/libadmin.js` | Credentials and student data in cleartext inside the VPC |
| S5 | 🟠 Medium | Lambda authorizer response object is module-level and mutated (`Statement.push`) | `studentAuthorizerFunction.js:62` (same in admin/instructor) | Policy grows across warm invocations; wildcard resource `apiId/stage*` |
| S6 | 🟠 Medium | Access codes generated with `Math.random()` | `instructorFunction.js:74`, `frontend/src/pages/admin/AdminCreateCourse.jsx:29` | Predictable course enrolment codes |
| S7 | 🟠 Medium | Data ingestion uses the **RDS master** credential | `cdk/lib/api-gateway-stack.ts:1157` | Violates least privilege |
| S8 | 🟠 Medium | API Gateway `dataTraceEnabled: true`; authorizer logs full event (token) | `api-gateway-stack.ts:257`, `studentAuthorizerFunction.js:45` | PII/token leakage into CloudWatch |
| S9 | 🟠 Medium | Runtime bugs in admin routes | `adminFunction.js:311` (`return;` → no response), `:324` (`.rollback()` not a postgres.js API), `:384` (`sqlConnection` undefined) | 502/500 errors on error paths |
| S10 | 🟠 Medium | `while not response:` retry loop with no bound | `text_generation/src/helpers/chat.py:224` | Lambda can spin until timeout, burning Bedrock tokens |
| S11 | 🟠 Medium | Textract used without IAM permission | `data_ingestion/src/processing/documents.py:37` vs. no `textract:*` grant in `api-gateway-stack.ts` | OCR silently returns empty text |
| A1 | 🟡 Low | Monolithic switch-router Lambdas | `instructorFunction.js` (1,273 lines), `studentFunction.js` (1,050), `adminFunction.js` (536) | High change risk; no unit seams |
| A2 | 🟡 Low | Duplicated `get_secret`/`connect_to_db` in 8 Python handlers | see [analysis/complexity-analysis.md](analysis/complexity-analysis.md) | Inconsistent fixes |
| A3 | 🟡 Low | Full-module re-index on every S3 event (re-download, re-OCR, re-embed all files) | `documents.py:240-297` | Cost and latency grow with module size |
| A4 | 🟡 Low | DynamoDB history table created at runtime, unprefixed global name | `chat.py:52`, `api-gateway-stack.ts:910` | Not in IaC; collisions across stacks |
| A5 | 🟡 Low | N+1 queries in `GET /instructor/student_modules_messages` | `instructorFunction.js:1137` | Slow for active students |
| A6 | 🟡 Low | Dead code: `getPresignedURL.py`, `initializer.py`, `handleAuth.js`/`useAuth.js`/`getSignedRequest.js`/`sigV4Client.js`, `frontend/src/pages/instructor/CourseDetails.jsx`, `GET /session/messages` route, `layers/download_text_gen_dependencies.py` | various | Confusion; inflated attack surface |
| A7 | 🟡 Low | OpenAPI `params-only` validator keys are malformed (`validateRequestParameters": true`) | `cdk/OpenAPI_Swagger_Definition.yaml:18-20` | Request validation silently disabled |
| A8 | 🟡 Low | No automated tests | `cdk/test/cdk.test.ts` (empty body) | Regressions undetected |
| A9 | 🟡 Low | S3 CORS `allowedOrigins: ["*"]` on all three buckets; CloudWatch RDS logs retention `INFINITE` | `api-gateway-stack.ts:80,1091,1581`; `database-stack.ts:97` | Over-permissive; unbounded log cost |

---

## Navigation to Detailed Sections

| Topic | Document |
|-------|----------|
| Overview of all findings | [technical-debt/summary.md](technical-debt/summary.md) |
| Outdated components (full inventory) | [technical-debt/outdated-components.md](technical-debt/outdated-components.md) |
| Maintenance hotspots | [technical-debt/maintenance-burden.md](technical-debt/maintenance-burden.md) |
| Prioritized action plan | [technical-debt/remediation-plan.md](technical-debt/remediation-plan.md) |
| Comprehensive debt assessment | [analysis/tech-debt.md](analysis/tech-debt.md) |
| Security patterns | [analysis/security-patterns.md](analysis/security-patterns.md) |
| Back to index | [README.md](README.md) |
