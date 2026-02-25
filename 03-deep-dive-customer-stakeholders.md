# 🤝 Deep Dive 03 — Customer & Stakeholder Management

> How to run discovery sessions, manage expectations, handle politics, and present to anyone from engineers to the board.

---

## Table of Contents

1. [Stakeholder Analysis — Power/Interest Grid](#1-stakeholder-analysis)
2. [The Discovery Process — End to End](#2-the-discovery-process)
3. [Requirements Engineering for SAs](#3-requirements-engineering)
4. [Facilitation Techniques](#4-facilitation-techniques)
5. [Managing Difficult Conversations](#5-managing-difficult-conversations)
6. [Presentation Mastery](#6-presentation-mastery)
7. [Written Communication](#7-written-communication)
8. [Politics Navigation](#8-politics-navigation)

---

# 1. Stakeholder Analysis

## The Power/Interest Grid

Map every stakeholder to understand how to manage them.

```
             HIGH POWER
        ┌───────────────────────┐
        │  KEEP SATISFIED       │  MANAGE CLOSELY
        │                       │
        │  VP Engineering       │  Customer Sponsor
        │  Legal/Compliance     │  Delivery Manager
        │  Security Officer     │  Product Owner
        │                       │
        ├───────────────────────┤
        │  MONITOR              │  KEEP INFORMED
        │  (Minimum Effort)     │
        │                       │  Dev Team
        │  Finance Team         │  QA Team
        │  Other project PMs    │  End Users
        │                       │  Customer Dev Team
        └───────────────────────┘
     LOW INTEREST          HIGH INTEREST
```

| Quadrant | Strategy | Communication |
|---|---|---|
| **Manage Closely** (High Power, High Interest) | Active engagement, regular 1:1 | Weekly detailed updates |
| **Keep Satisfied** (High Power, Low Interest) | Periodic updates, no surprises | Monthly summary, escalations only |
| **Keep Informed** (Low Power, High Interest) | Regular updates, address concerns | Sprint reviews, Slack channel |
| **Monitor** (Low Power, Low Interest) | Minimal updates | Email distribution list |

## Stakeholder Register Template 📋

```markdown
# Stakeholder Register — [Project Name]

| # | Name | Role | Organization | Power | Interest | Strategy | Preferred Communication |
|---|---|---|---|---|---|---|---|
| 1 | Mr. Karim | VP Tech | Customer | High | High | Manage Closely | Weekly 1:1, formal email |
| 2 | Sarah M. | Product Owner | Customer | Medium | High | Keep Informed | Sprint reviews, Slack |
| 3 | Ahmed K. | CTO | Our Company | High | Low | Keep Satisfied | Monthly report, escalations |
| 4 | Dev Team | Engineers | Customer | Low | High | Keep Informed | Technical wiki, demos |

## Stakeholder Concerns Map
| Stakeholder | Primary Concern | How We Address It |
|---|---|---|
| VP Tech | System reliability, vendor risk | SLA commitments, DR plan, transparent reporting |
| Product Owner | Feature completeness, timeline | Sprint demos, clear scope management |
```

---

# 2. The Discovery Process

## Phase 1: Pre-Engagement Research

Before you meet the customer, do your homework.

### Research Checklist 📋

```markdown
## Pre-Engagement Research — [Customer Name]

### Company Background
- [ ] Industry and market position
- [ ] Company size, locations, and structure
- [ ] Recent news / press releases
- [ ] Competitors and market pressures

### Technical Landscape
- [ ] Known tech stack (job postings, tech blog, LinkedIn)
- [ ] Existing products / platforms
- [ ] Any public APIs or integrations
- [ ] Known compliance requirements (industry-specific)

### Project Context
- [ ] RFP / SOW review (if available)
- [ ] Previous proposals or engagements
- [ ] Key contacts and their LinkedIn profiles
- [ ] Known pain points (from sales team)

### Questions to Bring
- [ ] Top 5 open questions (functional)
- [ ] Top 5 open questions (technical)
- [ ] Top 3 assumptions to validate
```

## Phase 2: Discovery Sessions

### Session Planning Template 📋

```markdown
# Discovery Session Plan — [Session Name]

**Date:** YYYY-MM-DD
**Duration:** 2 hours
**Location:** [In-person / Video / Hybrid]
**Facilitator:** [SA name]
**Note-taker:** [Name]

## Attendees
| Name | Role | What We Need From Them |
|---|---|---|
| | | |

## Agenda
| Time | Topic | Method | Owner |
|---|---|---|---|
| 0:00 | Introductions & goal alignment | Round-table | SA |
| 0:10 | Current state walkthrough | Customer presents | Customer |
| 0:30 | Pain points & challenges | Open discussion | SA facilitates |
| 0:50 | Break | — | — |
| 1:00 | Future state vision | Collaborative whiteboard | SA leads |
| 1:30 | Requirements prioritization | MoSCoW exercise | All |
| 1:50 | Action items & next steps | Summary | SA |

## Key Questions (prepared)
1. ...
2. ...
3. ...

## Success Criteria for This Session
- [ ] Current architecture understood
- [ ] Top 3 pain points identified and ranked
- [ ] Integration landscape mapped
- [ ] Initial NFRs captured
```

### Running the Session — Facilitation Techniques

#### The "5 Whys" Technique

When the customer states a requirement, dig deeper:

```
Customer: "We need real-time dashboards."
    Why? → "Managers need to see live sales data."
    Why? → "Current reports are delayed by 6 hours."
    Why? → "Data is batch-processed overnight."
    Why? → "Legacy ETL was designed for daily reports."
    Why? → "Business used to make decisions daily, 
            now they need hourly."

Root Need: Near-real-time data pipeline 
           (not necessarily real-time dashboards)
```

#### Event Storming (For Complex Domains)

```
1. Gather stakeholders + developers in a room
2. Everyone writes DOMAIN EVENTS on orange sticky notes
   ("Order Placed", "Payment Received", etc.)
3. Arrange events on a timeline (left to right)
4. Identify:
   - COMMANDS (blue) — what triggers the event?
   - ACTORS (yellow) — who/what issues the command?
   - AGGREGATES (pale yellow) — what entity owns this?
   - POLICIES (purple) — "When X happens, always do Y"
   - READ MODELS (green) — what do users need to see?
   - EXTERNAL SYSTEMS (pink) — 3rd party integrations
5. Group into BOUNDED CONTEXTS → these become your modules/services
```

#### Context Mapping

After Event Storming, map how bounded contexts relate:

| Relationship | Description | Example |
|---|---|---|
| **Shared Kernel** | Two contexts share a common model | User profile shared between Auth and CRM |
| **Customer-Supplier** | One context depends on another's output | Billing consumes Order data |
| **Conformist** | You conform to the upstream's model as-is | Adapting to a 3rd party API |
| **Anti-Corruption Layer** | Translate between your model and external | Legacy system integration |
| **Published Language** | Shared formal schema | OpenAPI spec, Protobuf |

## Phase 3: Post-Discovery Deliverables

| Deliverable | Audience | Timeline |
|---|---|---|
| Discovery Report | Customer sponsor, PM | Within 1 week |
| Architecture Vision | Customer tech, your team | Within 2 weeks |
| Risk Assessment | PM, management | Within 1 week |
| PoC Plan (if needed) | All | Within 2 weeks |

### Discovery Report Template 📋

```markdown
# Discovery Report — [Project Name]

## 1. Executive Summary
   [2–3 paragraphs: what we learned, what we recommend]

## 2. Current State
   - System landscape diagram
   - Key pain points (ranked)
   - Technical debt identified

## 3. Requirements Summary
   ### Functional Requirements
   | # | Requirement | Priority | Source |
   |---|---|---|---|
   | FR-01 | User authentication via SSO | Must Have | Discovery Session 1 |
   
   ### Non-Functional Requirements
   | # | Requirement | Target | Source |
   |---|---|---|---|
   | NFR-01 | Concurrent users | 5,000 | Customer VP |

## 4. Integration Landscape
   [Diagram of all systems and data flows]

## 5. Assumptions & Constraints
   | # | Assumption | Impact if Wrong | Validated? |
   |---|---|---|---|
   | A1 | Customer API supports OAuth 2.0 | Need custom auth adapter | Not yet |

## 6. Identified Risks
   | # | Risk | Impact | Probability | Mitigation |
   |---|---|---|---|---|

## 7. Recommended Next Steps
   1. ...
   2. ...
   3. ...

## 8. Appendix
   - Meeting notes
   - Attendee list
   - Glossary
```

---

# 3. Requirements Engineering

## MoSCoW Prioritization

| Priority | Meaning | Rule |
|---|---|---|
| **Must Have** | System doesn't work without it | 60% of effort max |
| **Should Have** | Important, but workaround exists | 20% of effort |
| **Could Have** | Nice to have, conditional | 20% of effort |
| **Won't Have (this time)** | Explicitly excluded from scope | Document for Phase 2 |

> ⚠️ **Common Mistake:** If everything is "Must Have," nothing is. Push back respectfully.

### How to Push Back on "Everything is Must Have"

```
"I understand all these features are important. To deliver 
reliably within our timeline, let's use a litmus test:

If we launched without feature X:
  → Would the system be USABLE? → Must Have
  → Would it be INCONVENIENT? → Should Have
  → Would someone MISS it? → Could Have
  → Wouldn't anyone notice? → Won't Have"
```

## Requirements Traceability Matrix 📋

Track every requirement from source to implementation to test:

```markdown
| Req ID | Requirement | Source | Priority | Component | ADR | Test Case | Status |
|---|---|---|---|---|---|---|---|
| FR-01 | SSO Login | Customer VP | Must | Auth Service | ADR-003 | TC-01 | In Progress |
| FR-02 | Search Products | Product Owner | Must | Search Service | ADR-005 | TC-07 | Not Started |
| NFR-01 | P95 < 500ms | SLA Agreement | Must | All Services | ADR-008 | LT-01 | Not Started |
```

---

# 4. Facilitation Techniques

## Workshop Facilitation Patterns

### Timeboxing

| Activity | Suggested Time | Rule |
|---|---|---|
| Brainstorming | 10–15 min | No discussion, just ideas |
| Discussion | 15–20 min | Structured, one voice at a time |
| Decision | 5–10 min | Vote or DACI |
| Wrap-up | 5 min | Actions, owners, deadlines |

### Dot Voting

When the group can't prioritize:

```
1. List all options on a board
2. Give each person 3–5 "dots" (votes)
3. Each person places their dots on their priorities
4. Count dots → ranked list
5. Discuss top 3 items
```

### Silent Writing → Share → Discuss

For introverted team members or when one person dominates:

```
1. Everyone writes their thoughts silently (3 min)
2. Round-robin: each person shares ONE idea (1 min each)
3. Group discussion on themes
4. Avoids the "loudest voice wins" problem
```

### The "How Might We" Technique

Convert problems into opportunities:

| Problem | "How Might We..." |
|---|---|
| "Reports are too slow" | "How might we deliver insights to managers in < 1 minute?" |
| "Users complain about login" | "How might we make authentication invisible to the user?" |
| "Deployments break things" | "How might we make deployments so safe that anyone can do them?" |

---

# 5. Managing Difficult Conversations

## Scenario Playbook

### Scenario 1: Customer Demands Impossible Timeline

```
❌ "That's impossible."

✅ "I want to deliver this on time as much as you do. Let me show 
   you what's feasible in that timeline, and what would need to 
   move to a follow-up phase:
   
   Option A: Core features by deadline, Phase 2 for advanced features
   Option B: All features, but 3 weeks later  
   Option C: Reduced scope + quality trade-offs (not recommended, 
             here's why...)"
```

### Scenario 2: Customer Keeps Changing Requirements

```
❌ "Stop changing the requirements."

✅ "I appreciate the evolving thinking — it means we're learning.
   Let's formalize this: each change goes through our change 
   request process, so we can transparently track the impact on 
   timeline and budget. Here's the current CR log — we've had 
   7 changes in 3 sprints, which has shifted the timeline by 
   2 weeks. Shall we do a scope re-baseline?"
```

### Scenario 3: Team Member Disagrees With Your Architecture

```
❌ "I'm the architect, this is how we're doing it."

✅ "That's a valid perspective. Let's work through it:
   1. What problem does your approach solve better?
   2. What are the trade-offs of each option?
   3. Let's write a quick ADR comparing both and let the evidence 
      decide."
```

### Scenario 4: Manager Asks You to Cut Corners

```
❌ "That's going to cause problems."

✅ "I can do that — here's what it means:
   - Short-term: We save 1 sprint
   - Medium-term: We accumulate X hours of tech debt
   - Long-term: Feature velocity drops ~30%
   
   I recommend we document this as a deliberate trade-off with 
   a review date. Here's the ADR."
```

### Scenario 5: Two Stakeholders Want Conflicting Things

```
❌ Pick a side.

✅ "Both perspectives have merit. Let me document the trade-offs 
   of each approach and set up a 30-minute session where we can 
   align. I'll prepare a decision matrix so we can evaluate 
   objectively."
```

## The Difficult Conversation Framework

```
1. PREPARE
   - Know your facts and data
   - Anticipate objections
   - Define your desired outcome
   
2. OPEN
   - State the issue clearly and neutrally
   - Acknowledge the other side's perspective
   
3. EXPLORE
   - Ask questions to understand their position
   - Listen actively (paraphrase to confirm)
   
4. PROPOSE
   - Present options (never just one)
   - Use evidence, not authority
   
5. AGREE
   - Document the decision
   - Define action items
   - Set a review date if uncertain
```

---

# 6. Presentation Mastery

## Audience-Calibrated Presentations

### For Technical Audiences

```
DO:
  ✅ Show architecture diagrams (C4 Level 2-3)
  ✅ Include code snippets or pseudo-code
  ✅ Discuss trade-offs with data
  ✅ Welcome questions mid-presentation
  
DON'T:
  ❌ Use marketing language
  ❌ Hide complexity
  ❌ Skip the "why" behind decisions
```

### For Executive Audiences

```
DO:
  ✅ Lead with business impact
  ✅ Use the Pyramid Principle (answer first)
  ✅ Max 7 slides
  ✅ Include clear "asks" (decisions you need)
  ✅ Use analogies for technical concepts
  
DON'T:
  ❌ Use technical jargon
  ❌ Show code or detailed architecture
  ❌ Ramble without a conclusion
  ❌ Exceed 30 minutes
```

### For Customer Audiences

```
DO:
  ✅ Start with their problem, not your solution
  ✅ Show progress with demos (not slides)
  ✅ Be transparent about risks
  ✅ End with next steps
  
DON'T:
  ❌ Oversell
  ❌ Use your internal jargon
  ❌ Skip the risk slide
  ❌ Leave without confirming action items
```

## The 10-20-30 Rule (Guy Kawasaki)

- **10** slides maximum
- **20** minutes maximum
- **30** point font minimum

## Storytelling Structure for Tech Presentations

```
1. THE PROBLEM (Set the scene)
   "Today, processing an order takes 45 minutes because..."

2. THE JOURNEY (What we explored)
   "We evaluated 3 approaches..."

3. THE SOLUTION (What we recommend)
   "We propose a real-time event pipeline that..."

4. THE EVIDENCE (Why this works)
   "In our PoC, processing time dropped to 2 seconds..."

5. THE ASK (What we need)
   "We need approval to proceed with Phase 1 by March 15."
```

---

# 7. Written Communication

## Email Templates

### Sharing a Technical Decision

```
Subject: [ADR-007] Decision: PostgreSQL for Order Service

Hi [stakeholders],

**Decision:** We will use PostgreSQL for the Order Service database.

**Why:** 
- Best fit for transactional writes (60% of operations)
- Team expertise (3 of 4 devs have production PG experience)
- Lower operational cost vs. MongoDB for this use case

**Alternatives considered:** MongoDB, DynamoDB (see full ADR attached)

**Impact:** None on timeline. Slight reduction in complexity.

**Action needed:** Please review by [date] if you have concerns.

Full ADR: [link]
```

### Escalating a Risk

```
Subject: ⚠️ Risk: Payment Gateway Rate Limits May Block Launch

Hi [PM, DM],

**Issue:** Our testing revealed the payment gateway enforces a 
100 req/min rate limit. We expect 300 req/min at launch.

**Impact:** Launch could fail under expected load.

**Options:**
1. Negotiate higher rate limit with vendor (2 weeks, $X/mo extra)
2. Implement request queuing (1 week dev effort)
3. Accept risk and hope for gradual ramp-up (not recommended)

**Recommendation:** Option 2 (queue) + Option 1 (negotiate for growth)

**Decision needed by:** [date] — this is on the critical path.

Happy to discuss in detail.
```

### Post-Meeting Summary

```
Subject: Meeting Notes — [Topic] | [Date]

Hi all,

## Summary
[2-3 sentence summary of what was discussed and decided]

## Decisions Made
1. [Decision] — Owner: [name]
2. [Decision] — Owner: [name]

## Action Items
| # | Action | Owner | Deadline |
|---|---|---|---|
| 1 | | | |
| 2 | | | |

## Open Questions (Parking Lot)
- [Question 1] — to be addressed in next session

## Next Meeting
[Date/time] — [Topic]

Please reply if anything is missing or incorrect.
```

---

# 8. Politics Navigation

## The Political Landscape

Every organization has politics. Ignoring them doesn't make them go away — it makes you a casualty.

### Common Political Dynamics

| Dynamic | What Happens | SA Strategy |
|---|---|---|
| **Turf War** | Departments protect their domain | Propose solutions that give each team ownership of a piece |
| **Not Invented Here** | Customer team resists external solutions | Involve them early, make it "our" solution |
| **Hidden Agenda** | Stakeholder has undisclosed goals | Build relationships, ask open questions, read between lines |
| **Decision Avoidance** | Nobody wants to decide (fear of blame) | Present DACI framework, define who decides |
| **Blame Culture** | Mistakes are punished | Document decisions (ADRs), share accountability |
| **Champion vs. Blocker** | One supports you, another opposes | Build coalition with champion, address blocker's concerns directly |

### Building Political Capital

```
1. DELIVER FIRST, THEN ADVOCATE
   Build credibility through small wins before pushing big changes

2. FIND YOUR CHAMPIONS
   Identify influential people who support your ideas

3. UNDERSTAND MOTIVATIONS
   Everyone has goals — align your proposals with their goals

4. NEVER SURPRISE ANYONE
   Pre-wire meetings — share your proposal 1:1 before the group session

5. SHARE CREDIT GENEROUSLY
   Make others look good → they become your allies

6. KEEP RECEIPTS
   Document everything — decisions, rationale, agreements
```

### The Pre-Wire Technique

Before any important meeting where you need a decision:

```
1. Identify the key decision-makers
2. Meet with each one individually (1:1)
3. Share your proposal and listen to their concerns
4. Adjust your proposal based on their input
5. When you present in the group meeting, 
   everyone has already seen it → smooth approval

This is NOT being manipulative. 
This is being PREPARED and RESPECTFUL of people's time.
```

---

*Previous: [02 — Technical Mastery Deep Dive](./02-deep-dive-technical-mastery.md)*
*Next: [04 — Team Leadership Deep Dive](./04-deep-dive-team-leadership.md)*
