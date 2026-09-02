# Roadmap Audit — Applied AI / FDE Feedback

**Date:** 2 September 2026  
**Status:** Reviewed — no immediate sequencing change

## Why this exists

External feedback challenged the bootcamp on Applied AI/FDE readiness: real AI systems, evaluation, measurable quality, runnable portfolio artifacts, production concerns, customer discovery, implementation volume, and the risk of spending too much time on fundamentals.

This document records the decision so the feedback is not lost in chat history.

## Director assessment

The feedback is useful, but it mixes three questions:

1. Is the current curriculum sound?
2. Is the curriculum sufficient for an Applied AI/FDE role?
3. Does the current repository already demonstrate a hireable portfolio artifact?

The answers can differ.

The current Phase 2 architecture/distributed-systems work is still the correct resume point. The feedback is primarily a **quality bar for later phases and portfolio execution**, not evidence that the current sequence should be abandoned.

## Accepted future requirements

Before or during Phase 4/5, explicitly validate:

- working LLM-backed systems
- retrieval/grounding where appropriate
- tool use where appropriate
- labeled/representative evaluation cases
- measurable quality
- faithfulness/groundedness where applicable
- refusal/failure behavior
- latency
- cost
- tracing/observability
- prompt/version management
- regression testing and CI quality gates
- runnable public portfolio artifacts
- customer discovery and AI-vs-non-AI judgment if FDE remains a target
- enough implementation to make architecture claims executable and inspectable

## Sequencing decision

Do **not** jump from the current architecture work directly into agents or AI frameworks merely to satisfy the feedback.

Continue the existing sequence:

```text
Phase 2
  ↓
Phase 3 Engineering Systems
  ↓
Phase 4 AI Engineering
  ↓
Phase 5 AI Architecture
```

Within Phase 4/5, however, the quality bar is now higher: **learn → build → evaluate → measure → operate → demonstrate**.

## Portfolio decision

GST/compliance examples remain useful teaching cases because they expose architectural failure modes clearly. They are not required to be the final portfolio story.

Project Builder should eventually become stronger technical evidence, and at least one later artifact should be easy for an external reviewer to run and inspect.

## Fundamentals decision

Do not restart variables/data types/basic programming as the main path. Revisit fundamentals only when evidence of a real gap appears.

## Repository references

- `CURRICULUM.md` — future Phase 4/5 quality bar
- `AI_MENTOR_GUIDE.md` — mentor/evidence/feedback protocol
- `notes/architecture/applied-ai-readiness-criteria.md` — detailed feedback assessment
- `docs/CURRENT_CONTEXT.md` — immediate learning resume point
- `docs/PROJECT_BUILDER_STATE.md` — durable apprenticeship state

## Current resume point

**Reliable Event Delivery**.

No change to the immediate learning path was made by this audit.
