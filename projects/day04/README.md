# Day 04 — Domain Communication & Distributed Systems Foundations

## Purpose

This project checkpoint captures the architecture reasoning developed during the session. It is intentionally a reasoning exercise rather than a framework implementation.

## Scenario

A business operation completes successfully and publishes a business event.

Example:

```text
Order / Filing completed
        ↓
   BUSINESS EVENT
        ↓
 ┌──────┼──────────┐
 ↓      ↓          ↓
Billing Analytics Notification
```

## Exercises

### 1. Synchronous vs Asynchronous

For each consumer, decide whether the interaction needs to be synchronous or asynchronous.

Ask:

> Does the initiating business operation need the consumer's result before it can complete?

### 2. Failure Handling

Assume a downstream consumer is temporarily unavailable.

Document:

- what remains successful
- what becomes pending
- which domain owns recovery
- whether the user needs to see the internal failure

### 3. Duplicate Delivery

Assume the same event is delivered twice.

Explain how the consumer prevents the business operation from being incorrectly applied twice.

### 4. Partial Execution

Assume the consumer must both:

1. update business state
2. record the event as processed

Explain why these operations may need to be atomic when they share a database.

## Expected Concepts

- synchronous communication
- asynchronous communication
- business events
- failure isolation
- eventual consistency
- duplicate delivery
- idempotency
- atomicity
- transactions
- ownership of recovery

## Current Learning Principle

> Choose communication patterns from business dependency and timing requirements, not from technology preference.

## Next

Derive why reliable asynchronous delivery needs mechanisms such as message brokers, acknowledgements, retries, at-least-once delivery, transactional outbox, and dead-letter handling.
