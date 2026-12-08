# API Examples

[← README](../README.md) · [api-reference](../reference/api-reference.md) · [interfaces](../reference/interfaces.md)

Illustrative request/response pairs reconstructed from handler code. `$API` = `https://{apiId}.execute-api.{region}.amazonaws.com/prod/`; `$TOKEN` = Cognito **ID token**.

## Table of Contents
- [Student](#student)
- [Instructor](#instructor)
- [Admin](#admin)
- [GraphQL](#graphql)
- [Error Shapes](#error-shapes)

## Student

### Create / update user profile
```http
POST $API/student/create_user?user_email=jane%40uni.edu&username=jane%40uni.edu&first_name=Jane&last_name=Doe&preferred_name=Jane
Authorization: $TOKEN
```
```json
{ "user_id": "6c1f…", "user_email": "jane@uni.edu", "username": "jane@uni.edu",
  "first_name": "Jane", "last_name": "Doe", "preferred_name": "Jane",
  "time_account_created": "2026-12-08T17:00:00.000Z", "roles": ["student"],
  "last_sign_in": "2026-12-08T17:00:00.000Z" }
```

### Enrol in a course
```http
POST $API/student/enroll_student?student_email=jane%40uni.edu&course_access_code=AB12-CD34-EF56-GH78
Authorization: $TOKEN
```
`201` → `{ "message": "Student enrolled and modules created successfully." }`
`404` → `{ "error": "Invalid course access code or course not available." }`

### Chat turn
```http
POST $API/student/create_message?session_id=S&email=jane%40uni.edu&course_id=C&module_id=M
Authorization: $TOKEN
Content-Type: application/json

{ "message_content": "Is a mitochondrion an organelle?" }
```
`200` → `[ { "message_id": "…", "session_id": "S", "student_sent": true, "message_content": "Is a mitochondrion an organelle?", "time_sent": "…" } ]`

```http
POST $API/student/text_generation?course_id=C&session_id=S&module_id=M&session_name=New%20Chat
Authorization: $TOKEN
Content-Type: application/json

{ "message_content": "Is a mitochondrion an organelle?" }
```
```json
{ "session_name": "Mitochondria Basics",
  "llm_output": "Yes — mitochondria are membrane-bound organelles… What process produces most ATP?",
  "llm_verdict": false }
```

### Update module score (current behaviour — client-trusted)
```http
POST $API/student/update_module_score?module_id=M&student_email=jane%40uni.edu&course_id=C&llm_verdict=true
Authorization: $TOKEN
```
`200` → `{ "message": "Module score updated successfully." }`

### Delete last exchange
```http
DELETE $API/student/delete_last_message?session_id=S
Authorization: $TOKEN
```
`200` → `"Successfully deleted the last human and AI messages for session_id: S"`

## Instructor

### Presigned upload
```http
GET $API/instructor/generate_presigned_url?course_id=C&module_id=M&file_name=lecture1&file_type=pdf
Authorization: $TOKEN
```
```json
{ "presignedurl": "https://<bucket>.s3.<region>.amazonaws.com/C/M/documents/lecture1.pdf?X-Amz-Algorithm=AWS4-HMAC-SHA256&…" }
```
Then:
```http
PUT <presignedurl>
Content-Type: application/pdf
<binary>
```

### List files
```http
GET $API/instructor/get_all_files?course_id=C&module_id=M
```
```json
{ "document_files": { "lecture1.pdf": { "url": "https://…", "metadata": "Week 1 slides" } } }
```

### Analytics
```http
GET $API/instructor/analytics?course_id=C
```
```json
[ { "module_id": "M", "module_name": "cell structure", "concept_number": 1, "module_number": 1,
    "message_count": "42", "access_count": "17", "average_score": 58.8, "perfect_score_percentage": 58.8 } ]
```
(`message_count`/`access_count` are returned as strings because PostgreSQL `COUNT` is `bigint`.)

### Update system prompt
```http
PUT $API/instructor/prompt?course_id=C&instructor_email=prof%40uni.edu
Content-Type: application/json

{ "prompt": "Use Socratic questioning. Keep answers under 3 sentences." }
```

### Request chat-log export
```http
POST $API/instructor/course_messages
Content-Type: application/json

{ "instructor_email": "prof@uni.edu", "course_id": "C", "request_id": "8f0c…" }
```
`200` → `{ "message": "Job submitted and notification logged successfully" }`

```http
GET $API/instructor/fetch_chatlogs?course_id=C&instructor_email=prof%40uni.edu
```
```json
{ "log_files": { "2026-12-08 17:30:00.csv": "https://…presigned…" } }
```

## Admin

### Create course
```http
POST $API/admin/create_course?course_name=Biology&course_department=BIOL&course_number=101&course_access_code=AB12-CD34-EF56-GH78&course_student_access=true
Content-Type: application/json

{ "system_prompt": "You are a friendly biology tutor." }
```
`200` → created `Courses` row.

### Elevate instructor
```http
POST $API/admin/elevate_instructor?email=prof%40uni.edu
```
`200` → `{ "message": "User role updated to instructor." }` · `201` → `{ "message": "New user created and elevated to instructor." }`

## GraphQL

```graphql
mutation sendNotification($message: String!, $request_id: String!) {
  sendNotification(message: $message, request_id: $request_id) { message request_id }
}
subscription OnNotify($request_id: String!) { onNotify(request_id: $request_id) { message request_id } }
```
Realtime endpoint: `wss://<id>.appsync-realtime-api.<region>.amazonaws.com/graphql?header=<base64>&payload=e30=` with sub-protocol `graphql-ws`.

## Error Shapes

| Source | Status | Body |
|--------|--------|------|
| Authorizer failure | 401 | `{"message":"Unauthorized"}` (gateway response) |
| Email guard | 401 | `{"error":"Unauthorized"}` |
| Missing params (Node) | 400 | string or `{"error": "..."}` (inconsistent) |
| Unsupported route | 400 | `"Unsupported route: \"GET /x\""` |
| Internal (Node) | 500 | `{"error":"Internal server error"}` |
| Python Lambdas | 400/500 | JSON string, e.g. `"Missing required parameter: session_id"` |
