# Structural Diagrams

[← README](../README.md) · [behavioral](behavioral.md) · [architecture](architecture.md) · [program-structure](../reference/program-structure.md)

## Table of Contents
1. [Component Diagram](#1-component-diagram)
2. [CDK Stack Class Diagram](#2-cdk-stack-class-diagram)
3. [Python Module Dependency Graph](#3-python-module-dependency-graph)
4. [Node Lambda Module Graph](#4-node-lambda-module-graph)
5. [Frontend Module Graph](#5-frontend-module-graph)
6. [Entity-Relationship Diagram](#6-entity-relationship-diagram)
7. [Deployment Diagram](#7-deployment-diagram)

## 1. Component Diagram

```mermaid
flowchart LR
  subgraph Client
    SPA[React SPA<br/>Amplify Hosting]
  end
  subgraph Edge
    WAF[WAFv2] --> APIGW[API Gateway REST<br/>stage prod]
    APPSYNC[AppSync GraphQL]
  end
  subgraph Auth
    UP[Cognito User Pool]
    IP[Cognito Identity Pool]
  end
  subgraph Compute
    SA[studentLambdaAuthorizer]
    IA[instructorLambdaAuthorizer]
    AA[adminLambdaAuthorizer]
    SF[studentFunction]
    IF[instructorFunction]
    AF[adminFunction]
    TG[TextGenLambdaDockerFunc]
    DI[DataIngestLambdaDockerFunc]
    SQF[sqsFunction]
    SQT[SQSTriggerDockerFunc]
    PY[Python utility Lambdas<br/>presign/getFiles/deleteFile/<br/>deleteModule/deleteLastMessage/getChatLogs]
    NF[NotificationFunction]
  end
  subgraph Data
    RDS[(RDS PostgreSQL 16<br/>+pgvector)]
    PROXY[RDS Proxy x3]
    DDB[(DynamoDB<br/>chat history)]
    S3D[(S3 data-ingestion)]
    S3E[(S3 embedding-storage)]
    S3C[(S3 chatlogs)]
    Q[[SQS FIFO]]
  end
  BR[Bedrock<br/>Llama3 70B + Titan v2]
  TX[Textract]

  SPA -->|ID token| WAF
  SPA -->|WebSocket| APPSYNC
  SPA --> UP
  APIGW --> SA & IA & AA
  APIGW --> SF & IF & AF & TG & SQF & PY & NF
  SF & IF & AF & TG & SQT & PY --> PROXY --> RDS
  DI --> PROXY
  TG --> DDB
  TG --> BR
  DI --> BR
  DI --> TX
  PY --> S3D
  S3D -->|ObjectCreated/Removed| DI
  DI --> S3E
  SQF --> Q --> SQT --> S3C
  SQT -->|sendNotification| APPSYNC --> NF
  PY --> S3C
```

## 2. CDK Stack Class Diagram

```mermaid
classDiagram
  class Stack
  class VpcStack {
    +vpc: ec2.Vpc
    +vpcCidrString: string
    +privateSubnetsCidrStrings: string[]
  }
  class DatabaseStack {
    +dbInstance: rds.DatabaseInstance
    +secretPathAdminName: string
    +secretPathUser: Secret
    +secretPathTableCreator: Secret
    +rdsProxyEndpoint: string
    +rdsProxyEndpointTableCreator: string
    +rdsProxyEndpointAdmin: string
  }
  class CICDStack {
    +ecrRepositories: map~string, Repository~
    +buildProjects: map~string, IProject~
  }
  class ApiGatewayStack {
    -api: SpecRestApi
    +appClient: UserPoolClient
    +userPool: UserPool
    +identityPool: CfnIdentityPool
    -layerList: map
    -eventApi: GraphqlApi
    +stageARN_APIGW: string
    +apiGW_basedURL: string
    +secret: ISecret
    +getEndpointUrl()
    +getUserPoolId()
    +getUserPoolClientId()
    +getIdentityPoolId()
    +getEventApiUrl()
    +addLayer(name, layer)
    +getLayers()
  }
  class DBFlowStack
  class AmplifyStack
  Stack <|-- VpcStack
  Stack <|-- DatabaseStack
  Stack <|-- CICDStack
  Stack <|-- ApiGatewayStack
  Stack <|-- DBFlowStack
  Stack <|-- AmplifyStack
  DatabaseStack --> VpcStack
  DBFlowStack --> VpcStack
  DBFlowStack --> DatabaseStack
  ApiGatewayStack --> DatabaseStack
  ApiGatewayStack --> VpcStack
  ApiGatewayStack --> CICDStack
  AmplifyStack --> ApiGatewayStack
```

## 3. Python Module Dependency Graph

```
text_generation/src
  main.py ──► helpers/vectorstore.py ──► helpers/helper.py ──► langchain_postgres.PGVector
     │                                         └─► langchain_aws.BedrockEmbeddings
     └──► helpers/chat.py ──► langchain_aws.ChatBedrock / BedrockLLM
                          ├─► langchain_classic.chains (stuff, retrieval, history-aware)
                          ├─► langchain_community DynamoDBChatMessageHistory
                          └─► pydantic.BaseModel (LLM_evaluation — unused)

data_ingestion/src
  main.py ──► helpers/vectorstore.py ──► helpers/helper.py ──► processing/documents.py
                                              │                    ├─► fitz (PyMuPDF)
                                              │                    ├─► boto3 textract / s3
                                              │                    ├─► SemanticChunker
                                              │                    └─► langchain_classic.indexes.index
                                              └─► SQLRecordManager, PGVector

sqsTrigger/src/main.py ──► psycopg2, boto3 s3, httpx (AppSync)
lambda/*/*.py           ──► psycopg2 (layer), boto3, aws_lambda_powertools (layer)
```

## 4. Node Lambda Module Graph

```
lambda/lib (one asset shared by 7 functions)
  studentFunction.js ────┐
  instructorFunction.js ─┤
  sqsFunction.js ────────┼──► lib.js ──► postgres (layer), @aws-sdk/client-secrets-manager
  addStudentOnSignUp.js ─┤
  adjustUserRoles.js ────┘
  preSignup.js ──► @aws-sdk/client-ssm
  appsync.js   (no deps)

lambda/adminFunction
  adminFunction.js ──► libadmin.js ──► postgres, secrets-manager

lambda/*AuthorizerFunction/*.js ──► aws-jwt-verify (layer), secrets-manager
lambda/db_setup/index.js ──► pg, node-pg-migrate (layer), migrations/000_initial_schema.js
lambda/ecrImageWaiter/index.js ──► @aws-sdk/client-ecr, client-codebuild, https
```

## 5. Frontend Module Graph

```
main.jsx ──► App.jsx ──► Theme.jsx
              ├─► context/NotificationContext.jsx
              ├─► pages/Login.jsx
              ├─► pages/student/{StudentHomepage, CourseView, StudentChat}.jsx
              │       └─► components/{StudentHeader, AIMessage, StudentMessage, Session}.jsx
              ├─► pages/instructor/InstructorHomepage.jsx
              │       ├─► InstructorSidebar, CourseDetails, InstructorAnalytics, InstructorConcepts,
              │       │   InstructorEditConcept, InstructorNewConcept, InstructorModules,
              │       │   InstructorNewModule, InstructorEditCourse, PromptSettings,
              │       │   ViewStudents, StudentDetails, ChatLogs
              │       └─► components/{InstructorHeader, FileManagement}.jsx
              └─► pages/admin/AdminHomepage.jsx
                      └─► AdminSidebar, AdminInstructors, AdminCourses, AdminCreateCourse,
                          InstructorDetails, CourseDetails, components/AdminHeader.jsx

Orphaned (not imported): functions/useAuth.js ──► handleAuth.js (aws-sdk v2)
                         functions/getSignedRequest.js ──► sigV4Client.js (crypto-js)
```

## 6. Entity-Relationship Diagram

```mermaid
erDiagram
  Users ||--o{ Enrolments : has
  Courses ||--o{ Enrolments : has
  Courses ||--o{ Course_Concepts : contains
  Course_Concepts ||--o{ Course_Modules : contains
  Course_Modules ||--o{ Module_Files : has
  Course_Modules ||--o{ Student_Modules : tracked_by
  Enrolments ||--o{ Student_Modules : has
  Student_Modules ||--o{ Sessions : has
  Sessions ||--o{ Messages : contains
  Users ||--o{ User_Engagement_Log : logs
  Courses ||--o{ User_Engagement_Log : logs
  Course_Modules ||--o{ User_Engagement_Log : logs
  Enrolments ||--o{ User_Engagement_Log : logs
  Courses ||--o{ chatlogs_notifications : has
  Users ||--o{ chatlogs_notifications : "by user_email"
```
Column detail: [data-models](../reference/data-models.md).

## 7. Deployment Diagram

```
┌──────────────────────────── AWS Account / Region ─────────────────────────────┐
│  Amplify Hosting (frontend/dist)          CodePipeline ─► CodeBuild ×3 ─► ECR ×3│
│                                                                                │
│  ┌─────────────── VPC 10.0.0.0/16 (2 AZ) ───────────────────────────────────┐  │
│  │ Public subnets:   NAT Gateway                                             │  │
│  │ Private-egress:   VPC Lambdas (routers, authorizers, Python, containers)  │  │
│  │ Isolated:         RDS PostgreSQL 16 Multi-AZ (t3.micro, 100–115 GB, KMS)  │  │
│  │                   RDS Proxy ×3, Interface endpoints: Secrets Manager, RDS │  │
│  │ Flow logs → CloudWatch                                                    │  │
│  └───────────────────────────────────────────────────────────────────────────┘  │
│  Non-VPC Lambdas: GeneratePreSignedURL, DeleteModule, AuthHandler, EcrWaiter    │
│  Regional services: API GW + WAF, AppSync, Cognito, S3 ×3, DynamoDB, SQS FIFO, │
│                     Bedrock, Textract, Secrets Manager, SSM                     │
└────────────────────────────────────────────────────────────────────────────────┘
```
