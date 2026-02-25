# 🧠 Deep Dive 01 — SA Mindset & Decision Frameworks

> The frameworks, mental models, and responsibility structures that separate architects from senior developers.

---

## Table of Contents

1. [RACI — Responsibility Assignment](#1-raci--responsibility-assignment)
2. [DACI — Decision-Making Framework](#2-daci--decision-making-framework)
3. [Cynefin — Situational Awareness](#3-cynefin--situational-awareness)
4. [The Architect's Decision Spectrum](#4-the-architects-decision-spectrum)
5. [Cognitive Biases to Watch For](#5-cognitive-biases-to-watch-for)
6. [First Principles Thinking](#6-first-principles-thinking)
7. [Wardley Mapping — Strategic Positioning](#7-wardley-mapping--strategic-positioning)
8. [The Architecture Trade-off Analysis Method (ATAM)](#8-atam--architecture-trade-off-analysis)
9. [Thinking In Reversibility](#9-thinking-in-reversibility)
10. [The SA Operating System — Daily Habits](#10-the-sa-operating-system)

---

# 1. RACI — Responsibility Assignment

## What It Is

RACI stands for **Responsible, Accountable, Consulted, Informed**. It clarifies who does what for every task, decision, or deliverable on a project.

| Letter | Meaning | Rule |
|--------|---------|------|
| **R** — Responsible | Does the work | Can be multiple people |
| **A** — Accountable | Owns the outcome, has final say | **Exactly one** person per task |
| **C** — Consulted | Provides input before decision | Two-way communication |
| **I** — Informed | Notified after decision | One-way communication |

## Why SAs Need RACI

Without RACI, you get:
- 🔴 **No one owns the decision** → decisions stall
- 🔴 **Everyone thinks they own the decision** → conflict
- 🔴 **People feel bypassed** → political friction
- 🔴 **Too many people consulted** → analysis paralysis

## RACI for Common SA Scenarios

### Architecture Decisions

| Activity | SA | Tech Lead | Dev Team | PM | Customer Tech | Customer Exec |
|---|---|---|---|---|---|---|
| Define architecture vision | **A/R** | C | I | C | C | I |
| Write ADRs | **A/R** | C | I | I | C | — |
| Choose tech stack | **A** | **R** | C | I | C | I |
| Design component APIs | C | **A/R** | R | — | C | — |
| Code implementation | I | **A** | **R** | — | — | — |
| Define NFRs | **A/R** | C | — | C | **R** | C |
| Approve production deployment | C | **A** | R | C | I | I |

### Project Governance

| Activity | SA | PM | Delivery Mgr | Customer | Top Mgmt |
|---|---|---|---|---|---|
| Scope definition | C | **A/R** | I | **R** | I |
| Change request impact analysis | **A/R** | C | I | I | — |
| Risk identification (technical) | **A/R** | C | I | I | I |
| Risk identification (project) | C | **A/R** | C | I | I |
| Escalation to steering | C | **R** | **A** | I | I |
| Budget decisions | I | C | C | C | **A** |

## How to Build a RACI

### Step-by-Step

1. **List all activities/decisions** down the left column
2. **List all roles** across the top
3. **Assign R first** — who does the work?
4. **Assign A next** — who is the single owner? (**One A per row!**)
5. **Add C and I** — who needs to give input? Who just needs to know?
6. **Validate** — check for:
   - No row without an A
   - No row with multiple A's
   - Too many C's (decision will be slow)
   - Missing I's (someone will be surprised)

### RACI Anti-Patterns

| Anti-Pattern | Problem | Fix |
|---|---|---|
| **No A** | Nobody owns it → it drifts | Assign exactly one accountable person |
| **Multiple A's** | Conflict and finger-pointing | Negotiate: one person owns it |
| **All C's** | Every decision requires a committee | Reduce to essential consultees |
| **SA is A for everything** | Bottleneck, burnout | Delegate: Tech Lead is A for implementation |
| **Customer not I'd** | Surprises at demo | Add customers to I for key decisions |

### 📋 RACI Template

```markdown
# RACI Matrix — [Project Name]
Last Updated: YYYY-MM-DD

| # | Activity / Decision | SA | TL | Dev | PM | QA | Customer | Exec |
|---|---------------------|----|----|-----|----|----|----------|------|
| 1 | Architecture vision | A/R | C | I | C | — | C | I |
| 2 | Component design    | A  | R  | C  | — | — | C | — |
| 3 | API spec            | C  | A/R| R  | — | C | C | — |
| ... | ... | ... | ... | ... | ... | ... | ... | ... |

## Rules
- Exactly 1 "A" per row
- R does the work; A owns the outcome
- C = two-way input; I = one-way notification
```

---

# 2. DACI — Decision-Making Framework

## What It Is

DACI is RACI's focused sibling — built specifically for **decisions**, not tasks.

| Letter | Role | Description |
|--------|------|-------------|
| **D** — Driver | Owns the decision process | Gathers info, sets deadline, drives to conclusion |
| **A** — Approver | Has final say | Typically one person (or a small group) |
| **C** — Contributors | Provide input and expertise | Subject matter experts |
| **I** — Informed | Told after the decision | No input, just awareness |

## When to Use DACI vs. RACI

| Use Case | Use |
|----------|-----|
| Assigning ongoing responsibilities | RACI |
| Making a specific decision | **DACI** |
| Clarifying project roles | RACI |
| Breaking a deadlock | **DACI** |
| Cross-team decision | **DACI** |

## DACI in Practice — Example: Choosing a Message Broker

```markdown
# DACI — Message Broker Selection

**Decision:** Which message broker to use for event-driven architecture?
**Deadline:** 2026-03-10
**Status:** In Progress

## Roles
| Role | Person |
|------|--------|
| **Driver** | Ahmed (Solution Architect) |
| **Approver** | Sarah (Engineering Director) |
| **Contributors** | Omar (Backend Lead), Nour (DevOps), Vendor X rep |
| **Informed** | Dev team, PM, Customer tech lead |

## Options
| Criteria (weighted) | Kafka (40%) | RabbitMQ (35%) | AWS SQS+SNS (25%) |
|---|---|---|---|
| Throughput (25%) | 10 | 7 | 8 |
| Team expertise (20%) | 4 | 8 | 6 |
| Ops complexity (20%) | 3 | 7 | 9 |
| Cost (15%) | 5 | 7 | 8 |
| Vendor lock-in (10%) | 9 | 9 | 3 |
| Ecosystem (10%) | 9 | 7 | 7 |
| **Weighted Score** | **6.15** | **7.35** | **7.00** |

## Recommendation
RabbitMQ — best balance of team expertise and operational simplicity.
Kafka revisit when throughput exceeds 100K msg/sec.

## Decision
[Pending Approver sign-off]
```

---

# 3. Cynefin — Situational Awareness

## What It Is

The **Cynefin Framework** (pronounced "kuh-NEV-in") helps you understand what kind of problem you're facing — and therefore what approach to use.

```
┌──────────────────────┬──────────────────────┐
│       COMPLEX        │    COMPLICATED       │
│                      │                      │
│  Probe → Sense →     │  Sense → Analyze →   │
│  Respond             │  Respond             │
│                      │                      │
│  "Run experiments"   │  "Call an expert"    │
│  e.g., new market,   │  e.g., system        │
│  AI/ML features      │  integration,        │
│                      │  performance tuning  │
├──────────────────────┼──────────────────────┤
│       CHAOTIC        │      CLEAR           │
│                      │   (Obvious)          │
│  Act → Sense →       │  Sense → Categorize →│
│  Respond             │  Respond             │
│                      │                      │
│  "Just do something" │  "Follow the         │
│  e.g., prod outage,  │   playbook"          │
│  security breach     │  e.g., CRUD screens, │
│                      │  standard configs    │
└──────────────────────┴──────────────────────┘
              DISORDER (center)
         "Don't know which domain"
```

## How SAs Use Cynefin

| Domain | SA Approach | Example |
|--------|-------------|---------|
| **Clear** | Apply known patterns, delegate | Standard REST API, CRUD module |
| **Complicated** | Analyze, consult experts, pick best practice | Database sharding strategy, choosing cloud services |
| **Complex** | Experiment (PoC/spike), learn, iterate | New AI feature, novel integration, unknown user behavior |
| **Chaotic** | Act fast, stabilize, then analyze | Production meltdown, data breach |
| **Disorder** | Break the problem into parts, classify each | "We don't know what we don't know" — discovery phase |

### The SA Trap

> ⚠️ **Common Mistake:** Treating a **Complex** problem as **Complicated**. You analyze endlessly, build a "perfect plan," then discover reality is different. Instead: **run a small experiment**.

**Example:**
- ❌ "Let's spend 3 weeks designing the perfect ML pipeline architecture"
- ✅ "Let's spend 3 days prototyping with real data, then design based on what we learn"

---

# 4. The Architect's Decision Spectrum

## Reversible vs. Irreversible Decisions

Not all decisions are equal. Use the **decision spectrum** to calibrate how much time to invest.

```
     Low Impact / Reversible                    High Impact / Irreversible
     ◄────────────────────────────────────────────────────────────────►
     
     "Move fast"                                "Go slow, get buy-in"
     
     │ Choose a logging        │ Select primary    │ Cloud provider    │
     │ library                 │ database          │ contract (3 yr)   │
     │                         │                   │                   │
     │ Framework for           │ API versioning    │ Build vs. Buy     │
     │ unit tests              │ strategy          │ decision          │
     │                         │                   │                   │
     │ ► Decide in minutes     │ ► ADR + team      │ ► ADR + exec      │
     │ ► Delegate to dev       │   review          │   approval        │
     │ ► No ADR needed         │ ► 1-2 day window  │ ► 1-2 week window │
```

### Decision Investment Matrix

| Decision Type | Time Budget | Process | Documentation |
|---|---|---|---|
| **Type 1 — Irreversible, high impact** | 1–2 weeks | DACI, exec approval | Full ADR + options analysis |
| **Type 2 — Reversible, high impact** | 2–5 days | ADR, team review | ADR with review date |
| **Type 3 — Reversible, low impact** | Hours | Delegate or decide alone | Brief note or PR comment |

> 💡 **Jeff Bezos' Rule:** Most decisions are Type 2 (reversible). Don't treat them as Type 1. Move fast on Type 2.

---

# 5. Cognitive Biases to Watch For

As an SA, your **judgment** is your product. These biases silently corrupt it.

| Bias | What It Is | SA Example | Counter |
|---|---|---|---|
| **Anchoring** | Over-relying on first info received | Customer says "it should take 2 weeks" → you anchor to that | Estimate independently before hearing others |
| **Confirmation Bias** | Seeking info that confirms your belief | Googling only pros of your preferred tech | Assign someone to argue the opposite |
| **Sunk Cost Fallacy** | Continuing because you invested time/money | "We already built the custom auth — can't switch to Auth0" | Ask: "If we started fresh today, would we make the same choice?" |
| **Bandwagon Effect** | Choosing what's popular | "Everyone uses microservices, so should we" | Match architecture to your actual constraints |
| **Dunning-Kruger** | Overestimating skill in unfamiliar area | "Kubernetes is just YAML, how hard can it be?" | Seek expert input; run PoC before committing |
| **Status Quo Bias** | Resisting change | "It's always been a monolith, let's keep it" | Evaluate current vs. new on same criteria objectively |
| **Authority Bias** | Deferring to senior person's opinion | CTO says "use GraphQL" → no one questions | ADR process — decisions need evidence, not titles |
| **Planning Fallacy** | Underestimating time/effort | "Integration should take 1 sprint" (it takes 4) | Add buffers; use historical data; break into smaller pieces |
| **Survivorship Bias** | Learning only from successes | "Netflix uses microservices, so it works" | Study failures too — why did others fail with the same approach? |

### The Debiasing Protocol

Before any major decision:

```markdown
## Pre-Decision Checklist

- [ ] Have I considered at least 2 alternatives?
- [ ] Have I sought a dissenting opinion?
- [ ] Am I choosing this because of evidence or preference?
- [ ] What would make me change my mind?
- [ ] If this fails, can I reverse it? At what cost?
- [ ] Have I estimated effort using historical data (not gut feel)?
```

---

# 6. First Principles Thinking

## What It Is

Break a problem down to its fundamental truths, then build up a solution — instead of reasoning by analogy ("We'll do it the way Company X did").

### How to Apply

```
Step 1: Define the problem clearly
        "We need real-time notifications for 500K users"

Step 2: Break to fundamental constraints
        - 500K concurrent connections
        - Sub-second delivery
        - Budget: $X/month
        - Team has 0 WebSocket experience

Step 3: Build up from constraints
        - WebSocket server capacity → need ~50 servers at 10K conn each
        - Team skill gap → 2-week ramp-up or use managed service
        - Managed service (e.g., Pusher, Ably) costs $Y vs. self-hosted $Z
        - First principles answer: Use managed service for MVP,
          build in-house when traffic justifies it

Step 4: Validate against analogy
        - "Company X self-hosts" — yes, but they have 20 infra engineers.
          We have 2. First principles wins.
```

## First Principles vs. Analogy Thinking

| Analogy Thinking | First Principles |
|---|---|
| "Netflix uses Cassandra, so we should too" | "Our write pattern is 90% reads — Cassandra is optimized for writes. PostgreSQL with read replicas fits better." |
| "Everyone does microservices" | "We have 4 developers. Microservices' coordination overhead would consume 40% of our capacity. Modular monolith is right for now." |
| "We need Kubernetes" | "We deploy 3 services. K8s operational cost > benefit. ECS or simple VMs are sufficient." |

---

# 7. Wardley Mapping — Strategic Positioning

## What It Is

A **Wardley Map** shows the components of your system positioned by:
- **Y-axis (visibility):** How visible is this to the user?
- **X-axis (evolution):** How mature is this component?

```
 Visible to User
        ▲
        │   ┌─────────┐
        │   │ Custom   │     ┌──────────┐
        │   │ UI       │     │ AI Chat  │
        │   └─────────┘     │ Feature  │
        │                    └──────────┘
        │        ┌──────────┐
        │        │ Auth     │      ┌──────────┐
        │        │ Service  │      │ Payment  │
        │        └──────────┘      │ Gateway  │
        │                          └──────────┘
        │   ┌──────────┐    ┌──────────┐
        │   │ Database  │    │ Cloud    │
        │   │          │    │ Hosting  │
        │   └──────────┘    └──────────┘
 Invisible
        └────────────────────────────────────►
         Genesis    Custom    Product   Commodity
         (novel)    Built     (rent)    (utility)
```

## SA Decision Rules from Wardley Mapping

| Evolution Stage | Strategy | Example |
|---|---|---|
| **Genesis** (novel) | Build in-house, experiment | AI/ML feature, unique algorithm |
| **Custom-Built** | Build or heavily customize | Core business logic, workflow engine |
| **Product** | Buy / use SaaS | CRM, project management, CI/CD |
| **Commodity** | Use utility / managed service | Compute, storage, email, auth |

> 💡 **Pro Tip:** Don't build what's a commodity. Don't buy what's your competitive advantage. Wardley mapping makes this visible.

### Quick Wardley Exercise for Your Project

```markdown
## Wardley Map Exercise

1. List all components of your system
2. For each, answer:
   - How visible is this to the end user? (High/Medium/Low)
   - How mature is this technology? (Genesis/Custom/Product/Commodity)
3. Place on the map
4. For each component:
   - Genesis/Custom → Build
   - Product → Evaluate SaaS options
   - Commodity → Use managed service
5. Challenge: Are you building anything that's already a commodity?
```

---

# 8. ATAM — Architecture Trade-off Analysis

## What It Is

**Architecture Trade-off Analysis Method (ATAM)** is a structured way to evaluate architectural decisions against quality attributes.

### ATAM Simplified for Daily Use

```mermaid
flowchart LR
    A["Identify Key<br/>Quality Attributes"] --> B["Create<br/>Scenarios"]
    B --> C["Map Scenarios to<br/>Architecture Decisions"]
    C --> D["Identify<br/>Trade-offs"]
    D --> E["Document<br/>Sensitivity Points"]
    E --> F["Record in ADR"]
```

### Practical ATAM Template 📋

```markdown
# Trade-off Analysis — [Decision Name]

## Quality Attribute Scenarios

| # | Quality Attribute | Scenario | Target |
|---|---|---|---|
| S1 | Performance | 1000 concurrent users search products | P95 < 500ms |
| S2 | Availability | Database fails | Failover < 30 sec |
| S3 | Security | SQL injection attempt | Blocked, logged |
| S4 | Modifiability | Add new payment provider | < 2 dev-days |

## Architecture Approaches

| Approach | S1 Perf | S2 Avail | S3 Security | S4 Modifiability |
|---|---|---|---|---|
| **A: Monolith + cache** | ✅ Good (cache hit) | ⚠️ Single point | ✅ Centralized | ❌ Tight coupling |
| **B: Microservices** | ✅ Scalable | ✅ Independent | ⚠️ Complexity | ✅ Isolated |
| **C: Modular monolith** | ✅ Good | ⚠️ Single deploy | ✅ Centralized | ✅ Module boundary |

## Trade-offs Identified

| Trade-off | Description |
|---|---|
| Performance vs. Modifiability | Caching improves perf but adds complexity to change |
| Availability vs. Simplicity | Microservices improve availability but add network complexity |

## Sensitivity Points
- S1 is highly sensitive to database query design
- S2 depends entirely on cloud provider's SLA

## Decision
Approach C — Modular monolith. Best fit for team size (6 devs)
and growth trajectory. Revisit when team exceeds 15.
```

---

# 9. Thinking In Reversibility

## The Two-Door Rule

> Every architectural decision is either a **one-way door** (irreversible) or a **two-way door** (reversible). Know the difference.

### One-Way Doors (Go slow)

- Cloud provider selection (3-year contract)
- Programming language for core platform
- Data model for billions of records
- Build vs. buy for core capability
- Public API contract (once customers depend on it)

### Two-Way Doors (Go fast)

- Internal service communication protocol
- Logging framework choice
- CI/CD tool selection
- Internal API design (before external consumers)
- UI framework for admin panel

### Decision Speed Framework

```mermaid
flowchart TD
    A["New Decision"] --> B{"Can we reverse<br/>this in < 1 week<br/>for < $5K?"}
    B -- Yes --> C["Two-Way Door<br/>Decide in hours"]
    B -- No --> D{"Will reversal cost<br/>> 1 month or<br/>> $50K?"}
    D -- No --> E["Medium Impact<br/>Decide in 1-3 days<br/>Write brief ADR"]
    D -- Yes --> F["One-Way Door<br/>Full DACI process<br/>Full ADR + review"]
```

---

# 10. The SA Operating System

## Daily Habits

| Habit | Time | Why |
|---|---|---|
| **Scan for drift** | 10 min/day | Are implementations matching the architecture? |
| **Read one thing** | 15 min/day | Article, blog post, or RFC — stay current |
| **Document one decision** | 15 min/day | Capture a decision before you forget the context |
| **Unblock one person** | When needed | Your value is multiplied when others move faster |

## Weekly Rituals

| Ritual | Duration | Output |
|---|---|---|
| **Architecture office hours** | 1 hr/week | Open Q&A for the team |
| **Risk review** | 30 min/week | Update risk register |
| **Status update** | 30 min/week | RAG status for PM/management |
| **Learning block** | 1 hr/week | Deep dive into one topic |

## Monthly Reviews

| Review | What You Check |
|---|---|
| **Decision log review** | Are past decisions still valid? Any to revisit? |
| **Tech debt pulse** | Is debt growing? Any items crossing the "danger" line? |
| **Architecture fitness** | Are fitness functions passing? Any new rules needed? |
| **Personal growth** | What did I learn? Where am I weakest? What's next? |

## The Mindset Mantra

```
"I don't need to have all the answers.
 I need to ask the right questions,
 make trade-offs visible,
 and help the team make informed decisions."
```

---

# Quick Reference — All Frameworks

| Framework | Use When | Output |
|---|---|---|
| **RACI** | Clarifying ongoing responsibilities | Role assignment matrix |
| **DACI** | Making a specific decision | Decision document with approval |
| **Cynefin** | Understanding the nature of a problem | Appropriate strategy (experiment, analyze, act) |
| **First Principles** | Challenging assumptions | Ground-truth-based solution |
| **Wardley Mapping** | Build vs. buy, strategic positioning | Component evolution map |
| **ATAM** | Evaluating architecture against quality attributes | Trade-off documentation |
| **Reversibility** | Calibrating decision speed | Appropriate investment of time |
| **Decision Spectrum** | Deciding how much process to apply | Right-sized decision process |
| **Cognitive Bias Checklist** | Before any major decision | Debiased judgment |

---

*Next: [02 — Technical Mastery Deep Dive](./02-deep-dive-technical-mastery.md)*
