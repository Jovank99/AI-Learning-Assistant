# Dependencies

[← README](../README.md) · [system-overview](system-overview.md) · [components](components.md) · [dependency-analysis](../analysis/dependency-analysis.md) · [outdated-components](../technical-debt/outdated-components.md)

## Table of Contents
- [Internal Component Dependencies](#internal-component-dependencies)
- [Declarative Definitions → Code Implementations](#declarative-definitions--code-implementations)
- [External AWS Services](#external-aws-services)
- [External Libraries (Production)](#external-libraries-production)
- [Build & Developer Dependencies](#build--developer-dependencies)
- [Lambda Layers](#lambda-layers)

## Internal Component Dependencies

| Consumer | Depends on | Mechanism |
|----------|-----------|-----------|
| `bin/cdk.ts` | All 6 stack classes | Constructor injection |
| `DatabaseStack` | `VpcStack.vpc`, `.vpcCidrString`, `.privateSubnetsCidrStrings` | Constructor arg |
| `DBFlowStack` | `VpcStack`, `DatabaseStack` (secret names, VPC) | Constructor arg |
| `ApiGatewayStack` | `DatabaseStack` (secrets, proxy endpoints), `VpcStack.vpc`, `CICDStack.ecrRepositories`, `.buildProjects` | Constructor arg + `addDependency(cicdStack)` |
| `AmplifyStack` | `ApiGatewayStack` getters (`getUserPoolId`, `getUserPoolClientId`, `getEndpointUrl`, `getIdentityPoolId`, `getEventApiUrl`) | Cross-stack references |
| `studentFunction`, `instructorFunction`, `sqsFunction`, `addStudentOnSignUp`, `adjustUserRoles` | `lambda/lib/lib.js#initializeConnection` | `require("./lib.js")`; shared asset dir `lambda/lib` |
| `adminFunction` | `lambda/adminFunction/libadmin.js#initializeConnection` | `require("./libadmin.js")` |
| `text_generation/main.py` | `helpers/vectorstore.py` → `helpers/helper.py`; `helpers/chat.py` | Python imports |
| `data_ingestion/main.py` | `helpers/vectorstore.py` → `helpers/helper.py` → `processing/documents.py` | Python imports |
| Frontend pages | `App.jsx#UserContext`, `context/NotificationContext`, `components/*`, `Theme.jsx` | ES imports |
| `InstructorHomepage.jsx` | AppSync realtime endpoint (`VITE_GRAPHQL_WS_URL`) | WebSocket |
| All frontend pages | REST API (`VITE_API_ENDPOINT`) | `fetch` |

**Data coupling:** `studentFunction` writes `Messages` rows while `TextGenLambdaDockerFunc` writes DynamoDB history; `DeleteLastMessage` must update both. `instructorFunction` deletes modules in RDS while `DeleteModuleFunc` deletes S3 objects — the frontend orchestrates both calls (`InstructorEditCourse.jsx`).

## Declarative Definitions → Code Implementations

| Declarative definition | File | Implementation |
|------------------------|------|----------------|
| 59 REST operations + `OPTIONS` mocks | `cdk/OpenAPI_Swagger_Definition.yaml` | Lambda logical IDs overridden in `api-gateway-stack.ts` (`studentFunction`, `instructorFunction`, `adminFunction`, `TextGenLambdaDockerFunc`, `DeleteLastMessage`, `GeneratePreSignedURLFunc`, `GetFilesFunction`, `GetChatLogsFunction`, `DeleteFileFunc`, `DeleteModuleFunc`, `sqsFunction`, `NotificationFunction`) — full table in [api-reference](../reference/api-reference.md) |
| Security schemes `studentAuthorizer`, `instructorAuthorizer`, `adminAuthorizer` | OpenAPI `components.securitySchemes` (lines 4248-4277) | `studentLambdaAuthorizer`, `instructorLambdaAuthorizer`, `adminLambdaAuthorizer` |
| Gateway response `UNAUTHORIZED` with CORS headers | OpenAPI lines 22-30 | API Gateway |
| GraphQL `Mutation.sendNotification`, `Subscription.onNotify`, `Query.getNotifications` | `cdk/graphql/schema.graphql` | `NotificationFunction` (resolver for mutation only); `getNotifications` has **no resolver** |
| Amplify build spec | inline YAML in `amplify-stack.ts:20-39` | `frontend/package.json` scripts |
| CodeBuild build spec | inline object in `cicd-stack.ts:164-249` | Dockerfiles under `cdk/{text_generation,sqsTrigger,data_ingestion}` |
| DB schema | `cdk/lambda/db_setup/migrations/000_initial_schema.js` (node-pg-migrate) | Consumed by all SQL in Lambdas |
| Container images | 3 `Dockerfile`s | `main.handler` in each `src/` |

## External AWS Services

| Service | Used by | Criticality |
|---------|---------|-------------|
| Cognito User Pool / Identity Pool | Frontend, authorizers, router Lambdas (`AdminGetUser`), triggers | Critical |
| API Gateway REST + WAFv2 | Frontend | Critical |
| Lambda | All backend logic | Critical |
| RDS PostgreSQL + RDS Proxy | Router Lambdas, Python Lambdas, ingestion, text generation | Critical |
| Bedrock Runtime | Text generation, ingestion (embeddings + SemanticChunker) | Critical |
| S3 | Upload, ingestion, chat logs | High |
| DynamoDB | Chat history | High |
| Secrets Manager | All DB-connected Lambdas, authorizers, db_setup | High |
| SSM Parameter Store | Python Lambdas, preSignup, CICDStack lookup | Medium |
| SQS FIFO | Chat-log export | Medium |
| AppSync | Notifications | Medium |
| Textract | Ingestion OCR fallback (no IAM grant — currently failing silently) | Low |
| ECR / CodeBuild / CodePipeline / CodeStar Connections | Delivery | Medium (deploy-time) |
| Amplify Hosting | Frontend | High |

## External Libraries (Production)

### Node.js Lambdas (provided by runtime or layers)
| Library | Version | Source | Used by |
|---------|---------|--------|---------|
| `@aws-sdk/client-secrets-manager`, `-cognito-identity-provider`, `-sqs`, `-ssm`, `-ecr`, `-codebuild` | Runtime-bundled (Node 22/24) | Lambda runtime | All Node Lambdas |
| `postgres` | 3.4.x (layer zip; root/cdk lock 3.4.7) | `layers/postgres.zip` | Router Lambdas, triggers, sqsFunction |
| `aws-jwt-verify` | unknown (layer zip) | `layers/aws-jwt-verify.zip` | Authorizers |
| `pg`, `node-pg-migrate` | unknown (layer zip) | `layers/node-pg-migrate.zip` | `db_setup` |

### Python (container images — pinned in `requirements.txt`)
| Library | text_generation | sqsTrigger | data_ingestion |
|---------|-----------------|------------|----------------|
| boto3 / botocore | 1.42.45 | 1.42.45 | unpinned |
| langchain / -core / -classic / -aws / -community / -postgres | 1.2.9 / 1.2.9 / 1.0.1 / 1.2.2 / 0.4.1 / 0.0.16 | — | unpinned (+ `langchain-experimental`) |
| psycopg2-binary / psycopg | 2.9.11 / 3.3.2 | 2.9.11 / 3.3.2 | unpinned |
| PyMuPDF | 1.26.7 | — | unpinned |
| httpx | 0.28.1 (transitive) | 0.28.1 | — |
| numpy | 2.4.2 | 1.26.4 (unused) | `>=2.2,<3` |
| Pillow | — | 12.1.0 (unused) | unpinned |
| PyPDF2 | — | 3.0.1 (unused) | — |
| SQLAlchemy | 2.0.46 | 2.0.46 (unused) | unpinned |

### Python zip Lambdas
| Library | Source |
|---------|--------|
| `aws_lambda_powertools` | Public layer `AWSLambdaPowertoolsPythonV2:78` |
| `psycopg2` | `layers/psycopg2.zip` |
| `boto3` | Lambda runtime |

### Frontend (resolved from `frontend/package-lock.json`)
See [dependency-analysis](../analysis/dependency-analysis.md#frontend) for the full table with usage counts. Key runtime libraries: `react`/`react-dom` 18.3.1, `aws-amplify` 6.6.0, `@aws-amplify/ui-react` 6.3.0, `@mui/material` 5.16.7, `@mui/icons-material` 5.16.13, `react-router-dom` 6.26.2, `react-markdown` 10.1.0, `react-syntax-highlighter` 15.5.0, `recharts` 2.12.7, `material-react-table` 2.13.3, `react-toastify` 10.0.5, `aws-jwt-verify` 4.0.1, `ldrs` 1.0.2, `uuid` (undeclared).

## Build & Developer Dependencies

| Package | Version | Project |
|---------|---------|---------|
| `aws-cdk` (CLI) | 2.1102.0 | cdk |
| `typescript` | 5.4.5 | cdk |
| `ts-node` | 10.9.2 | cdk |
| `jest` / `ts-jest` / `@types/jest` | 29.7.0 / 29.4.0 / 29.5.14 | cdk |
| `@types/node` | 20.12.7 (cdk), 22.5.4 (frontend) | both |
| `vite` / `@vitejs/plugin-react` | 5.4.8 / 4.3.1 | frontend |
| `eslint` + plugins | 8.57.0 (+ react 7.35.2, hooks 4.6.2, refresh 0.4.11) | frontend |
| `tailwindcss` / `postcss` / `autoprefixer` | 3.4.10 / 8.4.45 / 10.4.20 | frontend |
| CodeBuild image | `aws/codebuild/standard:7.0` | CI |
| Docker base | `public.ecr.aws/lambda/python:3.12` (AL2023) | 3 images |

## Lambda Layers

| Layer | Asset | Compatible runtimes | Consumers |
|-------|-------|--------------------|-----------|
| `aws-jwt-verify` | `cdk/layers/aws-jwt-verify.zip` | NODEJS_24_X | 3 authorizers |
| `postgres` | `cdk/layers/postgres.zip` | NODEJS_24_X | Router Lambdas, triggers, sqsFunction |
| `psycopgLambdaLayer` | `cdk/layers/psycopg2.zip` | PYTHON_3_12 | GetFiles, DeleteFile, DeleteLastMessage, GetChatLogs |
| `nodePgMigrateLayer` | `cdk/layers/node-pg-migrate.zip` | NODEJS_22_X | `db_setup` |
| Powertools v2 (public) | ARN `...:017000801446:layer:AWSLambdaPowertoolsPythonV2:78` | Python | GeneratePreSignedURL, GetFiles, DeleteFile, DeleteModule, DeleteLastMessage, GetChatLogs |
