## Iteration Plan (Attribute Driven Design)

This plan follows the Attribute Driven Design process. Each iteration lists a single main goal and the drivers (user stories, quality attributes, constraints, and concerns) it intends to address. Early iterations prioritize business-critical functionality and high-priority quality attributes per `Requirements/ArchitecturalDrivers.md`.

| Iteration | Goal | Drivers to be addressed |
|---|---|---|
| 1 | Establish initial system structure and technical foundations | - CRN-1 Establish overall initial system structure<br/>- CON-2 AWS with Cognito; CON-6 Cloud-native; CON-7 Angular<br/>- QA-7 Deployability (baseline environment parity/config management)<br/>- Domain model baseline per `Design/DomainModel.md` |
| 2 | Implement foundational hotel management capabilities | - HPS-4 Manage Hotels (Hotel, RoomType, Rate definitions, tax rate)<br/>- QA-6 Modifiability (clean boundaries, adapters/ports)<br/>- QA-9 Testability (integration tests for hotel/rate CRUD)<br/>- CRN-4 Avoid technical debt (validation, invariants) |
| 3 | Implement price change workflow with internal publication optimized for performance | - HPS-2 Change Prices (simulate/commit base and fixed rates)<br/>- QA-1 Performance: p95 < 100 ms for internal publication for one hotel/date (normal load)<br/>- QA-8 Monitorability: mandatory metric for end-to-end price publication latency<br/>- QA-6 Modifiability (calculation rule semantics/precedence) |
| 4 | Provide price query API with availability and scalability focus | - HPS-3 Query Prices (read-optimized model, caching/indexing)<br/>- QA-3 Availability: 99.9% monthly for query API<br/>- QA-4 Scalability: ≥100k queries/day initial, path to 1M/day with ≤20% avg latency increase<br/>- QA-8 Monitorability (query latency, error rate, cache hit rate) |
| 5 | Integrate with CMS for price publication reliability | - HPS-2 integration to CMS (MVP requires CMS integration)<br/>- QA-2 Reliability: eventual delivery with retries and DLQ (no max time-to-delivery)<br/>- CON-5 REST-only for MVP<br/>- QA-8 Monitorability (delivery success, retry/DLQ metrics) |
| 6 | Implement security and access control end-to-end | - HPS-1 Log In (Cognito SSO) and enforce per-hotel permissions<br/>- QA-5 Security (least privilege, authN/authZ in UI/API)<br/>- CON-2 AWS Cognito; CON-7 Angular integration<br/>- QA-9 Testability (security-focused integration tests) |
| 7 | Deployment automation and environment parity hardening | - QA-7 Deployability (CI/CD, blue/green or canary where feasible, config/secrets management)<br/>- CON-6 Cloud-native; CON-9 No IaC tooling restrictions<br/>- CRN-5 Continuous deployment infrastructure |
| 8 | Non-functional validation and hardening | - QA-1/QA-3/QA-4 validation under load (perf, availability, scalability)<br/>- Chaos/resilience drills for publication and query paths (where feasible)<br/>- QA-8 Monitorability (dashboards/alerts); refine bottlenecks |

Notes:
- Iterations 2–5 ensure business-critical stories (HPS-4, HPS-2, HPS-3) and MVP constraints (REST-only; CMS integration required) are delivered early.
- Monitorability is embedded early (Iterations 3–5) to support meeting performance and reliability targets.


