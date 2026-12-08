# Code Metrics

[← README](../README.md) · [complexity-analysis](complexity-analysis.md) · [tech-debt](tech-debt.md) · [maintenance-burden](../technical-debt/maintenance-burden.md)

Static counts produced from `git ls-files` (excluding `node_modules`, build output, VCS folders). "Decision points" is a heuristic count of `if / else if / for / while / case / catch / && / || / ?` tokens — an approximation of cyclomatic complexity.

## Table of Contents
- [Size by Area](#size-by-area)
- [Largest Files](#largest-files)
- [Function & Route Counts](#function--route-counts)
- [Quality Indicators](#quality-indicators)
- [Codebase Size Classification](#codebase-size-classification)

## Size by Area

| Area | Ext | Files | Physical lines | Non-blank | Comment lines |
|------|-----|-------|----------------|-----------|---------------|
| CDK IaC (`cdk/bin`, `cdk/lib`) | .ts | 7 | 2,642 | 2,389 | 232 |
| Zip Lambdas (`cdk/lambda`) | .js | 16 | 4,210 | 3,763 | 244 |
| Zip Lambdas (`cdk/lambda`) | .py | 9 | 1,378 | 1,182 | 61 |
| Container Lambdas | .py | 9 | 1,894 | 1,628 | 52 |
| Frontend | .jsx | 37 | 9,768 | 9,152 | 120 |
| Frontend | .js | 7 | 487 | 416 | 30 |
| Frontend | .css/.html | 3 | 101 | 88 | 1 |
| OpenAPI spec | .yaml | 1 | 4,293 | 4,285 | 0 |
| GraphQL schema | .graphql | 1 | 23 | 19 | 0 |
| Other (jest config, test, layer scripts) | .js/.ts/.py | 4 | 100 | 78 | 16 |
| **Total** | | **94** | **24,896** | **23,000** | **756** |

Language split (non-blank, excluding YAML): JavaScript/JSX ≈ 72 %, Python ≈ 15 %, TypeScript ≈ 13 %.

Comment density: ~3.3 % overall; frontend JSX ~1.3 %; CDK TS ~9.7 % (mostly section banners).

## Largest Files

| File | Lines | Decision points |
|------|-------|-----------------|
| `cdk/OpenAPI_Swagger_Definition.yaml` | 4,293 | n/a |
| `cdk/lib/api-gateway-stack.ts` | 1,770 | 27 |
| `cdk/lambda/lib/instructorFunction.js` | 1,273 | 179 |
| `cdk/lambda/lib/studentFunction.js` | 1,050 | 141 |
| `frontend/src/pages/Login.jsx` | 946 | 62 |
| `frontend/src/pages/student/StudentChat.jsx` | 746 | 68 |
| `frontend/src/pages/instructor/InstructorEditCourse.jsx` | 597 | 35 |
| `cdk/lambda/adminFunction/adminFunction.js` | 536 | 73 |
| `frontend/src/pages/instructor/InstructorHomepage.jsx` | 527 | 42 |
| `frontend/src/pages/admin/CourseDetails.jsx` | 456 | 24 |
| `frontend/src/pages/student/StudentHomepage.jsx` | 437 | 15 |
| `cdk/text_generation/src/helpers/chat.py` | 419 | 48 |
| `frontend/src/pages/admin/AdminCreateCourse.jsx` | 417 | 19 |
| `cdk/lambda/initializer/initializer.py` (dead) | 379 | 2 |
| `cdk/text_generation/src/main.py` | 377 | 31 |

## Function & Route Counts

| Item | Count |
|------|-------|
| CDK stacks | 6 |
| Lambda functions defined in CDK | 23 (22 in ApiGatewayStack + DB TriggerFunction; excludes CDK-internal helper functions) |
| Container images | 3 |
| Lambda layers | 5 (4 local + Powertools public) |
| REST operations (excl. OPTIONS) | 59 (student 16, instructor 31, admin 12) |
| Router `case` branches | 52 (student 16 incl. 1 unrouted, instructor 24, admin 12) |
| GraphQL operations | 3 (1 without resolver) |
| Python functions | 71 (+1 Pydantic class) |
| React components | ~35 (37 .jsx files incl. `main.jsx`, `Theme.jsx`) |
| DB tables (app) | 11 + `pgmigrations` + PGVector tables |
| Automated tests | 1 (empty) |

## Quality Indicators

| Indicator | Value | Assessment |
|-----------|-------|------------|
| Test-to-code ratio | ~0 | 🔴 No effective tests |
| Type safety | TS strict in CDK only; JS/JSX untyped; Python partial hints | 🟠 |
| Lint config | ESLint 8 (frontend only); no Python linting; no Prettier/Black config | 🟠 |
| Duplicate helper blocks | `get_secret`/`connect_to_db` ×7, authorizer ×3, `titleCase` ×20, CORS headers >60 | 🟠 |
| Dead code | 6 files / routes (see [maintenance-burden](../technical-debt/maintenance-burden.md)) | 🟡 |
| Unused dependencies | ~20 packages across npm/pip | 🟡 |
| Max function length | `instructorFunction.handler` ≈ 1,260 lines | 🔴 |
| Parameterized SQL | 100 % (postgres.js tagged templates, psycopg2 `%s`) | 🟢 |
| Secrets in source | None found (placeholders only in `database-stack.ts`) | 🟢 |
| Logging consistency | Mixed `print`/`logging`/Powertools/`console.log` | 🟠 |

## Codebase Size Classification
Total ≈ 24,900 physical lines, far below the 1,000,000-line threshold — **not** a large codebase; all sections are exhaustive rather than summarized.
