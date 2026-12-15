# Capability map

The platform's product areas share the same organization, project, authorization, quota, audit, and storage foundations. This map identifies the implementation behind each area and the behavior a buyer can inspect during a demonstration.

## Sending and delivery

| Capability | Behavior | Primary implementation |
|---|---|---|
| HTTP sending | Single and batch acceptance; recipient lists, content, attachments, tags, and scheduling | `exx-api`, `exx-send`, `exx-mime` |
| SMTP submission | API-key authentication over STARTTLS or implicit TLS; parsed into the shared send model | `exx-inbound`, `exx-smtp-server` |
| Templates | Draft and published content, aliases, triple-brace variables, defaults, HTML escaping, generated text | `exx-template`, `exx-send` |
| Pre-send checks | Structured findings for message content, links, and domain configuration | `exx-send::checks`, template and broadcast handlers |
| Direct delivery | MX discovery, source-IP binding, SMTP, recipient classification, retries | `exx-mta`, `exx-dns`, `exx-smtp-client` |
| Transport policy | Opportunistic TLS, enforced MTA-STS, and DANE where authenticated DNS permits it | `exx-dns`, `exx-smtp-client` |
| Traffic control | Separate streams and pools, warmup, per-site throttling, connection reuse, circuit breakers | `exx-mta` |
| Delivery routing | Per-job route (own MTA, SES relay, hybrid share or hold) from staff policy at global, stream, pool and organization scope | `exx-mta::route`, `exx-queue::relay_store`, operator delivery routes |
| SES relay | One-recipient handoffs behind a dispatch-intent barrier, BYODKIM identities and a tenant per organization, SES feedback through SQS | `exx-core::relay`, `exx-ses`, `exx-ops::relay`, `exx-ops::relay_feedback` |
| Sending regions | A region per domain: Singapore native, US East and EU Ireland relay-only and opened by staff | `docs/specs/hosting.toml`, domain handlers |
| Delivery evidence | Attempt summaries with their transport, stored SMTP or relay transcripts, recipient-specific results | `exx-queue`, `exx-blob`, API email handlers |
| Feedback | DSN bounces, ARF complaints, SES events, suppression, and report deduplication | `exx-feedback`, `exx-inbound`, `exx-queue::relay_feedback`, `exx-audience` |

## Receiving and audience

| Capability | Behavior | Primary implementation |
|---|---|---|
| Project receiving | A stable project subdomain routes incoming recipients to that project | `exx-inbound::receiving` |
| Customer-domain receiving | Explicit opt-in plus ownership and independent MX checks | Domain service, inbound routing, DNS server |
| Inbound content | Bounded MIME parsing, SPF/DKIM/DMARC/ARC results, raw storage, attachment metadata | `exx-mime::received`, receiving modules |
| Forwarding | Confirmed destinations, matching rules, queue history, loop controls, sends charged to sending volume | `exx-inbound::forwarding`, `exx-send::forward` |
| Contacts | Project-scoped identities, properties, language, timezone, consent, suppression, and erasure | `exx-audience` |
| Segments | Explicit membership or dynamic profile and activity rules compiled into parameterized queries | `exx-audience::segments`, `rules` |
| Topics and hosted pages | Preference choices, unsubscribe, double opt-in, localization, project text overrides | `exx-audience`, `exx-track`, tracking API |
| Imports | CSV processing and Resend configuration/contact import, with subscription and erasure protections | Dashboard import handlers and audience jobs |
| Address verification | Syntax, DNS routing, local quality findings, and project suppression status | `exx-send::verify` |

## Broadcasts and automation

| Capability | Behavior | Primary implementation |
|---|---|---|
| Broadcast preparation | Drafts, checks, audience snapshots, review holds, scheduling, personalized variants | `exx-broadcast` |
| Controlled sending | Fair chunk scheduling, site budgets, quota and consent rechecks, pause/resume/cancel | Broadcast runner and send commit hooks |
| Campaign analysis | Recipient results, A/B selection, follow-ups, clicked links, revocable shared reports | Broadcast APIs and tracking |
| Tracking | Optional opens and clicks; domain and contact preferences; machine-hit flags; custom hostnames | `exx-track`, send rewrite and hit handlers |
| Application events | Named contact activity with event properties and optional occurrence time | Audience event service and public events API |
| Workflow definitions | Drafts, validated publication, immutable versions, recipes and visual editing | `exx-automations`, dashboard flow editor |
| Workflow execution | Durable runs, leased jobs, step ledger, waits, branches, sends, contact changes, signed webhooks | Automation executor |
| Workflow control | Run inspection, pause new entries, resume, cancel runs, signing-secret rotation | Workflow APIs |

## Platform and integration

| Capability | Behavior | Primary implementation |
|---|---|---|
| Multi-tenancy | Organization membership and roles; project-scoped resources and keys | `exx-auth`, scoped repositories, API extractors |
| Developer tooling | OpenAPI, four SDKs, test addresses, webhook tests and replay | `openapi`, `sdks`, API and event modules |
| Hosted MCP | Reviewed operation catalog, API permission reuse, confirmation flags, secret and link redaction | `exx-api::mcp` |
| Billing | Plan state, checkout and customer portal integration, signed billing events, usage metering | `exx-billing`, dashboard billing |
| Visibility | Request logs, audit records, aggregates, exports, alerts, error and telemetry integration | API middleware, queue jobs, `exx-telemetry` |
| Recovery | Supervision, lease fencing, reconciliation, dead letters, graceful shutdown, dependency degradation | `exx-runtime`, `exx-queue`, `exx-ops` |

## Behavioral boundaries

SMTP `delivered` means that a recipient's mail server accepted the message. On the relay path, `delivered` comes only from an SES delivery event; until then the recipient reads `sent`. Inbox placement remains the receiving provider's decision. A later bounce or complaint can update an accepted recipient's outcome.

The delivery engine uses at-least-once semantics. A crash after the remote final acceptance and before the local result commit can cause another attempt. The relay path never sends twice after an uncertain handoff; such a recipient may instead stay at `sent` without a final status. HTTP idempotency prevents repeated request acceptance within its supported scope; it does not remove that SMTP uncertainty window.

Address verification uses syntax, DNS, local datasets, and suppression state. It does not contact a mailbox or establish that a person or inbox exists. Open tracking is affected by proxies and scanners; machine-hit filtering improves interpretation without proving human readership.

Resend compatibility applies to the documented API resources and tested SDK behavior. exx.sh's workflow API has its own contract. The [developer guide](../developer/README.md#compatibility-scope) distinguishes the shared resources from exx.sh extensions.

The own MTA sends over IPv4 from Singapore. Other sending regions exist only through the SES relay and stay closed until staff open them. Customer-dedicated sending IPs as a product offer, automatic failover between regions, authoritative-zone DNSSEC signing, and TLS reporting are separate from the capabilities described here. The code's DANE support concerns validation of recipient-domain TLS policy.

Implementation evidence: [delivery](../reference/source-map.md#s04-delivery-engine), [developer contracts](../reference/source-map.md#s11-developer-contracts), [audience](../reference/source-map.md#s07-audience-and-consent), and [operations](../reference/source-map.md#s13-operations-and-recovery).
