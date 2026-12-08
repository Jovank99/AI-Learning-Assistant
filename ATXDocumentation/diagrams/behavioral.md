# Behavioral Diagrams

[← README](../README.md) · [structural](structural.md) · [architecture](architecture.md) · [components](../architecture/components.md)

Scope: core application business flows only (build/test/lint/publish flows excluded).

## Table of Contents
1. [Student Chat Turn (RAG)](#1-student-chat-turn-rag)
2. [Competency Detection Activity](#2-competency-detection-activity)
3. [Document Upload & Ingestion](#3-document-upload--ingestion)
4. [Login Role Synchronisation](#4-login-role-synchronisation)
5. [Sign-up Flow](#5-sign-up-flow)
6. [Chat-Log Export (Async)](#6-chat-log-export-async)
7. [Student Enrolment](#7-student-enrolment)
8. [State Machines](#8-state-machines)
9. [Data Flow Diagram](#9-data-flow-diagram)
10. [Error Handling Patterns](#10-error-handling-patterns)

## 1. Student Chat Turn (RAG)
Source: `frontend/src/pages/student/StudentChat.jsx:205-345`, `cdk/text_generation/src/main.py:175-377`, `helpers/chat.py`.

```mermaid
sequenceDiagram
  autonumber
  actor S as Student (SPA)
  participant GW as API Gateway + studentAuthorizer
  participant SF as studentFunction
  participant TG as TextGen Lambda
  participant DB as RDS (via Proxy)
  participant VS as PGVector (RDS)
  participant DDB as DynamoDB history
  participant BR as Bedrock

  S->>GW: POST /student/create_message?session_id&email&course_id&module_id {message_content}
  GW->>SF: invoke (context.userId=sub)
  SF->>SF: AdminGetUser → caller email; compare to ?email
  SF->>DB: INSERT Messages(student_sent=true); UPDATE Sessions.last_accessed; INSERT User_Engagement_Log
  SF-->>S: [message row]
  S->>GW: POST /student/text_generation?course_id&session_id&module_id&session_name {message_content}
  GW->>TG: invoke
  TG->>DB: SELECT system_prompt FROM Courses; SELECT module_name FROM Course_Modules
  TG->>BR: (history-aware retriever) rephrase question using chat history
  TG->>VS: similarity search in collection = module_id
  TG->>DDB: read History for SessionId
  TG->>BR: Llama3 70B with system prompt + context + history
  TG->>DDB: append human + ai messages
  TG->>TG: get_llm_output → llm_verdict
  TG->>BR: (first exchange only) generate session name
  TG-->>S: {session_name, llm_output, llm_verdict}
  par
    S->>GW: PUT /student/update_session_name {session_name}
  and
    S->>GW: POST /student/update_module_score?llm_verdict=<client value>
    Note over S,GW: ⚠ score is trusted from client (High severity)
  end
  S->>GW: POST /student/create_ai_message {message_content=llm_output}
  GW->>SF: INSERT Messages(student_sent=false)
```

## 2. Competency Detection Activity
Source: `cdk/text_generation/src/helpers/chat.py:254-310`.

```mermaid
flowchart TD
  A[LLM response] --> B{contains 'COMPETENCY ACHIEVED'?}
  B -- No --> N[llm_verdict = False<br/>return response]
  B -- Yes --> C[split_into_sentences]
  C --> D[find sentence i containing marker]
  D --> E[llm_response = join sentences 0..i-2]
  E --> F{sentence i-1 ends with '?'}
  F -- Yes --> G[llm_verdict = False]
  F -- No --> H[query other module names in course]
  H --> I[llm_output = llm_response + congratulations + recommendations<br/>llm_verdict = True]
  B -. unreachable branch .-> J["elif 'compet' or 'master' in response"]
```
Notes: slice `sentences[0:i-1]` drops the sentence immediately before the marker; when `i == 0`, `sentences[i-1]` wraps to the last sentence. The `elif` branch can never execute because the preceding branches are exhaustive.

## 3. Document Upload & Ingestion
Source: `InstructorNewModule.jsx`/`InstructorEditCourse.jsx`, `generatePreSignedURL.py`, `data_ingestion/src/*`.

```mermaid
sequenceDiagram
  autonumber
  actor I as Instructor (SPA)
  participant GW as API GW + instructorAuthorizer
  participant PS as GeneratePreSignedURLFunc
  participant S3 as S3 data-ingestion bucket
  participant DI as DataIngest Lambda
  participant DB as RDS (master via admin proxy)
  participant TX as Textract
  participant E as S3 embedding bucket
  participant BR as Bedrock Titan v2

  I->>GW: GET /instructor/generate_presigned_url?course_id&module_id&file_name&file_type
  GW->>PS: invoke
  PS-->>I: presigned PUT URL (300 s)
  I->>S3: PUT {course}/{module}/documents/{name}.{ext}
  S3-->>DI: ObjectCreated event
  DI->>DB: upsert Module_Files
  loop every document under {course}/{module}/documents
    DI->>S3: download
    loop each page (PyMuPDF)
      alt text < 30 chars
        DI->>TX: DetectDocumentText(page PNG)  (⚠ no IAM grant)
      end
      DI->>E: put page .txt
    end
    loop each page txt
      DI->>E: get page txt
      DI->>BR: embed sentences (SemanticChunker)
      DI->>E: delete page txt
    end
  end
  DI->>BR: embed chunks
  DI->>DB: index(cleanup="full") via SQLRecordManager → PGVector
```
On `ObjectRemoved`, the same re-index runs without the `Module_Files` upsert, so removed documents are purged by `cleanup="full"`.

## 4. Login Role Synchronisation
Source: `cdk/lambda/lib/adjustUserRoles.js`.

```mermaid
flowchart TD
  A[PostAuthentication trigger] --> B[AdminListGroupsForUser → cognitoRoles]
  B --> C[AdminGetUser → email]
  C --> D[SELECT roles FROM Users WHERE user_email]
  D --> E{'admin' in cognitoRoles?}
  E -- Yes --> F{'admin' in dbRoles?}
  F -- No --> G[UPDATE Users SET roles = array_append roles 'admin']
  F -- Yes --> Z[return event]
  E -- No --> H{cognito has instructor/student?}
  H -- No --> Z
  H -- Yes --> I{'admin' in dbRoles?}
  I -- Yes --> J[UPDATE Users SET roles = cognitoNonAdminRole]
  I -- No --> K{dbRoles 0 != cognito role?}
  K -- Yes --> L[AdminRemoveUserFromGroup cognitoRole<br/>AdminAddUserToGroup dbRoles 0]
  K -- No --> Z
  G --> Z
  J --> Z
  L --> Z
```
Admin elevation via `POST /admin/elevate_instructor` writes only the DB; the Cognito group is corrected at the user's next login.

## 5. Sign-up Flow

```mermaid
sequenceDiagram
  actor U as User
  participant SPA as Login.jsx
  participant C as Cognito
  participant PS as preSignup
  participant PC as addStudentOnSignUp
  participant SF as studentFunction
  U->>SPA: email, password, names
  SPA->>C: signUp
  C->>PS: PreSignUp
  PS->>PS: domain ∈ SSM /AILA/AllowedEmailDomains ?
  PS-->>C: allow / throw
  C-->>U: verification code email
  U->>SPA: code
  SPA->>C: confirmSignUp
  C->>PC: PostConfirmation
  PC->>PC: group = Users.roles[0] or 'student'; AdminAddUserToGroup
  SPA->>C: signIn
  SPA->>SF: POST /student/create_user?user_email&username&first_name&last_name&preferred_name
  SF->>SF: INSERT Users (roles ['student']) or UPDATE names + last_sign_in (⚠ also resets time_account_created)
```

## 6. Chat-Log Export (Async)

```mermaid
sequenceDiagram
  actor I as Instructor (ChatLogs.jsx)
  participant GW as API GW
  participant QF as sqsFunction
  participant DB as RDS
  participant Q as SQS FIFO
  participant T as SQSTrigger Lambda
  participant S3 as S3 chatlogs
  participant AS as AppSync
  participant NF as NotificationFunction
  I->>GW: POST /instructor/course_messages {instructor_email, course_id, request_id}
  GW->>QF: invoke
  QF->>DB: INSERT chatlogs_notifications(completion=false)
  QF->>Q: SendMessage(group=course_id, dedup=email-course-request)
  I->>AS: WebSocket subscribe onNotify(request_id)
  Q->>T: message (batch 1)
  T->>DB: SELECT messages JOIN 6 tables WHERE course_id
  T->>S3: upload {course}/{email}/{timestamp}.csv
  T->>DB: UPDATE chatlogs_notifications SET completion=true
  T->>AS: mutation sendNotification(message, request_id)
  AS->>NF: resolve mutation (echo args)
  AS-->>I: onNotify event
  I->>GW: DELETE /instructor/remove_completed_notification
  I->>GW: GET /instructor/fetch_chatlogs → presigned GET URLs
```

## 7. Student Enrolment
Source: `studentFunction.js:785-880`.

```mermaid
flowchart TD
  A[POST /student/enroll_student?student_email&course_access_code] --> C[Find user_id by email]
  C -->|none| X1[404 Student not found]
  C --> B[Find course by access code AND course_student_access = TRUE]
  B -->|none| X2[404 Invalid code / not available]
  B --> D[INSERT Enrolments enrolment_type='student' ON CONFLICT DO NOTHING]
  D -->|new enrolment| E[For each module in course: INSERT Student_Modules score=0]
  D -->|already enrolled| F
  E --> F[201 Created]
```

## 8. State Machines

**Student module progress** (`Student_Modules.module_score`)
```
 [0: incomplete] --llm_verdict=true--> [100: complete]
 [100: complete] --llm_verdict=false--> [100: complete]   (no downgrade, studentFunction.js:1004-1013)
 [0: incomplete] --llm_verdict=false--> [0: incomplete]
```

**Chat-log export request** (`chatlogs_notifications`)
```
 (none) --sqsFunction--> [completion=false] --SQSTrigger--> [completion=true] --remove_completed_notification--> (deleted)
```
UI rule: export button enabled only when no row exists (`check_notifications_status`).

**Chat session**
```
 created (POST create_session, name "New Chat") → first exchange → auto-named (≤30 chars)
   → messages appended … → optional delete_last_message (pops 2) → delete_session
```

## 9. Data Flow Diagram

```
 Instructor docs ──PUT──► S3 data-ingestion ──event──► Ingestion ──► page text (S3 embedding, transient)
                                                         │
                                                         └─embeddings──► PGVector (RDS) ◄──retrieve── TextGen
 Student question ──► studentFunction ──► RDS Messages                         │
                 └──► TextGen ──► Bedrock ──► answer ──► DynamoDB history ◄────┘
                                                    └──► SPA ──► studentFunction ──► RDS Messages
 RDS (Messages+joins) ──► SQSTrigger ──► CSV ──► S3 chatlogs ──presigned──► Instructor
 RDS (Student_Modules, Engagement_Log) ──► instructorFunction /analytics ──► SPA charts
```

## 10. Error Handling Patterns

| Location | Pattern | Observed behaviour |
|----------|---------|--------------------|
| Router Lambdas | Outer `try/catch` sets 400 with `error.message`; inner per-route `try/catch` sets 500 | Unknown routes return 400 `"Unsupported route"` |
| Authorizers | Any failure → `throw new Error("Unauthorized")` | API GW returns 401 with CORS headers |
| Python Lambdas | Return `statusCode` 400/500 JSON; rollback on DB error | Several return messages containing exception text (`deleteModule.py`, `deleteLastMessage.py`) |
| Data ingestion | Returns early on first record (processes only one S3 record per invocation) | Additional records in a batch are skipped |
| SQSTrigger | Per-record `try/except … continue`; handler always returns 200 | Failed exports are silently dropped (no DLQ, no retry) |
| TextGen | Unbounded `while not response` | Possible timeout loop |
| Cognito triggers | `addStudentOnSignUp` returns a 500-shaped object on error (invalid for Cognito) | Confirmation may fail opaquely |
