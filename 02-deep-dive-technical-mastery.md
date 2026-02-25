# 🔧 Deep Dive 02 — Technical Mastery

> Patterns, anti-patterns, and hands-on frameworks for designing systems that survive production.

---

## Table of Contents

1. [Architecture Patterns — When & Why](#1-architecture-patterns--when--why)
2. [Integration Patterns](#2-integration-patterns)
3. [Data Architecture](#3-data-architecture)
4. [Cloud Architecture](#4-cloud-architecture)
5. [Security Architecture](#5-security-architecture)
6. [Performance Engineering](#6-performance-engineering)
7. [Observability Design](#7-observability-design)
8. [Architecture Anti-Patterns](#8-architecture-anti-patterns)

---

# 1. Architecture Patterns — When & Why

## Pattern Selection Decision Tree

```mermaid
flowchart TD
    A["New System"] --> B{"Team size?"}
    B -- "≤5" --> C{"Is domain<br/>complex?"}
    C -- No --> D["🟢 Monolith"]
    C -- Yes --> E["🟡 Modular Monolith"]
    B -- "6-20" --> F{"Multiple teams<br/>independent releases?"}
    F -- No --> E
    F -- Yes --> G["🟡 Microservices"]
    B -- ">20" --> H{"Multiple domains<br/>/ bounded contexts?"}
    H -- Yes --> G
    H -- No --> I["🟡 Modular Monolith<br/>+ Extract hot paths"]
    
    G --> J{"Need async<br/>processing?"}
    J -- Yes --> K["🔴 Event-Driven<br/>+ Microservices"]
    J -- No --> L["🟡 Request-Response<br/>Microservices"]
```

## Deep Comparison

### Monolith

```
┌─────────────────────────────────────┐
│              Monolith               │
│  ┌──────┐ ┌──────┐ ┌──────┐       │
│  │ Auth │ │Orders│ │Users │  ...   │
│  └──────┘ └──────┘ └──────┘       │
│           Single DB                 │
│        ┌──────────┐                │
│        │ Database │                │
│        └──────────┘                │
└─────────────────────────────────────┘
```

| ✅ Pros | ❌ Cons |
|---|---|
| Simple deployment | Single point of failure |
| Easy to debug (single process) | Scales entire app, not just hot path |
| No network latency between modules | Team coupling |
| Easy transactions | Technology lock-in |

**Best for:** MVP, small teams (≤5), clear domain, rapid prototyping.

### Modular Monolith

```
┌─────────────────────────────────────┐
│         Modular Monolith            │
│  ┌─────────┐ ┌─────────┐          │
│  │ Module A │ │ Module B │  ...    │
│  │ (public  │ │ (public  │         │
│  │  API)    │ │  API)    │         │
│  └────┬─────┘ └────┬─────┘         │
│       │             │               │
│  ┌────▼─────┐ ┌────▼─────┐         │
│  │ Schema A │ │ Schema B │         │
│  └──────────┘ └──────────┘         │
│        Shared Database              │
└─────────────────────────────────────┘
```

| ✅ Pros | ❌ Cons |
|---|---|
| Clear module boundaries | Requires discipline |
| Easy to extract to microservice later | Still single deploy |
| Transactions across modules | Shared DB can become bottleneck |
| Simpler ops than microservices | Not independent scaling |

**Best for:** Medium teams (5–15), growing complexity, path to microservices.

### Microservices

```
┌──────────┐  ┌──────────┐  ┌──────────┐
│ Service A│  │ Service B│  │ Service C│
│  ┌────┐  │  │  ┌────┐  │  │  ┌────┐  │
│  │ DB │  │  │  │ DB │  │  │  │ DB │  │
│  └────┘  │  │  └────┘  │  │  └────┘  │
└─────┬────┘  └─────┬────┘  └─────┬────┘
      │             │             │
      └─────────────┼─────────────┘
              API Gateway
```

| ✅ Pros | ❌ Cons |
|---|---|
| Independent deployment | Distributed system complexity |
| Independent scaling | Network latency |
| Technology diversity | Data consistency challenges |
| Team autonomy | Operational overhead |

**Best for:** Large teams (15+), multi-domain, need independent release cycles.

### Event-Driven Architecture

```
┌──────────┐    ┌─────────────┐    ┌──────────┐
│ Producer │───►│ Event Broker │───►│ Consumer │
│          │    │ (Kafka, RMQ) │    │          │
└──────────┘    └──────┬──────┘    └──────────┘
                       │
                       ▼
                ┌──────────┐
                │ Consumer │
                │ 2        │
                └──────────┘
```

| ✅ Pros | ❌ Cons |
|---|---|
| Loose coupling | Event ordering complexity |
| Async scalability | Harder to debug |
| Event replay | Eventual consistency |
| Natural audit trail | Schema evolution challenges |

**Best for:** High-throughput async workflows, audit requirements, system decoupling.

---

# 2. Integration Patterns

## Integration Style Decision

| Pattern | Use When | Protocol |
|---|---|---|
| **REST API** | Standard CRUD, synchronous, external consumers | HTTP/JSON |
| **GraphQL** | Complex querying, multiple front-ends with different data needs | HTTP/JSON |
| **gRPC** | Internal service-to-service, high performance | HTTP/2 + Protobuf |
| **Message Queue** | Async processing, load leveling, decoupling | AMQP, Kafka |
| **Webhooks** | Event notification to external systems | HTTP callback |
| **File Transfer** | Bulk data exchange with legacy systems | SFTP, S3 |
| **Database Integration** | ⚠️ Last resort — shared database | SQL |

## API Design Principles

### REST API Checklist 📋

```markdown
## API Design Review Checklist

### Naming
- [ ] Resources are nouns, not verbs (/orders, not /getOrders)
- [ ] Plural nouns for collections (/users, not /user)
- [ ] Nested resources for relationships (/users/{id}/orders)

### Operations
- [ ] GET for read (idempotent, cacheable)
- [ ] POST for create
- [ ] PUT for full update
- [ ] PATCH for partial update
- [ ] DELETE for removal

### Responses
- [ ] Consistent response envelope
- [ ] Proper HTTP status codes (201 Created, 404 Not Found, etc.)
- [ ] Pagination for list endpoints (cursor-based preferred)
- [ ] HATEOAS links where appropriate

### Versioning
- [ ] Version in URL (/v1/) or header (Accept-Version)
- [ ] Deprecation policy documented

### Security
- [ ] Authentication (OAuth 2.0 / API key)
- [ ] Rate limiting
- [ ] Input validation
- [ ] CORS configured

### Documentation
- [ ] OpenAPI / Swagger spec available
- [ ] Examples for every endpoint
- [ ] Error response catalog
```

## The Saga Pattern (Distributed Transactions)

When you split into microservices, you lose database transactions. Use the **Saga Pattern**.

### Choreography (Event-based)

```mermaid
sequenceDiagram
    participant Order
    participant Payment
    participant Inventory
    participant Shipping

    Order->>Payment: OrderCreated event
    Payment->>Inventory: PaymentCompleted event
    Inventory->>Shipping: InventoryReserved event
    Shipping->>Order: ShippingScheduled event

    Note over Payment: If PaymentFailed →
    Payment->>Order: PaymentFailed (compensate)
```

### Orchestration (Central coordinator)

```mermaid
sequenceDiagram
    participant Saga as Saga Orchestrator
    participant Order
    participant Payment
    participant Inventory

    Saga->>Order: Create Order
    Order-->>Saga: OK
    Saga->>Payment: Process Payment
    Payment-->>Saga: OK
    Saga->>Inventory: Reserve Stock
    Inventory-->>Saga: FAILED
    Saga->>Payment: Refund Payment (compensate)
    Saga->>Order: Cancel Order (compensate)
```

| | Choreography | Orchestration |
|---|---|---|
| **Coupling** | Loose, events only | Tighter, central coordinator |
| **Visibility** | Harder to trace | Clear flow in orchestrator |
| **Complexity** | Grows with number of steps | Centralized but orchestrator is complex |
| **Best for** | Simple sagas (2-3 steps) | Complex sagas (4+ steps) |

---

# 3. Data Architecture

## Database Selection Guide

| Database Type | Best For | Examples | Watch Out |
|---|---|---|---|
| **Relational (SQL)** | Structured data, transactions, complex queries | PostgreSQL, MySQL | Scaling writes horizontally |
| **Document** | Semi-structured, flexible schema, rapid iteration | MongoDB, CouchDB | Lack of joins, data duplication |
| **Key-Value** | Caching, sessions, simple lookups | Redis, DynamoDB | No complex queries |
| **Column-Family** | Time-series, high write throughput | Cassandra, ScyllaDB | Read patterns must match partition design |
| **Graph** | Relationships-first queries | Neo4j, Neptune | Not great for bulk analytics |
| **Search** | Full-text search, log analysis | Elasticsearch, Meilisearch | Not a primary data store |
| **Vector** | AI embeddings, similarity search | Qdrant, Pinecone, pgvector | New ecosystem, evolving |

## Data Modeling Principles

### Polyglot Persistence

Use the **right database for each job**. A single app might use:

```
┌──────────────────────────────────────┐
│            Application               │
│                                      │
│  Transactions → PostgreSQL           │
│  Caching      → Redis                │
│  Search       → Elasticsearch        │
│  Files        → S3 / Object Storage  │
│  Analytics    → ClickHouse / BigQuery│
│  AI Vectors   → Qdrant / pgvector   │
└──────────────────────────────────────┘
```

### Data Consistency Spectrum

```
Strong Consistency ◄────────────────────────► Eventual Consistency

ACID Transactions       Read-your-writes       Async replication
Single DB               Causal consistency     Event-driven sync
Pessimistic locking     Optimistic locking     CQRS  
                                               
Slower, simpler         Middle ground          Faster, complex
```

> 💡 **SA Rule:** Default to strong consistency. Relax only when you can explain why and what happens during inconsistency windows.

---

# 4. Cloud Architecture

## The Well-Architected Framework (Common Across AWS/Azure/GCP)

| Pillar | Key Question | SA Focus |
|---|---|---|
| **Operational Excellence** | Can we run and monitor this? | Runbooks, alerts, incident process |
| **Security** | Is it secure by default? | IAM, encryption, network segmentation |
| **Reliability** | Does it survive failures? | Multi-AZ, auto-scaling, DR plan |
| **Performance** | Is it fast enough? | Right-sizing, caching, CDN |
| **Cost Optimization** | Are we wasting money? | Reserved instances, right-sizing, tagging |
| **Sustainability** | Is it environmentally efficient? | Right-sizing, serverless where appropriate |

## Multi-Region / DR Strategy

| Strategy | RPO | RTO | Cost | Complexity |
|---|---|---|---|---|
| **Backup & Restore** | Hours | Hours | 💲 | Low |
| **Pilot Light** | Minutes | 30+ min | 💲💲 | Medium |
| **Warm Standby** | Seconds | Minutes | 💲💲💲 | Medium-High |
| **Active-Active** | ~0 | ~0 | 💲💲💲💲 | High |

> RPO = Recovery Point Objective (data loss tolerance)
> RTO = Recovery Time Objective (downtime tolerance)

## Cloud Cost Estimation Template 📋

```markdown
# Cloud Cost Estimate — [Project Name]

## Compute
| Resource | Spec | Qty | Monthly Cost |
|---|---|---|---|
| App Servers | 4 vCPU, 16GB | 3 | $XXX |
| Worker Nodes | 2 vCPU, 8GB | 2 | $XXX |

## Storage
| Type | Size | Monthly Cost |
|---|---|---|
| Database (SSD) | 500 GB | $XXX |
| Object Storage | 2 TB | $XXX |

## Network
| Type | Estimate | Monthly Cost |
|---|---|---|
| Data Transfer Out | 500 GB/mo | $XXX |
| Load Balancer | 1 | $XXX |

## Other
| Service | Monthly Cost |
|---|---|
| CDN | $XXX |
| Monitoring | $XXX |
| Managed Kafka | $XXX |

## Summary
| Environment | Monthly | Annual |
|---|---|---|
| Production | $XXX | $XXX |
| Staging | $XXX | $XXX |
| Dev | $XXX | $XXX |
| **Total** | **$XXX** | **$XXX** |

## Cost Optimization Notes
- Use reserved instances for prod (save ~30%)
- Auto-scale workers: min 1, max 5
- Use spot/preemptible for batch processing
```

---

# 5. Security Architecture

## Security by Design Principles

| Principle | What It Means | SA Action |
|---|---|---|
| **Least Privilege** | Only the minimum permissions needed | Define IAM roles per service |
| **Defense in Depth** | Multiple security layers | WAF + API auth + service mesh + DB ACL |
| **Zero Trust** | Never trust, always verify | mTLS between services, token validation |
| **Fail Secure** | On error, deny access | Default deny policies |
| **Separation of Duties** | No single person can do everything | Require 2 approvals for prod deploy |

## Threat Modeling — STRIDE

| Threat | Description | Mitigation |
|---|---|---|
| **S**poofing | Pretending to be someone else | Strong authentication (MFA, OAuth) |
| **T**ampering | Modifying data in transit/rest | Encryption, HMAC, checksums |
| **R**epudiation | Denying an action | Audit logs, non-repudiation tokens |
| **I**nformation Disclosure | Exposing confidential data | Encryption, access control, masking |
| **D**enial of Service | Making system unavailable | Rate limiting, auto-scaling, CDN |
| **E**levation of Privilege | Gaining unauthorized access | RBAC, input validation, principle of least privilege |

### Threat Model Template 📋

```markdown
# Threat Model — [Component/Feature Name]

## System Description
Brief description and data flow diagram

## Assets
| Asset | Classification | Location |
|---|---|---|
| User PII | Confidential | PostgreSQL, encrypted at rest |
| API Keys | Secret | Vault / AWS Secrets Manager |
| Order Data | Internal | PostgreSQL |

## Threat Analysis (STRIDE)
| ID | Threat | Category | Risk (1-5) | Mitigation | Status |
|---|---|---|---|---|---|
| T1 | Attacker steals JWT | Spoofing | 4 | Short expiry, refresh rotation | Implemented |
| T2 | SQL injection | Tampering | 5 | Parameterized queries, WAF | Implemented |
| T3 | API abuse / DDoS | DoS | 3 | Rate limiting, CloudFront | Planned |
```

---

# 6. Performance Engineering

## Performance Budget Template

| Metric | Target | Measurement | Tool |
|---|---|---|---|
| First Contentful Paint | < 1.5s | Frontend load | Lighthouse |
| API P50 latency | < 100ms | Backend response | APM |
| API P95 latency | < 300ms | Backend response | APM |
| API P99 latency | < 1s | Backend response | APM |
| Throughput | > 1000 RPS | Sustained load | k6, Locust |
| Error rate | < 0.1% | Production | Monitoring |
| Database query time | < 50ms (P95) | DB response | Slow query log |

## Caching Strategy Layers

```
User's Browser     ──►  CDN          ──►  API Gateway    ──►  App Cache     ──►  Database
(Service Worker,       (CloudFront,      (Response         (Redis,             (Query
 Browser Cache)         Cloudflare)       Cache)            Memcached)          Cache)

TTL: minutes          TTL: hours        TTL: seconds      TTL: minutes        N/A
Hit rate: ~60%        Hit rate: ~80%    Hit rate: ~50%    Hit rate: ~90%      Always fresh
```

## Load Testing Strategy

```markdown
## Load Test Plan — [Feature/System]

### Test Types
1. **Smoke Test** — 1-5 users, verify basic functionality
2. **Load Test** — Expected peak load (e.g., 500 concurrent)
3. **Stress Test** — 2× expected peak, find breaking point
4. **Soak Test** — Normal load for 4-8 hours, find memory leaks

### Key Scenarios
| # | Scenario | Concurrent Users | Duration | Target |
|---|---|---|---|---|
| 1 | Login + Browse | 500 | 10 min | P95 < 300ms |
| 2 | Search + Filter | 200 | 10 min | P95 < 500ms |
| 3 | Checkout Flow | 100 | 10 min | P95 < 1s |
| 4 | Soak Test (mixed) | 300 | 4 hours | No memory leak |

### Pass/Fail Criteria
- P95 latency ≤ target for each scenario
- Error rate < 0.5%
- No memory growth over soak test
- CPU utilization < 75% at peak
```

---

# 7. Observability Design

## The Three Pillars

| Pillar | Purpose | Tool Examples |
|---|---|---|
| **Logs** | What happened (event record) | ELK, Loki, CloudWatch |
| **Metrics** | How much / how fast (aggregated numbers) | Prometheus, Datadog, CloudWatch |
| **Traces** | How a request flows across services | Jaeger, Tempo, X-Ray |

## Observability Checklist 📋

```markdown
## Observability Review — [Service Name]

### Logging
- [ ] Structured JSON logs (not plain text)
- [ ] Correlation ID propagated across services
- [ ] Log levels used correctly (ERROR, WARN, INFO, DEBUG)
- [ ] Sensitive data NOT logged (PII, tokens, passwords)
- [ ] Log retention policy defined

### Metrics
- [ ] RED metrics per service:
  - Rate (requests/sec)
  - Errors (error rate %)
  - Duration (latency histogram)
- [ ] Business metrics exposed (orders/min, signups/day)
- [ ] Infrastructure metrics (CPU, memory, disk, network)

### Tracing
- [ ] Distributed tracing enabled (OpenTelemetry)
- [ ] Trace context propagated across service boundaries
- [ ] Key spans annotated (DB queries, external API calls)
- [ ] Sampling strategy defined (e.g., 10% in prod)

### Alerting
- [ ] Alerts for SLO breaches (P95 latency, error rate)
- [ ] Alert routing to correct team (PagerDuty, Slack)
- [ ] Runbook linked to each alert
- [ ] Alert fatigue review (no noisy alerts)

### Dashboards
- [ ] Service health dashboard (RED metrics)
- [ ] Business KPI dashboard
- [ ] Infrastructure dashboard
- [ ] On-call dashboard (active incidents)
```

---

# 8. Architecture Anti-Patterns

| Anti-Pattern | What Goes Wrong | Fix |
|---|---|---|
| **Big Ball of Mud** | No structure, everything depends on everything | Define module boundaries, enforce with fitness functions |
| **Distributed Monolith** | Microservices that must deploy together | Identify coupling, introduce async events, define clear contracts |
| **Golden Hammer** | Using one tool for everything | Match tool to problem; polyglot persistence |
| **Resume-Driven Development** | Choosing tech to pad your resume | DACI + tech eval matrix |
| **Ivory Tower Architecture** | Architecture designed without developer input | Architecture workshops, pairing, iterative design |
| **Accidental Complexity** | Over-engineering for hypothetical scale | YAGNI — solve today's problem, design for tomorrow's |
| **Premature Optimization** | Optimizing before measuring | Profile first, optimize bottlenecks only |
| **Not Invented Here** | Building everything in-house | Wardley map — use commodity for commodity |
| **Cargo Cult Architecture** | Copying patterns without understanding why | First principles analysis |
| **Death by a Thousand Microservices** | Too many tiny services | Merge related services, align to bounded contexts |

### Anti-Pattern Detection Checklist

```markdown
## Architecture Health Check

- [ ] Can a new developer understand the system in < 1 week?
- [ ] Can you deploy one service without affecting others?
- [ ] Are there circular dependencies between modules/services?
- [ ] Is there a service that everything depends on? (God service)
- [ ] Can you explain each technology choice with a reason?
- [ ] Are you building something that you could buy/rent?
- [ ] Is the team spending > 30% of time on infrastructure?
```

---

*Previous: [01 — SA Mindset & Frameworks](./01-deep-dive-mindset-frameworks.md)*
*Next: [03 — Customer & Stakeholder Deep Dive](./03-deep-dive-customer-stakeholders.md)*
