## 1. Introduction

This document describes the software architecture of the Hotel Pricing System (HPS). It provides an initial structure, context, architectural drivers, the domain model, and placeholders for diagrams and details that will be refined iteratively following the Attribute Driven Design process.

## 2. Context diagram

The following diagram shows the HPS in its operational context, the primary external systems it interacts with, and the main data/control flows.

```mermaid
flowchart TD
    subgraph System
        EndUser[End User] -->|Sends price changes| HPS
        HPS -->|Prices| PropertyManagementSystem[Property Management System]
        HPS -->|Prices| ChannelManagementSystem[Channel Management System]
        HPS -->|Prices| CommercialAnalysisSystem[Commercial Analysis System]
        HPS -->|User credentials| UserIdentityService[User Identity Service]
        HPS -->|Prices| OtherSystems[Other Systems]
    end
```

## 3. Architectural drivers

The following is a summary of the drivers and their priorities extracted from `Requirements/ArchitecturalDrivers.md`.

### 3.1 User stories

| ID | Title | Description | Priority |
|---|---|---|---|
| HPS-1 | Log In | A user provides credentials; system validates against identity service; access limited to authorized hotels. | Secondary |
| HPS-2 | Change Prices | User changes base/fixed rates for specific dates; system recalculates dependent rates; changes can be simulated; published for external query and CMS. | Primary |
| HPS-3 | Query Prices | Users/external systems query prices via UI or API. | Primary |
| HPS-4 | Manage Hotels | Admin manages hotel info, tax rates, available rates, room types. | Primary |
| HPS-5 | Manage Rates | Admin defines rates and calculation business rules. | Secondary |
| HPS-6 | Manage Users | Admin changes user permissions. | Secondary |

### 3.2 Quality attribute scenarios

| ID | Attribute | Scenario | Priority |
|---|---|---|---|
| QA-1 | Performance | Change base rate for hotel/date; all derived prices published (ready for query) in < 100 ms (internal). | High |
| QA-2 | Reliability | Multiple price changes; 100% published successfully and received by CMS (eventual delivery with retries/DLQ). | High |
| QA-3 | Availability | Pricing queries uptime SLA 99.9% outside maintenance windows. | High |
| QA-4 | Scalability | Support ≥100k price queries/day, scale to 1M/day with ≤20% avg latency increase. | High |
| QA-5 | Security | Front-end login via identity service; users see only authorized functions. | High |
| QA-6 | Modifiability | Add non-REST price query endpoint (e.g., gRPC) without core changes. | Medium |
| QA-7 | Deployability | Move across non-prod environments with no code changes. | Medium |
| QA-8 | Monitorability | Measure performance/reliability of price publication with 100% metrics as needed. | Medium |
| QA-9 | Testability | 100% of system supports integration testing without external systems. | Medium |

### 3.3 Architectural concerns

| ID | Concern |
|---|---|
| CRN-1 | Establish an overall initial system structure. |
| CRN-2 | Leverage team’s knowledge about Java and Angular. |
| CRN-3 | Allocate work to team members. |
| CRN-4 | Avoid introducing technical debt. |
| CRN-5 | Set up continuous deployment infrastructure. |

### 3.4 Constraints

| ID | Constraint |
|---|---|
| CON-1 | Users must interact via web browser on Windows/OSX/Linux and different devices. |
| CON-2 | AWS is the mandated cloud provider; identity service is AWS Cognito. |
| CON-3 | Code must be hosted on a proprietary Git-based platform already in use. |
| CON-4 | Initial release in 6 months; MVP in 2 months. |
| CON-5 | Interact initially via REST APIs; may later support other protocols. |
| CON-6 | Favor a cloud-native approach. |
| CON-7 | Angular is the required frontend framework. |
| CON-8 | No data residency/compliance constraints specified. |
| CON-9 | No restrictions on Infrastructure as Code tooling. |

## 4. Domain model

The following is the domain model for the HPS. See `Design/DomainModel.md` for the element catalog.

```mermaid
classDiagram
    class User {
        +UUID id
        +string username
        +Role role
    }

    class Role {
        ADMIN
        COMMERCIAL
    }

    class Hotel {
        +UUID id
        +string code
        +string name
        +decimal taxRate
    }

    class RoomType {
        +UUID id
        +string code
        +string name
        +int capacity
    }

    class Rate {
        +UUID id
        +string code
        +string name
        +RateType type
        +bool active
    }

    class RateType {
        BASE
        FIXED
        DERIVED
    }

    class CalculationRule {
        +UUID id
        +RuleType type
        +decimal percentage
        +decimal amount
    }

    class RuleType {
        PERCENTAGE_MARKUP
        PERCENTAGE_DISCOUNT
        ABSOLUTE_INCREASE
        ABSOLUTE_DECREASE
        MIN_PRICE
        MAX_PRICE
        ROUNDING
    }

    class Money {
        +decimal amount
        +string currency
    }

    class LocalDateRange {
        +LocalDate start
        +LocalDate end
    }

    class Price {
        +UUID id
        +LocalDate date
        +Money amount
        +bool taxInclusive
    }

    class PriceChangeRequest {
        +UUID id
        +LocalDateRange dateRange
        +ChangeMode mode
        +Instant createdAt
    }

    class ChangeMode {
        SIMULATION
        COMMIT
    }

    class PriceChange {
        +UUID id
        +ChangeStatus status
        +string[] validationMessages
    }

    class ChangeStatus {
        SIMULATED
        COMMITTED
        FAILED
    }

    class HotelPermission {
        +UUID id
        +PermissionType permission
    }

    class PermissionType {
        QUERY
        CHANGE_PRICES
        ADMIN
    }

    User "1" -- "*" HotelPermission : has
    HotelPermission "*" --> "1" Hotel : for
    Hotel "1" o-- "*" RoomType : contains
    Hotel "1" o-- "*" Rate : offers
    Rate "1" o-- "*" CalculationRule : applies
    Rate "0..1" --> "1" Rate : baseForDerived
    Price "*" --> "1" Hotel : for
    Price "*" --> "1" RoomType : for
    Price "*" --> "1" Rate : for
    PriceChangeRequest "1" --> "1" Rate : targets
    PriceChangeRequest "1" --> "1" Hotel : for
    PriceChangeRequest "1" --> "1" User : requestedBy
    PriceChangeRequest "1" --> "0..1" PriceChange : produces
```

## 5. Container diagram

This diagram depicts the main containers (web frontend, backend API, database, identity provider, configuration/secrets, and observability) and their relationships, following the C4 model at the container level.

```mermaid
graph TB
    subgraph AWS
        CF[CloudFront]
        S3["S3 (Static Hosting)"]
        API["Backend API - Spring Boot on ECS Fargate"]
        RDS[(Amazon RDS PostgreSQL)]
        Cognito["Amazon Cognito IdP"]
        SSM[AWS SSM Parameter Store]
        Secrets[AWS Secrets Manager]
        CW[CloudWatch]
    end

    UI[Angular Web Frontend] --> CF
    CF --> S3
    UI --> Cognito
    UI --> API
    API --> RDS
    API --> SSM
    API --> Secrets
    API --> CW
```

| Container | Responsibilities |
|---|---|
| Angular Web Frontend (S3+CloudFront) | User interface for HPS-1..HPS-4; integrates with Cognito for auth; calls Backend API |
| Backend API (Spring Boot on ECS Fargate) | Hosts domain/application logic; exposes REST `/api/v1/*`; enforces authZ; orchestrates persistence |
| PostgreSQL (Amazon RDS) | Durable data store for hotels, room types, rates, rules, prices, and audit |
| Cognito (IdP) | User authentication, JWT issuance, SSO integration |
| AWS SSM Parameter Store / Secrets Manager | Centralized configuration and secret management across environments |
| CloudWatch | Centralized logs and metrics; health monitoring |

## 6. Component diagrams

For each container defined in the previous section, a component diagram will be provided to detail the internal design of that container. Each component diagram will be accompanied by a table listing the components and their responsibilities.

### Backend API (Spring Boot) — components for HPS-4 Manage Hotels

```mermaid
graph TD
  subgraph Web Adapter
    HC[Hotel Controller]
    RTC[Room Type Controller]
    RC[Rate Controller]
    AuthF["Auth Filter (JWT to permissions)"]
    Mapper[DTO Mappers]
  end

  subgraph Application Layer
    HMS[Hotel Management Service]
    IdentityPort[Identity Port]
    ConfigPort[Configuration Port]
  end

  subgraph Domain Layer
    HotelAgg[Hotel Aggregate]
  end

  subgraph Persistence Adapter
    HotelRepo[Hotel Repository]
    RoomTypeRepo[RoomType Repository]
    RateRepo[Rate Repository]
    RuleRepo[CalculationRule Repository]
  end

  HC --> HMS
  RTC --> HMS
  RC --> HMS
  AuthF --> HC
  AuthF --> RTC
  AuthF --> RC
  HMS --> IdentityPort
  HMS --> ConfigPort
  HMS --> HotelAgg
  HMS --> HotelRepo
  HMS --> RoomTypeRepo
  HMS --> RateRepo
  HMS --> RuleRepo

  HotelRepo --> RDS[(Amazon RDS PostgreSQL)]
  RoomTypeRepo --> RDS
  RateRepo --> RDS
  RuleRepo --> RDS
```

| Component | Responsibilities |
|---|---|
| Hotel Controller | REST endpoints for hotels CRUD and listing |
| Room Type Controller | REST endpoints to upsert room types |
| Rate Controller | REST endpoints to upsert and list rates |
| Auth Filter | Extract JWT, resolve user permissions, enforce access policies |
| DTO Mappers | MapStruct-based mapping between DTOs and domain types |
| Hotel Management Service | Implements `HotelManagementUseCase`; coordinates domain, repos, and authZ |
| Identity Port | Provides user identity/permissions from JWT claims |
| Configuration Port | Reads configuration and feature flags |
| Hotel Aggregate | Encapsulates `Hotel`, `RoomType`, `Rate`, `CalculationRule` with invariants |
| Hotel/RoomType/Rate/Rule Repositories | Persistence operations with optimistic locking and constraints |

## 7. Sequence diagrams

The following subsections provide placeholders for sequence diagrams for each user story and quality attribute scenario referenced in `Design/IterationPlan.md`.

### HPS-1: Log In
```mermaid
sequenceDiagram
    participant U as User
    participant UI as Angular App
    participant Cognito as Amazon Cognito

    U->>UI: Navigate to app
    UI->>Cognito: Redirect to Hosted UI (Auth Code + PKCE)
    Cognito-->>UI: Auth code
    UI->>Cognito: Exchange code for tokens (HTTPS)
    Cognito-->>UI: ID/Access/Refresh tokens
    UI->>UI: Store tokens in memory
    U->>UI: Navigate to protected route
    UI->>UI: Route guard checks tokens
    UI->>UI: HTTP interceptor attaches Authorization header
```

### HPS-2: Change Prices
```mermaid
sequenceDiagram
    participant U as User
    participant UI as Angular App
    participant API as Backend API
    participant PCC as Price Change Controller
    participant PCS as Price Change Service
    participant PR as Price Repository
    participant RR as Rate Repository
    participant CRR as CalculationRule Repository
    participant RTR as RoomType Repository
    participant DB as RDS PostgreSQL

    U->>UI: Submit simulate
    UI->>API: POST /api/v1/price-changes:simulate
    API->>PCC: HTTP request
    PCC->>PCS: simulatePriceChange(request)
    PCS->>RR: fetchRates(hotelId)
    PCS->>CRR: fetchRules(rateIds)
    PCS->>RTR: fetchRoomTypes(hotelId)
    PCS->>PR: findByHotelAndDate(hotelId, date) // base prices
    PCS-->>PCC: SimulationResult
    PCC-->>API: 200 OK
    API-->>UI: Simulation result

    U->>UI: Submit commit
    UI->>API: POST /api/v1/price-changes:commit (Idempotency-Key)
    API->>PCC: HTTP request
    PCC->>PCS: commitPriceChange(request, key)
    PCS->>RR: fetchRates(hotelId)
    PCS->>CRR: fetchRules(rateIds)
    PCS->>RTR: fetchRoomTypes(hotelId)
    PCS->>PR: batchUpsert(hotelId, date, computedPrices)
    PR->>DB: UPSERT prices (batch)
    DB-->>PR: OK
    PR-->>PCS: Persisted
    PCS-->>PCC: PriceChangeResult
    PCC-->>API: 200 OK
    API-->>UI: Commit result
```

Description: The simulate path pre-fetches context and computes prices in-memory. The commit path repeats context fetch, computes prices, and performs a single batch upsert within a bounded transaction, returning the result. An `Idempotency-Key` header enables safe retries.

### HPS-3: Query Prices
```mermaid
sequenceDiagram
    participant U as User
    participant UI as Angular App
    participant API as Backend API
    participant PQC as Price Query Controller
    participant PQS as Price Query Service
    participant Cache as Redis Cache
    participant PR as Price Repository
    participant DB as RDS PostgreSQL

    U->>UI: Request price
    UI->>API: GET /api/v1/prices?hotelId=..&date=..&roomType=..&rate=..
    API->>PQC: HTTP request
    PQC->>PQS: getPrice(query)
    PQS->>Cache: get(key)
    alt Cache hit
      Cache-->>PQS: PriceDto
      PQS-->>PQC: PriceDto
      PQC-->>API: 200 OK
      API-->>UI: Price
    else Cache miss
      PQS->>PR: findOne(hotelId, date, roomType, rate)
      PR->>DB: SELECT ... FROM prices WHERE ...
      DB-->>PR: Row
      PR-->>PQS: PriceDto
      PQS->>Cache: put(key, PriceDto, ttl)
      PQS-->>PQC: PriceDto
      PQC-->>API: 200 OK
      API-->>UI: Price
    end
```

Description: The controller delegates to the query service, which attempts a cache read first. On miss, it queries the repository for a read-optimized projection, returns the result, and populates the cache with TTL+jitter to improve hit rate and avoid stampedes.

### HPS-4: Manage Hotels

#### Create/Update Hotel
```mermaid
sequenceDiagram
    participant U as User
    participant UI as Angular App
    participant API as Backend API
    participant HC as Hotel Controller
    participant HMS as Hotel Mgmt Service
    participant HR as Hotel Repository
    participant DB as RDS PostgreSQL

    U->>UI: Submit Hotel form
    UI->>API: POST/PUT /api/v1/hotels
    API->>HC: HTTP request
    HC->>HMS: createOrUpdateHotel(dto)
    HMS->>HR: save(Hotel)
    HR->>DB: INSERT/UPDATE hotels
    DB-->>HR: OK
    HR-->>HMS: Hotel
    HMS-->>HC: HotelDto
    HC-->>API: 200 OK
    API-->>UI: Hotel response
```

Description: User submits a hotel form from the Angular app. The API routes the request to the Hotel Controller, which invokes the Hotel Management Service to persist via the Hotel Repository. Optimistic locking and invariants are enforced in the domain; a successful save returns the updated Hotel DTO.

#### Upsert Room Type
```mermaid
sequenceDiagram
    participant U as User
    participant UI as Angular App
    participant API as Backend API
    participant RTC as Room Type Controller
    participant HMS as Hotel Mgmt Service
    participant RTR as RoomType Repository
    participant DB as RDS PostgreSQL

    U->>UI: Submit Room Type form
    UI->>API: PUT /api/v1/hotels/{hotelId}/room-types/{code}
    API->>RTC: HTTP request
    RTC->>HMS: upsertRoomType(hotelId, dto)
    HMS->>RTR: save(RoomType)
    RTR->>DB: INSERT/UPDATE room_types
    DB-->>RTR: OK
    RTR-->>HMS: RoomType
    HMS-->>RTC: RoomTypeDto
    RTC-->>API: 200 OK
    API-->>UI: RoomType response
```

Description: User upserts a room type for a given hotel. The Room Type Controller calls the Hotel Management Service, which validates per-hotel uniqueness and saves through the RoomType Repository; the updated RoomType DTO is returned.

#### Upsert Rate
```mermaid
sequenceDiagram
    participant U as User
    participant UI as Angular App
    participant API as Backend API
    participant RC as Rate Controller
    participant HMS as Hotel Mgmt Service
    participant RR as Rate Repository
    participant CRR as CalculationRule Repository
    participant DB as RDS PostgreSQL

    U->>UI: Submit Rate form
    UI->>API: PUT /api/v1/hotels/{hotelId}/rates/{code}
    API->>RC: HTTP request
    RC->>HMS: upsertRate(hotelId, dto)
    HMS->>RR: save(Rate)
    RR->>DB: INSERT/UPDATE rates
    DB-->>RR: OK
    RR-->>HMS: Rate
    HMS->>CRR: replaceForRate(rateId, rules)
    CRR->>DB: DELETE/INSERT calculation_rules
    DB-->>CRR: OK
    CRR-->>HMS: Rules saved
    HMS-->>RC: RateDto
    RC-->>API: 200 OK
    API-->>UI: Rate response
```

Description: User upserts a rate (BASE/FIXED/DERIVED). The Rate Controller delegates to the Hotel Management Service to persist the rate and replace its calculation rules atomically; the resulting Rate DTO is returned.

### QA-1: Performance
```mermaid
sequenceDiagram
    participant API as Backend API
    participant PCS as Price Change Service
    participant PR as Price Repository
    participant DB as RDS PostgreSQL
    participant CW as CloudWatch Metrics

    API->>PCS: commitPriceChange(request)
    Note over PCS: Start latency timer
    PCS->>PR: batchUpsert(hotelId, date, computedPrices)
    PR->>DB: UPSERT prices (batch)
    DB-->>PR: OK
    PR-->>PCS: Persisted
    Note over PCS: Stop timer
    PCS->>CW: PutMetric price_publication_latency_ms
```

Description: Measures end-to-end internal publication latency on the commit path, covering calculation and batch persistence, and emits a metric for p95 validation.

### QA-2: Reliability
```mermaid
sequenceDiagram
    participant API as Backend API
    participant PCS as Price Change Service
    participant OB as Outbox (DB)
    participant OW as OutboxWorker
    participant SQS as Amazon SQS
    participant PUB as Publisher
    participant CMS as Channel Management System

    API->>PCS: commitPriceChange()
    PCS->>OB: INSERT price_publication_outbox (in same tx)
    PCS-->>API: OK

    OW->>OB: findPending()
    OB-->>OW: OutboxRecords
    OW->>SQS: enqueue(record)
    OW->>OB: markEnqueued(record)

    PUB->>SQS: receiveMessage()
    SQS-->>PUB: record
    PUB->>CMS: POST publishPrices (Idempotency-Key)
    alt Success
      CMS-->>PUB: 200 OK
      PUB->>OB: markCompleted(record)
    else Failure
      CMS-->>PUB: 5xx/timeout
      PUB->>SQS: changeMessageVisibility(backoff)
      Note right of PUB: Retry with backoff+jitter up to max attempts
      PUB->>OB: incrementAttempts(record)
      opt Max attempts exceeded
        PUB->>SQS: sendToDLQ(record)
      end
    end
```

Description: Reliable publication uses a transactional outbox written during commit. A worker enqueues records to SQS. A publisher consumes messages and calls the CMS with idempotent requests and retries with backoff and jitter. On success, the outbox is marked completed; on repeated failure, messages are moved to DLQ for inspection.

### QA-3: Availability
```mermaid
sequenceDiagram
    participant UI as Angular App
    participant API as Backend API
    participant PQS as Price Query Service
    participant DB as RDS PostgreSQL
    participant Cache as Redis Cache

    UI->>API: GET /api/v1/prices?...
    API->>PQS: getPrice(query)
    PQS->>DB: SELECT price by key
    alt DB degraded
      PQS->>Cache: get(lastKnownKey)
      Cache-->>PQS: Cached Price
      PQS-->>API: Price (degraded path)
    else Healthy
      DB-->>PQS: Row
      PQS->>Cache: put(key, Price, ttl)
      PQS-->>API: Price
    end
```

Description: Under database degradation, the query path serves last-known prices from cache to protect availability, otherwise it serves fresh data and refreshes the cache.

### QA-4: Scalability
```mermaid
sequenceDiagram
    participant CW as CloudWatch
    participant AS as Auto Scaling
    participant ECS as ECS Service
    participant ALB as Load Balancer

    CW->>AS: Alarm High latency/QPS
    AS->>ECS: Scale out tasks
    ECS->>ALB: Register new tasks
    ALB-->>ECS: Health checks pass
    CW->>AS: Alarm cleared
```

Description: Autoscaling reacts to latency or QPS alarms by adding tasks, registering them behind the load balancer, and stabilizing latency under increased load.

### QA-5: Security
```mermaid
sequenceDiagram
    participant UI as Angular App
    participant API as Backend API
    participant JWKS as JWKS Cache

    UI->>API: Request with Authorization: Bearer <access_token>
    API->>JWKS: Fetch/validate signing keys (cached)
    API->>API: Validate issuer/audience/expiry/scopes
    API->>API: Map claims to per-hotel permissions
    alt Authorized
      API-->>UI: 200 OK
    else Unauthorized/Forbidden
      API-->>UI: 401/403 Problem Details
    end
```

Description: HPS-1 uses OAuth2/OIDC Authorization Code with PKCE via Cognito. The API validates tokens via JWKS and enforces scopes and per-hotel permissions, returning RFC 7807 Problem Details for 401/403.

### QA-6: Modifiability
```mermaid
sequenceDiagram
    participant GC as gRPC Client
    participant GA as gRPC Adapter
    participant APP as Application Layer
    participant DOM as Domain

    GC->>GA: PriceQuery(request)
    GA->>APP: listPrices(filter)
    APP->>DOM: Execute use case
    DOM-->>APP: Price list
    APP-->>GA: Price DTOs
    GA-->>GC: gRPC response
```

Description: Adds a new gRPC adapter that invokes existing application ports, requiring no changes to core domain logic.

### QA-7: Deployability
```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Git as Git Repo
    participant CI as CI Pipeline
    participant AR as Artifact Repo
    participant TF as Terraform
    participant INT as Integration Env
    participant STG as Staging Env
    participant PRD as Production Env

    Dev->>Git: Push changes
    Git-->>CI: Trigger pipeline
    CI->>CI: Build, unit/integration tests, security scans
    CI->>AR: Publish versioned artifacts
    CI->>TF: Apply infra changes (Integration)
    TF-->>INT: Updated infra
    CI->>INT: Deploy app (blue/green if applicable)
    CI->>INT: Run e2e tests and health checks
    alt Passed
      CI->>TF: Plan/apply (Staging)
      CI->>STG: Deploy app
      CI->>STG: Run smoke tests
      CI-->>Dev: Await manual approval
      Dev->>CI: Approve promotion
      CI->>TF: Plan/apply (Production)
      CI->>PRD: Deploy app
      CI->>PRD: Invalidate CDN (UI)
    else Failed
      CI-->>Dev: Fail and notify
    end
```

Description: CI/CD builds and tests, applies Terraform per environment, deploys the application, runs tests, awaits approval for higher environments, and performs CDN invalidation for the UI. This ensures environment parity and controlled promotions.

```mermaid
sequenceDiagram
    participant CD as CodeDeploy
    participant ECS as ECS Service
    participant ALB as Load Balancer
    participant Blue as Blue TaskSet
    participant Green as Green TaskSet
    participant CW as CloudWatch Alarms

    CD->>ECS: Create Green task set
    ECS-->>Green: Start tasks
    CD->>ALB: Register Green with small weight
    ALB-->>Green: Health check
    alt Healthy
      CD->>ALB: Shift traffic Blue->Green gradually
      ALB-->>CW: Emit metrics
      alt Alarms clear
        CD->>ECS: Terminate Blue
      else Alarm triggered
        CD->>ALB: Rollback to Blue
        CD->>ECS: Stop Green
      end
    else Unhealthy
      CD->>ALB: Keep Blue serving
      CD->>ECS: Stop Green
    end
```

Description: Blue/green deployment creates a Green task set, shifts traffic gradually based on ALB health and CloudWatch alarms, and either completes by terminating Blue or rolls back if alarms fire.

### QA-8: Monitorability
```mermaid
sequenceDiagram
    participant API as Backend API
    participant PQS as Price Query Service
    participant PCS as Price Change Service
    participant CW as CloudWatch Metrics
    participant AL as CloudWatch Alarms
    participant OPS as Ops On-call

    API->>PQS: GET /prices
    PQS->>CW: PutMetric query_latency_ms
    API->>PCS: POST commit
    PCS->>CW: PutMetric price_publication_latency_ms
    CW->>AL: Evaluate SLO burn-rate
    alt Breach detected
      AL-->>OPS: Page on-call
    else Within SLO
      AL-->>API: No action
    end
```

Description: Services emit key metrics; alarms evaluate burn-rate and notify on-call when thresholds are breached.

### QA-9: Testability
```mermaid
sequenceDiagram
    participant TR as Test Runner
    participant TC as Testcontainers
    participant APP as Backend API
    participant DB as PostgreSQL

    TR->>TC: Start PostgreSQL container
    TC-->>DB: Ready
    TR->>APP: Start with test profile
    TR->>APP: Call REST endpoint
    APP->>DB: Query/Update
    DB-->>APP: Result
    APP-->>TR: Response
    TR->>TR: Assertions pass
```

Description: Integration tests spin up a real PostgreSQL using Testcontainers, start the service with a test profile, exercise endpoints, and assert responses deterministically.

## 8. Interfaces

### 8.1 REST API v1 Endpoints

| Endpoint | Method | Description |
|---|---|---|
| /api/v1/hotels | POST | Create a hotel |
| /api/v1/hotels/{hotelId} | PUT | Update a hotel |
| /api/v1/hotels | GET | List hotels (pagination) |
| /api/v1/hotels/{hotelId}/room-types/{code} | PUT | Upsert a room type for a hotel |
| /api/v1/hotels/{hotelId}/rates/{code} | PUT | Upsert a rate for a hotel |
| /api/v1/hotels/{hotelId}/rates | GET | List rates for a hotel |
| /api/v1/price-changes:simulate | POST | Simulate price changes for a hotel/date |
| /api/v1/price-changes:commit | POST | Commit price changes (uses Idempotency-Key header) |
| /api/v1/prices | GET | Query prices by hotel/date and optional roomType/rate; supports pagination |

AuthZ: JWT-based; per-hotel permissions enforced. Admins can mutate; others read-only.

### 8.2 Application Ports

| Port | Methods |
|---|---|
| HotelManagementUseCase | createHotel(HotelDto); updateHotel(hotelId, HotelDto); listHotels(PageRequest); upsertRoomType(hotelId, RoomTypeDto); upsertRate(hotelId, RateDto); listRates(hotelId) |
| PriceChangeUseCase | simulatePriceChange(PriceChangeRequestDto); commitPriceChange(PriceChangeRequestDto, idempotencyKey) |
| PriceQueryUseCase | getPrice(PriceQueryDto); listPrices(PriceFilterDto, PageRequest) |
| IdentityPort | getUserPermissions(); hasPermission(hotelId, permission) |

### 8.3 Repository Ports

| Port | Key operations |
|---|---|
| HotelRepository | save, findById, findByCode, list(page) |
| RoomTypeRepository | save, findByHotelAndCode, listByHotel |
| RateRepository | save, findByHotelAndCode, listByHotel |
| CalculationRuleRepository | listByRate, replaceForRate |
| PriceRepository | findOne(hotelId, date, roomType, rate), findPage(hotelId, date, filter, page), batchUpsert(hotelId, date, prices) |

### 8.4 Cache Ports

| Port | Key operations |
|---|---|
| PriceCache | getPrice(key), putPrice(key, PriceDto, ttl) |

## 9. Design decisions

| Driver | Decision | Rationale | Discarded alternative |
|---|---|---|---|
| CRN-1, QA-6, QA-9 | Adopt Hexagonal (Ports & Adapters) for Backend API | Separates domain from infrastructure; improves modifiability and testability | Layered-only architecture tightly coupling controllers and persistence |
| CON-5, QA-6 | REST API with versioning (`/api/v1`) and OpenAPI | Meets REST-only constraint for MVP; eases evolution and client alignment | gRPC-first in MVP (conflicts with CON-5) |
| CON-2, QA-5 | Use AWS Cognito with JWT validation in API | Managed IdP reduces custom auth; aligns with security needs | Custom-built auth/IdP |
| CON-6 | Deploy Backend on ECS Fargate behind ALB | Cloud-native, low ops overhead; suits Spring Boot services | Self-managed EC2 or EKS for Iteration 1 (higher complexity) |
| CON-2 | Use Amazon RDS PostgreSQL | Managed relational DB with strong consistency for core domain | Self-managed PostgreSQL/EC2; NoSQL as primary store |
| QA-7, CON-9 | Manage config via SSM Parameter Store and secrets via Secrets Manager | Environment parity without code changes; secure secret handling | Env files embedded in images |
| QA-8 | Establish observability baseline with CloudWatch logs/metrics and health endpoints | Early visibility; supports deployability and reliability | Postpone observability |
| HPS-4, QA-6 | `Hotel` aggregate root with owned `RoomType`, `Rate`, `CalculationRule` | Enforces invariants and transactional consistency within hotel scope | Separate aggregates with cross-aggregate constraints |
| HPS-4, QA-9 | Testcontainers for PostgreSQL in integration tests | Realistic integration tests independent of external systems | In-memory H2 leading to behavior mismatches |
| HPS-4 | Flyway for database migrations | Repeatable schema evolution and environment parity | Ad-hoc SQL scripts |
| HPS-4 | JPA/Hibernate with optimistic locking (`@Version`) | Prevents lost updates with low contention overhead | Pessimistic locking by default |
| HPS-4, QA-5 | Resource-level authZ based on hotel permissions from JWT | Enforces least-privilege at resource scope | Role-only checks |
| HPS-4 | RFC 7807 Problem Details for error responses | Consistent client error handling and tooling support | Custom error payloads |
| HPS-3, QA-3, QA-4 | Cache-aside Redis with TTL+jitter and stampede protection | Improves availability and scalability of read path | No caching |
| HPS-3, QA-4 | Read-optimized projections and covering indexes | Lower latency and DB load for queries | Full entity materialization |
| HPS-3, QA-3 | Rate limiting/throttling at gateway | Protects uptime during bursts | No limits |
| HPS-3, QA-4 | Optional DB read replicas | Scale-out reads without write impact | Single primary only |
| HPS-2, QA-2 | Transactional outbox + SQS with DLQ for CMS publication | Guarantees eventual delivery with retries and DLQ | Direct sync CMS call on commit |
| HPS-2, QA-2 | Idempotent CMS publish with Idempotency-Key and backoff+jitter | Avoids duplicates and retry storms | Non-idempotent requests |
| HPS-2, QA-1 | Stateless `PriceCalculator` with ordered rule pipeline and precedence | Deterministic, fast, testable; enables p95 < 100 ms internal publication | Embedding logic in entities |
| HPS-2, QA-1 | Pre-fetch calculation context and batch upsert prices | Minimizes round-trips and transaction time | Row-by-row writes and chatty reads |
| HPS-2, QA-1 | Composite unique index on (hotel_id, date, rate_id, room_type_id) | Ensures uniqueness and speeds upserts/lookups | Non-covering indexes |
| HPS-2 | Idempotent commit via Idempotency-Key | Safe retries; avoids duplicates | No idempotency control |
| QA-8 | Instrument compute and commit with timers | Provides end-to-end publication latency metric | Manual sampling only |
| HPS-1, QA-5 | OAuth2/OIDC Authorization Code with PKCE via Cognito Hosted UI | Secure browser login; reduces token leakage risk | Implicit flow |
| QA-5 | Backend JWT validation via JWKS with caching and rotation | Standards-based verification; supports key rotation | Hard-coded keys |
| QA-5 | Enforce scopes (least privilege) and per-hotel permissions from JWT claims | Aligns with security and domain authorization | Role-only checks |
| QA-5 | Angular route guards and HTTP interceptor for token attachment | Consistent client-side enforcement | Ad-hoc per-component checks |
| QA-7, CRN-5 | Terraform IaC for networking, ECS, ALB, RDS, SQS, ElastiCache, S3/CloudFront, SSM/Secrets | Reproducible infra and environment parity | Manual console provisioning |
| QA-7 | Blue/green deployments on ECS with CodeDeploy | Zero-downtime rollout and quick rollback | In-place rolling updates only |
| QA-7 | CloudFront invalidations after UI deploy | Ensures fresh assets post-deploy | Cache expiry only |
| QA-7 | Parameter Store + Secrets Manager for externalized config | No code changes across environments | Env vars baked into images |
| QA-7 | Flyway migrations gated by approvals in higher environments | Safe DB evolution and parity | Manual SQL application |
| QA-7, QA-8 | CloudWatch dashboards/alarms for RED/SLOs and DLQ depth | Operational visibility and alerting | Logs-only |
| QA-1/QA-3/QA-4 | Code-based load tests (Gatling/Locust) and SLO burn-rate alerts | Validates performance/availability at scale | Manual or ad-hoc testing |
| QA-4 | Autoscaling by latency/QPS plus CPU with cooldowns | Maintains latency under varying load | CPU-only scaling |
| QA-8 | Synthetic monitoring for query API | Proactive uptime measurement | Reactive alerts only |
| QA-8 | Chaos experiments (AWS FIS) for DB/CMS/cache impairments | Validates resilience and runbooks | No fault injection |


