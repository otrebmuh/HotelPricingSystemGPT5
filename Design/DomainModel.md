## Domain Model

This domain model reflects the core concepts required to support the prioritized user stories (HPS-2 Change Prices, HPS-3 Query Prices, HPS-4 Manage Hotels) and the clarified SLOs and constraints (internal publication p95 < 100 ms, eventual delivery to CMS, AWS/Cognito, Angular).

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

### Element catalog

| Element | Kind | Description | Key attributes | Relationships |
|---|---|---|---|---|
| User | Entity | System user (commercial or admin) authorized per hotel. | id, username, role | has many `HotelPermission`; submits `PriceChangeRequest`. |
| Role | Enum | Global user role. | ADMIN, COMMERCIAL | Referenced by `User`. |
| Hotel | Aggregate root | Hotel that offers room types and rates; holds tax rate context. | id, code, name, taxRate | contains `RoomType`, `Rate`; associated with `Price`. |
| RoomType | Entity | Category of rooms within a hotel. | id, code, name, capacity | belongs to `Hotel`; referenced by `Price`. |
| Rate | Entity | Price category definition; type determines calculation behavior. | id, code, name, type, active | belongs to `Hotel`; has `CalculationRule`; may reference base `Rate` for DERIVED. |
| RateType | Enum | Rate classification. | BASE, FIXED, DERIVED | Referenced by `Rate`. |
| CalculationRule | Entity/VO | Rule used to derive prices from base rate. | id, type, percentage, amount | owned by `Rate`; typed by `RuleType`. |
| RuleType | Enum | Types of calculation rules. | markup/discount, absolute, min/max, rounding | Referenced by `CalculationRule`. |
| Money | Value Object | Monetary value. | amount, currency | Used by `Price`. |
| LocalDateRange | Value Object | Inclusive date range. | start, end | Used by `PriceChangeRequest`. |
| Price | Entity | Price for a given hotel, room type, rate and date. | id, date, amount, taxInclusive | references `Hotel`, `RoomType`, `Rate`. |
| PriceChangeRequest | Entity | Request to simulate or commit price changes to base/fixed rates over dates. | id, dateRange, mode, createdAt | targets `Rate` and `Hotel`, requested by `User`, produces a `PriceChange`. |
| ChangeMode | Enum | Indicates simulation vs commit. | SIMULATION, COMMIT | Referenced by `PriceChangeRequest`. |
| PriceChange | Entity | Outcome of a change request (simulation or commit). | id, status, validationMessages | produced by `PriceChangeRequest`. |
| ChangeStatus | Enum | Result of a change. | SIMULATED, COMMITTED, FAILED | Referenced by `PriceChange`. |
|  |  |  |  |  |
| HotelPermission | Entity | Per-hotel permission for a user. | id, permission | links `User` to `Hotel`. |
| PermissionType | Enum | Permission scope for a hotel. | QUERY, CHANGE_PRICES, ADMIN | Referenced by `HotelPermission`. |

Notes:
- Prices are persisted and made queryable internally within the p95 < 100 ms SLO for a single hotel/date during normal load (QA-1). CMS integration and delivery mechanics are handled in integration/application layers and are not part of the core domain model.
- Admins manage hotels (`Hotel`, `RoomType`) and rate definitions (`Rate`, `CalculationRule`). Commercial users submit `PriceChangeRequest` to simulate/commit base or fixed rate changes.


