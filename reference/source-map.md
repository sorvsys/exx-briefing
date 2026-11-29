# Source evidence register

This register identifies implementation, schema, policy, and test artifacts behind the briefing. Paths are relative to the exx.sh source repository supplied for technical review. They are evidence references, not links to files copied into this documentation repository.

## Evidence snapshot

The file snapshot was inspected on **30 November 2026 (Asia/Dhaka)**. The source baseline commit is recorded solely for provenance:

`39198a0f819cc93f79b3b017612152b0af1f4cad`

The register refers to the working-file contents inspected for this briefing. It does not assume every inspected file is identical to the baseline commit. Each file has a SHA-256 fingerprint, so a reviewer with source access can identify the exact evidence bytes.

Implementation and runtime wiring support capability descriptions. Tests identify reproducible assertions and verification methods. Policy values come from the specification files loaded by the software. The older supplied PDF served as background; current source files determine this briefing.

A listed test is evidence of the implemented verification path, not a claim that a fresh test run or a live deployment check was performed for this briefing.

## S01 Runtime and process wiring

Role composition, application dependencies, and supervised entry points.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx/src/engine.rs:242` | Implementation | `30740a351e04f55b979293e963ecd11a76cf056abd8f29cace1a1b0636eec7d2` |
| `crates/exx/src/main.rs:1` | Implementation | `9a2c81105b27b48ae0b74c31e9f6f96b77359423d769c4a8f91fbb90e7199d42` |
| `crates/exx-api/src/lib.rs:778` | Implementation | `389f9e85006e91d59bbafa112b78f5103647538e6545b646ad65a84adface181` |
| `tools/layers.toml:15` | Configuration or tooling | `0255aba49d9e9ad0ee603f2c75227057cb0af30ffadff56533b72bbfea933c12` |

## S02 Product surfaces

Application frameworks, route surfaces, shared UI, and generated client boundaries.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `apps/web/package.json:1` | Configuration or tooling | `03c6471f8911ff37f0959629ed2062ef250c9ede3ea84764a9ed0f3a185df28a` |
| `apps/admin/package.json:1` | Configuration or tooling | `70c8e7f83ebf8d44e6055730e8d73023a2f04fc1c926f422bc60773d92d701cc` |
| `apps/marketing/package.json:1` | Configuration or tooling | `afa28fc731667e9ab271cf0323eb6efeead5610882d6b8af58ee3ab611246aca` |
| `apps/docs/package.json:1` | Configuration or tooling | `f7ec25aab996c1fefa8db34a656bfd13916a918a7ef7acbdb957a7735b668fb4` |
| `packages/api-client/src/index.ts:1` | Implementation | `45c07c9eaa9757c144ff8cf0dae07d2134f85ca456de95d960d3f938053f7110` |
| `packages/ui/package.json:1` | Configuration or tooling | `1271813f482f5f219f44fc25bf8009ea3edcf70c3083e7668e587bc90e67b268` |

## S03 Send acceptance

Durable send acceptance, templates, quota accounting, batch hooks, and idempotency.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-send/src/lib.rs:493` | Implementation | `3478880ee054c2e7d690375219b7f46d83798abd14adc672f4442fb9850e61b1` |
| `crates/exx-send/src/batch.rs:16` | Implementation | `c61ca0bd97b68aa17af44b7fe11bd3954b352f2bc38b4ab8f0816436d52e6e66` |
| `crates/exx-send/src/quota.rs:193` | Implementation | `5af1d880762e440da6383449de7c95ed1da57533fb7ba315a6ffab5527896483` |
| `crates/exx-send/src/idempotency.rs:1` | Implementation | `ddf8833a83be2b4ff96290ef497e77785089f846e4bb6d55e6ec1b43ba3a8430` |
| `crates/exx-send/src/compose.rs:1` | Implementation | `ff713533a553f22fb26c6d65988d58b538dec74f530e2ee3f5c0adbf449eabec` |
| `crates/exx-send/tests/accept.rs:1` | Test or fixture | `ffe840e6769132bbafb88a6902ace4076f5e0fa254d2ad6866104c87744b8fd8` |

## S04 Delivery engine

Routing, source-IP selection, TLS policy, recipient outcomes, retries, throttling, and transcripts.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-mta/src/deliver.rs:1` | Implementation | `7fc33b7098e020389a1a2af4661a7ab6157c121ce5dccb6e71653f56e12f8c73` |
| `crates/exx-mta/src/outcome.rs:1` | Implementation | `3e2bc0224c67f6f3b51db0312b3276533971b03ee5d9864d18253554c60b43c9` |
| `crates/exx-mta/src/select.rs:1` | Implementation | `a96708b883f2079a5ed93597b8f9c69ac4045d62af2f3bc35bf7e2ba24c72f92` |
| `crates/exx-mta/src/throttle.rs:1` | Implementation | `b033b1dbdf48c3ec316adedb42e3e2474a1c24903a05129ef46dcd01308b011f` |
| `crates/exx-mta/src/warmup.rs:1` | Implementation | `457d75eb398cceb2b2adbb5127d7b8a8934f460d1b5b18bc5e820e0000c91c6e` |
| `crates/exx-smtp-client/src/lib.rs:1` | Implementation | `8a8d98c34dbe936b3762808269d1844fed587b9911fa8dd148350806bcaf4121` |
| `docs/architecture/engine/delivery.md:254` | Documentation or license | `613155481bccb2fdd57083f194a28a83cb510220396b1d8c417c4072718ac6f0` |

## S05 Queue and events

Job leases, fenced writes, outbox fan-out, event payloads, signatures, feedback and webhook delivery.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-queue/src/jobs.rs:192` | Implementation | `b39489e6687e3fe9f72338e1f72d07ae94a7a5b07e2eef375e4bebb40b39da7c` |
| `crates/exx-queue/src/outbox.rs:1` | Implementation | `6b8f07ec86a365f7fad90e87822d9377349756bf9b7d3ca8c5472d8f2c274b7a` |
| `crates/exx-queue/src/feedback.rs:1` | Implementation | `e9decd294e3c6a529cd6c33d064cbd693e3a6303d9e5265fc0079425e177c909` |
| `crates/exx-events/src/fanout.rs:1` | Implementation | `6a6ec68a7aef2fe372c2f85089b5dbc7315a40ada5f0b535f4dde96d8bed8416` |
| `crates/exx-events/src/delivery.rs:1` | Implementation | `c121f34e38f79eaf8ea365ffb9cce9574996401f1fb11f552b2bab0b96b1a7b9` |
| `crates/exx-events/src/signing.rs:1` | Implementation | `9cb4abaa9b2a0ff159b8c69c032d8dd3b567f4ef6a7c7e71fa931783add69104` |
| `docs/specs/webhook-events.schema.json:1` | Policy or schema | `56e638ee87a766224dbb92f89bfa3dcb8a4147a6aa22f11a4bacbafd13bd20d9` |
| `docs/specs/webhooks.toml:1` | Policy or schema | `f85fcb108892fcebb15055acdc27990493bfd6b93fc7f58176824231377defa1` |

## S06 Receiving and forwarding

Inbound routing, bounded parsing, authentication, durable storage, quarantine and forwarding.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-inbound/src/receiving/mod.rs:26` | Implementation | `1d6bc3a70764de3be27d078dd61fc883b19729afc3c3dffd641e2fb4496ec76e` |
| `crates/exx-inbound/src/receiving/store.rs:1` | Implementation | `c8e6956f0c92ad9970ca6c5bb75bef352656ee86313d26480d2467305441a050` |
| `crates/exx-inbound/src/receiving/auth.rs:1` | Implementation | `cd21bcf031fe197c15656974093fc2e1a4a0b39d1663aa5ee3105b8042a40725` |
| `crates/exx-inbound/src/route.rs:1` | Implementation | `272424cda359cbc5d79d1ea11f2af9e19e9bd7be80be2401cb2d50531f1b4bdc` |
| `crates/exx-inbound/src/forwarding/worker.rs:1` | Implementation | `3d678b562097da50f6a781c91740e0a69ba8b0ea83fc2009f2e57297103fd839` |
| `crates/exx-inbound/src/forwarding/message.rs:1` | Implementation | `71e342f1698646262df15c864bf255eff5c29aa82d0a76204c8dbcaa7a34ee25` |
| `crates/exx-api/src/receiving.rs:1` | Implementation | `d07c59683d07d4ef39ad5978f570c18ad16ab91b97cc827b2855fcf104bcfcda` |
| `crates/exx-api/tests/receiving.rs:1` | Test or fixture | `06e83f9d38de0a7b5ee92ddb150cb89d0b12ec7247f3e711059e2a2b22d6fd34` |
| `crates/exx-send/src/forward.rs:1` | Implementation | `3ce2bcf571e3f5c9734209e3de482c60166f74081c505baf21699164f1f61332` |

## S07 Audience and consent

Contact identity, property types, segment rules, topic preferences, consent, application events and erasure.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-audience/src/contacts.rs:1` | Implementation | `8340468e651233574aa62dd4ebf2727965517ac95e3c67d96aec55347b7a82e5` |
| `crates/exx-audience/src/rules.rs:1` | Implementation | `cad98c897a13e223c926973c980a94e187ebbc8f7232a5f329ecf9f34ed8cbcd` |
| `crates/exx-audience/src/segments.rs:1` | Implementation | `c52451bed7643e6f22f82cf0021833dde462eb0a375e7c8fc4337f5c64b22ce2` |
| `crates/exx-audience/src/topics.rs:1` | Implementation | `7a459597bb0eb0edd39bfc7bfa75c469e430016445012381c8e9cd3f699ed6a7` |
| `crates/exx-audience/src/doi.rs:1` | Implementation | `b8ffb2bb9db33197708814e55b2531be98910f524182f72f7bf2a3c5f3492c3f` |
| `crates/exx-audience/src/events.rs:1` | Implementation | `9564874e061c976a425c063d8f932411b24e2f7198fed8076ca61918e88f664b` |
| `crates/exx-audience/src/erasure.rs:1` | Implementation | `92ab5072b1e2ff8d9eae709bb3cdc1a75db62c34613adf74d74c433d6813f147` |
| `crates/exx-db/migrations/0039_contacts.sql:1` | Schema migration | `452cc39b259e85a3c2c6e3a3a78fb59392fc96c79e02a7056c2ebbb9cb03a032` |

## S08 Broadcasts and tracking

Recipient snapshots, fair chunks, consent rechecks, variants, reports, tracking and redirects.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-broadcast/src/runner.rs:94` | Implementation | `312abe9442d6fed78b6a4bbd721743f25633122eb6ca55a69f1977a0ef4fb51a` |
| `crates/exx-broadcast/src/render.rs:1` | Implementation | `0560044c62cb49d6272d9c88bd5b686248a75a114e86603d0a1c22df65330004` |
| `crates/exx-broadcast/src/options.rs:1` | Implementation | `8e839b4f46b66b2de5b5c8599940a8c2612a57b954b9fbd76b06fb25a6aece51` |
| `crates/exx-broadcast/src/check.rs:1` | Implementation | `ed8dc743a683e16f6f2baab207ec6eeca1634b8658d37aa5e0d0058fe6125e60` |
| `crates/exx-api/src/broadcast_actions.rs:1` | Implementation | `9510478757435abb840619bbfb05afa7703f8b32db413de046217fa8001930e4` |
| `crates/exx-send/src/tracking.rs:1` | Implementation | `c68b10e3bd561b25d6e8d43c83ff218c1ad977f44ac09fd5c23e6e3013c40c47` |
| `crates/exx-api/src/track/hits.rs:1` | Implementation | `be65b2624ae9614833e031ec05bcbf00c79f3595e3f6a9ed78713bceaa79b6fc` |
| `crates/exx-api/src/track/pages.rs:1` | Implementation | `22431b1bfc333c0b964a6e1fb2b70c88f5d7e45c44893940d13537b3bf579013` |

## S09 Automations

Validated publication, version-pinned runs, leased jobs, step effects, event waits, signals and privacy.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-automations/src/definition.rs:1` | Implementation | `b162d112f660a9515b792bdbcadcba8eb087b2ae90260cae15b271121962b6b6` |
| `crates/exx-automations/src/engine.rs:72` | Implementation | `15449180b508242ef1d8159b185a165f51d716ea0563bc8f8be87c7ba5c92f34` |
| `crates/exx-automations/src/store.rs:1` | Implementation | `96ca3d34c761eb8733c1372825bf8284de7b9ef744cb3ea65cdb383827776e7f` |
| `crates/exx-automations/src/runs.rs:1` | Implementation | `675ac873ad458c82883c81d5bbb6ff62a8902a01e4646d54daeac44f2e43ec65` |
| `crates/exx-automations/src/schedule.rs:1` | Implementation | `80ff970ba43fbfcaa883fdbbf6c91067c378c22d3a23d093edd792ef080c91a0` |
| `crates/exx-db/migrations/0074_workflows.sql:1` | Schema migration | `05d42924c8351cef7fc947b4ce83c8ebb4097204b34a4859b692237486a5bde4` |
| `crates/exx-db/migrations/0081_workflow_privacy_and_compatibility.sql:1` | Schema migration | `b351c5e4681810187dc96227a5bf632c1ac7b801952eccb09bbd8d15a27846e7` |
| `docs/specs/workflow.schema.json:1` | Policy or schema | `22014d8fda554c96079f4827f9d017fcaa44b6d77558acd102c2e8d089324661` |

## S10 Data and storage

Tenant and message relationships, received content, object persistence, cache and schema migrations.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-db/src/lib.rs:1` | Implementation | `a054be8f7161b58b8988bc6441f56bea36f93c849f91df4237c241aae210ac31` |
| `crates/exx-blob/src/lib.rs:1` | Implementation | `5abfbe49d0f9fe56413c5ef80b2ce639c585dc8731893ec61859bbad93f483be` |
| `crates/exx-cache/src/lib.rs:1` | Implementation | `8e2304b1ec490e4b037b5858e887eae1f0f8e7c6dc00513ef361a4654485a103` |
| `crates/exx-db/migrations/0001_init.sql:1` | Schema migration | `fc0475fcbc8ec287fa3e1c3b702be749b40800ea593a235fff3ef218a375a642` |
| `crates/exx-db/migrations/0002_engine.sql:1` | Schema migration | `4f150d1a71c05cf2eaf2f8442ddf99202687abb549a65bf8fc48ba324abe9d5f` |
| `crates/exx-db/migrations/0069_received_emails.sql:1` | Schema migration | `8b9d49ab7be7460dc63f5f8272e24c0e97812f86a8c26831964740a3af59c038` |
| `crates/exx-db/migrations/0071_forwarding.sql:1` | Schema migration | `28a74ed228688a00e6baf608cdd3d81432ea6f741f0f81986729b32303b282f1` |
| `docs/architecture/data-model.md:1` | Documentation or license | `52443474ed3d372672177acdc6b63168ccb7689f6d0e6029275de4253d11c664` |

## S11 Developer contracts

Public, dashboard and operator OpenAPI contracts, request extraction, SDK parity and compatibility tests.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `openapi/openapi.json:1` | Generated contract | `838dfd0d16373b83da33c3a1f9e54e2ac8ad8162ba0af063ac67e7340fe785cb` |
| `openapi/dash.json:1` | Generated contract | `8d6eb8644a8350b71a282f9b6404c523284980bc33e3087a163867a229fcc952` |
| `openapi/admin.json:1` | Generated contract | `882c1b3243e2440ed323101841c1757f5ca1ba11035f300a7d163d48bfd15a82` |
| `crates/exx-api/src/extract.rs:1` | Implementation | `5625503229320aa043fa43335e86a2e20e7a6aebabbeca6e283bafa0eda469f8` |
| `sdks/README.md:1` | Documentation or license | `313813455b1322ade5f5fc4e007690c1522befe54b7692681b866449e4cd5424` |
| `sdks/GUIDE.md:1` | Documentation or license | `31978982393f7ac5899720417938cc4ddf811146942968039b57d50a4142c8da` |
| `sdks/testdata/responses.json:1` | Implementation | `9f5c1a2dec65e9f2cf5b44daa499af6242c4585c4f140beba7fc48dc6f4b120c` |
| `tests/e2e/package.json:1` | Configuration or tooling | `0b32ecfd0ac531c5ab5f3b89a8c4f0bcc514e580da729d39515ab766571687c3` |

## S12 Domains and DNS

Domain ownership, independent receiving checks, DNS snapshots, signing-key rotation and records.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-send/src/domains.rs:1` | Implementation | `63448f477378aaceebfb01be087f7603d9607661358154b09c410d59866028e7` |
| `crates/exx-send/src/rotation.rs:1` | Implementation | `065bb514f77d47bf31c6040d2f6def94f06dccb781702bcee12e025107ea9d8f` |
| `crates/exx-send/src/jobs.rs:1` | Implementation | `829ca502996994c1513213bf60ffe81b4a324a70dc8cb3c11e0e82b80969112c` |
| `crates/exx-dns-server/src/zone.rs:1` | Implementation | `576049ce2de7df789332c26c071a46543ca388f8b5b81002507c49fc91b9d28f` |
| `crates/exx-dns-server/src/server.rs:1` | Implementation | `0d409633057920725e50a49c7caea84de79cbceee01b90c9f827022dcefafa7d` |
| `crates/exx-dns-server/src/db.rs:1` | Implementation | `17ffd3f85451a0924588c00f5286a43aacd7ef8cd32ad79fc15da06784d36a11` |
| `docs/specs/dns-records.toml:1` | Policy or schema | `b947a4f6a9b7cdc3a22f2482663690fb9a85821536d71ab22e8846e192c01080` |

## S13 Operations and recovery

Supervision, readiness, drain, leader fencing, reconciliation, pressure, abuse response and reputation.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-runtime/src/supervisor.rs:1` | Implementation | `95f7107f2cbf1ff1fac8378345e242da9a3ad67e7487e9a8f2718d7dde46826d` |
| `crates/exx-runtime/src/health.rs:1` | Implementation | `722a0ff57158a2c021d470f4281a4ef6726b343e8ab937f473d990da15552499` |
| `crates/exx-runtime/src/shutdown.rs:1` | Implementation | `5d73487d372c4145c43421b8242db52394f002012bcec196f22f90d36f5a0095` |
| `crates/exx-queue/src/leader.rs:1` | Implementation | `5089fe9adc07dbc321fcfd4e570b44efda378beba03e943acb8cd8baef36d570` |
| `crates/exx-queue/src/reconcile.rs:1` | Implementation | `9497e782f3481309b837f57e9492947221dd0de2d7dc1a1334e26331f7f01907` |
| `crates/exx-mta/src/pressure.rs:1` | Implementation | `f66600922284f1194222db233a75ed6ff68344caae9748b1df2b5c6d464a235f` |
| `crates/exx-ops/src/reputation.rs:1` | Implementation | `f307e29f1ce01b9915903ded76056bc0feafad0049295d532450fbe690003ffb` |
| `docs/specs/self-heal.toml:1` | Policy or schema | `eb4ee0366ddcba6a8790e8e0cb92147a64a3475a1288a53081db655961284df4` |

## S14 Billing and retention

Local subscription state, metering, usage, retention, privacy jobs and deletion policy.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-billing/src/lib.rs:34` | Implementation | `40f396c3fba08fc00176e532609293ee51149ecf75c51f612fde6176164e8c23` |
| `crates/exx-api/src/dash/billing.rs:1` | Implementation | `88ee355d9fad862a81c7918346b5f11d8976b5256e997967317e36bd0af15b90` |
| `crates/exx-ops/src/privacy.rs:1` | Implementation | `edbcf8750abc7c20d7c2ad5eefb0c8ad368baf70162783e0b5f76760099735da` |
| `docs/specs/pricing.toml:1` | Policy or schema | `3a239b2a9d1ef73bac0afb6d3a549e123ef6982c3324088a25ecfad2607d318f` |
| `docs/specs/retention.toml:1` | Policy or schema | `86b8b91ef72c8a1e23e2849f5368451e9af745524de49b31ba7272e450c95025` |
| `crates/exx-billing/tests/billing.rs:1` | Test or fixture | `d6d53ce2302022e4534626141c5ef12e57117db073e559dc7f7d0016cbff1840` |

## S15 Security and tenancy

Sessions, roles, scoped keys, cryptographic storage, guarded egress, tokens and isolation tests.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-auth/src/sessions.rs:1` | Implementation | `8a46b0119013bfddf3f906c8abbdddea89a7d7a33c1fea8e757c91b87be71e8f` |
| `crates/exx-auth/src/members.rs:1` | Implementation | `a837da84a8cbc18f2d9fb86f940431476d0b81750941ac177953d87136093c87` |
| `crates/exx-auth/src/passkey.rs:1` | Implementation | `04227f1bfe83235ea4c54e3dc472e298821a368332e0e939eb96e88f2f7860ea` |
| `crates/exx-send/src/api_keys.rs:1` | Implementation | `91bad80c81cfa60af47dcdacc183331f8aafa6b51f1d3dfaa1a6091c79af8fcd` |
| `crates/exx-dkim/src/envelope.rs:1` | Implementation | `49557e442527c4a9f0d083ae9f5cf921a375bef5fdc9410b530670fc8fa3eaca` |
| `crates/exx-net/src/lib.rs:1` | Implementation | `55fff3f8e5a1c4e1cf04f7d556e7d61dd014eac0d8c6ea161dec20ee026b2555` |
| `crates/exx-api/tests/isolation.rs:1` | Test or fixture | `a2207c2339329cfa80486d1fdc8d0adabee834c062d797badc0407e44be9e6a7` |
| `crates/exx-api/tests/roles.rs:1` | Test or fixture | `c5b028d149e1cfb924dea739763412b5754328d3c3738eccc6adf7e67c5b7e46` |

## S16 Hosted MCP

Reviewed catalog, same-router dispatch, permissions, confirmation flags and output redaction.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-api/src/mcp/mod.rs:1` | Implementation | `d92b6feeca225d510a9767f3992a031871f525b386ff99f5da109f8fbe511337` |
| `crates/exx-api/src/mcp/catalog.rs:146` | Implementation | `e1b0f3a207fe0da3543dc61af4f0320ee1be016c350cad3200c45ff7e7c342af` |
| `docs/specs/mcp-tools.toml:1` | Policy or schema | `df349ac055d76cba0037a39e78f7cbfabc71f1be20381bfc6823fa63ca423afe` |
| `crates/exx-api/tests/mcp.rs:1` | Test or fixture | `8d7ea642f76d97067d6c1fcd1fee5c700d13dbcba550601c74fb722b1616b0d6` |

## S17 Configuration and deployment

Typed environment configuration, role orchestration, local development and deployment artifacts.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-config/src/lib.rs:1` | Implementation | `3910eea43d66d572eed41c04fd3e8a1112e117007eadef50b48285ccaa2b2452` |
| `docker/exx.Dockerfile:1` | Configuration or tooling | `f9cd88452c84d98b78223e434989e1a4b169a3a393a68bb2ee4c6eeca3ea4151` |
| `docker/compose.yml:1` | Configuration or tooling | `9271831f3d83e3ec604e59072b08056b26e8f32e14b8ce93ad8c5bfb1d8eeed8` |
| `deploy/k8s/base/api.yaml:1` | Configuration or tooling | `3d519d1e404a0c2182c98fbdddc96cc50a69a54b2e2b3d8925e3bb72fde2fb47` |
| `deploy/k8s/base/mail.yaml:1` | Configuration or tooling | `37eed84717d2da83470ddf530803bfccc727d6a955cddec3fb386c2403d1c3b3` |
| `deploy/k8s/base/scheduler.yaml:1` | Configuration or tooling | `30d1e35ab4390b6d1683a41cb9374d990c0125bd2a9491ef48b690241606e84d` |
| `docs/specs/stack.toml:1` | Policy or schema | `adc6dc217e88e1621ac503f7becabdfa2e9abd9b560e4a46816596f91389f883` |
| `moon.yml:1` | Implementation | `d0c0cd10fc02e24437392fd6a9d20be44d75f976a8392176f7a9e4adec92b503` |

## S18 Engineering verification

Test strategy, configured coverage, layer checks, generation and continuous verification tasks.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `docs/architecture/testing.md:1` | Documentation or license | `8859003f8c9ed258843e5abbdf45de7be4ea1b8a439d64160451d32bb77576bd` |
| `tools/coverage-gate.ts:1` | Configuration or tooling | `3385bb99ae8a7345799bc5c2604eb4c3d7455ca55280e6ec086c4c6ffa33db66` |
| `tools/layers.toml:1` | Configuration or tooling | `0255aba49d9e9ad0ee603f2c75227057cb0af30ffadff56533b72bbfea933c12` |
| `.github/workflows/ci.yml:1` | Configuration or tooling | `7077969cc651fb86b6cb0e85180d1f85dcecfe2d5202993d2e1ce318edc21ea3` |
| `.github/workflows/nightly.yml:1` | Configuration or tooling | `b49f68b9fbc8b9daff70564961981b0211cce744c7d9babad0885ec830cc3675` |
| `crates/exx-smtp-sim/src/behaviour.rs:1` | Implementation | `82d2b1b5edbfdfc774e1ab4cc6b681a49453f0de64220f86eee644a06ea8430f` |
| `fuzz/Cargo.toml:1` | Test or fixture | `da7314e90aa3dd1a426dd0449760ba6a929c8a07a1c537dd6212c4709be4134d` |

## S19 Software assets and licensing

Declared source and SDK licensing, release tooling and asset structure.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `LICENSE.md:1` | Documentation or license | `266269d284650fd3395a54254301e0a12789a4ba19aa2eb6a1037fde40fde0c6` |
| `Cargo.toml:5` | Implementation | `30b76718d8bafe76e7b3890ec28b6304954c81095fec9aced5c411973ea034a2` |
| `sdks/typescript/LICENSE:1` | Implementation | `17e2bd925e3f418fdd8751ca9276201205cf1a160fa49603b00e8991cda04bfe` |
| `sdks/python/LICENSE:1` | Implementation | `17e2bd925e3f418fdd8751ca9276201205cf1a160fa49603b00e8991cda04bfe` |
| `scripts/sdk/mirror.sh:1` | Implementation | `61136f8f636aa0abf543ceb4daae8d6baf6b40a7547dea980a6aa30d8a011a7d` |
| `.github/workflows/sdk-release.yml:1` | Configuration or tooling | `18b270fa3405b801875f27d27be8abefed43c7293211b5db269cb89f7ae3ac09` |

## Evidence boundaries

This register does not establish commercial traction, financial performance, external account ownership, production availability, inbox placement, or measured throughput. Those records belong to the corresponding commercial or operational review. The briefing describes the software and its verification artifacts.

[Reference index](README.md) · [Buyer handover](../buyer/README.md)
