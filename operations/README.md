# Operating requirements

exx.sh needs compute that can run its Rust roles, a durable Postgres database, S3-compatible object storage, DNS authority, and network access suitable for direct mail delivery. An AWS account for the optional SES relay is the one addition. The source includes Docker Compose for local operation and Kubernetes (k3s) manifests for role-based deployment, including a single-server production layout.

Production today runs on one OVHcloud server in Singapore, with Cloudflare R2 for stored mail and backups, as the repository's hosting specification records. It is a single node, so it has no failover.

The application architecture is independent of a particular compute vendor. Sending IP ownership, reverse DNS, outbound SMTP reachability, database durability, and storage access determine whether a deployment can perform its mail functions.

## Core dependencies

| Dependency | Purpose | Operational consideration |
|---|---|---|
| Postgres | Resources, queues, leases, outbox, contacts, campaigns, workflows, metering | Backups, restore testing, partition maintenance, capacity, direct and pooled connections |
| PgBouncer | Transaction-pooled application connections | Direct paths remain available for migrations and designated lock holders |
| S3-compatible storage | Signed MIME, transcripts, received content, imports and exports | Private buckets, request timeouts, lifecycle policy, deletion and orphan cleanup |
| Redis or Valkey | Shared limiting, caches and worker wakeups | Degraded local limiting and polling need the correct replica-count configuration |
| Recursive DNS | Recipient routing, public verification, DNSSEC-backed transport policy | Trusted validation, bounded fallback, cache behavior and query reachability |
| Authoritative DNS | Platform mail and project-receiving zones | Correct delegation, public reachability and synchronized zone snapshots |
| Public TLS | API, submission and exposed web surfaces | Certificate issuance, renewal, hostnames and routing |
| Sending IPs | Direct delivery identities | Static IPv4, source binding, forward-confirmed PTR, SPF and warmup |

## Feature integrations

| Integration | Role in the product | Configuration boundary |
|---|---|---|
| Polar | Checkout, customer portal, subscriptions, signed billing notifications and usage meter | Credentials, products, meters and webhook secret |
| GitHub / Google OAuth | Optional customer login methods | Registered client and callback configuration |
| Turnstile | Configured anti-abuse challenge for account flows | Site and server-side verification configuration |
| ClamAV-compatible scanner | Attachment scanning | Scanner endpoint, signatures, availability and failure policy |
| Cloudflare custom-hostname API | Current adapter for branded tracking hostnames and certificate state | Restricted API credential and hostname configuration |
| OpenTelemetry and compatible backends | Metrics, logs and traces | Collectors, destinations, retention and alert routing |
| Sentry-compatible service | Scrubbed application error reporting (a self-hosted GlitchTip in the deployment material) | Error endpoint and access configuration |
| Amazon SES (optional) | Secondary outbound transport, routed per job by staff policy | A dedicated AWS account, production access per region, three IAM users and the regions list; relay off when unset |

Each integration is configuration: a deployment supplies its own accounts and credentials. In a sale these third-party accounts do not transfer; the buyer connects its own ([sale terms](../buyer/README.md#sale-terms)). None of them changes the shared send, queue, or tenant model. The operational inventory should distinguish product-critical services from optional account methods or observability destinations.

## Network requirements

| Service | Network path | Purpose |
|---|---|---|
| HTTP API and web surfaces | Public HTTPS through the configured edge | Customer applications, dashboard, files and recipient pages |
| Outbound MTA | TCP 25 to recipient MX hosts | Direct delivery |
| Inbound mail | Public TCP 25 at the advertised MX | Receiving, bounces, complaints and reports |
| SMTP submission | TCP 587 STARTTLS and TCP 465 implicit TLS | Authenticated customer sending |
| Authoritative DNS | Public UDP and TCP 53 | Mail-record resolution |
| Recursive and policy queries | Configured DNS upstreams and HTTPS policy endpoints | Routing, verification, MTA-STS and network controls |
| Staff access | Private network to the staff pod, then authenticated staff routes | Review, infrastructure, routing and security operations |
| SES relay (optional) | Outbound HTTPS to the SES and SQS endpoints of each configured region | Relay handoffs, identity and tenant sync, account reads and feedback |

Each mail node must own the source IPs it binds. A deployment must not assume that a Kubernetes reschedule transfers a provider-routed IP automatically. Node registration and pool selection associate eligible IPs with the node that can use them.

## Running the SES relay

The relay is optional. With no AWS configuration the engine runs fully native and startup never fails on it. To use it, an operator:

1. Creates a dedicated AWS account used for nothing else and requests SES production access in each region the deployment will use (Singapore, US East, EU Ireland), naming the email service provider use case.
2. Creates three IAM users with region-scoped policies: a send-only user (`ses:SendEmail` and `ses:SendRawEmail`) for the mail pods, a control-plane user for identities, tenants, account reads and the feedback queue (scheduler only), and a provisioning user that stays in an operator shell.
3. Creates the per-region feedback path (an SNS topic, an SQS queue with a dead-letter queue, and an EventBridge rule for tenant and account status) and runs `exx ses provision --region <region>`, which creates the configuration set and turns off SES's account-level suppression.
4. Sets the environment: `EXX_SES_ACCESS_KEY_ID` and `EXX_SES_SECRET_ACCESS_KEY` (send pair), `EXX_SES_CONTROL_ACCESS_KEY_ID` and `EXX_SES_CONTROL_SECRET_ACCESS_KEY` (control pair), `EXX_SES_ACCOUNT_ID`, and `EXX_SES_REGIONS`. The deployment's secret scopes give each pair only to the workload that needs it.
5. Switches the relay on and sets routes in the staff console. It ships switched off.

The relay's values (configuration set, timeouts, payload limits, the share of the account quota exx.sh may use, error and event mappings) live in `docs/specs/ses.toml`. The source repository has a runbook for the account setup and one per relay alert: account at risk, stale account read, feedback not applied, region holding mail, sync failing, tenant paused, and routing policy invalid or unavailable. One AWS account carries every customer, so an account pause stops every relay route; the native path stays ready to take the traffic back.

The AWS terms restrict reselling SES. The design answers with production access that names the use case, transactional mail only by default, a tenant per organization, and the platform's own abuse gates in front, but the commercial position with AWS is an operator decision.

## Configuration and policy

Environment configuration selects services, listeners, secrets, public URLs, and integration endpoints. The binary provides configuration checking and template output. Secret-file support avoids embedding values in command-line arguments.

Behavioral policy lives in version-controlled TOML and JSON specifications. Retry schedules, SMTP classification, limits, warmup, retention, pricing, and automation bounds are embedded or loaded through typed policy structures. Changing a policy is distinct from changing a runtime credential.

The source tree includes validation tools for specification versions, crate layering, generated contracts, links, design tokens, and frontend bundle boundaries. Build and configuration pins are maintained with the source toolchain.

## Supervision and recovery

Long-running roles run under supervised units with restart backoff, restart budgets, shutdown coordination, and heartbeats. Readiness checks distinguish critical database/storage failures from a degraded cache. Graceful drain stops new claims while in-flight work finishes within policy.

| Failure | Software response | Operator responsibility |
|---|---|---|
| Worker crash | Lease expiry and reclaim; stale writes rejected by fencing | Inspect repeated crashes and dead letters |
| Poison job | Bound repeated claims and park work | Review and replay or resolve the cause |
| Redis outage | Polling, local cache and bounded degraded limiting | Restore the shared service and validate replica settings |
| Object-store outage | New acceptance fails; workers defer unreadable payloads | Restore access and investigate persistence errors |
| DNS or destination failure | Resolver fallback, bounded stale positive data, deferral and circuit breakers | Investigate prolonged failures or policy mismatches |
| High node pressure | Stop taking new delivery work until recovery thresholds | Restore capacity before the queue ages out |
| Poor tenant or IP reputation | Review, project pause, IP quarantine or alerts | Decide unpause, delisting, and rejoin |
| SES account or tenant paused | The region's account breaker opens, or one organization falls back to the own MTA within warmup caps | Investigate with AWS and close the breaker in the staff console |
| Blocklist provider stops answering | The check reports a warning and keeps using every other list; no mail is held | Restore or replace the provider key |
| Database or host loss | Durable recovery depends on backups and selected topology | Restore data, service identities and network routing |

A single-node installation has interruption during node or primary-database loss. The repository also contains multi-node arrangements, but availability must be assessed from the actual deployment and recovery evidence. No throughput or recovery-time target is presented here as a measured result.

## Visibility and ongoing work

Operational views expose queue depth and age, dependency health, attempts, rates, IP state and warmup progress, delivery routing and relay readiness, blocked content, feedback, request logs, audit, and usage. Customer alerts cover account and resource conditions; operator alerts cover service and capacity conditions.

Routine ownership includes reviewing abuse and delivery incidents, renewing certificates, rotating keys, monitoring warmup, maintaining backups, checking retention, updating dependencies, and testing recovery. Sending reputation is an ongoing responsibility even when queue execution and retries are automatic.

Implementation evidence: [runtime and recovery](../reference/source-map.md#s13-operations-and-recovery), [SES relay](../reference/source-map.md#s20-delivery-routing-and-ses-relay), [configuration and deployment artifacts](../reference/source-map.md#s17-configuration-and-deployment), [billing](../reference/source-map.md#s14-billing-and-retention), and [domain operation](../reference/source-map.md#s12-domains-and-dns).

[Billing and retention](billing-and-retention.md) · [Engineering verification](quality.md) · [Buyer handover](../buyer/README.md)
