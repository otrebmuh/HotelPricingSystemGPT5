# Hotel Pricing System (HPS) — Architecture & Design

This repository contains the architecture and design artifacts for the Hotel Pricing System (HPS). It follows an Attribute Driven Design (ADD) process with iterative refinement and C4-style documentation.

## Repository structure

- `Requirements/` — Architectural drivers and clarifications
  - `ArchitecturalDrivers.md`
- `Design/` — Architecture and design artifacts
  - `Architecture.md` — Context, drivers, domain model, container/component diagrams, sequence diagrams, interfaces, and design decisions
  - `DomainModel.md` — Domain model class diagram and element catalog
  - `IterationPlan.md` — Iteration plan and priorities
  - `Iteration1.md` .. `Iteration8.md` — ADD iteration documents (steps, views, and decisions)
- `Process/` — Design process guidance
  - `AttributeDrivenDesign.md`

## How to read this repository

1. Start with `Requirements/ArchitecturalDrivers.md` to understand the business context, use cases, quality attributes, concerns, constraints, and priorities.
2. Review `Design/DomainModel.md` for the core domain concepts and relationships.
3. Open `Design/Architecture.md` for:
   - Context and container diagrams
   - Component diagrams (as developed per iteration)
   - Sequence diagrams for key user stories and quality attributes (HPS-1..4, QA-1..9)
   - Interfaces (REST endpoints, application and repository ports, cache ports)
   - Recorded design decisions
4. Inspect `Design/IterationPlan.md` and `Design/IterationN.md` files to follow the ADD process and evolution across iterations.

## Technology and constraints (summary)

- Cloud: AWS (Cognito, RDS PostgreSQL, ECS Fargate, S3/CloudFront, SSM/Secrets, CloudWatch, SQS)
- Frontend: Angular (Cognito Hosted UI auth, route guards, interceptor)
- Backend: Spring Boot (Hexagonal architecture, REST/OpenAPI)
- Data: PostgreSQL (Flyway migrations), Redis (ElastiCache) for caching
- Integration: REST to CMS with transactional outbox + SQS + DLQ

## Priorities and SLOs (high level)

- Business-critical user stories: HPS-2 (Change Prices), HPS-3 (Query Prices), HPS-4 (Manage Hotels)
- Performance (QA-1): Internal publication p95 < 100 ms (single hotel/date, normal load)
- Availability (QA-3): Query API 99.9% monthly (excl. maintenance)
- Scalability (QA-4): 100k → 1M queries/day with ≤20% avg latency increase
- Security (QA-5): Cognito SSO, least-privilege with per-hotel permissions

## MVP scope

- CMS integration required via REST (eventual delivery with retries and DLQ)
- REST-only external interfaces (gRPC may be added post-MVP)

## Viewing diagrams

All diagrams use Mermaid. If your Markdown viewer does not render Mermaid, use an extension or render in a compatible tool. Mermaid code blocks are embedded directly in the `.md` files.

## Contributing

- Follow the ADD workflow in `Process/AttributeDrivenDesign.md`.
- For changes, update the relevant `IterationN.md` and synchronize `Architecture.md` diagrams and decisions.


