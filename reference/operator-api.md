# Operator API catalog

Staff sessions, network access policy, and required second-factor checks protect operator resources. Authentication and factor-enrollment routes implement the entry boundary. These routes are separate from the customer dashboard and public bearer-key API.

This inventory contains **62 operations across 59 paths**, read from `openapi/admin.json` in the source evidence snapshot. It is a route index; the source contract defines request bodies, schemas, responses, and exact authorization.

## Resource index

| Group | Operations |
|---|---:|
| [audit](#audit) | 1 |
| [auth](#auth) | 11 |
| [bans](#bans) | 2 |
| [delivery](#delivery) | 9 |
| [health](#health) | 1 |
| [ips](#ips) | 6 |
| [keys](#keys) | 3 |
| [orgs](#orgs) | 7 |
| [projects](#projects) | 7 |
| [queues](#queues) | 3 |
| [review](#review) | 6 |
| [tracking](#tracking) | 6 |

## audit

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/audit` | `list_audit` | The audit log, newest first, filtered. |

## auth

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `POST` | `/admin/auth/logout` | `admin_logout` | Ends the session on the server; the console then forgets its token. |
| `POST` | `/admin/auth/magic-link` | `request_admin_link` | Mails a login link to a staff address (answers 202 for any address). |
| `POST` | `/admin/auth/magic-link/exchange` | `exchange_admin_link` | Trades a mailed link's token (once) for a staff session (no second factor yet). A used, expired or unknown link, a dashboard one, and one of an address no longer staff or banned since answer `exx_link_expired` (410). |
| `POST` | `/admin/auth/passkey/login/finish` | `finish_passkey_login` |  |
| `POST` | `/admin/auth/passkey/login/start` | `start_passkey_login` |  |
| `POST` | `/admin/auth/passkey/register/finish` | `finish_passkey_registration` |  |
| `POST` | `/admin/auth/passkey/register/start` | `start_passkey_registration` |  |
| `POST` | `/admin/auth/totp/confirm` | `confirm_totp` | Confirms the enrolled TOTP factor with its first code (and passes the check). |
| `POST` | `/admin/auth/totp/enroll` | `enroll_totp` |  |
| `POST` | `/admin/auth/totp/verify` | `verify_totp` |  |
| `GET` | `/admin/me` | `admin_me` |  |

## bans

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `POST` | `/admin/bans` | `ban` |  |
| `POST` | `/admin/bans/lift` | `unban` |  |

## delivery

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/delivery/regions` | `list_relay_regions` | Every sending region, in the spec's display order, with its relay state: one consistent read of the policy, then the account reads. |
| `PUT` | `/admin/delivery/regions/{region}` | `set_relay_region` | Opens a relay-only region to customers or closes it, audited `relay.region_enable` or `relay.region_disable` with the region and the note (under the relay settings, where the console reads the relay's history). It sets the value asked for: no version is named, as the row's version also moves with its breaker, and a value that already holds writes nothing (`relay_store::change_region_enabled`). A native region is always open (422). |
| `POST` | `/admin/delivery/regions/{region}/breaker/close` | `close_region_breaker` | Closes the account breaker of one sending region, audited `relay.breaker_close` with the note and the region. A closed breaker stays as it is. |
| `GET` | `/admin/delivery/relay/readiness` | `get_relay_readiness` | The relay readiness of an org: its tenants and each live domain's identities, each domain counted in its own sending region (ADR-0069). |
| `PUT` | `/admin/delivery/routes/{scope}/{scope_id}` | `set_delivery_route` | Sets one route row to the body's values (a field left out or `null` inherits), creating it when `expected_version` is `null`. The global row's path is `/admin/delivery/routes/global/global`. |
| `DELETE` | `/admin/delivery/routes/{scope}/{scope_id}` | `delete_delivery_route` | Deletes an org or pool row (its fields then inherit), audited `delivery_route.delete`; the global and stream rows are changed, never deleted (422). |
| `GET` | `/admin/delivery/routing` | `get_delivery_routing` | The routing policy, read in one consistent snapshot. |
| `POST` | `/admin/delivery/routing/breaker/close` | `close_relay_breaker` | Closes the account breaker of the relay's single-stack region, audited `relay.breaker_close` with the note and the region. A closed breaker stays as it is. Kept for scripts and runbooks: `POST /admin/delivery/regions/{region}/breaker/close` closes any region's. |
| `PUT` | `/admin/delivery/routing/settings` | `set_relay_settings` | Turns the relay (`ses_enabled`) or relayed forwards on or off, both in one transaction when both are given. A value that already holds writes nothing. |

## health

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/health` | `list_health` | The last pass of the scheduler's health checks, failures first. |

## ips

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/ips/{ip}` | `get_ip` |  |
| `POST` | `/admin/ips/{ip}/quarantine` | `quarantine_ip` | Takes an IP out of sending (its pool's other IPs carry the traffic). |
| `POST` | `/admin/ips/{ip}/rejoin` | `rejoin_ip` | Takes a quarantined IP back, on the `rejoin` warmup. |
| `POST` | `/admin/ips/{ip}/warmup` | `warm_ip` | Puts an active or warming IP on a warmup schedule from today. |
| `GET` | `/admin/pools` | `list_pools` | The IP pools and their addresses. |
| `GET` | `/admin/throttle` | `list_limits` | Every learned (IP, site) limit, by IP then site. |

## keys

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/keys` | `list_page_keys` | Every page key by purpose and kid. |
| `POST` | `/admin/keys/{purpose}/rotate` | `rotate_page_key` | Rotates the key of a purpose (`pages` or `tracking`). |
| `POST` | `/admin/keys/{purpose}/{kid}/compromise` | `compromise_page_key` | Marks a key compromised. |

## orgs

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/orgs` | `find_orgs` | Orgs matching `q` (newest first, at most 50); every org without `q`. |
| `GET` | `/admin/orgs/{id}` | `get_org` | What a customer sees of their org, read-only (impersonation is GET only), audited `impersonate.read`. |
| `GET` | `/admin/orgs/{id}/enterprise` | `get_org_enterprise` | An org's enterprise limits and plan. |
| `PUT` | `/admin/orgs/{id}/enterprise` | `set_org_enterprise` | Sets an org's own limits and price; an org already on the plan gets them at once. Audited `enterprise.limits`. |
| `DELETE` | `/admin/orgs/{id}/enterprise` | `remove_org_enterprise` | Removes an org's own limits; an org on the plan goes back to free. Its private Polar product stays in Polar (subscriptions are cancelled in Polar). Audited `enterprise.remove`. |
| `POST` | `/admin/orgs/{id}/enterprise/apply` | `apply_org_enterprise` | Puts the org on the enterprise plan now, without a Polar checkout (an invoiced deal or a trial). Needs its limits first. Audited `enterprise.apply`. |
| `POST` | `/admin/orgs/{id}/enterprise/checkout` | `checkout_org_enterprise` | A hosted checkout of the org's private Polar product at its price (created the first time, repriced when the price changed), for the org's Polar customer (made with its first verified owner's email when Polar has none): the link to send the customer. Paying puts the org on the enterprise plan. Audited `enterprise.checkout`. |

## projects

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/compliance` | `list_compliance` | Every project with recipients in the window, worst first (pause, warn, ok, then those too few to judge; within each by bounce and complaint rate). |
| `GET` | `/admin/inbound` | `inbound_abuse` | Received mail per window: the projects receiving the most, their quarantines and forwards, the spam score distribution, the review queue's held received mail. |
| `GET` | `/admin/projects/{id}` | `get_project` |  |
| `POST` | `/admin/projects/{id}/pause` | `pause_project` | Pauses a project by hand (reason shown to its owners' API calls). |
| `POST` | `/admin/projects/{id}/receiving` | `set_project_receiving` | Turns a project's receiving off or on, with a reason: off, its addresses and domains refuse mail at RCPT (`550 5.1.1`) from the next delivery on; mail already received stays, and its forwards and workflows go on. |
| `POST` | `/admin/projects/{id}/unpause` | `unpause_project` |  |
| `GET` | `/admin/workflows` | `workflow_volume` | Workflow runs per window: the projects whose workflows send the most, their runs started, completed, failed and canceled, failed webhook deliveries, and the starts the workflows put off or refused. |

## queues

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/dlq` | `list_dead_letters` | Dead letters, newest first. |
| `POST` | `/admin/dlq/{job}/replay` | `replay_dead_letter` | Queues a dead job again (its claim count starts over). |
| `GET` | `/admin/queues` | `list_queues` | Every pool's queue (pools without jobs too). |

## review

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/broadcasts/{id}` | `get_broadcast_review` | A broadcast with its variants rendered, its org's age and history, its review signals. |
| `GET` | `/admin/list-quality` | `list_quality` | Every project with a broadcast or an import in the window, its rates and flags. |
| `GET` | `/admin/review` | `list_review` | The review queue (`?state=open` by default), oldest first, at most 200. |
| `POST` | `/admin/review/{id}/approve` | `approve_review` | Approves: a limited signup goes back to normal, a held message or broadcast is released, an auto-paused project resumes, held received mail is released (its `email.received` goes out). |
| `POST` | `/admin/review/{id}/ban` | `ban_review` | Refuses: a risky signup's org is banned (a held broadcast's too, its broadcasts canceled), a held message is canceled, an auto-paused project is banned, held received mail is deleted (the email, its parts and attachments, its blocked event and its raw message; nobody is banned). |
| `POST` | `/admin/review/{id}/reject` | `reject_review` | Rejects a held broadcast (ADR-0055): it is canceled (`review_rejected`), its org is not banned. Only broadcast items can be rejected. |

## tracking

| Method | Path | Operation ID | Summary |
|---|---|---|---|
| `GET` | `/admin/hostnames` | `list_hostnames` | The tracking hostnames, newest first, at most 200 (`?status=failed`: the ones to act on). |
| `DELETE` | `/admin/hostnames/{id}` | `delete_hostname` | Removes a hostname: its domain's tracking subdomain is cleared (links use the shared host again) and the scheduler removes it at Cloudflare. |
| `POST` | `/admin/hostnames/{id}/retry` | `retry_hostname` | Makes a failed hostname again: it goes at Cloudflare and a new one is `pending` (the scheduler's next poll makes it). Only a `failed` one (409 otherwise). |
| `GET` | `/admin/link-sets` | `list_link_sets` | The link sets with a URL containing `url`, last used first, at most 50. |
| `POST` | `/admin/link-sets/{id}/tracking` | `set_link_set_tracking` | Turns one link set off (its links answer "This link is turned off") or back on. |
| `POST` | `/admin/orgs/{id}/tracking` | `set_org_tracking` | Turns every tracked link of an org off (they answer "This link is turned off") or back on. |

Source evidence: [API contracts and SDKs](source-map.md#s11-developer-contracts).

[Reference index](README.md) · [Developer guide](../developer/README.md)
