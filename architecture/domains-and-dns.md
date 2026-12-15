# Domains, DNS, and signing

exx.sh proves a customer's control of a sending domain, signs outgoing mail for that domain, and serves the delegated mail records itself. Customers add stable DNS aliases while the platform manages the signing keys behind those aliases.

## Sending-domain setup

Adding a domain creates its signing keys and returns the required DNS records. The standard setup uses two DKIM CNAMEs and a CNAME for the return-path host. A customer can choose the return-path label when the default name is already occupied. Each domain also has a sending region: Singapore by default, which sends from the platform's own MTA, or a relay-only region (US East or EU Ireland) once staff open it. The region can change later; stored data stays where the deployment keeps it.

| Record | Customer action | Platform responsibility |
|---|---|---|
| Active DKIM selector | Add the returned CNAME | Publish the domain's current public signing key |
| Standby DKIM selector | Add the second returned CNAME | Publish replacement keys before switching signatures |
| Return-path host | Add the returned CNAME | Publish SPF and feedback MX routing for aligned envelope senders |
| DMARC | Publish or maintain the customer's policy | Inspect the policy and supply an optional aggregate-report address |
| Receiving MX | Enable receiving and publish its MX | Verify inbound routing independently of sending |

The domain scheduler verifies through the public recursive path. It checks that the customer's names reach the expected platform records and keys. Merely inserting a domain into the database does not authorize it for sending.

Domain state distinguishes pending checks, verified ownership, partial results, failures, and temporary drift. A previously verified domain can remain sendable during the configured drift grace period. Rechecks and alerts expose a later DNS change that breaks authentication.

## Authoritative DNS

The DNS role serves platform mail authorities, the project-receiving authority, and explicitly enabled customer mail authorities. Its zone builder reads the database, builds a complete in-memory snapshot, and publishes that snapshot through an atomic pointer swap.

```mermaid
flowchart TB
  change["Domain, key or sending-IP change"] --> commit["Database transaction and zone version"]
  commit --> build["DNS replica builds zone snapshot"]
  build --> swap["Atomic in-memory publication"]
  swap --> udp["Authoritative UDP and TCP answers"]
  customer["Customer CNAME delegation"] --> udp
  resolver["Public recursive resolvers"] --> udp
  resolver --> verification["Domain verification checks"]
```

Queries use the current snapshot without accessing Postgres. A failed rebuild leaves the previous snapshot available. Versioned publication connects a domain or key change with a reloadable zone state.

The server is authoritative only. It limits response size and rate, supports TCP fallback, handles negative answers, and refuses zone transfers. It does not provide a customer-facing editor for arbitrary DNS records.

Customer NS delegation is an explicit mail-hosting option. Ownership must first be established through the sending records. The hosted customer authority supplies its mail records; unrelated website or service records need their own DNS arrangement.

## Message authentication

The send pipeline signs prepared MIME with the customer's active DKIM key and the platform signature where applicable. The return-path is a platform-controlled feedback route under the customer's configured host, which supports SPF alignment and authenticated bounce attribution.

Private DKIM keys use envelope encryption. A data-encryption key seals the private material, and a key-encryption key protects that key. Decryption occurs in memory for signing; storage retains ciphertext and key-version metadata.

Each sending node has a consistent HELO/PTR identity. Forward DNS, reverse DNS, source-IP ownership, and SPF publication must agree before the IP is eligible. The authoritative zone can publish a planned sending name before reverse DNS is registered.

## Relay identities

When the SES relay is on, the scheduler leader registers each verified domain as an SES identity in the domain's own sending region and uploads the domain's existing DKIM key and selector as that identity's signing key. SES verifies the identity through the CNAME the customer already published, so the customer adds no DNS records. The private key is then held by AWS as well, in at most one region. Relayed mail uses SES's own envelope sender, so DMARC rests on the aligned customer DKIM signature alone on that path.

## Signing-key rotation

Rotation first generates a fresh standby key and publishes its public record. The scheduler waits for the propagation policy and verifies the new key through public resolution. It then switches new signatures to that selector.

The previous key remains published while previously signed messages can still be queued, retried, or verified. Retirement removes the old public key and wipes its private material after the guarded retirement conditions hold. A failed propagation check leaves the active selector unchanged.

This rotation uses the customer's existing aliases. Routine rotation therefore does not require another customer DNS edit. While the SES relay is on, rotation also updates the domain's SES identity before the new selector goes active. Removing a sending domain also accounts for mail already accepted under its key and return path.

## Receiving and reporting

Project receiving has wildcard MX routing, while the SMTP listener decides whether a particular project exists and is enabled. Customer-domain receiving requires its own opt-in and verified public MX. A failure of receiving MX does not automatically invalidate the sending-domain verdict.

An opted-in domain receives DMARC aggregate reports at its assigned report address. The report parser bounds compressed size, decompression, XML structure, record counts, and daily volume. Parsed reports expose authentication summaries while their public routing token remains separate from sender authentication.

Implementation evidence: [domain and DNS services](../reference/source-map.md#s12-domains-and-dns), [receiving](../reference/source-map.md#s06-receiving-and-forwarding), [key protection](../reference/source-map.md#s15-security-and-tenancy), and [relay identities](../reference/source-map.md#s20-delivery-routing-and-ses-relay).
