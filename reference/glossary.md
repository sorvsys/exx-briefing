# Glossary

| Term | Meaning in exx.sh |
|---|---|
| Acceptance | The platform has persisted the message and committed its durable work; delivery continues asynchronously |
| API key | A project-scoped credential with sending or full access and optional sending restrictions |
| ARF | Abuse Reporting Format, used for structured complaint feedback |
| At least once | Work can be attempted again after uncertainty or a crash; consumers and external recipients may observe duplicates |
| Authoritative DNS | The DNS server that publishes the mail records for the zones delegated to it |
| Broadcast | A campaign that selects contacts, snapshots recipients, renders content and submits messages through the marketing path |
| Circuit breaker | A temporary pause for a failing source-IP and recipient-site combination, followed by controlled probes |
| Consent event | An append-only record of a contact's subscription-related action and evidence |
| DANE | SMTP transport authentication using TLSA records reached through trusted DNSSEC validation |
| Deferral | A temporary failure that schedules another delivery attempt under policy |
| Delivered | The recipient mail server accepted the message; this does not establish inbox placement |
| DKIM | A digital signature binding selected message headers and content to a signing domain |
| DMARC | A domain policy and reporting mechanism based on aligned SPF or DKIM results |
| Double opt-in | A subscription confirmation flow in which the recipient explicitly confirms the pending choice |
| DSN | Delivery Status Notification, used for structured message delivery reports |
| Dynamic segment | A contact selection evaluated through rules over current profile and activity data |
| Egress IP | The source IP address bound by a delivery worker for an outgoing SMTP connection |
| Envelope sender | The SMTP return-path identity used for feedback, distinct from the visible message From field |
| Fencing token | A changing lease value that prevents an expired worker from committing stale results |
| Hosted MCP | A Model Context Protocol endpoint exposing reviewed public API operations to customer-controlled clients |
| Idempotency key | A request identity that allows the same supported action and body to return its prior result during the retention window |
| Lease | Temporary ownership of durable work with an expiry and, where used, a fencing token |
| Marketing pool | The sending-IP pool used for distributional traffic, including broadcasts |
| MIME | The message structure for text, HTML, attachments and other body parts |
| MTA | Mail Transfer Agent, the component that delivers to recipient mail servers |
| MTA-STS | A recipient-domain policy requiring permitted MX hosts and authenticated TLS in enforce mode |
| MX | A domain's mail-exchanger DNS record |
| MX site | The recipient-provider grouping used for throttling, warmup and capacity decisions |
| Organization | The membership, role, account and billing boundary containing projects |
| Outbox | Database rows written with a state change and consumed later for reliable event delivery |
| Project | The scope owning a customer's domains, keys, contacts, messages, campaigns and workflows |
| PTR | Reverse DNS mapping an IP address to its mail-host identity |
| Quarantine | A held received message whose downloads and automatic side effects are blocked pending a decision |
| Receiving | Acceptance and storage of customer-directed incoming email, separate from sending and feedback |
| Resend compatibility | Support for the documented shared resource shapes and tested client behavior when using an exx.sh endpoint |
| SMTP submission | Authenticated client-to-platform email transfer over TLS on the supported submission ports |
| SMTP transcript | Stored commands and replies from a delivery attempt, excluding message body payload and authentication secrets |
| SPF | DNS authorization of the source permitted to use an envelope or HELO identity |
| Static segment | A contact list with explicit membership |
| Stream | The traffic class, transactional or distributional, selected for a message |
| Suppression | A project-level block preventing further sending to an address under policy |
| Topic | A communication category with contact-specific subscription preferences |
| Transactional email | Application-triggered mail such as sign-in links, receipts and notifications |
| VERP | A tokenized return path used to attribute delivery feedback to sent mail |
| Warmup | A configured ramp limiting new or rejoined sending IPs by site and day |
| Webhook | A signed HTTP notification of a committed event, delivered with retries |
| Workflow | A published graph of triggers and steps executed as persistent, version-pinned runs |

[Back to reference](README.md)
