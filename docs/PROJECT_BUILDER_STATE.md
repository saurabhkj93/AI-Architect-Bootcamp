# Project Builder State

**Repository Version:** v0.5.0  
**Last Updated:** 23 August 2026  
**Current Rank:** Builder II – Software Craftsman  
**Current Phase:** Phase 2 — Building Software / Architecture Foundations  
**Apprenticeship Status:** Active

---

# Purpose

Project Builder is an engineering apprenticeship documenting the journey from software fundamentals to AI Architecture.

The repository is a living engineering artifact. It records not only what was learned, but the reasoning, architectural decisions, corrections, and current resume point.

---

# Learning Philosophy

Every important concept follows:

```text
Reality
    ↓
Problem
    ↓
Need
    ↓
Responsibility
    ↓
Abstraction
    ↓
Contract / Boundary
    ↓
Implementation
    ↓
Engineering Trade-offs
    ↓
Production Systems
```

Understanding comes before implementation. Syntax and frameworks are means, not the destination.

---

# Current Roadmap

## Phase 1 — Learning Reality ✅

Completed foundation work around:

- First-principles thinking
- Variables
- Data Types
- Collections
- Lists
- Sets
- Dictionaries
- Objects
- Classes
- Why abstractions exist

## Phase 2 — Building Software 🔄

Current phase. The original roadmap emphasizes Python, functions, OOP, modules, packages, error handling, files, problem solving, software design, and projects. Architecture foundations are now being integrated so implementation is guided by responsibility and ownership rather than technology-first thinking.

## Phase 3 — Engineering Systems ⏳

Planned areas:

- Algorithms
- Advanced Data Structures
- Databases
- Networking
- Linux
- Docker
- Kubernetes
- CI/CD
- Cloud Fundamentals
- System Design
- Distributed Systems

## Phase 4 — AI Engineering ⏳

Planned areas:

- LLM APIs
- Prompt Engineering
- Embeddings
- Vector Databases
- RAG
- MCP
- LangChain
- LangGraph
- AI Agents
- Multi-Agent Systems
- Evaluation
- Observability
- Production AI Systems

## Phase 5 — AI Architecture ⏳

Planned areas:

- Enterprise Architecture
- AI Platform Design
- Large-Scale Agent Systems
- Engineering Leadership
- Open Source
- Mentoring
- Technical Strategy
- Product Thinking

---

# Architecture Learning — Consolidated Findings

## 1. Responsibility and Ownership

A good architecture gives each business responsibility to a clear unit.

A business change to one responsibility should primarily affect the unit that owns that responsibility. Other units should adapt through stable boundaries rather than becoming coupled to internal implementation.

Ownership is the foundation for deciding where behavior and data belong.

## 2. Boundaries

A boundary separates one responsibility from another.

A caller should not need to know how another unit performs its responsibility. Internal implementation details should remain behind the boundary.

Example:

```text
Caller
  ↓
Contract
  ↓
Owning Unit
  ↓
Internal implementation
```

## 3. Abstraction

Abstraction hides details that the caller does not need in order to use a capability.

Examples discussed:

- A fan provides cooling without exposing motor construction, electrical processing, or internal mechanics.
- A refrigerator provides food cooling without exposing its internal cooling process.
- An AC provides room cooling without requiring the caller to understand refrigerant, conversion, or internal components.

The caller cares about the promised outcome, not the implementation.

## 4. Dependency Inversion

Dependency inversion is about ownership of the dependency relationship.

A higher-level business owner should define or depend on an abstraction/contract rather than being coupled to a concrete implementation owned by a lower-level technical detail.

Example:

```text
Compliance
    ↓
Compliance needs payment
    ↓
Payment contract
    ↓
Payment module decides gateway
    ↓
Gateway implementation
```

Compliance does not own the decision of which payment gateway is used. The Payment module owns that decision.

A useful architecture question is therefore:

> Who owns the decision?

Do not prematurely assume a default such as “always use the cheapest gateway.” First gather the business rules, including what should happen when the preferred option is unavailable, then direct the owning team to change its decision logic.

## 5. Contracts

A contract describes what a unit promises to do, not how it does it.

Example:

```text
Notification contract:
Send a message to a valid client at the appropriate time.
```

The caller should not need to know whether the message is delivered by email, SMS, push notification, WhatsApp, or another channel unless that channel is itself part of the caller's business responsibility.

The notification capability owns delivery mechanics.

## 6. Capability vs Business Domain

A business domain exists because the business has a meaningful responsibility.

A technical capability exists to enable one or more business responsibilities.

Therefore:

- AI is a technical capability, not automatically a business domain.
- OCR is a technical capability.
- Email is a communication capability.
- Notification is a delivery capability.
- Storage is a technical capability.

A capability should not acquire business ownership merely because it processes business data.

## 7. Domain Thinking

When identifying domains, ask:

> What business responsibility exists here?

Do not group unrelated responsibilities into one service merely because they are technically convenient to implement together.

Examples of distinct business responsibilities discussed:

- Onboarding new clients
- Hiring talent
- Billing customers
- Paying employees
- Designing new systems
- Improving work/processes
- Compliance operations

These should not automatically become one service. A single service containing unrelated business units creates unclear ownership and can become a large failure/coupling boundary.

## 8. Business Data Ownership

The domain responsible for the business meaning and lifecycle of data should own it.

Examples:

- A GST invoice PDF belongs to the domain responsible for document lifecycle, not AI or OCR.
- Document Management owns upload, replacement, deletion, versioning, storage, and document lifecycle concerns.
- Compliance owns compliance interpretation, compliance decisions, filing status, rules, and related business operations.

The same underlying information may be used by multiple domains, but usage does not automatically transfer ownership.

## 9. Data Usage vs Data Ownership

A domain can need another domain's information without owning that information.

Example:

```text
Client Management
    owns client identity / PAN information

Compliance
    uses PAN information for compliance work
```

The correct architectural question is not merely:

> Who uses this data?

Ask:

> Who gives this data its business meaning and owns its lifecycle for this responsibility?

## 10. Cross-Domain Access

A business domain should not reach directly into another domain's database or implementation merely because it needs information.

Preferred model:

```text
Compliance
    ↓
Defined contract
    ↓
Client Management
    ↓
Allowed client information
```

Client Management decides how to obtain and validate its information internally.

Compliance does not need to know the database, tables, storage mechanism, or extraction process.

## 11. Domain Failure and Availability

If Compliance needs Client Management and Client Management is temporarily unavailable, the architectural question is not simply “how many retries?”

Possible business behaviors include:

- Retry for a reasonable period.
- Fail gracefully with an appropriate message.
- Place the operation into a pending state.
- Resume asynchronously when the dependency becomes available.

The correct choice depends on the business operation and its timing requirements.

A critical principle emerged:

> Availability problems should not be solved by accidentally creating a second owner of business data.

A temporary cache or copy can be an implementation strategy, but it does not automatically make the consuming domain the business owner.

## 12. Business Meaning of Extracted Data

The same document can produce information used by different business domains.

Example:

```text
PAN Card PDF
      ↓
Document Management owns document lifecycle
      ↓
AI/OCR extracts information
      ↓
Client Management may own client identity information
      ↓
Compliance may use PAN for compliance operations
```

Ownership depends on the business context and responsibility, not simply on which technical component performed extraction.

## 13. Change Isolation

A strong boundary allows internal business or technology changes to remain local.

Examples:

- Changing GST compliance rules should primarily affect Compliance.
- Changing document retention/versioning should primarily affect Document Management.
- Replacing Google Vision/AWS/OCR technology should not force business domains to change their contracts.
- Replacing an email delivery channel should not require callers to understand the new channel.
- Changing a payment gateway should be contained within the Payment module when gateway selection is its responsibility.

This is the practical value of responsibility, ownership, abstraction, and contracts working together.

---

# Project Builder Business Model — Current Understanding

The product exists to help companies and CAs achieve compliance so they can focus on their actual business goals and sleep peacefully without worrying about compliance obligations being missed.

The product should evolve so that customers can focus on their goals while the system continues to handle compliance responsibilities reliably.

The customer set is broader than one role: companies, businesses, and CAs can all be customers.

This business understanding should guide future domain discovery rather than starting from technology components.

---

# Project Builder — Current Domain/Capability Examples

Potential business domains discussed:

- Client Management
- Document Management
- Compliance
- Billing
- Communication / notification-related business responsibilities

Technical capabilities discussed:

- AI
- OCR / document extraction
- Email
- Notification delivery
- Storage
- Authentication

These are working examples, not final bounded-context decisions. Future domain modelling should validate them against actual business workflows.

---

# Important Reasoning Patterns Learned

When designing a system, ask:

1. What business responsibility exists?
2. Who owns that responsibility?
3. What data belongs to that responsibility?
4. What does another unit actually need to know?
5. What contract should expose that need?
6. What implementation details should remain hidden?
7. What business changes should remain local?
8. What happens when another unit is unavailable?
9. Does a proposed solution accidentally create a second owner?
10. Is this actually a business domain, or merely a technical capability?

---

# Learning Process Decision

The Builder raised a concern that sessions could become too focused on Project Builder while the overall roadmap has many topics remaining.

Decision:

```text
~70%  Core curriculum / architecture learning
~20%  Project Builder application
~10%  Review / independent reasoning
```

Project Builder is the laboratory for applying concepts. It is not intended to replace the curriculum.

Sessions should be concise and focused. Avoid excessive praise and unnecessary verbosity; use examples when they clarify a difficult concept.

---

# Current Session Position

The current learning thread is **Domain Thinking → Domain-to-Domain Communication**.

We have established:

```text
Domain ownership
      ↓
Boundary
      ↓
Contract
      ↓
Domain interaction
```

Next questions:

- When should a domain call another domain synchronously?
- When should an operation become asynchronous?
- When are events appropriate?
- What is the business meaning of an event?
- What consistency trade-offs follow from asynchronous communication?

These concepts should be learned generally first and then applied to Project Builder.

---

# GitHub Continuity Rule

`docs/CURRENT_CONTEXT.md` is the short-lived resume checkpoint.

This document records the durable learning state and major findings.

After meaningful milestones:

1. Update `CURRENT_CONTEXT.md` with the exact stopping point.
2. Update this state document when a durable learning milestone is completed.
3. Update the Director log for mentoring/learning-process decisions.
4. Keep commits small and logically meaningful.

The repository should remain usable as the source of truth if conversation context is lost.

---

# Definition of Progress

Progress is measured by the Builder's ability to reason independently about:

- Responsibility
- Ownership
- Boundaries
- Contracts
- Abstraction
- Dependency direction
- Domain modelling
- Change isolation
- Failure behavior
- System trade-offs

The goal is not to memorize architecture principles. The goal is to derive sound decisions from business reality.
