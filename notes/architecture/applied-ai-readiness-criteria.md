# Applied AI / FDE Readiness — Architecture Review Notes

## Purpose

This note records external feedback received about the bootcamp and the Director's assessment of that feedback.

The feedback is treated as an **audit and set of future quality requirements**, not as an automatic reason to change the current learning sequence.

## Feedback assessment

### 1. A real AI system is still missing

Valid gap for the eventual Applied AI portfolio.

The bootcamp currently has no completed LLM-powered, retrieval-grounded, tool-using system. This is acceptable at the current Phase 2/3 stage, but Phase 4 must produce working AI systems rather than only notes about AI technologies.

### 2. AI evaluation is missing

Valid and important.

Eventually an AI system should be evaluated with labeled/representative cases and measurable criteria such as correctness, groundedness/faithfulness, refusal behavior where relevant, latency, and cost.

Quality should be measurable rather than demonstrated only through a few successful prompts.

### 3. Prompt → measurable system is the required jump

Strong observation.

The eventual AI path should not stop at prompt engineering. It must progress from:

```text
Prompt
  ↓
System
  ↓
Evaluation
  ↓
Measurement
  ↓
Regression detection
```

This is a refinement of the quality bar for Phase 4, not a reason to skip the current architecture foundations.

### 4. Runnable portfolio artifact

Valid portfolio requirement.

Eventually at least one public project should be runnable by a reviewer with minimal setup and should expose useful evidence such as a metric/evaluation table.

Desired direction:

```text
Clone
  ↓
Run
  ↓
Execute representative cases
  ↓
Inspect results
  ↓
Inspect metrics / evaluation
```

### 5. Production AI engineering

Valid requirement for later phases.

The eventual production-AI work should include concerns such as cost, latency, traces, prompt/version management, refusal and failure behavior, evaluation regression, CI/CD quality gates, and observability.

### 6. Customer/FDE capability

Valid if the target role includes FDE or customer-facing Applied AI work.

Eventually the apprenticeship should teach the ability to:

```text
Customer problem
  ↓
Discovery
  ↓
Determine whether AI is appropriate
  ↓
Identify smallest useful wedge
  ↓
Build
  ↓
Measure value
```

An important professional judgment is recognizing when **AI should not be used**.

### 7. Agents should not be the starting point

Strongly accepted.

Agents should come after software engineering, architecture, distributed-systems reasoning, AI systems, tools, and evaluation. Agent systems inherit the same concerns around state, failure, reliability, observability, and measurement.

### 8. Implementation volume must catch up with architecture reasoning

Valid warning.

Architecture understanding must eventually be backed by executable evidence:

```text
Reasoning
  ↓
Design
  ↓
Implementation
  ↓
Failure testing
  ↓
Measurement
```

The goal is not to replace architecture with coding, but to ensure architectural claims can be demonstrated in working software.

### 9. GST/billing examples are teaching laboratories, not the final portfolio

Partially accepted.

GST/compliance examples are useful for deriving ownership, boundaries, events, consistency, idempotency, and atomicity. They should not be mistaken for the final portfolio direction.

Project Builder should eventually provide the stronger technical evidence, while simple examples remain preferred when domain terminology distracts from the architecture principle.

### 10. Do not spend the main path restarting basic programming

Strongly accepted.

Phase 1 established a first-principles foundation. Given the Builder's existing professional Python/framework experience, variables/data types/etc. should only be revisited briefly when a real gap appears.

## Director decision

**No immediate change to the current learning sequence.**

The current resume point remains:

```text
Reliable Event Delivery
```

The feedback creates a quality bar for later phases, especially Phase 4/5 and portfolio execution.

The future standard is:

> **Understand the system, build the system, measure the system, and make the evidence inspectable.**

## Questions to revisit before Phase 4

Before entering Applied AI work, explicitly audit whether the curriculum provides:

1. A real LLM-backed application.
2. Retrieval/grounding where appropriate.
3. Tool use where appropriate.
4. An evaluation dataset or representative test suite.
5. Quantitative quality measurements.
6. Latency and cost measurements.
7. Failure/refusal handling.
8. Observability/tracing.
9. Versioning and regression testing.
10. CI quality gates.
11. A runnable public artifact.
12. A customer-discovery/FDE exercise if that role remains a target.

This checklist is a future gate to discuss and validate, not an instruction to jump ahead of the current curriculum.
