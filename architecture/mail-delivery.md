# Sending and delivery

HTTP sends, SMTP submissions, broadcasts, and workflow email steps use the shared acceptance and delivery machinery. Acceptance validates and persists a message. Delivery is asynchronous and tracks outcomes separately for each recipient. The last hop goes out through the platform's own MTA or, when the routing policy says so, through an Amazon SES relay.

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

## Transport choice: own MTA or SES relay

Amazon SES is a secondary outbound transport behind the engine. It is there for the weeks while new sending IPs warm up, and as a fallback. Everything before and after the last hop stays the same: the API, SMTP submission, accept-time signing, the Postgres queue, retry policy, suppressions, events, webhooks, tracking, billing, DKIM keys, receiving, and authoritative DNS.

The transport is not decided at acceptance. A delivery worker resolves a route for each job when it claims it: native, relay, or hold. A policy change therefore applies to the next claim, and moving traffic back to the own MTA needs no requeue or migration.

```mermaid
flowchart TB
  claim["Worker claims a job"] --> barrier{"Open relay intent for a recipient?"}
  barrier -->|Yes| unknown["Recipient settles as acceptance unknown, nothing sent"]
  barrier -->|No| route["Resolve route from policy, region and payload"]
  route -->|Native| smtp["Own MTA: MX lookup, source IP, SMTP"]
  route -->|Relay| intent["Commit dispatch intent"]
  intent --> ses["SES SendEmail, one recipient per call"]
  route -->|Hold| hold["Release job without an attempt"]
  smtp --> record["Record attempt with transport and transcript"]
  ses --> record
```

### Who controls the switch

| Control | Who sets it | Effect |
|---|---|---|
| Relay master switch | Staff, in the console's delivery routing page | Off by default. Off means no job goes to SES, whatever its route |
| Route rows | Staff, at global, stream, pool or organization scope | Mode `native`, `ses`, `hybrid` (a stable percentage stays native) or `hold`, plus overflow to SES when a pool hits its warmup cap or has no IP. The most specific row wins, field by field |
| Stream permission | Staff, per stream | By default only transactional mail may use SES; broadcasts stay native |
| Relayed forwards | Staff | Off by default: inbound forwards stay on the own MTA |
| Region open to customers | Staff, per relay-only region | A relay-only region can be chosen only while it is open and the relay is on |
| Sending region of a domain | The customer, when adding the domain or later from its page or `PATCH /domains/{id}` | Singapore (the default) sends from the own MTA and follows the staff routes. US East and EU Ireland send only through SES in that region, and stay closed until the relay opens there |

Every change is versioned and audited, and reaches every process within seconds through a cache refresh and a Valkey nudge. Full native and full relay are both reachable from settings alone, in either direction. A deployment without AWS configuration has no relay and runs fully native.

In practice a customer chooses the relay only through the region of a domain. Moving a Singapore domain on or off SES is a staff decision through the route rows; there is no per-customer relay toggle in the dashboard.

### When SES is not used

The relay is unavailable for a job when the switch is off, the region's account breaker is open, the organization's SES tenant is paused, the sending domain's SES identity is not verified, or the stream does not allow SES. A job that wanted the relay then goes native within the warmup caps, and is held when the caps are reached. Cold IPs are never pushed past their caps.

SES also cannot carry some messages: non-ASCII addresses, more MIME parts or bytes than its limits, or attachments with refused extensions. Those go native. A message SES rejects goes native too, which lets the engine fail a truly invalid message itself. A domain pinned to a relay-only region never falls back to Singapore: its mail waits for the relay, and a message SES can never carry fails at once.

### What changes on the relay path

| Aspect | Own MTA | SES relay |
|---|---|---|
| Attempt `transport` in the API | `exx` | `relay` |
| Attempt record | SMTP transcript: hosts, TLS, every command and reply | Relay transcript: handoff time, relay message ID, and each delivery, bounce, complaint or delay SES reports, with the remote server's reply for a bounce |
| Sending IPs | Own pools, warmup, per-site throttling and breakers | SES infrastructure; relay attempts skip warmup counters and throttle learning |
| Envelope sender and SPF | VERP return path under the customer domain, SPF aligned | SES's own MAIL FROM; DMARC passes on the aligned customer DKIM signature alone |
| DKIM | Customer key plus platform signature | The customer's existing key, uploaded to SES as its own signing key; the platform signature is not on relayed mail |
| Feedback source | DSN and ARF reports at the platform's inbound MX | SES events through SNS to an SQS queue, read by the scheduler leader |
| `Message-ID` | The value the platform wrote | SES may replace it; match on the email `id` instead |

SES's own suppression list, tracking and feedback forwarding are turned off. Suppression stays per project in exx.sh, and one customer's bounce never blocks another customer's mail. Each organization has its own SES tenant, so SES can pause one organization without stopping the others.

### Relay recipient states

A recipient that SES accepted becomes `handed_off`; one whose call ended with an unknown outcome becomes `acceptance_unknown`. Customers see both as `sent`. Only SES events move them on: `delivered` comes only from an SES delivery event, and bounces and complaints apply through the same transitions, suppressions, events and webhooks as native feedback. The first SES delay event sends `email.delivery_delayed`.

SES `SendEmail` has no idempotency token, so the engine commits a dispatch intent before each call and never sends while one is open. Only a call that never connected may be repeated. Anything after the request left (a timeout, a lost answer, a server error) may hide an acceptance and is never retried or rerouted. Each recipient gets at most one submission SES may have accepted, and no further send on any transport after that. A native claim on the job keeps the opposite case closed: no relay intent opens while a native SMTP session may still be running.

## Recipient outcomes

| Outcome | Meaning | Next action |
|---|---|---|
| Accepted by remote MX | Successful final SMTP response for that recipient's transaction | Mark delivered and emit an event |
| Temporary deferral | A temporary DNS, network, TLS, capacity, greylist, or SMTP condition | Requeue according to class and retry policy |
| Bounce | Recipient or message rejected with a classified final response | Record the class and apply suppression policy where appropriate |
| Suppressed | The address is blocked by the project's suppression state | Skip transmission and expose the outcome |
| Expired | The message exceeded its delivery lifetime | End pending recipients and emit failure |
| Held or paused | Review, tenant, broadcast, or operating gate prevents delivery | Wait for the gate to clear or expire |
| Handed off (relay) | SES accepted the message for that recipient; shown to customers as `sent` | Wait for the SES delivery, bounce or complaint event |

A transaction can accept some recipients and refuse others. The transcript and per-recipient result preserve those distinctions. A delayed event is emitted on the first deferral rather than on every retry.

## Delivery evidence

Attempt rows include the transport, the destination host, local and remote addresses, TLS details, classification, response codes, and duration. A compressed transcript object records the SMTP commands and replies across the attempt's connections. Customer-facing views join these records with the recipient timeline.

The transcript omits DATA payload and AUTH arguments. A transcript-storage failure is recorded operationally and does not discard a known SMTP result. Test addresses produce explicitly simulated transcripts through the result path. A relay attempt stores a relay transcript instead, never the message data or AWS credentials.

## Delivery guarantees

The acceptance response follows object persistence and the database commit. Queue leases, fencing, reclaim, and reconciliation recover work after process failures. The engine uses at-least-once delivery attempts.

A remote `250` after DATA and the local outcome commit occur in different systems. If a worker dies between them, a retry can send the message again. A timeout after the payload also leaves uncertainty about remote acceptance. On the relay path the dispatch intent closes this window: an uncertain handoff becomes `acceptance_unknown` instead of a second send, at the cost of a recipient that may never reach a final status if SES reports nothing for it.

`delivered` describes remote mail-server acceptance. It cannot prove inbox placement or that a person read the message. Asynchronous feedback can later classify a bounce or complaint after initial acceptance.

Implementation evidence: [send acceptance](../reference/source-map.md#s03-send-acceptance), [delivery engine](../reference/source-map.md#s04-delivery-engine), [queue and events](../reference/source-map.md#s05-queue-and-events), and [delivery routing and the SES relay](../reference/source-map.md#s20-delivery-routing-and-ses-relay).
