## Attribute Driven Design — Iteration 4

### Step 2: Establish Iteration Goal by Selecting Drivers

**Iteration goal (from `Design/IterationPlan.md`):** Provide price query API with availability and scalability focus.

**Selected drivers for this iteration:**
- User story: HPS-3 Query Prices (read API/UI to retrieve prices by hotel/date/room type/rate)
- Quality attributes:
  - QA-3 Availability: Price query API uptime SLA 99.9% (monthly), excluding maintenance windows
  - QA-4 Scalability: Support ≥100k queries/day initially and path to 1M/day with ≤20% avg latency increase
  - QA-8 Monitorability: query latency, error rate, cache hit rate
- Constraints (contextual): CON-5 REST-only initially, CON-2 AWS Cognito (auth), CON-6 Cloud-native

Please confirm to proceed to Step 3.

### Step 3: Choose One or More Elements of the System to Refine

Selected elements to refine for HPS-3, QA-3, and QA-4:
- Application layer: `PriceQueryUseCase` (single price lookup and list/filter with pagination)
- Web adapter (REST): `GET /api/v1/prices` (filters by hotel/date/rate/roomType), `GET /api/v1/prices/{id}` (if needed)
- Persistence adapter: read-optimized queries; projections for query DTOs
- Database: covering indexes for `(hotel_id, date, room_type_id, rate_id)` and `(hotel_id, date)`; consider read replica usage for scale
- Caching layer: read-through cache (Amazon ElastiCache Redis) for hot keys by `(hotel, date, roomType, rate)` with TTL and cache stampede protection
- Availability tactics: health checks, graceful degradation (serve last-known prices from cache if DB degraded)
- Observability: query latency, error rate, cache hit rate metrics; structured logs with correlation ids
- Rate limiting/throttling at API/Gateway (protect availability)

Out of scope: non-REST protocols (gRPC) and CMS integration.

Please confirm to proceed to Step 4.

### Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

| Selected Design Concept | Rationale for selection | Discarded alternatives |
|---|---|---|
| Read-optimized query path (projection DTOs; minimal joins) | Reduce latency and load; aligns with QA-3/QA-4 | Full entity materialization for reads |
| Cache-aside/read-through with Redis (TTL + jitter) | Improve hit rate; avoid thundering herd with randomized TTL | No caching (insufficient for 1M/day) |
| Per-key mutex or request coalescing for hot keys | Prevent cache stampedes under miss | Blind parallel recomputation |
| Composite covering index `(hotel_id, date, room_type_id, rate_id)` | Fast point lookups; supports list filters | Non-covering or fragmented indexes |
| Pagination and query parameter validation | Bound result sizes and protect availability | Unbounded result sets |
| API rate limiting/throttling at gateway | Protect uptime under bursts (QA-3) | No limits |
| DB read replicas (optional) for scale-out reads | Scale queries without impacting writes (QA-4) | Single writer/reader DB only |
| Connection pooling tuning and timeouts | Stable latency under load | Defaults only |
| Observability: RED metrics (Rate, Errors, Duration) for query API | Measure/alert on latency and errors (QA-8) | Logs-only |

Please confirm to proceed to Step 5.

### Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Instantiation decision | Rationale |
|---|---|
| Introduce `PriceQueryUseCase` with `getPrice` and `listPrices` | Clear application contract for HPS-3 |
| Cache-aside Redis with per-key TTL+jitter | Reduce DB load and protect availability (QA-3/QA-4) |
| Key model: `price:{hotelId}:{date}:{roomTypeCode}:{rateCode}` | Deterministic cache keys for point lookups |
| Read-optimized projections from `prices` | Avoids full entity materialization; faster serialization |
| Covering index `(hotel_id, date, room_type_id, rate_id)` and `(hotel_id, date)` | Speeds point and list queries |
| Optional RDS read replica for queries | Scale-out reads (QA-4) when needed |
| Rate limiting at gateway (baseline limits) | Protects availability (QA-3) under bursts |
| Observability: RED metrics for `GET /prices` | Track latency, errors, and cache hit rate (QA-8) |

Allocated responsibilities:
- Application: resolve cache key, attempt cache read, fallback to repository, populate cache on miss, apply pagination for lists.
- Web adapter: expose `GET /api/v1/prices` with validation and Problem Details.
- Persistence: efficient query/projection methods; replica-aware datasource if enabled.
- Cache adapter: Redis client with jittered TTL and per-key mutex/request coalescing for hot keys.

Interfaces (ports) and endpoints:
- `PriceQueryUseCase`
  - `PriceDto getPrice(PriceQueryDto query)`
  - `Page<PriceDto> listPrices(PriceFilterDto filter, PageRequest page)`
- REST endpoints (v1)
  - `GET /api/v1/prices?hotelId=..&date=..&roomType=..&rate=..`
  - `GET /api/v1/prices?hotelId=..&date=..&page=..&size=..` (listing)
- Repository ports
  - `PriceRepository`: `findOne(hotelId, date, roomType, rate)`, `findPage(hotelId, date, filter, page)`
- Cache port
  - `PriceCache`: `getPrice(key)`, `putPrice(key, PriceDto, ttl)`

Database schema considerations:
- Ensure `prices` table has columns and indexes to support filters; consider partial indexes if skewed.

Please confirm to proceed to Step 6.

### Step 6: Sketch Views and Record Design Decisions

Updates applied to `Design/Architecture.md`:
- Added HPS-3 sequence diagram (query with cache-aside behavior) and description.
- Recorded design decisions for caching, read-optimized projections, rate limiting, and optional read replicas.

Please confirm to proceed to Step 7.

### Step 7: Analyze if Decisions Satisfy the Drivers

| Driver | Analysis result |
|---|---|
| HPS-3 Query Prices | Satisfied — Endpoints, query service, cache, repository projections, and sequence flow defined |
| QA-3 Availability (99.9%) | Partially satisfied — Rate limiting, cache-aside, health checks, and graceful degradation defined; requires deployment configuration (multi-AZ DB, ALB health, autoscaling) and runbooks |
| QA-4 Scalability (100k→1M/day) | Partially satisfied — Read-optimized path, Redis cache, covering indexes, and optional read replicas; requires load testing and capacity planning to confirm latency and throughput targets |
| QA-8 Monitorability | Satisfied — RED metrics (rate, errors, duration), cache hit rate, structured logs with correlation IDs planned |

Next steps: define gateway rate-limit policies, size Redis (memory/eviction policy), decide on read-replica enablement, and execute load tests to validate latency and cache hit rate.


