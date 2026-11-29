# Sending and delivery

HTTP sends, SMTP submissions, broadcasts, and workflow email steps use the shared acceptance and delivery machinery. Acceptance validates and persists a message. Delivery is asynchronous and tracks outcomes separately for each recipient.

## Acceptance

The HTTP API authenticates a project-scoped key, applies access rules and request limits, and handles an optional idempotency key. SMTP submission authenticates an API key inside TLS and parses the uploaded message into the shared request model.

The send service checks the project and organization, prepares template content where applicable, validates addresses and headers, and applies domain and key restrictions. It checks suppressions and configured content controls, resolves the stream and pool, builds MIME, signs the message, and stores the resulting bytes.

The database transaction records the message and recipients, delivery jobs grouped by recipient domain, usage, and customer-visible outbox events. Batch acceptance validates and prepares every request before committing the batch together. After commit, a wakeup can notify workers; polling remains available if that notification is lost.

```mermaid
sequenceDiagram
  participant C as Customer application
  participant A as API and send service
  participant S as Object storage
  participant D as Postgres
  participant M as Delivery worker
  C->>A: Send with optional idempotency key
  A->>A: Authenticate, validate and prepare MIME
  A->>S: Store signed message
  S-->>A: Storage acknowledged
  A->>D: Commit message, recipients, jobs and events
  D-->>A: Commit acknowledged
  A-->>C: Accepted email ID
  M->>D: Lease due delivery job
  M->>S: Read stored message
  M->>M: Resolve MX and deliver over SMTP
  M->>D: Fenced outcome and outbox commit
```

MIME construction centralizes header policy, text and HTML bodies, attachments, and Bcc handling. Customer-domain and platform signatures support authentication. Retries reuse the signed stored content, so signing-key retirement must allow messages already queued to remain verifiable.

## Queue execution

A delivery job belongs to a message and recipient domain. The Postgres claim query selects due work with `FOR UPDATE SKIP LOCKED`. Fair selection across projects prevents one backlog from occupying every batch.

Each claim advances a fencing token and records an expiry. A heartbeat extends the lease while SMTP is in flight. Losing the lease stops the attempt and prevents the old worker from recording a result under its stale token.

Before delivery, workers recheck message cancellation, project and organization status, recipient suppressions, and applicable broadcast state and consent. Held or paused work waits according to policy. Scheduled work becomes eligible at its due time, and rescheduling or cancellation is constrained once delivery has begun.

## Routing, TLS, and source IPs

The resolver orders MX hosts by preference and resolves their addresses. It handles null MX, implicit MX, CNAME chains, temporary DNS failure, and bounded failover. Recipient sites group domains that share a mailbox provider, which gives throttling a more useful boundary than the domain alone.

The MTA selects an eligible source IP owned by its node and bound to the job's pool. Eligibility includes state, warmup capacity, and the site's circuit breaker. New IPs follow a configured per-site ramp; an exhausted pool defers work rather than borrowing transactional capacity for a broadcast.

Transport policy follows the destination's authenticated capabilities. DANE validates usable TLSA records reached through trusted DNSSEC validation. MTA-STS enforce mode requires the permitted MX and authenticated TLS. Opportunistic policy can use a bounded plaintext fallback when stricter policy does not apply.

Connections can be reused within source-IP, MX-host, and TLS-policy boundaries. Adaptive throttling increases capacity after success and reduces it after destination throttle or reputation signals. Circuit breakers temporarily remove failing IP/site combinations from selection.

## Recipient outcomes

| Outcome | Meaning | Next action |
|---|---|---|
| Accepted by remote MX | Successful final SMTP response for that recipient's transaction | Mark delivered and emit an event |
| Temporary deferral | A temporary DNS, network, TLS, capacity, greylist, or SMTP condition | Requeue according to class and retry policy |
| Bounce | Recipient or message rejected with a classified final response | Record the class and apply suppression policy where appropriate |
| Suppressed | The address is blocked by the project's suppression state | Skip transmission and expose the outcome |
| Expired | The message exceeded its delivery lifetime | End pending recipients and emit failure |
| Held or paused | Review, tenant, broadcast, or operating gate prevents delivery | Wait for the gate to clear or expire |

A transaction can accept some recipients and refuse others. The transcript and per-recipient result preserve those distinctions. A delayed event is emitted on the first deferral rather than on every retry.

## Delivery evidence

Attempt rows include the destination host, local and remote addresses, TLS details, classification, response codes, and duration. A compressed transcript object records the SMTP commands and replies across the attempt's connections. Customer-facing views join these records with the recipient timeline.

The transcript omits DATA payload and AUTH arguments. A transcript-storage failure is recorded operationally and does not discard a known SMTP result. Test addresses produce explicitly simulated transcripts through the result path.

## Delivery guarantees

The acceptance response follows object persistence and the database commit. Queue leases, fencing, reclaim, and reconciliation recover work after process failures. The engine uses at-least-once delivery attempts.

A remote `250` after DATA and the local outcome commit occur in different systems. If a worker dies between them, a retry can send the message again. A timeout after the payload also leaves uncertainty about remote acceptance.

`delivered` describes remote mail-server acceptance. It cannot prove inbox placement or that a person read the message. Asynchronous feedback can later classify a bounce or complaint after initial acceptance.

Implementation evidence: [send acceptance](../reference/source-map.md#s03-send-acceptance), [delivery engine](../reference/source-map.md#s04-delivery-engine), and [queue and events](../reference/source-map.md#s05-queue-and-events).
