# Maintenance Burden

[← README](../README.md) · [summary](summary.md) · [remediation-plan](remediation-plan.md) · [complexity-analysis](../analysis/complexity-analysis.md)

## Table of Contents
- [Hotspot Overview](#hotspot-overview)
- [1. Router Lambdas](#1-router-lambdas)
- [2. Duplicated Infrastructure Helpers](#2-duplicated-infrastructure-helpers)
- [3. API Contract Coupling](#3-api-contract-coupling)
- [4. Ingestion Pipeline Cost & Latency](#4-ingestion-pipeline-cost--latency)
- [5. Dual Sources of Truth](#5-dual-sources-of-truth)
- [6. Known Defects on Error Paths](#6-known-defects-on-error-paths)
- [7. Frontend](#7-frontend)
- [8. Build & Delivery](#8-build--delivery)
- [9. Absence of Tests](#9-absence-of-tests)

## Hotspot Overview

| Area | Severity | Why it is expensive to maintain |
|------|----------|---------------------------------|
| Router Lambdas | Low | 1,273 + 1,050 + 536 lines; 40+ routes sharing one handler; no unit seams |
| Python helper duplication | Low | Same 40-line secret/DB boilerplate in 8 files |
| OpenAPI ⇄ CDK logical IDs | Low | 17 `overrideLogicalId` calls must match YAML `Fn::Sub` names |
| Ingestion re-index | Low | Cost grows with module size × upload frequency |
| Dual data stores | Low | DynamoDB ⇄ RDS messages; Cognito ⇄ RDS roles |
| Error-path defects | Medium | Silent failures and wrong status codes |
| Frontend page size | Low | 900+ line components with inline fetch logic |
| Opaque layer zips | Medium | Upgrades require manual rebuild with unknown inputs |
| No tests | Low | Every change requires manual regression |

## 1. Router Lambdas
- `cdk/lambda/lib/instructorFunction.js` — 24 routes, ~179 decision points.
- `cdk/lambda/lib/studentFunction.js` — 16 routes (one unreachable: `GET /session/messages`), ~141 decision points.
- `cdk/lambda/adminFunction/adminFunction.js` — 12 routes, ~73 decision points.

Each case repeats: query-param presence check → user lookup by email → enrolment lookup → SQL → JSON response. Unused helpers `formatNames` and variable `data` are declared in all three. Any cross-cutting change (CORS, auth, logging) must be applied in dozens of places.

## 2. Duplicated Infrastructure Helpers

| Helper | Copies |
|--------|--------|
| `get_secret()` | `text_generation/src/main.py`, `data_ingestion/src/main.py`, `sqsTrigger/src/main.py`, `deleteFile.py`, `deleteLastMessage.py`, `getFilesFunction.py`, `initializer.py` (dead) |
| `connect_to_db()` | same 7 files (string-joined DSN `key=value` — breaks if the password contains spaces) |
| `get_vectorstore()` | `text_generation/src/helpers/helper.py`, `data_ingestion/src/helpers/helper.py` (identical; both return a tuple despite `Optional[PGVector]` annotation) |
| `initializeConnection()` | `lambda/lib/lib.js`, `lambda/adminFunction/libadmin.js` (differ only in global variable name) |
| JWT authorizer | 3 files differing only in the `groups` value |
| CORS header block | >60 inline copies in JS/Python |

## 3. API Contract Coupling
- The OpenAPI document (4,293 lines) is maintained by hand; every route needs an `options` mock block plus integration block.
- The `params-only` validator has malformed keys (`validateRequestParameters": true`) at `OpenAPI_Swagger_Definition.yaml:18-20`, so request validation is effectively off.
- Integrations refer to Lambda logical IDs; renaming or splitting a function requires coordinated YAML + CDK edits.
- `api-gateway-stack.ts` (1,770 lines) defines every resource in one constructor.

## 4. Ingestion Pipeline Cost & Latency
`process_documents` (`documents.py:240-297`) re-lists and re-processes **every** document in the module for each S3 event, including OCR and semantic chunking (which itself calls the embedding model per sentence). Ten uploads to a module with ten files cause ~100 document passes. The Lambda processes only the first S3 record per invocation (`return` inside the loop in `data_ingestion/src/main.py`).

## 5. Dual Sources of Truth
- **Messages:** DynamoDB `History` (LLM context) vs. RDS `Messages` (analytics/UI). Inserted by different calls from the browser; `deleteLastMessage.py` must pop both and assumes the last two entries align.
- **Roles:** Cognito groups vs. `Users.roles`; reconciled only at login by `adjustUserRoles.js`.
- **Files:** S3 objects vs. `Module_Files` rows — rows inserted by ingestion, deleted by `deleteFile.py`; `deleteModule.py` deletes S3 only (rows removed by FK cascade when the module row is deleted via `instructorFunction`).

## 6. Known Defects on Error Paths

| Location | Defect | Effect |
|----------|--------|--------|
| `adminFunction.js:311` | `return;` without response object | API Gateway 502 for "Instructor not found" |
| `adminFunction.js:324` | `sqlConnectionTableCreator.rollback()` — not a postgres.js API | TypeError masks original error |
| `adminFunction.js:384` | `sqlConnection.rollback()` — `sqlConnection` undefined | ReferenceError on delete failure |
| `text_generation/.../chat.py:224` | `while not response:` | Unbounded retries |
| `chat.py:285` | `sentences[0:i-1]` | Drops a sentence; index −1 when marker is first |
| `chat.py:301` | Unreachable `elif` | Dead logic |
| `text_generation/src/main.py` | `query_params = event.get("queryStringParameters", {})` — `None` when absent | `AttributeError` → 502 (same pattern in 6 Python Lambdas) |
| `data_ingestion/src/main.py` | `return` inside `for record in records` | Only first record processed |
| `sqsTrigger/src/main.py:242+` | Exceptions swallowed with `continue`; returns 200 | Lost export jobs; no DLQ |
| `addStudentOnSignUp.js` | Returns HTTP-style object to Cognito on error | Invalid trigger response |
| `studentFunction.js` `create_user` | Resets `time_account_created` on every login | Incorrect data |
| `handleAuth.js` | Uses `session.credentials.expiration` (Amplify v6 shape differs) | Dead code, would throw |

## 7. Frontend
- Large page components (`Login.jsx` 946, `StudentChat.jsx` 746, `InstructorEditCourse.jsx` 597, `InstructorHomepage.jsx` 527 lines) mix data fetching, state, and rendering.
- Every page re-implements `fetchAuthSession()` + `fetch(...)` + error toast; no API client or React Query/SWR.
- `titleCase` helper duplicated in several pages.
- Orphaned modules: `functions/useAuth.js`, `handleAuth.js`, `getSignedRequest.js`, `sigV4Client.js`, `pages/instructor/CourseDetails.jsx`.
- `VITE_API_KEY` is referenced but never provided by `AmplifyStack`.
- `vite.config.js` defines `global: {}` shim solely for legacy libraries.

## 8. Build & Delivery
- Layer zips (`cdk/layers/*.zip`) are binary artefacts with no source manifest.
- `data_ingestion/requirements.txt` unpinned; the other two images are pinned via pip-tools.
- Dockerfiles run `dnf update -y` (non-reproducible) and install compilers into the runtime image (no multi-stage build).
- `CICDStack` path-filter script is generated with deeply escaped `echo` lines (`cicd-stack.ts:164-249`) — hard to read and modify; `exit 1` on "no changes" marks the build as failed rather than skipped.
- `DBFlowStack` description embeds `new Date()` so the migration Lambda redeploys on every `cdk deploy` (intended, but produces perpetual diffs).
- Hard-coded `ca-central-1` AZs and empty `existingVpcId` constants in `vpc-stack.ts`.

## 9. Absence of Tests
- `cdk/test/cdk.test.ts` contains a test with an empty body.
- No Python tests (`pytest`), no frontend tests, no contract tests for the OpenAPI spec.
- `jest.config.js` only targets `cdk/test`.
See [migration/test-specifications.md](../migration/test-specifications.md) for a proposed baseline suite.
