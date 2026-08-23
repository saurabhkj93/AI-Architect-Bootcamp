# CURRENT_CONTEXT

> This document is the short-lived resume checkpoint for Project Builder.
> Update it after meaningful learning sessions so the apprenticeship can resume even if a chat ends or there is a gap.
> Historical milestones belong in `PROJECT_BUILDER_STATE.md`.

## Repository Version

v0.6.0

## Last Updated

23 August 2026

## Current Phase

Phase 2 — Building Software / Architecture Foundations

The long-term roadmap remains unchanged: Phase 1 Learning Reality → Phase 2 Building Software → Phase 3 Engineering Systems → Phase 4 AI Engineering → Phase 5 AI Architecture.

## Current Learning Track

Domain Thinking → Domain-to-Domain Communication → Distributed-systems foundations.

## Today's Learning

We moved from synchronous vs asynchronous communication into events, failure isolation, eventual consistency, idempotency, and atomicity.

### Synchronous vs Asynchronous

- Synchronous communication is appropriate when the caller needs the other domain's result before its own business operation can complete.
- Asynchronous communication is appropriate when the downstream work does not need to complete before the initiating operation can succeed.
- The decision is based on the business dependency and required timing, not simply on the fact that two domains are different.
- The same business event can lead to different communication patterns for different consumers depending on each consumer's business requirement.

### Events and Failure Isolation

- A completed business action can be represented as a business event, such as `GST_FILING_COMPLETED`.
- Downstream consumers can process that event independently.
- If Billing is temporarily unavailable after a filing has succeeded, the filing remains successful; Billing is responsible for recovering and bringing its own state up to date.
- A downstream failure should not automatically invalidate an already-completed business fact.

### Eventual Consistency

Asynchronous processing can temporarily leave domains in different states:

```text
GST Filing     = COMPLETED
Billing        = PENDING UPDATE
Analytics      = PENDING UPDATE
Notification   = PENDING
```

Later, consumers catch up and the system reaches the desired state. This is eventual consistency.

### Idempotency

- Distributed systems may deliver the same logical event more than once.
- Idempotency means processing the same operation multiple times produces the same final business result as processing it once.
- `Set status = PAID` can be made naturally idempotent; `Add ₹100` is not naturally idempotent.
- A consumer can use a unique event/operation ID to detect an event it has already processed.
- Checking only whether the current state looks the same is not a general idempotency solution; the system may need to identify the specific operation that was already applied.

### Atomicity

- Atomicity addresses partial execution: related changes should either all succeed or all fail as one transaction.
- Example: updating an invoice and recording an event as processed should be one atomic database transaction when they belong to the same database.
- If one part fails, the transaction rolls back so a retry can safely attempt the work again.
- Idempotency answers `What if I receive the same operation twice?`; atomicity answers `What if the operation partially succeeds?`.

### Ownership of Recovery

When domains have separate databases, they cannot share one database transaction across the boundary.

- GST Filing owns the fact that the filing completed.
- Billing owns its invoice state and its recovery/retry processing.
- GST Filing should not reach into Billing's database to repair Billing's state.
- The deeper principle is that the business owner owns the state and mechanisms needed to keep its responsibility correct; database ownership follows from that responsibility.

## Current Domain Thinking Model

```text
Business Mission
      ↓
Business Problems
      ↓
Business Domains
      ↓
Responsibilities & Ownership
      ↓
Boundaries
      ↓
Contracts
      ↓
Domain-to-Domain Interaction
      ↓
Communication Pattern
      ↓
Events / Consistency / Failure Handling
      ↓
Technical Capabilities
      ↓
Implementation
```

## Learning Preference Clarification

GST, billing, and compliance terminology can sometimes distract from the architecture lesson. Use simple examples first (orders, payments, notifications, accounts, documents) and map the principle back to Project Builder only when useful. The Builder does not need CA-domain expertise to learn architecture.

## Current Stopping Point

We have established the basic reasoning behind:

- synchronous vs asynchronous communication
- business events
- failure isolation
- eventual consistency
- duplicate delivery
- idempotency
- atomicity and transactions
- ownership of downstream recovery

## Next Session

Continue from here by deriving how reliable asynchronous event delivery works, without jumping directly into Kafka or framework implementation.

Next concepts:

1. Message brokers and why they are useful.
2. Acknowledgements and retries.
3. At-least-once delivery.
4. The transactional outbox and the failure between committing business state and publishing an event.
5. Dead-letter handling and recovery.

Keep the reasoning business-first before introducing tooling.

## Learning Rhythm Decision

The curriculum remains the priority; Project Builder is the application laboratory, not the syllabus itself.

Target session balance:
- ~70% architecture/engineering curriculum
- ~20% Project Builder application
- ~10% review and reasoning

Sessions should favor shorter, focused explanations and more questioning. Avoid excessive praise and unnecessary length.

## Continuity Rule

At the end of meaningful sessions, update this file with:
- current topic
- key conclusions
- current stopping point
- next session
- important roadmap decisions

The repository is the persistent resume point if conversation context is lost.
