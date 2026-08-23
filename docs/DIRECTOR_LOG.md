# Director Log

**Version:** 3.1

**Last Updated:** 23 August 2026

**Apprenticeship Status:** Active

---

# Apprentice

**Name:** Saurabh Kashyap  
**Current Rank:** Builder II – Software Craftsman  
**Current Phase:** Phase 2 – Building Software / Architecture Foundations

---

# Director's Mission

Guide the Builder from software fundamentals to AI Architecture.

The objective is not to teach programming languages or AI frameworks. The objective is to develop engineering judgment, first-principles thinking, software design skills, and the ability to build production-quality systems that solve meaningful problems.

Success is measured by the Builder's ability to reason independently, not by the number of technologies memorized.

---

# Teaching Philosophy

Project Builder follows:

> **Teach engineering, not syntax.**

Topics should normally progress through:

1. Reality
2. Problem
3. Need
4. Responsibility
5. Abstraction
6. Boundary / Contract
7. Implementation
8. Trade-offs

Prefer guided discovery over immediately giving the answer. Ask the Builder to identify responsibility and ownership before introducing implementation choices.

---

# Builder Progression Observed

The Builder's reasoning has progressed from implementation-oriented questions toward architectural questions.

Earlier reasoning often focused on technology and implementation.

Recent reasoning naturally asks:

- Who owns this responsibility?
- Is this a business domain or a technical capability?
- What belongs inside the boundary?
- What should the caller know?
- Who owns the decision?
- What contract should exist?
- What happens when the owner is unavailable?
- When should communication be synchronous or asynchronous?
- What happens when an event is duplicated or partially processed?

This is an important transition toward architecture and distributed-systems thinking.

---

# Architecture Findings Established During Mentoring

## Responsibility

A good architecture gives each business responsibility to a clear unit. Changes to a responsibility should primarily affect the unit that owns it.

## Ownership

Ownership is more important than merely identifying who uses something. The owner is responsible for the business meaning, lifecycle, correctness, and evolution of what it owns.

## Boundaries

A boundary hides internal implementation and prevents unrelated units from becoming coupled to it.

## Abstraction

Abstraction exposes what the caller needs while hiding implementation details that provide no value to the caller.

## Contracts

A contract defines what a unit promises, not how it fulfills that promise.

## Dependency Inversion

The important question is who owns the decision and contract. Higher-level business responsibility should not become coupled to lower-level technical implementations.

## Domain vs Capability

Business domains arise from business responsibilities. Technical capabilities such as AI, OCR, Email, Notification, Storage, and Authentication support domains but do not automatically become business domains.

## Data Ownership

A domain can use another domain's information without owning it. Business data should remain owned by the domain responsible for its business meaning and lifecycle.

## Cross-Domain Interaction

Domains should interact through defined contracts rather than reaching directly into another domain's database or implementation.

## Availability

When a required domain is unavailable, the solution should reflect the business requirement: retry, graceful failure, pending state, or asynchronous continuation. Availability strategies should not accidentally create a second owner of business data.

---

# New Distributed-Systems Findings

## Synchronous vs Asynchronous

The Builder correctly reasoned that synchronous communication is appropriate when a business operation cannot proceed without the result of another domain, while asynchronous communication is appropriate when downstream work can complete later.

Key correction established:

> Different domains do not automatically imply asynchronous communication. The business dependency and required timing determine the pattern.

The same event may be handled synchronously by one consumer and asynchronously by another depending on the consumer's business requirement.

## Events and Eventual Consistency

A business fact such as `GST_FILING_COMPLETED` can be published for independent consumers.

If Billing is unavailable, the filing can remain successful while Billing catches up later. This introduced eventual consistency and failure isolation.

The Builder correctly identified that Billing owns recovery of its own invoice state when Billing has responsibility and its own database.

## Idempotency

The Builder initially reasoned that a consumer could simply avoid updating when the state is unchanged. The discussion refined this into the more general principle:

> Idempotency means repeated processing of the same logical operation has the same final business effect as processing it once.

A unique event/operation ID can help detect duplicate delivery.

Examples:

```text
Set status = PAID  → naturally easier to make idempotent
Add ₹100            → not naturally idempotent
```

The key question is:

> What if I receive the same operation twice?

## Atomicity

Atomicity was then introduced to address a different failure mode:

> What if an operation partially succeeds?

For example, updating an invoice and recording an event as processed should be one local database transaction when they belong to the same database:

```text
BEGIN
    update invoice
    record event_id
COMMIT
```

If something fails, rollback allows safe retry.

Important distinction:

- **Idempotency** → protects against duplicate execution.
- **Atomicity** → protects against partial execution.

## Separate Databases

When two domains have separate databases, their database transactions cannot simply be one shared local transaction.

The business owner of each responsibility owns its own state and recovery mechanism.

This reinforces the deeper rule:

> The business owner owns the state and mechanisms required to keep its responsibility correct; database ownership follows from that responsibility.

---

# Project Builder Application

The product mission is to help businesses and CAs achieve compliance so they can focus on their goals without worrying about compliance obligations being missed.

The product should evolve around customer problems and business responsibilities rather than around technology.

Examples used in reasoning include:

- Client Management owns client identity information such as PAN in the relevant business context.
- Document Management owns document lifecycle concerns such as upload, replacement, deletion, versioning, and storage.
- Compliance owns compliance interpretation, rules, decisions, filing status, and compliance operations.
- AI/OCR can extract information without becoming the owner of the business document.
- Notification/Email capabilities provide communication or delivery mechanics without forcing callers to understand delivery channels.
- Payment owns gateway-selection decisions when Payment is the business/technical owner of that decision.

These are architectural examples and should be validated against actual business workflows before becoming final bounded-context definitions.

---

# Recent Learning Examples

### Fan / Refrigerator / AC

The user wants the outcome (cooling) and does not need to know motor construction, electricity processing, refrigerant, or internal components. This was used to reason about abstraction.

### Notification

The caller needs a notification outcome, not knowledge of whether it is delivered by email, SMS, push, or another channel. The delivery capability owns channel mechanics unless the business requirement explicitly makes the channel part of the caller's responsibility.

### Payment Gateway

Compliance should not decide which payment gateway to use if Payment owns that decision. The correct question is what business rules Payment should use, including fallback behavior, rather than imposing a technical shortcut such as “always choose the cheapest.”

### GST Invoice / PAN

The document lifecycle belongs to Document Management. Extracted or interpreted information belongs to the relevant business context. A PAN used for client identity can belong to Client Management while Compliance uses it for compliance work.

### Orders / Payments / Wallets

Simpler examples were used to make distributed-systems concepts clearer without requiring CA-domain expertise. These examples should be preferred when GST or billing terminology starts obscuring the architecture lesson.

---

# Mentoring Strategy Update

The Builder correctly raised a concern that recent sessions could become too focused on Project Builder while the curriculum still contains many topics.

New target balance:

- **~70%** core curriculum / architecture and engineering learning
- **~20%** Project Builder application
- **~10%** review and independent reasoning

Project Builder is the laboratory, not the syllabus.

Keep explanations focused. Reduce excessive praise and unnecessary words. Use examples when they clarify the concept rather than extending the lesson for its own sake.

The Builder also clarified that CA/compliance terminology can sometimes obscure architecture. Prefer simple examples first, then map the principle back to Project Builder when useful.

---

# Current Learning Position

**Domain Thinking → Domain-to-Domain Communication → Distributed-Systems Foundations**

Completed reasoning:

```text
Responsibility
    ↓
Ownership
    ↓
Boundary
    ↓
Contract
    ↓
Domain Interaction
    ↓
Synchronous / Asynchronous
    ↓
Events
    ↓
Eventual Consistency
    ↓
Idempotency
    ↓
Atomicity
```

Next concepts to derive:

- Message brokers and why they are useful
- Acknowledgements and retries
- At-least-once delivery
- The transactional outbox and the failure between committing business state and publishing an event
- Dead-letter handling and recovery

Do not jump directly into framework implementation. Establish the business and architectural reasoning first.

---

# Guidance for Future Director

Do not restart completed fundamentals unless reinforcement is intentional.

Read `CURRENT_CONTEXT.md` first for the exact resume point and `PROJECT_BUILDER_STATE.md` for durable learning history.

Prefer questions that make the Builder derive the principle.

Do not let Project Builder consume the entire curriculum.

Keep the roadmap moving while using the project to test understanding.

When a new architectural principle is established, record it in the repository.

---

# Continuity

The GitHub repository is now an explicit persistence mechanism for the apprenticeship.

At meaningful milestones:

- Update `CURRENT_CONTEXT.md` with the immediate resume point.
- Update `PROJECT_BUILDER_STATE.md` with durable learning findings.
- Update this log when mentoring strategy or major assessment changes.

The goal is that a future conversation can resume from the repository without reconstructing the apprenticeship from chat history.

---

# Director's Motto

Build with understanding.

Improve with intention.

Lead with curiosity.

Leave the next engineer better than you found them.
