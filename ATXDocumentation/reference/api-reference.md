# API Reference

[← README](../README.md) · [interfaces](interfaces.md) · [data-models](data-models.md) · [api-examples](../specialized/api-examples.md) · [behavioral diagrams](../diagrams/behavioral.md)

Catalogue of every callable service: REST operations (from `cdk/OpenAPI_Swagger_Definition.yaml` + handler code), GraphQL operations (`cdk/graphql/schema.graphql`), event-driven handlers and Cognito triggers. Required parameters are taken from the handler validation logic. All REST endpoints are under `https://{apiId}.execute-api.{region}.amazonaws.com/prod/`, require `Authorization: <Cognito ID token>`, and have an `OPTIONS` CORS mock.

## Table of Contents
- [Student Endpoints](#student-endpoints)
- [Instructor Endpoints](#instructor-endpoints)
- [Admin Endpoints](#admin-endpoints)
- [GraphQL (AppSync)](#graphql-appsync)
- [Event-Driven Handlers](#event-driven-handlers)
- [Cognito Triggers](#cognito-triggers)
- [Deployment-Time Handlers](#deployment-time-handlers)
- [Unrouted Code](#unrouted-code)

Legend: **Q** = query string, **B** = JSON body. "Guarded" = email param compared to caller identity.

## Student Endpoints
Authorizer: `studentAuthorizer` (groups student/instructor/admin).

| Method & Path | Handler (case line) | Required params | Behaviour | Guarded |
|---------------|--------------------|-----------------|-----------|---------|
| POST `/student/text_generation` | `TextGenLambdaDockerFunc` (`main.py:175`) | Q `course_id`, `session_id`, `module_id`; Q `session_name` (opt); B `message_content` (opt) | RAG answer; returns `session_name`, `llm_output`, `llm_verdict` | ❌ |
| DELETE `/student/delete_last_message` | `DeleteLastMessage` (`deleteLastMessage.py:116`) | Q `session_id` | Pops last 2 DynamoDB history items and deletes last 2 `Messages` rows | ❌ |
| PUT `/student/update_session_name` | `studentFunction` (:912) | Q `session_id`; B `session_name` | Update `Sessions.session_name` | ❌ |
| POST `/student/create_user` | `studentFunction` (:76) | Q `user_email`, `username`, `first_name`, `last_name`, `preferred_name` | Upsert `Users` (new → roles `['student']`) | ✅ `user_email` |
| GET `/student/get_user_roles` | `studentFunction` (:127) | Q `user_email` | Returns `roles` | ✅ |
| GET `/student/get_name` | `studentFunction` (:156) | Q `user_email` | Returns `first_name` | ✅ |
| GET `/student/course` | `studentFunction` (:185) | Q `email` | Courses the student is enrolled in (with `course_student_access`) | ✅ |
| GET `/student/course_page` | `studentFunction` (:226) | Q `email`, `course_id` | Concepts, modules and scores for the student in course | ✅ email / ❌ course |
| GET `/student/module` | `studentFunction` (:303) | Q `email`, `course_id`, `module_id` | Sessions for the student-module; logs `module access` | ✅ / ❌ |
| POST `/student/create_session` | `studentFunction` (:404) | Q `module_id`, `email`, `course_id`, `session_name` | Insert `Sessions`; logs `session creation` | ✅ / ❌ |
| DELETE `/student/delete_session` | `studentFunction` (:515) | Q `session_id`, `email`, `course_id`, `module_id` | Delete session; logs `session deletion` | ✅ / ❌ |
| GET `/student/get_messages` | `studentFunction` (:600) | Q `session_id` | All messages in session | ❌ |
| POST `/student/create_message` | `studentFunction` (:635) | Q `session_id`, `email`, `course_id`, `module_id`; B `message_content` | Insert student message; logs | ✅ / ❌ |
| POST `/student/create_ai_message` | `studentFunction` (:710) | same as above | Insert AI message (`student_sent=false`) | ✅ / ❌ |
| POST `/student/enroll_student` | `studentFunction` (:785) | Q `student_email`, `course_access_code` | Enrol + create `Student_Modules` | ✅ |
| POST `/student/update_module_score` | `studentFunction` (:948) | Q `module_id`, `student_email`, `course_id`, `llm_verdict` | Set score 100/0 (no downgrade from 100) — **client-trusted** | ✅ email / ❌ verdict |
| *(unrouted)* GET `/session/messages` | `studentFunction` (:883) | Q `session_id` | Not in OpenAPI — unreachable | — |

## Instructor Endpoints
Authorizer: `instructorAuthorizer` (groups instructor/admin).

| Method & Path | Handler | Required params | Behaviour | Guarded |
|---------------|---------|-----------------|-----------|---------|
| POST `/instructor/events_notify` | `NotificationFunction` | B `{message, request_id}` | Echo (AppSync resolver reused via REST) | ❌ |
| POST `/instructor/course_messages` | `sqsFunction` | B `instructor_email`, `course_id`, `request_id` | Insert `chatlogs_notifications`, enqueue export | ❌ |
| GET `/instructor/student_course` | `instructorFunction` (:83) | Q `email` | Courses for a user (instructor-as-student view) | ✅ |
| GET `/instructor/generate_presigned_url` | `GeneratePreSignedURLFunc` | Q `course_id`, `module_id`, `file_name`, `file_type` | 300 s PUT URL | ❌ |
| GET `/instructor/get_all_files` | `GetFilesFunction` | Q `course_id`, `module_id` | Presigned GET URLs + metadata | ❌ |
| GET `/instructor/fetch_chatlogs` | `GetChatLogsFunction` | Q `course_id`, `instructor_email` | Presigned GET URLs for CSVs | ❌ (no email check in Python) |
| GET `/instructor/courses` | `instructorFunction` (:116) | Q `email` | Courses where caller is instructor | ✅ |
| DELETE `/instructor/remove_completed_notification` | `instructorFunction` (:1229) | Q `instructor_email`, `course_id` | Delete notification row | ✅ |
| DELETE `/instructor/delete_file` | `DeleteFileFunc` | Q `course_id`, `module_id`, `file_name`, `file_type` | Delete S3 object + `Module_Files` row | ❌ |
| DELETE `/instructor/delete_module_s3` | `DeleteModuleFunc` | Q `course_id`, `module_id` | Delete all module objects | ❌ |
| PUT `/instructor/update_metadata` | `instructorFunction` (:383) | Q `module_id`, `filename`, `filetype`; B `metadata` | Update `Module_Files.metadata` | ❌ |
| DELETE `/instructor/delete_concept` | `instructorFunction` (:863) | Q `concept_id` | Delete concept (cascade) | ❌ |
| GET `/instructor/view_concepts` | `instructorFunction` (:835) | Q `course_id` | Concepts ordered by number | ❌ |
| GET `/instructor/view_modules` | `instructorFunction` (:806) | Q `course_id` | Modules with concept names | ❌ |
| GET `/instructor/analytics` | `instructorFunction` (:162) | Q `course_id` | Per-module message/access counts, avg & perfect scores (students only) | ❌ |
| POST `/instructor/create_concept` | `instructorFunction` (:268) | Q `course_id`, `concept_number`; B `concept_name` | Insert concept | ❌ |
| PUT `/instructor/edit_concept` | `instructorFunction` (:327) | Q `concept_id`, `concept_number`; B `concept_name` | Update concept | ❌ |
| PUT `/instructor/reorder_module` | `instructorFunction` (:524) | Q `module_id`, `module_number`, `instructor_email`; B `module_name` | Update number | ✅ email |
| POST `/instructor/create_module` | `instructorFunction` (:446) | Q `course_id`, `concept_id`, `module_name`, `module_number`, `instructor_email` | Insert module + `Student_Modules` for all enrolments | ✅ email |
| PUT `/instructor/edit_module` | `instructorFunction` (:575) | Q `module_id`, `instructor_email`, `concept_id`; B `module_name` | Update module | ✅ email |
| GET `/instructor/previous_prompts` | `instructorFunction` (:1065) | Q `course_id`, `instructor_email` | Prompt history from engagement log | ✅ email |
| GET `/instructor/student_modules_messages` | `instructorFunction` (:1095) | Q `student_email`, `course_id` | All sessions/messages per module for a student (N+1) | ❌ |
| PUT `/instructor/prompt` | `instructorFunction` (:643) | Q `course_id`, `instructor_email`; B `prompt` | Update `Courses.system_prompt`; log previous prompt | ✅ email |
| GET `/instructor/view_students` | `instructorFunction` (:713) | Q `course_id` | Enrolled students | ❌ |
| DELETE `/instructor/delete_student` | `instructorFunction` (:741) | Q `course_id`, `instructor_email`, `user_email` | Delete enrolment; log | ✅ instructor |
| DELETE `/instructor/delete_module` | `instructorFunction` (:891) | Q `module_id` | Delete module (cascade) | ❌ |
| GET `/instructor/check_notifications_status` | `instructorFunction` (:1186) | Q `instructor_email`, `course_id` | `{isEnabled, completionStatus, requestId}` | ✅ |
| GET `/instructor/get_prompt` | `instructorFunction` (:919) | Q `course_id` | Current system prompt | ❌ |
| PUT `/instructor/generate_access_code` | `instructorFunction` (:1005) | Q `course_id` | New `XXXX-XXXX-XXXX-XXXX` code (`Math.random`) | ❌ |
| GET `/instructor/get_access_code` | `instructorFunction` (:1038) | Q `course_id` | Current code | ❌ |
| GET `/instructor/view_student_messages` | `instructorFunction` (:951) | Q `student_email`, `course_id` | Messages for a student in course | ❌ |

## Admin Endpoints
Authorizer: `adminAuthorizer` (group admin). Handler `adminFunction` (DB user `app_tc`).

| Method & Path | Case line | Required params | Behaviour |
|---------------|-----------|-----------------|-----------|
| GET `/admin/instructors` | 35 | Q `instructor_email` (unused) | All users with role instructor |
| GET `/admin/courses` | 62 | — | All courses |
| POST `/admin/enroll_instructor` | 77 | Q `course_id`, `instructor_email` | Upsert instructor enrolment + `Student_Modules` |
| POST `/admin/create_course` | 163 | Q `course_name`, `course_department`, `course_number`, `course_access_code`, `course_student_access`; B `system_prompt` | Insert course |
| GET `/admin/courseInstructors` | 220 | Q `course_id` | Instructors for course |
| GET `/admin/instructorCourses` | 241 | Q `instructor_email` | Courses for instructor |
| POST `/admin/updateCourseAccess` | 265 | Q `course_id`, `access` | Toggle `course_student_access` |
| DELETE `/admin/delete_instructor_enrolments` | 291 | Q `instructor_email` | Delete all instructor enrolments (⚠ `return;` bug) |
| DELETE `/admin/delete_course_instructor_enrolments` | 334 | Q `course_id` | Delete instructor enrolments for course |
| DELETE `/admin/delete_course` | 361 | Q `course_id` | Delete course (cascade) (⚠ undefined `sqlConnection` in catch) |
| POST `/admin/elevate_instructor` | 394 | Q `email` | student → instructor; create user if missing |
| POST `/admin/lower_instructor` | 464 | Q `email` | instructor → student; delete instructor enrolments |

## GraphQL (AppSync)

| Operation | Args | Resolver | Auth |
|-----------|------|----------|------|
| `Mutation.sendNotification` | `message: String!`, `request_id: String!` | Lambda `NotificationFunction` | Lambda authorizer (always allow) |
| `Subscription.onNotify` | `request_id: String!` | Subscription on `sendNotification` | same |
| `Query.getNotifications` | — | **none** | — |

## Event-Driven Handlers

| Handler | Event source | Input | Output / side effects |
|---------|--------------|-------|-----------------------|
| `DataIngestLambdaDockerFunc` | S3 `ObjectCreated:*`, `ObjectRemoved:*`, `ObjectRestore:Completed` on data-ingestion bucket | S3 records | `Module_Files` upsert; PGVector re-index |
| `SQSTriggerDockerFunc` | SQS FIFO `{id}-messages-queue.fifo`, batch 1 | `{instructor_email, course_id, request_id}` | CSV to chatlogs bucket; `chatlogs_notifications.completion = true`; AppSync mutation |

## Cognito Triggers

| Trigger | Handler | Logic |
|---------|---------|-------|
| PreSignUp | `preSignup.handler` | Allow only domains from SSM `/AILA/AllowedEmailDomains` |
| PostConfirmation | `addStudentOnSignUp.handler` | Add user to group `Users.roles[0]` or `student` |
| PostAuthentication | `adjustUserRoles.handler` | Reconcile Cognito groups and DB roles ([diagram](../diagrams/behavioral.md#4-login-role-synchronisation)) |

## Deployment-Time Handlers

| Handler | Trigger | Purpose |
|---------|---------|---------|
| `db_setup/index.handler` | CDK `TriggerFunction` on each deploy | Baseline + run migrations; create/rotate `app_rw`, `app_tc` |
| `ecrImageWaiter/index.handler` | CloudFormation custom resource ×3 | Wait for ECR `latest` image, trigger CodeBuild on miss |

## Unrouted Code

| Code | Status |
|------|--------|
| `lambda/getPresignedURL/getPresignedURL.py` | Not referenced by any stack |
| `lambda/initializer/initializer.py` | Superseded by `db_setup` (kept for baseline logic reference) |
| `studentFunction` `GET /session/messages` | Not declared in OpenAPI |
| `generatePreSignedURL.s3_key_exists`, `documents.extract_txt` | Defined, never called |
