# AI Architect Bootcamp — Revised Curriculum

**Career strategy:** Production AI Engineering → Applied AI delivery → AI Architecture  
**Near-term target:** Applied AI Engineer / AI Engineer / GenAI Engineer  
**Long-term destination:** AI Architect / AI Platform Architect  
**Differentiator:** Customer discovery and Forward Deployed Engineering (FDE) capability

## Mission

Develop an engineer who can understand business problems, build and operate production AI systems, measure their quality, integrate them into real workflows, and eventually design enterprise AI platforms.

The bootcamp develops durable engineering judgment rather than dependence on any one model, framework, or vendor.

## Why this sequence

The Builder has 8–12 years of professional experience, with an established QA background, and prefers a mix of hands-on building, architecture and customer problem-solving. The plan uses that experience as leverage—especially testing, automation, failure analysis and quality—while deliberately closing gaps in software implementation and production AI engineering.

Professional tenure does not automatically equal production AI engineering seniority. Target role level must be supported by demonstrated engineering ownership and portfolio evidence.

## Career progression

```text
Senior QA / Automation experience
          ↓
AI quality, evaluation and automation strengths
          ↓
Applied AI Engineer / AI Engineer
          ↓
Production AI / AI Platform ownership
          ↓
AI Architect / AI Platform Architect
```

FDE is a capability track across this progression, not the only target job title. It adds customer discovery, solution shaping, integration, deployment and value measurement.

## Learning principles

1. Build continuously; do not postpone implementation until the end of a phase.
2. Diagnose existing competence before teaching. Do not repeat basic programming without evidence of a gap.
3. Learn concepts through a real engineering problem, then implement and test them.
4. Introduce frameworks only when the underlying problem is understood.
5. Measure working systems: correctness, quality, latency, cost, reliability and user value.
6. Treat security, privacy, permissions and failure recovery as design requirements.
7. Keep the Local AI Engineering experiments (Ollama, tokenization, context windows, KV cache and local inference) as a separate track. Transfer relevant insights without merging the curricula.

## Phase 0 — Engineering capability audit

**Purpose:** Establish the shortest path from current skills to production software engineering.

Run practical diagnostics rather than a long refresher course:
- Python fluency, typing, modules, packaging and async programming
- Git and collaborative development
- pytest, test design, mocking and debugging
- HTTP, REST APIs and service integration
- SQL and relational data modeling
- Linux and command-line fluency
- Basic security: authentication, authorization, secrets and input validation

**Exit evidence:** A small tested API or service that can be run locally, persists data, handles errors and has a clear README. Teach only the gaps exposed by the exercise.

## Phase 1 — Software engineering and architecture

**Purpose:** Turn programming knowledge into maintainable, testable software.

Core topics:
- Python for production services
- Functions, modules, packages, typing and dependency management
- OOP and composition; responsibilities, cohesion and coupling
- Error handling, logging and configuration
- API design, validation and versioning
- SQL, transactions, migrations and data modeling
- Unit, integration and contract testing
- Async programming and background work
- Domain boundaries, ownership and contracts
- Synchronous and asynchronous communication
- Events, eventual consistency, idempotency and atomicity
- Reliable event delivery: brokers, acknowledgements, retries, outbox, dead-letter handling
- Security fundamentals and threat-aware design

**Current resume point:** Reliable Event Delivery. Complete this sequence with practical implementation, not an extended theoretical detour.

**Exit evidence:** A modular backend with tests, persistence, API contracts, background processing and documented failure behavior.

## Phase 2 — Production systems engineering

**Purpose:** Learn to deploy, operate and evolve software.

Core topics:
- Linux processes, files, permissions and networking tools
- HTTP, DNS, TLS, TCP basics and API communication
- Docker and container workflows
- CI/CD, automated checks and release practices
- Cloud fundamentals and one major cloud platform
- Relational database operations, caching and queues
- Observability: structured logs, metrics, traces and alerts
- Reliability: timeouts, retries, backoff, circuit breakers and graceful degradation
- Scalability, capacity and performance
- Identity, access control, secrets, encryption and secure service integration
- System design and architecture trade-offs

Kubernetes is introduced when deployment and orchestration needs justify it—not as a checkbox before the learner can deploy a service.

**Exit evidence:** A deployed service with CI, observability, security controls, documented operational behavior and a basic incident/recovery exercise.

## Phase 3 — Applied AI engineering

**Purpose:** Build useful AI applications, not isolated prompt demonstrations.

### A. Model and LLM foundations
- Transformer and inference concepts at an engineering level
- Tokens, tokenization, context windows and KV cache
- Model capabilities, limitations and selection
- Hosted model APIs and basic model-serving concepts
- Structured outputs, schema validation and streaming
- Context engineering, prompt design and versioning

### B. Retrieval and knowledge systems
- Embeddings and semantic search
- Chunking and indexing strategies
- Vector search and metadata filtering
- Hybrid retrieval and reranking
- RAG architecture and grounding
- Citation/provenance and access-aware retrieval
- Retrieval and answer-quality evaluation

### C. Tool use and workflow engineering
- Function/tool calling and schema design
- Tool validation, authorization and least privilege
- MCP clients and servers
- Deterministic workflows versus agentic workflows
- Stateful workflows, persistence and durable execution
- Human approval and escalation
- Memory: what to retain, scope, retrieve and delete
- Agent orchestration and multi-agent patterns only when justified

### D. Evaluation, safety and production behavior
- Representative evaluation datasets
- Task success, correctness, groundedness and refusal evaluation
- Regression and adversarial testing
- Prompt injection, data leakage and unsafe tool use
- Guardrails and policy enforcement
- Tracing and debugging across model/tool steps
- Latency, token usage and cost measurement
- Rate limits, retries, caching, fallbacks and model routing
- CI quality gates and release evaluation

Frameworks such as LangChain and LangGraph are implementation tools. Learn their abstractions and trade-offs; do not equate framework familiarity with engineering competence.

**Exit evidence:** A runnable AI application with retrieval or tools where appropriate, an evaluation suite, measured quality, traces, security controls, cost/latency reporting and regression checks.

## Phase 4 — Production AI systems and platform architecture

**Purpose:** Move from one AI application to systems and platforms that support multiple products and teams.

Core topics:
- AI application and platform architecture
- Model gateways, routing and provider abstraction
- Multi-tenant isolation and authorization
- Shared retrieval and tool platforms
- Durable workflow execution and distributed coordination
- Agent lifecycle, state, retries and recovery
- Evaluation platforms and continuous quality monitoring
- Observability across models, tools and business workflows
- Cost allocation, budgets and capacity management
- Data governance, privacy, auditability and compliance
- Model/prompt/configuration lifecycle management
- Resilience, disaster recovery and vendor portability
- Architecture decision records and technical trade-offs

**Exit evidence:** An architecture proposal backed by a working reference implementation, operational measurements, threat model, cost model and failure/recovery demonstrations.

## FDE capability track — integrated throughout

FDE is not a separate technology syllabus. Practice these capabilities alongside projects:
- Discover the customer's actual workflow and pain point
- Decide whether AI is appropriate
- Identify the smallest useful solution
- Integrate with existing APIs, identity, data and operational systems
- Prototype quickly without ignoring production constraints
- Work with stakeholders and communicate trade-offs
- Measure adoption, time saved, quality and business value
- Support rollout, feedback and iteration

## Portfolio sequence

Build at least two substantial, independently runnable artifacts:

1. **Applied AI application:** A real workflow using an LLM, retrieval and/or tools, with evaluation data, automated tests, tracing, security boundaries, cost and latency evidence.
2. **Production workflow / agent system:** Stateful execution, tool permissions, human approval, retries, idempotency, failure recovery, observability and evaluation.

Each project should include:
- problem and user
- architecture diagram and decision records
- setup and deployment instructions
- tests and representative evaluation cases
- measured quality, latency and cost
- threat model and failure analysis
- demo and limitations

## Progression and assessment

For each major topic:
1. Identify the real problem.
2. Explain the concept and its trade-offs.
3. Ask the Builder to reason through a scenario.
4. Implement a small working slice.
5. Test normal, edge and failure cases.
6. Measure where measurement is meaningful.
7. Record the decision and evidence.
8. Move forward when the Builder can explain, implement and debug it.

Target session balance:
- 30% concepts and architecture reasoning
- 50% implementation
- 20% testing, evaluation and review

Short sessions remain valid. Prefer consistent forward progress and focused assessments over lengthy theoretical revision.

## Definition of readiness

The Builder is ready for Applied AI engineering roles when they can independently design, implement, test, deploy, evaluate and debug an AI-enabled application, explain its limitations and security boundaries, and demonstrate quality and operational evidence.

The longer-term AI Architect destination requires repeated ownership of system-level decisions, platform trade-offs, reliability, governance, cross-team integration and business outcomes—not merely completion of courses or knowledge of frameworks.
