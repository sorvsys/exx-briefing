# Events and webhooks

exx.sh records customer-visible state changes in a transactional outbox, then delivers notifications asynchronously. A successful state change does not depend on a customer webhook endpoint being reachable at that moment.

## Event production

The send service, delivery recorder, feedback processor, domain service, contact service, tracking path, and receiving service write events alongside their state changes. Scheduled mail emits its sending event when execution starts. Quarantined received events remain blocked until release.

| Family | Examples | Meaning |
|---|---|---|
| Email lifecycle | `email.sent`, `email.scheduled`, `email.delivered`, `email.delivery_delayed`, `email.failed`, `email.suppressed` | Acceptance, scheduling, recipient outcomes, and final failures |
| Feedback | `email.bounced`, `email.complained` | Immediate or later recipient feedback |
| Receiving | `email.received` | Durably accepted customer email, with a metadata-only payload |
| Tracking | `email.opened`, `email.clicked` | Qualified first-hit notifications, including machine flags |
| Domains | `domain.created`, `domain.updated`, `domain.deleted` | Domain lifecycle and verification changes |
| Contacts | `contact.created`, `contact.updated`, `contact.deleted` | Contact changes supported by the event contract |
| Opt-in extensions | `exx.attempt.recorded`, `exx.project.paused`, `exx.message.held` | Additional delivery or operational evidence |

Mail carried by the SES relay emits the same events. Its recipients read `sent` until SES reports a result; the SES event then produces `email.delivered`, `email.bounced`, `email.complained`, `email.failed` or the first `email.delivery_delayed`, exactly as native feedback does.

Contact imports do not emit a webhook for every imported contact. Custom application events feed contact activity and workflow consumption; they are a separate API from customer webhook event subscriptions.

## Fan-out and delivery

```mermaid
flowchart TB
  change["State change"] --> tx["Transaction: state plus outbox"]
  tx --> match["Match enabled project endpoints"]
  match --> deliveries[("Delivery per endpoint and event")]
  deliveries --> sign["Sign and POST outside transaction"]
  sign --> result{"Endpoint result"}
  result -->|2xx| done["Record success"]
  result -->|Retryable failure| retry["Record attempt and next due time"]
  retry --> deliveries
  result -->|Gone or prolonged failure| disabled["Disable endpoint and alert"]
```

The fan-out worker claims undispatched, unblocked events. It matches the project's enabled subscriptions and optional domain filters, creates unique endpoint/event delivery rows, and marks the event dispatched in one transaction.

The sender claims due deliveries, applies the outbound network guard (an endpoint URL must resolve to a public address), signs the body, and posts it without holding a database transaction. It records the HTTP outcome, a bounded response excerpt, timing, and the next retry. A failed result commit leaves work eligible for another attempt after its lease.

## Signing and consumer behavior

Webhook requests use Standard Webhooks signing. The `svix-id` identifies a delivery, `svix-timestamp` identifies the attempt time, and `svix-signature` authenticates the ID, timestamp, and exact request body with HMAC-SHA256.

Consumers should verify the raw body and timestamp, then deduplicate on `svix-id`. Retries and manual replays preserve the delivery ID. A replay has a fresh attempt timestamp and new signatures.

Signing-secret rotation supports an overlap period with signatures under both active secrets. The SDKs include verification helpers and shared test vectors. Payload size, request duration, and stored response excerpts have configured bounds.

## Endpoint health and replay

Customers can inspect a delivery's payload and every attempt, issue a test event, and replay finished deliveries. A pending delivery is not reset by replay, which avoids replacing a request another worker is already handling.

An endpoint's gone response or a sustained failure condition can disable it and raise an alert. Re-enabling makes its pending work eligible again. Failure streak accounting distinguishes continuous failure from a quiet endpoint that receives no events.

Notification delivery is at least once, with best-effort ordering per endpoint. Applications must tolerate duplicates and late events. The outbox and delivery log provide evidence for diagnosis without claiming global event ordering.

Implementation evidence: [queue and event delivery](../reference/source-map.md#s05-queue-and-events), [public contracts](../reference/source-map.md#s11-developer-contracts), and [network protection](../reference/source-map.md#s15-security-and-tenancy).
