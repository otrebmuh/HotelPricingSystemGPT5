## Attribute Driven Design — Iteration 1

### Step 2: Establish Iteration Goal by Selecting Drivers

**Iteration goal (from `Design/IterationPlan.md`):** Establish initial system structure and technical foundations.

**Selected drivers for this iteration:**
- Concerns: CRN-1 Establish overall initial system structure; CRN-5 Set up continuous deployment infrastructure (baseline planning)
- Constraints: CON-2 AWS with Cognito; CON-6 Cloud-native approach; CON-7 Angular required; CON-5 REST-only initially; CON-3 Git-based hosting
- Quality attributes: QA-7 Deployability (baseline environment parity/config/secrets)

Please confirm to proceed to Step 3.

### Step 3: Choose One or More Elements of the System to Refine

Selected elements to refine in this iteration (initial structure):
- System → Containers (C4 level):
  - Web Frontend (Angular SPA)
  - Backend API (Spring Boot; adopting Hexagonal/Ports & Adapters; hosts domain model)
  - Operational Database (PostgreSQL on AWS RDS)
  - Identity Provider (AWS Cognito) integration
  - Configuration/Secrets (AWS Parameter Store/Secrets Manager)

Note: Caching (Redis/ElastiCache) and Messaging (SQS) are acknowledged but will be refined in later iterations aligned to performance and reliability drivers.

Please confirm to proceed to Step 4.

### Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

| Selected Design Concept | Rationale for selection | Discarded alternatives |
|---|---|---|
| Hexagonal (Ports & Adapters) architecture for Backend API | Supports clean separation of domain from infrastructure, improves modifiability (QA-6) and testability (QA-9), and eases later protocol addition | Layered-only architecture tightly coupling controllers to persistence |
| C4 model documentation approach | Provides consistent, incremental documentation from context to components, aligned with ADD and CRN-1 | Ad-hoc diagrams without a shared notation |
| RESTful API with OpenAPI contract-first | Meets CON-5; facilitates consumer alignment, testing, and gateway policies | gRPC-first in MVP (conflicts with CON-5 and scope) |
| AWS Cognito (OIDC/OAuth2) with JWT validation in API gateway/filter | Satisfies CON-2 and QA-5; reduces custom auth surface area | Custom auth/identity service |
| PostgreSQL on Amazon RDS | Cloud-native managed relational DB, strong consistency, fits transactionality for prices/rates; aligns with CON-6 | Self-managed PostgreSQL/EC2; NoSQL primary store for core domain |
| Centralized config/secrets via AWS SSM Parameter Store + Secrets Manager | Satisfies QA-7 environment parity; secure secrets management | Env files or app-embedded configs |
| Containerization with Docker; deployment on AWS ECS Fargate behind ALB | Cloud-native, reduces ops overhead; fits Spring Boot; clear path to blue/green | EKS for iteration 1 (higher complexity/cost) or EC2-managed clusters |
| CI/CD pipeline with Git-based platform + Terraform IaC | Automates deployability (QA-7); repeatable infra; no IaC restrictions (CON-9) | Manual deployments; CloudFormation-only without modules |
| Observability baseline via CloudWatch logs/metrics (structured JSON), health endpoints | Establishes QA-8 baseline and supports QA-7 | Postponing observability to later iterations |

Please confirm to proceed to Step 5.

### Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Instantiation decision | Rationale |
|---|---|
| Define containers: Angular Web Frontend (S3+CloudFront), Backend API (Spring Boot), RDS PostgreSQL, AWS Cognito, AWS SSM/Secrets Manager | Establishes initial system structure (CRN-1) on AWS (CON-2, CON-6, CON-7) and supports environment parity (QA-7) |
| Backend API internal structure: Hexagonal with modules `domain`, `application`, `adapters-web`, `adapters-persistence`, `adapters-aws` | Clean separation of concerns improves modifiability (QA-6) and testability (QA-9) |
| Adopt REST v1 namespace `/api/v1/*` | Aligns with CON-5 (REST initially) and facilitates versioning |
| Persistence via JPA/Hibernate to PostgreSQL | Mature tooling, reduces boilerplate; supports transactional updates for price changes |
| JWT auth via Cognito (ID/Access tokens) validated in API filter/middleware | Satisfies CON-2 and QA-5 with minimal custom code |
| Observability baseline: health endpoint, structured JSON logs, basic metrics | Satisfies QA-7/QA-8 baseline monitoring early |
| Environments: Dev (local), Integration, Staging, Production with config via SSM/Secrets | Meets QA-7 “no code changes” through externalized config |

Allocated container responsibilities (initial):
- Web Frontend (Angular): UI for HPS-1..HPS-4; Cognito auth flows; calls Backend API.
- Backend API (Spring Boot): Implements domain use cases; exposes REST; enforces authZ; orchestrates persistence.
- RDS PostgreSQL: Durable store for hotels, room types, rates, rules, prices, and audit.
- AWS Cognito: Identity provider for authN and token issuance.
- AWS SSM/Secrets: Centralized configuration and secret storage.

Initial interfaces (contracts):
- Application Ports (domain-facing use cases):
  - `PriceChangeUseCase`
    - `simulatePriceChange(request: PriceChangeRequestDto): SimulationResultDto`
    - `commitPriceChange(request: PriceChangeRequestDto): PriceChangeResultDto`
  - `PriceQueryUseCase`
    - `getPrice(query: PriceQueryDto): PriceDto`
    - `listPrices(filter: PriceFilterDto): Page<PriceDto>`
  - `HotelManagementUseCase`
    - `createOrUpdateHotel(hotel: HotelDto): HotelDto`
    - `createOrUpdateRate(rate: RateDto): RateDto`
    - `createOrUpdateRoomType(roomType: RoomTypeDto): RoomTypeDto`
- Repository Ports (domain persistence):
  - `HotelRepository`, `RoomTypeRepository`, `RateRepository`, `CalculationRuleRepository`, `PriceRepository`, `PriceChangeRepository`
- External/System Ports:
  - `IdentityPort` (read user claims/permissions from JWT)
  - `ConfigurationPort` (read config/feature flags)
  - `TimeProvider` (time abstraction for deterministic logic)

Initial REST endpoints (v1 skeleton):
- `POST /api/v1/price-changes:simulate` → simulate price changes
- `POST /api/v1/price-changes:commit` → commit price changes
- `GET /api/v1/prices` → query prices by hotel/date/roomType/rate
- `GET/POST/PUT /api/v1/hotels` → manage hotels
- `GET/POST/PUT /api/v1/rates` → manage rates
- `GET/POST/PUT /api/v1/room-types` → manage room types

Note: Caching (Redis) and messaging (SQS) ports/adapters will be introduced in later iterations tied to QA-1/QA-2/QA-4.

Please confirm to proceed to Step 6.

### Step 6: Sketch Views and Record Design Decisions

Updates applied to `Design/Architecture.md`:
- Container diagram updated to include: Angular Web Frontend (S3+CloudFront), Backend API (Spring Boot on ECS Fargate), RDS PostgreSQL, AWS Cognito, AWS SSM/Secrets Manager, and CloudWatch (observability baseline).
- Container responsibilities table populated for the above containers.
- Design decisions table populated with key choices from Steps 4–5 (hexagonal architecture, REST/OpenAPI, Cognito/JWT, RDS, SSM/Secrets, ECS Fargate, observability baseline, API versioning, environments).

Notes on sequence diagrams:
- No new sequence diagrams added in this iteration, since the focus is initial structure (CRN-1) and deployability baseline (QA-7). Placeholders remain for later iterations.

Please confirm to proceed to Step 7.

### Step 7: Analyze if Decisions Satisfy the Drivers

| Driver | Analysis result |
|---|---|
| CRN-1 Establish overall initial system structure | Satisfied — Containers, responsibilities, and domain boundaries defined in Architecture.md |
| CRN-5 Set up continuous deployment infrastructure | Partially satisfied — Approach and tooling selected; implementation deferred to Iteration 7 |
| CON-2 AWS with Cognito | Satisfied — Cognito adopted; AWS services selected |
| CON-6 Cloud-native approach | Satisfied — ECS Fargate, RDS, SSM/Secrets, CloudWatch selected |
| CON-7 Angular required | Satisfied — Angular frontend defined |
| CON-5 REST-only initially | Satisfied — REST `/api/v1` defined |
| CON-3 Git-based hosting | Partially satisfied — Assumed and referenced for CI/CD; specific platform wiring deferred |
| QA-7 Deployability (env parity, no code changes) | Partially satisfied — Externalized config and environments defined; CI/CD and rollout strategies to be implemented later |

Pending risks/next actions:
- Implement CI/CD pipelines and environment provisioning (affects CRN-5, QA-7).
- Validate config/secrets conventions across environments.

End of Iteration 1.


