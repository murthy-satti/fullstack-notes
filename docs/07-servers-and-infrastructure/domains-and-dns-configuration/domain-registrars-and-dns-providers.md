# Domain Registrars and DNS Providers

Two purchases sit underneath every hostname TaskFlow uses: the
**registration** of `example.com`, bought from a registrar and renewed every
year, and the **DNS hosting** that answers queries for it. This lesson
explains the organisations behind them, the kinds of top-level domains,
what you pay for, and how transfers work under the current ICANN policy,
then compares the real registrars and DNS hosts and says which to pick.

The roles of registrant, registrar, registry, and DNS host, RDAP lookups,
and the expiry timeline are introduced in
[domains and DNS records](../../08-devops-and-deployment/domains-dns-and-email/domains-and-dns-records.md);
this lesson goes deeper into the market and the choice.

## Why it matters

The registrar holds the keys to everything: whoever controls the
registrar account can point the domain's nameservers anywhere, and from
then on controls the website, the API, inbound mail, and every
certificate authority's domain-validation check. A registrar that lets
renewal fail, sells to another company, or offers weak account security is
a risk to the whole product, not just to a web page.

The DNS host decides how fast and reliably every lookup is answered,
which routing and automation features you get, and how hard it is to
leave. The two choices are independent, and choosing either by
first-year price is the classic mistake: renewal prices, lock-in, and
account security matter for the next ten years.

## Real-world usage

- **Registrars change hands.** Google sold its Google Domains business:
  according to Google's
  [Squarespace purchase FAQ](https://support.google.com/domains), all
  Google Domains users became Squarespace customers when the deal closed
  on 7 September 2023, and every domain had been migrated by 10 July 2024:
  same names, new registrar, new prices and settings to review.
- **At-cost registration with a condition.** Cloudflare's
  [Registrar FAQ](https://developers.cloudflare.com/registrar/faq/) says
  it sells domains "at cost: you pay the registry and ICANN list price
  with no markup", and also that "all domains on Cloudflare Registrar use
  Cloudflare nameservers"; to use another DNS host you must move the
  domain to another registrar.
- **The TLD list is growing again.** ICANN's
  [2026 Round closing announcement](https://www.icann.org/en/announcements/details/icann-2026-round-closes-with-more-than-1600-new-gtld-applications-13-08-2026-en)
  reports more than 1,600 applications for new generic TLDs in the window
  that ran from 30 April to 12 August 2026; the 2012 round added more than
  1,200.
- **Locks at the registry.** Verisign's
  [Registry Lock](https://www.verisign.com/resources/registrar-resources/registry-lock)
  service for `.com` and `.net`, offered through participating
  registrars, blocks changes until Verisign verifies the request out of
  band by phone with a security phrase.

**Popular tools and providers:** registrars Cloudflare Registrar,
Porkbun, Namecheap, Squarespace Domains, GoDaddy, Amazon Route 53
Domains, Gandi, MarkMonitor, and CSC; DNS hosts Amazon Route 53,
Cloudflare DNS, Azure DNS, Google Cloud DNS, IBM NS1 Connect, DNSimple,
Bunny DNS, Akamai Edge DNS, and the DNS included by registrars; tools
such as RDAP clients, `dig`, and Terraform.

## How it works

### Who runs the domain system

![Diagram: ICANN sets gTLD policy, accredits registrars, and signs registry agreements; IANA, run by PTI, keeps every TLD's NS and DS in the root zone. The registry operator for .com runs the only database of its names behind an EPP server and publishes delegations; an accredited registrar is the EPP client that creates, renews, updates, and transfers names, paying wholesale plus an ICANN fee, and resellers sell through a registrar's API. The registrant pays yearly and chooses nameservers; a separately chosen DNS host serves the zone, and the registry's delegation sends resolvers to it.](domain-industry-roles.svg)

| Organisation | Controls | You deal with it when |
|---|---|---|
| ICANN | Policy for generic TLDs, registrar accreditation (the RAA), registry contracts | Rarely; its policies set your rights on renewal, expiry, and transfer |
| IANA (operated by PTI) | The root zone: which TLDs exist and their nameservers | Never directly |
| Registry operator | One TLD's database and nameservers (`.com` is run by Verisign) | Through your registrar; registry lock is a registry service |
| Registrar | Your account, payment, locks, and the EPP commands sent to the registry | Every renewal, nameserver change, and transfer |
| Reseller | A storefront on top of a registrar (many hosting companies) | Support goes through the reseller, but the registrar of record is someone else |
| DNS host | The authoritative nameservers for your zone | Every record change |

Registrars send the registry **EPP** (RFC 5730) commands: `create`,
`renew`, `update` (nameservers, DS records, status codes), and
`transfer`. The registrar's dashboard is only a view of the registry's
database, so RDAP at the registry shows what is really set. Country-code
registries set their own policies, so ICANN's transfer and expiry rules
below apply to generic TLDs only.

### TLD types and what they mean for you

| Type | Examples | Who sets the rules | What to check |
|---|---|---|---|
| Legacy generic | `.com`, `.net`, `.org` | ICANN contract with the registry | The renewal price, and that the name is not a premium name |
| New generic (2012 round and later) | `.app`, `.dev`, `.shop`, `.xyz`, `.cloud` | ICANN contract; each registry sets prices | Premium pricing on short names; HSTS preload on some |
| Country code (ccTLD) | `.uk`, `.de`, `.in`, `.us`, `.io`, `.co`, `.ai` | The national registry | Eligibility (`.us` needs a US nexus, `.eu` an EU or EEA link), privacy and transfer rules, political risk |
| Sponsored or restricted | `.gov`, `.edu`, `.bank` | A sponsor or community | Proof that you qualify |
| Brand | Single-company TLDs such as `.google` | The brand owner | Not for sale to others |
| Infrastructure and reserved | `.arpa`; `.test`, `.example`, `.invalid`, `.localhost`; `.internal` | IANA, IETF, ICANN | Never register-able; `.internal` is reserved for private networks |

Details that bite developers:

- **HSTS-preloaded TLDs.** Google added whole TLDs it runs, starting
  with `.foo` and `.dev`, to the browsers' HSTS preload list
  ([Google security blog](https://security.googleblog.com/2017/09/broadening-hsts-to-secure-more-of-web.html));
  `.app` and `.page` are preloaded too. Every name under them is
  HTTPS-only before the first visit, so a staging site needs a valid
  certificate; there is no plain HTTP fallback, ever.
- **Invented internal TLDs become real.** `.dev` was a popular
  "internal" suffix before Google's registry launched it as a public TLD,
  and the 2026 round may create more. Internal names belong under a
  domain you own or under the reserved `.internal`; see
  [private DNS and split horizon](private-dns-and-split-horizon.md).
- **ccTLDs follow ISO 3166.** ICANN's
  [post on the Chagos Archipelago and .io](https://www.icann.org/en/blogs/details/the-chagos-archipelago-and-the-io-domain-14-11-2024-en)
  explains that country codes come from ISO 3166-1 and that, if a code
  is removed, a retirement policy starts a five-year phase-out window
  that "might be extended". A popular ccTLD is still a country's TLD.
- **Premium and lookalike names.** Registries may charge premium
  prices (sometimes every renewal) for short names, and internationalised
  names are stored as Punycode (`xn--...`), which phishers use for
  lookalikes of your brand.

### What you pay for

A registration is billed per domain-year: the registry's wholesale price
(for `.com`, a 2020 contract amendment allows rises of up to 7% a year in
four of every six years), a small ICANN fee for generic TLDs, and the
registrar's margin, which is where registrars differ: at cost, a thin
margin, or a discounted first year followed by higher renewals.
Transfers usually charge (and add) a year; restoring a name in redemption
costs far more than renewing on time; registry lock and premium DNS are
paid extras. WHOIS privacy is free at most retail registrars.

DNS hosting uses three models:

- **Free plans** (Cloudflare, Bunny DNS, most registrars): no charge per
  query; limits on records or features instead.
- **Pay per zone plus per query** (Route 53, Azure DNS, Google Cloud
  DNS): a monthly charge per hosted zone and a charge per million
  queries, higher for routing policies such as latency or geolocation.
  Cheap for small zones; grows with traffic and with short TTLs, as the
  [TTL math](authoritative-dns-hosting-and-dns-as-code.md#ttl-and-query-volume-math)
  shows.
- **Subscriptions and contracts** (DNSimple plans, IBM NS1 Connect,
  Cloudflare Enterprise): a fixed fee covering a query volume and
  features such as traffic steering, secondary DNS, and support.

Cheaper to more expensive, for a typical small company:

```text
Registration   Cloudflare Registrar (at cost) ~ Porkbun < Namecheap, Route 53 Domains
               < Squarespace, GoDaddy renewals < corporate registrars (MarkMonitor, CSC)
DNS hosting    Cloudflare Free, Bunny DNS, registrar DNS < Route 53, Azure DNS, Cloud DNS (usage)
               < DNSimple plans < IBM NS1 Connect, Cloudflare Enterprise (contracts)
```

### Renewal, expiry, and grace periods

The lifecycle is drawn in
[domains and DNS records](../../08-devops-and-deployment/domains-dns-and-email/domains-and-dns-records.md#domain-lifecycle-locks-and-transfers);
the grace-period statuses RDAP shows along the way, per ICANN's
[EPP status codes](https://www.icann.org/resources/pages/epp-status-codes-2014-06-16-en):

| Status | Meaning |
|---|---|
| `addPeriod` | The first several days after registration; a deletion now may be refunded |
| `autoRenewPeriod` | The registry renewed the name automatically at expiry; the registrar has a limited time to charge you or delete it |
| `redemptionPeriod` | Deletion requested; 30 days in which only the previous registrant can restore it, at a much higher price than a renewal |
| `pendingDelete` | After redemption; several days later the name is released to anyone |

### Transfers between registrars

![Diagram: a transfer sequence. The registrant removes the lock and gets the AuthInfo code from the losing registrar within 5 days, then requests the transfer at the gaining registrar, which sends an EPP transfer request to the registry; the registry notifies the losing registrar, which confirms with the registrant within 24 hours and acknowledges or refuses, with silence for 5 days counting as approval; the registry completes the transfer and adds a year. Transfers are refused within 60 days of registration, a previous transfer, or a registrant change, while locked, or with a wrong code; DNS is untouched, so move DNS hosting first if the old registrar hosts it.](domain-transfer-sequence.svg)

Under ICANN's current
[Transfer Policy](https://www.icann.org/resources/pages/transfer-policy-2024-02-21-en)
(the 2024 version, mandatory since 21 August 2025):

- The **AuthInfo code** (the "EPP code") must reach you within five
  calendar days unless you can generate it in the dashboard.
- The registrar of record confirms within 24 hours; if it neither
  approves nor refuses within five calendar days, the registry approves.
- A registrar may refuse within 60 days of creation or a previous
  transfer, and must lock transfers for 60 days after a change of
  registrant unless you opted out beforehand.
- A completed transfer adds one year, up to a ten-year total.

Policy is changing: in June 2026 the ICANN Board adopted the Transfer
Policy Review recommendations (Resolution 2026.06.07.04). Among them, the
code becomes a single-use **Transfer Authorization Code** that the
registry verifies, and a 720-hour (30-day) restriction follows a
completed transfer. They take effect only after ICANN's implementation
work finishes, so watch your registrar's notices.

Move DNS hosting before the registration if the old registrar also
hosts your DNS, remove the DS record first if the DNS host changes too
(see [DNS migrations and troubleshooting](../../08-devops-and-deployment/domains-dns-and-email/dns-migrations-and-troubleshooting.md)),
and never start a transfer close to expiry.

### Registrar options

**Cloudflare Registrar.** An accredited registrar inside the Cloudflare
dashboard that sells at the registry and ICANN price with no markup, with
WHOIS redaction and one-click DNSSEC (it publishes the DS record for
you). The catch is lock-in: the zone must use Cloudflare nameservers
(custom nameserver names only on Business and Enterprise), and only a
subset of TLDs is offered. Best for teams already on Cloudflare.

**Porkbun.** A low-margin retail registrar: free WHOIS privacy where the
TLD allows it, free DNS, an API, and free Let's Encrypt certificates for
domains on its nameservers. Any nameservers are allowed. Good for side
projects and startups that want low renewals and freedom to host DNS
anywhere.

**Namecheap.** A large retail registrar with free domain privacy for as
long as you stay a customer (where the TLD allows it), free BasicDNS,
and a paid PremiumDNS add-on with anycast and an uptime SLA. Compare its
first-year discounts with renewal prices.

**Squarespace Domains.** The registrar that absorbed Google Domains;
migrated names have renewed at Squarespace's standard rates since
September 2024. Registration, DNS, and privacy sit in a Squarespace
account built around its site builder.

**GoDaddy.** One of the largest retail registrars, with hosting, email,
and site builders around it, frequent first-year promotions, and many
add-ons. Technically there is no lock-in, but read renewal prices and
what each bundle includes.

**Amazon Route 53 Domains.** Registration inside AWS. The registrar of
record is Amazon Registrar, Inc. or AWS's partner Gandi, depending on
the TLD; billing is on the AWS invoice, and contacts, auto-renew, the
transfer lock, and nameservers are all available through the API,
CloudFormation, and Terraform, under IAM and CloudTrail.

**Gandi.** A long-established French registrar, part of the group now
called Your.Online (formed by a 2023 merger), with a wide TLD range, LiveDNS, and an API; in 2023 it
ended the free mailboxes that used to come with every domain.

**Corporate registrars (MarkMonitor, CSC, and similar).** Built for brand
protection: registry lock on supported TLDs, changes verified with named
contacts, portfolio management, and lookalike monitoring, under a
contract. For banks, healthcare, and any company whose domain is a
high-value target.

### DNS hosting options

**Amazon Route 53.** AWS's anycast authoritative DNS. Each public zone
gets four nameservers in four TLDs (`.com`, `.net`, `.org`, `.co.uk`),
so one TLD's trouble cannot take all four out, and changes reach them
"within 60 seconds under normal conditions". It offers apex alias
records, routing policies with health checks, private hosted zones, and
DNSSEC with the key-signing key in AWS KMS. Hosted zone tiers are new:
the free `STANDARD` tier rejects broken NS records, and the paid
`ADVANCED` tier adds change history and guardrails that refuse to delete
records still receiving queries. Route 53 has no zone transfers in or
out, so a second provider is kept in sync through APIs. Credits apply
whenever monthly uptime falls below 100%. Billing is per zone plus per
query; alias queries to AWS resources such as load balancers are free.

**Cloudflare DNS.** Anycast DNS from every Cloudflare location, where
records can also be proxied through its CDN and WAF (see
[connecting domains to hosting](../../08-devops-and-deployment/domains-dns-and-email/connecting-domains-to-hosting.md)).
CNAME flattening, DNSSEC (including multi-signer), an API, and a
Terraform provider come on every plan, with no query charges on Free,
Pro, and Business. Free zones created since September 2024 hold up to
200 records, and zone transfers (in either direction) are Enterprise
only.

**Azure DNS.** Zones are Azure Resource Manager resources with four
anycast nameservers, RBAC, activity logs, and resource locks. Alias
records point at Azure public IPs, Traffic Manager, and Front Door or CDN
endpoints; DNSSEC has been generally available since February 2025
(ECDSA P-256, automatic ZSK rollover). There are no zone transfers and
no domain sales, and routing lives in a separate service, Traffic
Manager. SLA 100%; billed per zone plus per query.

**Google Cloud DNS.** Public, private, forwarding, and peering zones
under project IAM; routing policies (weighted round robin, geolocation,
failover); managed DNSSEC that defaults to RSA/SHA-256 with ECDSA P-256
available; response policies for private networks. SLA 100% for serving
from at least one nameserver; billed per zone plus per query.

**IBM NS1 Connect.** Managed DNS built for traffic steering: each record
can run a **filter chain** that chooses answers by geography, latency,
health, weights, or capacity. It can be primary or secondary (no
steering on secondary zones). Subscription pricing by query volume and
features.

**DNSimple.** A developer-oriented registrar and DNS host with ALIAS
records, an API and Terraform provider, outbound zone transfers to
secondaries, and inbound secondary zones on higher plans, on
subscription pricing.

**Bunny DNS.** The Bunny.net CDN's DNS, with smart records (geographic
or latency-based answers), scriptable DNS in JavaScript, health
monitoring, and DNSSEC. Free since June 2026 for up to 500 domains per
account, with no query fees (a small monthly account minimum applies).

**Registrar DNS.** The DNS included with a registration. Some are
anycast with an API and DNSSEC, some are basic; either way DNS and
registration fail together if that one account is compromised.

### Options compared

Registrars:

| Option | What it is | Pricing model | Free extras | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|
| Cloudflare Registrar | At-cost registrar inside Cloudflare | Registry + ICANN price, no markup | Redaction, DNSSEC | Lowest renewals, simple | Cloudflare nameservers required, subset of TLDs | High (DNS host fixed) |
| Porkbun | Low-margin retail registrar | Low list price | Privacy, DNS, TLS certificates | Cheap renewals, API | No registry lock or enterprise features | Low |
| Namecheap | Large retail registrar | Promotions, then list price | Privacy, BasicDNS | Wide TLD range | Renewals above first year | Low |
| Squarespace Domains | Registrar plus site builder | List price | Privacy, DNS | Former Google Domains home | Built around its site builder, not automation | Low |
| GoDaddy | Large retail registrar | Promotions, add-ons | Varies by bundle | One-stop shop | Upsells, renewal prices | Low |
| Route 53 Domains | Registrar inside AWS | Fixed price per TLD on the AWS bill | Privacy | IAM, CloudTrail, IaC | Not the cheapest; check that your TLD is on its list | Low |
| Gandi | European registrar | List price | Privacy, LiveDNS | TLD range, API | Mailboxes became paid add-ons in 2023 | Low |
| MarkMonitor, CSC | Corporate brand registrars | Contract | Registry lock, monitoring | Strongest protection | Most expensive, slower changes | Contractual |

DNS hosts:

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| Route 53 | AWS anycast DNS | Records, policies, health checks | Automatic | Per zone + per query; alias to AWS free | No | Alias, routing policies, private zones, IAM | No AXFR; per-query cost | Medium (alias, routing policies) |
| Cloudflare DNS | Anycast DNS + optional proxy | Records, proxy settings | Automatic | Free to Business; Enterprise contract | Yes, full DNS | Free, fast, proxy, DNSSEC | NS required for some products; AXFR Enterprise-only | Medium (proxy features) |
| Azure DNS | ARM-managed anycast DNS | Records, RBAC, locks | Automatic | Per zone + per query | No | RBAC, resource locks, aliases | No AXFR; routing via Traffic Manager | Medium |
| Google Cloud DNS | Google anycast DNS | Records, policies, private zones | Automatic | Per zone + per query | No | 100% SLA, routing and private zones | RSA default for DNSSEC; GCP-centric | Medium |
| IBM NS1 Connect | Steering-focused managed DNS | Records, filter chains | Automatic | Subscription | No | Advanced steering, secondary support | Cost, complexity | Medium to high |
| DNSimple | Developer DNS + registrar | Records, API | Automatic | Subscription | No | API, ALIAS, secondary DNS | Smaller network than hyperscalers | Low |
| Bunny DNS | CDN provider's DNS | Records, smart records | Automatic | Free DNS, account minimum | Yes | Free, geo and latency answers | Younger product | Low to medium |
| Registrar DNS | DNS bundled with the domain | Records | Varies | Included | Yes | Zero setup | Basic, shares fate with the registrar | Low |

## When to use and when not to use

Separate the registrar from the DNS host when you need DNS features,
a second provider, or the zone in code; keep them together (Cloudflare
for both, or Route 53 for both) when one account and one bill matter
more than independence. Never register production domains in a personal
account.

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | Porkbun or Cloudflare Registrar, with Cloudflare DNS | Namecheap with its free DNS | Low renewals, free DNS with DNSSEC; Cloudflare's lock-in hardly matters here |
| Early startup | Cloudflare Registrar and DNS, or a low-margin registrar plus Cloudflare DNS | Route 53 Domains and Route 53 if everything runs on AWS | Free, fast DNS with an API and Terraform provider; one place for CDN and WAF later |
| Steady high traffic | Route 53, Cloud DNS, or Azure DNS with records in code, plus a second provider kept in sync | Cloudflare (Enterprise for zone transfers) | Hyperscaler SLAs and IAM; two providers survive a provider-wide outage |
| Spiky traffic | Any anycast DNS with TTLs of 60 to 300 s on records you may move | Cloudflare free plan to avoid per-query charges during spikes | Query billing follows traffic and short TTLs; free plans remove that variable |
| Global audience | Route 53 latency routing, Cloud DNS geolocation, or IBM NS1 Connect steering | Bunny DNS smart records, or a global load balancer behind one name | DNS steering per resolver location; see [global traffic management](../../08-devops-and-deployment/load-balancing-and-multi-server/global-traffic-management.md) |
| Compliance-heavy | Corporate registrar with registry lock; Route 53 (on AWS's HIPAA eligible services list) or another cloud DNS under your existing agreements | Route 53 Domains with locks, MFA, and CloudTrail | Registry lock blocks hijacking; DNS rarely holds regulated data, but audit trails do matter |
| Very high query volume | Cloudflare or a contracted provider (IBM NS1 Connect, Cloudflare Enterprise) | A hyperscaler with longer TTLs and negative-caching tuning | Per-query billing grows linearly; contracts and free plans flatten it |
| Team with no ops people | Cloudflare Registrar and DNS | Squarespace or the registrar's DNS for a simple site | Auto-renew, DNSSEC, and certificates mostly handled for you |

![Diagram: a decision tree. High-value or regulated domain: a corporate registrar with registry lock and two DNS providers. Cloudflare already the CDN or WAF: Cloudflare Registrar and DNS, at cost but tied to Cloudflare nameservers. All-in on one cloud and its IaC: that cloud's DNS with any good registrar. Traffic steering or two providers at scale: IBM NS1 Connect, or Route 53 plus Cloudflare as code. Otherwise: a low-margin registrar such as Porkbun or Namecheap with Cloudflare, Bunny DNS, or registrar DNS.](registrar-and-dns-host-decision.svg)

## Practical examples

### Monitoring every domain you own with RDAP

Expiry, locks, nameservers, and the DNSSEC flag are all in RDAP. This
script checks a list of domains and exits with code 1 when any needs
attention, so a scheduled CI job or cron can alert on it. It uses only
Node.js built-ins (Node 22 or later).

```js
// scripts/check-domains.mjs: RDAP checks for every domain you own (expiry, locks, nameservers, DNSSEC)
// usage: node scripts/check-domains.mjs domains.json   (exit code 1 if any domain needs attention)
import { readFile } from "node:fs/promises";

const BOOTSTRAP_URL = process.env.RDAP_BOOTSTRAP_URL ?? "https://data.iana.org/rdap/dns.json";
const WARN_DAYS = Number(process.env.WARN_DAYS ?? 60);
// RDAP spells EPP statuses in words (RFC 8056): clientTransferProhibited -> "client transfer prohibited"
const LOCKS = ["transfer", "delete", "update"].map((op) => `client ${op} prohibited`);

async function getJson(url) {
  const res = await fetch(url, {
    headers: { accept: "application/rdap+json" },
    signal: AbortSignal.timeout(10_000),
  });
  if (!res.ok) throw new Error(`${url}: HTTP ${res.status}`);
  return res.json();
}

// IANA's bootstrap file maps TLDs to RDAP base URLs: { services: [[["com","net"], ["https://..."]], ...] }
function rdapBaseFor(domain, bootstrap) {
  const tld = domain.toLowerCase().split(".").pop();
  const service = bootstrap.services.find(([tlds]) => tlds.includes(tld));
  if (!service) throw new Error(`no RDAP service listed for .${tld}`);
  return service[1][0].replace(/\/?$/, "/");
}

function check(want, rdap) {
  const problems = [];
  const status = rdap.status ?? [];
  for (const lock of LOCKS) if (!status.includes(lock)) problems.push(`missing lock "${lock}"`);
  if (status.some((s) => /redemption|pending delete/.test(s))) problems.push(`being deleted: ${status}`);

  const expiry = rdap.events?.find((e) => e.eventAction === "expiration")?.eventDate;
  const days = expiry ? Math.floor((Date.parse(expiry) - Date.now()) / 86_400_000) : null;
  if (days === null) problems.push("no expiration date published");
  else if (days < WARN_DAYS) problems.push(`expires in ${days} days (${expiry})`);

  const ns = (rdap.nameservers ?? []).map((n) => n.ldhName.toLowerCase().replace(/\.$/, "")).sort();
  const expected = (want.nameservers ?? []).map((n) => n.toLowerCase()).sort();
  if (want.nameservers && ns.join() !== expected.join()) problems.push(`nameservers are [${ns.join(", ")}]`);

  const signed = Boolean(rdap.secureDNS?.delegationSigned);
  if (want.dnssec !== undefined && signed !== want.dnssec) problems.push(`DNSSEC is ${signed ? "on" : "off"}`);
  return { days, problems };
}

const domains = JSON.parse(await readFile(process.argv[2] ?? "domains.json", "utf8"));
const bootstrap = await getJson(BOOTSTRAP_URL);
let failed = false;

for (const want of domains) {
  try {
    const { days, problems } = check(want, await getJson(`${rdapBaseFor(want.domain, bootstrap)}domain/${want.domain}`));
    failed ||= problems.length > 0;
    console.log(`${problems.length ? "FAIL" : "ok  "} ${want.domain} (${days ?? "?"} days left)`);
    for (const p of problems) console.log(`     - ${p}`);
  } catch (err) {
    failed = true;
    console.log(`FAIL ${want.domain}: ${err.message}`);
  }
}
process.exitCode = failed ? 1 : 0;
```

The input file, `domains.json`:

```json
[
  { "domain": "example.com", "nameservers": ["ns1.dns-host-a.example.net", "ns2.dns-host-b.example.net"], "dnssec": true },
  { "domain": "example.org", "nameservers": ["ns1.dns-host-a.example.net", "ns2.dns-host-b.example.net"], "dnssec": true }
]
```

Output against a local test server that imitates two RDAP servers:

```text
ok   example.com (399 days left)
FAIL example.org (19 days left)
     - missing lock "client delete prohibited"
     - missing lock "client update prohibited"
     - expires in 19 days (2026-12-18T17:22:25.335Z)
     - nameservers are [ns1.old-dns.example.net]
     - DNSSEC is off
```

- The nameserver check is what catches a hijack: an attacker who gets
  into the registrar account changes the NS set first.
- The checks run one at a time on purpose (RDAP servers rate-limit),
  and a ccTLD that publishes no expiry date is reported, not passed.

### Registration settings as code (Route 53 Domains)

```hcl
# infra/domains/example-com.tf: the zone and the registration settings of example.com, as code
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

# The Route 53 Domains API is served from us-east-1
provider "aws" {
  region = "us-east-1"
}

resource "aws_route53_zone" "main" {
  name = "example.com"

  lifecycle {
    prevent_destroy = true # deleting the zone would change its nameservers
  }
}

# Adopts a domain already registered through Route 53; terraform destroy does not delete it
resource "aws_route53domains_registered_domain" "main" {
  domain_name   = "example.com"
  auto_renew    = true
  transfer_lock = true

  # Point the registration at the hosted zone's four nameservers
  dynamic "name_server" {
    for_each = toset(aws_route53_zone.main.name_servers)
    content {
      name = name_server.value
    }
  }

  tags = {
    owner = "platform-team"
  }
}
```

- `aws_route53domains_registered_domain` "adopts" an existing
  registration: Terraform manages auto-renew, the transfer lock, and the
  nameservers, and `terraform destroy` only removes it from state. Use
  `aws_route53domains_domain` only if you want Terraform to register (and
  deregister) names.
- Wiring the nameservers to the zone's output means a recreated zone can
  never silently leave the registration pointing at old servers; the
  `prevent_destroy` lifecycle rule stops that recreation in the first
  place.

### Before a registrar transfer

```bash
# 1. Status, expiry, and DNSSEC as the registry sees them
curl -s https://rdap.verisign.com/com/v1/domain/example.com \
  | jq '{status, dnssec: .secureDNS.delegationSigned,
         expires: [.events[] | select(.eventAction == "expiration") | .eventDate][0]}'

# 2. Which nameservers are delegated, and do they belong to a DNS host that stays?
dig +norecurse +noall +authority NS example.com @a.gtld-servers.net

# 3. Is the DNS host the old registrar's free DNS? Then move DNS first.
dig +short SOA example.com
```

Then unlock and request the code at the old registrar, start the
transfer at the new one, approve the confirmation email, and turn the
lock back on afterwards.

## Best practices

- Choose the registrar for account security, lock options, and renewal
  price; choose the DNS host for features and reliability; document both
  with named owners.
- Hold production domains in a company account with MFA (security keys
  for administrators), a role mailbox as registrant email, and few
  administrators.
- Turn on auto-renew, keep a valid payment method, and register critical
  domains for several years.
- Keep all three client locks on; add registry lock for the main domain
  when the registrar offers it.
- Monitor every domain with RDAP: expiry, locks, nameservers, and the
  DNSSEC flag.
- Check TLD eligibility rules and HSTS preloading before choosing a TLD.
- Keep DNS in code, and transfer registrations well before expiry.

## In production

- **The domain expires although auto-renew was on.**
  *Detect:* RDAP shows `autoRenewPeriod` or `redemptionPeriod`; the site
  returns the registrar's parking page. *Cause:* the card expired or the
  renewal emails went to a former employee. *Fix:* renew or restore
  immediately, move contacts to a role mailbox, and add the RDAP expiry
  check.
- **The registrar refuses a transfer.**
  *Detect:* the gaining registrar reports a NACK or "transfer
  prohibited". *Cause:* a client lock still on, the 60-day window after
  registration or a registrant change, or a wrong or expired code.
  *Fix:* check status codes in RDAP, remove the lock, request a new
  code, or wait out the window.
- **Everything breaks right after a transfer completes.**
  *Detect:* `dig +trace` shows nameservers that no longer answer, or
  `SERVFAIL` from validating resolvers. *Cause:* the old registrar's free
  DNS was switched off, or DNSSEC keys changed with it. *Fix:* point the
  nameservers at a working DNS host with the full zone; next time move
  DNS first and remove the DS record before changing DNS hosts.
- **Nameservers changed overnight and nobody on the team did it.**
  *Detect:* the RDAP monitor reports unexpected nameservers; traffic
  goes to unknown IPs. *Cause:* a compromised registrar account or a
  social-engineered support request. *Fix:* treat it as a security
  incident: contact the registrar's abuse team, restore the NS set,
  rotate credentials, and add registry lock (see
  [DNSSEC, CAA and DNS security](dnssec-caa-and-dns-security.md)).

## Important terminology

- **Registry operator:** The company running one TLD's database and
  nameservers.
- **Registrar of record:** The registrar currently responsible for a
  name at the registry.
- **EPP:** The protocol registrars use to create, renew, update, and
  transfer names at a registry.
- **gTLD and ccTLD:** Generic top-level domains under ICANN contracts,
  and two-letter country-code TLDs under national policies.
- **HSTS-preloaded TLD:** A TLD whose every name browsers will only
  contact over HTTPS.
- **AuthInfo code (Transfer Authorization Code):** The secret that
  authorises a transfer to another registrar.
- **Registry lock:** Server-side status codes that the registry changes
  only after out-of-band verification.
- **Delegation set:** The group of nameservers a DNS host assigns to a
  zone.

## Common mistakes and misconceptions

- Comparing first-year prices instead of five-year totals.
- Assuming the registrar and the DNS host must be the same company.
- Registering the company's main domain in a founder's personal account.
- Using an invented TLD for internal services and then finding it was
  delegated.
- Believing a transfer moves DNS. It changes the registrar of record;
  nameservers stay as they are, unless the old registrar was also the
  DNS host.
- Starting a transfer days before expiry.
- Picking a DNS host that cannot be paired with a second provider when
  availability requirements will need one later.

## Revision questions

1. Which organisation holds the authoritative list of `.com` names, and
   how does your registrar change your nameservers in it?
2. Why can a ccTLD such as `.io` carry a risk that `.com` does not?
3. What happens to a local development site on a `.dev` name served over
   plain HTTP, and why?
4. A domain was registered on 1 March. On 15 April you try to transfer
   it. Can the registrar refuse, and from what date can it no longer use
   the 60-day rule? (Yes; the 60 days from creation end on 30 April, so
   from then on that reason no longer applies.)
5. Name two reasons to host DNS somewhere other than the registrar.
6. What does Cloudflare Registrar require of your DNS, and when does
   that matter?
7. Why is Route 53 hard to pair with a secondary provider through zone
   transfers, and what do teams do instead?
8. For a healthcare company's main domain, which registrar features and
   DNS setup would you require, and why?

## Further learning

- [ICANN: Transfer Policy](https://www.icann.org/resources/pages/transfer-policy-2024-02-21-en)
- [ICANN: EPP status codes, what do they mean](https://www.icann.org/resources/pages/epp-status-codes-2014-06-16-en)
- [IANA: Root Zone Database](https://www.iana.org/domains/root/db)
- [Cloudflare Registrar FAQ](https://developers.cloudflare.com/registrar/faq/)
- [Amazon Route 53: NS and SOA records for a public hosted zone](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/SOA-NSrecords.html)
- [Azure DNS FAQ](https://learn.microsoft.com/en-us/azure/dns/dns-faq)
- [Google Cloud DNS overview](https://docs.cloud.google.com/dns/docs/overview)
- Next: [authoritative DNS hosting and DNS as code](authoritative-dns-hosting-and-dns-as-code.md). Back to the [domains and DNS configuration overview](../domains-and-dns-configuration.md).
