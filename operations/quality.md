# Engineering quality and verification

The repository includes protocol tests, database integration tests, generated-contract checks, SDK parity tests, browser flows, fault injection, and operational demos. These artifacts give a technical reviewer concrete ways to reproduce behavior instead of relying only on feature descriptions.

## Verification layers

| Layer | Coverage area | Source artifacts |
|---|---|---|
| Unit and property tests | Parsers, classification, retry schedules, tokens, templates, rules and state transitions | Rust crate tests and property suites |
| Golden fixtures | SMTP classification, DSN/ARF interpretation and MIME output | Snapshot tests and protocol fixtures |
| Database integration | Claims, fencing, scope, concurrent quotas, events and state changes | Crate integration suites using real Postgres and the connection pooler |
| Storage and cache integration | Object persistence, retries, cache degradation and fallbacks | Blob, queue, sending and cache suites |
| SMTP simulation | Acceptance, deferral, greylisting, rejection, disconnects, TLS and asynchronous feedback | Scriptable `smtp-sim` fleet |
| Relay fakes | SES and SQS answers, refusals, timeouts and feedback events, without an AWS account; a property-tested route resolver and a local LocalStack demo | In-process HTTP fakes in `crates/exx-ses/tests`, `crates/exx-mta/tests/route.rs`, `moon run root:demo-relay` |
| SDK contracts | Resend-client behavior, generated response shapes, native SDK parity, webhook verification | `tests/e2e`, `sdks/*`, shared fixtures |
| Browser flows | Dashboard and staff authentication, resource changes, audience, campaigns and workflows | Application Playwright suites |
| Fuzzing | SMTP, MIME, feedback, SES event, DNS, report, token, template and rule input | `fuzz` targets and CI tasks |
| Failure drills | Crashes, dependency faults, lease recovery and pressure | Failpoints, Toxiproxy, chaos scripts and demos |
| Repository gates | Layering, contracts, specs, links, design tokens, bundles, dependencies and secret scanning | Tooling and CI workflows |

## Deterministic mail environment

The local stack routes synthetic recipients into controlled mail servers. A recipient can select a behavior such as accept, temporary failure, greylist, hard bounce, slow DATA, disconnect, or later complaint. The simulator exposes messages and session records for assertions.

A controlled DNS world supplies null MX, implicit MX, aliases, loops, broken records, DNSSEC-secure policy, DANE success, and DANE failure. Tests can verify protocol decisions without sending arbitrary mail on the Internet.

The SDK contract environment checks real responses against the OpenAPI document. Shared fixtures tie native SDK operation coverage to the server contract. Webhook verification tests include the signing vectors and an actual test-environment delivery.

## Configured gates

| Gate | Configured minimum or rule | Interpretation |
|---|---|---|
| Engine Rust coverage | 100% line threshold for the designated engine crate set, which includes `exx-ses` | A configured requirement checked by the coverage tooling |
| Other Rust coverage | 95% line threshold | Subject to the source tool's explicit exclusion policy |
| TypeScript and handwritten SDK facades | 95% line threshold | Generated code follows generation/parity checks |
| Generated clients and contracts | No unexpected generation diff | Source handlers, schemas and clients must agree |
| Dependency layering | Only allowed crate dependency directions | Prevents new cycles across architectural boundaries |
| Customer/staff bundles | Protected bundle separation | Detects unintended operator route references in customer output |

Coverage thresholds describe what the repository enforces. They do not by themselves show the result of a particular revision. Performance budgets and load-test commands likewise identify a verification method rather than a measured production capacity.

## Buyer verification sequence

A technical review can start with the [source map](../reference/source-map.md) and the [handover demonstration](../buyer/README.md#technical-demonstration). The source repository's documented commands start a separate local stack and run the selected suites.

The reviewer should retain the exact revision, command, environment, output, and pass/fail result for each run. A send demonstration should include a successful recipient and a failure path. A recovery demonstration should interrupt work at a boundary where the queue must reclaim it.

The documentation review for this briefing checks source references, generated route inventories, internal links, and Mermaid structure. Product tests, current CI results, live infrastructure, commercial metrics, and performance measurements require their own evidence during diligence.

Implementation evidence: [tests and tooling](../reference/source-map.md#s18-engineering-verification), [recovery](../reference/source-map.md#s13-operations-and-recovery), and [contracts](../reference/source-map.md#s11-developer-contracts).
