# exx.sh

## Email infrastructure with a complete delivery record

exx.sh is an email platform for software products. It combines a Resend-compatible HTTP API, SMTP submission, its own Rust mail engine, inbound email, contact management, broadcasts, and durable automations. A customer dashboard and a separate staff console run on the same services.

The engine delivers straight to recipient mail servers from its own sending IPs and stores the SMTP conversation of every attempt: the destination, the transport policy, each reply, and the outcome for each recipient. An optional relay through Amazon SES can carry the last hop instead, for example while new IPs warm up. Staff switch it on or off and route traffic to it without a deploy. Either way, developers can trace a delayed or rejected message through the dashboard, API, SDKs, or command line.

**Stage.** The software is complete and tested, and it is deployed and running on a single production server (OVHcloud, Singapore) at exx.sh, app.exx.sh and docs.exx.sh. It has no paying customers and no revenue yet.

[Explore the product](product/README.md) · [Review the architecture](architecture/README.md) · [Buyer handover](buyer/README.md)

## See it running

[![Watch the 2 minute demo](assets/screenshots/dashboard-overview.jpg)](https://youtu.be/Zpc6BlWpD0w)

[Watch the 2 minute demo](https://youtu.be/Zpc6BlWpD0w) on YouTube.

The captures below come from a local stack seeded with a fictional demo account.

| | |
|---|---|
| ![Customer dashboard overview](assets/screenshots/dashboard-overview.jpg)<br>Overview: monthly volume, daily sends and delivery rates for a project. | ![Email detail with the SMTP transcript](assets/screenshots/email-smtp-transcript.jpg)<br>One email: each attempt, its TLS details and the full SMTP conversation. |
| ![Deliverability by mailbox provider](assets/screenshots/deliverability-by-provider.jpg)<br>Deliverability: delivered, deferred and bounced shares per mailbox provider. | ![Broadcast report](assets/screenshots/broadcast-report.jpg)<br>A broadcast report with recipient results, the A/B winner and clicked links. |
| ![Staff console, delivery routing](assets/screenshots/admin-delivery-routing.jpg)<br>Staff console: the relay switch, routing mode and sending regions. | ![Staff console, sending IPs and pools](assets/screenshots/admin-sending-ips.jpg)<br>Staff console: sending pools, their IPs and per-site warmup. |

## Product at a glance

| Area | What the software provides | Detail |
|---|---|---|
| Transactional email | HTTP and authenticated SMTP, batch sends, scheduling, attachments, templates, idempotency | [Sending and delivery](architecture/mail-delivery.md) |
| Delivery paths | Own MTA and IPs by default; an optional Amazon SES relay routed per job by staff policy; a sending region per domain | [Transport choice](architecture/mail-delivery.md#transport-choice-own-mta-or-ses-relay) |
| Delivery visibility | Per-recipient outcomes, attempt timelines, SMTP or relay transcripts, the transport of each attempt, mailbox-provider metrics, signed webhooks | [Events and webhooks](architecture/events-and-webhooks.md) |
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
  mta -->|"own IPs, SMTP"| remote["Recipient mail servers"]
  mta -.->|"optional relay"| ses["Amazon SES"]
  ses -.-> remote
  ses -.->|"feedback via SNS and SQS"| pg
  remote --> inbound["Inbound mail and feedback"]
  inbound --> pg
  pg --> hooks["Webhook workers"]
  hooks --> customer["Customer applications"]
```

Postgres holds durable application state and work. Object storage holds message content and transcripts. Redis or Valkey speeds up rate limits, caches, and wakeups; the queue stays durable when the cache is down. The dotted path is the SES relay: it replaces only the last hop, and its bounces, complaints and deliveries come back as queue messages that the same feedback code applies.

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

## Contact

Questions from buyers and reviewers: sana@souravsspace.dev
