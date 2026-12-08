# Infrastructure & Deployment Configuration

[← README](../README.md) · [system-overview](../architecture/system-overview.md) · [deployment diagram](../diagrams/structural.md#7-deployment-diagram) · [database-schema](database-schema.md)

## Table of Contents
- [CDK App](#cdk-app)
- [VpcStack](#vpcstack)
- [DatabaseStack](#databasestack)
- [CICDStack](#cicdstack)
- [ApiGatewayStack](#apigatewaystack)
- [DBFlowStack](#dbflowstack)
- [AmplifyStack](#amplifystack)
- [ECR Image Waiter](#ecr-image-waiter)
- [Container Images](#container-images)
- [Pre-requisites](#pre-requisites)
- [Infrastructure Debt](#infrastructure-debt)

## CDK App
`cdk/bin/cdk.ts` — env from `CDK_DEFAULT_ACCOUNT/REGION`; context `StackPrefix`, `githubRepo`; global tag `app=AI-Learning-Assistant`. Feature flags in `cdk/cdk.json`.

## VpcStack
`cdk/lib/vpc-stack.ts`

| Mode | Trigger | Resources |
|------|---------|-----------|
| New VPC (default) | `existingVpcId === ""` | VPC `10.0.0.0/16`, 2 AZs, subnets public / private-with-egress / isolated, 1 NAT GW, flow log, interface endpoints Secrets Manager + RDS (isolated subnets) |
| Existing VPC | `existingVpcId` set (code edit) | `Vpc.fromVpcAttributes` with Control Tower `Fn.importValue` subnet/route-table IDs (hard-coded `ca-central-1a/b/d`); optional new public subnet `172.31.94.0/20` + IGW + NAT + routes; endpoints SSM, Secrets Manager, RDS, Glue (private DNS disabled); flow log |

## DatabaseStack
`cdk/lib/database-stack.ts`

| Setting | Value |
|---------|-------|
| Engine | PostgreSQL 16 (`VER_16`), auto minor upgrade, no major upgrade |
| Instance | `t3.micro`, Multi-AZ, isolated subnets, not public |
| Storage | 100 GB → 115 GB autoscale, encrypted |
| Backups | 7 days; `deleteAutomatedBackups: true`; `deletionProtection: true` |
| Monitoring | Enhanced 60 s; CloudWatch logs `INFINITE` |
| Parameters | `rds.force_ssl = 0` |
| Credentials | Master username from `AILASecrets.DB_Username`; secret `{id}-AILA/credentials/rdsDbCredential` |
| App secrets | `{id}-AILA/userCredentials/rdsDbCredential`, `{id}-AILA/userCredentials/TableCreator` (placeholder values replaced by db_setup) |
| Proxies | `{id}-proxy` (app_rw), `{id}+proxy` (app_tc), `{id}-proxy-admin` (master); `requireTLS: false`; target group name override workaround |
| SG | 5432 from VPC CIDR and (existing VPC) private subnet CIDRs |

## CICDStack
`cdk/lib/cicd-stack.ts`
- CodeStar connection (GitHub; requires manual authorization in console); owner from SSM `aila-owner-name`.
- Pipeline `{id}-DockerImagePipeline`: Source (branch `main`, trigger on push) → Build (3 parallel CodeBuild actions).
- Per image: ECR repo `{id-lower}-{module-lower}` (mutable tags, scan on push, RETAIN, resource policy for Lambda pulls with `aws:SourceAccount` condition) and CodeBuild project (`STANDARD_7_0`, privileged).
- Build spec: ECR login → generated `check_and_build.sh` path filter → `docker build` → tag `{module}-{env}-{sha7}` + `latest` → push → wait 30 s → block on CRITICAL scan findings → `aws lambda update-function-code --image-uri …:latest`.

## ApiGatewayStack
`cdk/lib/api-gateway-stack.ts` (core)

| Group | Resources |
|-------|-----------|
| Storage | `embeddingStorageBucket`, `DataIngestionBucket`, `chatlogsBucket` (BPA, SSL, CORS `*`, RETAIN) |
| Layers | `aws-jwt-verify`, `postgres`, `psycopgLambdaLayer`; Powertools v2 public ARN |
| Queue | FIFO `{id}-messages-queue.fifo` |
| Identity | User pool (+ client with userPassword/custom/SRP), identity pool (unauth allowed), secret with Cognito IDs, 4 groups with IAM roles, unauth role, role attachment |
| API | `SpecRestApi` from `OpenAPI_Swagger_Definition.yaml` via `AWS::Include`; Regional; stage `prod`; metrics, ERROR logs, data trace, throttling 100/200 |
| IAM roles | `postgresLambdaRole`, `cognitoLambdaRole` (shared) |
| Lambdas | Routers ×3, authorizers ×3, Cognito triggers ×3, TextGen/DataIngest/SQSTrigger (Docker), Python utils ×7, sqsFunction, AuthHandler, EcrImageWaiter |
| Config | SSM `/{id}/AILA/BedrockLLMId`, `/EmbeddingModelId`, `/TableName` |
| Realtime | AppSync GraphQL API + Lambda data source + resolver |
| Edge | WAFv2 WebACL (Common, rate 1000, SQLi) + association to stage |
| Outputs | `{id}-UserPoolIdOutput` |

## DBFlowStack
`cdk/lib/dbFlow-stack.ts` — VPC Lambda role (secrets get/put on `secret:*`, logs, ENI, `AmazonSSMReadOnlyAccess`, `AmazonS3FullAccess`), `nodePgMigrateLayer` (Node 22), `TriggerFunction` `{id}-initializerFunction` (Node 22, 512 MB, 300 s) with env `DB_SECRET_NAME`, `DB_USER_SECRET_NAME`, `DB_TABLE_CREATOR_SECRET_NAME`.

## AmplifyStack
`cdk/lib/amplify-stack.ts` — `@aws-cdk/aws-amplify-alpha` `App` without source provider; env vars `VITE_AWS_REGION`, `VITE_COGNITO_USER_POOL_ID`, `VITE_COGNITO_USER_POOL_CLIENT_ID`, `VITE_API_ENDPOINT`, `VITE_IDENTITY_POOL_ID`, `VITE_GRAPHQL_WS_URL`; build spec `cd frontend && npm ci && npm run build`, artefacts `frontend/dist`; SPA rewrite (404-rewrite to `/`).

## ECR Image Waiter
`cdk/lambda/ecrImageWaiter/index.js` + 3 `CustomResource`s (`TextGenEcrWaiter`, `DataIngestEcrWaiter`, `SqsTriggerEcrWaiter`). Each Docker Lambda has `node.addDependency(waiter)`. IAM: `ecr:DescribeImages/BatchGetImage` on the 3 repos, `codebuild:StartBuild` on the 3 projects.

## Container Images

| Image | Base | System packages | Python deps | CMD |
|-------|------|-----------------|-------------|-----|
| text_generation | `public.ecr.aws/lambda/python:3.12` | gcc, gcc-c++, make, libpq-devel | pinned `requirements.txt` (70 pkgs) | `main.handler` |
| data_ingestion | same | gcc, gcc-c++, make, postgresql-devel, zlib-devel, libjpeg-turbo-devel | **unpinned** (15 top-level) | `main.handler` |
| sqsTrigger | same | gcc, gcc-c++, make, libpq-devel | pinned (24 pkgs) | `main.handler` |

All run `dnf update -y` and `pip install --upgrade pip` at build (non-reproducible); single-stage builds keep compilers in the runtime image.

## Pre-requisites
1. Secrets Manager secret `AILASecrets` with `DB_Username`.
2. SSM parameter `aila-owner-name` (GitHub owner) and `/AILA/AllowedEmailDomains` (comma-separated).
3. Bedrock model access for `meta.llama3-70b-instruct-v1:0` and `amazon.titan-embed-text-v2:0` in the Region.
4. CDK bootstrap; context `StackPrefix`, `githubRepo`.
5. Post-deploy manual steps: authorize CodeStar connection; connect Amplify app to GitHub.
See `docs/deploymentGuide.md` for the operator procedure.

## Infrastructure Debt

| Item | Severity | Recommendation |
|------|----------|----------------|
| Node 22 in DBFlow/EcrWaiter | High | Node 24 |
| Powertools v2 layer | High | v3 |
| DB TLS off | High | Enforce TLS |
| Wildcard IAM (`secret:*`, S3 full access, `iam:AddUserToGroup`) | Medium | Scope to resources |
| Container deploys bypass CloudFormation (`:latest`) | Medium | Pass image digest/tag into stack |
| DynamoDB table not in IaC | Low | Define in CDK |
| Hard-coded Region/AZ and `existingVpcId` | Low | CDK context |
| `RetentionDays.INFINITE`, no log retention on Lambdas | Low | Bounded retention |
| Single NAT gateway | Low | Acceptable for dev; per-AZ NAT for prod |
| `t3.micro` Multi-AZ with 3 proxies | Low | Right-size per load |
| No alarms/dashboards | Low | Add CloudWatch alarms |
