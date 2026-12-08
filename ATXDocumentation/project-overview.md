# Project Overview — AI Learning Assistant (AILA)

[← Back to README](README.md) · Related: [system-overview](architecture/system-overview.md) · [technical-debt-report](technical-debt-report.md)

## Table of Contents
- [Purpose](#purpose)
- [User Roles](#user-roles)
- [Core Capabilities](#core-capabilities)
- [Technology Stack](#technology-stack)
- [Repository Layout](#repository-layout)
- [Build & Deployment Tooling](#build--deployment-tooling)
- [Key Configuration Inputs](#key-configuration-inputs)

## Purpose
AILA lets instructors create courses composed of **concepts** and **modules**, upload reference documents per module, and configure a course-level system prompt. Students enrol with an access code, open a module, and converse with a Bedrock-hosted LLM that is grounded in the module's documents via retrieval-augmented generation (RAG). The LLM keeps quizzing the student until it emits `COMPETENCY ACHIEVED`, at which point the module is marked complete (score 100). Instructors get analytics and can export full chat logs as CSV.

## User Roles

| Role (Cognito group) | Capabilities | Authorizer |
|----------------------|--------------|------------|
| `student` (default on sign-up) | Enrol, browse courses/modules, chat sessions | `studentLambdaAuthorizer` (accepts `student`, `instructor`, `admin`) |
| `instructor` | Manage concepts/modules/files/prompt, analytics, view students, export chat logs; can "view as student" | `instructorLambdaAuthorizer` (accepts `instructor`, `admin`) |
| `admin` | Create/delete courses, elevate/lower instructors, enrol instructors | `adminLambdaAuthorizer` (accepts `admin`) |
| `techadmin` | IAM role with full `execute-api` access; treated as admin in UI | n/a (IAM only) |

Role source of truth is split between Cognito groups and the `Users.roles` array; `adjustUserRoles` reconciles them on every login (see [behavioral diagrams](diagrams/behavioral.md#4-login-role-synchronisation)).

## Core Capabilities
1. **Course authoring** — CRUD for courses (admin), concepts and modules (instructor); module ordering; access codes.
2. **Document ingestion** — Presigned S3 PUT upload → S3 event → container Lambda extracts text (PyMuPDF, Textract fallback), semantic chunking, Titan embeddings, PGVector index with LangChain `SQLRecordManager`.
3. **Tutoring chat** — LangChain history-aware retriever + stuff-documents chain over Llama 3 70B; DynamoDB chat history; competency detection; automatic session naming.
4. **Analytics** — per-module message counts, access counts, average and perfect-score percentages.
5. **Chat-log export** — REST → FIFO SQS → container Lambda writes CSV to S3 → AppSync subscription notifies instructor.

## Technology Stack

| Layer | Technology | Version (resolved) |
|-------|-----------|--------------------|
| IaC | AWS CDK (`aws-cdk-lib`) / CLI | 2.236.0 / 2.1102.0 |
| IaC language | TypeScript | 5.4.5 |
| API | Amazon API Gateway REST (OpenAPI 3.0 `SpecRestApi`), AWS WAFv2 | — |
| Realtime | AWS AppSync GraphQL (Lambda auth) | — |
| Auth | Amazon Cognito User Pool + Identity Pool | — |
| Compute (Node) | AWS Lambda `nodejs24.x` (most), `nodejs22.x` (2) | — |
| Compute (Python) | Lambda `python3.12` zip + container images `public.ecr.aws/lambda/python:3.12` | — |
| Node DB driver | `postgres` (porsager) via layer; `pg` + `node-pg-migrate` via layer | 3.4.x / unknown |
| Python libs | LangChain 1.2.9, langchain-aws 1.2.2, langchain-postgres 0.0.16, psycopg2 2.9.11, psycopg 3.3.2, PyMuPDF 1.26.7, boto3 1.42.45 | see [dependency-analysis](analysis/dependency-analysis.md) |
| Database | Amazon RDS PostgreSQL 16, `db.t3.micro`, Multi-AZ, 3 RDS Proxies | — |
| Vector store | pgvector via `langchain-postgres` `PGVector` (collection per module) | pgvector 0.3.6 (Python client) |
| Chat memory | DynamoDB (`DynamoDBChatMessageHistory`) | — |
| AI | Bedrock `meta.llama3-70b-instruct-v1:0`, `amazon.titan-embed-text-v2:0`; Textract | — |
| Frontend | React 18.3.1, Vite 5.4.8, MUI 5.16.7, Tailwind 3.4.10, React Router 6.26.2, aws-amplify 6.6.0 | — |
| Hosting | AWS Amplify Hosting (manual GitHub connection) | `@aws-cdk/aws-amplify-alpha` 2.146.0-alpha.0 |
| CI/CD | CodePipeline + CodeStar Connections + CodeBuild (`STANDARD_7_0`) → ECR (scan on push) | — |

## Repository Layout

```
AI-Learning-Assistant/
├── cdk/                         # Backend + IaC
│   ├── bin/cdk.ts               # CDK app entry; instantiates 6 stacks
│   ├── lib/                     # Stack definitions (vpc, database, cicd, api-gateway, dbFlow, amplify)
│   ├── OpenAPI_Swagger_Definition.yaml  # REST API contract (59 operations + CORS mocks)
│   ├── graphql/schema.graphql   # AppSync notification schema
│   ├── lambda/                  # Zip-packaged Lambda sources (Node + Python)
│   ├── layers/                  # Prebuilt layer zips + helper scripts
│   ├── data_ingestion/          # Container Lambda: document → embeddings
│   ├── text_generation/         # Container Lambda: RAG chat
│   ├── sqsTrigger/              # Container Lambda: chat-log CSV export
│   └── test/cdk.test.ts         # Empty placeholder test
├── frontend/                    # React SPA (Vite)
│   └── src/{pages,components,functions,context}
├── docs/                        # Pre-existing human-written guides + images
├── package.json                 # Root: stray `postgres` dependency only
└── LICENSE                      # MIT-style license
```

## Build & Deployment Tooling

| Tool | Where | Scripts / Notes |
|------|-------|-----------------|
| npm (lockfile v3) | `cdk/`, `frontend/`, root | `cdk`: `build` (tsc), `watch`, `test` (jest), `cdk`; `frontend`: `dev`, `build`, `lint`, `preview` |
| CDK CLI | `cdk/cdk.json` | `npx ts-node --prefer-ts-exts bin/cdk.ts`; context `StackPrefix`, `githubRepo` |
| Docker | 3 Dockerfiles | Base `public.ecr.aws/lambda/python:3.12`; `dnf` installs gcc/libpq |
| pip-tools | `requirements.in` → `requirements.txt` | Used for `text_generation`, `sqsTrigger`; **not** for `data_ingestion` |
| CodeBuild | `cicd-stack.ts` | Builds/pushes images, blocks on CRITICAL ECR scan findings, updates Lambda code |
| Amplify build | `amplify-stack.ts` | `cd frontend && npm ci && npm run build` |
| ESLint 8 | `frontend/.eslintrc.cjs` | React, hooks, refresh plugins |

## Key Configuration Inputs

| Input | Source | Used by |
|-------|--------|---------|
| `AILASecrets` (`DB_Username`) | Pre-created Secrets Manager secret | `DatabaseStack` |
| `aila-owner-name` | SSM parameter (lookup at synth) | `CICDStack` (GitHub owner) |
| `/AILA/AllowedEmailDomains` | SSM parameter (pre-created) | `preSignup` Lambda |
| `/{id}/AILA/BedrockLLMId`, `/EmbeddingModelId`, `/TableName` | SSM parameters created by `ApiGatewayStack` | Python Lambdas |
| `VITE_*` | Amplify environment variables | Frontend build |
| `existingVpcId` | Hard-coded constant in `vpc-stack.ts:15` | `VpcStack` (existing-VPC mode) |
