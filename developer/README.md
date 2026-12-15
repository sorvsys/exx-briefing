# Developer interfaces

Applications integrate through the public HTTP API, authenticated SMTP, language SDKs, or the hosted MCP endpoint. The HTTP API and generated OpenAPI documents define the resource contracts. Each interface retains the project's authorization and sending restrictions.

## HTTP API

The public API uses a bearer API key. Keys belong to a project and carry either sending or full access. A sending key can also restrict the sender domain and bind a traffic stream. Key creation reveals the secret once; storage keeps a keyed digest.

The API exposes email sending and receiving, domains and sending regions, keys, webhooks, templates, contacts, properties, segments, topics, broadcasts, application events, workflows, suppressions, and delivery metrics. [The public catalog](../reference/api-catalog.md) lists every method, route, operation ID, and summary in the inspected contract.

The dashboard and operator APIs have separate contracts and authentication. The [dashboard catalog](../reference/dashboard-api.md) includes session-based resource access and account management. The [operator catalog](../reference/operator-api.md) covers staff authentication, review, infrastructure, and controls.

### Illustrative send

The following request uses example identities and the API URL configured for a deployment:

```http
POST /emails
Authorization: Bearer <project-api-key>
Content-Type: application/json
Idempotency-Key: order-receipt-4821

{
  "from": "Receipts <receipts@example.com>",
  "to": ["customer@example.net"],
  "subject": "Your receipt",
  "html": "<p>Thank you for your order.</p>",
  "text": "Thank you for your order."
}
```

The sender must be authorized for a verified project domain or the restricted sandbox sender. A successful response supplies an email ID. Delivery status, attempts, and transcripts are read through the email endpoints; events provide asynchronous notification.

Each attempt carries a `transport`: `exx` when the platform's own MTA delivered it, `relay` when it was handed to the SES relay. A relay attempt's transcript has `kind: "relay"` and lists the handoff and the relay's events instead of an SMTP conversation. Clients should treat an unknown `transport` value as informational, and match feedback on the email `id`, because the relay may replace `Message-ID`.

### Request behavior

| Concern | Contract behavior | Integration consequence |
|---|---|---|
| Idempotency | Supported mutating routes bind a key to method, path, request body, and authenticated scope under a TTL | Retry the same operation with the same body and key |
| Concurrent replay | An active matching claim receives a conflict response | Retry after the first request can finish |
| Changed keyed body | Reusing a key for different content is refused | Assign a new key for a new action |
| Rate and quota | Request limits and sending budgets are separate | Respect retry headers and distinguish exhaustion from temporary rate limits |
| Pagination | Resource lists use bounded cursor pagination | Continue with the returned cursor instead of assuming one complete page |
| Errors | Structured names, HTTP status, and request correlation identify failures | Preserve the error name and request ID in support logs |
| Batch sending | Requests are prepared before a shared acceptance commit | A validation failure can refuse the batch without partially accepted message rows |
| Unknown fields | Every create and update refuses a field it does not know with a `400` naming the field | Send only documented keys; a typo fails instead of saving the wrong thing |
| Sending region | `region` on `POST /domains` and `PATCH /domains/{id}`; `GET /regions` lists each region and whether it is open | A closed region answers `422 exx_region_unavailable`; a code that is not a sending region answers `invalid_region` |

## SDKs

| Language | Package or module identity in source | Implementation |
|---|---|---|
| TypeScript | `@exx.sh/sdk` | Hey API client plus handwritten facade; React Email rendering and SMTP helper |
| Python | `exx-sh`, imported as `exx` | Generated client plus synchronous/asynchronous facade and SMTP helper |
| Go | `github.com/sorvsys/exx-go` | Generated models/client plus resource methods and SMTP helper |
| Rust | `exx-sh` | Generated client plus facade and optional SMTP feature |

The SDKs include resource methods, error handling, replay-aware retries, and Standard Webhooks verification. Tests check resource parity against operation IDs and shared response fixtures. These package identities describe the code and release configuration; registry ownership belongs in the buyer's transfer inventory.

Generated code follows the OpenAPI document. Handwritten facades provide language conventions and stable convenience methods. The contract suites use real API responses and webhook deliveries in the local test environment.

## SMTP submission

Submission supports port 587 with STARTTLS and port 465 with implicit TLS. Authentication uses an API key as the password. Credentials are never accepted on a plaintext session.

The submission parser preserves supported content and attachments, determines envelope recipients, and applies the shared sender-domain and quota gates. The pipeline assigns its own message identity. SMTP submission does not render an API-stored template reference; clients submit the rendered message.

## Compatibility scope

Resend clients can use the shared HTTP resources by configuring the API base URL and key. Compatibility is backed by contract tests for Resend SDKs and the project's own SDKs. Supported request and response shapes, signatures, and error mappings are described in the source API contract.

exx.sh adds transcripts, attempt details and transports, sending regions, suppressions, provider metrics, address verification, dynamic selection, workflow resources, and operational controls. These extensions do not imply compatibility with every Resend product. In particular, exx.sh workflows use `/workflows` and their own definition schema. Domain regions follow exx.sh's list rather than Resend's: a Resend region such as `eu-west-1` is accepted only while that region is open on exx.sh, and Singapore (`ap-southeast-1`) is the default when `region` is left out. Headers starting with `X-SES-` are refused on an API send and removed from SMTP submissions.

## Hosted MCP

The `/mcp` endpoint uses stateless Streamable HTTP with API-key authentication on every request. A reviewed catalog derives tools from public operation IDs and their schemas. Credential-creation, secret-rotation, and legacy audience operations are excluded where the MCP policy specifies.

A tool call builds an HTTP request and runs it through the same resource router in-process. That reuses authentication, validation, rate limits, quotas, audit, and request logging. A sending-only key can list and call only the permitted send tools.

Destructive and selected bulk actions require an explicit top-level `confirm: true`. The server treats that flag as client intent. Results redact configured secrets and signed links, label customer and remote content as untrusted, and bound output size.

The customer controls the AI client that receives results. The endpoint does not autonomously interpret mail content as instructions or grant broader authority than the key carries.

Implementation evidence: [API and SDK contracts](../reference/source-map.md#s11-developer-contracts), [MCP policy and dispatch](../reference/source-map.md#s16-hosted-mcp), and [authorization](../reference/source-map.md#s15-security-and-tenancy).
