## Attribute Driven Design — Iteration 7

### Step 2: Establish Iteration Goal by Selecting Drivers

**Iteration goal (from `Design/IterationPlan.md`):** Deployment automation and environment parity hardening.

**Selected drivers for this iteration:**
- Quality attribute: QA-7 Deployability (no code changes across environments; CI/CD, blue/green or canary where feasible; centralized config/secrets)
- Constraints: CON-6 Cloud-native; CON-9 No IaC tooling restrictions; CON-3 Git-based hosting
- Concern: CRN-5 Set up continuous deployment infrastructure

Please confirm to proceed to Step 3.

### Step 3: Choose One or More Elements of the System to Refine

Selected elements to refine for QA-7 and CRN-5:
- CI/CD pipeline: build, test, security scans, artifact versioning, environment promotions (Dev → Integration → Staging → Prod)
- Infrastructure as Code (Terraform): VPC/baseline networking, ECS Fargate service for API, ALB, S3+CloudFront for UI, RDS, ElastiCache (optional), SQS+DLQ, Parameter Store/Secrets
- Environment configuration: externalized config via SSM/Secrets; per-environment variables and feature flags
- Deployment strategies: blue/green for API (ECS), invalidation strategy for CloudFront; canary supported via weighted target groups if needed
- Database migrations: Flyway automated in pipeline with guardrails (approval in Staging/Prod)
- Observability: log/metric shipping (CloudWatch dashboards/alarms), synthetic checks for `/health`
- Backup/restore: RDS automated backups, parameterized retention; S3 versioning
- Runbooks: rollback procedures, DLQ handling, incident response

Out of scope: multi-region active-active.

Please confirm to proceed to Step 4.

### Step 4: Choose One or More Design Concepts That Satisfy the Selected Drivers

| Selected Design Concept | Rationale for selection | Discarded alternatives |
|---|---|---|
| Git-based CI/CD with trunk-based development and short-lived branches | Fast feedback, fewer merge conflicts, continuous delivery | Long-lived release branches |
| Terraform IaC with remote state and workspaces | Reproducible infra; environment isolation; no IaC tooling restrictions | Manual console provisioning |
| Blue/green deployments on ECS with CodeDeploy | Zero-downtime releases; easy rollback | In-place rolling updates |
| CloudFront invalidations for UI deploys | Ensure users receive latest assets | Rely on cache expiry only |
| Parameter Store + Secrets Manager for config | Externalized, secure config; supports QA-7 | Env vars baked into images |
| Automated Flyway migrations gated by approvals in higher envs | Safe DB evolution; environment parity | Manual SQL application |
| CloudWatch alarms and dashboards (RED, SLOs) | Visibility and alerting for uptime and latency | Logs-only monitoring |
| Canary support via weighted target groups (optional) | Gradual rollout with quick abort | All-or-nothing deploys |

Please confirm to proceed to Step 5.

### Step 5: Instantiate Architectural Elements, Allocate Responsibilities, and Define Interfaces

| Instantiation decision | Rationale |
|---|---|
| Define CI/CD stages: build → unit/integration tests → security scans → package → deploy to Integration → e2e tests → promote to Staging → manual approval → deploy to Prod | Enforces quality gates and environment promotions |
| Terraform modules for network, ECS service, ALB, RDS, SQS, ElastiCache, S3/CloudFront, SSM/Secrets | Reusable, consistent infra across environments |
| ECS blue/green with CodeDeploy and automatic health checks | Zero-downtime and fast rollback |
| CloudFront invalidation step post UI deploy | Ensures fresh assets globally |
| Parameter Store/Secrets per env; app reads at startup | No code changes between environments (QA-7) |
| Flyway migrations run in pipeline before service rollout; gated in Staging/Prod | Controlled schema evolution |
| CloudWatch dashboards and alarms (SLA/SLOs; error rates; latency; queue DLQ depth) | Operational visibility |
| Backups: configure RDS automated backups and S3 versioning/lifecycle | Disaster recovery and cost control |

Allocated responsibilities:
- CI/CD: orchestrate builds, tests, security checks, deployments, and promotions.
- IaC: manage creation and updates of infra resources per environment.
- Runtime: ECS/ALB health checks determine rollout success; alarms trigger notifications.

Interfaces/Artifacts:
- Terraform variables for env-specific config (e.g., DB sizes, min/max tasks).
- CI/CD pipeline config (YAML) defining stages, approvals, and artifact versions.
- Runbooks documenting rollback and DLQ remediation.

Please confirm to proceed to Step 6.

### Step 6: Record Design Decisions

Added the following to `Design/Architecture.md` Design Decisions:
- Terraform IaC for core resources (networking, ECS/ALB, RDS, SQS, ElastiCache, S3/CloudFront, SSM/Secrets)
- Blue/green deployments on ECS with CodeDeploy; CloudFront invalidations for UI
- Externalized config via SSM/Secrets; Flyway migrations gated in Staging/Prod
- CloudWatch dashboards and alarms for RED/SLOs and DLQ depth

Please confirm to proceed to Step 7.

### Step 7: Analyze if Decisions Satisfy the Drivers

| Driver | Analysis result |
|---|---|
| QA-7 Deployability | Satisfied — IaC, CI/CD flow, blue/green/canary options, externalized config, and Flyway gating defined |
| CRN-5 Continuous deployment infrastructure | Satisfied — Pipeline stages, approvals, and rollback strategies documented |
| CON-3/CON-6/CON-9 | Satisfied — Git-based CI/CD assumed; cloud-native AWS services; no IaC tooling restrictions leveraged |

Next steps: finalize pipeline YAML and Terraform module structure; define alarm thresholds and SLO alerting; document rollback and DLQ runbooks in ops repo.


