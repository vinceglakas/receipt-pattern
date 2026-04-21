---
name: receipt-pattern
description: "Writes structured JSON receipts after agent sessions that include file writes, API mutations, database changes, deployments, or shell commands with side effects. Validates receipts against receipt-schema.json with support for anomaly tracking and rollback eligibility. Use when writing files, calling mutating APIs, modifying databases, deploying infrastructure, sending emails or notifications, or executing shell commands with side effects."
---

# Receipt Pattern

Write a structured JSON receipt after every session that includes significant actions.

## Trigger Conditions

Write a receipt when the session includes ANY of:
- File writes, deletions, or renames
- API calls that mutate state (POST, PUT, DELETE, PATCH)
- Database writes or schema changes
- Sending emails, messages, or notifications
- Deployments or infrastructure changes
- Shell commands with side effects

Skip receipts for read-only operations (file reads, GET requests, db queries, linting, grepping).

## Workflow

### 1. Check Prior Receipts at Session Start

```bash
ls receipts/ 2>/dev/null | tail -5
```

Read the most recent receipt for session continuity.

### 2. Track Actions During Session

For each significant action, record:
- `sequence`: execution order starting at 1
- `type`: `file:write`, `file:delete`, `api:call`, `db:write`, `email:send`, `deploy`, or `shell:exec`
- `target`: file path, URL, table name
- `summary`: plain English — "Wrote 142 lines to src/index.ts" not "fs.writeFileSync called"
- `status`: `success`, `failed`, or `anomaly`
- `isRollbackEligible`: `true` for file writes/deletes (restorable from git), `false` for sent emails, API calls, deployments
- `durationMs` and `timestamp` (ISO 8601)

Flag anomalies when anything unexpected occurs (file already existed, non-200 API response, retries needed).

### 3. Write Receipt as Final Session Action

Save to `receipts/YYYY-MM-DD-HH-MM-SS-[action-type].json`. Create the `receipts/` directory if needed.

```json
{
  "id": "rcpt_1709641200_a3f8b2",
  "agentId": "claude-code",
  "sessionId": "sess_20260305_143200",
  "timestamp": "2026-03-05T14:35:22.847Z",
  "trigger": "manual",
  "status": "completed",
  "durationMs": 12847,
  "actions": [{
    "sequence": 1,
    "type": "file:write",
    "target": "src/auth/middleware.ts",
    "summary": "Added rate limiting middleware — 100 req/min per IP",
    "status": "success",
    "isRollbackEligible": true,
    "durationMs": 340,
    "timestamp": "2026-03-05T14:35:10.102Z"
  }],
  "anomalies": [],
  "rollbackAvailable": false,
  "sdkVersion": "receipt-pattern/1.0.0"
}
```

Set `rollbackAvailable: true` only when ALL actions are rollback-eligible. See [receipt-schema.json](receipt-schema.json) for the full validation schema.

### 4. Report Receipt Path

Mention the receipt file path in the final session message.

## Examples

See [examples/](examples/) for complete implementations:
- [receipt.example.json](examples/receipt.example.json) — sample multi-action receipt
- [typescript-example.ts](examples/typescript-example.ts) — TypeScript receipt writer
- [python-example.py](examples/python-example.py) — Python receipt writer
- [audit-example.ts](examples/audit-example.ts) — audit trail implementation
- [rollback-example.ts](examples/rollback-example.ts) — rollback pattern
