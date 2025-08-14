## Attribute Driven Design — Iteration 5

### Step 2: Establish Iteration Goal by Selecting Drivers

**Iteration goal (from `Design/IterationPlan.md`):** Integrate with the Channel Management System (CMS) for price publication reliability in the MVP.

**Selected drivers for this iteration:**
- User story: HPS-2 (CMS integration required for MVP) — publish committed price changes to CMS
- Quality attributes:
  - QA-2 Reliability: eventual delivery with retries and DLQ; no maximum time-to-delivery defined
  - QA-8 Monitorability: delivery success metrics, retry counts, DLQ depth, and end-to-end publication latency correlation
- Constraints (contextual): CON-5 REST-only for MVP (use CMS REST endpoint); CON-2 AWS (use managed services where applicable); CON-6 cloud-native

Please confirm to proceed to Step 3.

### Step 3: Choose One or More Elements of the System to Refine

Selected elements to refine for HPS-2 CMS integration (QA-2, QA-8):
- Application layer: publication workflow extension in `PriceChangeUseCase.commitPriceChange` to enqueue publication work after internal persistence
- Integration adapter: `CmsClient` (REST) with idempotent POST semantics and request signing/auth as required by CMS
- Reliability mechanism: transactional outbox (DB table) to record publication intents within the same transaction as price commit
- Publisher service: background worker to read outbox, publish to CMS via `CmsClient`, and mark outcomes
- Retry and DLQ: use Amazon SQS queue (primary) with configured DLQ for failed deliveries after max retries; outbox consumer enqueues to SQS
- Deduplication/idempotency: idempotency key per publication unit (hotel/date or finer) propagated to CMS to avoid duplicate effects
- Observability: metrics for publish success rate, retry counts, DLQ depth; logs correlate commit id with CMS delivery
- Configuration: tunables for batch sizes, backoff strategy, and max attempts in Parameter Store

Out of scope: non-REST CMS protocols, cross-region replication strategies.

Please confirm to proceed to Step 4.

### Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

| Selected Design Concept | Rationale for selection | Discarded alternatives |
|---|---|---|
| Transactional Outbox pattern | Ensures publication intent is recorded atomically with price commit (QA-2) | Best-effort async without outbox (risk of lost updates) |
| Asynchronous delivery via Amazon SQS with DLQ | Managed reliable queueing with retries and DLQ (QA-2) | In-process retry only; direct sync calls in commit path |
| Idempotent CMS calls with Idempotency-Key | Safe retries and deduplication at CMS boundary (QA-2) | Non-idempotent POSTs leading to duplicates |
| Exponential backoff + jitter retry policy | Reduces contention and avoids retry storms (QA-2) | Fixed-interval retries |
| Circuit breaker and timeout in `CmsClient` | Prevents cascading failures; fast-fail during incidents (QA-2) | Unbounded timeouts |
| Minimal payload (hotel, date, prices snapshot) | Reduces payload size and serialization cost (QA-1 support) | Verbose event history per item |
| Configurable auth (e.g., OAuth2 client credentials or HMAC) | Adapts to CMS requirements within REST-only constraint | Custom ad-hoc auth without rotation |
| Observability: delivery metrics (success, retries, DLQ depth) | Enables reliability monitoring (QA-8) | Logs-only visibility |
| Outbox polling worker (initial) | Simple to implement and operate for MVP | CDC/Debezium streaming (more setup) |

Please confirm to proceed to Step 5.

### Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Instantiation decision | Rationale |
|---|---|
| Extend `commitPriceChange` to write a row in `price_publication_outbox` within the same DB transaction | Guarantees no lost publications (QA-2) |
| Create `CmsClient` REST adapter with idempotent POST and auth | Reliable boundary to CMS (QA-2) |
| Add background `OutboxWorker` that reads pending outbox rows and enqueues SQS messages | Decouples DB from external call; resilient retries |
| Use SQS standard queue with DLQ and redrive policy | Managed retries and isolation for poison messages |
| Add `Publisher` consumer that pulls from SQS and invokes `CmsClient` with backoff+jitter and circuit breaker | Robust delivery under failure modes |
| Propagate `idempotencyKey` (commit id) to CMS | Avoids duplicate effects on retries |
| Metrics for success, retry, and DLQ counts; log correlation with commit id | Operability (QA-8) |

Allocated responsibilities:
- Application (`PriceChangeService`): persist prices and enqueue publication intent (outbox) atomically.
- OutboxWorker: poll outbox, enqueue SQS messages, mark outbox state accordingly.
- Publisher: consume SQS, call `CmsClient`, handle retries and mark completion/failure; move to DLQ after max attempts.
- CmsClient: perform REST POSTs with idempotency and auth; implement timeouts and circuit breaker.
- Repositories: `OutboxRepository` for CRUD on outbox rows; `PriceRepository` already defined.

Interfaces (ports) and contracts:
- `OutboxRepository`
  - `save(OutboxRecord)` within commit transaction
  - `findPending(batchSize)`
  - `markEnqueued(id)` / `markCompleted(id)` / `markFailed(id, reason)` / `incrementAttempts(id)`
- `OutboxEnqueuer`
  - `enqueue(OutboxRecord)` → SQS message id
- `CmsClient`
  - `publishPrices(hotelId, date, payload, idempotencyKey): CmsResponse`
  - `healthCheck(): boolean`

REST to CMS (example):
- `POST /cms/api/v1/hotels/{hotelId}/prices/{date}` with payload: prices snapshot; headers: `Idempotency-Key` and auth

Database schema (new):
- `price_publication_outbox(id PK, hotel_id, date, payload JSONB, idempotency_key, status, attempts, next_attempt_at, created_at, updated_at)`
  - Indexes: `(status, next_attempt_at)`, `(hotel_id, date)`

Messaging:
- SQS queue: `hps-price-publication` with DLQ `hps-price-publication-dlq`
  - Redrive policy: maxReceiveCount configurable (e.g., 10)

Observability:
- Metrics: `cms_publish_success_total`, `cms_publish_retry_total`, `cms_publish_dlq_total`
- Logs include commit id and idempotency key for correlation

Please confirm to proceed to Step 6.

### Step 6: Sketch Views and Record Design Decisions

Updates applied to `Design/Architecture.md`:
- Added QA-2 sequence diagram for reliable CMS publication using transactional outbox + SQS + DLQ and description.
- Recorded design decisions for outbox, SQS with DLQ, idempotent CMS calls with backoff+jitter.

Please confirm to proceed to Step 7.

### Step 7: Analyze if Decisions Satisfy the Drivers

| Driver | Analysis result |
|---|---|
| HPS-2 (CMS integration) | Satisfied — Publication pipeline and interfaces defined within MVP scope (REST) |
| QA-2 Reliability | Satisfied — Transactional outbox, SQS with DLQ, retries with backoff+jitter, idempotent CMS publish |
| QA-8 Monitorability | Satisfied — Delivery metrics and correlation logging specified |

Next steps: finalize CMS contract (payload/auth), configure SQS/DLQ policies, and implement operational runbooks for DLQ handling.


