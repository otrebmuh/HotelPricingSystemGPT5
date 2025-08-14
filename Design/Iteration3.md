## Attribute Driven Design — Iteration 3

### Step 2: Establish Iteration Goal by Selecting Drivers

**Iteration goal (from `Design/IterationPlan.md`):** Implement price change workflow with internal publication optimized for performance.

**Selected drivers for this iteration:**
- User story: HPS-2 Change Prices (simulate and commit base/fixed rate changes; recalculate derived rates)
- Quality attributes:
  - QA-1 Performance: p95 < 100 ms for internal publication (persisted and queryable) for a single hotel/date under normal load
  - QA-8 Monitorability: capture end-to-end price publication latency metric
  - QA-6 Modifiability: clear separation of calculation rules and precedence to allow future evolution
- Constraints (contextual): CON-5 REST-only initially, CON-2 AWS Cognito (auth), CON-6 Cloud-native

Please confirm to proceed to Step 3.

### Step 3: Choose One or More Elements of the System to Refine

Selected elements to refine for HPS-2 and QA-1/QA-8:
- Domain layer: price calculation module (apply `CalculationRule` to derive prices), rounding/min/max precedence; `Price` entity lifecycle for a given hotel/date
- Application layer: `PriceChangeUseCase` (simulate, commit), orchestration for recalculation and publication (internal persistence)
- Web adapter (REST): endpoints for simulate and commit
- Persistence adapter: efficient `PriceRepository` operations (upsert by hotel/date/rate/roomType), batch writes
- Database schema/indexes: read/write paths for price by `(hotel_id, date, rate_id, room_type_id)` with covering indexes
- Performance tactics: pre-fetch rules, minimize allocations, batch persistence, optional write-through cache invalidation for query path
- Observability: timing around end-to-end publication, structured logs with correlation ids

Out of scope: CMS delivery (Iteration 5), cross-hotel bulk ops, caching for query path beyond invalidation hooks.

Please confirm to proceed to Step 4.

### Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

| Selected Design Concept | Rationale for selection | Discarded alternatives |
|---|---|---|
| Stateless Price Calculator (functional core) with ordered rule pipeline | Deterministic, fast in-memory computation; easy to unit test; supports rule precedence (rounding/min/max) (QA-1, QA-6) | Embedding calculation into JPA entities (harder to test/optimize) |
| Pre-fetch and cache calculation context per request | Single round-trip for base prices, rules, and room types minimizes DB calls (QA-1) | Re-querying per item (chatty, slower) |
| Batch upsert for `Price` (hotel/date scope) | Reduces DB round-trips; aligns with <100 ms target (QA-1) | Row-by-row inserts/updates |
| Optimistic locking with idempotent commit (idempotency key) | Safe retries under contention; avoids duplicate publication (QA-1) | No idempotency (risk of duplicates) |
| Covering composite indexes on `(hotel_id, date, rate_id, room_type_id)` | Optimizes write/read paths for price lookup and upsert (QA-1) | Non-covering or fragmented indexes |
| Time-bounded transaction for commit | Limits lock durations; improves p95 latency (QA-1) | Long-running transactions |
| Instrumentation: timers around simulate/commit and DB batch | Captures end-to-end publication latency metric (QA-8) | Post-hoc log parsing only |
| Problem Details for validation errors; explicit error codes | Clear failures; faster troubleshooting (QA-8) | Ad-hoc error messages |

Please confirm to proceed to Step 5.

### Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Instantiation decision | Rationale |
|---|---|
| Introduce `PriceChangeUseCase` with methods `simulatePriceChange` and `commitPriceChange` | Centralizes orchestration for HPS-2; aligns with hexagonal style |
| Implement `PriceCalculator` (pure function) with ordered rule pipeline and rounding/min/max precedence | Deterministic and fast; unit-testable; supports QA-1 |
| Pre-fetch context: base rate prices, hotel room types, rate definitions and rules for the hotel/date | Reduces DB calls and allocations per request (QA-1) |
| Batch upsert prices by `(hotel, date)` scope | Minimizes round-trips and transaction time (QA-1) |
| Idempotent commit with idempotency key (request id) | Safe retries under contention/failure |
| Composite unique index on `(hotel_id, date, rate_id, room_type_id)` | Ensures uniqueness and speeds lookup/upsert |
| Time-bounded transaction for commit | Reduces lock duration; improves p95 |
| Instrumentation timers around simulate/commit including DB batch duration | Captures end-to-end publication latency (QA-8) |

Allocated responsibilities:
- Domain: `PriceCalculator` applies rules deterministically; domain validates inputs and rule applicability.
- Application: `PriceChangeService` orchestrates simulate/commit, invokes calculator, performs persistence, enforces idempotency and authZ.
- Web adapter: `PriceChangeController` exposes REST endpoints; maps DTOs; returns Problem Details on validation errors.
- Persistence adapter: repositories provide batch read (context) and batch upsert for prices.

Interfaces (ports) and endpoints:
- `PriceChangeUseCase`
  - `SimulationResultDto simulatePriceChange(PriceChangeRequestDto request)`
  - `PriceChangeResultDto commitPriceChange(PriceChangeRequestDto request, String idempotencyKey)`
- REST endpoints (v1)
  - `POST /api/v1/price-changes:simulate`
  - `POST /api/v1/price-changes:commit` with `Idempotency-Key` header
- Repository ports
  - `PriceRepository`: `batchUpsert(hotelId, date, List<ComputedPrice>)`, `findByHotelAndDate(hotelId, date)`
  - Context reads via `RateRepository`, `CalculationRuleRepository`, `RoomTypeRepository`, and base `PriceRepository`

Database schema sketch additions:
- `prices(id PK, hotel_id FK, date, rate_id FK, room_type_id FK, amount_value, amount_currency, tax_inclusive, version, created_at, updated_at, UNIQUE(hotel_id, date, rate_id, room_type_id))`
- Indexes: covering index on `(hotel_id, date, rate_id, room_type_id)`; index on `(hotel_id, date)` for batch ops

Performance tactics applied:
- Pre-fetch into immutable context objects; avoid per-item allocations.
- Calculate in-memory; persist in one batch; commit within strict timeout.
- Optional write-through cache invalidation hook for query path (no cache yet).

Observability:
- Timer metric: `price_publication_latency_ms` from request receipt to persisted state.
- Log correlation id: propagate request/idempotency key in logs.

Please confirm to proceed to Step 6.

### Step 6: Record Design Decisions

Added the following decisions to `Design/Architecture.md` (Design Decisions table):
- Stateless `PriceCalculator` with rule pipeline and precedence (HPS-2, QA-1)
- Pre-fetch context and batch upsert prices (HPS-2, QA-1)
- Composite unique index on `(hotel_id, date, rate_id, room_type_id)` (HPS-2, QA-1)
- Idempotent commit with `Idempotency-Key` (HPS-2)
- Instrument simulate/commit to capture end-to-end publication latency (QA-8)

Please confirm to proceed to Step 7.

### Step 7: Analyze if Decisions Satisfy the Drivers

| Driver | Analysis result |
|---|---|
| HPS-2 Change Prices | Satisfied — Endpoints, service, calculator, sequence flows, and persistence semantics defined for simulate and commit |
| QA-1 Performance | Partially satisfied — Design includes pre-fetch, in-memory calc, batch upsert, indexes, and bounded transactions; empirical p95 verification needed in later iteration/load testing |
| QA-8 Monitorability | Satisfied — End-to-end publication latency metric and correlation id logging defined |
| QA-6 Modifiability | Satisfied — Stateless calculator and hexagonal ports support evolution of rules and protocols |

Next steps: implement load tests to validate p95 < 100 ms under normal load and tune batch sizes/indexes as required.


