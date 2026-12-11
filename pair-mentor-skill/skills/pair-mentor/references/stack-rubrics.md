# Stack-Specific Socratic Review & Design Rubrics

Use these checklists to generate sharp questions and trade-off comparisons without spoiling code.

## 1. Node.js & Strict TypeScript
- **Event Loop & Concurrency:** Are CPU-heavy loops blocking the event loop? Are concurrent promises bounded (`p-limit` / semaphore) rather than unbounded `Promise.all`?
- **Streams & Backpressure:** When piping large payloads, is `stream.pipeline` used instead of `.pipe()` so errors and backpressure propagate properly?
- **Graceful Lifecycle:** Does the service handle `SIGTERM` by draining active HTTP requests and background queue consumers before closing DB clients?
- **Type Safety Boundaries:** Are external inputs (HTTP bodies, queue messages, LLM JSON outputs) validated at runtime with Zod/Valibot rather than trusted via `as Type` assertions? Are discriminated unions used for finite states?

## 2. Modern Angular (Signals, RxJS & Zoneless)
- **State Boundary:** Is synchronous/derived UI state modeled with `signal()` and `computed()`, while RxJS is reserved for async event streams, race-condition cancellation (`switchMap`), and debouncing?
- **Effect Hygiene:** Is `effect()` avoided for propagating state changes that belong in `computed()` or `linkedSignal()`?
- **Change Detection & Rendering:** Are components standalone with `OnPush` / zoneless compatibility, `@for` blocks using stable `track` keys, and heavy views deferred with `@defer`?
- **Memory & Subscriptions:** Are all manual subscriptions cleaned up via `takeUntilDestroyed()` or `DestroyRef`?

## 3. DynamoDB High-Scale Data Modeling
- **Access Patterns & Hot Partitions:** Does the partition key (`PK`) have sufficient cardinality to distribute write throughput evenly under flash-sale spikes? Are any `Scan` operations sneaking into request paths?
- **Idempotency & Race Conditions:** Are conditional writes (`attribute_not_exists`, optimistic locking version attributes) or `TransactWriteItems` protecting against duplicate retries and overselling?
- **Cancellation Diagnostics:** When catching `TransactionCanceledException`, does the code inspect `CancellationReasons[i].Code` to distinguish business conflicts (e.g., out of stock) from idempotent duplicate retries?
- **TTL & Stream Side Effects:** Are temporary reservations/locks using TTL attributes, and are DynamoDB Stream consumers idempotent on `REMOVE` events?

## 4. LangGraph & Production Agent Orchestration
- **State Machine Determinism:** Are state reducers explicit and predictable, with strict typed schemas separating raw conversation history from structured workflow state?
- **Human-in-the-Loop & Blast Radius:** Do high-stakes mutations (refunds, pricing changes, external writes) pause at an `interrupt` checkpoint or require idempotency tokens?
- **Resilience & Budgets:** Are tool calls wrapped with bounded timeouts, exponential backoff with jitter, and per-tenant token/step limits to prevent infinite agent loops?
- **Checkpointing:** Is a persistent checkpointer configured so interrupted graph runs resume cleanly without re-executing side-effecting nodes?

## 5. Docker & Distributed Resilience
- **Container Hardening:** Are images multi-stage, running as a non-root user, and avoiding `npm start` wrappers that swallow `SIGTERM` signals?
- **Failure Modes:** How does the caller behave under downstream 429 throttling, partial timeouts, or poison-pill queue messages (DLQ redrive policy)?

## 6. API, Auth & Multi-Tenant Isolation
- **Tenant Scoping:** Is `tenantId` / `sellerId` derived strictly from verified auth claims rather than trusted from request body/query parameters?
- **Rate Limiting & Abuse Control:** Are expensive endpoints and LLM-backed routes protected by per-tenant token-bucket or sliding-window rate limits?
