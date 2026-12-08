# Modules

[← README](../README.md) · [program-structure](program-structure.md) · [dependencies](../architecture/dependencies.md) · [component-order](../migration/component-order.md)

## Table of Contents
- [Deployable Units](#deployable-units)
- [Module Dependency Matrix](#module-dependency-matrix)
- [Packaging Boundaries](#packaging-boundaries)
- [Ownership of Database Tables](#ownership-of-database-tables)

## Deployable Units

| Module | Language | Packaging | Entry point | Depends on |
|--------|----------|-----------|-------------|------------|
| `cdk` (IaC app) | TypeScript | `ts-node` via CDK CLI | `bin/cdk.ts` | `aws-cdk-lib`, `constructs`, `yaml`, alpha modules |
| `lambda/lib` | JavaScript | Zip asset (shared by 7 functions) | per-file `handler` | `postgres` layer, runtime SDK v3 |
| `lambda/adminFunction` | JavaScript | Zip asset | `adminFunction.handler` | `postgres` layer |
| `lambda/{student,instructor,admin}AuthorizerFunction` | JavaScript | Zip asset ×3 | `*.handler` | `aws-jwt-verify` layer |
| `lambda/db_setup` | JavaScript | Zip asset | `index.handler` | `node-pg-migrate` layer (incl. `pg`) |
| `lambda/ecrImageWaiter` | JavaScript | Zip asset | `index.handler` | runtime SDK v3 |
| `lambda/{generatePreSignedURL,getFilesFunction,getChatLogsFunction,deleteFile,deleteModule,deleteLastMessage,eventNotification}` | Python | Zip asset ×7 | `*.lambda_handler` | Powertools v2 layer, psycopg2 layer |
| `text_generation` | Python | Docker image (ECR) | `main.handler` | LangChain stack, psycopg2/psycopg |
| `data_ingestion` | Python | Docker image (ECR) | `main.handler` | LangChain stack, PyMuPDF |
| `sqsTrigger` | Python | Docker image (ECR) | `main.handler` | psycopg2, httpx |
| `frontend` | JavaScript (React) | Vite static bundle → Amplify | `src/main.jsx` | npm deps |

## Module Dependency Matrix

Rows depend on columns (● = runtime dependency, ○ = deploy-time reference).

| | VPC | DB | CICD | API GW | RDS data | DynamoDB | S3 | SQS | AppSync | Bedrock | Cognito |
|---|---|---|---|---|---|---|---|---|---|---|---|
| `DatabaseStack` | ○ | | | | | | | | | | |
| `DBFlowStack` | ○ | ○ | | | ● | | | | | | |
| `ApiGatewayStack` | ○ | ○ | ○ | | | | | | | | |
| `AmplifyStack` | | | | ○ | | | | | | | |
| `lambda/lib` routers | | | | | ● | | | ● (sqsFunction) | | | ● |
| `adminFunction` | | | | | ● | | | | | | |
| Authorizers | | | | | | | | | | | ● |
| Python utility Lambdas | | | | | ● | ● (deleteLastMessage) | ● | | | | |
| `text_generation` | | | | | ● | ● | | | | ● | |
| `data_ingestion` | | | | | ● | | ● | | | ● | |
| `sqsTrigger` | | | | | ● | | ● | | ● | | |
| `frontend` | | | | ● | | | ● | | ● | | ● |

## Packaging Boundaries
- `lambda/lib` is a **single asset** deployed into 7 functions (`studentFunction`, `instructorFunction`, `sqsFunction`, `preSignup`, `addStudentOnSignUp`, `adjustUserRoles`, `AuthHandler`); any change redeploys all of them.
- Container images are rebuilt by CodeBuild only when files under their `sourceDir` change (path filter), and deployed via `update-function-code`, outside CloudFormation. CloudFormation always references `:latest`.
- Layers are prebuilt zips checked into `cdk/layers/`.

## Ownership of Database Tables

| Table | Writers | Readers |
|-------|---------|---------|
| Users | studentFunction (`create_user`), adminFunction (elevate/lower), adjustUserRoles | all routers, triggers, sqsTrigger |
| Courses | adminFunction (create/delete/access), instructorFunction (prompt, access code) | all |
| Course_Concepts, Course_Modules | instructorFunction | studentFunction, text_generation, sqsTrigger |
| Enrolments | studentFunction (enrol), adminFunction (instructor enrolments), instructorFunction (delete student) | all |
| Student_Modules | studentFunction (enrol, score), adminFunction, instructorFunction (create module) | analytics, sqsTrigger |
| Sessions, Messages | studentFunction, deleteLastMessage | instructorFunction, sqsTrigger |
| Module_Files | data_ingestion, deleteFile, instructorFunction (metadata) | getFilesFunction |
| User_Engagement_Log | studentFunction, instructorFunction | instructorFunction (analytics, prompts) |
| chatlogs_notifications | sqsFunction, sqsTrigger, instructorFunction | instructorFunction |
| PGVector tables | data_ingestion | text_generation |
