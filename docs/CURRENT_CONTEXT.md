# CURRENT_CONTEXT

> Resume checkpoint for the AI Architect Bootcamp. Historical milestones belong in `PROJECT_BUILDER_STATE.md`.

## Repository Version

v0.7.0

## Last Updated

10 December 2026

## Career Target Decision

- Professional experience: 8–12 years.
- Existing professional strength: Senior QA / automation background.
- Preferred work: a mix of hands-on building, architecture and customer problem-solving.
- Near-term target: Applied AI Engineer / AI Engineer / GenAI Engineer.
- Long-term destination: AI Architect / AI Platform Architect.
- Differentiator: FDE capability—customer discovery, enterprise integration, deployment and business-value measurement.
- Do not assume overall professional tenure equals production AI engineering seniority. Target level must be supported by demonstrated implementation and operational ownership.

## Revised Learning Strategy

Production AI Engineering → Applied AI delivery → AI Architecture.

The five-phase structure is retained, but execution is accelerated and implementation starts earlier:
- Phase 0: practical engineering capability audit; refresh only demonstrated gaps.
- Phase 1: software engineering and architecture.
- Phase 2: production systems engineering.
- Phase 3: Applied AI engineering.
- Phase 4: production AI systems and platform architecture.
- FDE capability is integrated across projects rather than treated as a separate framework syllabus.

Learning allocation:
- 30% concepts and architecture reasoning
- 50% implementation
- 20% testing, evaluation and review

The Local AI Engineering track (Ollama, tokenization, context windows, KV cache and local inference) remains separate.

## Current Learning Phase

Phase 1 — Software Engineering and Architecture (corresponds to the previous Phase 2).

## Current Learning Track

Software design revision → Reliable Event Delivery → practical implementation.

## Previously Established Knowledge

The Builder has worked through:
- functions, abstraction and separation of responsibilities
- Single Responsibility Principle
- dependency versus ownership
- loose coupling
- domain thinking, ownership and boundaries
- contracts and domain-to-domain communication
- synchronous versus asynchronous communication
- events and failure isolation
- eventual consistency
- idempotency
- atomicity and ownership of recovery

## Most Recent Learning Checkpoint

The last session was a revision of software design fundamentals:
- Functions support reuse, consistency and maintainability.
- A large function with unrelated responsibilities creates coupling and a broad change surface.
- A component may depend on another component's result without owning its business rules.
- The payslip generator should consume a calculated bonus amount rather than own bonus policy.

**Pending challenge:** Three employee categories (Standard, Senior, Contract) have different bonus policies. Choose between:
A. Three functions selected by the payslip generator.
B. A separate bonus-calculation component selects the policy and returns the amount; the payslip generator consumes the amount.
C. All policies inside the payslip generator.

Resume by asking the Builder to choose and justify. Keep this as a short warm-up; do not restart the full functions/OOP curriculum.

## Immediate Next Steps

1. Complete the bonus-policy design challenge.
2. Finish Reliable Event Delivery: broker purpose, acknowledgements, retries, at-least-once delivery, transactional outbox, dead-letter handling and recovery.
3. Implement a small reliable event workflow and test duplicate delivery and failures.
4. Run the Phase 0 capability audit through a practical service exercise. Check Python, Git, testing, APIs, SQL, async programming, Linux and security; teach only gaps exposed.
5. Continue into production systems engineering and deployment.

## Teaching Rules

- Be concise, direct and interactive.
- Ask one question or set one practical task at a time.
- Do not over-explain or over-praise.
- Prefer practical implementation immediately after concepts.
- Use Codex to assist, but require the Builder to understand and verify code.
- Do not restart completed fundamentals without evidence of a gap.
- Use simple examples (orders, payments, accounts, documents, notifications) before domain-specific examples.
- Keep the Ground Ops Assistant repository out of scope unless the Builder explicitly reopens it.

## Continuity Rule

After meaningful sessions, update the current topic, conclusions, stopping point, next action and any roadmap decision here.
