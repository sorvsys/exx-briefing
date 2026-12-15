# Public API catalog

Project-scoped bearer API keys authenticate these resource routes. Individual operations enforce sending/full-access permissions, sender restrictions, rate limits, and resource ownership.

This inventory contains **132 operations across 91 paths**, read from `openapi/openapi.json` in the source evidence snapshot. It is a route index; the source contract defines request bodies, schemas, responses, and exact authorization.

## Resource index

| Group | Operations |
|---|---:|
| [api-keys](#api-keys) | 3 |
| [audiences](#audiences) | 9 |
| [broadcasts](#broadcasts) | 20 |
| [contacts](#contacts) | 16 |
| [domains](#domains) | 9 |
| [emails](#emails) | 8 |
| [events](#events) | 3 |
| [exx](#exx) | 12 |
| [receiving](#receiving) | 4 |
| [segments](#segments) | 7 |
| [templates](#templates) | 8 |
| [topics](#topics) | 5 |
| [webhooks](#webhooks) | 10 |
| [workflows](#workflows) | 18 |

## api-keys

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/api-keys` | `list_api_keys` | List API keys |
| `POST` | `/api-keys` | `create_api_key` | Create an API key |
| `DELETE` | `/api-keys/{id}` | `delete_api_key` | Delete an API key |

## audiences

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/audiences` | `list_audiences` | List audiences |
| `POST` | `/audiences` | `create_audience` | Create an audience |
| `GET` | `/audiences/{id}` | `get_audience` | Retrieve an audience |
| `DELETE` | `/audiences/{id}` | `delete_audience` | Delete an audience |
| `GET` | `/audiences/{id}/contacts` | `list_audience_contacts` | List an audience's contacts |
| `POST` | `/audiences/{id}/contacts` | `create_audience_contact` | Add a contact to an audience |
| `GET` | `/audiences/{id}/contacts/{contact_id}` | `get_audience_contact` | Retrieve an audience's contact |
| `DELETE` | `/audiences/{id}/contacts/{contact_id}` | `delete_audience_contact` | Remove a contact from an audience |
| `PATCH` | `/audiences/{id}/contacts/{contact_id}` | `update_audience_contact` | Update an audience's contact |

## broadcasts

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/broadcasts` | `list_broadcasts` | List broadcasts |
| `POST` | `/broadcasts` | `create_broadcast` | Create a broadcast |
| `GET` | `/broadcasts/{id}` | `get_broadcast` | Retrieve a broadcast |
| `DELETE` | `/broadcasts/{id}` | `delete_broadcast` | Delete a broadcast |
| `PATCH` | `/broadcasts/{id}` | `update_broadcast` | Update a broadcast |
| `POST` | `/broadcasts/{id}/cancel` | `cancel_broadcast` | Cancel a broadcast |
| `POST` | `/broadcasts/{id}/check` | `check_broadcast` | Check a broadcast |
| `GET` | `/broadcasts/{id}/clicked-links` | `list_broadcast_clicked_links` | A broadcast's clicked links |
| `POST` | `/broadcasts/{id}/duplicate` | `duplicate_broadcast` | Duplicate a broadcast |
| `POST` | `/broadcasts/{id}/follow-up` | `follow_up_broadcast` | Follow up a broadcast |
| `POST` | `/broadcasts/{id}/pause` | `pause_broadcast` | Pause a broadcast |
| `GET` | `/broadcasts/{id}/recipients` | `list_broadcast_recipients` | A broadcast's recipients |
| `POST` | `/broadcasts/{id}/resume` | `resume_broadcast` | Resume a broadcast |
| `POST` | `/broadcasts/{id}/send` | `send_broadcast` | Send a broadcast |
| `GET` | `/broadcasts/{id}/share` | `get_broadcast_share` | A broadcast's report link |
| `POST` | `/broadcasts/{id}/share` | `share_broadcast` | Share a broadcast's report |
| `DELETE` | `/broadcasts/{id}/share` | `revoke_broadcast_share` | Revoke a broadcast's report links |
| `GET` | `/broadcasts/{id}/stats` | `get_broadcast_stats` | A broadcast's stats |
| `POST` | `/broadcasts/{id}/test` | `test_broadcast` | Send a test |
| `POST` | `/broadcasts/{id}/winner` | `pick_broadcast_winner` | Pick an A/B test's winner |

## contacts

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/contact-properties` | `list_contact_properties` | List contact properties |
| `POST` | `/contact-properties` | `create_contact_property` | Create a contact property |
| `GET` | `/contact-properties/{id}` | `get_contact_property` | Retrieve a contact property |
| `DELETE` | `/contact-properties/{id}` | `delete_contact_property` | Delete a contact property |
| `PATCH` | `/contact-properties/{id}` | `update_contact_property` | Update a contact property |
| `GET` | `/contacts` | `list_contacts` | List contacts |
| `POST` | `/contacts` | `create_contact` | Create a contact |
| `GET` | `/contacts/{id}` | `get_contact` | Retrieve a contact |
| `DELETE` | `/contacts/{id}` | `delete_contact` | Delete a contact |
| `PATCH` | `/contacts/{id}` | `update_contact` | Update a contact |
| `POST` | `/contacts/{id}/erase` | `erase_contact` | Erase a contact (GDPR) |
| `GET` | `/contacts/{id}/segments` | `list_contact_segments` | List a contact's segments |
| `POST` | `/contacts/{id}/segments/{segment_id}` | `add_contact_segment` | Add a contact to a segment |
| `DELETE` | `/contacts/{id}/segments/{segment_id}` | `remove_contact_segment` | Remove a contact from a segment |
| `GET` | `/contacts/{id}/topics` | `list_contact_topics` | List a contact's topics |
| `PATCH` | `/contacts/{id}/topics` | `update_contact_topics` | Update a contact's topics |

## domains

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/domains` | `list_domains` | List domains |
| `POST` | `/domains` | `create_domain` | Add a domain |
| `GET` | `/domains/{id}` | `get_domain` | Retrieve a domain |
| `DELETE` | `/domains/{id}` | `delete_domain` | Remove a domain |
| `PATCH` | `/domains/{id}` | `update_domain` | Update a domain |
| `GET` | `/domains/{id}/dmarc` | `get_dmarc_summary` | Summarize a domain's DMARC reports |
| `GET` | `/domains/{id}/dmarc/reports` | `list_dmarc_reports` | List a domain's DMARC reports |
| `POST` | `/domains/{id}/verify` | `verify_domain` | Verify a domain |
| `GET` | `/regions` | `list_regions` | List sending regions |

## emails

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/emails` | `list_emails` | List emails |
| `POST` | `/emails` | `send_email` | Send an email |
| `POST` | `/emails/batch` | `send_batch` | Send a batch of emails |
| `GET` | `/emails/{id}` | `get_email` | Retrieve an email |
| `PATCH` | `/emails/{id}` | `update_email` | Reschedule an email |
| `GET` | `/emails/{id}/attachments` | `list_email_attachments` | List the attachments of an email |
| `GET` | `/emails/{id}/attachments/{attachment_id}` | `get_email_attachment` | Retrieve an attachment of an email |
| `POST` | `/emails/{id}/cancel` | `cancel_email` | Cancel a scheduled email |

## events

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `POST` | `/events` | `create_event` | Record an application event |
| `GET` | `/events/names` | `list_event_names` | List registered event names |
| `POST` | `/events/send` | `send_event` | Send an event (Resend-compatible) |

## exx

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `POST` | `/emails/verify` | `verify_email` | Verify address quality |
| `GET` | `/emails/{id}/attempts` | `list_attempts` | List delivery attempts |
| `GET` | `/emails/{id}/attempts/{attempt_id}/transcript` | `get_transcript` | Retrieve an attempt transcript |
| `GET` | `/emails/{id}/tracking` | `get_email_tracking` | Retrieve an email's opens and clicks |
| `GET` | `/metrics` | `get_metrics` | Retrieve delivery metrics |
| `GET` | `/metrics/providers` | `get_provider_metrics` | Retrieve deliverability by mailbox provider |
| `GET` | `/metrics/reputation` | `get_reputation` | Retrieve the sending reputation |
| `GET` | `/suppressions` | `list_suppressions` | List suppressions |
| `POST` | `/suppressions` | `add_suppression` | Add a suppression |
| `DELETE` | `/suppressions/{email}` | `delete_suppression` | Remove a suppression |
| `GET` | `/tracking` | `get_tracking` | Retrieve the tracking settings |
| `PATCH` | `/tracking` | `update_tracking` | Update the tracking settings |

## receiving

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/emails/receiving` | `list_received_emails` | List received emails |
| `GET` | `/emails/receiving/{id}` | `get_received_email` | Retrieve a received email |
| `GET` | `/emails/receiving/{id}/attachments` | `list_received_email_attachments` | List the attachments of a received email |
| `GET` | `/emails/receiving/{id}/attachments/{attachment_id}` | `get_received_email_attachment` | Retrieve an attachment of a received email |

## segments

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/segments` | `list_segments` | List segments |
| `POST` | `/segments` | `create_segment` | Create a segment |
| `GET` | `/segments/{id}` | `get_segment` | Retrieve a segment |
| `DELETE` | `/segments/{id}` | `delete_segment` | Delete a segment |
| `PATCH` | `/segments/{id}` | `update_segment` | Update a segment |
| `GET` | `/segments/{id}/contacts` | `list_segment_contacts` | List a segment's contacts |
| `GET` | `/segments/{id}/count` | `count_segment` | Count a segment's contacts |

## templates

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/templates` | `list_templates` | List templates |
| `POST` | `/templates` | `create_template` | Create a template |
| `GET` | `/templates/{id}` | `get_template` | Retrieve a template |
| `DELETE` | `/templates/{id}` | `delete_template` | Delete a template |
| `PATCH` | `/templates/{id}` | `update_template` | Update a template |
| `POST` | `/templates/{id}/check` | `check_template` | Check a template |
| `POST` | `/templates/{id}/duplicate` | `duplicate_template` | Duplicate a template |
| `POST` | `/templates/{id}/publish` | `publish_template` | Publish a template |

## topics

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/topics` | `list_topics` | List topics |
| `POST` | `/topics` | `create_topic` | Create a topic |
| `GET` | `/topics/{id}` | `get_topic` | Retrieve a topic |
| `DELETE` | `/topics/{id}` | `delete_topic` | Delete a topic |
| `PATCH` | `/topics/{id}` | `update_topic` | Update a topic |

## webhooks

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/webhooks` | `list_webhooks` | List webhooks |
| `POST` | `/webhooks` | `create_webhook` | Create a webhook |
| `GET` | `/webhooks/{id}` | `get_webhook` | Retrieve a webhook |
| `DELETE` | `/webhooks/{id}` | `delete_webhook` | Delete a webhook |
| `PATCH` | `/webhooks/{id}` | `update_webhook` | Update a webhook |
| `GET` | `/webhooks/{id}/deliveries` | `list_webhook_deliveries` | List a webhook's deliveries |
| `GET` | `/webhooks/{id}/deliveries/{delivery_id}` | `get_webhook_delivery` | Retrieve a webhook delivery |
| `POST` | `/webhooks/{id}/deliveries/{delivery_id}/replay` | `replay_webhook_delivery` | Replay a webhook delivery |
| `POST` | `/webhooks/{id}/signing-secret/rotate` | `rotate_webhook_signing_secret` | Rotate a webhook's signing secret |
| `POST` | `/webhooks/{id}/test` | `test_webhook` | Send a test event to a webhook |

## workflows

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/workflow-runs` | `list_workflow_runs` | List workflow runs |
| `GET` | `/workflow-runs/{id}` | `get_workflow_run` | Retrieve a workflow run |
| `POST` | `/workflow-runs/{id}/cancel` | `cancel_workflow_run` | Cancel a workflow run |
| `GET` | `/workflows` | `list_workflows` | List workflows |
| `POST` | `/workflows` | `create_workflow` | Create a workflow |
| `GET` | `/workflows/schema` | `get_workflow_schema` | Get the workflow definition schema |
| `GET` | `/workflows/{id}` | `get_workflow` | Retrieve a workflow |
| `DELETE` | `/workflows/{id}` | `delete_workflow` | Delete a workflow |
| `PATCH` | `/workflows/{id}` | `update_workflow` | Update a workflow's draft |
| `POST` | `/workflows/{id}/cancel-runs` | `cancel_workflow_runs` | Cancel every run of a workflow |
| `POST` | `/workflows/{id}/duplicate` | `duplicate_workflow` | Duplicate a workflow |
| `POST` | `/workflows/{id}/pause` | `pause_workflow` | Pause a workflow |
| `POST` | `/workflows/{id}/publish` | `publish_workflow` | Publish a workflow |
| `POST` | `/workflows/{id}/resume` | `resume_workflow` | Resume a workflow |
| `POST` | `/workflows/{id}/runs` | `start_workflow_run` | Start a run |
| `POST` | `/workflows/{id}/signing-secret/rotate` | `rotate_workflow_signing_secret` | Rotate a workflow's signing secret |
| `GET` | `/workflows/{id}/versions` | `list_workflow_versions` | List a workflow's versions |
| `GET` | `/workflows/{id}/versions/{version}` | `get_workflow_version` | Retrieve a workflow version |

Source evidence: [API contracts and SDKs](source-map.md#s11-developer-contracts).

[Reference index](README.md) · [Developer guide](../developer/README.md)
