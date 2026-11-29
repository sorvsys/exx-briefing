# Buyer handover and technical review

exx.sh brings together the application layer and the mail infrastructure required for a developer email service. The software asset includes the Rust engine, customer and staff applications, API contracts, SDK implementations, documentation, deployment material, and engineering verification tools.

The sections below distinguish software responsibilities from the accounts, identities, data, and operating evidence that accompany a transaction. The exact assets and rights included in a sale are defined by its transfer terms.

## Software asset map

| Asset | Contents | Technical value to review |
|---|---|---|
| Rust backend | Protocols, signing, DNS, send acceptance, delivery, receiving, feedback, audience, broadcasts, workflows, auth, billing, APIs and CLI | Direct control of message acceptance, routing, outcomes, and policy |
| Customer dashboard | Delivery and receiving views, setup, audience, campaigns, workflows, account and organization controls | A customer-facing interface over the service APIs |
| Operator console | Review, bans, IPs and pools, queues, keys, health and audit | Tools for administering delivery and platform policy |
| Public website | Product pages, entry points and content system | The product's public web application |
| Documentation site | API reference, SDK and operational guides, examples | Integration and support material tied to the contracts |
| SDK implementations | TypeScript, Python, Go and Rust facades, generated clients, verification and SMTP helpers | Multiple integration paths and reproducible client generation |
| Policy specifications | Limits, classification, retries, warmup, retention, pricing, auth and workflow schemas | Inspectable product rules shared by code and documentation |
| Deployment and maintenance | Containers, local stack, role manifests, configuration checks, migrations and operational scripts | A reproducible software operating model |
| Tests and tooling | Protocol fixtures, simulator, contract suites, browser tests, fuzzing, fault injection, repository checks | Evidence paths for verifying behavior and maintaining changes |

The source declares a PolyForm Noncommercial license for the main platform and MIT licensing for the SDKs. The acquisition's software rights and the treatment of third-party dependencies are separate transfer items. A source copy alone does not establish the scope of an ownership transfer.

## Transfer inventory

| Item | Record to establish | Purpose |
|---|---|---|
| Source repositories and history | Repository ownership, branches, tags, releases and access | Maintain the platform and SDK sources |
| Brand and domain names | Registrations, DNS authority and administrative control | Preserve public identity, API endpoints and mail routing |
| Sending IPs | Provider control, routing, PTR, pool assignment and reputation evidence | Preserve delivery identities and avoid assuming reputation transfers with code |
| Runtime secrets | Role-scoped inventory and rotation process | Reestablish authorized service access after transfer |
| Stored data | Scope, export format, access authorization, retention and deletion obligations | Transfer approved application state without losing its privacy controls |
| Object storage and backups | Buckets, policies, snapshots, archive continuity and restore evidence | Recover mail data and application state |
| Billing | Account ownership, product and meter mapping, subscriptions and webhook configuration | Preserve commercial account behavior where included |
| OAuth, anti-abuse and hostname services | Registered applications, credentials, callbacks and account control | Keep optional integrated features functioning |
| SDK publication | Repository mirrors, registry identities, namespaces, packages and release credentials | Maintain client distribution |
| Observability and support | Dashboards, alerts, error records, runbooks and contact channels | Continue operation and investigation |

Account transferability, domain ownership, customer consent, intellectual-property rights, and any commercial balances require transaction records. This briefing describes software behavior and evidence paths; it does not supply customer, revenue, traffic, valuation, or uptime figures.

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
| Workflow | Publish an event-triggered flow with a wait and branch | Version pinning, persisted timer, ledger and accepted email |
| Workflow restart | Restart an executor while a run waits | Resumption from durable state and bounded external retries |
| Tenant isolation | Read and mutate foreign identifiers under another project | Refused or absent resources across API areas |
| Recovery | Interrupt a worker and make a dependency unavailable | Lease reclaim, fenced records, degradation and operational evidence |
| Privacy | Request contact erasure and inspect expiry jobs | Immediate hiding, queued cleanup and retained non-personal aggregates |

## Operating ownership

A buyer operating the service owns sending reputation, policy review, abuse response, infrastructure capacity, backup restoration, and incident handling. The software automates delivery retries and recovery work, while consequential reputation actions remain visible and controllable.

The [operating requirements](../operations/README.md) explain compute, storage, DNS, network paths, and integrations without prescribing a hosting vendor. [Quality and verification](../operations/quality.md) identifies the test and drill artifacts behind the demonstration agenda.

Implementation evidence: [source and license inventory](../reference/source-map.md#s19-software-assets-and-licensing), [product surfaces](../reference/source-map.md#s02-product-surfaces), and [engineering verification](../reference/source-map.md#s18-engineering-verification).
