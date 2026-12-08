# Technical Debt Summary

[← README](../README.md) · [Root report](../technical-debt-report.md) · [outdated-components](outdated-components.md) · [maintenance-burden](maintenance-burden.md) · [remediation-plan](remediation-plan.md)

## Table of Contents
- [Overview](#overview)
- [Findings by Category](#findings-by-category)
- [Findings by Component](#findings-by-component)
- [Risk Heat Map](#risk-heat-map)

## Overview
Findings are ordered by the fixed priority: **(1) EOL/deprecated runtimes & frameworks → (2) outdated dependencies → (3) code quality, security & architecture.** Severity uses High / Medium / Low only. IDs (R*, D*, S*, A*) match the [root report](../technical-debt-report.md).

| Severity | Count | Categories |
|----------|-------|------------|
| 🔴 High | 14 | 10 runtime/framework (R1–R10), 4 exploitable security defects (S1–S4) |
| 🟠 Medium | 18 | 2 framework (R11–R12), 9 production dependencies (D1–D9), 7 code/security (S5–S11) |
| 🟡 Low | 15 | 1 type-def (R13), 5 dev/unused dependencies (D10–D14), 9 architecture/quality (A1–A9) |

## Findings by Category

### 1. Runtimes & Frameworks
| ID | Severity | Item | Detail |
|----|----------|------|--------|
| R1 | High | AWS SDK JS v2 (frontend) | End-of-support; only dead code uses it |
| R2 | High | AWS SDK JS v2 (cdk) | Declared, unused |
| R3 | High | Lambda Node.js 22 | 2 functions + 1 layer |
| R4 | High | Powertools Python v2 layer | Superseded by v3 |
| R5 | High | `@aws-cdk/aws-appsync-alpha` | Unused, graduated to stable long ago |
| R6 | High | `@aws-cdk/aws-amplify-alpha` | Version mismatch vs `aws-cdk-lib` |
| R7 | High | ESLint 8 | End-of-life |
| R8 | High | PyPDF2 | Deprecated project |
| R9 | High | react-beautiful-dnd | Archived project |
| R10 | High | langchain-classic chains | Legacy API surface |
| R11 | Medium | React 18 / MUI 5 / Router 6 / Vite 5 / Tailwind 3 | Major versions behind |
| R12 | Medium | Bedrock Llama 3 70B (v1) | Older-generation model |
| R13 | Low | `@types/node` 20 in CDK | Mismatch with Node 24 runtime |

### 2. Dependencies
| ID | Severity | Item |
|----|----------|------|
| D1 | Medium | Pillow 12.1.0 (CRITICAL CVEs) |
| D2 | Medium | axios 1.7.7 (HIGH CVEs; unused) |
| D3 | Medium | aws-cdk-lib 2.236.0 (HIGH CVEs) |
| D4 | Medium | langchain-core 1.2.9 (HIGH CVEs) |
| D5 | Medium | aiohttp 3.13.3 (HIGH CVEs) |
| D6 | Medium | urllib3 2.6.3 (HIGH CVEs) |
| D7 | Medium | Unpinned `data_ingestion/requirements.txt` |
| D8 | Medium | Opaque committed layer zips |
| D9 | Medium | Undeclared `uuid` dependency |
| D10 | Low | Vite 5.4.8 dev-server CVEs |
| D11 | Low | @babel/runtime 7.25.6 |
| D12 | Low | 10 unused frontend packages |
| D13 | Low | 4 unused CDK/root packages |
| D14 | Low | 5 unused sqsTrigger Python packages |

### 3. Code Quality, Security & Architecture
| ID | Severity | Item |
|----|----------|------|
| S1 | High | AppSync always-allow authorizer |
| S2 | High | Client-trusted competency verdict |
| S3 | High | IDOR on course/module/session IDs |
| S4 | High | DB TLS disabled |
| S5 | Medium | Mutable module-level authorizer response; broad resource |
| S6 | Medium | `Math.random()` access codes |
| S7 | Medium | Ingestion uses RDS master credentials |
| S8 | Medium | Data trace + full-event logging (PII/token) |
| S9 | Medium | Admin route error-path bugs |
| S10 | Medium | Unbounded LLM retry loop |
| S11 | Medium | Textract without IAM permission |
| A1 | Low | Monolithic router Lambdas |
| A2 | Low | Duplicated helpers |
| A3 | Low | Full re-index per upload |
| A4 | Low | Runtime-created DynamoDB table |
| A5 | Low | N+1 queries |
| A6 | Low | Dead code |
| A7 | Low | Broken OpenAPI validator config |
| A8 | Low | No tests |
| A9 | Low | CORS `*`, infinite log retention |

## Findings by Component

| Component | IDs |
|-----------|-----|
| `frontend/` | R1, R7, R9, R11, D2, D9, D10, D11, D12, A6 |
| `cdk/lib/*.ts` | R2, R3, R4, R5, R6, R12, R13, D3, D13, S4, S7, S8, S11, A4, A9 |
| `cdk/lambda/lib/*.js` | S2, S3, S6, A1, A5, A6 |
| `cdk/lambda/*Authorizer*` | S5, S8 |
| `cdk/lambda/lib/appsync.js` | S1 |
| `cdk/lambda/adminFunction` | S9, A1 |
| `cdk/text_generation` | R10, D4, D5, D6, S3, S10, A4 |
| `cdk/data_ingestion` | D1, D7, S7, S11, A3 |
| `cdk/sqsTrigger` | R8, D1, D14 |
| `cdk/lambda/*.py` | R4, S3, A2 |
| `cdk/layers` | D8 |
| `cdk/OpenAPI_Swagger_Definition.yaml` | A7 |
| `cdk/test` | A8 |

## Risk Heat Map

```
              Likelihood of impact →
              Low            Medium              High
Impact  High  R12            R3, R4, D3, S4      S1, S2, S3, R1
  ↓     Med   R13, A7        R6, R10, D4-D8, S5  S7, S8, S9, S10, S11, D1
        Low   A6, D12-D14    R11, A3-A5, A9      A1, A2, A8, R7
```
