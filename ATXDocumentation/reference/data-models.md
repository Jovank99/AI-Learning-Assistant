# Data Models

[← README](../README.md) · [database-schema](../specialized/database-schema.md) · [interfaces](interfaces.md) · [ER diagram](../diagrams/structural.md#6-entity-relationship-diagram)

## Table of Contents
- [Relational Model (PostgreSQL)](#relational-model-postgresql)
- [Vector Store Model (PGVector)](#vector-store-model-pgvector)
- [DynamoDB Chat History](#dynamodb-chat-history)
- [Domain Value Sets](#domain-value-sets)
- [Python Types](#python-types)
- [Response DTOs](#response-dtos)
- [Frontend State Shapes](#frontend-state-shapes)

## Relational Model (PostgreSQL)
Source of truth: `cdk/lambda/db_setup/migrations/000_initial_schema.js`. All primary keys are `uuid DEFAULT uuid_generate_v4()`; all FKs are `ON DELETE CASCADE ON UPDATE CASCADE`.

### `Users`
| Column | Type | Constraints |
|--------|------|-------------|
| user_id | uuid | PK |
| user_email | varchar | UNIQUE |
| username, first_name, last_name, preferred_name | varchar | — |
| time_account_created, last_sign_in | timestamp | — |
| roles | varchar[] | values: `student`, `instructor`, `admin` |

### `Courses`
| Column | Type | Notes |
|--------|------|-------|
| course_id | uuid | PK |
| course_name, course_department | varchar | — |
| course_number | integer | — |
| course_access_code | varchar | `XXXX-XXXX-XXXX-XXXX` |
| course_student_access | bool | enrolment open flag |
| system_prompt | text | injected into LLM system prompt |

### `Course_Concepts`
`concept_id` uuid PK · `course_id` uuid FK→Courses · `concept_name` varchar · `concept_number` integer

### `Course_Modules`
`module_id` uuid PK · `concept_id` uuid FK→Course_Concepts · `module_name` varchar (also the LLM "topic") · `module_number` integer

### `Enrolments`
| Column | Type | Notes |
|--------|------|-------|
| enrolment_id | uuid | PK |
| user_id | uuid | FK→Users |
| course_id | uuid | FK→Courses |
| enrolment_type | varchar | `student` / `instructor` |
| course_completion_percentage, time_spent | integer | not populated by code |
| time_enroled | timestamp | — |
| — | — | UNIQUE (`course_id`, `user_id`) — `unique_course_user` |

### `Module_Files`
`file_id` uuid PK · `module_id` FK→Course_Modules · `filetype`, `s3_bucket_reference`, `filepath`, `filename` varchar · `time_uploaded` timestamp · `metadata` text (instructor-editable description)

### `Student_Modules`
`student_module_id` uuid PK · `course_module_id` FK→Course_Modules · `enrolment_id` FK→Enrolments · `module_score` integer (0 or 100) · `last_accessed` timestamp · `module_context_embedding` float[] (unused)

### `Sessions`
`session_id` uuid PK · `student_module_id` FK→Student_Modules · `session_name` varchar · `session_context_embeddings` float[] (unused) · `last_accessed` timestamp

### `Messages`
`message_id` uuid PK · `session_id` FK→Sessions · `student_sent` bool · `message_content` varchar · `time_sent` timestamp

### `User_Engagement_Log`
`log_id` uuid PK · `user_id` FK→Users · `course_id` FK→Courses · `module_id` FK→Course_Modules · `enrolment_id` FK→Enrolments · `timestamp` · `engagement_type` varchar · `engagement_details` text

### `chatlogs_notifications`
`id` uuid PK · `course_id` uuid NOT NULL FK→Courses · `instructor_email` varchar NOT NULL FK→Users(user_email) · `request_id` uuid NOT NULL · `completion` boolean DEFAULT false

### `pgmigrations`
node-pg-migrate tracking table (`id`, `name`, `run_on`).

## Vector Store Model (PGVector)
Created by `langchain_postgres.PGVector` (not by migrations):
- `langchain_pg_collection` — one row per collection; **collection name = `module_id`**.
- `langchain_pg_embedding` — `id`, `collection_id`, `embedding vector` (Titan v2 dimension), `document` text, `cmetadata` jsonb (`source = s3://{embedding-bucket}/{course}/{module}/documents/{file}`, `doc_id`).
- `upsertion_record` (LangChain `SQLRecordManager`) — namespace `pgvector/{module_id}`; tracks keys for `cleanup="full"` indexing.
- Requires the `vector` extension (created by PGVector on first use with the master credential in ingestion).

## DynamoDB Chat History
Table name from SSM `/{id}/AILA/TableName` (default `DynamoDB-Conversation-Table`), created at runtime.

| Attribute | Type | Notes |
|-----------|------|-------|
| `SessionId` | S (HASH) | = `Sessions.session_id` |
| `History` | L of M | LangChain message dicts `{type: "human"|"ai", data: {content, ...}}` |

Billing: `PAY_PER_REQUEST`. No TTL, no PITR, not encrypted with CMK (default).

## Domain Value Sets

| Field | Values | Source |
|-------|--------|--------|
| `Users.roles[]` / Cognito groups | `student`, `instructor`, `admin` (+ Cognito-only `techadmin`) | `api-gateway-stack.ts`, `adminFunction.js` |
| `Enrolments.enrolment_type` | `student`, `instructor` | router Lambdas |
| `User_Engagement_Log.engagement_type` | `module access`, `session creation`, `session deletion`, `message creation`, `AI message creation`, `instructor_updated_prompt`, `instructor_deleted_student` | `studentFunction.js`, `instructorFunction.js` |
| `Student_Modules.module_score` | `0`, `100` | `update_module_score` |
| File types | `pdf, docx, pptx, txt, xlsx, xps, mobi, cbz` | `generatePreSignedURL.py`, `deleteFile.py`, `documents.py` |
| CSV columns (chat-log export) | `user_id, module_name, concept_name, session_id, message, sent_by_student, competency_status, timestamp` | `sqsTrigger/src/main.py:139-142` |

## Python Types

| Type | Fields | Usage |
|------|--------|-------|
| `LLM_evaluation(BaseModel)` | `response: str`, `verdict: str` | Declared, unused (`chat.py:11`) |
| `vectorstore_config_dict` | `collection_name, dbname, user, password, host, port` | Passed between TextGen/ingestion helpers |
| `get_llm_output` result | `{llm_output: str, llm_verdict: bool}` | TextGen response |

## Response DTOs

| Endpoint | Response shape |
|----------|----------------|
| `/student/text_generation` | `{session_name, llm_output, llm_verdict}` |
| `/instructor/analytics` | `[{module_id, module_name, concept_number, module_number, message_count, access_count, average_score, perfect_score_percentage}]` |
| `/instructor/check_notifications_status` | `{isEnabled, completionStatus, requestId}` |
| `/instructor/student_modules_messages` | `{ [module_name]: [{sessionName, messages:[{student_sent, message_content, time_sent}]}] }` |
| `/instructor/get_all_files` | `{document_files: {"name.ext": {url, metadata}}}` (see handler) |
| `/instructor/fetch_chatlogs` | `{log_files: {"<timestamp>.csv": "<presigned url>"}}` |
| `/instructor/generate_presigned_url` | `{presignedurl}` |
| Most CRUD routes | Row arrays from postgres.js serialized with `JSON.stringify` |

## Frontend State Shapes

| Component | Key state |
|-----------|-----------|
| `App` | `user` (access-token payload), `userGroup[]`, `course`, `module`, `isInstructorAsStudent` |
| `StudentChat` | `session`, `sessions[]`, `messages[]`, `newMessage`, `isAItyping`, `isSubmitting`, `currentSessionId` |
| `InstructorHomepage` | `rows[]` (courses), selected course, notifications map (context) |
| `NotificationContext` | `{[courseId]: boolean}` |
