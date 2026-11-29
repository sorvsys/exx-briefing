# exx.sh

## Email infrastructure with a complete delivery record

exx.sh is an email platform for software products. It combines a Resend-compatible HTTP API, SMTP submission, its own Rust mail engine, inbound email, contact management, broadcasts, and durable automations. A customer dashboard and a separate operator console expose the same underlying services.

The platform delivers directly to recipient mail servers using its sending IPs. It stores the SMTP conversation for each delivery attempt, including the destination, transport policy, replies, and recipient outcomes. Developers can investigate a delayed or rejected message through the dashboard, API, SDKs, or command line.

[Explore the product](product/README.md) · [Review the architecture](architecture/README.md) · [Buyer handover](buyer/README.md)

## Product at a glance

| Area | What the software provides | Detail |
|---|---|---|
| Transactional email | HTTP and authenticated SMTP, batch sends, scheduling, attachments, templates, idempotency | [Sending and delivery](architecture/mail-delivery.md) |
| Delivery visibility | Per-recipient outcomes, attempt timelines, SMTP transcripts, mailbox-provider metrics, signed webhooks | [Events and webhooks](architecture/events-and-webhooks.md) |
| Domain management | Ownership checks, DKIM, aligned return paths, authoritative mail DNS, key rotation | [Domains and DNS](architecture/domains-and-dns.md) |
| Receiving | Project addresses, customer domains, parsed messages, authentication results, attachment downloads, confirmed forwarding | [Receiving and feedback](architecture/receiving-and-feedback.md) |
| Audience management | Contacts, typed properties, consent evidence, double opt-in, static and dynamic segments, topics | [Audience and broadcasts](architecture/audience-and-broadcasts.md) |
| Broadcasts | Audience snapshots, recipient eligibility, scheduling, A/B tests, pause and resume, tracking, shared reports | [Audience and broadcasts](architecture/audience-and-broadcasts.md) |
| Automations | Event, contact, email, schedule and date triggers; persistent runs; waits, branches, sends and webhook steps | [Automation engine](architecture/automations.md) |
| Developer access | OpenAPI contracts, four SDKs, Resend compatibility, hosted MCP tools | [Developer interfaces](developer/README.md) |
| Platform operation | Organization roles, scoped keys, billing, quotas, audit, abuse controls, health and recovery tools | [Security](security/README.md) · [Operations](operations/README.md) |

## How the system fits together

```mermaid
flowchart TB
  clients["Applications, SDKs and MCP clients"] --> api["HTTP API and shared services"]
  dashboard["Customer dashboard"] --> api
  submission["Authenticated SMTP clients"] --> accept["Shared send acceptance"]
  api --> accept
  accept --> pg[("Postgres: state, queue and outbox")]
  accept --> blobs[("Object storage: signed messages")]
  pg --> mta["Rust delivery workers"]
  blobs --> mta
  mta --> remote["Recipient mail servers"]
  remote --> inbound["Inbound mail and feedback"]
  inbound --> pg
  pg --> hooks["Webhook workers"]
  hooks --> customer["Customer applications"]
```

Postgres holds durable application state and work. Object storage holds message content and transcripts. Redis or Valkey accelerates rate limits, caches, and wakeups. The engine's queue remains durable when the cache is unavailable.

## Reading paths

| Reader | Suggested route |
|---|---|
| Buyer evaluating the product | [Product overview](product/README.md), [capability map](product/capabilities.md), [buyer handover](buyer/README.md) |
| Engineer evaluating implementation | [Architecture](architecture/README.md), [mail delivery](architecture/mail-delivery.md), [data model](architecture/data-and-storage.md), [security](security/README.md) |
| Team planning integrations | [Developer interfaces](developer/README.md), [API catalog](reference/api-catalog.md), [events](architecture/events-and-webhooks.md), [automations](architecture/automations.md) |
| Operator evaluating ownership | [Operating requirements](operations/README.md), [billing and retention](operations/billing-and-retention.md), [quality and verification](operations/quality.md) |

## Documentation map

- [Product](product/README.md): customer workflows, interfaces, and capabilities.
- [Architecture](architecture/README.md): runtime roles and the detailed execution paths.
- [Developer interfaces](developer/README.md): HTTP, SMTP, SDKs, compatibility, and MCP.
- [Security](security/README.md): identity, authorization, tenant boundaries, content handling, and abuse controls.
- [Operations](operations/README.md): dependencies, network requirements, configuration, observability, and recovery.
- [Buyer handover](buyer/README.md): software assets, transfer boundaries, and a technical demonstration guide.
- [Reference](reference/README.md): API catalog, source evidence, and glossary.
- [Diagrams](diagrams/README.md): Mermaid diagrams rendered directly in GitHub Markdown.

The [evidence register](reference/source-map.md) identifies the implementation and tests behind each chapter. The [scope and boundaries](product/capabilities.md#behavioral-boundaries) distinguish protocol guarantees and supported interfaces.
