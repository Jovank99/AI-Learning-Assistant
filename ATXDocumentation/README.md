# ATXDocumentation — AI Learning Assistant (AILA)

Comprehensive static-analysis documentation for the `AI-Learning-Assistant` repository. Generated without building, executing, or testing the code.

> **Start here:** [🚨 Technical Debt Report & AWS Transformation Recommendation](technical-debt-report.md)

## Table of Contents
- [Quick Facts](#quick-facts)
- [Documentation Map](#documentation-map)
- [Component Index](#component-index)
- [How to Use This Documentation](#how-to-use-this-documentation)

## Quick Facts

| Item | Value |
|------|-------|
| Purpose | Generative-AI tutoring platform: instructors upload course material, students chat with a Bedrock LLM grounded in that material (RAG) until competency is achieved |
| Languages | TypeScript (CDK IaC), JavaScript (Node.js Lambdas, React SPA), Python (Lambdas & container Lambdas) |
| Source size | ~24,900 physical lines / ~23,000 non-blank (incl. 4,293-line OpenAPI spec) — **not** a large codebase |
| Deployment | 6 CDK stacks: VPC, Database, CI/CD, API Gateway (core), DB Flow, Amplify |
| Data stores | RDS PostgreSQL 16 (+pgvector via `langchain-postgres`), DynamoDB (chat history), 3 S3 buckets |
| AI services | Amazon Bedrock (`meta.llama3-70b-instruct-v1:0`, `amazon.titan-embed-text-v2:0`), Amazon Textract |
| Recommended transformations | `AWS/nodejs-aws-sdk-v2-to-v3`, `AWS/lambda-nodejs-runtime-upgrade`, `AWS/security-issue-fixer`, `AWS/unit-test-generation` |

## Documentation Map

| Section | Files | Description |
|---------|-------|-------------|
| Root | [project-overview.md](project-overview.md) · [technical-debt-report.md](technical-debt-report.md) | Project summary; prioritized debt and AWS recommendation |
| **architecture/** | [system-overview](architecture/system-overview.md) · [components](architecture/components.md) · [dependencies](architecture/dependencies.md) · [patterns](architecture/patterns.md) | Architecture, stack, component responsibilities, patterns/anti-patterns |
| **diagrams/** | [structural](diagrams/structural.md) · [behavioral](diagrams/behavioral.md) · [architecture](diagrams/architecture.md) | Text-based (Mermaid/ASCII) diagrams |
| **technical-debt/** | [summary](technical-debt/summary.md) · [outdated-components](technical-debt/outdated-components.md) · [maintenance-burden](technical-debt/maintenance-burden.md) · [remediation-plan](technical-debt/remediation-plan.md) | Detailed debt findings and plan |
| **reference/** | [program-structure](reference/program-structure.md) · [interfaces](reference/interfaces.md) · [data-models](reference/data-models.md) · [api-reference](reference/api-reference.md) · [modules](reference/modules.md) | Classes, functions, handlers, schemas, endpoints |
| **analysis/** | [code-metrics](analysis/code-metrics.md) · [complexity-analysis](analysis/complexity-analysis.md) · [dependency-analysis](analysis/dependency-analysis.md) · [security-patterns](analysis/security-patterns.md) · [tech-debt](analysis/tech-debt.md) | Metrics, hotspots, dependency/security analysis |
| **migration/** | [component-order](migration/component-order.md) · [test-specifications](migration/test-specifications.md) · [validation-criteria](migration/validation-criteria.md) | Migration sequencing and verification |
| **specialized/** | [database-schema](specialized/database-schema.md) · [api-examples](specialized/api-examples.md) · [ui-components](specialized/ui-components.md) · [messaging-events](specialized/messaging-events.md) · [infrastructure](specialized/infrastructure.md) | Deep dives by concern |

## Component Index

Searchable index of every significant component (alphabetical). Each entry links to its primary reference.

| Component | Kind | Source | Reference |
|-----------|------|--------|-----------|
| `addStudentOnSignUp` | Cognito PostConfirmation Lambda (Node) | `cdk/lambda/lib/addStudentOnSignUp.js` | [api-reference](reference/api-reference.md#cognito-triggers) |
| `adjustUserRoles` | Cognito PostAuthentication Lambda (Node) | `cdk/lambda/lib/adjustUserRoles.js` | [api-reference](reference/api-reference.md#cognito-triggers) |
| `adminAuthorizerFunction` | API GW token authorizer | `cdk/lambda/adminAuthorizerFunction/` | [interfaces](reference/interfaces.md#lambda-authorizer-contract) |
| `adminFunction` | Admin REST router (Node) | `cdk/lambda/adminFunction/adminFunction.js` | [api-reference](reference/api-reference.md#admin-endpoints) |
| `AmplifyStack` | CDK stack | `cdk/lib/amplify-stack.ts` | [program-structure](reference/program-structure.md#cdk-stacks) |
| `ApiGatewayStack` | CDK stack (core) | `cdk/lib/api-gateway-stack.ts` | [program-structure](reference/program-structure.md#cdk-stacks) |
| `AuthHandler` (`appsync.js`) | AppSync Lambda authorizer | `cdk/lambda/lib/appsync.js` | [security-patterns](analysis/security-patterns.md) |
| `CICDStack` | CDK stack | `cdk/lib/cicd-stack.ts` | [infrastructure](specialized/infrastructure.md) |
| `DatabaseStack` | CDK stack | `cdk/lib/database-stack.ts` | [infrastructure](specialized/infrastructure.md) |
| `DataIngestLambdaDockerFunc` | S3-triggered container Lambda (Python) | `cdk/data_ingestion/` | [components](architecture/components.md#data-ingestion) |
| `db_setup` (initializer TriggerFunction) | Migration runner (Node) | `cdk/lambda/db_setup/` | [database-schema](specialized/database-schema.md) |
| `DBFlowStack` | CDK stack | `cdk/lib/dbFlow-stack.ts` | [program-structure](reference/program-structure.md#cdk-stacks) |
| `DeleteFileFunc` | REST Lambda (Python) | `cdk/lambda/deleteFile/` | [api-reference](reference/api-reference.md#instructor-endpoints) |
| `DeleteLastMessage` | REST Lambda (Python) | `cdk/lambda/deleteLastMessage/` | [api-reference](reference/api-reference.md#student-endpoints) |
| `DeleteModuleFunc` | REST Lambda (Python) | `cdk/lambda/deleteModule/` | [api-reference](reference/api-reference.md#instructor-endpoints) |
| `EcrImageWaiterFunc` | CloudFormation custom resource (Node) | `cdk/lambda/ecrImageWaiter/` | [infrastructure](specialized/infrastructure.md) |
| `EventApi` | AppSync GraphQL API | `cdk/graphql/schema.graphql` | [messaging-events](specialized/messaging-events.md) |
| `GeneratePreSignedURLFunc` | REST Lambda (Python) | `cdk/lambda/generatePreSignedURL/` | [api-reference](reference/api-reference.md#instructor-endpoints) |
| `GetChatLogsFunction` | REST Lambda (Python) | `cdk/lambda/getChatLogsFunction/` | [api-reference](reference/api-reference.md#instructor-endpoints) |
| `GetFilesFunction` | REST Lambda (Python) | `cdk/lambda/getFilesFunction/` | [api-reference](reference/api-reference.md#instructor-endpoints) |
| `instructorFunction` | Instructor REST router (Node) | `cdk/lambda/lib/instructorFunction.js` | [api-reference](reference/api-reference.md#instructor-endpoints) |
| `NotificationFunction` | AppSync resolver Lambda (Python) | `cdk/lambda/eventNotification/` | [messaging-events](specialized/messaging-events.md) |
| `preSignup` | Cognito PreSignUp Lambda (Node) | `cdk/lambda/lib/preSignup.js` | [api-reference](reference/api-reference.md#cognito-triggers) |
| `sqsFunction` | REST → SQS producer (Node) | `cdk/lambda/lib/sqsFunction.js` | [messaging-events](specialized/messaging-events.md) |
| `SQSTriggerDockerFunc` | SQS consumer container Lambda (Python) | `cdk/sqsTrigger/` | [messaging-events](specialized/messaging-events.md) |
| `studentFunction` | Student REST router (Node) | `cdk/lambda/lib/studentFunction.js` | [api-reference](reference/api-reference.md#student-endpoints) |
| `TextGenLambdaDockerFunc` | RAG chat container Lambda (Python) | `cdk/text_generation/` | [components](architecture/components.md#text-generation) |
| `VpcStack` | CDK stack | `cdk/lib/vpc-stack.ts` | [infrastructure](specialized/infrastructure.md) |
| Frontend SPA (`App`, pages, components) | React 18 + Vite | `frontend/src/` | [ui-components](specialized/ui-components.md) |

## How to Use This Documentation

- **Planning modernization?** Read [technical-debt-report.md](technical-debt-report.md) → [technical-debt/remediation-plan.md](technical-debt/remediation-plan.md) → [migration/component-order.md](migration/component-order.md).
- **Onboarding?** Read [project-overview.md](project-overview.md) → [architecture/system-overview.md](architecture/system-overview.md) → [diagrams/architecture.md](diagrams/architecture.md).
- **Re-implementing a feature?** Use [reference/api-reference.md](reference/api-reference.md), [reference/data-models.md](reference/data-models.md) and [diagrams/behavioral.md](diagrams/behavioral.md).
- **Security review?** Use [analysis/security-patterns.md](analysis/security-patterns.md) and [diagrams/architecture.md#security-boundaries](diagrams/architecture.md#security-boundaries).

Existing repository docs (pre-dating this analysis) live in `docs/` (`architectureDeepDive.md`, `deploymentGuide.md`, `securityGuide.md`, etc.) and were used as secondary context.
