## Attribute Driven Design — Iteration 8

### Step 2: Establish Iteration Goal by Selecting Drivers

**Iteration goal (from `Design/IterationPlan.md`):** Non-functional validation and hardening for performance, availability, and scalability; enhance observability.

**Selected drivers for this iteration:**
- Quality attributes:
  - QA-1 Performance: validate p95 < 100 ms for internal publication (single hotel/date under normal load); identify/tune bottlenecks
  - QA-3 Availability: validate 99.9% for price query API (synthetics, health, failover drills)
  - QA-4 Scalability: validate 100k→1M queries/day with ≤20% avg latency increase; capacity planning
  - QA-8 Monitorability: complete dashboards/alerts; verify metric coverage (publication latency, query RED, delivery metrics)
- Supporting: runbooks and resilience checks for critical paths (publication, query, auth) as needed

Please confirm to proceed to Step 3.

### Step 3: Choose One or More Elements of the System to Refine

Selected elements to refine/validate for QA-1/QA-3/QA-4/QA-8:
- Performance test plan: define representative datasets and workloads; scripts for simulate/commit (HPS-2) and price queries (HPS-3)
- Load generation: Gatling/JMeter/Locust scenarios with ramp-up, steady-state, and spike patterns; normal load vs peak
- DB tuning: connection pool sizing, prepared statements, relevant Postgres params (work_mem, autovacuum) within managed limits
- Caching strategy: Redis TTL/jitter tuning; hot key coalescing; eviction policy settings; cache warmup for hot paths
- Index review: verify/selectivity for `(hotel_id, date, room_type_id, rate_id)`; add partial indexes if skew observed
- Autoscaling policies: ECS task scaling by CPU/memory and custom metrics (latency/QPS); RDS instance class/read replica enablement criteria
- API gateway rate limits and timeouts: set baselines to protect availability; circuit breaker thresholds
- Observability: finalize dashboards (publication latency, RED for queries, SQS/DLQ metrics); alert thresholds and SLO burn-rate alerts
- Resilience drills: failure injection for CMS unavailability, DB read/write degradation, cache node loss; verify graceful degradation

Out of scope: multi-region active-active and cross-region failover tests.

Please confirm to proceed to Step 4.

### Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

| Selected Design Concept | Rationale for selection | Discarded alternatives |
|---|---|---|
| Gatling/Locust load testing with code-as-tests | Repeatable, versioned performance tests; CI integration | Ad-hoc scripts/manual testing |
| SLOs with burn-rate alerts (multi-window) | Fast and slow detection of SLO breaches (QA-1/QA-3/QA-4) | Single-threshold static alerts |
| Autoscaling by latency/QPS and CPU with cooldowns | Keeps latency stable while controlling cost | CPU-only scaling |
| Circuit breakers/timeouts and retry policies validation | Ensures resilience under dependency failures | Infinite retries or large timeouts |
| Redis cache TTL/jitter and request coalescing validation | Prevents stampedes; stabilizes hit rate | No jitter/coalescing |
| DB pool tuning and prepared statements | Stable throughput under load | Default pool settings |
| Chaos engineering via AWS FIS experiments | Validate resilience (cache/DB/CMS impairments) | No failure injection |
| Synthetic monitoring for query API | Proactive uptime verification (QA-3) | Only reactive alerts |

Please confirm to proceed to Step 5.

### Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Instantiation decision | Rationale |
|---|---|
| Implement Gatling/Locust suites for HPS-2 simulate/commit and HPS-3 query | Reproducible performance tests aligned to drivers |
| Define target datasets (e.g., 300 hotels, realistic room types/rates) | Representative workload for capacity planning |
| Establish SLOs and alert thresholds in CloudWatch (latency p95, error rate, availability) | Operationalize QA-1/QA-3/QA-4 |
| Configure autoscaling policies (CPU + custom latency/QPS) with cooldowns | Keep latency stable under load |
| Tune DB pool sizes and prepared statement caching; adjust RDS instance class as needed | Throughput and latency improvements |
| Tune Redis TTL/jitter and enable per-key coalescing in cache adapter | Prevent stampedes, improve hit rate |
| Add synthetic checks for `/health` and key query endpoints | Validate uptime externally |
| Create AWS FIS experiments for DB/cMS/cache impairment scenarios | Validate resilience and runbook effectiveness |

Allocated responsibilities:
- Performance team: author load tests, run baselines, analyze results.
- Platform team: configure autoscaling, alarms, and FIS experiments.
- App team: apply tuning (indexes, pool sizes, cache TTLs) and fix hotspots.

Metrics and acceptance checks:
- QA-1: Internal publication p95 < 100 ms during normal load for single hotel/date; report p50/p95/p99 and CPU/DB metrics.
- QA-3: Query API synthetics ≥ 99.9% monthly; alarm policies defined.
- QA-4: Achieve ≥100k/day with baseline latency; stress to 1M/day with ≤20% avg latency increase.
- QA-8: Dashboards complete for publication latency, query RED, SQS/DLQ; burn-rate alerts configured.

Note: No new structural diagrams added for this iteration; results will be reflected in thresholds/parameters and recorded in ops documentation.

Please confirm to proceed to Step 6.

### Step 6: Record Design Decisions

Added the following decisions to `Design/Architecture.md`:
- Code-based load tests (Gatling/Locust) and SLO burn-rate alerts (QA-1/QA-3/QA-4)
- Autoscaling by latency/QPS in addition to CPU, with cooldowns (QA-4)
- Synthetic monitoring for query API (QA-8)
- Chaos experiments via AWS FIS for DB/CMS/cache (QA-8)

Please confirm to proceed to Step 7.

### Step 7: Analyze if Decisions Satisfy the Drivers

| Driver | Analysis result |
|---|---|
| QA-1 Performance | Partially satisfied — Test plans and tuning levers defined; requires execution and results to confirm p95 target |
| QA-3 Availability | Partially satisfied — Synthetics, alerts, and rollout flow in place; needs ongoing measurement to confirm 99.9% |
| QA-4 Scalability | Partially satisfied — Autoscaling, cache/index tuning, and capacity paths defined; validate with load tests to confirm ≤20% avg latency increase at 1M/day |
| QA-8 Monitorability | Satisfied — Dashboards, RED metrics, publication metrics, DLQ metrics, and burn-rate alerts specified |

Next steps: run performance/load/chaos tests; adjust autoscaling thresholds and resources based on results; finalize SLOs with operations.


