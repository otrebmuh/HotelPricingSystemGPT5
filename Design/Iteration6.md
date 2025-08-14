## Attribute Driven Design — Iteration 6

### Step 2: Establish Iteration Goal by Selecting Drivers

**Iteration goal (from `Design/IterationPlan.md`):** Implement security and access control end-to-end.

**Selected drivers for this iteration:**
- User story: HPS-1 Log In (Cognito SSO), enforce per-hotel permissions in UI/API
- Quality attributes: QA-5 Security (least privilege; authN/authZ in UI/API)
- Constraints (contextual): CON-2 AWS Cognito; CON-7 Angular; CON-5 REST-only initially
- Supporting: QA-9 Testability (security-focused integration tests)

Please confirm to proceed to Step 3.

### Step 3: Choose One or More Elements of the System to Refine

Selected elements to refine for HPS-1 and QA-5:
- Frontend (Angular): Cognito Hosted UI integration (Authorization Code + PKCE), token storage (memory), interceptors, and route guards
- Backend API: JWT validation (JWKS cache), audience/issuer checks, scope enforcement, per-hotel permission enforcement
- Authorization model: roles plus per-hotel permissions mapping from JWT claims
- Error handling: standardized 401/403 responses (RFC 7807) and login redirects on the UI
- Test setup: integration tests for protected endpoints and permission checks

Out of scope: SCIM user lifecycle automation; fine-grained ABAC beyond per-hotel permissions.

Please confirm to proceed to Step 4.

### Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

| Selected Design Concept | Rationale for selection | Discarded alternatives |
|---|---|---|
| OAuth2/OIDC Authorization Code with PKCE via Cognito Hosted UI | Best practice for browser-based apps; reduces token leakage risk | Implicit flow |
| Backend JWT verification using JWKS with cache and rotation | Standards-based, minimal coupling to IdP; supports key rotation | Hard-coded keys |
| Role + resource permission claims in JWT | Enables per-hotel authorization at API and UI | Backend-only ACL without JWT claims |
| Principle of least privilege via scopes | Limit access to only required operations | Broad admin role everywhere |
| RFC 7807 Problem Details for 401/403 | Consistent error responses | Custom error payloads |
| Angular route guards + HTTP interceptor | Enforce auth on navigation and attach tokens | Manual auth checks per component |

Please confirm to proceed to Step 5.

### Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Instantiation decision | Rationale |
|---|---|
| Angular integrates with Cognito Hosted UI (Auth Code + PKCE) | Standards-based login; secure token acquisition |
| Store tokens in memory; refresh using refresh tokens in HTTPS-only secure context | Reduce XSS risk; avoid localStorage/sessionStorage |
| Angular HTTP interceptor adds `Authorization: Bearer` header; route guards check auth | Uniform token attachment and navigation enforcement |
| API validates JWT (issuer, audience, signature) using JWKS cache; enforces scopes | Secure authN and coarse-grained authZ |
| API enforces per-hotel permissions via `IdentityPort` mapping JWT claims | Resource-level authZ aligned with domain |
| Standardize 401/403 responses using RFC 7807 | Consistent client handling |

Allocated responsibilities:
- UI: handle login redirects, token storage/refresh, route protection, and attach tokens.
- API: authenticate/authorize requests; extract claims to permissions model; enforce per-hotel permissions in use cases.

Interfaces and contracts:
- JWT claims expectations
  - `sub`, `iss`, `aud`, `exp`, `scope`
  - Custom: `hotel_permissions`: array of `{hotelId, permissions[]}`
- IdentityPort
  - `getUserPermissions(): Set<HotelPermission>`
  - `hasPermission(hotelId, permission): boolean`

Sequence diagrams added to Architecture document (HPS-1, QA-5) for login/token validation (see Architecture.md).

Please review before proceeding to Step 6.

### Step 6: Record Design Decisions

Added the following to `Design/Architecture.md` Design Decisions:
- OAuth2/OIDC Authorization Code with PKCE via Cognito Hosted UI (HPS-1, QA-5)
- Backend JWT validation via JWKS with caching and rotation (QA-5)
- Enforce scopes and per-hotel permissions from JWT claims (QA-5)
- Angular route guards and HTTP interceptor for token attachment (QA-5)
- RFC 7807 Problem Details for 401/403 (QA-5)

Please confirm to proceed to Step 7.

### Step 7: Analyze if Decisions Satisfy the Drivers

| Driver | Analysis result |
|---|---|
| HPS-1 Log In | Satisfied — Cognito Hosted UI with PKCE integrated; token handling and UI enforcement defined |
| QA-5 Security | Satisfied — JWT validation via JWKS, scopes, per-hotel permissions, standardized 401/403 |
| QA-9 Testability | Partially satisfied — Plan for security-focused integration tests; requires implementation with mocked JWKS and token fixtures |

Next steps: define JWT claim schema (`hotel_permissions`) with IdP team; implement integration tests with mocked JWKS and token scenarios.


