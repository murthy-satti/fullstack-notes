# Authoritative DNS Hosting and DNS as Code

An authoritative DNS service is the set of nameservers that hold the real
data for `example.com` and answer for it with the `aa` (authoritative
answer) flag. This lesson looks at how that service works underneath:
zones, delegation, and glue; how a nameserver decides between an answer,
a referral, and "does not exist"; the SOA and NS records in depth; anycast;
how one zone is served by two providers through zone transfers or API
sync; the arithmetic of TTLs and query volume; and how to keep the whole
zone in code with Terraform, OctoDNS, and DNSControl.

Record types are covered in
[domains and DNS records](../../08-devops-and-deployment/domains-dns-and-email/domains-and-dns-records.md),
and moving a zone between providers (with a DNSControl example and a CI
workflow) in
[DNS migrations and troubleshooting](../../08-devops-and-deployment/domains-dns-and-email/dns-migrations-and-troubleshooting.md).

## Why it matters

Every request TaskFlow serves starts with a DNS answer from your
nameservers, or from a cache that got one from them. If they are slow,
every cold lookup is slow; if they are down for longer than resolvers'
caches last, the product is down; if two of them disagree, users see
different things depending on which one their resolver asked. Most
outages here are configuration, not hardware: a delegation that points at
a server that no longer serves the zone, a secondary that stopped
receiving updates, a record deleted by a tool that thought it owned the
zone.

Knowing the mechanics turns these from mysteries into checks: `dig
+norecurse` against each server, a comparison of SOA serials, a look at
the delegation in the parent, and a TTL calculation that says exactly how
long a mistake will linger.

## Real-world usage

- **Split authority at GitHub.** The engineering post
  [Enabling DNS split authority with OctoDNS](https://github.blog/engineering/enabling-split-authority-dns-with-octodns/)
  describes listing two or more providers' nameservers at the registrar so
  queries are split across them, adding all of them as apex NS records at
  both providers, and keeping the records identical with OctoDNS, which
  GitHub open-sourced for this.
- **Cloudflare's own infrastructure zone.** In
  [Improving the resiliency of our infrastructure DNS zone](https://blog.cloudflare.com/improving-the-resiliency-of-our-infrastructure-dns-zone/)
  (2020), Cloudflare explains that losing its own nameservers mid-incident
  could stop engineers resolving internal hostnames, so it added a
  third-party provider and uses OctoDNS to "independently and
  simultaneously manage the zone at both providers" instead of zone
  transfers.
- **Nameservers spread across TLDs.** The
  [Route 53 FAQ](https://aws.amazon.com/route53/faqs/) explains that each
  hosted zone receives four nameservers "across four different Top-Level
  Domains", so a problem in one TLD cannot take out every nameserver.
- **Co-hosting without transfers.** The
  [Azure DNS FAQ](https://learn.microsoft.com/en-us/azure/dns/dns-faq)
  supports co-hosting a domain with another provider, but because Azure
  DNS does not do zone transfers, "DNS records must be synchronized" by
  the API, SDKs, or CLI.
- **Glue rules tightened.** [RFC 9471](https://www.rfc-editor.org/rfc/rfc9471.html)
  (2023) requires an authoritative server to include all glue for
  in-domain nameservers in a referral, or set the truncation flag so the
  resolver retries over TCP.

**Popular tools and providers:** Amazon Route 53, Cloudflare DNS, Azure
DNS, Google Cloud DNS, IBM NS1 Connect, DNSimple; BIND, Knot DNS,
PowerDNS, and NSD for self-hosted primaries; Terraform, OctoDNS,
DNSControl, Pulumi, and ExternalDNS for DNS as code; `dig`, `kdig`, and
DNSViz for checks.

## How it works

### Zones, delegation, and glue

A **domain** is a name and everything under it; a **zone** is the part of
that tree one set of nameservers is responsible for. `example.com` and
`dev.example.com` are one domain tree but can be two zones: the parent
creates a **zone cut** by publishing NS records for `dev`, and from then
on the child's servers answer for everything below it.

![Diagram: a recursive resolver looks up www.example.com and api.dev.example.com. Step 1, the .com zone on the TLD servers answers with a referral without the aa flag: NS records for example.com naming ns1.example.com, inside the child and therefore with a glue A record 192.0.2.53, and ns1.dns-host-b.example.net, outside it with no glue, plus the DS record that links DNSSEC. Step 2, the example.com zone on your provider holds the SOA, the same NS set, ns1's authoritative address, www as a CNAME, and an NS record for dev, a zone cut; it answers www with aa and refers dev queries onward. Step 3, the dev.example.com zone in another account answers api.dev.example.com with 198.51.100.30 and the aa flag.](delegation-referral-and-glue.svg)

Details that matter in operations:

- **The NS set exists twice.** The parent's copy (the delegation) is what
  resolvers use to find you; the child's copy at the apex is what your
  servers return. RFC 2181 ranks the child's authoritative copy above the
  parent's referral, so resolvers that saw both may switch to the child's
  set. Keep them identical; a mismatch means some resolvers use a
  different set of servers than you think.
- **Glue breaks the loop.** If `example.com` is served by
  `ns1.example.com`, a resolver cannot look up that address without first
  reaching `example.com`. The parent therefore stores a copy of the
  address (glue), set through the registrar's "host" or "glue record"
  settings. Glue is a copy: change the server's IP and you must update the
  glue too. Out-of-domain nameservers such as a provider's
  `ns1.dns-host-b.example.net` need no glue, which is one reason managed
  DNS uses its own domains.
- **Lame delegation.** A server listed in the delegation that does not
  serve the zone (it answers `REFUSED`, or answers without `aa`) is
  *lame*. Resolvers waste time on it and may fail if every listed server
  is lame, which is the usual state after a provider was removed in the
  zone but not at the registrar.

### How an authoritative server builds an answer

For each query, the server walks down its zone from the apex (the
algorithm in RFC 1034, section 4.3.2):

| Situation | Response | Flags and sections |
|---|---|---|
| The name exists with records of that type | The records | `aa`; RRSIG records too if signed and asked for |
| The name has a CNAME | The CNAME, plus the target if it is in the same zone | `aa` |
| The name is at or below a zone cut | A referral: the child's NS records and glue | No `aa`; NS in the authority section |
| Nothing exists, but a wildcard covers the name | Records synthesised from the wildcard | `aa` |
| The name exists but not with that type | NODATA: empty answer | `aa`, status `NOERROR`, SOA in authority |
| The name does not exist at all | NXDOMAIN | `aa`, status `NXDOMAIN`, SOA in authority |

The SOA in negative answers is how resolvers learn how long to cache "no":
per RFC 2308, the smaller of the SOA record's own TTL and its `minimum`
field.

```text
; example output: dig @ns1.dns-host-a.example.net api.example.com AAAA +norecurse
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4120
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
api.example.com.        60      IN      AAAA    2001:db8::20

; example output: dig @a.gtld-servers.net www.example.com +norecurse   (a referral)
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 3305
;; flags: qr; QUERY: 1, ANSWER: 0, AUTHORITY: 2, ADDITIONAL: 2
;; AUTHORITY SECTION:
example.com.            172800  IN      NS      ns1.example.com.
example.com.            172800  IN      NS      ns1.dns-host-b.example.net.
;; ADDITIONAL SECTION:
ns1.example.com.        172800  IN      A       192.0.2.53
```

No `aa` flag plus an authority section means "ask someone else". An empty
answer with `aa` and `NOERROR` is NODATA; with `NXDOMAIN` the whole name is
missing.

### SOA and NS in depth

Route 53 creates this SOA for every public zone (from its
[documentation](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/SOA-NSrecords.html)):

```text
ns-2048.awsdns-64.net. hostmaster.example.com. 1 7200 900 1209600 86400
```

| Field | Example | Meaning | Who uses it |
|---|---|---|---|
| MNAME | `ns-2048.awsdns-64.net.` | The primary server | Dynamic updates, NOTIFY |
| RNAME | `hostmaster.example.com.` | Contact mailbox, first dot is the `@` | People |
| SERIAL | `1` | Zone version; Route 53 never changes it itself | Secondaries decide whether to transfer |
| REFRESH | `7200` (2 h) | How often secondaries check the serial | Secondaries without NOTIFY |
| RETRY | `900` (15 min) | Retry interval after a failed check | Secondaries |
| EXPIRE | `1209600` (14 days) | How long secondaries keep answering without reaching the primary | Secondaries |
| MINIMUM | `86400` (1 day) | Upper bound for caching negative answers | Resolvers |

Negative caching on that zone is `min(SOA TTL 900, minimum 86400)` = 900
seconds: someone who looks up `beta.example.com` before you create it may
keep getting NXDOMAIN for up to 15 minutes. Route 53 also charges for
NXDOMAIN and NODATA answers, so a buggy client that hammers a missing name
costs money; raising the negative TTL lowers that cost but lengthens the
outage when a record is deleted by mistake.

**Serials.** Two conventions are common: `YYYYMMDDnn` (`2026112801`, up to
100 edits a day) and Unix time. The serial is a 32-bit number compared
with serial-number arithmetic (RFC 1982): a secondary treats a new value
as newer only if it is ahead by less than 2^31. If someone sets a serial
too high and you need a smaller one, you cannot just lower it; add
2,147,483,647 (wrapping past 2^32), let every secondary transfer, then set
the value you want, which now counts as an increase.

**The timers in practice.** With REFRESH 7200 and no NOTIFY, a secondary
can serve old data for up to two hours after a change. If the primary
dies, secondaries keep answering until EXPIRE (14 days here) and then
return SERVFAIL for the whole zone: a hidden primary is a dependency with
a two-week fuse.

**NS records.** Use at least two nameservers on different networks (RFC
2182); managed providers give four (Route 53, Azure DNS, Google Cloud DNS)
or two anycast names (Cloudflare). The NS TTL is usually long: Route 53's
migration guide calls 172,800 seconds (two days) typical and recommends
60 to 900 seconds only while you are about to change nameservers.

### Anycast nameservers and how resolvers choose

Managed providers announce each nameserver address from many locations
with BGP anycast (the mechanism is covered in
[global traffic management](../../08-devops-and-deployment/load-balancing-and-multi-server/global-traffic-management.md#anycast)),
so `ns-2048.awsdns-64.net` is really dozens of sites. Resolvers measure
response times per nameserver and send most queries to the fastest,
retrying another after a timeout. Consequences:

- One slow or unreachable nameserver adds latency only to the queries
  that try it first; a resolver that times out on it moves on.
- Anycast survives a site or a region failing inside one provider; it
  does not survive a provider-wide outage or a bad configuration push,
  which is what a second provider is for.
- Nameserver names in different TLDs, as Route 53 assigns, protect
  against a TLD-level problem.

### Secondary and multi-provider DNS

![Diagram: two panels. Left, zone transfer: a hidden primary running BIND, Knot, or PowerDNS, not listed in the NS set, sends NOTIFY to secondary A and secondary B when the serial changes; each queries the SOA and pulls changes with IXFR over TCP, signed with TSIG or carried over TLS; resolvers query either secondary; secondaries hold exact copies with DNSSEC signatures, but both providers must support transfers, which Route 53 and Azure DNS do not. Right, API sync: the zone lives in Git, a CI job plans and applies it with octodns-sync or dnscontrol through the APIs of provider A and provider B, each a primary zone; each keeps its own features, one tool must own every record, and DNSSEC needs multi-signer.](secondary-dns-models.svg)

**Zone transfers** are DNS's built-in replication:

- **AXFR** (RFC 5936) sends the whole zone; **IXFR** (RFC 1995) sends
  only the differences since a given serial. Both run over TCP.
- **NOTIFY** (RFC 1996) lets the primary tell secondaries to check the
  serial now instead of waiting for REFRESH.
- **TSIG** (RFC 8945) signs transfer messages with a shared HMAC key, so
  only holders of the key can pull the zone and secondaries know the data
  came from the primary. TSIG includes a timestamp, so clocks must agree
  (within a "fudge" window, typically 300 seconds). **XoT** (RFC 9103)
  carries transfers over TLS for confidentiality.
- A **hidden primary** is a primary that is not in the NS set: only the
  secondaries talk to it, so it can sit behind a firewall and its outage
  does not affect queries until EXPIRE.

| Provider | Zone transfers | Notes |
|---|---|---|
| Amazon Route 53 | No | Second provider via API sync; DNSSEC cannot be signed by two providers at once |
| Azure DNS | No | Co-hosting supported with records synced by API |
| Cloudflare | Enterprise only, as primary or secondary | "Multi-provider DNS" setting keeps other providers' apex NS; multi-signer DNSSEC supported |
| IBM NS1 Connect | Yes, primary or secondary | No traffic steering on secondary zones |
| DNSimple | Outbound on all, inbound on higher plans | ALIAS records are sent as A and AAAA |
| BIND, Knot, PowerDNS | Yes | The usual hidden primaries |

**API sync (multi-primary)** treats each provider as a primary and pushes
the same records to both from code. It works with any provider, lets each
use non-standard features carefully (aliases, proxied records), and
removes the hidden primary, but every record must come from the tool; a
record added by hand at one provider is a difference waiting to bite.

**DNSSEC across two providers** has three answers: transfer a zone signed
at the primary (secondaries serve the signatures unchanged, though not
every provider accepts a signed zone inbound; DNSimple does not), use
the multi-signer model of RFC 8901 in which each provider signs and both
providers' keys are published (both must support it), or leave the zone
unsigned. The DS record and its risks are covered in
[DNSSEC, CAA and DNS security](dnssec-caa-and-dns-security.md).

### TTL and query volume math

How many queries reach your nameservers depends far more on TTLs than on
traffic, because each resolver asks at most once per TTL per name.

```text
Assume 30,000 distinct resolver caches look up api.example.com all day
(ISP resolvers, public resolver nodes, corporate resolvers, cloud VPC resolvers).

Queries per day to your nameservers  ~ caches x (86,400 / TTL)
  TTL 30       30,000 x 2,880  = 86,400,000
  TTL 60       30,000 x 1,440  = 43,200,000
  TTL 300      30,000 x   288  =  8,640,000
  TTL 3,600    30,000 x    24  =    720,000
  TTL 86,400   30,000 x     1  =     30,000

Raising TTL from 60 to 300 cuts authoritative load (and a per-query bill) by 5x.
```

Short TTLs buy agility: after a change, the worst case is one TTL (plus
client caches), and DNS-based failover cannot be faster than it. Long TTLs
buy resilience and cost: during a provider outage, resolvers keep serving
cached answers until the TTL runs out, and per-query billing falls
linearly. Practical splits:

- 60 to 300 seconds for names that fail over or move (`api`, `app`).
- 3,600 seconds for stable records; 86,400 for NS and MX.
- Raise TTLs again after a migration; very low TTLs left in place are the
  most common cause of an inflated DNS bill.

Resolvers also impose their own bounds: Unbound, for example, caps any TTL
at `cache-max-ttl`, 86,400 seconds by default, and some resolvers serve
stale data when authoritative servers are unreachable (RFC 8767).

### DNS as code: the tools

| Tool | Model | Owns | Strengths | Watch out for |
|---|---|---|---|---|
| Terraform (or OpenTofu, Pulumi) | Resources in state, one per record set | Only the records it declares | Same tool as the rest of the infrastructure; wires zones to load balancers and certificates | Records created elsewhere are invisible; state holds every value |
| OctoDNS | YAML source, providers as plugins, plan then apply | The whole zone | Built for multiple providers; safety limits on bulk changes | Deletes anything not in YAML unless excluded |
| DNSControl | JavaScript config, providers in `creds.json` | The whole zone, unless `IGNORE` or `NO_PURGE` | Macros and variables, many providers, `preview` and `push` | JavaScript surprises; one source of truth needed |
| ExternalDNS | Kubernetes controller | Records it created (tracked with TXT records) | Names follow Services, Ingresses, Gateways | Must not fight another tool over the same names |
| CloudFormation, Bicep | Provider-native templates | Declared records | Native to AWS or Azure | One provider only |

The ownership model decides how accidents happen. Terraform ignores
records it does not know about, which keeps hand-made records alive and
lets drift accumulate. OctoDNS and DNSControl make the file the whole
truth and delete the rest, which prevents drift but deletes anything you
forgot to import. OctoDNS refuses a plan that would update or delete more
than 30% of a zone of 10 or more records, and any change to the apex NS
set, unless you pass `--force`.

## When to use and when not to use

| Situation | Approach |
|---|---|
| One provider, small team | Managed anycast DNS, records in Terraform next to the resources they point at |
| A product that must survive a DNS provider outage | Two providers, kept identical by OctoDNS or DNSControl (or zone transfers where both support them), both in the delegation |
| A team or environment that needs its own DNS | Delegate a subdomain (`dev.example.com`) to a zone in its own account |
| Kubernetes services that come and go | ExternalDNS for those names, excluded from the main tool with `IGNORE` |
| Existing BIND servers, or a regulated network | Hidden primary with TSIG-signed transfers to managed secondaries |
| Many brands and zones with shared records | DNSControl or OctoDNS macros instead of copy-pasted resources |

Do not add a second provider before the zone is in code; two hand-edited
consoles drift within weeks. Do not let two tools manage the same names.
And do not run a self-hosted public authoritative server facing the
internet without anycast, DDoS capacity, and someone on call; use it as a
hidden primary instead.

## Practical examples

### Delegating dev.example.com to another account (Terraform)

```hcl
# infra/dns/delegate-dev.tf: dev.example.com lives in the dev account; example.com delegates to it
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  alias  = "prod"
  region = "us-east-1"
  assume_role {
    role_arn = "arn:aws:iam::111122223333:role/dns-admin"
  }
}

provider "aws" {
  alias  = "dev"
  region = "us-east-1"
  assume_role {
    role_arn = "arn:aws:iam::444455556666:role/dns-admin"
  }
}

data "aws_route53_zone" "parent" {
  provider = aws.prod
  name     = "example.com"
}

# The child zone, owned by the dev account
resource "aws_route53_zone" "dev" {
  provider = aws.dev
  name     = "dev.example.com"
}

# The zone cut: NS records in the parent that point at the child's four nameservers
resource "aws_route53_record" "dev_delegation" {
  provider = aws.prod
  zone_id  = data.aws_route53_zone.parent.zone_id
  name     = "dev.example.com"
  type     = "NS"
  ttl      = 3600
  records  = aws_route53_zone.dev.name_servers
}
```

- The dev team gets full control of `dev.example.com` without any access
  to the production zone; the only shared object is the NS record.
- Wiring `records` to the child's `name_servers` means a recreated child
  zone (which gets new nameservers) is re-delegated on the next apply
  instead of silently becoming lame. Route 53's reusable delegation sets
  (`aws_route53_delegation_set`) keep the same four nameservers across
  zones when that matters.
- If the child zone is DNSSEC-signed, the parent also needs its DS record
  (an `aws_route53_record` of type `DS`).

### One YAML source, two providers (OctoDNS)

```yaml
# config/production.yaml: one YAML source of truth, two providers that both serve example.com
providers:
  config:
    class: octodns.provider.yaml.YamlProvider
    directory: ./zones
    default_ttl: 3600
    enforce_order: true
  route53:
    class: octodns_route53.Route53Provider
    access_key_id: env/AWS_ACCESS_KEY_ID
    secret_access_key: env/AWS_SECRET_ACCESS_KEY
    session_token: env/AWS_SESSION_TOKEN
  cloudflare:
    class: octodns_cloudflare.CloudflareProvider
    token: env/CLOUDFLARE_API_TOKEN

zones:
  example.com.:
    sources:
      - config
    targets:
      - route53
      - cloudflare
```

```yaml
---
# zones/example.com.yaml: every record of example.com, applied to both providers
'':
  # Split authority: the apex NS set lists both providers' servers. Only Route 53
  # lets OctoDNS manage it; on Cloudflare, turn on multi-provider DNS instead.
  - octodns:
      included:
        - route53
    type: NS
    values:
      - ada.ns.cloudflare.com.
      - bob.ns.cloudflare.com.
      - ns-2048.awsdns-64.com.
      - ns-2049.awsdns-65.net.
      - ns-2050.awsdns-66.org.
      - ns-2051.awsdns-67.co.uk.
  - type: CAA
    values:
      - flags: 0
        tag: iodef
        value: mailto:security@example.com
      - flags: 0
        tag: issue
        value: letsencrypt.org
  - type: MX
    values:
      - exchange: mx1.mail.example.net.
        preference: 10
      - exchange: mx2.mail.example.net.
        preference: 20
  - type: TXT
    values:
      - v=spf1 include:_spf.mail.example.net -all
_dmarc:
  type: TXT
  value: v=DMARC1\; p=quarantine\; rua=mailto:dmarc-reports@example.com
api:
  - ttl: 60
    type: A
    values:
      - 198.51.100.20
      - 198.51.100.21
  - ttl: 60
    type: AAAA
    value: 2001:db8::20
www:
  ttl: 300
  type: CNAME
  value: taskflow-web.cdn.example.net.
```

```bash
# Install the core and the two provider plugins (versions current in November 2026)
pip install octodns==1.22.0 octodns-route53==1.3.1 octodns-cloudflare==2.0.1

octodns-validate --config-file=config/production.yaml        # schema, ordering, record rules
octodns-sync --config-file=config/production.yaml            # dry run: prints the plan per provider
octodns-sync --config-file=config/production.yaml --doit     # apply
octodns-dump --config-file=config/production.yaml --output-dir=import example.com. route53   # import a zone
```

```text
; example output of the dry run (trimmed)
* route53 (Route53Provider)
*   Create <NsRecord NS 3600, example.com., ['ada.ns.cloudflare.com.', 'bob.ns.cloudflare.com.', 'ns-2048.awsdns-64.com.', ...]>
*   Create <ARecord A 60, api.example.com., ['198.51.100.20', '198.51.100.21']>
*   Summary: Creates=8, Updates=0, Deletes=0, Existing=0, Meta=False
* cloudflare (CloudflareProvider)
*   Create <ARecord A 60, api.example.com., ['198.51.100.20', '198.51.100.21']>
*   Summary: Creates=7, Updates=0, Deletes=0, Existing=0, Meta=False
```

- `enforce_order` makes OctoDNS reject keys out of alphabetical order,
  which keeps diffs readable; values are written escaped (`\;` in TXT).
- `octodns.included` limits the apex NS record to Route 53, because
  Cloudflare's provider cannot manage apex NS. In Cloudflare, enable
  *multi-provider DNS* so its own apex NS answer includes the Route 53
  servers.
- Use the two nameserver names Cloudflare assigned to your zone and the
  four Route 53 gave you; the ones above are placeholders. Changing them
  later needs `--force`.

### Shared records, a delegation, and records another tool owns (DNSControl)

The migration lesson shows DNSControl pushing one zone to two providers.
This configuration adds what bigger setups need: shared record sets, a
CAA builder, a delegation, and boundaries with other tools.

```js
// dns/dnsconfig.js: two zones, shared mail records, a delegation, and records another tool owns
var MAIL = [
  MX("@", 10, "mx1.mail.example.net."),
  MX("@", 20, "mx2.mail.example.net."),
  TXT("@", "v=spf1 include:_spf.mail.example.net -all"),
  TXT("_dmarc", "v=DMARC1; p=quarantine; rua=mailto:dmarc-reports@example.com"),
];

DEFAULTS(DefaultTTL(3600));

D("example.com", REGISTRAR("none"),
  SERVICE("route53"),
  SERVICE("cloudflare"),
  MAIL,
  CAA_BUILDER({
    label: "@",
    iodef: "mailto:security@example.com",
    issue: ["letsencrypt.org", "amazon.com"],
    issuewild: "none",
  }),
  A("api", "198.51.100.20", TTL(60)),
  AAAA("api", "2001:db8::20", TTL(60)),
  CNAME("www", "taskflow-web.cdn.example.net."),
  // dev.example.com is a separate zone in another account: delegate it
  NS("dev", "ns-1.awsdns-01.org."),
  NS("dev", "ns-2.awsdns-02.net."),
  NS("dev", "ns-3.awsdns-03.com."),
  NS("dev", "ns-4.awsdns-04.co.uk."),
  // ExternalDNS creates records under k8s.example.com; never modify or delete them
  IGNORE("*.k8s", "A,AAAA,CNAME,TXT"),
);

D("example.net", REGISTRAR("none"),
  SERVICE("cloudflare"),
  NO_PURGE, // legacy zone: add and update, but never delete records not listed here
  MAIL,
  CNAME("www", "www.example.com."),
);
```

```bash
dnscontrol check            # syntax and rule checks, no network calls
dnscontrol preview          # per-provider diff (needs creds.json)
dnscontrol push             # apply
dnscontrol get-zones --format=js --out=draft.js route53 example.com   # import an existing zone
```

- This uses DNSControl 5's syntax: `REGISTRAR("name")` and
  `SERVICE("name")` refer to entries in `creds.json` (the older
  `NewRegistrar`, `NewDnsProvider`, and `DnsProvider` still work).
- `CAA_BUILDER` expands to four CAA records, including
  `0 issuewild ";"`, which forbids wildcard certificates.
- `IGNORE` draws the boundary with ExternalDNS; without it, every push
  would delete the records the cluster created, and the controller would
  recreate them, forever.

### A hidden primary with signed transfers (BIND)

```bash
# Generate a shared TSIG key (prints a key block to paste into named.conf on both sides)
tsig-keygen -a hmac-sha256 xfr-example
```

```text
// /etc/bind/named.conf.local on the hidden primary (BIND 9.18 or later)
key "xfr-example" {
    algorithm hmac-sha256;
    secret "<base64-secret-from-tsig-keygen>";
};

zone "example.com" {
    type primary;
    file "/var/lib/bind/example.com.zone";
    notify explicit;                                   // notify only the servers below
    also-notify { 192.0.2.53 key xfr-example; 198.51.100.53 key xfr-example; };
    allow-transfer { key xfr-example; };               // AXFR and IXFR only with the key
};
```

```bash
# From a secondary's address: a transfer without the key must be refused, with it must work
dig @203.0.113.5 example.com AXFR                                   # expect "Transfer failed"
dig @203.0.113.5 example.com AXFR -y hmac-sha256:xfr-example:<base64-secret> | tail -n 3
dig @203.0.113.5 example.com SOA +short                              # compare serials with the secondaries
```

Every provider you use as a secondary asks for the primary's address, the
key name, algorithm, and secret, and gives you the addresses its transfer
requests come from; allow only those in the primary's firewall.

## Best practices

- Keep the parent's NS set, the child's apex NS set, and any glue
  identical, and check them after every change.
- Use managed anycast DNS for public zones; self-host only as a hidden
  primary.
- Delegate subdomains to separate zones for separate teams or
  environments, wired so the delegation follows the child zone.
- Choose TTLs per record from the failover and cost math, and raise them
  again after migrations.
- Keep every zone in code with exactly one tool owning each name; mark
  boundaries with `IGNORE`, `NO_PURGE`, or `octodns.excluded`.
- Run a plan or preview on every pull request and apply only from the
  main branch.
- For two providers, prefer API sync from code unless both support zone
  transfers and DNSSEC is signed at the primary.
- Monitor SOA serials on every nameserver, and alert when they differ for
  longer than one sync interval.

## In production

- **Some users cannot resolve a new name; others can.**
  *Detect:* `dig @` each nameserver from the delegation; one provider
  returns NXDOMAIN. *Cause:* the record was added by hand at one provider,
  or the sync job failed. *Fix:* add it through the tool, re-run the sync,
  and alert on per-provider differences.
- **Secondaries keep serving yesterday's data.**
  *Detect:* SOA serials differ between primary and secondaries.
  *Cause:* the serial was not incremented, NOTIFY is blocked by a
  firewall, or TSIG fails with `BADTIME` because a clock drifted.
  *Fix:* bump the serial, open NOTIFY and transfer ports from the
  provider's ranges, and run NTP on the primary.
- **Lookups for a delegated subdomain fail after a rebuild.**
  *Detect:* `dig +trace api.dev.example.com` shows the parent pointing
  at nameservers that answer `REFUSED`. *Cause:* the child zone was
  recreated with new nameservers and the parent's NS record was not
  updated. *Fix:* update the delegation, wire it to the child zone in
  code, or use a reusable delegation set.
- **A DNS-as-code push deletes records nobody declared.**
  *Detect:* the plan shows many deletes; OctoDNS stops with "Too many
  deletes". *Cause:* records created by hand or by another system were
  never imported. *Fix:* import them (`octodns-dump`, `dnscontrol
  get-zones`), or mark them with `IGNORE` or `excluded`; never use
  `--force` to get past this check without reading the plan.
- **Resolution slows down for a fraction of users.**
  *Detect:* `dig @` each listed nameserver: one times out. *Cause:* a lame
  or unreachable server left in the delegation. *Fix:* remove it at the
  registrar and from the apex NS set.
- **The DNS bill jumped after a migration.**
  *Detect:* query counts per record. *Cause:* TTLs lowered for the move and
  never raised. *Fix:* raise them (the math above shows the factor).

## Important terminology

- **Zone and zone cut:** The part of the namespace one set of servers
  answers for, and the boundary where a parent delegates to a child.
- **Referral:** A response without `aa` that names the next zone's
  nameservers.
- **Glue:** Address records for in-domain nameservers, stored in the
  parent so resolvers can reach them.
- **Lame delegation:** A listed nameserver that does not serve the zone.
- **NODATA and NXDOMAIN:** The name exists without that type, or the
  name does not exist.
- **SOA serial:** The zone version number secondaries compare.
- **AXFR, IXFR, NOTIFY, TSIG:** Full transfer, incremental transfer,
  change notification, and transfer authentication.
- **Hidden primary:** A primary that only secondaries know about.
- **Split authority / multi-provider DNS:** One zone served by two
  providers that both appear in the delegation.
- **Ownership model:** Whether a DNS-as-code tool manages only declared
  records or the whole zone.

## Common mistakes and misconceptions

- Changing a nameserver's IP without updating its glue at the registrar.
- Assuming anycast within one provider is the same as two providers.
- Editing a record in a console when the zone is in code.
- Letting two tools (or a tool and ExternalDNS) manage the same names.
- Lowering a serial and wondering why secondaries ignore the change.
- Expecting a new name to work instantly for people who looked it up
  before it existed (negative caching).
- Setting very low TTLs everywhere "for flexibility" and paying for it in
  queries and in exposure to provider outages.
- Forgetting that OctoDNS and DNSControl delete records that are not in
  the file.

## Revision questions

1. Why does `ns1.example.com` need glue in the `.com` zone while
   `ns1.dns-host-b.example.net` does not?
2. How do you tell a referral from an authoritative answer in `dig`
   output, and NODATA from NXDOMAIN?
3. With Route 53's default SOA, how long can a resolver cache an NXDOMAIN
   for `beta.example.com`, and why that number? (900 seconds: the smaller
   of the SOA TTL, 900, and the minimum field, 86,400.)
4. 30,000 resolver caches look up `api.example.com`. How many daily
   queries reach your nameservers with a TTL of 60 seconds, and with 600?
   (43.2 million; 4.32 million.)
5. Your hidden primary has been down for ten days with EXPIRE set to 14
   days. What happens in four days, and what should you do now?
6. Why can't Route 53 be a zone-transfer secondary of your BIND primary,
   and what is the alternative?
7. Compare how Terraform and OctoDNS treat a record someone created in
   the console.
8. How would you give the dev team full control of `dev.example.com`
   without access to the production zone?

## Further learning

- [RFC 1034: Domain Names, Concepts and Facilities (section 4.3.2)](https://www.rfc-editor.org/rfc/rfc1034)
- [RFC 2308: Negative Caching of DNS Queries](https://www.rfc-editor.org/rfc/rfc2308)
- [RFC 9471: DNS Glue Requirements in Referral Responses](https://www.rfc-editor.org/rfc/rfc9471.html)
- [RFC 9103: DNS Zone Transfer over TLS](https://www.rfc-editor.org/rfc/rfc9103)
- [OctoDNS documentation](https://octodns.readthedocs.io/en/latest/)
- [DNSControl documentation](https://docs.dnscontrol.org/)
- [Terraform AWS provider: aws_route53_record](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/route53_record)
- Next: [DNSSEC, CAA and DNS security](dnssec-caa-and-dns-security.md). Back to the [domains and DNS configuration overview](../domains-and-dns-configuration.md).
