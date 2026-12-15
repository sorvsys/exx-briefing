# Dashboard API catalog

Dashboard sessions authenticate these customer-facing routes. Mutating authenticated requests require CSRF protection, and each resource operation checks organization membership and its permission set. Authentication and signed confirmation routes have their own checks.

This inventory contains **196 operations across 141 paths**, read from `openapi/dash.json` in the source evidence snapshot. It is a route index; the source contract defines request bodies, schemas, responses, and exact authorization.

## Resource index

| Group | Operations |
|---|---:|
| [alerts](#alerts) | 4 |
| [api-keys](#api-keys) | 3 |
| [audiences](#audiences) | 9 |
| [auth](#auth) | 12 |
| [billing](#billing) | 2 |
| [broadcasts](#broadcasts) | 22 |
| [contacts](#contacts) | 25 |
| [domains](#domains) | 9 |
| [emails](#emails) | 9 |
| [events](#events) | 4 |
| [exports](#exports) | 3 |
| [exx](#exx) | 12 |
| [logs](#logs) | 2 |
| [orgs](#orgs) | 16 |
| [receiving](#receiving) | 16 |
| [segments](#segments) | 7 |
| [templates](#templates) | 8 |
| [topics](#topics) | 5 |
| [webhooks](#webhooks) | 10 |
| [workflows](#workflows) | 18 |

## alerts

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/alerts` | `list_alerts` | List alerts (the bell) |
| `POST` | `/dash/alerts/read` | `read_alerts` | Mark alerts read |
| `GET` | `/dash/me/notifications` | `get_notification_settings` | Get notification settings |
| `PUT` | `/dash/me/notifications` | `update_notification_settings` | Change notification settings |

## api-keys

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/api-keys` | `list_api_keys` | List API keys |
| `POST` | `/dash/projects/{project}/api-keys` | `create_api_key` | Create an API key |
| `DELETE` | `/dash/projects/{project}/api-keys/{id}` | `delete_api_key` | Delete an API key |

## audiences

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/audiences` | `list_audiences` | List audiences |
| `POST` | `/dash/projects/{project}/audiences` | `create_audience` | Create an audience |
| `GET` | `/dash/projects/{project}/audiences/{id}` | `get_audience` | Retrieve an audience |
| `DELETE` | `/dash/projects/{project}/audiences/{id}` | `delete_audience` | Delete an audience |
| `GET` | `/dash/projects/{project}/audiences/{id}/contacts` | `list_audience_contacts` | List an audience's contacts |
| `POST` | `/dash/projects/{project}/audiences/{id}/contacts` | `create_audience_contact` | Add a contact to an audience |
| `GET` | `/dash/projects/{project}/audiences/{id}/contacts/{contact_id}` | `get_audience_contact` | Retrieve an audience's contact |
| `DELETE` | `/dash/projects/{project}/audiences/{id}/contacts/{contact_id}` | `delete_audience_contact` | Remove a contact from an audience |
| `PATCH` | `/dash/projects/{project}/audiences/{id}/contacts/{contact_id}` | `update_audience_contact` | Update an audience's contact |

## auth

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `POST` | `/dash/auth/logout` | `logout` | Ends this session. |
| `POST` | `/dash/auth/magic-link` | `request_magic_link` | Mails a login link. The answer does not tell whether the address has an account. |
| `GET` | `/dash/auth/magic-link/callback` | `open_magic_link` | A link mailed before the confirm page existed: forwarded there, consuming nothing. |
| `POST` | `/dash/auth/magic-link/confirm` | `confirm_magic_link` | Consumes the mailed link (POSTed by the dashboard's confirm page): a new session, a first login creating the account. Refused: `exx_link_expired` (410, used, expired or unknown), `exx_account_suspended` (403) or `exx_signup_limited` (429). |
| `GET` | `/dash/auth/magic-link/peek` | `peek_magic_link` | The address a mailed link signs in, so the confirm page can ask "Sign in as <email>?" before anything is consumed (a link someone else asked for is not taken unseen). `exx_link_expired` (410) for a used, expired or unknown token. |
| `GET` | `/dash/auth/oauth/{provider}/callback` | `finish_oauth` | Back from the provider: a session for the account's user (linked by a verified email, created on first login), then the dashboard; any failure lands on the login page. |
| `GET` | `/dash/auth/oauth/{provider}/start` | `start_oauth` | To the provider's consent page. |
| `GET` | `/dash/me` | `me` | The logged-in user, their orgs and the session's CSRF token. |
| `GET` | `/dash/me/invites` | `list_my_invites` | The open invites of the signed-in person's address (not expired), to orgs they are not in; a login accepts them all, and so does accepting one here. |
| `POST` | `/dash/me/invites/{id}/accept` | `accept_invite` | Accepts an open invite of the signed-in person's address: they join its org with its role. The answer is the org joined; the dashboard stays in the org it shows. |
| `GET` | `/dash/me/sessions` | `list_sessions` | The person's live dashboard sessions, newest first, the one asking marked. |
| `POST` | `/dash/me/sessions/revoke-others` | `revoke_other_sessions` | Signs the person out of every other browser: their other dashboard sessions end at once. |

## billing

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `POST` | `/dash/orgs/{org}/billing/checkout` | `billing_checkout` | A hosted checkout for the org to subscribe to `plan`, for the org's Polar customer (made with the member's email and the org's name on its first checkout). |
| `POST` | `/dash/orgs/{org}/billing/portal` | `billing_portal` | The customer portal (invoices, payment method, cancel). |

## broadcasts

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/broadcast-settings` | `get_broadcast_settings` | Retrieve the broadcast settings |
| `PUT` | `/dash/projects/{project}/broadcast-settings` | `set_broadcast_settings` | Set the broadcast settings |
| `GET` | `/dash/projects/{project}/broadcasts` | `list_broadcasts` | List broadcasts |
| `POST` | `/dash/projects/{project}/broadcasts` | `create_broadcast` | Create a broadcast |
| `GET` | `/dash/projects/{project}/broadcasts/{id}` | `get_broadcast` | Retrieve a broadcast |
| `DELETE` | `/dash/projects/{project}/broadcasts/{id}` | `delete_broadcast` | Delete a broadcast |
| `PATCH` | `/dash/projects/{project}/broadcasts/{id}` | `update_broadcast` | Update a broadcast |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/cancel` | `cancel_broadcast` | Cancel a broadcast |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/check` | `check_broadcast` | Check a broadcast |
| `GET` | `/dash/projects/{project}/broadcasts/{id}/clicked-links` | `list_broadcast_clicked_links` | A broadcast's clicked links |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/duplicate` | `duplicate_broadcast` | Duplicate a broadcast |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/follow-up` | `follow_up_broadcast` | Follow up a broadcast |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/pause` | `pause_broadcast` | Pause a broadcast |
| `GET` | `/dash/projects/{project}/broadcasts/{id}/recipients` | `list_broadcast_recipients` | A broadcast's recipients |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/resume` | `resume_broadcast` | Resume a broadcast |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/send` | `send_broadcast` | Send a broadcast |
| `GET` | `/dash/projects/{project}/broadcasts/{id}/share` | `get_broadcast_share` | A broadcast's report link |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/share` | `share_broadcast` | Share a broadcast's report |
| `DELETE` | `/dash/projects/{project}/broadcasts/{id}/share` | `revoke_broadcast_share` | Revoke a broadcast's report links |
| `GET` | `/dash/projects/{project}/broadcasts/{id}/stats` | `get_broadcast_stats` | A broadcast's stats |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/test` | `test_broadcast` | Send a test |
| `POST` | `/dash/projects/{project}/broadcasts/{id}/winner` | `pick_broadcast_winner` | Pick an A/B test's winner |

## contacts

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/contact-properties` | `list_contact_properties` | List contact properties |
| `POST` | `/dash/projects/{project}/contact-properties` | `create_contact_property` | Create a contact property |
| `GET` | `/dash/projects/{project}/contact-properties/{id}` | `get_contact_property` | Retrieve a contact property |
| `DELETE` | `/dash/projects/{project}/contact-properties/{id}` | `delete_contact_property` | Delete a contact property |
| `PATCH` | `/dash/projects/{project}/contact-properties/{id}` | `update_contact_property` | Update a contact property |
| `GET` | `/dash/projects/{project}/contacts` | `list_contacts` | List contacts |
| `POST` | `/dash/projects/{project}/contacts` | `create_contact` | Create a contact |
| `POST` | `/dash/projects/{project}/contacts/bulk` | `bulk_contacts` | Act on many contacts at once |
| `GET` | `/dash/projects/{project}/contacts/{id}` | `get_contact` | Retrieve a contact |
| `DELETE` | `/dash/projects/{project}/contacts/{id}` | `delete_contact` | Delete a contact |
| `PATCH` | `/dash/projects/{project}/contacts/{id}` | `update_contact` | Update a contact |
| `POST` | `/dash/projects/{project}/contacts/{id}/erase` | `erase_contact` | Erase a contact (GDPR) |
| `GET` | `/dash/projects/{project}/contacts/{id}/segments` | `list_contact_segments` | List a contact's segments |
| `POST` | `/dash/projects/{project}/contacts/{id}/segments/{segment_id}` | `add_contact_segment` | Add a contact to a segment |
| `DELETE` | `/dash/projects/{project}/contacts/{id}/segments/{segment_id}` | `remove_contact_segment` | Remove a contact from a segment |
| `GET` | `/dash/projects/{project}/contacts/{id}/topics` | `list_contact_topics` | List a contact's topics |
| `PATCH` | `/dash/projects/{project}/contacts/{id}/topics` | `update_contact_topics` | Update a contact's topics |
| `GET` | `/dash/projects/{project}/imports` | `list_contact_imports` | List a project's contact imports |
| `POST` | `/dash/projects/{project}/imports` | `create_contact_import` | Import contacts from a CSV |
| `POST` | `/dash/projects/{project}/imports/resend` | `create_resend_import` | Import an account from Resend |
| `GET` | `/dash/projects/{project}/imports/resend/{id}` | `get_resend_import` | Retrieve a Resend import |
| `GET` | `/dash/projects/{project}/imports/{id}` | `get_contact_import` | Retrieve a contact import |
| `GET` | `/dash/projects/{project}/imports/{id}/errors` | `get_contact_import_errors` | Download an import's error report |
| `GET` | `/dash/projects/{project}/page-texts` | `get_page_texts` | Retrieve the hosted pages' texts |
| `PUT` | `/dash/projects/{project}/page-texts` | `set_page_texts` | Set the hosted pages' texts |

## domains

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/domains` | `list_domains` | List domains |
| `POST` | `/dash/projects/{project}/domains` | `create_domain` | Add a domain |
| `GET` | `/dash/projects/{project}/domains/{id}` | `get_domain` | Retrieve a domain |
| `DELETE` | `/dash/projects/{project}/domains/{id}` | `delete_domain` | Remove a domain |
| `PATCH` | `/dash/projects/{project}/domains/{id}` | `update_domain` | Update a domain |
| `GET` | `/dash/projects/{project}/domains/{id}/dmarc` | `get_dmarc_summary` | Summarize a domain's DMARC reports |
| `GET` | `/dash/projects/{project}/domains/{id}/dmarc/reports` | `list_dmarc_reports` | List a domain's DMARC reports |
| `POST` | `/dash/projects/{project}/domains/{id}/verify` | `verify_domain` | Verify a domain |
| `GET` | `/dash/projects/{project}/regions` | `list_regions` | List sending regions |

## emails

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/emails` | `list_emails` | List emails |
| `POST` | `/dash/projects/{project}/emails` | `send_email` | Send an email |
| `POST` | `/dash/projects/{project}/emails/batch` | `send_batch` | Send a batch of emails |
| `GET` | `/dash/projects/{project}/emails/recipients` | `list_email_recipients` | List the recipients of emails with their statuses |
| `GET` | `/dash/projects/{project}/emails/{id}` | `get_email` | Retrieve an email |
| `PATCH` | `/dash/projects/{project}/emails/{id}` | `update_email` | Reschedule an email |
| `GET` | `/dash/projects/{project}/emails/{id}/attachments` | `list_email_attachments` | List the attachments of an email |
| `GET` | `/dash/projects/{project}/emails/{id}/attachments/{attachment_id}` | `get_email_attachment` | Retrieve an attachment of an email |
| `POST` | `/dash/projects/{project}/emails/{id}/cancel` | `cancel_email` | Cancel a scheduled email |

## events

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/contacts/{id}/events` | `list_contact_events` | List a contact's application events |
| `POST` | `/dash/projects/{project}/events` | `create_event` | Record an application event |
| `GET` | `/dash/projects/{project}/events/names` | `list_event_names` | List registered event names |
| `POST` | `/dash/projects/{project}/events/send` | `send_event` | Send an event (Resend-compatible) |

## exports

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/exports` | `list_exports` | List a project's exports |
| `POST` | `/dash/projects/{project}/exports` | `create_export` | Export the email log, the contacts or a broadcast's recipients |
| `GET` | `/dash/projects/{project}/exports/{id}` | `get_export` | Retrieve an export |

## exx

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `POST` | `/dash/projects/{project}/emails/verify` | `verify_email` | Verify address quality |
| `GET` | `/dash/projects/{project}/emails/{id}/attempts` | `list_attempts` | List delivery attempts |
| `GET` | `/dash/projects/{project}/emails/{id}/attempts/{attempt_id}/transcript` | `get_transcript` | Retrieve an attempt transcript |
| `GET` | `/dash/projects/{project}/emails/{id}/tracking` | `get_email_tracking` | Retrieve an email's opens and clicks |
| `GET` | `/dash/projects/{project}/metrics` | `get_metrics` | Retrieve delivery metrics |
| `GET` | `/dash/projects/{project}/metrics/providers` | `get_provider_metrics` | Retrieve deliverability by mailbox provider |
| `GET` | `/dash/projects/{project}/metrics/reputation` | `get_reputation` | Retrieve the sending reputation |
| `GET` | `/dash/projects/{project}/suppressions` | `list_suppressions` | List suppressions |
| `POST` | `/dash/projects/{project}/suppressions` | `add_suppression` | Add a suppression |
| `DELETE` | `/dash/projects/{project}/suppressions/{email}` | `delete_suppression` | Remove a suppression |
| `GET` | `/dash/projects/{project}/tracking` | `get_tracking` | Retrieve the tracking settings |
| `PATCH` | `/dash/projects/{project}/tracking` | `update_tracking` | Update the tracking settings |

## logs

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/logs` | `list_logs` | List a project's API request logs |
| `GET` | `/dash/projects/{project}/logs/{id}` | `get_log` | Retrieve an API request log |

## orgs

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/orgs` | `list_orgs` | The orgs of the logged-in user. |
| `POST` | `/dash/orgs` | `create_org` | A new org on the free plan, owned by the logged-in user, with a `Default` project. |
| `DELETE` | `/dash/orgs/{org}` | `delete_org` | Deletes the org (owners). Its keys, queued mail, domains and invites stop at once; its data is purged after the grace (`retention.toml [global] deleted_org_purge`). A subscription canceled at the end of its period is queued for revocation at once (the rest of the period is lost); one that renews is canceled in the billing portal first. Deleting an org deleted already answers as the first time (a double click). |
| `PATCH` | `/dash/orgs/{org}` | `rename_org` |  |
| `GET` | `/dash/orgs/{org}/audit` | `list_audit_entries` | List the organization's audit log |
| `GET` | `/dash/orgs/{org}/export` | `export_org` | The org and its account data, with mail since `since`. |
| `GET` | `/dash/orgs/{org}/invites` | `list_invites` |  |
| `POST` | `/dash/orgs/{org}/invites` | `invite` | Invites an address; the mail asks them to log in with it, which makes them a member. |
| `DELETE` | `/dash/orgs/{org}/invites/{id}` | `revoke_invite` |  |
| `GET` | `/dash/orgs/{org}/members` | `list_members` |  |
| `DELETE` | `/dash/orgs/{org}/members/{user}` | `remove_member` | Removes a member (`manage`; owners only by owners), or, with the caller's own id, leaves the org (any role). The last owner stays. |
| `PATCH` | `/dash/orgs/{org}/members/{user}` | `set_member_role` |  |
| `GET` | `/dash/orgs/{org}/projects` | `list_projects` |  |
| `POST` | `/dash/orgs/{org}/projects` | `create_project` |  |
| `PATCH` | `/dash/orgs/{org}/projects/{id}` | `rename_project` |  |
| `GET` | `/dash/orgs/{org}/usage` | `usage` | Recipients accepted this month against the org's caps. |

## receiving

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `POST` | `/dash/forwarding/confirm` | `confirm_forwarding` | Confirm a forwarding destination |
| `GET` | `/dash/forwarding/confirm/peek` | `peek_forwarding_confirmation` | What a forwarding confirmation link confirms |
| `GET` | `/dash/projects/{project}/emails/receiving` | `list_received_emails` | List received emails |
| `GET` | `/dash/projects/{project}/emails/receiving/{id}` | `get_received_email` | Retrieve a received email |
| `GET` | `/dash/projects/{project}/emails/receiving/{id}/attachments` | `list_received_email_attachments` | List the attachments of a received email |
| `GET` | `/dash/projects/{project}/emails/receiving/{id}/attachments/{attachment_id}` | `get_received_email_attachment` | Retrieve an attachment of a received email |
| `GET` | `/dash/projects/{project}/forwarding/destinations` | `list_forwarding_destinations` | List forwarding destinations |
| `POST` | `/dash/projects/{project}/forwarding/destinations` | `create_forwarding_destination` | Add a forwarding destination |
| `POST` | `/dash/projects/{project}/forwarding/destinations/{id}/resend` | `resend_forwarding_confirmation` | Resend a confirmation |
| `POST` | `/dash/projects/{project}/forwarding/destinations/{id}/revoke` | `revoke_forwarding_destination` | Revoke a forwarding destination |
| `GET` | `/dash/projects/{project}/forwarding/forwards` | `list_forwards` | List forwards |
| `GET` | `/dash/projects/{project}/forwarding/rules` | `list_forwarding_rules` | List forwarding rules |
| `POST` | `/dash/projects/{project}/forwarding/rules` | `create_forwarding_rule` | Create a forwarding rule |
| `GET` | `/dash/projects/{project}/forwarding/rules/{id}` | `get_forwarding_rule` | Retrieve a forwarding rule |
| `DELETE` | `/dash/projects/{project}/forwarding/rules/{id}` | `delete_forwarding_rule` | Delete a forwarding rule |
| `PATCH` | `/dash/projects/{project}/forwarding/rules/{id}` | `update_forwarding_rule` | Turn a forwarding rule on or off |

## segments

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/segments` | `list_segments` | List segments |
| `POST` | `/dash/projects/{project}/segments` | `create_segment` | Create a segment |
| `GET` | `/dash/projects/{project}/segments/{id}` | `get_segment` | Retrieve a segment |
| `DELETE` | `/dash/projects/{project}/segments/{id}` | `delete_segment` | Delete a segment |
| `PATCH` | `/dash/projects/{project}/segments/{id}` | `update_segment` | Update a segment |
| `GET` | `/dash/projects/{project}/segments/{id}/contacts` | `list_segment_contacts` | List a segment's contacts |
| `GET` | `/dash/projects/{project}/segments/{id}/count` | `count_segment` | Count a segment's contacts |

## templates

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/templates` | `list_templates` | List templates |
| `POST` | `/dash/projects/{project}/templates` | `create_template` | Create a template |
| `GET` | `/dash/projects/{project}/templates/{id}` | `get_template` | Retrieve a template |
| `DELETE` | `/dash/projects/{project}/templates/{id}` | `delete_template` | Delete a template |
| `PATCH` | `/dash/projects/{project}/templates/{id}` | `update_template` | Update a template |
| `POST` | `/dash/projects/{project}/templates/{id}/check` | `check_template` | Check a template |
| `POST` | `/dash/projects/{project}/templates/{id}/duplicate` | `duplicate_template` | Duplicate a template |
| `POST` | `/dash/projects/{project}/templates/{id}/publish` | `publish_template` | Publish a template |

## topics

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/topics` | `list_topics` | List topics |
| `POST` | `/dash/projects/{project}/topics` | `create_topic` | Create a topic |
| `GET` | `/dash/projects/{project}/topics/{id}` | `get_topic` | Retrieve a topic |
| `DELETE` | `/dash/projects/{project}/topics/{id}` | `delete_topic` | Delete a topic |
| `PATCH` | `/dash/projects/{project}/topics/{id}` | `update_topic` | Update a topic |

## webhooks

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/webhooks` | `list_webhooks` | List webhooks |
| `POST` | `/dash/projects/{project}/webhooks` | `create_webhook` | Create a webhook |
| `GET` | `/dash/projects/{project}/webhooks/{id}` | `get_webhook` | Retrieve a webhook |
| `DELETE` | `/dash/projects/{project}/webhooks/{id}` | `delete_webhook` | Delete a webhook |
| `PATCH` | `/dash/projects/{project}/webhooks/{id}` | `update_webhook` | Update a webhook |
| `GET` | `/dash/projects/{project}/webhooks/{id}/deliveries` | `list_webhook_deliveries` | List a webhook's deliveries |
| `GET` | `/dash/projects/{project}/webhooks/{id}/deliveries/{delivery_id}` | `get_webhook_delivery` | Retrieve a webhook delivery |
| `POST` | `/dash/projects/{project}/webhooks/{id}/deliveries/{delivery_id}/replay` | `replay_webhook_delivery` | Replay a webhook delivery |
| `POST` | `/dash/projects/{project}/webhooks/{id}/signing-secret/rotate` | `rotate_webhook_signing_secret` | Rotate a webhook's signing secret |
| `POST` | `/dash/projects/{project}/webhooks/{id}/test` | `test_webhook` | Send a test event to a webhook |

## workflows

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/dash/projects/{project}/workflow-runs` | `list_workflow_runs` | List workflow runs |
| `GET` | `/dash/projects/{project}/workflow-runs/{id}` | `get_workflow_run` | Retrieve a workflow run |
| `POST` | `/dash/projects/{project}/workflow-runs/{id}/cancel` | `cancel_workflow_run` | Cancel a workflow run |
| `GET` | `/dash/projects/{project}/workflows` | `list_workflows` | List workflows |
| `POST` | `/dash/projects/{project}/workflows` | `create_workflow` | Create a workflow |
| `GET` | `/dash/projects/{project}/workflows/schema` | `get_workflow_schema` | Get the workflow definition schema |
| `GET` | `/dash/projects/{project}/workflows/{id}` | `get_workflow` | Retrieve a workflow |
| `DELETE` | `/dash/projects/{project}/workflows/{id}` | `delete_workflow` | Delete a workflow |
| `PATCH` | `/dash/projects/{project}/workflows/{id}` | `update_workflow` | Update a workflow's draft |
| `POST` | `/dash/projects/{project}/workflows/{id}/cancel-runs` | `cancel_workflow_runs` | Cancel every run of a workflow |
| `POST` | `/dash/projects/{project}/workflows/{id}/duplicate` | `duplicate_workflow` | Duplicate a workflow |
| `POST` | `/dash/projects/{project}/workflows/{id}/pause` | `pause_workflow` | Pause a workflow |
| `POST` | `/dash/projects/{project}/workflows/{id}/publish` | `publish_workflow` | Publish a workflow |
| `POST` | `/dash/projects/{project}/workflows/{id}/resume` | `resume_workflow` | Resume a workflow |
| `POST` | `/dash/projects/{project}/workflows/{id}/runs` | `start_workflow_run` | Start a run |
| `POST` | `/dash/projects/{project}/workflows/{id}/signing-secret/rotate` | `rotate_workflow_signing_secret` | Rotate a workflow's signing secret |
| `GET` | `/dash/projects/{project}/workflows/{id}/versions` | `list_workflow_versions` | List a workflow's versions |
| `GET` | `/dash/projects/{project}/workflows/{id}/versions/{version}` | `get_workflow_version` | Retrieve a workflow version |

Source evidence: [API contracts and SDKs](source-map.md#s11-developer-contracts).

[Reference index](README.md) · [Developer guide](../developer/README.md)
