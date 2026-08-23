# Distributed Systems Foundations

## Domain-to-Domain Communication

Communication style should be chosen from the business dependency and timing requirement, not simply because two domains are separate.

### Synchronous

Use synchronous communication when the caller needs the other domain's result before its own business operation can complete.

```text
Compliance
    ↓ request
Client Management
    ↓ result
Compliance continues
```

### Asynchronous

Use asynchronous communication when downstream work does not need to complete before the initiating business operation can succeed.

```text
Document uploaded
      ↓
Document stored successfully
      ↓
Upload succeeds
      ↓
Notification happens later
```

The key question is:

> Does A need B's result before A can complete its business operation?

The same business event can therefore be consumed differently by different domains depending on their business requirements.

---

## Events

A completed business action can be represented as a business event.

Example:

```text
GST_FILING_COMPLETED
```

Multiple consumers can react independently:

```text
GST_FILING_COMPLETED
        ↓
   ┌────┼─────────┐
   ↓    ↓         ↓
Billing Analytics Notification
```

An event represents a business fact; it should not expose another domain's internal implementation.

---

## Failure Isolation and Eventual Consistency

A downstream failure should not automatically invalidate an already-completed business fact.

```text
GST Filing     = COMPLETED
Billing        = PENDING UPDATE
Analytics      = PENDING UPDATE
Notification   = PENDING
```

Later, consumers catch up. The system temporarily has different states across domains and eventually converges toward the desired state.

This is eventual consistency.

The owner of the downstream responsibility owns its recovery. Billing should recover its own invoice state rather than having GST Filing reach into Billing's database.

---

## Idempotency

Idempotency addresses duplicate execution.

> Processing the same operation multiple times should have the same final business effect as processing it once.

Example:

```text
Set order status = PAID
```

Repeated execution still ends at `PAID`.

Contrast with:

```text
Add ₹100 to wallet
```

Repeating the operation changes the result and is not naturally idempotent.

Distributed systems must often assume that the same logical event can be delivered more than once. A unique event or operation ID can help a consumer detect that an operation has already been processed.

Important distinction:

> Idempotency is not simply checking whether the current state looks unchanged. The system may need to identify the specific operation that was already applied.

---

## Atomicity

Atomicity addresses partial execution.

When two changes form one logical transaction, they should either both succeed or both fail.

Example:

```text
BEGIN TRANSACTION
    update invoice
    record event_id as processed
COMMIT
```

If something fails:

```text
ROLLBACK
```

This prevents a partial state where the invoice was updated but the event was not recorded, or the reverse.

### Idempotency vs Atomicity

| Concept | Core question |
|---|---|
| Idempotency | What if I receive the same operation twice? |
| Atomicity | What if the operation partially succeeds? |

They solve different failure modes and often work together.

---

## Ownership of Recovery

When domains have separate databases, they cannot share one local database transaction across the boundary.

```text
GST Filing
    owns filing state and the fact that filing completed

Billing
    owns invoice state and recovery of its event processing
```

The deeper principle is:

> The business owner owns the state and mechanisms needed to keep its responsibility correct; database ownership follows from that responsibility.

---

## Learning Note

GST and billing examples are being used as architectural examples, not as a requirement for CA-domain expertise. When business terminology distracts from the architecture, use simpler examples such as orders, payments, notifications, accounts, and documents first, then map the principle back to Project Builder.
