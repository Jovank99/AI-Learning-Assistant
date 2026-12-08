# Database Schema & Query Patterns

[← README](../README.md) · [data-models](../reference/data-models.md) · [ER diagram](../diagrams/structural.md#6-entity-relationship-diagram) · [infrastructure](infrastructure.md)

## Table of Contents
- [Engine & Topology](#engine--topology)
- [DDL (equivalent SQL)](#ddl-equivalent-sql)
- [Migration and Role Bootstrap](#migration-and-role-bootstrap)
- [Database Roles & Access](#database-roles--access)
- [Query Patterns](#query-patterns)
- [Index Recommendations](#index-recommendations)
- [Vector Store](#vector-store)

## Engine & Topology
- Amazon RDS PostgreSQL 16, `db.t3.micro`, Multi-AZ, 100 GB (autoscale to 115 GB), encrypted, 7-day backups, deletion protection, enhanced monitoring 60 s, CloudWatch logs retained forever.
- Database name: `aila`. Parameter group sets `rds.force_ssl = 0`.
- Three RDS Proxies, each bound to one secret: `app_rw` (default proxy), `app_tc` (table-creator proxy), master (admin proxy). All `requireTLS: false`.

## DDL (equivalent SQL)
Derived from `cdk/lambda/db_setup/migrations/000_initial_schema.js`.

```sql
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

CREATE TABLE "Users" (
  user_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_email varchar UNIQUE, username varchar, first_name varchar, last_name varchar,
  preferred_name varchar, time_account_created timestamp, roles varchar[], last_sign_in timestamp);

CREATE TABLE "Courses" (
  course_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  course_name varchar, course_department varchar, course_number integer,
  course_access_code varchar, course_student_access bool, system_prompt text);

CREATE TABLE "Course_Concepts" (concept_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  course_id uuid REFERENCES "Courses"(course_id) ON DELETE CASCADE ON UPDATE CASCADE,
  concept_name varchar, concept_number integer);

CREATE TABLE "Course_Modules" (module_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  concept_id uuid REFERENCES "Course_Concepts"(concept_id) ON DELETE CASCADE ON UPDATE CASCADE,
  module_name varchar, module_number integer);

CREATE TABLE "Enrolments" (enrolment_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id uuid REFERENCES "Users"(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
  course_id uuid REFERENCES "Courses"(course_id) ON DELETE CASCADE ON UPDATE CASCADE,
  enrolment_type varchar, course_completion_percentage integer, time_spent integer, time_enroled timestamp,
  CONSTRAINT unique_course_user UNIQUE (course_id, user_id));

CREATE TABLE "Module_Files" (file_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  module_id uuid REFERENCES "Course_Modules"(module_id) ON DELETE CASCADE ON UPDATE CASCADE,
  filetype varchar, s3_bucket_reference varchar, filepath varchar, filename varchar,
  time_uploaded timestamp, metadata text);

CREATE TABLE "Student_Modules" (student_module_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  course_module_id uuid REFERENCES "Course_Modules"(module_id) ON DELETE CASCADE ON UPDATE CASCADE,
  enrolment_id uuid REFERENCES "Enrolments"(enrolment_id) ON DELETE CASCADE ON UPDATE CASCADE,
  module_score integer, last_accessed timestamp, module_context_embedding float[]);

CREATE TABLE "Sessions" (session_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  student_module_id uuid REFERENCES "Student_Modules"(student_module_id) ON DELETE CASCADE ON UPDATE CASCADE,
  session_name varchar, session_context_embeddings float[], last_accessed timestamp);

CREATE TABLE "Messages" (message_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  session_id uuid REFERENCES "Sessions"(session_id) ON DELETE CASCADE ON UPDATE CASCADE,
  student_sent bool, message_content varchar, time_sent timestamp);

CREATE TABLE "User_Engagement_Log" (log_id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id uuid REFERENCES "Users"(user_id) ON DELETE CASCADE ON UPDATE CASCADE,
  course_id uuid REFERENCES "Courses"(course_id) ON DELETE CASCADE ON UPDATE CASCADE,
  module_id uuid REFERENCES "Course_Modules"(module_id) ON DELETE CASCADE ON UPDATE CASCADE,
  enrolment_id uuid REFERENCES "Enrolments"(enrolment_id) ON DELETE CASCADE ON UPDATE CASCADE,
  "timestamp" timestamp, engagement_type varchar, engagement_details text);

CREATE TABLE chatlogs_notifications (id uuid PRIMARY KEY DEFAULT uuid_generate_v4(),
  course_id uuid NOT NULL REFERENCES "Courses"(course_id) ON DELETE CASCADE ON UPDATE CASCADE,
  instructor_email varchar NOT NULL REFERENCES "Users"(user_email) ON DELETE CASCADE ON UPDATE CASCADE,
  request_id uuid NOT NULL, completion boolean DEFAULT false);
```

## Migration and Role Bootstrap
`cdk/lambda/db_setup/index.js` (runs on every deploy via CDK `TriggerFunction`):
1. `getSecret(DB_SECRET_NAME)` — master credentials.
2. `ensureBaselineOrMigrate` — if `Users` exists but `pgmigrations` does not, create `pgmigrations` and mark `000_initial_schema` applied; then `node-pg-migrate up`.
3. `createAppUsers` — in one transaction: create roles `readwrite` / `tablecreator` if missing; grant CONNECT, USAGE, DML on all tables, default privileges, sequence usage; `tablecreator` also gets `CREATE ON SCHEMA public`; create/alter users `app_rw` / `app_tc` with new 32-hex-char random passwords.
4. Write rotated credentials to `{id}-AILA/userCredentials/rdsDbCredential` and `{id}-AILA/userCredentials/TableCreator`.

## Database Roles & Access

| DB user | Granted role | Privileges | Used by |
|---------|--------------|-----------|---------|
| master (`DB_Username`) | rds_superuser | All | db_setup, DataIngest |
| `app_tc` | `tablecreator` | DML + CREATE on public | adminFunction, Cognito triggers |
| `app_rw` | `readwrite` | DML | studentFunction, instructorFunction, sqsFunction, TextGen, SQSTrigger, GetFiles, DeleteFile, DeleteLastMessage |

Note: TextGen uses `app_rw` and PGVector attempts `CREATE EXTENSION IF NOT EXISTS vector` on init — succeeds as a no-op only because ingestion (master) created it first.

## Query Patterns

| Pattern | Example | Location |
|---------|---------|----------|
| Lookup by email then by id | `SELECT user_id FROM "Users" WHERE user_email = $1` → enrolment lookup | Almost every router case |
| Upsert via `ON CONFLICT` | `INSERT INTO "Enrolments" … ON CONFLICT (course_id, user_id) DO NOTHING/UPDATE` | enrol student/instructor |
| Fan-out inserts | `INSERT INTO "Student_Modules"` per module/enrolment via `Promise.all` | enrol, create_module |
| Aggregations with LEFT JOINs | `COUNT(m.message_id)`, `AVG(module_score)`, perfect-score % | `GET /instructor/analytics` |
| Array membership | `'student' = ANY(u.roles)`, `roles @> ARRAY['instructor']::varchar[]` | analytics, admin |
| Array update | `array_append(roles, 'admin')` | adjustUserRoles |
| Wide export join | Messages ⋈ Sessions ⋈ Student_Modules ⋈ Course_Modules ⋈ Course_Concepts ⋈ Enrolments ⋈ Users | `sqsTrigger.query_chat_logs` |
| Last-N delete | `SELECT message_id … ORDER BY time_sent DESC LIMIT 2` then `DELETE … WHERE message_id IN %s` | deleteLastMessage |
| Cascading delete | `DELETE FROM "Courses" WHERE course_id = $1` | admin delete_course |

All statements are parameterized. No explicit transactions in router Lambdas (multi-statement operations are not atomic).

## Index Recommendations
PostgreSQL does not auto-index FK columns. Recommended (new migration `001_fk_indexes`):

```sql
CREATE INDEX ON "Course_Concepts"(course_id);
CREATE INDEX ON "Course_Modules"(concept_id);
CREATE INDEX ON "Enrolments"(user_id);
CREATE INDEX ON "Student_Modules"(enrolment_id);
CREATE INDEX ON "Student_Modules"(course_module_id);
CREATE INDEX ON "Sessions"(student_module_id);
CREATE INDEX ON "Messages"(session_id, time_sent);
CREATE INDEX ON "Module_Files"(module_id, filename, filetype);
CREATE INDEX ON "User_Engagement_Log"(course_id, engagement_type);
CREATE INDEX ON "Courses"(course_access_code);
CREATE INDEX ON chatlogs_notifications(instructor_email, course_id);
```

## Vector Store
- Library: `langchain_postgres.PGVector` (`use_jsonb=True`), driver `psycopg` 3 via SQLAlchemy.
- One **collection per module** (`collection_name = module_id`).
- Indexing via `langchain_classic.indexes.index(docs, SQLRecordManager("pgvector/{module_id}"), vectorstore, cleanup="full", source_id_key="source")`.
- Retrieval: `vectorstore.as_retriever()` (default similarity, k = 4) wrapped by `create_history_aware_retriever`.
- No HNSW/IVFFlat index is created → sequential scan per collection (acceptable for small modules).
