# Domains and DNS Configuration Cheat Sheet

Quick revision of the domains and DNS configuration lessons, before an
interview, a provider change, or a DNSSEC or private DNS rollout.

## Key commands

| Command | What it does |
|---|---|
| `dig +norecurse +noall +authority NS example.com @a.gtld-servers.net` | Shows the delegation the `.com` registry publishes |
| `dig +nssearch example.com` | SOA from every authoritative server: serials should match |
| `dig @<ns> name +norecurse` | The authoritative truth from one server (`aa` flag) |
| `dig +dnssec name` / `dig +cd name` | `ad` flag means validated; works only with `+cd` means bogus |
| `delv example.com SOA` | Validates locally and says why a chain fails |
| `dig +short NSEC3PARAM example.com` | NSEC3 hash, flags, iterations, salt |
| `dig @<ns> example.com AXFR` | Must be refused unless you sent the TSIG key |
| `getent hosts name` vs `dig name` | What applications get (NSS, `/etc/hosts`) vs what DNS says |
| `resolvectl status` / `resolvectl query name` | systemd-resolved servers, routing domains, and the answering link |
| `octodns-sync --config-file=... [--doit]` | Plan, then apply, a YAML zone to every provider |
| `dnscontrol check` / `preview` / `push` | Check, diff, and apply `dnsconfig.js` |
| `aws route53 update-hosted-zone-features --hosted-zone-id <id> --enable-public-dns-fallback` | Lets an `ADVANCED` private zone fall back to public DNS |

## Key configuration

```text
; Route 53 default SOA: primary, contact, serial, refresh, retry, expire, minimum
ns-2048.awsdns-64.net. hostmaster.example.com. 1 7200 900 1209600 86400
; Negative caching = min(SOA TTL 900, minimum 86400) = 900 s
```

```js
// dnsconfig.js (excerpt): DNSControl 5 syntax, two providers, and a boundary with ExternalDNS
D("example.com", REGISTRAR("none"),
  SERVICE("route53"),
  SERVICE("cloudflare"),
  NS("dev", "ns-1.awsdns-01.org."),
  IGNORE("*.k8s", "A,AAAA,CNAME,TXT"),
);
```

```ini
# /etc/systemd/resolved.conf.d/corp.conf: route only corp.example.com to the office DNS server
[Resolve]
DNS=10.10.0.2
Domains=~corp.example.com
```

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| Cheapest renewals, Cloudflare already in use | Cloudflare Registrar | At cost, but requires Cloudflare nameservers |
| Registration and DNS under one cloud's IAM | Route 53 Domains and Route 53 | API, CloudTrail, Terraform |
| A high-value domain | Corporate registrar with registry lock | Changes need out-of-band verification |
| Survive a DNS provider outage | Two providers in the delegation, synced from code | Anycast does not survive provider-wide failures |
| Two providers including Route 53 or Azure DNS | API sync (OctoDNS, DNSControl) | Neither does zone transfers |
| A team's own DNS | Delegate `team.example.com` to a zone in its account | One NS record is the only shared object |
| Internal names | A private zone for `internal.example.com` | A private `example.com` hides public names |
| Office and VPC resolving each other | Inbound and outbound endpoints with forwarders | VPC + 2 is not reachable from outside |
| Signing the zone | Managed DNSSEC, algorithm 13, staged rollout, alarms | Small answers; mistakes cause SERVFAIL |
| Application email | Postmark or Resend to start, SES at volume | Not Azure Communication Services Email (retiring) |

## Numbers and defaults to remember

| Item | Value |
|---|---|
| Transfers (2024 policy) | AuthInfo within 5 days; refusal allowed within 60 days of creation or transfer; 60-day lock after registrant change; +1 year |
| Adopted June 2026, pending implementation | Single-use Transfer Authorization Code; 720-hour lock after transfer |
| Redemption | 30 days after deletion, previous registrant only |
| Route 53 | 4 nameservers in 4 TLDs; changes within 60 s; no zone transfers; NS TTL typically 172,800 s |
| TTL math | Queries per day ~ resolver caches x 86,400 / TTL (30,000 caches at 60 s = 43.2 M) |
| Serial arithmetic | A newer serial must be ahead by less than 2^31 |
| OctoDNS safety | Stops above 30% updates or deletes (zones of 10+ records) and on apex NS changes |
| DNSSEC | KSK flag 257, ZSK 256; algorithm 13; DS digest type 2; EDNS 1,232 bytes; root KSK-2024 (38696) signing since 11 Oct 2026 |
| NSEC3 (RFC 9276) | 0 extra iterations, no salt |
| Certificates | 200 days max since 15 Mar 2026, 100 from 2027, 47 from 2029; DCV reuse to 10 days |
| Amplification | DNS factor 28 to 54 (CISA) |
| AWS VPC resolver | VPC + 2, 169.254.169.253, fd00:ec2::253; 1,024 packets/s per interface |
| Azure and Google resolvers | 168.63.129.16; 169.254.169.254 |
| resolv.conf | 3 nameservers max; ndots 1; timeout 5 s; attempts 2 |
| Node.js | `dns.lookup` on 4 libuv threads; no DNS cache |
| Email | Port 25 blocked by default on AWS and Google Cloud; ACS Email supported until 30 Sep 2028; Resend idempotency keys kept 24 h |

## Top mistakes

- **Choosing a registrar by first-year price.** Compare renewals, locks,
  and account security.
- **Changing a nameserver's IP without updating glue.** The parent keeps
  the old address.
- **Two tools owning the same names.** Draw boundaries with `IGNORE`,
  `NO_PURGE`, or `octodns.excluded`.
- **Stopping DNSSEC signing before removing the DS.** Remove the DS, wait
  its TTL, then stop.
- **Deleting a cloud resource or zone before its DNS record.** Dangling
  CNAME and NS records get claimed.
- **A private zone named like the public one.** Every missing name
  becomes NXDOMAIN inside the VPC.
- **Forwarding on-premises queries to VPC + 2.** Use an inbound endpoint.
- **Sending email inside the request with no idempotency.** Use an
  outbox, a worker, and idempotency keys.

## Where to go deeper

- [Domain registrars and DNS providers](domain-registrars-and-dns-providers.md)
- [Authoritative DNS hosting and DNS as code](authoritative-dns-hosting-and-dns-as-code.md)
- [DNSSEC, CAA and DNS security](dnssec-caa-and-dns-security.md)
- [Private DNS and split horizon](private-dns-and-split-horizon.md)
- [Email sending services](email-sending-services.md)
- [Interview questions and answers](interview-questions-and-answers.md)

Back to the [domains and DNS configuration overview](../domains-and-dns-configuration.md).
