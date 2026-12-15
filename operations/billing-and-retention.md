# Billing, quotas, and retention

The software separates request rate, accepted sending volume, receiving budget, and feature-specific limits. Billing integration converts eligible accepted-recipient usage into meter events. Retention applies independently to each data class.

## Plans and usage

Plan definitions live in the source pricing specification and are loaded by the sending and billing services. The source includes free, paid, and enterprise plan behavior, including rates, included volumes, limits, and overage policy. Broadcasts are part of every plan, Free included, within the plan's sending limits. Checkout and customer portal routes use the configured billing integration.

Sending volume counts accepted recipients that are neither suppressed nor test addresses. A message addressed to several billable recipients contributes several units. A later SMTP bounce does not change the fact that the recipient was accepted by the sending platform.

| Usage category | Sending budget | Billing relationship | Separate control |
|---|---|---|---|
| Ordinary email | Uses eligible accepted-recipient volume | Metered according to organization plan and subscription | Request rate, daily/monthly limits and account ramp |
| Broadcast email | Uses the same sending volume | Same accepted-recipient basis | Consent, frequency, review and marketing capacity |
| Workflow email | Uses the same sending volume | Same accepted-recipient basis | Workflow bounds and audience eligibility |
| Forwarded email | A new outgoing email uses sending volume | Its accepted recipients are outgoing usage | Confirmed destination and loop controls |
| Received email | Does not consume sending volume | Not reported as outgoing usage | Independent rate and monthly receiving budget |
| Test addresses | Excluded from billable sending volume | Not sent to the external recipient network | Dedicated test rate, day and message-size limits |
| Application events | Does not consume sending volume | Not outgoing email usage | Independent ingestion and registry limits |
| Address verification | Does not consume sending volume | Not outgoing email usage | Feature-specific request bounds |

The acceptance transaction checks eligible quota and writes usage together with the accepted message. A concurrent request cannot independently reserve the same remaining no-overage budget. Suppression and test exclusions are applied before billed recipient totals are counted.

## Billing integration

Subscription webhooks are signature-checked and deduplicated before updating local plan state. The integration tracks the organization, billing customer, subscription, and supported plan mapping. Customer-facing billing pages read local state and obtain checkout or portal links from the configured provider.

The metering worker compares cumulative daily accepted usage with its reported watermark. It sends the unreported amount with its configured event identity, then advances the local record after acceptance by the billing service. Failures leave usage for a later retry.

Deleting an organization revokes its billing subscriptions once its last usage has been metered, retrying with backoff and alerting after repeated failures.

Billing credentials, product and meter identities, and webhook endpoints are deployment configuration. The billing account itself does not transfer in a sale; a buyer connects its own ([sale terms](../buyer/README.md#sale-terms)). Source code and pricing configuration do not establish the balance, ownership, or transferable status of an external billing account.

## Retention policy

The following values come from the inspected `docs/specs/retention.toml`. They describe configured software policy. Enterprise overrides and the deployment's object lifecycle, backups, and scheduler health must agree with that policy.

| Data class | Configured window | Scope |
|---|---|---|
| Sent logs, MIME, transcripts, raw feedback, webhook deliveries | Free: 3 days; Pro and Scale: 30 days | Sending plan tiers |
| Received MIME, parsed parts and attachment metadata | 30 days | All plans, separate from sent-mail retention |
| Workflow run and step history | 90 days after a run ends | Global |
| Daily non-personal usage and delivery aggregates | 400 days | Global |
| Hourly delivery metrics | 30 days | Global |
| DMARC aggregate reports and records | 400 days | Global |
| Suppressions | Retained until removed | Project |
| Audit log | 730 days | Global |
| Alerts and account-notification mail | 90 days | Global |
| API request logs | 30 days | Global |
| Email-log exports | Up to 7 days, bounded by the underlying mail retention | Global and tenant bound |
| Contact activity and custom-event properties | 365 days by receipt month | Global, subject to erasure |
| Tracking link sets and URLs | 90 days from last use | Global |
| Finished contact-import jobs, source files and error reports | 7 days after completion | Global |
| Contact erasure completion policy | 24 hours from request | Personal data, hidden immediately |
| Deleted-organization hard purge grace | 7 days | Organization |
| SES relay feedback events never applied to a project | 14 days from arrival | Global; applied events follow their organization's mail retention |

## Enforcement

Scheduler jobs delete per-tenant data in bounded batches and maintain time partitions. Object cleanup follows referenced message lifetimes, received-message rules, export and import expiry, and orphan grace. A failed object deletion leaves the related work available for retry where its deletion flow requires that ordering.

Received content follows its own global lifetime even when a sending plan has shorter logs. Workflow history avoids extending the lifetime of received content by retaining the received email ID. Export lifetime cannot extend the mail data it contains.

Contact erasure and organization deletion have broader effects than ordinary log expiry. The privacy jobs remove related rows, objects, and queued effects according to their scopes. Backups and restored copies need operating controls that account for deletion requests made after a backup was taken.

Implementation evidence: [billing and privacy jobs](../reference/source-map.md#s14-billing-and-retention), [sending quota](../reference/source-map.md#s03-send-acceptance), and [data model](../reference/source-map.md#s10-data-and-storage).
