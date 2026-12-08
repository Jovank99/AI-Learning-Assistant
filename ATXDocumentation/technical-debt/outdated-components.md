# Outdated Components

[← README](../README.md) · [summary](summary.md) · [remediation-plan](remediation-plan.md) · [dependency-analysis](../analysis/dependency-analysis.md)

All versions are the **resolved** versions read from `package-lock.json` / compiled `requirements.txt`. CVE data comes from a vulnerability database snapshot dated 2026-12-08.

## Table of Contents
1. [Language Runtimes & Platforms](#1-language-runtimes--platforms)
2. [Frameworks & SDKs](#2-frameworks--sdks)
3. [Production Dependencies — Node.js](#3-production-dependencies--nodejs)
4. [Production Dependencies — Python](#4-production-dependencies--python)
5. [Developer & Build Dependencies](#5-developer--build-dependencies)
6. [AI Models](#6-ai-models)
7. [Deprecated APIs, Algorithms & Conventions](#7-deprecated-apis-algorithms--conventions)

## 1. Language Runtimes & Platforms

| Component | Current | Location | Status | Severity | Target |
|-----------|---------|----------|--------|----------|--------|
| Lambda Node.js (11 functions) | `nodejs24.x` | `api-gateway-stack.ts` | Current | — | — |
| Lambda Node.js (EcrImageWaiter) | `nodejs22.x` | `api-gateway-stack.ts:922` | Behind baseline; approaching end of support | High | `nodejs24.x` |
| Lambda Node.js (DB TriggerFunction + layer) | `nodejs22.x` | `dbFlow-stack.ts:80,88` | Same | High | `nodejs24.x` |
| Lambda Python (zip ×7) | `python3.12` | `api-gateway-stack.ts` | Supported | — | Plan 3.13 |
| Lambda container base image ×3 | `public.ecr.aws/lambda/python:3.12` | Dockerfiles | Supported (AL2023) | — | Pin digest; plan 3.13 |
| RDS PostgreSQL | 16 (`VER_16`, auto minor) | `database-stack.ts:60,78` | Supported | — | 17 when convenient |
| CodeBuild image | `standard:7.0` | `cicd-stack.ts` | Current | — | — |
| TypeScript target | ES2020 / CommonJS | `cdk/tsconfig.json` | Dated but functional | Low | ES2022 |

## 2. Frameworks & SDKs

| Component | Current | Status | Severity | Target |
|-----------|---------|--------|----------|--------|
| AWS SDK for JavaScript v2 (`aws-sdk`) — frontend | 2.1691.0 | End-of-support; maintenance ended | High | Remove (dead code) / SDK v3 |
| AWS SDK for JavaScript v2 — cdk | 2.1692.0 | End-of-support; unused | High | Remove |
| Powertools for AWS Lambda (Python) | V2 layer v78 | Superseded by v3 | High | V3 layer |
| `@aws-cdk/aws-appsync-alpha` | 2.59.0-alpha.0 | Obsolete (module is stable in `aws-cdk-lib`) | High | Remove |
| `@aws-cdk/aws-amplify-alpha` | 2.146.0-alpha.0 | Mismatched with `aws-cdk-lib` 2.236.0 | High | Matching `2.2xx.0-alpha.0` |
| `aws-cdk-lib` | 2.236.0 | HIGH CVEs (NodejsFunction bundling) — not exercised here but flagged | Medium | ≥ 2.260.0 |
| `aws-cdk` CLI | 2.1102.0 | Recent | — | Keep aligned |
| LangChain classic chains (`langchain-classic`) | 1.0.1 | Legacy API kept for back-compat | High | LCEL / LangGraph |
| `langchain` / `langchain-core` | 1.2.9 / 1.2.9 | HIGH CVEs in core | Medium | core ≥ 1.3.3 |
| `langchain-community` | 0.4.1 | Community integrations being split out | Medium | `langchain-aws` DynamoDB history if available |
| `langchain-postgres` | 0.0.16 | Pre-1.0 | Low | Track latest |
| React | 18.3.1 | One major behind | Medium | 19.x |
| MUI (`@mui/material`, `@mui/icons-material`) | 5.16.7 / 5.16.13 | Two majors behind | Medium | 7.x |
| React Router | 6.26.2 | One major behind | Medium | 7.x |
| Vite | 5.4.8 | Dev-server CVEs | Low (dev) | ≥ 6.4.5 / 7.x |
| Tailwind CSS | 3.4.10 | One major behind | Low (dev) | 4.x |
| `react-beautiful-dnd` | 13.1.1 | Archived; unused | High | Remove |
| ESLint | 8.57.0 | End-of-life | High (dev tooling) | 9.x flat config |

## 3. Production Dependencies — Node.js

| Package | Project | Resolved | Used? | Known issues | Target |
|---------|---------|----------|-------|--------------|--------|
| `axios` | frontend | 1.7.7 | No | 13 HIGH, 19 MEDIUM, 1 LOW CVEs | Remove |
| `aws-amplify` | frontend | 6.6.0 | Yes (43 imports) | — | latest 6.x |
| `@aws-amplify/ui-react` | frontend | 6.3.0 | CSS only | — | latest 6.x |
| `@aws-sdk/client-bedrock-agent-runtime` | frontend | 3.649.0 | No | — | Remove |
| `@aws-sdk/client-cognito-identity` | frontend | 3.649.0 | No | — | Remove |
| `@aws-sdk/client-s3` | frontend | 3.649.0 | No | — | Remove |
| `@aws-sdk/credential-provider-node` | frontend | 3.649.0 | No (Node-only in a browser app) | — | Remove |
| `@aws-sdk/types`, `@aws-crypto/sha256-js` | frontend | 3.649.0 / 5.2.0 | No | — | Remove |
| `@smithy/eventstream-codec`, `protocol-http`, `signature-v4`, `util-utf8` | frontend | 3.1.3 / 4.1.1 / 4.1.1 / 3.0.0 | No | — | Remove |
| `amazon-cognito-identity-js` | frontend | 6.3.12 | No | Superseded by Amplify v6 | Remove |
| `crypto-js` | frontend | 4.2.0 | Dead code only (`sigV4Client.js`) | Discontinued project | Remove |
| `aws-jwt-verify` | frontend | 4.0.1 | Yes (`Login.jsx`) | — | latest 4.x / 5.x |
| `prism` | frontend | 4.1.2 | No (unrelated package name) | — | Remove |
| `u` | frontend | 0.1.0 | No (likely typo install) | — | Remove |
| `react-syntax-highlighter` | frontend | 15.5.0 | Yes | Bundles `refractor`/`prismjs` (check advisories) | 15.6+ |
| `react-markdown` | frontend | 10.1.0 | Yes | — | — |
| `recharts` | frontend | 2.12.7 | Yes | — | 2.15+/3.x |
| `material-react-table` | frontend | 2.13.3 | Yes | — | 3.x (requires MUI 6+) |
| `react-toastify` | frontend | 10.0.5 | Yes | — | 11.x |
| `react-icons` | frontend | 4.9.0 | Yes | — | 5.x |
| `ldrs` | frontend | 1.0.2 | Yes | — | latest |
| `uuid` | frontend | transitive | **Yes, undeclared** | Phantom dependency | Declare `uuid` |
| `postgres` | root, cdk | 3.4.7 | No (root/cdk); layer copy used by Lambdas | — | Remove from root/cdk; pin in layer build |
| `readline-sync` | cdk | 1.4.10 | No | Unmaintained | Remove |
| `yaml` | cdk | 2.8.0 | Yes (`amplify-stack.ts`, `api-gateway-stack.ts` import unused) | — | — |
| `source-map-support` | cdk | 0.5.21 | Yes | — | — |
| `constructs` | cdk | 10.4.2 | Yes | — | — |
| Layer `aws-jwt-verify.zip`, `postgres.zip`, `node-pg-migrate.zip` | cdk/layers | Unknown | Yes | No manifest; cannot audit | Build from `package.json` in CI |

## 4. Production Dependencies — Python

| Package | Image | Resolved | Used? | Known issues | Target |
|---------|-------|----------|-------|--------------|--------|
| `pillow` | sqsTrigger | 12.1.0 | No | 5 CRITICAL, 37 HIGH, 20 MEDIUM CVEs | Remove |
| `pillow` | data_ingestion | unpinned | Indirect (PyMuPDF does not need it) | Resolves at build time | Pin ≥ 13.0.0 or remove |
| `PyPDF2` | sqsTrigger | 3.0.1 | No | Deprecated; CVE-2023-36464 | Remove |
| `numpy` | sqsTrigger | 1.26.4 | No | — | Remove |
| `numpy` | text_generation | 2.4.2 | Indirect (pgvector) | — | — |
| `sqlalchemy`, `psycopg[binary,pool]` | sqsTrigger | 2.0.46 / 3.3.2 | No | — | Remove |
| `langchain-core` | text_generation | 1.2.9 | Yes | CVE-2026-44843, CVE-2026-34070 (HIGH), CVE-2026-40087 | ≥ 1.3.3 |
| `aiohttp` | text_generation (transitive) | 3.13.3 | Transitive | 12 HIGH | ≥ 3.14.4 |
| `urllib3` | all | 2.6.3 | Transitive (botocore/requests) | 4 HIGH | ≥ 2.8.0 |
| `psycopg2-binary` | all | 2.9.11 | Yes | `-binary` not recommended for production | `psycopg` 3 only |
| `PyMuPDF` | text_generation, data_ingestion | 1.26.7 / unpinned | data_ingestion only (unused in text_generation) | AGPL licence — review | — |
| `python-dotenv` | text_generation, data_ingestion | 1.2.1 / unpinned | No | — | Remove |
| All `data_ingestion` packages | data_ingestion | **unpinned** | — | Non-reproducible | Pin via pip-tools |
| `aws_lambda_powertools` | zip Lambdas | V2 layer | Yes | v2 superseded | V3 layer |
| `psycopg2` layer zip | zip Lambdas | unknown | Yes | Unauditable | Build in CI |

## 5. Developer & Build Dependencies

| Package | Resolved | Status | Severity | Target |
|---------|----------|--------|----------|--------|
| `eslint` | 8.57.0 | EOL | High (see R7) | 9.x |
| `eslint-plugin-react-hooks` | 4.6.2 | Behind | Low | 5.x |
| `vite` | 5.4.8 | CVEs | Low | ≥ 6.4.5 |
| `@vitejs/plugin-react` | 4.3.1 | Behind | Low | 4.4+/5.x |
| `tailwindcss` | 3.4.10 | Major behind | Low | 4.x |
| `typescript` | 5.4.5 | Behind | Low | 5.9.x |
| `jest` / `ts-jest` | 29.7.0 / 29.4.0 | Behind | Low | 30.x |
| `@types/node` (cdk) | 20.12.7 | Mismatch | Low | 24.x |
| `@types/node` (frontend) | 22.5.4 | Not needed for browser code | Low | Remove or align |
| `@babel/runtime` (transitive) | 7.25.6 | CVE-2025-27789 | Low | ≥ 7.26.10 |
| `layers/download_text_gen_dependencies.py` | — | Downloads `torch`, `open_clip_torch` — no longer used | Low | Remove |

## 6. AI Models

| Model | Where | Note | Severity |
|-------|-------|------|----------|
| `meta.llama3-70b-instruct-v1:0` | SSM default + IAM ARN (`api-gateway-stack.ts:890,1025`) | First-generation Llama 3; IAM policy hard-codes the model, so changing the SSM parameter alone will fail with AccessDenied | Medium |
| `amazon.titan-embed-text-v2:0` | SSM + IAM | Current | — |
| Llama-3 prompt tokens (`<|begin_of_text|>` …) | `chat.py:403-415` | Model-specific prompt format couples code to Llama | Low |

## 7. Deprecated APIs, Algorithms & Conventions

| Item | Location | Replacement | Severity |
|------|----------|-------------|----------|
| `url.parse()` (deprecated Node API) | `ecrImageWaiter/index.js:199` | `new URL()` | Low |
| `Math.random()` for security tokens | `instructorFunction.js:74` | `crypto.randomInt` / `randomBytes` | Medium |
| `RetentionDays.INFINITE` | `database-stack.ts:97` | Bounded retention | Low |
| `rds.force_ssl = 0`, `requireTLS: false`, `ssl: false` | `database-stack.ts`, `lib.js`, `libadmin.js` | TLS required | High (see S4) |
| AppSync auth via `API_KEY` header string literal | `sqsTrigger/src/main.py:211`, frontend `VITE_API_KEY` | IAM auth for server-to-AppSync | High (see S1) |
| `.eslintrc.cjs` legacy config | `frontend/` | `eslint.config.js` | Low |
| `var` declarations, promise chains mixed with async/await | `handleAuth.js`, `StudentChat.jsx` | Consistent async/await | Low |
