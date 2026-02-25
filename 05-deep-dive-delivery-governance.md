# 📦 Deep Dive 05 — Delivery & Governance

> How to ensure architecture is followed, technical debt is managed, projects stay healthy, and production launches succeed.

---

## Table of Contents

1. [Architecture Governance Framework](#1-architecture-governance-framework)
2. [Technical Debt Management System](#2-technical-debt-management-system)
3. [Risk Management — Advanced](#3-risk-management--advanced)
4. [Production Readiness & Launch](#4-production-readiness--launch)
5. [Incident Management for SAs](#5-incident-management)
6. [Estimation & Capacity Planning](#6-estimation--capacity-planning)
7. [Vendor & Technology Management](#7-vendor--technology-management)
8. [Compliance & Regulatory Architecture](#8-compliance--regulatory-architecture)

---

# 1. Architecture Governance Framework

## What Is Governance?

Governance is **not** bureaucracy. It's a system that ensures:
- Architecture decisions are **intentional** (not accidental)
- Standards are **followed** (not ignored)
- Deviations are **visible** (not hidden)
- Quality is **maintained** over time (not eroded)

## Governance Maturity Model

| Level | Name | Characteristics | SA Role |
|---|---|---|---|
| **0** | **None** | No standards, ad-hoc decisions | Introduce ADRs |
| **1** | **Informal** | Some standards, inconsistent enforcement | Create review checklist |
| **2** | **Defined** | Standards documented, periodic reviews | Establish regular reviews |
| **3** | **Measured** | Fitness functions, automated checks | Implement automated governance |
| **4** | **Optimized** | Continuous improvement, data-driven | Refine based on metrics |

## Governance Activities Calendar

```markdown
## Architecture Governance Calendar

### Per Decision
- [ ] ADR written and reviewed
- [ ] RACI for the decision defined
- [ ] Stakeholder impact assessed

### Per Sprint
- [ ] Design review for major features
- [ ] Architecture fitness functions passing
- [ ] Tech debt items tracked and prioritized

### Monthly
- [ ] Architecture board meeting
  - Review new ADRs
  - Assess standard compliance
  - Cross-project alignment
- [ ] Tech radar update (adopt/trial/assess/hold)

### Quarterly
- [ ] Tech debt review and prioritization
- [ ] Architecture fitness review
- [ ] Standards refresh
- [ ] Production readiness review (for upcoming launches)

### Annually
- [ ] Architecture vision and roadmap update
- [ ] Technology radar major refresh
- [ ] Skills gap analysis
- [ ] Vendor relationship review
```

## Architecture Fitness Functions

Automated tests that verify your architecture is healthy.

| Category | Fitness Function | Tool | Threshold |
|---|---|---|---|
| **Structure** | No circular dependencies | ArchUnit, Dependency-Cruiser | 0 cycles |
| **Structure** | Module boundary enforcement | ArchUnit | No cross-module imports |
| **Performance** | API P95 latency | APM / k6 | < 300ms |
| **Performance** | Page load time | Lighthouse | LCP < 2.5s |
| **Security** | No critical CVEs | Snyk, Trivy | 0 critical |
| **Security** | Secrets not in code | gitleaks, truffleHog | 0 findings |
| **Reliability** | Error rate | Monitoring | < 0.1% |
| **Reliability** | Test coverage for core paths | Jest, pytest | > 80% |
| **Cost** | Monthly cloud spend | Cloud billing | < budget + 10% |
| **API** | OpenAPI spec matches implementation | Spectral, Optic | 100% match |

### Implementing Fitness Functions — Pipeline Integration

```yaml
# Example CI pipeline stage
architecture-checks:
  stage: verify
  script:
    # Structural checks
    - npx dependency-cruiser --validate .dependency-cruiser.js src/
    
    # Security checks
    - trivy fs --severity HIGH,CRITICAL --exit-code 1 .
    - gitleaks detect --source . --exit-code 1
    
    # API contract checks  
    - npx @stoplight/spectral lint openapi.yaml
    
    # Performance budget
    - npx lighthouse-ci assert --preset=default
```

---

# 2. Technical Debt Management System

## Debt Classification

### The Technical Debt Register 📋

```markdown
# Technical Debt Register — [Project Name]
Last Updated: YYYY-MM-DD

| ID | Description | Type | Impact | Interest Rate | Effort to Fix | Priority | Owner | Status |
|---|---|---|---|---|---|---|---|---|
| TD-01 | Hardcoded config values | Code Debt | Medium | Low | 3 days | Should | Dev A | Open |
| TD-02 | No automated integration tests | Test Debt | High | High | 2 sprints | Must | QA Lead | In Progress |
| TD-03 | Monolithic database schema | Architecture Debt | Critical | Very High | 1 quarter | Must | SA | Planned |
| TD-04 | Outdated docs for API v2 | Doc Debt | Low | Low | 2 days | Could | Dev B | Open |
```

### Debt Types

| Type | Description | Example | Detection |
|---|---|---|---|
| **Code Debt** | Poor code quality, duplication | Copy-pasted logic across services | Static analysis, code review |
| **Architecture Debt** | Structural issues | Distributed monolith, circular deps | Fitness functions |
| **Test Debt** | Missing or inadequate tests | No integration tests for payment flow | Coverage reports |
| **Infrastructure Debt** | Manual ops, outdated infra | Manual deployments, no auto-scaling | Ops incident analysis |
| **Documentation Debt** | Missing or stale docs | API docs don't match implementation | Regular doc review |
| **Dependency Debt** | Outdated libraries | Using npm packages with known CVEs | Dependabot, Snyk |

## The Interest Rate Concept

Technical debt accrues **interest** — the ongoing cost of NOT fixing it.

```
                     ┌────────────────────────────────┐
   Interest Rate:    │ How much does this debt slow    │
                     │ the team down EVERY SPRINT?     │
                     └────────────────────────────────┘

   Low Interest:    "It's ugly but doesn't affect velocity"
   Medium Interest: "We work around it every few sprints"
   High Interest:   "It slows down every single feature"
   Critical:        "It causes production incidents"
```

## Communicating Debt to Non-Technical Stakeholders

### The Financial Analogy

```
"Think of technical debt like credit card debt:

1. We 'borrowed' time by taking shortcuts during the 
   last release (principal = 3 weeks of proper work)
   
2. Every sprint, we 'pay interest' — an extra 2 days 
   of work to work around the shortcuts
   
3. If we invest 3 weeks now to 'pay off the principal,'
   we save 2 days every future sprint
   
4. Over 12 sprints, that's 24 days saved for a 15-day 
   investment — a 60% return."
```

### Debt Impact Dashboard

```markdown
## Technical Debt Impact — [Quarter]

| Metric | This Quarter | Last Quarter | Trend |
|---|---|---|---|
| Deployment failure rate | 15% | 8% | 🔴 ↑ |
| Average fix time for bugs | 4 days | 2 days | 🔴 ↑ |
| Time spent on workarounds | 20% | 12% | 🔴 ↑ |
| Estimated velocity loss | 25% | 15% | 🔴 ↑ |
| Tech debt items (total) | 34 | 22 | 🔴 ↑ |
| Critical debt items | 5 | 2 | 🔴 ↑ |

### Recommendation
Dedicate 20% of next quarter's capacity to debt reduction,
focusing on the top 5 critical items. Expected improvement:
deployment failure rate → 5%, velocity loss → 10%.
```

---

# 3. Risk Management — Advanced

## Pre-Mortem Technique

Instead of waiting for things to fail, **imagine the future where they already failed**.

### Running a Pre-Mortem Workshop

```markdown
## Pre-Mortem — [Project Name]
Duration: 60 minutes

### Setup (5 min)
"Imagine it's 6 months from now. The project has FAILED 
spectacularly. What went wrong?"

### Silent Writing (10 min)
Each person writes 3-5 reasons the project failed.
(No discussion, no filtering, no judgment)

### Share & Group (20 min)
Round-robin: each person shares one failure reason.
Group into themes on the board.

### Prioritize (10 min)
Dot-vote: everyone gets 3 dots for most likely/impactful.

### Mitigation (15 min)
Top 5 risks → assign mitigations and owners.

## Output
| Rank | Risk | Probability | Impact | Mitigation | Owner | Deadline |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
```

## Assumption-Based Planning

Every architecture is built on assumptions. Make them explicit.

### Assumption Log Template 📋

```markdown
# Assumption Log — [Project Name]

| ID | Assumption | Impact if Wrong | Validated? | Validation Method | Owner | Date |
|---|---|---|---|---|---|---|
| AS-01 | Customer API supports OAuth 2.0 | Need custom auth adapter (2 weeks) | ❌ | Request API docs | SA | Mar 1 |
| AS-02 | Peak load < 10K concurrent | Need different scaling strategy | ❌ | Load test with customer data | PE | Mar 15 |
| AS-03 | Team can learn Kubernetes in 2 weeks | Delayed deployment setup | ✅ | Training completed | TL | Done |
| AS-04 | Payment provider supports webhooks | Need polling fallback (1 week) | ❌ | Vendor call scheduled | SA | Mar 5 |
```

> 💡 **SA Rule:** Review the assumption log weekly. Every unvalidated assumption is a hidden risk.

## Dependency Risk Matrix

```markdown
## Dependency Risk Assessment

| Dependency | Type | SLA | Fallback | Risk Level | Mitigation |
|---|---|---|---|---|---|
| Payment Gateway API | External | 99.9% | Queue + retry | 🟡 Medium | Circuit breaker, DLQ |
| Customer SSO/LDAP | External | 99.5% | Local auth cache | 🔴 High | Cached tokens (24h TTL) |
| Internal Auth Service | Internal | 99.99% | — | 🟢 Low | Multi-instance, LB |
| Cloud Provider (AWS) | Infrastructure | 99.99% | Multi-AZ | 🟢 Low | Multi-AZ deploy |
| 3rd Party Analytics | External | 95% | Async, non-blocking | 🟢 Low | Fire-and-forget |
```

---

# 4. Production Readiness & Launch

## Production Readiness Review (PRR)

### Full PRR Checklist 📋

```markdown
# Production Readiness Review — [Service/Product Name]
Date: YYYY-MM-DD
Reviewer: [SA name]

## ✅ Functional Completeness
- [ ] All must-have requirements implemented
- [ ] Acceptance tests passing (100%)
- [ ] UAT completed and signed off
- [ ] Edge cases documented and handled
- [ ] Data migration tested and validated

## ✅ Performance
- [ ] Load test completed at expected peak (X users)
- [ ] Stress test completed at 2× peak
- [ ] Performance targets met:
  - P50 latency: ___ ms (target: ___ ms) ☐
  - P95 latency: ___ ms (target: ___ ms) ☐
  - P99 latency: ___ ms (target: ___ ms) ☐
  - Throughput: ___ RPS (target: ___ RPS) ☐
- [ ] Database query performance verified (no slow queries)
- [ ] Caching configured and tested

## ✅ Reliability
- [ ] Health check endpoints active
- [ ] Auto-scaling configured and tested
- [ ] Failover tested (kill one instance, verify recovery)
- [ ] Data backup configured and restore tested
- [ ] Graceful shutdown implemented

## ✅ Security
- [ ] Security scan passed (no critical/high findings)
- [ ] Penetration test completed (if required)
- [ ] Authentication and authorization tested
- [ ] Secrets stored in vault (not in code/config)
- [ ] HTTPS enforced, TLS certificates valid
- [ ] CORS configured correctly
- [ ] Rate limiting enabled

## ✅ Observability
- [ ] Structured logging enabled
- [ ] Correlation IDs propagated
- [ ] Key metrics exposed (RED: Rate, Errors, Duration)
- [ ] Dashboards created:
  - Service health dashboard ☐
  - Business KPI dashboard ☐
- [ ] Alerts configured:
  - Error rate > threshold ☐
  - Latency > threshold ☐
  - CPU/memory > threshold ☐
  - Disk space > threshold ☐
- [ ] Alert routing to on-call (PagerDuty/Opsgenie)

## ✅ Operations
- [ ] Runbook documented:
  - How to deploy ☐
  - How to rollback ☐
  - How to restart ☐
  - How to scale ☐
  - Common troubleshooting steps ☐
- [ ] On-call rotation defined
- [ ] Incident response process documented
- [ ] Change management process defined

## ✅ Deployment
- [ ] CI/CD pipeline complete (build → test → deploy)
- [ ] Rollback procedure tested
- [ ] Blue/green or canary deployment configured
- [ ] Feature flags for risky features
- [ ] Database migration is backward compatible

## ✅ Documentation
- [ ] API documentation published (OpenAPI)
- [ ] Architecture diagram updated
- [ ] User guide / admin guide (if applicable)
- [ ] Handover documentation complete

## Decision
- [ ] ✅ GO — Ready for production
- [ ] ⚠️ CONDITIONAL GO — Go with noted items to fix by [date]
- [ ] ❌ NO GO — Critical items must be fixed first

## Conditional Items (if applicable)
| # | Item | Severity | Fix By | Owner |
|---|---|---|---|---|
```

## Launch Day Checklist

```markdown
# Launch Day Checklist — [Product/Feature]
Date: YYYY-MM-DD

## T-24 Hours
- [ ] Final deploy to staging validated
- [ ] Rollback plan reviewed with DevOps
- [ ] Customer/stakeholders notified of launch window
- [ ] On-call team confirmed

## T-1 Hour
- [ ] War room channel created (Slack/Teams)
- [ ] Dashboard URLs shared with team
- [ ] All team members confirmed availability

## Launch
- [ ] Deploy to production
- [ ] Smoke test checklist:
  - Login works ☐
  - Core workflow works ☐
  - Integration endpoints responding ☐
  - Dashboard showing data ☐

## T+1 Hour
- [ ] Error rate within normal range
- [ ] Latency within budget
- [ ] No alerts firing
- [ ] Customer confirmed access (if applicable)

## T+24 Hours
- [ ] 24-hour stability confirmed
- [ ] Performance metrics reviewed
- [ ] Any edge cases identified → filed as tickets
- [ ] Launch retrospective scheduled (within 1 week)
```

---

# 5. Incident Management

## The SA's Role in Incidents

| Phase | SA Responsibility |
|---|---|
| **Detection** | Ensure monitoring catches it (pre-incident) |
| **Triage** | Assess architectural impact, identify affected components |
| **Resolution** | Guide root cause analysis, validate fix doesn't break other things |
| **Post-Mortem** | Own the architectural lessons, create ADRs for changes |

## Post-Mortem Template (Blameless) 📋

```markdown
# Post-Mortem — [Incident Title]

**Date of Incident:** YYYY-MM-DD
**Duration:** X hours
**Severity:** Sev 1 / Sev 2 / Sev 3
**Author:** [Name]
**Reviewers:** [Names]

## Summary
[2-3 sentences describing what happened and the impact]

## Impact
- Users affected: [number]
- Duration of impact: [time]
- Revenue impact: [if applicable]
- SLA impact: [if applicable]

## Timeline
| Time (UTC) | Event |
|---|---|
| 14:00 | Alert fires — API error rate > 5% |
| 14:05 | On-call acknowledges alert |
| 14:10 | War room opened, team assembled |
| 14:25 | Root cause identified — database connection pool exhausted |
| 14:30 | Fix deployed — increased pool size, restart |
| 14:35 | Error rate returns to normal |
| 14:40 | All-clear declared |

## Root Cause
[Detailed technical explanation]
Connection pool was configured for 20 connections. 
New feature increased concurrent queries to 50. 
No connection pool monitoring or alerting existed.

## Contributing Factors
1. No load test for new feature
2. No connection pool metrics in dashboard
3. Configuration not reviewed as part of feature PR

## What Went Well
-Alert fired within 5 minutes
- Team assembled quickly
- Fix was straightforward

## What Went Poorly
- Took 15 minutes to identify root cause (no connection pool metric)
- No runbook for "database connection issues"

## Action Items
| # | Action | Type | Owner | Deadline | Status |
|---|---|---|---|---|---|
| 1 | Add connection pool metrics to dashboard | Monitoring | DevOps | Mar 1 | Open |
| 2 | Runbook for database connection issues | Documentation | SA | Mar 5 | Open |
| 3 | Add load test for new features to PRR checklist | Process | SA | Mar 10 | Open |
| 4 | Review all service connection pool configs | Architecture | TL | Mar 15 | Open |

## Architecture Lessons (SA Section)
[Capture any architectural changes needed]
- ADR-015: Standard connection pool configuration per service tier
- Update fitness function: alert on connection pool utilization > 70%

## Prevention
What systemic changes prevent this class of incident?
- Mandatory load test for features that change query patterns
- Connection pool metrics in standard service template
```

---

# 6. Estimation & Capacity Planning

## Estimation Techniques

### T-Shirt Sizing (Quick High-Level)

| Size | Effort | Calendar Time | Complexity |
|---|---|---|---|
| **XS** | < 1 dev-day | Hours | Trivial change |
| **S** | 1-3 dev-days | 1 week | Single component, well-understood |
| **M** | 1-2 dev-weeks | 2-3 weeks | Multiple components, some unknowns |
| **L** | 3-6 dev-weeks | 1-2 months | Cross-system, integration, significant unknowns |
| **XL** | > 6 dev-weeks | 2+ months | Epic — break it down |

### Three-Point Estimation

```
Realistic Estimate = (Optimistic + 4×Most_Likely + Pessimistic) / 6

Example:
  Optimistic:  2 weeks (everything goes perfectly)
  Most Likely: 4 weeks (normal development)  
  Pessimistic: 8 weeks (major integration issues)
  
  Estimate = (2 + 4×4 + 8) / 6 = 4.3 weeks
  
  Standard Deviation = (8 - 2) / 6 = 1 week
  
  Present as: "4-5 weeks, with an outside risk of 6-7 if 
  we hit integration issues with the payment gateway"
```

### Estimation Anti-Patterns

| Anti-Pattern | Reality | SA Fix |
|---|---|---|
| **Schedule chicken** | Everyone pretends the deadline is fine | Surface risks early, provide data |
| **Anchoring to customer timeline** | "They said 6 weeks" → we estimate 6 weeks | Estimate independently first |
| **Forgetting non-dev work** | Code = 40% of effort | Include: testing, reviews, docs, deployment, buffer |
| **No buffer** | "4 weeks of work = 4 week delivery" | Add 20-30% buffer for unknowns |
| **Estimation = commitment** | "You said 4 weeks!" | Present ranges, document assumptions |

### Estimation Checklist 📋

```markdown
## Effort Estimate — [Feature/Epic Name]

### Development
| Component | Dev Effort | Dependencies |
|---|---|---|
| | days/weeks | |
| **Subtotal** | | |

### Non-Development
| Activity | Effort |
|---|---|
| Architecture & design | |
| Code review | |
| Testing (unit + integration) | |
| QA/UAT | |
| Documentation | |
| Deployment & rollout | |
| **Subtotal** | |

### Buffers
| Type | % |
|---|---|
| Unknowns / complexity buffer | 20% |
| Integration risk buffer | 10% |
| **Total buffer** | 30% |

### Total
| | Effort |
|---|---|
| Development | |
| Non-development | |
| Buffer | |
| **Total estimate** | |

### Assumptions
- [List all assumptions that affect the estimate]

### Risks
- [List risks that could blow the estimate]
```

---

# 7. Vendor & Technology Management

## Build vs. Buy Decision Framework

```mermaid
flowchart TD
    A["Need identified"] --> B{"Is this our<br/>core differentiator?"}
    B -- Yes --> C["🔨 BUILD<br/>Competitive advantage"]
    B -- No --> D{"Does a mature<br/>product exist?"}
    D -- No --> E{"Is it commodity<br/>infrastructure?"}
    E -- Yes --> F["☁️ USE MANAGED SERVICE<br/>(S3, RDS, Auth0)"]
    E -- No --> G["🔨 BUILD<br/>(but minimize scope)"]
    D -- Yes --> H{"Does it meet<br/>80%+ of needs?"}
    H -- Yes --> I["🛒 BUY / SUBSCRIBE<br/>(SaaS)"]
    H -- No --> J{"Can we extend it?"}
    J -- Yes --> K["🛒+🔨 BUY + CUSTOMIZE"]
    J -- No --> G
```

## Vendor Evaluation Template 📋

```markdown
# Vendor Evaluation — [Category]

## Requirements
| # | Requirement | Priority | Weight |
|---|---|---|---|
| R1 | | Must | 25% |
| R2 | | Must | 20% |
| R3 | | Should | 15% |
| ... | | | |

## Vendor Comparison
| Criteria | Weight | Vendor A | Score | Vendor B | Score | Vendor C | Score |
|---|---|---|---|---|---|---|---|
| Feature fit | 25% | | /10 | | /10 | | /10 |
| Total cost (3yr) | 20% | | /10 | | /10 | | /10 |
| Integration ease | 15% | | /10 | | /10 | | /10 |
| Support quality | 10% | | /10 | | /10 | | /10 |
| Security/compliance | 10% | | /10 | | /10 | | /10 |
| Vendor stability | 10% | | /10 | | /10 | | /10 |
| Lock-in risk | 10% | | /10 | | /10 | | /10 |
| **Weighted Total** | **100%** | | | | | | |

## Recommendation
[Which vendor and why]

## Risk Assessment
[Vendor-specific risks and mitigations]
```

---

# 8. Compliance & Regulatory Architecture

## Common Compliance Frameworks

| Framework | Applies To | Key SA Concerns |
|---|---|---|
| **GDPR** | EU user data | Data residency, right to deletion, consent management |
| **HIPAA** | US healthcare data | Encryption, access control, audit trail |
| **PCI-DSS** | Payment card data | Network segmentation, encryption, access logging |
| **SOC 2** | SaaS providers | Security controls, availability, incident response |
| **ISO 27001** | General info security | ISMS, risk assessment, policy documentation |

## Compliance Architecture Checklist 📋

```markdown
## Compliance Review — [Regulation]

### Data Protection
- [ ] Data classification completed (public/internal/confidential/restricted)
- [ ] Data residency requirements mapped to infrastructure
- [ ] Encryption at rest (AES-256)
- [ ] Encryption in transit (TLS 1.2+)
- [ ] Data retention policy implemented
- [ ] Right to deletion mechanism (for GDPR)

### Access Control
- [ ] Role-Based Access Control (RBAC) implemented
- [ ] Principle of least privilege enforced
- [ ] Multi-factor authentication for admin access
- [ ] Regular access reviews (quarterly)
- [ ] Privileged access management (PAM)

### Audit & Monitoring
- [ ] Audit logging for all data access
- [ ] Immutable audit log storage (tamper-proof)
- [ ] Log retention meets regulatory requirement
- [ ] SIEM integration for security monitoring
- [ ] Incident response plan documented

### Data Processing
- [ ] Consent management for user data
- [ ] Data processing agreements with vendors
- [ ] Third-party data processor inventory
- [ ] Cross-border data transfer mechanisms (SCCs, adequacy)
```

---

*Previous: [04 — Team Leadership Deep Dive](./04-deep-dive-team-leadership.md)*
*Next: [06 — Career Growth & Case Studies](./06-deep-dive-career-growth.md)*
