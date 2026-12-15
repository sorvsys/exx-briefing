# Diagram index

The diagrams are Mermaid blocks embedded in their owning Markdown chapters. GitHub renders them in the normal file view; the source remains editable alongside the explanation. Each diagram covers one execution path or relationship.

| Diagram | Form | Location |
|---|---|---|
| Product system context, with the optional relay | Flowchart | [Main overview](../README.md#how-the-system-fits-together) |
| Runtime stores and workers | Flowchart | [System architecture](../architecture/README.md#storage-responsibilities) |
| Send acceptance and delivery handoff | Sequence | [Sending](../architecture/mail-delivery.md#acceptance) |
| Per-job route: own MTA, SES relay or hold | Flowchart | [Transport choice](../architecture/mail-delivery.md#transport-choice-own-mta-or-ses-relay) |
| Tenant and sending relationships | Entity relationship | [Data model](../architecture/data-and-storage.md#tenant-structure) |
| DNS publication and verification | Flowchart | [Domains and DNS](../architecture/domains-and-dns.md#authoritative-dns) |
| Received-message routing and quarantine | Flowchart | [Receiving](../architecture/receiving-and-feedback.md#customer-receiving) |
| Outbox fan-out and webhook retries | Flowchart | [Events](../architecture/events-and-webhooks.md#fan-out-and-delivery) |
| Broadcast snapshot and acceptance | Flowchart | [Audience and broadcasts](../architecture/audience-and-broadcasts.md#broadcast-execution) |
| Workflow jobs, waits and effects | Flowchart | [Automations](../architecture/automations.md#durable-execution) |

The flowcharts show responsibilities and direction of work. The send sequence shows transaction and storage ordering. The data relationship diagram is a focused model rather than an exhaustive schema.

GitHub's syntax reference: [Creating diagrams](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).

[Back to architecture](../architecture/README.md) · [Back to overview](../README.md)
