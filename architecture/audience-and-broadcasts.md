# Audience, broadcasts, and tracking

exx.sh connects customer communication to explicit audience state. Contacts, topic choices, consent history, segments, suppressions, and frequency limits determine which recipients a broadcast or workflow may reach.

## Contacts and consent

A contact belongs to one project and has a case-insensitive email identity within it. The profile stores names, declared properties, language, timezone, tracking preference, subscription state, and double opt-in state. Declared properties support string, number, boolean, and date values.

Consent changes append evidence identifying the action, source, actor, time, and applicable request context. Topic choices and static-segment confirmation can require double opt-in. A complaint can unsubscribe the contact through the feedback transaction.

Imports preserve existing unsubscribe and erasure protections. An ordinary contact deletion can retain the information needed to avoid silently resubscribing a recreated identity. Erasure uses a separate process that hides the contact immediately and removes its personal data under retention policy.

## Segments and topics

| Concept | Selection model | Use |
|---|---|---|
| Static segment | Explicit contact membership | Named lists, imports, manual curation, and automation membership changes |
| Dynamic segment | Rules evaluated against current contact profiles and activity | Audience selection by properties, dates, topic state, and activity |
| Topic | Per-contact preference with an explicit project-defined default | Different subscriptions such as product updates or a newsletter |
| Suppression | Address-level sending block for the project | Delivery feedback, customer blocks, and policy enforcement |

Dynamic rules compile into parameterized database queries. Validation checks the project's declared properties, segments, and topics. Rule bounds and query timeouts constrain costly selection.

Hosted unsubscribe, preference, and confirmation pages use purpose-bound signed tokens. Project settings provide language defaults and text overrides. GET requests render pages; consent-increasing actions require the appropriate form submission rather than a scanner merely opening a link.

## Broadcast execution

Creating a broadcast records its content, audience, topic, scheduling options, and optional variants. Pre-send checks expose configuration and content findings. Review policy can hold a first or large send for staff approval.

The runner creates a durable audience snapshot in batches. It records skipped contacts with reasons, such as unsubscribe, suppression, topic choice, missing confirmation, or frequency cap. A persisted cursor and unique recipient constraint allow snapshotting to resume after a crash.

```mermaid
flowchart TB
  draft["Draft, audience and variants"] --> checks["Pre-send checks and schedule"]
  checks --> snapshot["Persist recipient snapshot"]
  snapshot --> review{"Review required?"}
  review -->|Yes| hold["Staff review hold"]
  hold --> chunks["Site-based chunks and budgets"]
  review -->|No| chunks
  chunks --> gates["Recheck consent, quota and frequency"]
  gates --> accept["Render and accept through shared sender"]
  accept --> mta["Marketing-pool delivery"]
  mta --> results["Recipient outcomes and reports"]
```

Recipients are grouped into chunks by mailbox site. The runner takes fair turns across organizations and broadcasts, bounded by site warmup capacity, existing queued work, and remaining quota. Distributional mail uses the marketing pool and does not silently fall back to the transactional pool.

Before accepting a chunk, the send transaction checks its lease, broadcast state, site budget, contact eligibility, and frequency cap again. Accepted message IDs, skips, and chunk progress commit together. The delivery worker also rechecks relevant state before transmission.

## Scheduling and controls

Customers can schedule a broadcast, use local-time delivery based on contact timezone with a project fallback, and pause, resume, or cancel. System pauses can reflect project state, spent quota, capacity, or an execution error. A customer's own pause remains distinct from an automatically clearing cause.

The broadcast's `sent` state means its eligible recipients have been processed through the sending pipeline. Individual recipients can still be queued, delivered, delayed, bounced, or complained. Recipient results and delivery metrics expose that asynchronous progress.

Variants support A/B testing and selection of a winning version. Follow-ups select recipients through supported outcome criteria. Shared reports use revocable links, so access can end without deleting the underlying broadcast.

## Tracking

Open and click tracking is optional and disabled by default. Domain settings, the project's tracking scope, and contact preferences control eligibility. The default project scope limits tracking to broadcasts unless the project explicitly includes API sends.

Click IDs refer to URLs stored by the platform. A request cannot supply an arbitrary redirect target. The redirect checks tenant state, kill switches, and configured content protection. Supported custom hostnames associate tracking with the domain's own project.

Known image proxies and link scanners are flagged as machine activity and excluded from human metrics. The event system can expose a later first human hit after an earlier machine hit. Opens remain an imperfect signal because mail clients and proxies can fetch images without a person reading.

Implementation evidence: [audience and consent](../reference/source-map.md#s07-audience-and-consent), [broadcast execution](../reference/source-map.md#s08-broadcasts-and-tracking), and [hosted-page security](../reference/source-map.md#s15-security-and-tenancy).
