# Data and storage

Postgres owns application state and durable work. S3-compatible object storage owns larger message artifacts. Redis or Valkey accelerates shared operations while the database remains the source of truth.

Most identifiers are time-ordered UUIDs. High-volume or compact token-related tables also use numeric identifiers. Customer resources carry project identifiers, and repositories use explicit project or organization scope types. Composite foreign keys further constrain audience relationships to their own project.

## Tenant structure

```mermaid
erDiagram
  USERS ||--o{ MEMBERSHIPS : joins
  ORGANIZATIONS ||--o{ MEMBERSHIPS : authorizes
  ORGANIZATIONS ||--o{ PROJECTS : owns
  PROJECTS ||--o{ API_KEYS : scopes
  PROJECTS ||--o{ DOMAINS : verifies
  PROJECTS ||--o{ MESSAGES : sends
  MESSAGES ||--o{ RECIPIENTS : addresses
  MESSAGES ||--o{ DELIVERY_JOBS : schedules
  DELIVERY_JOBS ||--o{ ATTEMPTS : records
```

Organization membership governs dashboard access and billing responsibilities. A project owns its keys, sending domains, contacts, broadcasts, webhooks, workflows, and email data. A stable project slug supplies the routing identity for project receiving addresses.

## Durable data groups

| Group | Representative tables | Purpose |
|---|---|---|
| Identity and access | `users`, `sessions`, `orgs`, `org_members`, `projects`, `api_keys`, `invites` | Authentication, membership, authorization and project identity |
| Domains | `domains`, `dkim_keys`, `dkim_rotations`, `dns_zone_versions` | Ownership, signing material and authoritative-zone publication |
| Sending | `messages`, `message_recipients`, `delivery_jobs`, `delivery_attempts`, `attempt_recipients` | Accepted mail, leased work, attempts and recipient outcomes |
| Delivery routing and relay | `delivery_routes`, `relay_settings`, `relay_regions`, `relay_dispatch_intents`, `relay_events`, `ses_identities`, `ses_tenants` | Staff routing policy, the relay switch, per-region account state and breaker, the send barrier, SES feedback inbox, and SES identities and tenants |
| Events | `outbox_events`, `webhooks`, `webhook_deliveries`, `webhook_delivery_attempts` | Committed changes and independently retried notifications |
| Receiving | `received_emails`, received-part and attachment records, forwarding tables | Parsed received mail, object references, confirmed destinations and forwarding history |
| Audience | `contacts`, `contact_properties`, `segments`, `segment_members`, `topics`, `contact_topics`, `contact_consent_events` | Contact identity, selection and consent |
| Activity and privacy | `contact_activity`, `contact_event_outbox`, tombstones and erasure markers | Application/email activity, workflow consumption and erasure protections |
| Broadcasts | `broadcasts`, `broadcast_variants`, `broadcast_recipients`, `broadcast_chunks` | Draft content, audience snapshots and resumable send work |
| Automations | Workflow definitions and versions, `workflow_runs`, `workflow_jobs`, `workflow_run_steps`, `workflow_waits`, `workflow_signals` | Versioned execution, timers, effects and history |
| Operations and usage | IP/pool/server records, `leader_leases`, `dead_letters`, `usage_daily`, `billing_meter`, metrics, alerts and audit | Capacity, recovery, accounting and evidence |

The [source register](../reference/source-map.md#s10-data-and-storage) names the migrations and repositories that define the exact schema. This table groups the model for review rather than reproducing every column.

## Object storage

| Artifact | Stored content | Relationship to Postgres |
|---|---|---|
| Sent MIME | Final signed message bytes | The accepted message holds the key, size and digest |
| SMTP transcript | Compressed structured conversation | An attempt holds summary data and the transcript reference |
| Relay transcript | Handoff and the SES events for that attempt | A relay attempt holds the relay message ID and the transcript reference |
| Feedback source | Raw inbound feedback where retained | Feedback processing retains attribution and result metadata |
| Received MIME | Raw message with the platform's trace and authentication results | Received rows and part offsets identify bodies and downloadable attachments |
| Imports and exports | Uploaded CSV, error reports and generated export files | Durable jobs track processing, authorization and expiry |

Writes to object storage and Postgres cannot be one cross-system transaction. Acceptance writes the object first, then commits its reference and work. An unsuccessful database transaction can leave an orphan, which scheduled cleanup and lifecycle policy remove.

## Work persistence

Email, webhook, broadcast, forwarding, import/export, and workflow execution each have their own durable work model. Workers claim due rows, perform bounded work, and record progress. Leases and cursors allow another worker to resume after a failure.

Workflow email steps and broadcast chunks attach their own updates to the send service's acceptance transaction. This ties the accepted message to the step or recipient record before the executor advances. External SMTP delivery and webhook side effects still follow at-least-once semantics.

## Retention and deletion

High-volume message and activity data uses time partitions. Scheduler jobs create partitions ahead, delete shorter-lived tenant data in batches, and remove old partitions when their shared retention boundary permits it. Blob retention and orphan cleanup complement the database jobs.

Contact erasure hides the contact immediately, then removes related personal data through bounded background work. Erasure markers prevent imports from silently recreating erased contacts. Deletion of a whole organization follows its purge policy and removes its project data and objects.

The exact policy values have one home in [billing and retention](../operations/billing-and-retention.md#retention-policy). Backups require their own access and retention controls; restoring an older backup must account for later deletion requests.

Implementation evidence: [data model and stores](../reference/source-map.md#s10-data-and-storage), [queue semantics](../reference/source-map.md#s05-queue-and-events), and [retention](../reference/source-map.md#s14-billing-and-retention).
