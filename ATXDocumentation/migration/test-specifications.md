# Test Specifications

[← README](../README.md) · [component-order](component-order.md) · [validation-criteria](validation-criteria.md) · [api-reference](../reference/api-reference.md)

Proposed test cases to validate behaviour before and after migration. Current state: no effective tests exist (`cdk/test/cdk.test.ts` is an empty body). IDs are referenced by [validation-criteria](validation-criteria.md).

## Table of Contents
- [Test Levels](#test-levels)
- [Infrastructure (CDK Assertions)](#infrastructure-cdk-assertions)
- [Authorizers](#authorizers)
- [Student API](#student-api)
- [Instructor API](#instructor-api)
- [Admin API](#admin-api)
- [Text Generation](#text-generation)
- [Data Ingestion](#data-ingestion)
- [Chat-Log Export](#chat-log-export)
- [Cognito Triggers](#cognito-triggers)
- [Database Migrations](#database-migrations)
- [Frontend](#frontend)
- [Security Regression](#security-regression)

## Test Levels

| Level | Tooling (suggested) | Scope |
|-------|---------------------|-------|
| Unit | Jest (Node), pytest (Python), Vitest + Testing Library (frontend) | Pure functions, handlers with mocked AWS clients (`aws-sdk-client-mock`, `moto`/`botocore.stub`) |
| Integration | pytest / Jest against Postgres + pgvector container, LocalStack | SQL correctness, ingestion |
| Contract | OpenAPI-driven tests | Every route: required params → 400; happy path → shape |
| Infrastructure | `aws-cdk-lib/assertions` | Resource properties, IAM, runtimes |
| E2E | Playwright | Core user journeys |

## Infrastructure (CDK Assertions)

| ID | Test | Expected |
|----|------|----------|
| INF-01 | All `AWS::Lambda::Function` `Runtime` values | Only `nodejs24.x` / `python3.12` (or newer); no `nodejs22.x` |
| INF-02 | RDS proxies | `RequireTLS: true` (post-fix) |
| INF-03 | Parameter group | `rds.force_ssl = 1` (post-fix) |
| INF-04 | S3 buckets | BlockPublicAccess all true; bucket policy denies non-TLS |
| INF-05 | WAF association | Exists for `prod` stage with 3 rules |
| INF-06 | Logical IDs | 17 overridden IDs present (15 referenced by OpenAPI + DataIngest/SQSTrigger) |
| INF-07 | DynamoDB history table | Defined in template (post-fix) |
| INF-08 | IAM | No `secretsmanager:*` on `secret:*` (post-fix); no `AmazonS3FullAccess` |
| INF-09 | Cognito | Password policy ≥10, all classes required; 4 groups exist |
| INF-10 | SQS | FIFO; consumer has DLQ (post-fix) |

## Authorizers

| ID | Case | Expected |
|----|------|----------|
| AUTH-01 | Valid ID token in `student` group → student authorizer | Allow; `context.userId = sub` |
| AUTH-02 | Valid token without required group → admin authorizer | `Unauthorized` |
| AUTH-03 | Expired/tampered token | `Unauthorized` |
| AUTH-04 | Access token instead of ID token | `Unauthorized` |
| AUTH-05 | Two sequential invocations | Policy has exactly 1 statement each time |
| AUTH-06 | Authorizer does not log token | No token in captured logs |

## Student API

| ID | Route | Case | Expected |
|----|-------|------|----------|
| STU-01 | `POST /student/create_user` | New email | Row inserted, roles `['student']` |
| STU-02 | same | Existing email | Names updated; `time_account_created` unchanged (post-fix) |
| STU-03 | any route | `email` ≠ caller | 401 |
| STU-04 | `POST /student/enroll_student` | Valid code, access open | 201; Enrolment + one Student_Module per module |
| STU-05 | same | Access closed | 404 |
| STU-06 | same | Already enrolled | 201; no duplicate rows |
| STU-07 | `GET /student/course_page` | Enrolled | Concepts/modules/scores ordered |
| STU-08 | `GET /student/module` | — | Sessions list; engagement `module access` logged |
| STU-09 | `POST /student/create_session` → `create_message` → `create_ai_message` | — | Messages persisted with correct `student_sent` |
| STU-10 | `DELETE /student/delete_session` | — | Session + messages cascade-deleted; engagement logged |
| STU-11 | `PUT /student/update_session_name` | Own session | Updated |
| STU-12 | `POST /student/update_module_score` | verdict=false when score=100 | Score stays 100 |
| STU-13 | `DELETE /student/delete_last_message` | ≥2 messages | Last two removed from DynamoDB and RDS |
| STU-14 | unknown route | — | 400 "Unsupported route" |

## Instructor API

| ID | Route | Expected |
|----|-------|----------|
| INS-01 | `GET /instructor/courses` | Only courses with instructor enrolment |
| INS-02 | `POST /instructor/create_concept` / `PUT edit_concept` / `DELETE delete_concept` | CRUD; cascade deletes modules |
| INS-03 | `POST /instructor/create_module` | Module + Student_Modules for every enrolment |
| INS-04 | `PUT /instructor/reorder_module`, `edit_module` | Numbers/names updated |
| INS-05 | `GET /instructor/analytics` | Counts match fixture data; only `student` role counted |
| INS-06 | `PUT /instructor/prompt` → `GET previous_prompts` | Previous prompt logged with timestamp |
| INS-07 | `PUT /instructor/generate_access_code` | Format `^[A-Z0-9]{4}(-[A-Z0-9]{4}){3}$` |
| INS-08 | `DELETE /instructor/delete_student` | Enrolment removed; engagement logged |
| INS-09 | `GET /instructor/student_modules_messages` | Grouped by module, sessions ordered |
| INS-10 | `GET /instructor/generate_presigned_url` | Unsupported ext → 400; supported → URL with correct key/content-type |
| INS-11 | `GET /instructor/get_all_files` | Map of files with URL + metadata (file names containing dots handled) |
| INS-12 | `DELETE /instructor/delete_file`, `delete_module_s3` | S3 objects removed; row removed |
| INS-13 | `check_notifications_status` / `remove_completed_notification` | State transitions per [state machine](../diagrams/behavioral.md#8-state-machines) |

## Admin API

| ID | Route | Expected |
|----|-------|----------|
| ADM-01 | `POST /admin/create_course` | Course created with prompt |
| ADM-02 | `POST /admin/enroll_instructor` | Upsert; Student_Modules created |
| ADM-03 | `POST /admin/elevate_instructor` | student→instructor; unknown email → new user 201; admin unchanged |
| ADM-04 | `POST /admin/lower_instructor` | instructor→student; instructor enrolments deleted |
| ADM-05 | `DELETE /admin/delete_instructor_enrolments` unknown email | 404 JSON (post-fix; currently 502) |
| ADM-06 | `DELETE /admin/delete_course` DB error | 500 JSON (post-fix; currently ReferenceError) |
| ADM-07 | `POST /admin/updateCourseAccess` | Flag toggled |

## Text Generation

| ID | Unit | Case | Expected |
|----|------|------|----------|
| TG-01 | `get_llm_output` | No marker | `llm_verdict=False`, text unchanged |
| TG-02 | same | Marker in last sentence, previous sentence is a statement | `True`, congratulation + other modules appended |
| TG-03 | same | Marker after a question | `False` |
| TG-04 | same | Marker in first sentence | No index wrap-around (post-fix) |
| TG-05 | `split_into_sentences` | Abbreviations "Dr.", "U.S." | Not split |
| TG-06 | `update_session_name` | 2 human + 2 ai messages | Name returned (≤30 chars) |
| TG-07 | same | Other counts | `None` |
| TG-08 | `handler` | Missing `course_id`/`session_id`/`module_id` | 400 each |
| TG-09 | `handler` | `queryStringParameters = None` | 400 (post-fix; currently 502) |
| TG-10 | `handler` | LLM returns empty repeatedly | Bounded retries then 500 (post-fix) |
| TG-11 | `handler` | Caller not enrolled in course | 403 (post-fix) |

## Data Ingestion

| ID | Unit | Expected |
|----|------|----------|
| ING-01 | `parse_s3_file_path("c/m/documents/a.b.pdf")` | `("c","m","documents","a.b","pdf")` |
| ING-02 | `parse_s3_file_path` invalid depth | `ValueError` |
| ING-03 | `clean_text` | Drops <20 chars or <3 words; strips non-ASCII |
| ING-04 | `handler` ObjectCreated | `Module_Files` upserted; vectors indexed with `source` metadata |
| ING-05 | `handler` ObjectRemoved | Vectors for that source removed |
| ING-06 | Multi-record event | All records processed (post-fix) |
| ING-07 | Scanned PDF page | Textract invoked; text extracted (post IAM fix) |

## Chat-Log Export

| ID | Case | Expected |
|----|------|----------|
| EXP-01 | `sqsFunction` missing field | 400 |
| EXP-02 | Happy path | Notification row `completion=false`; SQS message with group/dedup IDs |
| EXP-03 | `SQSTrigger` | CSV header matches 8 columns; S3 key `{course}/{email}/{ts}.csv`; row `completion=true`; mutation sent |
| EXP-04 | Failure | Message retried / sent to DLQ (post-fix) |
| EXP-05 | AppSync unauthenticated mutation | Rejected (post-fix) |

## Cognito Triggers

| ID | Trigger | Case | Expected |
|----|---------|------|----------|
| COG-01 | PreSignUp | Allowed domain | Event returned |
| COG-02 | PreSignUp | Disallowed domain | Throws |
| COG-03 | PostConfirmation | No DB row | Added to `student` group |
| COG-04 | PostAuthentication | Cognito admin, DB not admin | DB gains admin |
| COG-05 | PostAuthentication | DB instructor, Cognito student | Cognito group switched to instructor |
| COG-06 | PostAuthentication | DB admin, Cognito instructor | DB roles set to `['instructor']` |

## Database Migrations

| ID | Case | Expected |
|----|------|----------|
| DB-01 | Fresh DB | All 11 tables + FKs + unique constraint created; `pgmigrations` has `000_initial_schema` |
| DB-02 | Legacy DB (tables, no `pgmigrations`) | Baseline inserted; no DDL re-run |
| DB-03 | Re-run | Idempotent; passwords rotated; secrets updated |
| DB-04 | `down` | All tables dropped in reverse order |

## Frontend

| ID | Journey | Expected |
|----|---------|----------|
| FE-01 | Sign up → confirm → sign in (student) | Lands on student homepage |
| FE-02 | Enrol with access code | Course appears |
| FE-03 | Chat until competency | Module shows complete |
| FE-04 | Instructor creates concept/module, uploads file | File listed; ingestion completes |
| FE-05 | Instructor exports chat logs | Notification alert; CSV downloadable |
| FE-06 | Admin creates course and assigns instructor | Instructor sees course |
| FE-07 | Instructor "view as student" toggle | Student homepage rendered |

## Security Regression

| ID | Attack | Expected after fixes |
|----|--------|----------------------|
| SEC-01 | Student calls `update_module_score?llm_verdict=true` without competency | Rejected / endpoint removed |
| SEC-02 | Student reads `get_messages` for another student's session | 403 |
| SEC-03 | Instructor A calls `/instructor/analytics?course_id=<B's course>` | 403 |
| SEC-04 | Unauthenticated GraphQL `sendNotification` | 401 |
| SEC-05 | Instructor fetches chat logs with another instructor's email | 403 |
| SEC-06 | DB connection without TLS | Refused by proxy |
| SEC-07 | Presign with `file_name="../../x"` | Rejected / sanitized |
