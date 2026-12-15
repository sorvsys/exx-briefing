# System architecture

exx.sh packages its backend as one Rust binary with independently selectable roles. The HTTP layer, SMTP listeners, delivery workers, authoritative DNS, event delivery, and scheduled maintenance share domain libraries and durable stores. Roles can run together or in separate processes.

The backend uses Tokio for asynchronous work and Axum for HTTP routing. Its internal crates separate protocol types, MIME and signing, storage, queues, audience services, execution engines, authentication, billing, and API handlers. A dependency-layer check constrains the directions in which crates can depend on one another.

## Runtime roles

| Role | Responsibilities | Work and scaling boundary |
|---|---|---|
| `api` | Public and dashboard HTTP APIs; send acceptance; tracking and hosted-page listener; background application runners | Replicas share durable state; includes broadcast, workflow, import, export and forwarding work |
| `staff` | The staff API alone, on its own listener | One replica; in the cluster it listens on its pod's loopback behind a private-network proxy |
| `mta` | Claim delivery jobs, resolve each job's route (own MTA, SES relay or hold), select local source IPs, enforce transport policy, deliver and record | Scale workers and sending nodes according to IP ownership and destination capacity |
| `inbound` | Receive customer mail and feedback; authenticated SMTP submission | SMTP listeners share project lookup, quotas and durable acceptance |
| `dns` | Serve authoritative mail records from an in-memory snapshot | Each replica refreshes versioned state; query serving does not require a database lookup |
| `webhooks` | Fan out committed events and deliver signed HTTP notifications | Workers claim pending work from Postgres |
| `scheduler` | Leader-controlled maintenance, lease reclaim, domain checks, signing-key rotation, retention, health and policy jobs; per region, the SES identity and tenant sync, the SES account read and the SES feedback consumer | A fenced database lease admits the active scheduler |

`exx all` combines the roles for a local stack. `exx serve` selects a set of roles. The same binary also exposes migrations, configuration checks, developer tools, and operator commands.

## Storage responsibilities

```mermaid
flowchart TB
  api["API and application runners"] --> pg[("Postgres: resources and durable work")]
  api --> s3[("S3-compatible storage: message bytes")]
  api -.-> cache[("Redis or Valkey: acceleration")]
  pg --> workers["Delivery, webhook and scheduled workers"]
  s3 --> workers
  cache -.-> workers
  workers --> evidence["Outcomes, events and operational evidence"]
  evidence --> pg
  workers --> transcripts[("Object storage: transcripts and raw inbound")]
```

Postgres is the authoritative store for tenant data, queues, leases, outbox events, audience state, campaign snapshots, workflow runs, and metering. Object storage holds larger immutable content. Redis-compatible services supply wakeups, caches, and shared rate limiting with bounded fallback behavior.

PgBouncer handles pooled application connections in transaction mode. Operations that require a direct connection, including migrations and designated lock holders, use a separate database connection path. Queue claims use row locks and short transactions rather than a cache-backed work queue.

## Backend layers

| Layer | Examples | Design role |
|---|---|---|
| Protocol and domain primitives | `exx-core`, `exx-smtp-proto`, `exx-classify`, `exx-feedback`, `exx-template` | Identifiers, parsing, classification and pure transformations |
| Runtime and cryptography | `exx-runtime`, `exx-mime`, `exx-dkim`, `exx-track`, configuration and telemetry | Supervision, message structure, signing, tokens and process configuration |
| Storage and network adapters | `exx-db`, `exx-blob`, `exx-cache`, `exx-dns`, SMTP client/server, `exx-net`, `exx-ses` | Database, object storage, cache, DNS, SMTP, guarded outbound HTTP and the SES relay client |
| Durable domain services | `exx-queue`, `exx-audience` | Leases, recipient outcomes, events, contacts and consent |
| Execution services | `exx-send`, `exx-mta`, `exx-inbound`, `exx-dns-server`, `exx-events`, `exx-broadcast`, `exx-automations`, `exx-ops` | Sending, receiving, delivery, campaigns, workflows and controls |
| Interfaces | `exx-auth`, `exx-billing`, `exx-api`, `exx-cli`, `exx` | Authentication, commercial integration, HTTP, commands and wiring |

This grouping explains responsibilities; the authoritative dependency permissions live in the source repository's layer specification. API, SMTP, broadcast, and workflow paths converge on shared sending services instead of reimplementing delivery logic.

The relay is a plug-in. `exx-core` defines a transport-neutral relay contract (send one prepared message to one recipient, once, and report what a refusal means), `exx-ses` implements it for Amazon SES, and the `exx` binary injects it into the delivery engine only when AWS credentials are configured. Another provider would be another crate behind the same contract; the native SMTP path does not change.

## Frontend applications

The customer dashboard uses React and TanStack Start/Router. The staff console is a separate React SPA that holds a bearer session token per browser tab, with no cookie. The documentation site uses Fumadocs and Next.js static export, while the public website uses Astro with React components.

The applications share a UI package, design tokens, environment schemas, and generated API clients. Dashboard and operator clients have distinct generated entry points. Bundle checks help prevent staff routes from entering the customer bundle.

## Consistency and failure handling

Acceptance stores message bytes before committing the message, recipients, jobs, and outbox rows. A failure before database commit can leave an unreferenced object for cleanup. A successful acceptance response follows the durable commit.

Workers claim jobs with leases and fencing tokens. External SMTP and HTTP requests run outside long database transactions. The resulting transaction verifies the lease before changing outcomes, which prevents an expired worker from overwriting newer work.

Outbound SMTP cannot make a remote server's acceptance atomic with a local database write. The [delivery chapter](mail-delivery.md#delivery-guarantees) explains the resulting duplicate window, and how relay handoffs avoid a second send. Database replication and operational availability depend on the deployed topology; role separation alone does not supply failover.

Implementation evidence: [runtime wiring](../reference/source-map.md#s01-runtime-and-process-wiring), [storage](../reference/source-map.md#s10-data-and-storage), [recovery](../reference/source-map.md#s13-operations-and-recovery), and [delivery routing](../reference/source-map.md#s20-delivery-routing-and-ses-relay).

[Mail delivery](mail-delivery.md) · [Domains](domains-and-dns.md) · [Receiving](receiving-and-feedback.md) · [Events](events-and-webhooks.md) · [Audience](audience-and-broadcasts.md) · [Automations](automations.md) · [Data model](data-and-storage.md)
