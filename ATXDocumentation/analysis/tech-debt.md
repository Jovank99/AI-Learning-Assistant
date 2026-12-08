# Technical Debt Assessment (Comprehensive)

[← README](../README.md) · [Root report](../technical-debt-report.md) · [technical-debt/summary](../technical-debt/summary.md) · [remediation-plan](../technical-debt/remediation-plan.md)

This document consolidates debt across all dimensions and scores it qualitatively. Detailed item lists live in the `technical-debt/` folder; this file explains the **why** and **interactions** between items.

## Table of Contents
- [Debt Dimensions](#debt-dimensions)
- [1. Platform & Runtime Debt](#1-platform--runtime-debt)
- [2. Dependency Debt](#2-dependency-debt)
- [3. Security Debt](#3-security-debt)
- [4. Design & Architecture Debt](#4-design--architecture-debt)
- [5. Code Debt](#5-code-debt)
- [6. Test Debt](#6-test-debt)
- [7. Operational Debt](#7-operational-debt)
- [8. Documentation Debt](#8-documentation-debt)
- [Debt Interactions](#debt-interactions)
- [Standards Compliance](#standards-compliance)

## Debt Dimensions

| Dimension | Level | Primary drivers |
|-----------|-------|-----------------|
| Platform / runtime | 🔴 High | AWS SDK JS v2 (EOL), Node 22 Lambdas, Powertools v2, ESLint 8 |
| Dependencies | 🟠 Medium | CVEs in pillow/axios/aiohttp/urllib3/langchain-core/cdk-lib; unpinned image; ~20 unused packages |
| Security | 🔴 High | AppSync auth bypass, client-trusted grading, IDOR, no DB TLS |
| Design / architecture | 🟠 Medium | God-function routers, dual sources of truth, runtime-created infra |
| Code | 🟡 Low | Duplication, dead code, error-path bugs |
| Tests | 🔴 High | Effectively none |
| Operations | 🟡 Low | No alarms, unbounded logs, non-reproducible images |
| Documentation | 🟢 Low | `docs/` is extensive; drift exists (e.g., `initializer.py` references) |

## 1. Platform & Runtime Debt
- **AWS SDK for JavaScript v2** is end-of-support. Here it is removable rather than migratable: the frontend only references it from dead code, and the CDK project does not import it.
- **Lambda Node.js 22**: two functions + one layer lag the Node 24 baseline used everywhere else; aligning removes a second runtime from the support matrix.
- **Powertools for AWS Lambda (Python) v2**: pinned public layer version 78; v3 is the supported line.
- **Python 3.12** (zip and container) is supported; plan the next hop proactively.
- **PostgreSQL 16** supported; `allowMajorVersionUpgrade: false`.
- **Alpha CDK modules**: `aws-appsync-alpha` is dead weight; `aws-amplify-alpha` version skew risks synth incompatibilities on future `aws-cdk-lib` bumps.

## 2. Dependency Debt
- Resolved-version CVE scan **FAILS** (169 findings; CRITICAL in Pillow). Most vulnerable packages are **unused** (Pillow/PyPDF2/numpy in sqsTrigger, axios in frontend) — removal is the cheapest fix.
- `data_ingestion` installs whatever is latest at build time; combined with `dnf update -y`, images are non-reproducible and may break silently.
- Layer zips cannot be audited; versions unknown.
- Phantom `uuid` dependency could disappear on any transitive update.

## 3. Security Debt
Ranked by exploitability:
1. **Client-trusted competency** (S2) — trivial for any student; undermines the platform's core metric.
2. **AppSync always-allow** (S1) — public GraphQL endpoint can broadcast fake notifications to any `request_id` subscriber.
3. **IDOR** (S3) — requires knowing UUIDs; course IDs are visible to enrolled users and appear in URLs; session IDs are less exposed.
4. **No DB TLS** (S4) — requires VPC foothold.
5. Supporting issues: master DB credential in ingestion, wildcard IAM on secrets, PII/token logging, weak PRNG for access codes.

Full CWE mapping: [security-patterns.md](security-patterns.md#findings-cwe-mapped).

## 4. Design & Architecture Debt
- **Router Lambdas** couple 52 routes into three deployables; a defect or cold-start in one route affects all.
- **Shared `lambda/lib` asset** deploys seven unrelated functions together.
- **Dual stores** (DynamoDB ⇄ RDS messages; Cognito ⇄ RDS roles) without transactional coordination.
- **OLTP + vector search on one `t3.micro`** instance.
- **Runtime-created DynamoDB table** with a global, unprefixed name → multi-stack collisions and IaC drift.
- **Front-end orchestrated workflows**: the chat turn and module deletion are orchestrated by the browser across multiple API calls; failures mid-way leave inconsistent state.
- **Chat-log export** depends on browser subscribing before the mutation (hence `time.sleep(1)`).

## 5. Code Debt
- Duplication (see [complexity-analysis — duplication map](complexity-analysis.md#duplication-map)).
- Dead code: 2 Python Lambdas, 4 frontend modules, 1 route, 1 layer script, 1 Pydantic model, 2 helper functions.
- Known defects on error paths (see [maintenance-burden §6](../technical-debt/maintenance-burden.md#6-known-defects-on-error-paths)).
- Inconsistent HTTP semantics: unsupported routes → 400; errors return plain strings in some routes and JSON in others; 401 used for authorization failures.
- Magic strings for roles/engagement types/model IDs.

## 6. Test Debt
No meaningful automated tests exist. This multiplies the risk of every other remediation item, so a baseline suite (contract tests for the OpenAPI routes, unit tests for `get_llm_output`, `adjustUserRoles`, `parse_s3_file_path`, authorizers, and CDK snapshot/assertion tests) should precede structural refactors. See [test-specifications](../migration/test-specifications.md).

## 7. Operational Debt
- No CloudWatch alarms (Lambda errors, API 5xx, RDS CPU/credits, SQS age, Bedrock throttles).
- No DLQ for SQS consumer; failed exports are lost.
- Log retention unbounded; API data trace enabled.
- Container deployments happen outside CloudFormation (`update-function-code` to `:latest`) — drift between stack and running code; rollbacks are manual.
- Hard-coded Region/AZ values in existing-VPC path.

## 8. Documentation Debt
- `docs/` contains thorough deployment, security and user guides; some references describe the superseded `initializer.py` flow.
- No ADRs; no API changelog; OpenAPI descriptions exist but parameters are partly undocumented.

## Debt Interactions

```
No tests ─────────────► raises risk of ─► Router refactor, LangChain upgrade, React/MUI upgrades
Router god-functions ─► make it hard to ─► add ownership checks (S3) consistently
Dual sources of truth ► complicate ─────► server-side scoring fix (S2)
Unused deps ──────────► inflate ────────► CVE surface (D1, D2, D14)
Opaque layers ────────► block ──────────► Node 24 alignment for db_setup (R3)
```

## Standards Compliance

| Standard / convention | Status |
|-----------------------|--------|
| AWS Well-Architected — Security (encryption in transit, least privilege) | Partially met (no DB TLS; wildcard IAM) |
| AWS Well-Architected — Reliability (DLQs, alarms, retries) | Partially met |
| OWASP API Top 10 — API1 Broken Object Level Authorization | **Not met** (S3) |
| OWASP API Top 10 — API2 Broken Authentication | Partially met (AppSync S1) |
| OWASP API Top 10 — API8 Security Misconfiguration | Partially met (CORS *, data trace) |
| JavaScript style (ESLint) | Frontend only; backend JS unlinted |
| Python style (PEP 8) | Mostly followed; no linter configured; mixed `print`/`logging` |
| TypeScript strict | Enabled in CDK |
| Semantic versioning hygiene | Mixed caret ranges, exact alpha pins, unpinned Python image |
