# 🏛️ AI Architect Bootcamp — Curriculum

## Mission

Develop the ability to reason from business reality to software architecture, then from software architecture to production AI systems.

The bootcamp emphasizes **why** abstractions, boundaries, systems, and technologies exist—not memorization of tools.

## Learning progression

```text
Reality
  ↓
Problem
  ↓
Need
  ↓
Responsibility
  ↓
Ownership
  ↓
Abstraction
  ↓
Boundary / Contract
  ↓
Implementation
  ↓
Trade-offs
  ↓
Production System
```

## Phase 1 — Learning Reality

Foundations of programming and computational thinking.

Core areas:
- variables and data
- data types
- collections
- objects and classes
- functions
- abstraction
- why programming constructs exist

**Exit condition:** the learner can explain why an abstraction exists rather than only use its syntax.

## Phase 2 — Building Software

Move from programming constructs to maintainable software.

Core areas:
- Python fluency
- functions and modules
- OOP
- packages
- error handling
- files and persistence
- problem solving
- software design
- architecture foundations
- domain thinking
- responsibilities and ownership
- boundaries and contracts
- domain-to-domain communication

Current architecture sequence:

```text
Responsibility
  ↓
Ownership
  ↓
Boundaries
  ↓
Contracts
  ↓
Synchronous / Asynchronous Communication
  ↓
Events
  ↓
Eventual Consistency
  ↓
Idempotency
  ↓
Atomicity
  ↓
Reliable Event Delivery
```

## Phase 3 — Engineering Systems

Understand how software becomes a production system.

Core areas:
- algorithms
- advanced data structures
- databases
- networking
- Linux
- Docker
- Kubernetes
- CI/CD
- cloud fundamentals
- system design
- distributed systems
- reliability and observability

## Phase 4 — AI Engineering

Build reliable AI-enabled systems.

Core areas:
- LLM APIs
- prompt engineering
- embeddings
- vector databases
- RAG
- MCP
- LangChain / LangGraph as tools rather than ends in themselves
- agents
- multi-agent systems
- evaluation
- observability
- production AI systems

### Phase 4 quality bar

Phase 4 is not complete when the learner can demonstrate prompts or name AI frameworks. The learner should progressively be able to move from:

```text
AI technique
  ↓
Working AI system
  ↓
Evaluation cases
  ↓
Measured quality
  ↓
Failure / refusal handling
  ↓
Latency + cost evidence
  ↓
Observability
  ↓
Regression testing / CI quality gates
```

At least one later project should become a runnable portfolio artifact whose behavior and quality can be inspected by another engineer without relying on the learner's private explanation.

Agents should be learned after the underlying AI-system, tooling, evaluation, reliability, and observability concepts are understood.

## Phase 5 — AI Architecture

Develop architecture and technical leadership capability.

Core areas:
- enterprise architecture
- AI platform design
- large-scale agent systems
- technical strategy
- engineering leadership
- product thinking
- open source
- mentoring

### Phase 5 quality bar

Architecture work should be backed by executable evidence where appropriate. The learner should be able to connect:

```text
Business problem
  ↓
Architecture decision
  ↓
Implementation
  ↓
Operational behavior
  ↓
Measurement
  ↓
Trade-offs
```

For customer-facing Applied AI / FDE-oriented work, the learner should also be able to perform basic discovery, determine whether AI is appropriate, identify a small useful wedge, and demonstrate measurable value.

## Portfolio and implementation principle

Architecture writeups are not a substitute for working software.

The apprenticeship should progressively maintain a balance between:

- reasoning and design
- implementation
- failure testing
- measurement
- inspectable evidence

Project Builder remains the primary application laboratory, but the final portfolio should demonstrate transferable engineering capability rather than depend on GST/compliance examples alone.

## External feedback policy

External critiques are treated as **inputs to audit the curriculum**, not as automatic instructions to change its sequence.

When credible feedback identifies a missing capability:

1. Determine whether it is a current-stage gap or a later-stage requirement.
2. Determine whether it belongs in the curriculum, mentor protocol, project work, or portfolio evidence.
3. Record it in the appropriate repository layer.
4. Discuss any sequencing change before making it.

The current roadmap does **not** restart basic programming solely because a later Applied AI capability is missing.

## How to progress

A topic should generally follow:

1. Establish the real problem.
2. Ask why the concept exists.
3. Let the learner reason.
4. Challenge the reasoning with a counterexample.
5. Explain only what is needed to close the gap.
6. Apply the concept in an exercise or project.
7. Check understanding.
8. Record durable knowledge.
9. Move forward.

Do not rush to advanced technologies before the underlying system concepts are understood.
