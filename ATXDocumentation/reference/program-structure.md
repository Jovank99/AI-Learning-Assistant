# Program Structure

[← README](../README.md) · [modules](modules.md) · [interfaces](interfaces.md) · [data-models](data-models.md) · [api-reference](api-reference.md) · [structural diagrams](../diagrams/structural.md)

## Table of Contents
- [Top-Level Hierarchy](#top-level-hierarchy)
- [CDK Stacks](#cdk-stacks)
- [Node.js Lambda Sources](#nodejs-lambda-sources)
- [Python Lambda Sources](#python-lambda-sources)
- [Container Lambda Sources](#container-lambda-sources)
- [Frontend Sources](#frontend-sources)
- [Declarative / Config Files](#declarative--config-files)

## Top-Level Hierarchy

```
AI-Learning-Assistant
├── cdk (IaC + backend)
│   ├── bin/cdk.ts
│   ├── lib/{vpc,database,cicd,api-gateway,dbFlow,amplify}-stack.ts
│   ├── lambda/{lib, adminFunction, *AuthorizerFunction, db_setup, ecrImageWaiter,
│   │           generatePreSignedURL, getFilesFunction, getChatLogsFunction, deleteFile,
│   │           deleteModule, deleteLastMessage, eventNotification, getPresignedURL*, initializer*}
│   ├── text_generation/src/{main.py, helpers/{chat,helper,vectorstore}.py}
│   ├── data_ingestion/src/{main.py, helpers/{helper,vectorstore}.py, processing/documents.py}
│   ├── sqsTrigger/src/main.py
│   ├── layers/{*.zip, download_text_gen_dependencies.py*, find_whl_and_zip.py}
│   ├── graphql/schema.graphql
│   ├── OpenAPI_Swagger_Definition.yaml
│   └── test/cdk.test.ts
└── frontend
    └── src/{main.jsx, App.jsx, Theme.jsx, components/, context/, functions/, pages/{admin,instructor,student}}
(* = unused / dead)
```

## CDK Stacks

| Class | File | Constructor | Public members | Resources created |
|-------|------|-------------|----------------|-------------------|
| `VpcStack extends Stack` | `cdk/lib/vpc-stack.ts:7` | `(scope, id, props?)` | `vpc`, `vpcCidrString`, `privateSubnetsCidrStrings` | VPC (3 subnet tiers, 1 NAT, flow log), interface endpoints; or imports existing VPC + creates public subnet/IGW/NAT/routes |
| `DatabaseStack extends Stack` | `cdk/lib/database-stack.ts:14` | `(scope, id, vpcStack, props?)` | `dbInstance`, `secretPathAdminName`, `secretPathUser`, `secretPathTableCreator`, `rdsProxyEndpoint`, `rdsProxyEndpointTableCreator`, `rdsProxyEndpointAdmin` | 2 Secrets, parameter group, RDS instance, 3 proxies, proxy role, SG rules |
| `CICDStack extends Stack` | `cdk/lib/cicd-stack.ts:25` | `(scope, id, props: CICDStackProps)` | `ecrRepositories`, `buildProjects` | CodeBuild role, pipeline, CodeStar connection, per-image ECR repo + CodeBuild project |
| `ApiGatewayStack extends Stack` | `cdk/lib/api-gateway-stack.ts:34` | `(scope, id, db, vpcStack, ecrRepos, buildProjects, props?)` | `appClient`, `userPool`, `identityPool`, `stageARN_APIGW`, `apiGW_basedURL`, `secret`, getters `getEndpointUrl/getUserPoolId/getUserPoolClientId/getIdentityPoolId/getEventApiUrl`, `addLayer`, `getLayers` | 3 S3 buckets, 3 layers, SQS FIFO, Cognito pool/client/identity pool/groups/roles, Secret, SpecRestApi, ~22 Lambdas, 3 SSM params, ECR waiter + 3 custom resources, AppSync API + resolver, WAF + association |
| `DBFlowStack extends Stack` | `cdk/lib/dbFlow-stack.ts:9` | `(scope, id, vpcStack, db, props?)` | — | Lambda role, `node-pg-migrate` layer, `TriggerFunction` |
| `AmplifyStack extends Stack` | `cdk/lib/amplify-stack.ts:11` | `(scope, id, apiStack, props?)` | — | Amplify `App` with env vars + SPA rewrite rule |

Interfaces in `cicd-stack.ts`: `LambdaConfig { name; functionName; sourceDir }`, `CICDStackProps extends StackProps { githubRepo; githubBranch?; environmentName?; lambdaFunctions: LambdaConfig[]; pathFilters? }`.

## Node.js Lambda Sources

| File | Exports / functions | Notes |
|------|---------------------|-------|
| `lambda/lib/lib.js` | `initializeConnection(SM_DB_CREDENTIALS, RDS_PROXY_ENDPOINT)` → sets `global.sqlConnection` | postgres.js, `ssl:false` |
| `lambda/lib/studentFunction.js` | `handler(event)` — 16 route cases | See [api-reference](api-reference.md#student-endpoints) |
| `lambda/lib/instructorFunction.js` | `handler(event)`; inner `formatNames`, `generateAccessCode` | 24 route cases |
| `lambda/lib/sqsFunction.js` | `handler(event)` | SQS producer |
| `lambda/lib/preSignup.js` | `handler(event)` | Cognito trigger |
| `lambda/lib/addStudentOnSignUp.js` | `handler(event)` | Cognito trigger |
| `lambda/lib/adjustUserRoles.js` | `handler(event)` | Cognito trigger |
| `lambda/lib/appsync.js` | `handler(event)` → `{isAuthorized:true}` | AppSync authorizer |
| `lambda/adminFunction/libadmin.js` | `initializeConnection(...)` → `global.sqlConnectionTableCreator` | — |
| `lambda/adminFunction/adminFunction.js` | `handler(event)` — 12 route cases | — |
| `lambda/{student,instructor,admin}AuthorizerFunction/*.js` | `initializeConnection()`, `handler(event)` | JWT verify |
| `lambda/db_setup/index.js` | `getSecret`, `putSecret`, `runMigrations`, `ensureBaselineOrMigrate`, `createAppUsers`, `handler` | Migration + role bootstrap |
| `lambda/db_setup/migrations/000_initial_schema.js` | `up(pgm)`, `down(pgm)` | Schema baseline |
| `lambda/ecrImageWaiter/index.js` | `handler(event, context)`, `sleep(ms)`, `sendResponse(...)` | CFN custom resource |

## Python Lambda Sources

| File | Functions (line) |
|------|------------------|
| `lambda/generatePreSignedURL/generatePreSignedURL.py` | `s3_key_exists(bucket,key)` :18 (unused), `lambda_handler` :26 |
| `lambda/getFilesFunction/getFilesFunction.py` | `get_secret` :31, `connect_to_db` :45, `list_files_in_s3_prefix` :68, `generate_presigned_url` :95, `get_file_metadata_from_db` :107, `lambda_handler` :139 |
| `lambda/getChatLogsFunction/getChatLogsFunction.py` | `list_files_in_s3_prefix` :20, `generate_presigned_url` :50, `lambda_handler` :63 |
| `lambda/deleteFile/deleteFile.py` | `get_secret` :21, `connect_to_db` :28, `delete_file_from_db` :51, `lambda_handler` :81 |
| `lambda/deleteModule/deleteModule.py` | `lambda_handler` :12 |
| `lambda/deleteLastMessage/deleteLastMessage.py` | `get_secret` :23, `get_parameter` :37, `connect_to_db` :51, `delete_last_two_db_messages` :74, `lambda_handler` :116 |
| `lambda/eventNotification/eventNotification.py` | `lambda_handler` :5 |
| `lambda/getPresignedURL/getPresignedURL.py` *(dead)* | `lambda_handler` :8 |
| `lambda/initializer/initializer.py` *(dead)* | `getDbSecret` :14, `createConnection` :21, `handler` :37 |
| `layers/find_whl_and_zip.py`, `layers/download_text_gen_dependencies.py` | Build helpers (scripts) |

## Container Lambda Sources

### `text_generation/src`
| Symbol | Line | Signature |
|--------|------|-----------|
| `main.get_secret` | 39 | `(secret_name, expect_json=True) -> dict` (cached) |
| `main.get_parameter` | 53 | `(param_name, cached_var) -> str` |
| `main.initialize_constants` | 66 | `() -> None` (sets globals; creates DynamoDB table) |
| `main.connect_to_db` | 81 | `() -> psycopg2.connection` (cached) |
| `main.get_module_name` | 104 | `(module_id) -> str | None` |
| `main.get_system_prompt` | 139 | `(course_id) -> str | None` |
| `main.handler` | 175 | `(event, context) -> APIGatewayProxyResult` |
| `chat.LLM_evaluation` | 11 | `pydantic.BaseModel{response:str, verdict:str}` (unused) |
| `chat.create_dynamodb_history_table` | 16 | `(table_name: str) -> bool` (returns None) |
| `chat.get_bedrock_llm` | 62 | `(bedrock_llm_id: str, temperature: float = 0) -> ChatBedrock` |
| `chat.get_other_module_names` | 82 | `(course_id, current_module_id, connection) -> list[str]` |
| `chat.get_student_query` | 123 | `(raw_query: str) -> str` |
| `chat.get_initial_student_query` | 140 | `(topic: str) -> str` |
| `chat.get_response` | 157 | `(query, topic, llm, history_aware_retriever, table_name, session_id, course_system_prompt, course_id, module_id, connection) -> dict` |
| `chat.generate_response` | 233 | `(conversational_rag_chain, query, session_id) -> str` |
| `chat.get_llm_output` | 254 | `(response, course_id, module_id, connection) -> dict{llm_output, llm_verdict}` |
| `chat.split_into_sentences` | 312 | `(paragraph: str) -> list[str]` |
| `chat.update_session_name` | 331 | `(table_name, session_id, bedrock_llm_id) -> str | None` |
| `helper.get_vectorstore` | 12 | `(collection_name, embeddings, dbname, user, password, host, port) -> (PGVector, str) | None` |
| `vectorstore.get_vectorstore_retriever` | 9 | `(llm, vectorstore_config_dict, embeddings) -> Runnable` |

### `data_ingestion/src`
| Symbol | Line | Signature |
|--------|------|-----------|
| `main.get_secret` / `get_parameter` / `get_embeddings` / `connect_to_db` | 34 / 45 / 59 / 69 | cached accessors |
| `main.parse_s3_file_path` | 92 | `(file_key) -> (course_id, module_id, file_category, file_name, file_type)` |
| `main.insert_file_into_db` | 103 | `(module_id, file_name, file_type, file_path, bucket_name) -> None` |
| `main.update_vectorstore_from_s3` | 175 | `(bucket, course_id, module_id) -> None` |
| `main.handler` | 202 | `(event, context)` — S3 event |
| `helper.get_vectorstore` | 17 | as above |
| `helper.store_module_data` | 61 | `(bucket, course, module, vectorstore_config_dict, embeddings) -> None` |
| `vectorstore.update_vectorstore` | 5 | thin wrapper over `store_module_data` |
| `documents.extract_text_with_textract` | 26 | `(page_image_bytes: bytes) -> str` |
| `documents.extract_txt` | 55 | `(bucket, file_key) -> str` (unused) |
| `documents.clean_text` | 81 | `(text) -> str` (drops <20 chars / <3 words) |
| `documents.store_doc_texts` | 91 | `(bucket, course, module, filename, output_bucket) -> list[str]` |
| `documents.add_document` | 149 | `(bucket, course, module, filename, vectorstore, embeddings, output_bucket=EMBEDDING_BUCKET_NAME) -> list[Document]` |
| `documents.store_doc_chunks` | 191 | `(bucket, filenames, vectorstore, embeddings) -> list[Document]` |
| `documents.process_documents` | 240 | `(bucket, course, module, vectorstore, embeddings, record_manager) -> None` |

### `sqsTrigger/src/main.py`
`get_secret` :31, `connect_to_db` :42, `query_chat_logs(course_id)` :67, `write_to_csv(data, course_id, instructor_email)` :125, `upload_to_s3(file_path, course_id, instructor_email, file_name)` :155, `update_completion_status(course_id, instructor_email, request_id)` :171, `invoke_event_notification(request_id, message)` :201, `handler(event, context)` :242.

## Frontend Sources
Component-level detail is in [specialized/ui-components.md](../specialized/ui-components.md). Structural summary:

| Folder | Files | Exports |
|--------|-------|---------|
| `src/` | `main.jsx`, `App.jsx`, `Theme.jsx`, `App.css`, `index.css` | `App` (default), `UserContext`, MUI `theme` |
| `src/components/` | 7 | `AIMessage`, `AdminHeader`, `FileManagement`, `InstructorHeader`, `Session`, `StudentHeader`, `StudentMessage` |
| `src/context/` | 1 | `NotificationProvider`, `useNotification` |
| `src/functions/` | 4 (all unused) | `getSignedRequest`, `retrieveUser`, `retrieveJwtToken`, `getIdentityCredentials`, `useAuthentication`, `sigV4Client` |
| `src/pages/` | `Login.jsx`, `Container.jsx` | `Login`, `PageContainer` |
| `src/pages/admin/` | 7 | `AdminHomepage`, `AdminSidebar`, `AdminInstructors`, `AdminCourses`, `AdminCreateCourse`, `CourseDetails`, `InstructorDetails` |
| `src/pages/instructor/` | 14 | `InstructorHomepage` (+ inner `CourseDetails`, `openWebSocket`, `constructWebSocketUrl`, `removeCompletedNotification`), `InstructorSidebar`, `CourseDetails`, `InstructorAnalytics`, `InstructorConcepts`, `InstructorEditConcept`, `InstructorNewConcept`, `InstructorModules`, `InstructorNewModule`, `InstructorEditCourse`, `PromptSettings`, `ViewStudents`, `StudentDetails`, `ChatLogs` |
| `src/pages/student/` | 3 | `StudentHomepage`, `CourseView`, `StudentChat` |

`titleCase` / `courseTitleCase` helpers are re-declared in 20 places across pages.

## Declarative / Config Files

| File | Role |
|------|------|
| `cdk/OpenAPI_Swagger_Definition.yaml` | REST contract, authorizers, CORS mocks, gateway responses |
| `cdk/graphql/schema.graphql` | AppSync schema |
| `cdk/cdk.json` | CDK app command + feature flags |
| `cdk/tsconfig.json`, `cdk/jest.config.js` | TypeScript / Jest |
| `cdk/*/Dockerfile` ×3 | Container images |
| `cdk/*/requirements.{in,txt}` | Python deps |
| `frontend/vite.config.js`, `tailwind.config.js`, `postcss.config.js`, `.eslintrc.cjs`, `components.json`, `index.html` | Frontend toolchain |
