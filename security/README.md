# Security and tenant isolation

exx.sh separates customer applications, dashboard members, recipients, and platform staff into distinct trust boundaries. Authentication identifies the caller, permissions limit actions, and project scope restricts the resources those actions can reach.

## Identity and authorization

Dashboard sign-in supports single-use email links and configured GitHub or Google OAuth. Magic-link confirmation uses an explicit confirmation request so a mail scanner opening the URL does not consume the token. OAuth uses state, PKCE, and verified identity information.

Session storage keeps token hashes. Cookies are host-only, HttpOnly, and secure in the production configuration. Dashboard writes require a CSRF token, and credentialed cross-origin access is restricted to the configured dashboard origin. Members can inspect sessions and revoke other dashboard sessions.

| Organization role | Main access boundary |
|---|---|
| Owner | Organization control, ownership, administration, audience and account permissions |
| Admin | Management and operating permissions within the organization, subject to owner-only changes |
| Developer | Integration and sending resources, domains, keys, templates, audience and debugging access |
| Support | Delivery investigation, suppressions and permitted audience work |
| Billing | Plan and invoice-related access |
| Viewer | Permitted read-only views, with personal audience data restricted |

Routes map to fixed permission sets. Role tests exercise protected routes across roles. Contact details, request origin information, and audit data have narrower permissions than general list counts.

API keys belong to projects. The key secret is shown once and stored as an HMAC-SHA256 digest under a server pepper. Sending-only keys can restrict domains and streams; revocation prevents further authenticated use.

## Staff access

The operator console has its own frontend bundle, generated client, session purpose, and routes. Staff access requires the staff flag, the configured network boundary, and a checked second factor. Passkeys are primary, with TOTP as a supported fallback.

The staff session is a bearer token, not a cookie. A mailed sign-in link opens the console, which trades the single-use token for a session and keeps it in per-tab storage. Every staff route reads only the `Authorization` header, so there is no ambient credential to forge across sites. The staff API runs as its own `staff` role; in the cluster it listens on its pod's loopback address, reachable only through a private-network proxy in the same pod, and the public API no longer opens the staff port.

Second-factor challenges, session age, factor freshness, failure limits, and audit records constrain staff access. Dashboard and staff sessions do not authenticate each other's purpose. Read-only staff impersonation is audited and visible through the customer's audit model.

## Tenant boundaries

API extraction resolves authenticated project scope before resource work. Repositories take explicit project or organization scope arguments. Queries bind resources to that scope instead of trusting an identifier supplied by the caller.

Audience foreign keys include project identity, which prevents cross-project memberships and preferences. Receiving child records bind to their project and email. Isolation tests submit foreign resource IDs across API areas to check these boundaries.

The public API, dashboard resource routes, and MCP tools reuse the same domain handlers. MCP dispatch reauthenticates the API key, so its tool catalog is not a separate authority that can bypass revocation or domain restrictions.

## Content and outbound network protection

Attachments, webhook destinations, and checked links pass through a guarded outbound HTTP layer. The guard validates destination addresses, pins resolution, refuses private and special-use addresses under production policy, and bounds size, time, and redirect behavior.

MIME, SMTP, DNS, report, template, and workflow parsers have explicit limits. Attachment scanning can reject infected content or quarantine a message without a verdict. Received authentication results come from the platform's evaluation rather than a sender-provided header.

HTML mail, template variables, and filenames remain untrusted content. Template substitution escapes HTML text and quoted attributes but cannot make arbitrary script, CSS, or URL contexts safe. Downloads use attachment disposition, restrictive content policy, and a passive-type allowlist.

The dashboard, website and docs send security headers: HTTPS only, no framing by other sites, and a content security policy. Recipient pages use purpose-bound signed tokens and do not run customer scripts. Tracking redirects select stored links and apply tenant checks and kill switches. The hostname mapping binds custom tracking hosts to the owning project.

## Secrets and cryptography

DKIM private keys and selected signing material use envelope encryption with key-version metadata. Hosted-page and tracking keys have explicit lifecycle states. Routine rotation preserves verification of existing tokens; compromise state restricts what an old token can authorize.

When the SES relay is on, each sending domain's DKIM private key is also held by AWS, in that domain's sending region only, and AWS processes the content and recipients of relayed mail. The public legal pages list AWS as a subprocessor for this reason.

Downloads use scoped, expiring signatures. Export authorization also checks the named member's current organization access. Secret-bearing API responses and signed links are redacted from MCP output according to policy.

Runtime configuration supports secret files, and deployment material scopes secrets by role. The SES relay uses separate AWS identities: a send-only user for the mail pods, a control-plane user for the scheduler, and a provisioning user kept in an operator shell. Each IAM policy names its regions explicitly. Production boot checks reject selected development overrides. The briefing contains no runtime secret values, environment files, customer data, or infrastructure credentials.

## Abuse and privacy controls

Verified sender domains, sandbox restrictions, account risk signals, sending ramps, content checks, review holds, and bounce/complaint monitoring limit abuse. The system can pause a project, quarantine an IP, revoke keys, or ban a supported subject with an audit trail.

Contact erasure immediately hides the identity and queues removal of its personal data. Consent history, suppression state, activity, sent mail, received mail, and account audit have distinct retention purposes. [The retention chapter](../operations/billing-and-retention.md#retention-policy) records their configured windows.

Telemetry scrubbing removes credential headers, cookies, bodies, and selected content fields, and redacts address local parts. SMTP transcripts omit body payload and authentication arguments. These controls describe implementation behavior; a buyer's compliance review also depends on its policies, contracts, and actual operating practices.

Implementation evidence: [security and tenancy](../reference/source-map.md#s15-security-and-tenancy), [relay credentials](../reference/source-map.md#s20-delivery-routing-and-ses-relay), [MCP](../reference/source-map.md#s16-hosted-mcp), [receiving](../reference/source-map.md#s06-receiving-and-forwarding), and [retention](../reference/source-map.md#s14-billing-and-retention).
