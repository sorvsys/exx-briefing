# Source evidence register

This register identifies implementation, schema, policy, and test artifacts behind the briefing. Paths are relative to the exx.sh source repository supplied for technical review. They are evidence references, not links to files copied into this documentation repository.

## Evidence snapshot

The file snapshot was first inspected on **30 November 2026** and refreshed on **15 December 2026** against release v0.27.2. The source baseline commit is recorded solely for provenance:

`3b203f3456f14b7246d8bc01b25caa995ea094d3`

The register refers to the working-file contents inspected for this briefing. It does not assume every inspected file is identical to the baseline commit. Each file has a SHA-256 fingerprint, so a reviewer with source access can identify the exact evidence bytes.

Implementation and runtime wiring support capability descriptions. Tests identify reproducible assertions and verification methods. Policy values come from the specification files loaded by the software. Current source files determine this briefing.

A listed test is evidence of the implemented verification path, not a claim that a fresh test run or a live deployment check was performed for this briefing.

## S01 Runtime and process wiring

Role composition, application dependencies, and supervised entry points.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx/src/engine.rs:266` | Implementation | `99bd2081e0922c96fc7769fdd69311b499fd6e172fc376acc41b9927c82137ed` |
| `crates/exx/src/main.rs:1` | Implementation | `22f53de11329b1e49d139741f69bcfe4628397645b84159501284e7d23d258cd` |
| `crates/exx-api/src/lib.rs:782` | Implementation | `a6743a20dcfb70dcca602eebb0e00a9874cf720ef9e12116464badbc8a1e0a75` |
| `tools/layers.toml:15` | Configuration or tooling | `bcb346f8609524f51d16002a393c3d8d5d6df4f97faa6ae2c7344d9fb5f9f7a7` |

## S02 Product surfaces

Application frameworks, route surfaces, shared UI, and generated client boundaries.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `apps/web/package.json:1` | Configuration or tooling | `03c6471f8911ff37f0959629ed2062ef250c9ede3ea84764a9ed0f3a185df28a` |
| `apps/admin/package.json:1` | Configuration or tooling | `70c8e7f83ebf8d44e6055730e8d73023a2f04fc1c926f422bc60773d92d701cc` |
| `apps/marketing/package.json:1` | Configuration or tooling | `0ee87d642a3f3fa54571dd87acff597b0cb525cfc87cf79cce33ce54ab7cbd70` |
| `apps/docs/package.json:1` | Configuration or tooling | `f7ec25aab996c1fefa8db34a656bfd13916a918a7ef7acbdb957a7735b668fb4` |
| `packages/api-client/src/index.ts:1` | Implementation | `45c07c9eaa9757c144ff8cf0dae07d2134f85ca456de95d960d3f938053f7110` |
| `packages/ui/package.json:1` | Configuration or tooling | `1271813f482f5f219f44fc25bf8009ea3edcf70c3083e7668e587bc90e67b268` |

## S03 Send acceptance

Durable send acceptance, templates, quota accounting, batch hooks, and idempotency.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-send/src/lib.rs:501` | Implementation | `f014c35ce20ba14c51b789eb41b78639ce3226ad5d97627003ba17397a4dbe26` |
| `crates/exx-send/src/batch.rs:16` | Implementation | `c61ca0bd97b68aa17af44b7fe11bd3954b352f2bc38b4ab8f0816436d52e6e66` |
| `crates/exx-send/src/quota.rs:193` | Implementation | `5af1d880762e440da6383449de7c95ed1da57533fb7ba315a6ffab5527896483` |
| `crates/exx-send/src/idempotency.rs:1` | Implementation | `ddf8833a83be2b4ff96290ef497e77785089f846e4bb6d55e6ec1b43ba3a8430` |
| `crates/exx-send/src/compose.rs:1` | Implementation | `8025c6518984f50e0209dbc9abdbff3b93f2b8e31a6f32a52c695aa8bdf98ff7` |
| `crates/exx-send/tests/accept.rs:1` | Test or fixture | `8da09b2ba39184a6c877d52ef89bcb9f2af35bf161b3af9cdfb83f7a7a12eb38` |

## S04 Delivery engine

Routing, source-IP selection, TLS policy, recipient outcomes, retries, throttling, and transcripts.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-mta/src/deliver.rs:1` | Implementation | `dc33a9a00b5b3cbf3fac673207e8bb66b8a95d789af77680355498efc222184d` |
| `crates/exx-mta/src/outcome.rs:1` | Implementation | `3e2bc0224c67f6f3b51db0312b3276533971b03ee5d9864d18253554c60b43c9` |
| `crates/exx-mta/src/select.rs:1` | Implementation | `a96708b883f2079a5ed93597b8f9c69ac4045d62af2f3bc35bf7e2ba24c72f92` |
| `crates/exx-mta/src/throttle.rs:1` | Implementation | `b033b1dbdf48c3ec316adedb42e3e2474a1c24903a05129ef46dcd01308b011f` |
| `crates/exx-mta/src/warmup.rs:1` | Implementation | `948b45ae239d28f14cc526915e78c7e6413ec093fedd12a53fed5f5c02df51ce` |
| `crates/exx-smtp-client/src/lib.rs:1` | Implementation | `8a8d98c34dbe936b3762808269d1844fed587b9911fa8dd148350806bcaf4121` |
| `docs/architecture/engine/delivery.md:268` | Documentation or license | `20d60427119adf0c558b9a84e217e81983be2a3f634084fb4a7aaa1f60f0f33b` |

## S05 Queue and events

Job leases, fenced writes, outbox fan-out, event payloads, signatures, feedback and webhook delivery.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-queue/src/jobs.rs:192` | Implementation | `dc5ea0f86d359326bba430c16c80077b13a63f50804d6798cb16a573b4dc10f2` |
| `crates/exx-queue/src/outbox.rs:1` | Implementation | `6b8f07ec86a365f7fad90e87822d9377349756bf9b7d3ca8c5472d8f2c274b7a` |
| `crates/exx-queue/src/feedback.rs:1` | Implementation | `a20294f8f82d279834f0fa20ffba01c93a42aa5e99c19ca0e25d34b843cec018` |
| `crates/exx-events/src/fanout.rs:1` | Implementation | `6a6ec68a7aef2fe372c2f85089b5dbc7315a40ada5f0b535f4dde96d8bed8416` |
| `crates/exx-events/src/delivery.rs:1` | Implementation | `1c5673b36ab19685f1498af3bb90ae2192986e6a12e3206e89940a6b8d928201` |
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
| `crates/exx-inbound/src/forwarding/message.rs:1` | Implementation | `6d37098aa7056df6a82042911a2b37845c25f64742af89b4ea79b45d10567095` |
| `crates/exx-api/src/receiving.rs:1` | Implementation | `4c1c2e8152a41b52296bac619441688fb006c3847f7e27d768823806edd44290` |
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
| `crates/exx-audience/src/doi.rs:1` | Implementation | `f745d8c0942605611c3b3b82dcdcc4b28286ea4e720bb34c9286295169ac38c9` |
| `crates/exx-audience/src/events.rs:1` | Implementation | `9564874e061c976a425c063d8f932411b24e2f7198fed8076ca61918e88f664b` |
| `crates/exx-audience/src/erasure.rs:1` | Implementation | `cc6eaf538dc6479e28bafa07c302151b5d0077a3cdec1f05fa3576fa5f6da677` |
| `crates/exx-db/migrations/0039_contacts.sql:1` | Schema migration | `452cc39b259e85a3c2c6e3a3a78fb59392fc96c79e02a7056c2ebbb9cb03a032` |

## S08 Broadcasts and tracking

Recipient snapshots, fair chunks, consent rechecks, variants, reports, tracking and redirects.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-broadcast/src/runner.rs:94` | Implementation | `5e5c996f3001195020788cc58cc1b624caf2a8631fb59109bcf1c76a9264b251` |
| `crates/exx-broadcast/src/render.rs:1` | Implementation | `0560044c62cb49d6272d9c88bd5b686248a75a114e86603d0a1c22df65330004` |
| `crates/exx-broadcast/src/options.rs:1` | Implementation | `8e839b4f46b66b2de5b5c8599940a8c2612a57b954b9fbd76b06fb25a6aece51` |
| `crates/exx-broadcast/src/check.rs:1` | Implementation | `e5c19532d1239ee1b3e6925bff12515f07210e0e29577a5845e4b9074b8e5172` |
| `crates/exx-api/src/broadcast_actions.rs:1` | Implementation | `b67d560b2a96065a4796269ebe0b2df15b5b6e85c9441b7ea3f3dd635ea35268` |
| `crates/exx-send/src/tracking.rs:1` | Implementation | `c68b10e3bd561b25d6e8d43c83ff218c1ad977f44ac09fd5c23e6e3013c40c47` |
| `crates/exx-api/src/track/hits.rs:1` | Implementation | `be65b2624ae9614833e031ec05bcbf00c79f3595e3f6a9ed78713bceaa79b6fc` |
| `crates/exx-api/src/track/pages.rs:1` | Implementation | `b73d0cf8de50c3671b72bee285250c70094e2e12c84291804ec2814d907da9d7` |

## S09 Automations

Validated publication, version-pinned runs, leased jobs, step effects, event waits, signals and privacy.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-automations/src/definition.rs:1` | Implementation | `1e67d46a59208b8b6ee22341f35dd306da19143ed3d641a6fe3f4f544e4cb398` |
| `crates/exx-automations/src/engine.rs:72` | Implementation | `15449180b508242ef1d8159b185a165f51d716ea0563bc8f8be87c7ba5c92f34` |
| `crates/exx-automations/src/store.rs:1` | Implementation | `b5dd8a3bf82db5ce395b6a602f15e536ecb72558730501d28f4425e4d6f3e26c` |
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
| `crates/exx-cache/src/lib.rs:1` | Implementation | `9bcb875a5671ab8abf7fd70071a98c2eecaa9640a56463ebfe2da3befb0f2d92` |
| `crates/exx-db/migrations/0001_init.sql:1` | Schema migration | `fc0475fcbc8ec287fa3e1c3b702be749b40800ea593a235fff3ef218a375a642` |
| `crates/exx-db/migrations/0002_engine.sql:1` | Schema migration | `4f150d1a71c05cf2eaf2f8442ddf99202687abb549a65bf8fc48ba324abe9d5f` |
| `crates/exx-db/migrations/0069_received_emails.sql:1` | Schema migration | `8b9d49ab7be7460dc63f5f8272e24c0e97812f86a8c26831964740a3af59c038` |
| `crates/exx-db/migrations/0071_forwarding.sql:1` | Schema migration | `28a74ed228688a00e6baf608cdd3d81432ea6f741f0f81986729b32303b282f1` |
| `docs/architecture/data-model.md:1` | Documentation or license | `7f3cc26ce61526104549ad134f8367bfe63dd90af245038a82b87e21a9983825` |

## S11 Developer contracts

Public, dashboard and operator OpenAPI contracts, request extraction, SDK parity and compatibility tests.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `openapi/openapi.json:1` | Generated contract | `3fb18021924cd78b6a27f7a03e1ccf155bcf85a98c7dce39a39d9e21a66f31fc` |
| `openapi/dash.json:1` | Generated contract | `8670ca0a8ab122f53426638f6d6533b057721606ab8151b51245a7edef302165` |
| `openapi/admin.json:1` | Generated contract | `e2cee2d0eb0ee388eba67ca44ee42bc052ace70b6838ba785fff38024ae3bdd7` |
| `crates/exx-api/src/extract.rs:1` | Implementation | `a42b1afcf7bf88e1847a3254d029887968a568e7bf63d1504bf6ef3ce739412c` |
| `sdks/README.md:1` | Documentation or license | `313813455b1322ade5f5fc4e007690c1522befe54b7692681b866449e4cd5424` |
| `sdks/GUIDE.md:1` | Documentation or license | `31978982393f7ac5899720417938cc4ddf811146942968039b57d50a4142c8da` |
| `sdks/testdata/responses.json:1` | Implementation | `e5e2cc431066e16507f90b0fee028001651c1636d61b346a428a2e336c042235` |
| `tests/e2e/package.json:1` | Configuration or tooling | `0b32ecfd0ac531c5ab5f3b89a8c4f0bcc514e580da729d39515ab766571687c3` |

## S12 Domains and DNS

Domain ownership, independent receiving checks, DNS snapshots, signing-key rotation and records.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-send/src/domains.rs:1` | Implementation | `1d814f1aeb8e0d9ffea5eed91f4ab11b632603331c52b001a1e94cce38b72788` |
| `crates/exx-send/src/rotation.rs:1` | Implementation | `f55720641e79c975423469c6bc4538d376954cf2e271786f8e37d53c69966ac6` |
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
| `crates/exx-runtime/src/health.rs:1` | Implementation | `2877ce4da4aecf4a19e33e24219d32bf09a57f8338bfc9483a06d7eb90179c90` |
| `crates/exx-runtime/src/shutdown.rs:1` | Implementation | `5d73487d372c4145c43421b8242db52394f002012bcec196f22f90d36f5a0095` |
| `crates/exx-queue/src/leader.rs:1` | Implementation | `5089fe9adc07dbc321fcfd4e570b44efda378beba03e943acb8cd8baef36d570` |
| `crates/exx-queue/src/reconcile.rs:1` | Implementation | `cb24182f0cc24fd715adf057acfa04a20f17e00cd1d7294c872ae64b0e041e09` |
| `crates/exx-mta/src/pressure.rs:1` | Implementation | `f66600922284f1194222db233a75ed6ff68344caae9748b1df2b5c6d464a235f` |
| `crates/exx-ops/src/reputation.rs:1` | Implementation | `bc975901960de1051241b378df5757d55463b0e025cec5ba8eb435bd969c789b` |
| `docs/specs/self-heal.toml:1` | Policy or schema | `79b1f2c0e6655cb51f8f8404e56e82b80e375db0bef0512e66361f31b31b7603` |

## S14 Billing and retention

Local subscription state, metering, usage, retention, privacy jobs and deletion policy.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-billing/src/lib.rs:39` | Implementation | `065d928f58ab55fd13530d10b8389fbf1624e5c86fbd4379df15690dbbaa6b55` |
| `crates/exx-api/src/dash/billing.rs:1` | Implementation | `b0c102ccb3714f2fa8f78138a3d32057c346720e3acbc564eb2d94a19eb5a09d` |
| `crates/exx-ops/src/privacy.rs:1` | Implementation | `5bb7dc78835fb01e2b76f06429e14305914ae670cb10089e1ff4fb095d2f8176` |
| `docs/specs/pricing.toml:1` | Policy or schema | `1211c3ceb3a82ceb485954dae9047707f49a127b038ddf51a9bfe78e37d2d393` |
| `docs/specs/retention.toml:1` | Policy or schema | `3fc9ac1497584b7d26243446f195eb83d255cb8e24f289ac41945e5e0cc3d811` |
| `crates/exx-billing/tests/billing.rs:1` | Test or fixture | `c97c1aa28991f3be630d6e20c308dfa2d95efa77726b5fba2b64b1ab2864c956` |

## S15 Security and tenancy

Sessions, roles, scoped keys, cryptographic storage, guarded egress, tokens and isolation tests.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-auth/src/sessions.rs:1` | Implementation | `161989e2fb5e0160cdbdb934b9d5b066e729c871194401ea39bf2415bdf06526` |
| `crates/exx-auth/src/members.rs:1` | Implementation | `0c612ddb6751481aa39cc3f987a250cc8c3fb2c6b68d7eea73c22f89c8bf08cb` |
| `crates/exx-auth/src/passkey.rs:1` | Implementation | `04227f1bfe83235ea4c54e3dc472e298821a368332e0e939eb96e88f2f7860ea` |
| `crates/exx-send/src/api_keys.rs:1` | Implementation | `c2dc29e6edb78b0355c8829be1fa0d6404ff5ba17c1494524c48675c02439f09` |
| `crates/exx-dkim/src/envelope.rs:1` | Implementation | `49557e442527c4a9f0d083ae9f5cf921a375bef5fdc9410b530670fc8fa3eaca` |
| `crates/exx-net/src/lib.rs:1` | Implementation | `aeb036552c15e9d3983dc242a00f538189cca03afbebab7c3082e24d48f94aa0` |
| `crates/exx-api/tests/isolation.rs:1` | Test or fixture | `391086663f9f07408c49c5d3614fb9c7632651350da6bd1210f94b31019a3aa3` |
| `crates/exx-api/tests/roles.rs:1` | Test or fixture | `b02a6cad20bf8376a5deb7c902eac9e4d75386cfa0478942d3bdf4bac4eb0638` |
| `docs/adr/0066-admin-console-bearer-sessions.md:1` | Documentation or license | `a4b2d98f738b2a15bfcb0e7da7061c8a207e846f17b67691c65a79b3f42b53df` |
| `docs/adr/0067-staff-api-in-its-own-pod-on-loopback.md:1` | Documentation or license | `44c5b799b4f6bc212f17489dd3af3e6c1bf300aec706d9136ced4da65951921e` |
| `deploy/k8s/secret-scopes.txt:1` | Configuration or tooling | `1e5ce21257b4c02461e2efe31a5a2f50adc0da7da49f26fb56ee14f0ae0a0401` |

## S16 Hosted MCP

Reviewed catalog, same-router dispatch, permissions, confirmation flags and output redaction.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-api/src/mcp/mod.rs:1` | Implementation | `d92b6feeca225d510a9767f3992a031871f525b386ff99f5da109f8fbe511337` |
| `crates/exx-api/src/mcp/catalog.rs:146` | Implementation | `e1b0f3a207fe0da3543dc61af4f0320ee1be016c350cad3200c45ff7e7c342af` |
| `docs/specs/mcp-tools.toml:1` | Policy or schema | `1ec9e36896ef83cd1cea6c569992a20e1ba74396cd5b90865e8232a15f28df82` |
| `crates/exx-api/tests/mcp.rs:1` | Test or fixture | `8d7ea642f76d97067d6c1fcd1fee5c700d13dbcba550601c74fb722b1616b0d6` |

## S17 Configuration and deployment

Typed environment configuration, role orchestration, local development and deployment artifacts.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-config/src/lib.rs:1` | Implementation | `9fdb03ab484db56219bf5c71e3418727389cb63fce154e27625f78b976b52dd6` |
| `docker/exx.Dockerfile:1` | Configuration or tooling | `f9cd88452c84d98b78223e434989e1a4b169a3a393a68bb2ee4c6eeca3ea4151` |
| `docker/compose.yml:1` | Configuration or tooling | `d7c08935b1ae041d2df2b256ccdb95459713e6cb4aa30fdda0726ea71aa0cca9` |
| `deploy/k8s/base/api.yaml:1` | Configuration or tooling | `0d3998e11f3bd1925829c3b081c5910fff00932c63ffd3f401feda3e19a37850` |
| `deploy/k8s/base/mail.yaml:1` | Configuration or tooling | `37eed84717d2da83470ddf530803bfccc727d6a955cddec3fb386c2403d1c3b3` |
| `deploy/k8s/base/scheduler.yaml:1` | Configuration or tooling | `30d1e35ab4390b6d1683a41cb9374d990c0125bd2a9491ef48b690241606e84d` |
| `docs/specs/stack.toml:1` | Policy or schema | `5baad4392b477158e6fc96f6ae13eda45b45363ddef01771cc38920e74b45d43` |
| `moon.yml:1` | Implementation | `9e374af81e29e0ef195f25a8eae60055f710a5417dddba81dcd85bdc21facb3d` |

## S18 Engineering verification

Test strategy, configured coverage, layer checks, generation and continuous verification tasks.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `docs/architecture/testing.md:1` | Documentation or license | `f293a171ebc593f59bbd2c0474cbf8986858c992092bba4a82a0e5358732db3a` |
| `tools/coverage-gate.ts:1` | Configuration or tooling | `3385bb99ae8a7345799bc5c2604eb4c3d7455ca55280e6ec086c4c6ffa33db66` |
| `tools/layers.toml:1` | Configuration or tooling | `bcb346f8609524f51d16002a393c3d8d5d6df4f97faa6ae2c7344d9fb5f9f7a7` |
| `.github/workflows/ci.yml:1` | Configuration or tooling | `7077969cc651fb86b6cb0e85180d1f85dcecfe2d5202993d2e1ce318edc21ea3` |
| `.github/workflows/nightly.yml:1` | Configuration or tooling | `b49f68b9fbc8b9daff70564961981b0211cce744c7d9babad0885ec830cc3675` |
| `crates/exx-smtp-sim/src/behaviour.rs:1` | Implementation | `82d2b1b5edbfdfc774e1ab4cc6b681a49453f0de64220f86eee644a06ea8430f` |
| `fuzz/Cargo.toml:1` | Test or fixture | `7ea4adb0e8608416b0b95f1617dbab612d62930795487cafb7494ab6bfdc2516` |

## S19 Software assets and licensing

Declared source and SDK licensing, release tooling and asset structure.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `LICENSE.md:1` | Documentation or license | `266269d284650fd3395a54254301e0a12789a4ba19aa2eb6a1037fde40fde0c6` |
| `Cargo.toml:5` | Implementation | `409c87b1289f3734324266e605268a8ee0f2ca78826e443eff43e95ae47e6487` |
| `sdks/typescript/LICENSE:1` | Implementation | `17e2bd925e3f418fdd8751ca9276201205cf1a160fa49603b00e8991cda04bfe` |
| `sdks/python/LICENSE:1` | Implementation | `17e2bd925e3f418fdd8751ca9276201205cf1a160fa49603b00e8991cda04bfe` |
| `scripts/sdk/mirror.sh:1` | Implementation | `61136f8f636aa0abf543ceb4daae8d6baf6b40a7547dea980a6aa30d8a011a7d` |
| `.github/workflows/sdk-release.yml:1` | Configuration or tooling | `18b270fa3405b801875f27d27be8abefed43c7293211b5db269cb89f7ae3ac09` |

## S20 Delivery routing and SES relay

The relay contract, route resolution, the SES client and wire, per-region identities, tenants, breakers and feedback, the staff routing page and the sending-region picker.

| Source location | Evidence type | SHA-256 |
|---|---|---|
| `crates/exx-core/src/relay.rs:152` | Implementation | `2992902eb48b85e14c0f115fd17c7ca1a98ddf51839914808305a20e32d9274b` |
| `crates/exx-mta/src/route.rs:305` | Implementation | `4feec4c97c98d03c61e99ae2eb7f6e6f891c0af7b76f3ff0c8f224a6e6d8afdd` |
| `crates/exx-ses/src/client.rs:207` | Implementation | `8b22b7c7cbdc1f0275e6db79361381ec769bbae1f3bba4133847f5ba8f7a6803` |
| `crates/exx-ses/src/wire.rs:25` | Implementation | `5d1adc94330090989c6434da8002f59908394e73f4290c15331519f0eb286aa5` |
| `crates/exx-queue/src/relay_store.rs:1751` | Implementation | `f8092f6adca7294e9e285d60397a627efc8058a5a5b5dcaca3db3fcf040fad55` |
| `crates/exx-ops/src/relay.rs:1` | Implementation | `af89324d60337cd6e8e16de07bd3b3815ad630df59c0bb56f9ee98ff5d036cda` |
| `crates/exx-ops/src/relay_feedback.rs:527` | Implementation | `2eab3c525a1f5a2fd2eb40cc04f9b18bcf0a90ecf0844e8edd0ef14c5184350d` |
| `crates/exx/src/relay.rs:1` | Implementation | `14d297fa083c97f9a1d6fc351888f072eab09b0e2291cb5ed711f743800da892` |
| `crates/exx-db/migrations/0089_relay_routing.sql:1` | Policy or schema | `d1d625957ff72fcdaa18f92501f727d7730ba7d45a6eb48b5efe8f10c820caa9` |
| `apps/admin/src/routes/delivery.tsx:1` | Implementation | `f30c8aa7b33b5c2a93fe33dded67be3e5c136633bd2fbd19d26c2517b68d5c79` |
| `apps/web/src/routes/_app/domains/$id.tsx:1` | Implementation | `548fe37d645b0224640651347bd501149c49ed6295873862760d0c9523c892d7` |
| `docs/specs/ses.toml:1` | Policy or schema | `51787c4aeed7344e54a98af1c5087ebc6058e80de4ed19c265f695955629afaa` |
| `docs/specs/hosting.toml:1` | Policy or schema | `fa1955ba88af4d628eaf95d12d3a8bed5f8b49e7068410e31e4286114ab79263` |
| `docs/adr/0068-ses-relay-secondary-transport.md:1` | Documentation or license | `c6702065ef1594e8e0b4956dc9d0aa64a2bc5c2eab0741b34163a65fded477e7` |
| `docs/adr/0069-sending-region-per-domain.md:1` | Documentation or license | `0bfc4d1b0955676637aa50a24009d4100674bafc3767932af1ffd13fba0a2c20` |
| `docs/architecture/engine/ses-relay.md:1` | Documentation or license | `37a5c42c2c900fb876a5cc278094e7595df3591ad89d5039f7f22c93543f70ff` |
| `docs/runbooks/ses-relay.md:1` | Documentation or license | `4af69632225c13ef2701ded45c3b3bb7c3e06b39a3ef5c01c4f1eb9b75311870` |
| `crates/exx-mta/tests/route.rs:1` | Test or fixture | `23790876d2c7b794c5a6b1f9a4e8a2370e7229933211fd44ccbcaefb03d7affd` |
| `crates/exx-mta/tests/relay_send.rs:1` | Test or fixture | `5f0c95db47e5ec42d66faed49f8b62616331cfb00dd4a8d0e0356a1d679f649b` |
| `crates/exx-ses/tests/feedback.rs:1` | Test or fixture | `2021484e7b8191cad06a2b974888235dc309340905aead58cb52969949d81646` |
| `fuzz/fuzz_targets/ses_feedback_decode.rs:1` | Test or fixture | `4a16197b50ef40d522ee44d5ef651787a39e3c819f101f707d747b8495b936b1` |

## Evidence boundaries

This register does not establish commercial traction, financial performance, external account ownership, production availability, inbox placement, or measured throughput. Those records belong to the corresponding commercial or operational review. The briefing describes the software and its verification artifacts.

[Reference index](README.md) · [Buyer handover](../buyer/README.md)
