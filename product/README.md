# Product overview

exx.sh gives software teams one platform for application email and consent-based customer communication. Applications send through HTTP or SMTP, receive messages through an API, and react to email activity through webhooks or automations. The dashboard makes these workflows accessible without writing an integration for every operation.

A sign-in link and a product newsletter have different operating needs. The system separates transactional and distributional traffic into streams and sending pools. It applies recipient eligibility, quotas, and delivery controls through shared services so the interfaces agree about whether a message can be sent.

## Customer workflows

### Application email

A developer creates a project, verifies a sending domain (and picks its sending region), creates a scoped API key, and sends an email. The request can include HTML, plain text, attachments, tags, a published template, or a scheduled time. An idempotency key lets the application retry an uncertain HTTP response safely.

The send response supplies an email ID after durable acceptance. Delivery continues asynchronously. The developer can inspect each recipient, see every attempt and which way it went (the own MTA or the SES relay), retrieve its transcript, and subscribe to signed events. A remote server's acceptance is visible separately from a later bounce or complaint.

### Incoming email

Each project has a receiving address space under a project-specific subdomain. Customers can also enable receiving on an ownership-verified domain with independently verified MX records. The receiving API returns metadata, bodies, authentication results, and signed links for raw messages or attachments.

A customer application can react to `email.received`, fetch the content it needs, and run its own business logic. Dashboard forwarding rules route eligible incoming mail to destinations whose owners have confirmed them. Automations can also use received-email triggers under their own authentication and loop controls.

### Customer communication

Projects store contacts, typed properties, subscription state, and consent evidence. Static segments hold explicit members. Dynamic segments select contacts through rules over their profiles and activity. Topics let contacts express preferences for different kinds of communication.

A broadcast selects an audience and creates a persistent recipient snapshot. The runner checks consent and eligibility, renders personal content, respects warmup and quotas, and submits messages through the same send pipeline. Customers can schedule, pause, resume, cancel, test variants, inspect results, or create a follow-up.

### Event-driven communication

Applications record named events against contacts. A workflow can respond to an event, contact change, email outcome, schedule, or date property. Its steps can send a published template, wait, branch, update a contact, change a segment, call a signed webhook, or exit.

Workflow versions and step history persist in Postgres. A run keeps the version it started with, so editing a draft does not change an execution already under way. Timers and leased jobs allow the executor to continue after a process restart.

## Product surfaces

| Surface | Primary user | Responsibilities |
|---|---|---|
| Customer dashboard | Developers and organization members | Email and receiving logs, domains and their sending regions, keys, webhooks, templates, contacts, segments, topics, broadcasts, workflows, usage, billing, team, account sessions |
| Public API | Customer applications | Project-scoped email and audience resources, events, workflows, metrics, delivery evidence |
| SDKs | Developers | TypeScript, Python, Go, and Rust access to the public contract; SMTP helpers and webhook verification |
| Hosted MCP endpoint | Customer-controlled AI clients | Reviewed tools over public API operations using the customer's API key and permissions |
| Hosted pages | Email recipients | Unsubscribe, preferences, double opt-in confirmation, and shared broadcast reports |
| Operator console and CLI | Platform staff | Sending pools, IPs, warmup, delivery routing and the SES relay switch, review holds, bans, queues, dead letters, health, audit, and operational controls |
| Documentation site | Integrating developers | API reference, guides, setup examples, and SDK documentation |
| Public website | Prospective customers | Product explanation and account entry points |

The dashboard and operator console have separate application bundles and authorization boundaries. Public recipient pages use signed tokens and their own content restrictions. These surfaces share product services without sharing the same trust level.

## Example end-to-end use

A SaaS application sends a receipt through the email API and records an application event after purchase. The customer receives the receipt from the transactional pool. A consented contact can enter a separate workflow that waits before sending a product guide.

If the recipient replies, the receiving API exposes that message and its attachments. The application can fetch it after a received event or forward it to a confirmed support destination. Staff and developers can inspect the resulting send attempts, received messages, and workflow step history independently.

Implementation evidence: [product surfaces](../reference/source-map.md#s02-product-surfaces), [sending](../reference/source-map.md#s03-send-acceptance), [receiving](../reference/source-map.md#s06-receiving-and-forwarding), and [automations](../reference/source-map.md#s09-automations).

[Capability map](capabilities.md) · [Architecture](../architecture/README.md) · [Back to overview](../README.md)
