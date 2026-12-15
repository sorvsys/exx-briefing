# Receiving, forwarding, and feedback

The inbound role handles customer email, bounce and complaint feedback, DMARC reports, and authenticated SMTP submission. Routing at the SMTP recipient stage separates these uses. An unknown recipient is refused before a sender uploads the message.

## Customer receiving

Every project has a stable receiving namespace such as `<local-part>@<project-slug>.in.exx.sh`. Customer domains use explicit receiving opt-in, verified ownership, and independently verified MX records. Receiving eligibility also depends on an active project and organization.

The receiver applies a dedicated rate and monthly receiving budget. It bounds message size, recipients, sessions, MIME parts, nesting, parsing concurrency, and authentication work. These bounds prevent one hostile message or sender from occupying unbounded resources.

```mermaid
flowchart TB
  smtp["Incoming SMTP recipient"] --> route{"Known and enabled route?"}
  route -->|No| reject["Refuse recipient"]
  route -->|Yes| parse["Bounded MIME parsing and authentication"]
  parse --> scan["Attachment and content scanning"]
  scan -->|Infected| refuse["Refuse message"]
  scan -->|Acceptable or held| store["Store raw MIME"]
  store --> tx["Commit email, parts, quota and outbox"]
  tx --> ack["SMTP acceptance"]
  tx --> gate{"Quarantined?"}
  gate -->|Yes| review["Staff review; side effects blocked"]
  gate -->|No| consumers["Received event, forwarding and workflow consumers"]
```

SPF, DKIM, DMARC, and ARC evaluation record the platform's own authentication results. Sender-supplied authentication headers remain untrusted content. Authentication failures are stored as results rather than automatically used as the receiving rejection policy.

Attachment scanning follows the configured scanner policy. Infected content is rejected. An unavailable scanner can follow fail-open or fail-closed configuration; a connected scanner without a verdict places accepted mail in quarantine.

The receiver writes raw MIME before committing the received-email row, parts, attachment metadata, usage, and outbox event. SMTP acceptance follows that commit. A storage or transaction failure returns a temporary response so the sender can retry.

## API and quarantine

The receiving API lists messages and returns bodies, parsed headers, authentication results, and signed download links. The `email.received` webhook carries metadata and attachment descriptions, while applications fetch bodies and files separately.

Attachment records identify their part and offsets in the stored raw message. This avoids retaining another binary copy of each attachment. Downloads enforce tenant ownership, expiry, and quarantine restrictions.

Quarantine blocks downloads, forwarding, and event fan-out. Staff can inspect metadata and bodies, release the existing event, or refuse the held message. Release reuses the committed received-mail identity rather than creating a second receipt.

## Confirmed forwarding

A project creates a forwarding destination and sends its owner a confirmation link. Rules can target only a confirmed, non-revoked destination. The destination is checked again while work runs, so revocation prevents subsequent forwards.

The forwarding worker reads eligible stored mail, applies rule matching and loop controls, and submits a new message through the send pipeline. A verified receiving domain uses its domain signing identity. A forward from the project's default receiving namespace uses the platform's aligned signing and return-path identity. Its acceptance and forwarding history are committed together.

The From address is the address that received the original message, with the original author identified in the display name. Reply-To preserves a valid original reply address or sender. Trace headers preserve origin and hop information, and forwarded messages are marked as automatically generated.

Forwards go out through the platform's own MTA unless staff allow relayed forwards, which are off by default. Each forward consumes sending quota and billed accepted-recipient volume. The original receipt uses the independent receiving budget. Forwarding is bounded by hop and loop checks, excludes automatic mail according to policy, and avoids forwarding quarantined content.

## Bounces and complaints

Outgoing return paths carry signed VERP tokens that help attribute a report to a sent message or recipient. The parser recognizes standard delivery-status notifications, abuse reports, selected non-standard bounces, and automatic replies.

DSN parsing processes recipient blocks and diagnostics. ARF handling identifies complaint type and original message information. Attribution checks prevent a recipient-bound return path from changing another recipient's outcome.

Mail sent through the SES relay gets its feedback another way. SES publishes delivery, bounce, complaint and delay events to SNS, which delivers them to an SQS queue with a dead-letter queue. The scheduler leader long-polls that queue, stores each event in an inbox table before deleting it from SQS, and matches it on the SES message ID and the platform's own tags, never on `Message-ID`. It then applies the event through the same recipient transitions, suppressions, outbox events and webhooks as a native report.

Feedback processing deduplicates repeated reports and records recipient changes, suppressions, and events in the same transaction. A qualifying complaint also unsubscribes the project's matching contact. Low-confidence reports follow stricter application rules than structured, attributed reports.

## Suppression behavior

Suppressions are project-scoped and carry a reason. The acceptance path avoids sending to already suppressed recipients, and delivery checks again because feedback can arrive while a message waits in the queue.

A hard bounce and a temporary network failure have different consequences. The classification policy determines whether an outcome suppresses the address, retries later, or ends the current message without a permanent address block. Customers and staff have audited suppression controls.

Implementation evidence: [receiving and forwarding](../reference/source-map.md#s06-receiving-and-forwarding), [feedback and queue events](../reference/source-map.md#s05-queue-and-events), and [security](../reference/source-map.md#s15-security-and-tenancy).
