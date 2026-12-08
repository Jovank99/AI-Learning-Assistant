# Messaging & Event Patterns

[← README](../README.md) · [behavioral — chat-log export](../diagrams/behavioral.md#6-chat-log-export-async) · [interfaces](../reference/interfaces.md#sqs-message-contract)

## Table of Contents
- [Event Sources](#event-sources)
- [SQS FIFO — Chat-Log Export Queue](#sqs-fifo--chat-log-export-queue)
- [AppSync Notifications](#appsync-notifications)
- [S3 Event Notifications](#s3-event-notifications)
- [Cognito Triggers](#cognito-triggers)
- [CloudFormation / CDK Triggers](#cloudformation--cdk-triggers)
- [Reliability Assessment](#reliability-assessment)

## Event Sources

| Source | Event | Target | Delivery |
|--------|-------|--------|----------|
| SQS FIFO `{id}-messages-queue.fifo` | Message | `SQSTriggerDockerFunc` (batch 1) | At-least-once, ordered per `course_id` |
| AppSync `Mutation.sendNotification` | GraphQL mutation | `NotificationFunction` resolver → subscribers of `onNotify(request_id)` | Best-effort WebSocket push |
| S3 data-ingestion bucket | `ObjectCreated:*`, `ObjectRemoved:*`, `ObjectRestore:Completed` | `DataIngestLambdaDockerFunc` | Async invoke (2 retries by default) |
| Cognito | PreSignUp, PostConfirmation, PostAuthentication | Node Lambdas | Synchronous |
| CloudFormation | Custom resource Create/Update/Delete | `EcrImageWaiterFunc` | Synchronous via pre-signed URL |
| CDK Trigger | After deploy | `db_setup` | Synchronous |
| CodeStar Connections | GitHub push to `main` | CodePipeline → CodeBuild ×3 | — |

## SQS FIFO — Chat-Log Export Queue
- Defined in `api-gateway-stack.ts` (`fifo: true`, visibility timeout 300 s, `RemovalPolicy.DESTROY`).
- Producer `sqsFunction.js`: `MessageGroupId = course_id`, `MessageDeduplicationId = "{email}-{course_id}-{request_id}"`.
- Consumer `sqsTrigger/src/main.py` processes `event["Records"]`; per-record errors are logged and **swallowed**; the handler returns 200 so SQS deletes the message.
- No dead-letter queue, no `reportBatchItemFailures`, no alarm on `ApproximateAgeOfOldestMessage`.
- Resource policy allows `lambda.amazonaws.com` to `SendMessage` (service principal without source condition) in addition to the IAM grant.

## AppSync Notifications
- API `{id}-EventApi`, schema `cdk/graphql/schema.graphql`, default auth = Lambda authorizer `AuthHandler` (always allow), X-Ray on.
- Data source: `NotificationFunction` (Python) — echoes arguments.
- Publisher: `SQSTrigger.invoke_event_notification` — HTTP POST with `Authorization: "API_KEY"` literal (accepted because the Lambda authorizer ignores it), preceded by `time.sleep(1)`.
- Subscriber: `InstructorHomepage.openWebSocket` — constructs realtime URL by replacing `appsync-api` with `appsync-realtime-api`, sends `connection_init` and `start` with subscription `onNotify(request_id)`, closes after first message, then calls `DELETE /instructor/remove_completed_notification`.
- `NotificationFunction` is also exposed at REST `POST /instructor/events_notify` (unused by frontend).

## S3 Event Notifications
- CDK `S3EventSource` on the data-ingestion bucket for created/removed/restore-completed.
- Handler processes only the **first** record and always re-indexes the whole module.
- Embedding bucket receives transient page text files (written then deleted by the same invocation) — no event wiring on that bucket.

## Cognito Triggers
| Trigger | Failure semantics |
|---------|-------------------|
| PreSignUp (`preSignup.js`) | Throws → sign-up rejected with generic message |
| PostConfirmation (`addStudentOnSignUp.js`) | Returns non-event object on error → Cognito treats as invalid response |
| PostAuthentication (`adjustUserRoles.js`) | Errors swallowed; returns event |

## CloudFormation / CDK Triggers
- `EcrImageWaiter` waits up to 28 × 30 s (14 min) within a 15-min Lambda timeout, triggering CodeBuild on first miss. Responds `FAILED` on timeout.
- `TriggerFunction` (db_setup) re-executes each deploy because its description contains `new Date().toISOString()`.

## Reliability Assessment

| Concern | Status | Recommendation |
|---------|--------|----------------|
| Poison messages / failures | Lost silently | DLQ + `reportBatchItemFailures` |
| Subscriber race | Mitigated by 1 s sleep | Persist notification; UI polls `check_notifications_status` as fallback (already exists) |
| Duplicate S3 events | Idempotent via record manager | OK |
| Multi-record S3 events | Only first processed | Iterate all records |
| AppSync auth | None | IAM for publisher; Cognito for subscribers |
| Ordering | FIFO per course | OK |
| Observability | Logs only | Alarms on DLQ depth, Lambda errors |
