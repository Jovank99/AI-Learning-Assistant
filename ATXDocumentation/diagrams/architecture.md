# Architecture Diagrams

[← README](../README.md) · [structural](structural.md) · [behavioral](behavioral.md) · [system-overview](../architecture/system-overview.md) · [security-patterns](../analysis/security-patterns.md)

## Table of Contents
1. [System Context](#1-system-context)
2. [Integration Patterns & External Connections](#2-integration-patterns--external-connections)
3. [Service Map & Communication Flows](#3-service-map--communication-flows)
4. [Security Boundaries](#security-boundaries)
5. [Access Patterns (IAM / Cognito)](#5-access-patterns-iam--cognito)

## 1. System Context

```mermaid
flowchart TB
  student([Student]) --> AILA
  instructor([Instructor]) --> AILA
  admin([Administrator]) --> AILA
  subgraph AILA[AI Learning Assistant — AWS account]
    direction TB
    FE[Amplify-hosted SPA]
    BE[Serverless backend<br/>API GW · Lambda · RDS · DynamoDB · S3 · SQS · AppSync]
  end
  AILA --> Bedrock[(Amazon Bedrock<br/>LLM + embeddings)]
  AILA --> Textract[(Amazon Textract)]
  AILA --> Cognito[(Amazon Cognito)]
  GitHub[(GitHub repository)] -->|CodeStar Connection| AILA
  Email[(Cognito email delivery)] --> student
```

## 2. Integration Patterns & External Connections

| Integration | Pattern | Protocol / Auth | Source |
|-------------|---------|-----------------|--------|
| SPA → API Gateway | Synchronous request/response | HTTPS, `Authorization: <Cognito ID token>` | `frontend/src/pages/**` |
| SPA → AppSync realtime | WebSocket subscription (`graphql-ws`) | `wss://…appsync-realtime-api…`, header `API_KEY=${VITE_API_KEY}` (key unused by Lambda authorizer) | `InstructorHomepage.jsx:58-175` |
| SPA → S3 | Valet key (presigned PUT/GET) | SigV4 query-string | `InstructorNewModule.jsx`, `FileManagement.jsx` |
| API GW → Lambda | `aws_proxy` integrations | IAM resource policy (`lambda:InvokeFunction` from apigateway) | OpenAPI `x-amazon-apigateway-integration` |
| S3 → Lambda | Event notification | S3 → Lambda | `api-gateway-stack.ts:1214` |
| Lambda → SQS → Lambda | Queue-based load levelling (FIFO) | IAM | `sqsFunction.js`, `api-gateway-stack.ts` SqsEventSource |
| Lambda → AppSync | GraphQL mutation over HTTPS | Lambda authorizer (always allow) | `sqsTrigger/src/main.py:201-240` |
| Lambda → RDS | Connection via RDS Proxy | Username/password from Secrets Manager; **no TLS** | `lib.js`, Python `connect_to_db` |
| Lambda → Bedrock | `InvokeModel` | IAM (scoped to 2 model ARNs) | `chat.py`, `documents.py` |
| CodePipeline → GitHub | Source action | CodeStar Connections (manual authorization) | `cicd-stack.ts` |
| CloudFormation → Lambda | Custom resource | Pre-signed S3 response URL | `ecrImageWaiter/index.js` |

## 3. Service Map & Communication Flows

```
                      ┌────────────┐
   Browser ──HTTPS──► │  WAFv2     │──► API Gateway (prod) ──► Token Authorizers (3)
      │               └────────────┘          │
      │                                        ├─ /student/*    ─► studentFunction ─┐
      │                                        │                  TextGen (image) ──┼─► Bedrock
      │                                        │                  DeleteLastMessage ┤
      │                                        ├─ /instructor/* ─► instructorFunction┤
      │                                        │                  Presign/GetFiles/ ├─► S3 data-ingestion
      │                                        │                  DeleteFile/Module │
      │                                        │                  sqsFunction ──► SQS FIFO ─► SQSTrigger(image) ─► S3 chatlogs
      │                                        │                  GetChatLogs ──────┤                        │
      │                                        │                  NotificationFn    │                        ▼
      │                                        └─ /admin/*      ─► adminFunction ───┤                   AppSync
      │                                                                             ▼                        │
      │                                                  RDS Proxy ×3 ──► RDS PostgreSQL (+pgvector)        │
      └────────────────── WebSocket (subscription onNotify) ◄───────────────────────────────────────────────┘
   S3 data-ingestion ──event──► DataIngest(image) ──► Textract, Bedrock, S3 embedding, RDS (master proxy)
   Cognito ──triggers──► preSignup · addStudentOnSignUp · adjustUserRoles ──► RDS (table-creator proxy)
```

## Security Boundaries

```
┌─────────────────────────────── Internet ────────────────────────────────┐
│  Browser (untrusted)                                                    │
└──────┬─────────────────────────────┬────────────────────────┬───────────┘
       │ HTTPS + ID token            │ WSS                    │ presigned URL
┌──────▼──────────── Trust boundary 1: AWS edge ──────────────▼───────────┐
│  WAFv2 (Common, SQLi, rate 1000/IP) → API GW → Lambda token authorizers │
│  AppSync (⚠ Lambda authorizer returns isAuthorized:true for everyone)   │
│  S3 (Block Public Access, enforceSSL, CORS *)                           │
└──────┬──────────────────────────────────────────────────────────────────┘
       │ IAM-scoped invocations
┌──────▼──────────── Trust boundary 2: Lambda execution roles ────────────┐
│  Shared role `postgresLambdaRole` (routers, authorizers, Notification)  │
│  Shared role `cognitoLambdaRole` (triggers, sqsFunction)                │
│  Per-function roles (Python, containers)                                │
│  ⚠ App-level authorization = group check + email-param equality only     │
└──────┬──────────────────────────────────────────────────────────────────┘
       │ Secrets Manager credentials, plaintext PG protocol (⚠ no TLS)
┌──────▼──────────── Trust boundary 3: VPC isolated subnets ──────────────┐
│  RDS Proxy ×3 → RDS PostgreSQL (KMS at rest, not publicly accessible)   │
│  SG ingress 5432 from VPC CIDR                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

## 5. Access Patterns (IAM / Cognito)

| Principal | Granted | Scope | Notes |
|-----------|---------|-------|-------|
| Cognito group `student` → `StudentRole` | `execute-api:Invoke` | `…/*/*/student/*` | Identity-pool default authenticated role is `StudentRole` |
| `instructor` → `InstructorRole` | `execute-api:Invoke` | `…/*/*/instructor/*` | — |
| `admin` → `AdminRole` | `execute-api:Invoke` | admin + instructor + student paths | — |
| `techadmin` → `TechAdminRole` | `execute-api:Invoke` | `…/{apiId}/*` | — |
| Unauthenticated identity → `UnauthenticatedRole` | none | — | `allowUnauthenticatedIdentities: true` (`api-gateway-stack.ts:195`) |
| `postgresLambdaRole` | `secretsmanager:GetSecretValue` on `secret:*`; ENI mgmt; logs; Cognito admin group ops | Account-wide secrets | Over-broad secret scope |
| `cognitoLambdaRole` | above + `PutSecretValue` on `secret:*`, `iam:AddUserToGroup` on `user/*`,`group/*`, `ssm:GetParameter` on `parameter/*` | Account-wide | Over-broad |
| DBFlow `lambdaRole` | `AmazonS3FullAccess`, `AmazonSSMReadOnlyAccess`, secrets get/put `secret:*` | Account-wide | Over-broad (`dbFlow-stack.ts:71`) |
| TextGen role | Bedrock 2 models; DynamoDB `table/*` incl. `CreateTable`; SSM 3 params; secrets `*` | — | — |
| CodeBuild role | `AmazonEC2ContainerRegistryPowerUser`; Lambda update on 3 name patterns | — | — |

> Note: the REST API uses Lambda token authorizers, not IAM auth, so the Identity Pool roles above are not exercised by the SPA (which sends ID tokens, not SigV4). The SigV4 helper (`sigV4Client.js`) is dead code.
