# Production Integration Reference

[![CI](https://github.com/naraya07pedro-spec/production-integration-reference/actions/workflows/ci.yml/badge.svg)](https://github.com/naraya07pedro-spec/production-integration-reference/actions/workflows/ci.yml)
[![TypeScript strict](https://img.shields.io/badge/typescript-strict-blue.svg)](https://www.typescriptlang.org/)
[![Node.js 24+](https://img.shields.io/badge/node.js-24%2B-green.svg)](https://nodejs.org/)

## Hiring manager quick scan

**Role fit:** Integration Engineer · Backend/API Engineer · Automation Engineer

A runnable TypeScript/PostgreSQL integration reference focused on the failure modes that usually appear after a webhook leaves the happy path.

- Raw-byte HMAC verification before JSON parsing and server-bound event namespace
- Immutable event identity and PostgreSQL reservation before side effects
- Classified, bounded retries with stable idempotency keys
- Persisted outcomes and explicit handling of partial / ambiguous failure
- HTTP, database-concurrency and signed end-to-end checks in CI

**Dependency review:** A separate `dependency-security` CI job checks the
current lockfile for known moderate-or-higher npm advisories, validates its own
fail-closed report handling and uploads a revision-bound JSON artifact. A
passing registry audit cannot establish production security or replace human
triage of advisory reachability.

**Fastest review path:** [reliability review](docs/RELIABILITY-REVIEW.md) → [handler](src/handler.ts) → [reservation](src/idempotency.ts) → [tests](tests/)

**Verified historical CI baseline:** [main run 51713436034](https://github.com/naraya07pedro-spec/production-integration-reference/actions/runs/51713436034) for [revision 27bf2d4](https://github.com/naraya07pedro-spec/production-integration-reference/commit/27bf2d4ea57302e1995c329fd08e3a39da032429) passed `integration`, `reviewer-smoke`, and `dependency-security`. This is revision-specific synthetic test evidence, not live external-provider delivery. The downloadable reviewer report has a 14-day retention period; check current CI for later revisions.


A runnable **TypeScript + PostgreSQL integration reference** for technical review.
It demonstrates signed webhook intake, atomic reservation before HTTP side effects,
classified retries, and persisted outcomes. **Reference/demo code; no client or production-use claim.**

**Operational n8n evidence:** [reviewer-first execution, routing, sendability, and failure evidence](docs/operational-evidence/README.md).

**Historical workflow source:** [VAREVANT n8n engineering pack](https://github.com/naraya07pedro-spec/varevant.com/tree/main/n8n) — sanitized operational JSON, extracted Code-node controls and offline tests. Its export is a separate historical revision; these screenshots do not establish its runtime execution.

**Review order:** [handler](src/handler.ts) → [PostgreSQL reservation](src/idempotency.ts) →
[tests](tests/) → [CI](https://github.com/naraya07pedro-spec/production-integration-reference/actions/workflows/ci.yml) →
[operational n8n evidence](docs/operational-evidence/README.md) → [historical evidence notes](docs/evidence/README.md) → [inactive synthetic n8n JSON](n8n/workflow.sanitized.json) →
[debugging case](docs/debugging-case.md).

**Reliability review in 30 seconds:** [HMAC, immutable identity, PostgreSQL contention, retries and partial commits](docs/RELIABILITY-REVIEW.md). Includes the exact source/test path and the controlled persistence-failure case.

**Signed ingress review:** [Loopback HTTP negative cases](https://github.com/naraya07pedro-spec/production-integration-reference/blob/c0910506382ea625f7e37dcfc97df24e17e92662/tests/server.test.ts#L7-L24) reject invalid/old signatures, malformed JSON, invalid input and an oversized body with zero downstream sends. [Source namespace and replay cases](https://github.com/naraya07pedro-spec/production-integration-reference/blob/c0910506382ea625f7e37dcfc97df24e17e92662/tests/server.test.ts#L26-L60) reject a validly signed event with a mismatched source, keep the existing reservation count unchanged, and deduplicate an authorized replay despite an email change; unsafe source configuration also fails at startup. These memory-store HTTP fixtures passed [28 December integration CI](https://github.com/naraya07pedro-spec/production-integration-reference/actions/runs/52192052804/job/161393838716). They test the local ingress boundary, not real multi-tenant provider authorization or production delivery.

## Reproduce the failure-path demo in a clean checkout

**Preferred one-command reviewer path:** Node.js 24+, npm, and a **local** Docker Engine/Docker Desktop context (including Windows PowerShell). It never uses a pre-existing database or external provider token.

```sh
npm run reviewer:smoke
```

`reviewer:smoke` refuses configured `DATABASE_URL`/`TEST_DATABASE_URL` or a remote Docker context, creates a uniquely named PostgreSQL 17 container whose port is bound to `127.0.0.1` on an automatically selected host port, waits for readiness, runs `npm ci`, type checking, unit/HTTP tests, PostgreSQL concurrency tests and the signed synthetic end-to-end demo, then removes only that new container even if a check fails. The script writes a **non-secret** `artifacts/reviewer-smoke.json` execution record. It may reinstall repo dependencies through `npm ci`; run from a disposable clone if you have uncommitted node_modules modifications.

Run `npm run test:reviewer` separately if you want to inspect the review script's guard tests. CI's dedicated `reviewer-smoke` job runs both the guard tests and the smoke script from the PR's exact head and preserves the report as an artifact. A CI pass verifies only the synthetic local environment, not any external delivery or production DB safety.

### Manual fallback / separate commands


Node.js 24+:

```sh
npm ci
npm run typecheck
npm test
```

Unit and loopback HTTP tests need no credentials or database.
For real database concurrency tests and the signed end-to-end demo, use a **disposable** PostgreSQL database:

```sh
docker run --rm --name integration-reference-db -e POSTGRES_USER=reference -e POSTGRES_PASSWORD=local-demo-only -e POSTGRES_DB=reference_test -p 127.0.0.1:5432:5432 -d postgres:17
# Wait until: docker exec integration-reference-db pg_isready -U reference -d reference_test
export TEST_DATABASE_URL=postgresql://reference:local-demo-only@localhost:5432/reference_test
npm run test:db
npm run demo
docker stop integration-reference-db
```

PowerShell: use `$env:TEST_DATABASE_URL = 'postgresql://reference:local-demo-only@localhost:5432/reference_test'`.
These commands use explicitly synthetic, local-only database credentials.
Tests/demo create and drop their own randomly named schema; never point them at production.

## Architecture

```mermaid
flowchart LR
  A[Signed event / n8n demo] --> B[Verify raw-byte HMAC]
  B --> C[Normalize and validate]
  C --> D[Postgres unique reservation]
  D -->|existing key| E[Return stored state]
  D -->|acquired| F[HTTP request with stable idempotency key]
  F -->|408 / 429 / 5xx / transport| G[Bounded backoff + jitter]
  G --> F
  F -->|acknowledged success| H[Persist SENT]
  F -->|exception: outcome unknown| I[Keep RESERVED; manual provider reconciliation]
  I -->|confirmed negative outcome only| J[Operator finalizes FAILED]
```

## Decisions and failure model

| Decision / failure | Behavior and limit |
| --- | --- |
| HMAC | SHA-256 over timestamp + exact body bytes; 300-second freshness window; timing-safe comparison before JSON parsing. |
| Invalid input | 400 malformed JSON, 401 invalid signature, 413 over 64 KiB, 422 invalid fields/region. |
| Event identity | Hash of **server-configured** trusted source + immutable event ID; email changes do not evade deduplication. Signed payload source must match `TRUSTED_SOURCE` or intake returns 422 before reservation and downstream effects. |
| Concurrent replay | Unique SQL constraint and atomic INSERT decide one winner before sending. CI exercises 12 contenders. |
| Transient failure | 408, 429, 500–599 and fetch transport/timeout failures: 3 attempts by default, at most 5; capped exponential delay plus jitter. For HTTP 429/503, valid `Retry-After` seconds or HTTP-date is honored up to 30 seconds. A longer hint **prevents automatic retry**, rather than sending early. |
| Permanent error | Other HTTP statuses, invalid success JSON, and application errors are not blindly retried. |
| Provider success contract | HTTP 204 may omit a response ID. Other successful JSON responses must contain a nonempty string `id`; malformed success is rejected rather than persisted as SENT. |
| State | SENT after an acknowledged success. A downstream exception leaves RESERVED (including HTTP 4xx/5xx, timeout, and malformed success), preventing silent replay. FAILED requires an operator's provider-confirmed negative outcome; all retained keys block duplicates. |
| Ambiguous delivery | A timeout, non-2xx error, or invalid success response is not independent evidence that the provider never wrote data. The provider **must honor Idempotency-Key** for safe retries; after exhausted attempts, manual authoritative reconciliation is required. |
| Crash / failed success-write | RESERVED remains blocked pending manual reconciliation; no automatic lease takeover. |
| Replay horizon | Existing event keys block repeated side effects while rows are retained. An unseen signed event must be at most 300 seconds old; a valid replay inside the window is still subject to event-key deduplication. |

This is **not exactly-once delivery**. A downstream exception retains RESERVED instead of assuming failure; only an independently verified provider rejection may be manually finalized as FAILED. Failed/RESERVED events require reconciliation with the provider before any manual retry. Do not delete a reservation merely to unblock processing. A duplicate response reports stored state; it does not certify successful delivery. Distributed rate limiting, queueing, credential rotation, retention policy, and deployment authentication are outside this reference. An over-budget `Retry-After` fails closed as a terminal local failure and must be assessed during provider reconciliation; this reference does not schedule delayed resume or claim provider-enforced exactly-once delivery.

## Read-only reconciliation triage

A thrown send or lost provider acknowledgment retains `RESERVED` until an operator verifies the external effect. To **find candidates** older than 15 minutes, use an authorized database role with SELECT permissions:

```sh
DATABASE_URL='postgresql://...' npm run reconcile:report -- --older-than-minutes 15 --limit 50
```

PowerShell: set `$env:DATABASE_URL` to an **existing authorized connection string**, then run `npm run reconcile:report -- --older-than-minutes 15 --limit 50`. The command uses a PostgreSQL **READ ONLY transaction**. It does not update events, retry requests, call a provider or claim reconciliation has occurred. Defaults: 15 minutes, max 100 rows, masked event-hash prefixes. `--full-keys` explicitly prints complete stable hashes for an operator with authorization; keep those results private and never attach the report to a public CI artifact. A hash is still a linkable pseudonymous identifier.

A stale `RESERVED` row may still represent a slow in-flight request, not a failed delivery. Before making **any** state change or manual replay, verify the provider's authoritative event status and the expected idempotency semantics; keep a separate access-controlled decision record. This tool intentionally does **not** implement the provider lookup, approvals, manual state mutation, or automatic recovery. Tests use a disposable PostgreSQL schema and verify the report leaves state unchanged.

**Reviewer evidence:** [read-only triage assertions](https://github.com/naraya07pedro-spec/production-integration-reference/blob/b2ff6c5442e79f710c974e3f27e06467db8be3a0/tests/db/postgres.test.ts#L50-L73) verify that only the aged RESERVED candidate appears, excluding recent and finalized rows, and that the selected row remains RESERVED. [Late-acknowledgment assertions](https://github.com/naraya07pedro-spec/production-integration-reference/blob/b2ff6c5442e79f710c974e3f27e06467db8be3a0/tests/db/postgres.test.ts#L92-L100) verify that a locally finalized FAILED record rejects a late attempt to mark it SENT. Both assertions ran in the [27 December integration CI job](https://github.com/naraya07pedro-spec/production-integration-reference/actions/runs/52170524160/job/161324361798), whose PostgreSQL test passed without skips. They exercise synthetic data; the test's direct SQL finalization is a simulation, not an operator approval procedure.

## Inspect or run the service

- [SQL migration](db/001_init.sql), [retry policy](src/retry.ts), [HMAC](src/webhook.ts), [server](src/server.ts)
- [Database test](tests/db/postgres.test.ts), [HTTP tests](tests/http-client.test.ts)
- [Sanitized n8n workflow](n8n/workflow.sanitized.json) and [import/setup boundary](n8n/README.md)
- [Historical debugging case](docs/debugging-case.md) and [metrics collection plan](docs/instrumentation-plan.md)

For a separately configured service, apply `db/001_init.sql` with `psql "$DATABASE_URL" -f db/001_init.sql`,
then set `DATABASE_URL`, `WEBHOOK_SECRET`, `DOWNSTREAM_URL`, `DOWNSTREAM_TOKEN`, and `TRUSTED_SOURCE` (for example `demo`) and run `npm start`. The source must be a lowercase slug of 1-100 characters (letters, digits, underscores, hyphens; cannot be `unknown`). A validly signed body claiming a **different** source is rejected before any reservation or side effect. **Breaking deployment requirement:** old launch configurations without `TRUSTED_SOURCE` now fail closed. Use a distinct signer/service configuration for each independently trusted source; a shared webhook secret is not a multi-tenant authorization system.
`POST /events/lead` requires `x-webhook-timestamp` (10-digit Unix seconds) and `x-webhook-signature` (hex SHA-256 HMAC of `timestamp + "." + raw_request_body`). Requests outside a 300-second window are rejected. **Breaking protocol change:** senders must update their signer and maintain reasonably synchronized clocks.
See [scripts/demo.ts](scripts/demo.ts) for a working signed caller and mock receiver.
Use HTTPS outside localhost. Never commit environment files.

## Evidence boundary

Derived from [VAREVANT source at 78acd16](https://github.com/naraya07pedro-spec/varevant.com/tree/78acd16377bab53a1495fe53abe00a0951a4cf29/examples/production-integration-reference), then hardened independently.
The public CI history is the authority for executed checks, not the existence of a workflow file.
Local/CI fixtures are synthetic. No production execution counts, uptime, business outcomes, runtime validation of the synthetic n8n demo, or accepted upstream contributions are claimed.
[Operational n8n evidence](docs/operational-evidence/README.md) provides the reviewer-first index; [historical evidence notes](docs/evidence/README.md) preserve source-integrity and boundary details.

Logs use fixed event names and categories; no payloads, tokens, URLs, provider messages, or external IDs.
The database deliberately stores the normalized payload: real deployments need restricted DB access and a retention policy.
