# CURRENT_CONTEXT

> This document is the short-lived resume checkpoint for Project Builder.
>
> Update it after meaningful learning sessions so the apprenticeship can resume even if a chat ends or there is a gap.
>
> Historical milestones belong in `PROJECT_BUILDER_STATE.md`.

## Repository Version

v0.5.0

## Last Updated

23 August 2026

## Current Phase

Phase 2 — Building Software / Architecture Foundations

The long-term roadmap remains unchanged: Phase 1 Learning Reality → Phase 2 Building Software → Phase 3 Engineering Systems → Phase 4 AI Engineering → Phase 5 AI Architecture.

## Current Learning Track

Domain Thinking and business-aligned architecture foundations.

## What We Have Recently Learned

- Responsibility should belong to a clear unit.
- Business changes should primarily affect the unit that owns the corresponding responsibility.
- Abstraction hides implementation details that callers do not need to know.
- Dependency inversion means the higher-level business owner controls the contract rather than depending on a concrete implementation.
- Contracts define what a capability promises, not how it implements the promise.
- Business domains are discovered from real business responsibilities; they are not invented by software.
- Technical capabilities such as AI, OCR, Email, Notification, Storage, and Authentication are enablers and are not automatically business domains.
- Business data should remain owned by the domain responsible for its business meaning/lifecycle.
- A domain may use another domain's information through a defined contract rather than reaching into its implementation or database.
- Needing data does not imply owning that data.
- Availability problems should not be solved by accidentally creating a second owner of business data.
- A domain can temporarily cache/use another domain's data without becoming its business owner, provided ownership remains explicit.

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
Technical Capabilities
      ↓
Implementation
```

## Project Builder Application

Current example domains/capabilities discussed for the CA/compliance product include:

Business domains:
- Client Management
- Document Management
- Compliance
- Billing
- Communication

Technical/shared capabilities:
- AI
- OCR / extraction
- Email
- Notification
- Authentication
- Storage
- Audit logging

Example boundary:
- Document Management owns the document lifecycle.
- Compliance owns compliance operations and compliance interpretation.
- If Compliance needs a client's PAN, Client Management remains the owner of the client information and exposes the required information through a contract.

## Current Stopping Point

We are discussing what should happen when one business domain needs another domain's information and the owning domain is temporarily unavailable.

Latest conclusion:
- Compliance should not become the owner merely because Client Management is unavailable.
- Depending on business needs, the requesting operation can retry, fail gracefully, or move to a pending/asynchronous state.
- The technical availability strategy must not silently create a second business owner.

## Next Session

Continue Domain Thinking with domain-to-domain communication:

1. When should one domain call another through a synchronous contract?
2. When should communication become asynchronous?
3. When do events make sense?
4. What does an event mean from a business perspective?
5. Apply the distinction to Project Builder only after understanding the general principle.

## Learning Rhythm Decision

The Builder raised a valid concern that recent sessions were becoming too startup-heavy. The curriculum remains the priority; Project Builder is the application laboratory, not the syllabus itself.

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
