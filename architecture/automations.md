# Automation engine

Automations are versioned workflows executed through durable Postgres jobs. Each run has a persistent cursor and a step ledger. Timers, waiting conditions, and side effects survive process restarts without relying on an in-memory session.

## Definitions and publication

A workflow has an editable draft and immutable published versions. Publication validates the graph, references, durations, trigger configuration, and supported step fields. Runs pin a published version, while later edits stay in the draft until another publication.

The validator refuses cycles, unreachable steps, missing successors, incomplete branches, invalid timezones or schedules, and invalid project resources. Send steps reference published templates. Rules, properties, segments, topics, and webhook destinations must satisfy their own contracts.

| Trigger group | Examples | Identity or timing |
|---|---|---|
| Application event | A named event recorded through the events API | Contact plus occurrence and receipt metadata |
| Contact and consent | Creation, property changes, segment joins/leaves, topic changes, confirmation | Project contact and change signal |
| Email activity | Supported send outcomes and received mail | Related email and eligible contact context |
| Time | Cron in an IANA timezone; date-property schedules | Scheduled instant and selected contacts where configured |
| Explicit start | Start a workflow run through its API | Active workflow and supplied eligible identity |

The application-events API stores event properties as activity. It does not overwrite persistent contact properties or grant consent. An unknown email recorded through that API creates an unsubscribed contact.

## Step model

| Step | Effect | Durable record |
|---|---|---|
| Send | Render a published template and use the shared sending pipeline | Accepted message or skip reason in the step ledger |
| Wait | Resume after a duration or a local-time condition | Next job due time |
| Wait for event | Resume on a matching event or take a timeout path | Wait row, timeout, and wake result |
| Condition | Evaluate the contact against a supported segment rule | Branch outcome and next cursor |
| Update contact | Write supported contact fields or properties | Contact change and step result |
| Add/remove segment | Change membership in a static segment | Membership change and step result |
| Webhook | Queue a signed outbound call | Separate delivery job and attempt results |
| Exit | End the run | Terminal outcome and end time |

Workflow sends use the broadcast eligibility model. Consent, suppressions, topic choices, double opt-in, and the shared frequency cap apply. A configured cap exemption does not bypass consent or suppression.

## Durable execution

```mermaid
flowchart TB
  events["Application events and contact signals"] --> entry["Deduplicate workflow entry"]
  timers["Schedules and date scans"] --> entry
  entry --> run[("Run pinned to published version")]
  run --> claim["Lease due job with fencing token"]
  claim --> step{"Step kind"}
  step -->|Send or contact change| atomic["Commit effect, ledger and next cursor"]
  step -->|Wait| wait["Persist due time or event wait"]
  step -->|Webhook| hook["Persist signed delivery job"]
  wait --> claim
  hook --> atomic
  atomic --> next{"More steps?"}
  next -->|Yes| claim
  next -->|No| finished["Complete run"]
```

Each executor pass consumes event pointers and signals before claiming due jobs. A claim advances the lease token. The step's transaction verifies that token, locks the run, records the ledger entry and effect, and advances its cursor together.

A send step attaches that bookkeeping to the send acceptance transaction. A crash before commit leaves no accepted step effect; a retry after commit finds the advanced run. SMTP delivery of the accepted message still has the independent delivery guarantees described in the mail chapter.

Event waits coordinate their wait row, due job, and contact lock. The executor checks recent activity around wait creation and timeout so an event consumed at that boundary is not simply missed. Webhook steps post outside the transaction and are delivered at least once.

## Control and safeguards

Pausing a workflow stops new entries while existing runs continue. Individual runs, or all runs for a workflow, can be canceled. The dashboard and API expose versions, current step, per-step outcomes, failures, and end reasons.

Re-entry policy, concurrency limits, run age, step limits, and causal-chain depth bound execution. A workflow cannot start again inside its own causal chain. Trigger and reference validation limit accidental feedback loops before publication.

Received-mail triggers apply sender authentication and automatic-mail checks. Their stored trigger retains the email ID rather than copying received content into longer-lived run history. Contact erasure blocks new contact-bound effects and cancels queued webhook work where the executor can still stop it.

Implementation evidence: [workflow definition and executor](../reference/source-map.md#s09-automations), [sending transactions](../reference/source-map.md#s03-send-acceptance), and [application events](../reference/source-map.md#s07-audience-and-consent).
