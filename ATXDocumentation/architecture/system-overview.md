# System Overview

[← README](../README.md) · [components](components.md) · [dependencies](dependencies.md) · [patterns](patterns.md) · [architecture diagrams](../diagrams/architecture.md)

## Table of Contents
- [Architecture Summary](#architecture-summary)
- [Technology Stack by Tier](#technology-stack-by-tier)
- [Deployment Model](#deployment-model)
- [Stack Dependency Order](#stack-dependency-order)
- [Key Architectural Decisions](#key-architectural-decisions)
- [Cross-Cutting Concerns](#cross-cutting-concerns)

## Architecture Summary
AILA is a fully **serverless, event-driven** application on AWS:

- **Presentation:** React SPA on Amplify Hosting. Talks to API Gateway with a Cognito **ID token** in the `Authorization` header, and to AppSync over WebSocket for chat-log notifications.
- **API:** A single REST API (`SpecRestApi`) imported from `cdk/OpenAPI_Swagger_Definition.yaml` via `AWS::Include`. Three Lambda **token authorizers** (student / instructor / admin) gate the path prefixes. WAFv2 (AWS Common + SQLi managed rules, 1,000 req/5 min/IP rate limit) is associated with the `prod` stage.
- **Business logic:** Three Node.js "router" Lambdas (`studentFunction`, `instructorFunction`, `adminFunction`) handle most CRUD via a `switch` on `"<METHOD> <resource>"`. Specialized Python Lambdas handle S3 file operations, message deletion and chat-log URLs. Three container Lambdas run the heavy Python workloads (RAG chat, ingestion, CSV export).
- **Data:** RDS PostgreSQL 16 (relational + pgvector embeddings) behind three RDS Proxies (app user `app_rw`, table creator `app_tc`, master). DynamoDB stores LangChain chat history. S3 stores uploaded documents, transient per-page text, and chat-log CSVs.
- **AI:** Bedrock (Llama 3 70B Instruct for generation, Titan Text Embeddings v2), Textract OCR fallback.
- **Async:** FIFO SQS queue for chat-log export jobs; AppSync mutation/subscription to push completion to the browser.

## Technology Stack by Tier

| Tier | Services / Libraries |
|------|----------------------|
| Client | React 18, React Router 6 (BrowserRouter), MUI 5 + Emotion, Tailwind 3, aws-amplify v6 Auth, react-markdown, react-syntax-highlighter, recharts, material-react-table, react-toastify, ldrs |
| Edge | API Gateway REST (Regional), WAFv2, AppSync GraphQL |
| Identity | Cognito User Pool (email sign-in, self sign-up, email-code verification, strong password policy), Identity Pool (auth + unauth roles), 4 user groups |
| Compute | Lambda (Node 24 ×11, Node 22 ×2, Python 3.12 zip ×7, container ×3) |
| Data | RDS PostgreSQL 16 Multi-AZ + RDS Proxy ×3, DynamoDB (on-demand, created at runtime), S3 ×3 (+ CDK asset bucket) |
| AI/ML | Bedrock Runtime, Textract, LangChain 1.x, langchain-aws, langchain-postgres, langchain-experimental `SemanticChunker` |
| Messaging | SQS FIFO, AppSync subscriptions |
| Config/Secrets | Secrets Manager (DB credentials ×3, Cognito IDs), SSM Parameter Store |
| Delivery | CodePipeline, CodeStar Connections (GitHub), CodeBuild, ECR (scan on push), CloudFormation custom resource (ECR image waiter), CDK `TriggerFunction` |
| Network | VPC (new: 10.0.0.0/16, 2 AZ, public/private-egress/isolated, 1 NAT) or existing Control Tower VPC; interface endpoints for Secrets Manager, RDS (+SSM, Glue in existing-VPC mode); VPC flow logs |

## Deployment Model

- `cdk deploy --all` with context `StackPrefix` and `githubRepo`.
- **Chicken-and-egg resolution:** container Lambdas need ECR images that CodeBuild produces. `EcrImageWaiterFunc` (custom resource) polls ECR (28 × 30 s) and triggers CodeBuild on the first miss before `DockerImageFunction`s are created.
- **Schema migration:** `DBFlowStack` uses `triggers.TriggerFunction` (description includes a timestamp so it re-runs on every deploy) to run `node-pg-migrate`, baseline legacy schemas, create `app_rw`/`app_tc` roles and rotate their passwords into Secrets Manager.
- **Frontend:** Amplify app created without a source provider; the GitHub connection is a one-time manual console step (`amplify-stack.ts:41-42`).
- **Continuous delivery of container Lambdas:** pushes to `main` trigger CodePipeline → per-image CodeBuild projects with a path-filter script → `aws lambda update-function-code`.

## Stack Dependency Order

```
VpcStack ──► DatabaseStack ──► DBFlowStack
   │              │
   │              ▼
   └────────► ApiGatewayStack ◄── CICDStack (ECR repos, CodeBuild projects)
                  │
                  ▼
             AmplifyStack
```
Source: `cdk/bin/cdk.ts:19-51`.

## Key Architectural Decisions

| Decision | Rationale (inferred) | Consequence |
|----------|----------------------|-------------|
| OpenAPI-first REST API with `overrideLogicalId` on Lambdas | Allows the YAML to reference `${FunctionLogicalId.Arn}` via `Fn::Sub` | Tight coupling between YAML and CDK logical IDs; renaming a Lambda breaks the API |
| Lambda token authorizers over Cognito User Pool authorizer | Group-based gating per path prefix | Authorizer code duplicated 3×; group check only, no resource ownership |
| Router Lambdas per role | Fewer functions to manage | Very large handlers; cold-start shares all routes |
| pgvector inside the transactional RDS instance | Single database to operate | Embedding writes and analytics compete with OLTP on a `t3.micro` |
| DynamoDB for chat memory + RDS `Messages` table for analytics | LangChain integration + SQL reporting | Two sources of truth for messages, kept in sync manually (`deleteLastMessage.py`) |
| Container images for LangChain workloads | Dependency size exceeds zip limits | Requires ECR + CodeBuild pipeline and image waiter |
| AppSync only for push notifications | Avoid polling for long CSV export | Authorizer is a no-op (always allow) |
| RDS Proxy with `requireTLS: false` and `rds.force_ssl=0` | Simplicity | No encryption in transit to the database |

## Cross-Cutting Concerns

| Concern | Implementation | Gaps |
|---------|----------------|------|
| Authentication | Cognito; ID token verified by `aws-jwt-verify` in authorizers | Frontend also verifies tokens client-side (`Login.jsx:67`) — redundant |
| Authorization | Group-gated authorizers + email-param equality check in router Lambdas | No ownership checks on course/session/module IDs ([security-patterns](../analysis/security-patterns.md)) |
| Logging | `console.log`, Python `logging`, Powertools `Logger` (some functions) | Inconsistent; logs PII and full events |
| Observability | API Gateway metrics, AppSync X-Ray, RDS enhanced monitoring, VPC flow logs | No Lambda tracing, alarms or dashboards defined |
| Configuration | SSM parameters + environment variables | Hard-coded `existingVpcId`, Region list (`ca-central-1*`) in `vpc-stack.ts` |
| Error handling | Per-route try/catch returning JSON errors | Error paths contain bugs (see [maintenance-burden](../technical-debt/maintenance-burden.md)) |
| CORS | `Access-Control-Allow-Origin: *` everywhere | Over-permissive |
