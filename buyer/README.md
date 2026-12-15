# Buyer handover and technical review

exx.sh brings together the application layer and the mail infrastructure required for a developer email service. The software asset includes the Rust engine, customer and staff applications, API contracts, SDK implementations, documentation, deployment material, and engineering verification tools.

The sections below separate what the software does from the accounts, identities and data around it. The [sale terms](#sale-terms) say what a sale includes.

**Stage.** The software is complete and tested, and it is deployed and running on a single production server (OVHcloud, Singapore) at exx.sh, app.exx.sh and docs.exx.sh. It has no paying customers and no revenue yet.

## Software asset map

| Asset | Contents | Technical value to review |
|---|---|---|
| Rust backend | Protocols, signing, DNS, send acceptance, delivery, receiving, feedback, audience, broadcasts, workflows, auth, billing, APIs and CLI | Direct control of message acceptance, routing, outcomes, and policy |
| SES relay | A switchable secondary transport through Amazon SES, routed per job, with per-region identities, tenants, breakers and feedback | A way to send production mail while new IPs warm up, without customer DNS changes |
| Customer dashboard | Delivery and receiving views, setup, audience, campaigns, workflows, account and organization controls | A customer-facing interface over the service APIs |
| Operator console | Review, bans, IPs and pools, warmup, queues, delivery routing, keys, health and audit | Tools for administering delivery and platform policy |
| Public website | Product pages, entry points and content system | The product's public web application |
| Documentation site | API reference, SDK and operational guides, examples | Integration and support material tied to the contracts |
| SDK implementations | TypeScript, Python, Go and Rust facades, generated clients, verification and SMTP helpers | Multiple integration paths and reproducible client generation |
| Policy specifications | Limits, classification, retries, warmup, retention, pricing, auth and workflow schemas | Inspectable product rules shared by code and documentation |
| Deployment and maintenance | Containers, local stack, role manifests, configuration checks, migrations and operational scripts | A reproducible software operating model |
| Tests and tooling | Protocol fixtures, simulator, contract suites, browser tests, fuzzing, fault injection, repository checks | Evidence paths for verifying behavior and maintaining changes |

The source declares a PolyForm Noncommercial license for the main platform and MIT licensing for the SDKs. A sale transfers the rights themselves, not only a copy of the source. Third-party dependencies keep their own licenses.

## Sale terms

- **Included:** the full source code and its history, with all intellectual property rights; the exx.sh domain; and 14 days of handover support.
- **Not included:** third-party accounts. The AWS account behind the SES relay, the Polar billing account, the hosting accounts and other service accounts (OAuth apps, Turnstile, Cloudflare, error reporting, Spamhaus) stay with the seller. The buyer connects its own through configuration; the [operating requirements](../operations/README.md) list every integration and what it needs.
- **Payment:** through Escrow.com.
- **Price:** stated in the marketplace listing, not in this repository.

Contact for questions and offers: sana@souravsspace.dev

## Transfer inventory

| Item | What moves | What the buyer sets up |
|---|---|---|
| Source repositories and history | Repository ownership, branches, tags and releases for the platform and SDKs | Access for its own team |
| Brand and domain | The exx.sh domain registration and its DNS authority | DNS records that point at its own deployment |
| Sending IPs | Nothing: IPs belong to the hosting provider account | Its own static IPv4 addresses, PTR records, pool assignment and warmup |
| SES relay | Nothing: the AWS account does not transfer | A dedicated AWS account, SES production access, IAM users and the regions list, if it wants the relay |
| Billing | Nothing: the Polar account does not transfer | Its own Polar organization, products, meters and webhook, if it bills through Polar |
| Hosting, storage and backups | Nothing | Compute, Postgres, object storage, backups and restore testing |
| OAuth, anti-abuse and hostname services | Nothing | Its own registered apps, keys and callbacks |
| Runtime secrets | Nothing: the seller's secrets are not handed over | New secrets generated for its own deployment, using the documented inventory |
| SDK publication | Repository mirrors and release configuration | Its own registry identities and release credentials (the TypeScript SDK is published on npm as `@exx.sh/sdk`) |
| Observability | Dashboards, alert rules and runbooks in the source | Its own metrics, logs and error-reporting destinations |

This briefing describes software behavior and evidence paths; it supplies no revenue, traffic, valuation, or uptime figures.

## Technical demonstration

The following scenarios form a review agenda. Each should retain the source revision, environment, inputs, observed results, and relevant logs. The sequence uses a separate controlled environment and synthetic data.

| Scenario | Action | Evidence to inspect |
|---|---|---|
| Project and access | Create an organization/project and keys with different permissions | Membership, scope, forbidden operations, revocation and audit |
| Domain setup | Add a domain and verify its mail records | Public DNS checks, domain verdict, signing key and generated records |
| HTTP sending | Send one email and a batch | Durable IDs, recipients, usage, jobs and completed simulator delivery |
| Idempotent retry | Repeat the same keyed send and then change its body | Same accepted result for replay; refusal for conflicting content |
| SMTP submission | Submit over each supported TLS mode | Authentication, shared validation and queued message identity |
| Delivery failure | Use temporary and hard-failure test recipients | Classification, retry, per-recipient timeline, transcript and suppression |
| Later feedback | Accept a message, then issue a bounce or complaint | Attribution, deduplication, updated outcome, contact state and event |
| Webhooks | Deliver a signed event, fail it, inspect and replay | Signature verification, stable delivery ID and attempt history |
| Receiving | Deliver to a project and enabled customer domain | Durable raw content, parsed parts, authentication results and received event |
| Quarantine | Exercise supported scanner outcomes | Rejection or hold, blocked side effects and staff release |
| Forwarding | Confirm a destination, forward a message, then revoke it | Consent boundary, loop policy, outgoing quota and subsequent refusal |
| Audience | Import contacts and define segments and topics | Unsubscribe preservation, dynamic selection, consent and erasure behavior |
| Broadcast | Snapshot, pause, resume and finish a small campaign | Skip reasons, marketing pool, chunks, quota checks and recipient results |
| Delivery routing | Switch the relay and set native, relay and hybrid routes in the staff console, then send | Route per job, attempt `transport`, relay transcript, and the fallback to the own MTA. The local relay demo uses LocalStack, whose community edition refuses SES v2 sends, so it shows the unknown-outcome safety rather than a real handoff; a real handoff needs an SES sandbox account |
| Workflow | Publish an event-triggered flow with a wait and branch | Version pinning, persisted timer, ledger and accepted email |
| Workflow restart | Restart an executor while a run waits | Resumption from durable state and bounded external retries |
| Tenant isolation | Read and mutate foreign identifiers under another project | Refused or absent resources across API areas |
| Recovery | Interrupt a worker and make a dependency unavailable | Lease reclaim, fenced records, degradation and operational evidence |
| Privacy | Request contact erasure and inspect expiry jobs | Immediate hiding, queued cleanup and retained non-personal aggregates |

## Operating ownership

A buyer operating the service owns sending reputation, policy review, abuse response, infrastructure capacity, backup restoration, and incident handling. The software automates delivery retries and recovery work, while consequential reputation actions remain visible and controllable.

The [operating requirements](../operations/README.md) explain compute, storage, DNS, network paths, and integrations without prescribing a hosting vendor. [Quality and verification](../operations/quality.md) identifies the test and drill artifacts behind the demonstration agenda.

Implementation evidence: [source and license inventory](../reference/source-map.md#s19-software-assets-and-licensing), [product surfaces](../reference/source-map.md#s02-product-surfaces), and [engineering verification](../reference/source-map.md#s18-engineering-verification).
