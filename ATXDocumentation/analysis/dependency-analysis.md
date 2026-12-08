# Dependency Analysis

[← README](../README.md) · [architecture/dependencies](../architecture/dependencies.md) · [outdated-components](../technical-debt/outdated-components.md) · [modules](../reference/modules.md)

## Table of Contents
- [Internal Dependency Graph](#internal-dependency-graph)
- [Frontend](#frontend)
- [CDK Project](#cdk-project)
- [Python Images](#python-images)
- [Transitive & Hidden Dependencies](#transitive--hidden-dependencies)
- [Vulnerability Scan Summary](#vulnerability-scan-summary)
- [Criticality Ranking](#criticality-ranking)

## Internal Dependency Graph

```
frontend ──HTTP──► API GW ──► {studentFunction, instructorFunction, adminFunction} ──► lib.js / libadmin.js ──► RDS
                         └──► {TextGen, DataIngest*, SQSTrigger*, Python utils}
TextGen ──► helpers.vectorstore ──► helpers.helper ──► PGVector (RDS)
        └─► helpers.chat ──► Bedrock, DynamoDB, RDS
DataIngest ──► helpers.vectorstore ──► helpers.helper ──► processing.documents ──► S3, Textract, Bedrock, PGVector
SQSTrigger ──► RDS, S3, AppSync
(* event-triggered, not via API GW)
```
No circular dependencies between modules. The only shared code across deployables is `lambda/lib/lib.js` (5 consumers) and the layers.

## Frontend
Resolved from `frontend/package-lock.json` (lockfile v3). "Imports" = number of `from "<pkg>..."` statements in `frontend/src`.

| Package | Declared | Resolved | Imports | Status |
|---------|----------|----------|---------|--------|
| react / react-dom | ^18.3.1 | 18.3.1 | 37 / 1 | Used; 19.x available |
| aws-amplify | ^6.3.8 | 6.6.0 | 43 | Used |
| @aws-amplify/ui-react | ^6.1.12 | 6.3.0 | CSS import | Used (styles only) |
| @mui/material | ^5.15.21 | 5.16.7 | 31 | Used; 7.x available |
| @mui/icons-material | ^5.16.13 | 5.16.13 | 20 | Used |
| @emotion/react / styled | ^11 | 11.13.3 / 11.13.0 | 0 (peer of MUI) | Needed as MUI peer |
| react-router-dom | ^6.24.1 | 6.26.2 | 20 | Used; 7.x available |
| react-toastify | ^10.0.5 | 10.0.5 | 15 | Used |
| react-syntax-highlighter | ^15.5.0 | 15.5.0 | 4 | Used |
| react-icons | ^4.9.0 | 4.9.0 | 3 | Used |
| material-react-table | ^2.13.1 | 2.13.3 | 2 | Used |
| prop-types | ^15.8.1 | 15.8.1 | 2 | Used |
| react-markdown | ^10.1.0 | 10.1.0 | 1 | Used |
| recharts | ^2.12.7 | 2.12.7 | 1 | Used |
| ldrs | ^1.0.2 | 1.0.2 | 1 | Used |
| aws-jwt-verify | ^4.0.1 | 4.0.1 | 1 | Used (`Login.jsx`) |
| crypto-js | ^4.2.0 | 4.2.0 | 3 (dead file) | Remove |
| aws-sdk (v2) | ^2.1659.0 | 2.1691.0 | 1 (dead file) | **Remove (EOL)** |
| axios | ^1.7.3 | 1.7.7 | 0 | **Remove (CVEs)** |
| @aws-sdk/client-bedrock-agent-runtime | ^3.629.0 | 3.649.0 | 0 | Remove |
| @aws-sdk/client-cognito-identity | ^3.624.0 | 3.649.0 | 0 | Remove |
| @aws-sdk/client-s3 | ^3.627.0 | 3.649.0 | 0 | Remove |
| @aws-sdk/credential-provider-node | ^3.629.0 | 3.649.0 | 0 | Remove |
| @aws-sdk/types | ^3.609.0 | 3.649.0 | 0 | Remove |
| @aws-crypto/sha256-js | ^5.2.0 | 5.2.0 | 0 | Remove |
| @smithy/eventstream-codec / protocol-http / signature-v4 / util-utf8 | various | 3.1.3 / 4.1.1 / 4.1.1 / 3.0.0 | 0 | Remove |
| amazon-cognito-identity-js | ^6.3.12 | 6.3.12 | 0 | Remove |
| react-beautiful-dnd | ^13.1.1 | 13.1.1 | 0 | Remove (archived) |
| prism | ^4.1.2 | 4.1.2 | 0 | Remove (unrelated pkg) |
| u | ^0.1.0 | 0.1.0 | 0 | Remove (accidental) |
| **uuid** | *not declared* | transitive | 3 | **Declare** |

Dev: vite 5.4.8, @vitejs/plugin-react 4.3.1, eslint 8.57.0 (+react 7.35.2, hooks 4.6.2, refresh 0.4.11), tailwindcss 3.4.10, postcss 8.4.45, autoprefixer 10.4.20, @types/react 18.3.5, @types/react-dom 18.3.0, @types/node 22.5.4.

npm scripts: `dev` (vite), `build` (vite build), `lint` (eslint, max-warnings 0), `preview`.

## CDK Project
| Package | Declared | Resolved | Used | Notes |
|---------|----------|----------|------|-------|
| aws-cdk-lib | ^2.236.0 | 2.236.0 | Yes | Upgrade ≥ 2.260.0 |
| constructs | ^10.4.2 | 10.4.2 | Yes | — |
| @aws-cdk/aws-amplify-alpha | 2.146.0-alpha.0 (pinned) | same | Yes | Align with cdk-lib |
| @aws-cdk/aws-appsync-alpha | 2.59.0-alpha.0 (pinned) | same | **No** | Remove |
| aws-sdk | ^2.1692.0 | 2.1692.0 | **No** | Remove |
| postgres | ^3.4.5 | 3.4.7 | **No** (CDK) | Remove; layer has its own copy |
| readline-sync | ^1.4.10 | 1.4.10 | **No** | Remove |
| yaml | ^2.4.5 | 2.8.0 | Yes (`amplify-stack.ts`); `parse/stringify` import in `api-gateway-stack.ts` unused | — |
| source-map-support | ^0.5.21 | 0.5.21 | Yes | — |
| Dev: aws-cdk 2.1102.0, typescript ~5.4.5, ts-node 10.9.2, jest 29.7.0, ts-jest 29.4.0, @types/jest 29.5.14, @types/node 20.12.7 | | | | |

npm scripts: `build` (tsc), `watch`, `test` (jest), `cdk`.
Root `package.json`: only `postgres ^3.4.5` — unused.

## Python Images

| Package | text_generation (pinned) | sqsTrigger (pinned) | data_ingestion (unpinned) | Used where |
|---------|--------------------------|---------------------|---------------------------|-----------|
| boto3/botocore | 1.42.45 | 1.42.45 | latest | all |
| langchain | 1.2.9 | — | latest | text_gen, ingest |
| langchain-core | 1.2.9 | — | latest | both |
| langchain-classic | 1.0.1 | — | latest | both |
| langchain-aws | 1.2.2 | — | latest | both |
| langchain-community | 0.4.1 | — | — | text_gen (DynamoDB history) |
| langchain-experimental | — | — | latest | ingest (SemanticChunker) |
| langchain-postgres | 0.0.16 | — | latest | both |
| langgraph (+checkpoint, prebuilt, sdk) | 1.0.8 … | — | transitive | not used directly |
| langsmith | 0.7.0 | — | transitive | — |
| psycopg2-binary | 2.9.11 | 2.9.11 | latest | all |
| psycopg[binary,pool] | 3.3.2 | 3.3.2 | latest | PGVector (text_gen/ingest); unused in sqsTrigger |
| sqlalchemy | 2.0.46 | 2.0.46 | latest | PGVector/RecordManager; unused in sqsTrigger |
| pgvector | 0.3.6 | — | transitive | — |
| PyMuPDF | 1.26.7 | — | latest | ingest only |
| numpy | 2.4.2 | 1.26.4 | >=2.2,<3 | transitive (pgvector) / unused |
| Pillow | — | 12.1.0 | latest | unused |
| PyPDF2 | — | 3.0.1 | — | unused |
| httpx | 0.28.1 | 0.28.1 | — | sqsTrigger |
| aiohttp | 3.13.3 | — | transitive | — |
| urllib3 | 2.6.3 | 2.6.3 | transitive | — |
| pydantic | 2.12.5 | — | transitive | `chat.py` |
| python-dotenv | 1.2.1 | — | latest | unused |

System packages (dnf): gcc, gcc-c++, make, libpq-devel / postgresql-devel, zlib-devel, libjpeg-turbo-devel.

## Transitive & Hidden Dependencies
- `uuid` (frontend) arrives transitively; three components import it.
- AWS SDK v3 clients used by Node Lambdas come from the Lambda runtime (not pinned) — behaviour may change on runtime updates.
- Layer zips embed `postgres`, `aws-jwt-verify`, `pg`, `node-pg-migrate`, `psycopg2` at unknown versions.
- `aws_lambda_powertools` from a public cross-account layer (`017000801446`).
- PGVector auto-creates the `vector` extension and LangChain tables at runtime.

## Vulnerability Scan Summary
CVE database snapshot 2026-12-08; 20 resolved packages checked; status **FAIL** (169 findings, highest CRITICAL).

| Package | Version | Critical | High | Medium | Low | Min. safe |
|---------|---------|----------|------|--------|-----|-----------|
| pillow | 12.1.0 | 5 | 37 | 20 | 0 | 13.0.0 |
| axios | 1.7.7 | 0 | 13 | 19 | 1 | 1.20.0 |
| aiohttp | 3.13.3 | 0 | 12 | 18 | 11 | 3.14.4 |
| vite | 5.4.8 | 0 | 2 | 13 | 3 | 6.4.5 |
| urllib3 | 2.6.3 | 0 | 4 | 1 | 0 | 2.8.0 |
| aws-cdk-lib | 2.236.0 | 0 | 2 | 0 | 1 | 2.260.0 |
| langchain-core | 1.2.9 | 0 | 2 | 1 | 1 | 1.3.3 |
| @babel/runtime | 7.25.6 | 0 | 0 | 1 | 0 | 7.26.10 |
| PyPDF2 | 3.0.1 | 0 | 0 | 1 | 0 | replace with `pypdf` |
| aws-sdk (v2) | 2.1691.0 | 0 | 0 | 0 | 1 | migrate to v3 |
| react-router-dom 6.26.2, react-syntax-highlighter 15.5.0, crypto-js 4.2.0, aws-amplify 6.6.0, postgres 3.4.7, eslint 8.57.0, langchain-community 0.4.1, pymupdf 1.26.7, numpy 1.26.4, langchain-postgres 0.0.16 | — | 0 | 0 | 0 | 0 | no findings |

## Criticality Ranking

| Rank | Dependency | Why critical |
|------|-----------|--------------|
| 1 | Cognito + `aws-jwt-verify` | All authorization |
| 2 | `postgres` (Node) / `psycopg2` (Python) | All data access |
| 3 | LangChain stack + `langchain-postgres` | Core tutoring feature |
| 4 | Bedrock models | Core tutoring feature; model ID hard-wired in IAM |
| 5 | `aws-amplify` (frontend) | Auth session handling |
| 6 | PyMuPDF | Document text extraction |
| 7 | MUI + React Router | Entire UI |
