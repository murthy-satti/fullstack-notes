# DNSSEC, CAA and DNS Security

Whoever controls what `example.com` resolves to controls TaskFlow's
traffic, its mail, and its certificates. This lesson covers the controls
that protect that: DNSSEC in depth (the records, how validation works,
proofs of non-existence, enabling it and rolling keys without an outage),
CAA beyond the basics and how certificate issuance is changing, registrar
and DNS account security, the four kinds of dangling records that enable
subdomain takeover, DNS used as a weapon (amplification, floods, cache
poisoning), and a repeatable audit of a zone.

The basics are covered in the DevOps section: DNSSEC at a high level and
CAA syntax in
[domains and DNS records](../../08-devops-and-deployment/domains-dns-and-email/domains-and-dns-records.md),
the classic takeover sequence in
[connecting domains to hosting](../../08-devops-and-deployment/domains-dns-and-email/connecting-domains-to-hosting.md),
and DNSSEC during provider moves in
[DNS migrations and troubleshooting](../../08-devops-and-deployment/domains-dns-and-email/dns-migrations-and-troubleshooting.md).

## Why it matters

DNS attacks rarely look like attacks. A changed NS record at the
registrar, a CNAME left behind after a campaign, a forged answer in a
resolver's cache: each one sends real users to someone else's server,
and because certificate authorities validate domains through DNS, the
attacker can often get a valid certificate too. The browser shows a
padlock; nothing looks wrong.

The defensive controls are cheap, but some of them (DNSSEC above all)
fail loudly when misconfigured: a wrong DS record makes the domain
unresolvable for every validating resolver for as long as the parent
caches it. Security here means knowing both what each control stops and
how to deploy it without becoming your own outage.

## Real-world usage

- **DNS hijacking campaigns.** CISA's
  [Emergency Directive 19-01](https://www.cisa.gov/news-events/directives/ed-19-01-mitigate-dns-infrastructure-tampering)
  (January 2019) described attackers who stole credentials for accounts
  that could change DNS, pointed A, MX, and NS records at their own
  servers, and obtained valid certificates for the domains. It required
  four actions: audit DNS records, change passwords, add MFA, and monitor
  Certificate Transparency logs.
- **The root key changed this year.** ICANN's
  [KSK rollover page](https://www.icann.org/resources/pages/ksk-rollover)
  reports that the root zone's new key-signing key, KSK-2024 (key tag
  38696), began signing the root on 11 October 2026 without widespread
  disruption, and tells resolver operators not to assume automatic
  trust-anchor updates succeeded.
- **Managed DNSSEC with compact denial.** Microsoft's
  [Azure DNS DNSSEC overview](https://learn.microsoft.com/en-us/azure/dns/dnssec)
  documents zones signed with ECDSA P-256, automatic zone-signing key
  rollover, and RFC 9824 compact denial of existence to prevent zone
  enumeration.
- **Shorter certificates, more DNS automation.** The CA/Browser Forum's
  [Ballot SC-081](https://cabforum.org/2025/04/11/ballot-sc081v3-introduce-schedule-of-reducing-validity-and-data-reuse-periods/)
  cuts the maximum certificate lifetime from 398 days to 47 days and
  domain validation reuse to 10 days in steps from March 2026 to March
  2029, so DNS-based validation must be fully automated.
- **DNS as an amplifier.** CISA's
  [UDP-based amplification alert](https://www.cisa.gov/news-events/alerts/2014/01/17/udp-based-amplification-attacks)
  lists a bandwidth amplification factor of 28 to 54 for DNS and
  recommends ingress filtering of spoofed packets (BCP 38) and DNS
  response rate limiting.

**Popular tools and providers:** managed DNSSEC in Route 53, Cloudflare,
Azure DNS, and Google Cloud DNS; `dig`, `delv`, `kdig`, DNSViz,
Zonemaster; Certificate Transparency monitors such as crt.sh; registry
lock services; Route 53 change guardrails; DNS firewalls; and scanners
for dangling records.

## How it works

### What an attacker can do, and what stops it

| Threat | What the attacker gains | Main controls |
|---|---|---|
| Registrar or DNS account takeover | Every name: new NS set or records, then valid certificates | MFA with security keys, few admins, scoped API tokens, registry lock, NS and DS change alerts |
| Forged answers in a resolver's cache | Users of that resolver go to the attacker | DNSSEC; resolver hardening (random ports, cookies) |
| Dangling records | One subdomain, often with a valid certificate and parent-domain cookies | Delete DNS before resources; scan for dead targets |
| Mis-issued certificates | Impersonation with a padlock | CAA (with `accounturi`), CT monitoring |
| Zone enumeration | A list of every hostname | NSEC3 or compact denial; do not rely on secret names |
| Open zone transfers | The whole zone at once | `allow-transfer` with TSIG; providers refuse by default |
| Your servers used for amplification | Your bandwidth and reputation in someone else's DDoS | No open recursion on authoritative servers, response rate limiting |
| Floods of random subdomains | Overloaded authoritative servers | Anycast providers with DDoS capacity |

### DNSSEC records and validation

![Diagram: read from the bottom up. The answer api.example.com A 198.51.100.20 carries an RRSIG with algorithm 13 and key tag 6512, valid until 12 December 2026; it verifies with the zone-signing key 6512 in the example.com DNSKEY set, which also contains the key-signing key with flag 257 and tag 370 and is signed by it. The SHA-256 digest of KSK 370 must equal the DS record 370 13 2 in the .com zone, which the .com keys sign, and so on up to the root's KSK-2024, key tag 38696, the resolver's trust anchor. Outcomes: secure, every link verifies and the answer has the AD flag; insecure, the parent proves there is no DS and the answer comes without AD; bogus, a DS with no matching DNSKEY, an expired or missing RRSIG, or a wrong clock, giving SERVFAIL, often with extended DNS error 6, 7, 9, or 10. Tools: dig +dnssec for the ad flag, dig +cd to skip validation, delv to explain, DNSViz to draw the chain.](dnssec-validation-outcomes.svg)

| Record | Where | Holds |
|---|---|---|
| `DNSKEY` | Your zone apex | Public keys: flag 257 marks a key-signing key (KSK), 256 a zone-signing key (ZSK) |
| `RRSIG` | Next to every record set | A signature with algorithm, key tag, signer, original TTL, and an **inception and expiration time** |
| `DS` | The parent zone | Key tag, algorithm, digest type, and a hash of your KSK: the link in the chain |
| `NSEC` / `NSEC3` | Your zone | Signed proof that a name or type does not exist |

Why two keys: the KSK signs only the DNSKEY set and is the key the
parent's DS points at, so changing it means a registrar change; the ZSK
signs everything else and can be replaced often without touching the
parent. Managed providers split the work differently (Route 53 runs the
ZSK and keeps the KSK in your AWS KMS key; Cloudflare and Azure DNS
manage both).

Things that decide success in practice:

- **Algorithms.** 13 (ECDSA P-256 with SHA-256) is the modern default at
  Route 53, Cloudflare, and Azure DNS; 8 (RSA/SHA-256) is still common
  (Google Cloud DNS's default); 15 (Ed25519) is the newest. ECDSA keys
  and signatures are far smaller than RSA's, which keeps signed answers
  under the 1,232-byte EDNS buffer that DNS Flag Day 2020 recommended and
  avoids fragmentation and TCP retries. Use DS digest type 2 (SHA-256),
  not 1 (SHA-1).
- **Signatures expire.** An RRSIG is valid only between its inception
  and expiration times. A signer that stops re-signing, or a validating
  resolver with a wrong clock, turns valid data into SERVFAIL, so keep
  every validating resolver's clock synchronised with NTP.
- **Validation states.** RFC 4035 defines *secure*, *insecure* (provably
  unsigned, answered normally), *bogus* (SERVFAIL), and *indeterminate*.
  The `ad` flag in `dig` output means secure; `+cd` (checking disabled)
  asks the resolver to skip validation, so a name that works only with
  `+cd` is bogus.
- **Extended DNS Errors** (RFC 8914) tell you why: code 6 *DNSSEC Bogus*,
  7 *Signature Expired*, 9 *DNSKEY Missing*, 10 *RRSIGs Missing*. Recent
  `dig` versions print them as `; EDE: 9 (DNSKEY Missing)`.

### Proving that something does not exist

A signed zone cannot sign an answer for every possible name, so it signs
gaps instead:

- **NSEC** lists the next existing name in the zone ("nothing between
  `api` and `app`"). Simple and small, but anyone can walk the chain and
  list every name. Resolvers can also reuse cached NSEC records to answer
  for other missing names themselves (aggressive negative caching, RFC
  8198), which cuts query load.
- **NSEC3** hashes the names before ordering them. Hashing slows walking
  but offline dictionary attacks still recover common names, so RFC 9276
  recommends 0 extra iterations and no salt: extra work hurts servers and
  resolvers more than attackers. Google Cloud DNS defaults to NSEC3 with
  fixed parameters; check your provider's.
- **Compact denial of existence** (RFC 9824) answers "this name exists,
  but has no records of that type" for every missing name, signed on the
  fly, so there is no chain to walk. Azure DNS uses it, and Cloudflare
  answers similarly with on-the-fly signing.

### Enabling DNSSEC without an outage

Route 53's own procedure is a good template for any provider: make every
step reversible quickly, and wait out each cache before the next.

1. **Lower TTLs first.** Bring the zone's longest TTL down to an hour and
   lower the SOA TTL and minimum, so a rollback is short.
2. **Sign the zone, but publish no DS yet.** Resolvers receive
   signatures but do not validate, because the parent has no DS. Wait at
   least the previous maximum TTL so no unsigned records remain cached.
3. **Publish the DS at the registrar**, with a short DS TTL where the
   parent allows it (`.com` does not: its DS TTL is a day). Validating
   resolvers start checking once they refetch the delegation.
4. **Watch for two weeks.** Look for SERVFAIL reports, middleboxes that
   drop large or unfamiliar records, and the provider's signing alarms.
5. **Raise TTLs again.** Route 53 caps TTLs in signed zones at one week.

Rolling back reverses the order: remove the DS first, wait for the DS
TTL to expire everywhere, and only then stop signing. Stopping signing
while a DS is still published is the classic self-inflicted outage.

### Key rollovers

| Rollover | Method | Timing that matters |
|---|---|---|
| ZSK | Pre-publish: add the new DNSKEY, wait one DNSKEY TTL, switch signing, wait the longest record TTL, remove the old key | Done by the provider on managed DNS |
| KSK | Double-DS: add the new KSK, sign the DNSKEY set with both, publish the new DS, wait the parent's DS TTL plus propagation, remove the old DS, wait again, retire the old KSK | Needs a registrar or registry change |
| Algorithm (8 to 13) | Both algorithms' keys and signatures published together for a time, then the old removed in order | The riskiest; follow the provider's procedure |
| Trust anchor (root KSK) | Resolvers update via RFC 5011 or vendor updates | Confirm KSK-2024 (38696) is configured |

**CDS and CDNSKEY** records (RFC 7344, RFC 8078) let a signed zone
publish the DS it wants; parents or registrars that scan for them update
the DS automatically, and RFC 9615 extends this to the first DS. Where
your registry supports it, KSK rollovers need no manual DS change;
`.com` relies on the registrar entering it.

### CAA beyond the basics

CAA records (RFC 8659) list which CAs may issue for a name, and are
inherited down the tree until a name has its own set. Beyond `issue`,
`issuewild`, and `iodef`:

- **Bind issuance to your account and method** (RFC 8657):
  `0 issue "letsencrypt.org; accounturi=<account-url>; validationmethods=dns-01"`
  means an attacker who can serve a file on your web server, or who has
  their own account at the same CA, still cannot get a certificate.
- **The critical flag.** A flag of 128 on an unknown tag tells CAs that do
  not understand it to refuse issuance entirely.
- **Lookup failures block issuance.** If your nameservers answer
  SERVFAIL for the CAA query, CAs generally will not issue; broken DNSSEC
  therefore also breaks certificate renewals.
- **Multi-perspective validation.** The CA/Browser Forum's Baseline
  Requirements now require Multi-Perspective Issuance Corroboration:
  domain validation and CAA checks are repeated from network vantage
  points at least 500 km apart, so hijacking one network path is no
  longer enough to get a certificate.
- **Shorter lifetimes.** Maximum certificate validity is 200 days since
  15 March 2026, 100 days from 15 March 2027, and 47 days from 15 March
  2029, with domain-validation reuse falling to 10 days by 2029. A new
  validation method (Ballot SC088, in force since November 2025) lets a
  CA check a standing TXT record at `_validation-persist.<domain>` that
  names the CA and your ACME account, so renewals do not need a fresh
  DNS change every time.
- **Monitor Certificate Transparency.** Every publicly trusted certificate
  is logged; alert on any certificate for your names that your automation
  did not request.

### Registrar, registry, and DNS account security

- **Locks.** Keep `clientTransferProhibited`, `clientUpdateProhibited`,
  and `clientDeleteProhibited` on. **Registry lock** adds `server*`
  statuses that only the registry can lift after out-of-band
  verification, so even a fully compromised registrar account cannot move
  the domain.
- **Accounts.** Security-key MFA, named accounts (no shared logins), and
  removal of former staff. Support desks are an attack path: ask the
  registrar how it verifies callers.
- **Least-privilege automation.** Cloudflare API tokens can be limited to
  DNS edits on one zone. Route 53 IAM policies can restrict
  `ChangeResourceRecordSets` by record name, type, and action with the
  condition keys `route53:ChangeResourceRecordSetsNormalizedRecordNames`,
  `...RecordTypes`, and `...Actions`; an example follows.
- **Guardrails and history.** Route 53's change guardrails reject NS
  records that point at Route 53 nameservers which are not authoritative
  for the subdomain, and on the `ADVANCED` tier refuse to delete records
  or delegations that are still receiving queries and keep a change
  history of who changed what.
- **Alerts.** NS or DS changes at the registry (RDAP monitoring, as in
  [domain registrars and DNS providers](domain-registrars-and-dns-providers.md#monitoring-every-domain-you-own-with-rdap)),
  record changes in audit logs (CloudTrail, Azure activity log), and new
  certificates in CT logs.

### Dangling records and subdomain takeover

![Diagram: four dangling records. A CNAME from promo.example.com to example-promo.azurewebsites.net whose web app was deleted can be claimed by anyone who creates a resource with that name; remove DNS before the resource and keep TXT ownership proofs. An NS delegation of dev.example.com to Route 53 nameservers whose hosted zone was deleted can be claimed by anyone the provider gives a zone on those servers; delete the NS first and alert when servers answer REFUSED. An A record legacy.example.com to 203.0.113.80, a released public IP, goes to the next customer handed that address; use alias records and check IPs against owned ranges. A CNAME status.example.com to status.example-vendor.net, whose domain lapsed, can be claimed by anyone who registers it; inventory third-party targets and watch their RDAP expiry.](subdomain-takeover-variants.svg)

The CNAME case is the famous one, but the other three are just as real:

- **NS delegations** are the most dangerous: the attacker gets a whole
  zone, can create any record, and can pass DNS-01 challenges for every
  name in it. Providers that let anyone create a zone on the same
  nameservers make it possible; Route 53 assigns delegation sets that
  vary per zone, and its guardrails reject delegations to servers that do
  not host the subdomain.
- **IP addresses** return to a shared pool when you release them, and the
  next customer receives your traffic, including cookies for your parent
  domain. Point records at aliases or load balancer names, not at
  ephemeral IPs.
- **Third-party domains** in your CNAME and MX targets can lapse. A
  vendor's expired domain is registrable by anyone.

Cookies scoped to `.example.com`, OAuth redirect URIs, and CORS allow
lists that trust `*.example.com` turn any captured subdomain into an
attack on the main application, which is why takeovers are treated as
serious incidents.

### DNS as a weapon: amplification, floods, and poisoning

- **Amplification.** An attacker sends small queries with a spoofed
  source address (the victim's) to servers that send large answers.
  With an amplification factor of 28 to 54, a 1 Gbit/s botnet can aim
  tens of Gbit/s at the victim. Defences: no open recursion on
  authoritative servers, minimal answers to `ANY` queries (RFC 8482),
  response rate limiting (BIND's `rate-limit` option), and source address
  validation by networks (BCP 38). Signed zones make answers larger,
  another reason to prefer ECDSA.
- **Random-subdomain floods.** Queries for millions of names that do not
  exist (`x7f2a.example.com`) miss every cache and land on your
  authoritative servers. Anycast providers absorb these; self-hosted
  public servers usually cannot.
- **Cache poisoning.** An off-path attacker races the real answer with
  forged ones. Since 2008 resolvers randomise source ports and query IDs,
  can randomise letter case (0x20), and use DNS cookies (RFC 7873);
  DNSSEC is the complete fix, because a forged answer cannot carry a
  valid signature.

## When to use and when not to use

| Situation | Recommendation |
|---|---|
| Main production domain on a managed provider that signs automatically | Enable DNSSEC with the staged procedure and alarms |
| Two DNS providers without multi-signer support | Leave DNSSEC off, or move to providers that support RFC 8901 |
| A domain that will change DNS provider soon | Wait; enable DNSSEC after the move |
| Any domain that issues certificates | CAA listing every CA you use; add `accounturi` where your CA supports it |
| High-value or regulated domain | Registry lock, corporate registrar, CT monitoring, NS and DS alerts |
| Teams creating cloud resources with custom domains | Decommission checklist (DNS first) plus a scheduled dangling-record scan |
| Self-hosted authoritative servers | Hidden primary behind managed anycast secondaries; no open recursion |

Do not enable DNSSEC without someone who owns key management and the
rollback plan; do not add CAA without listing the CA of every platform
that issues for you (CDNs and hosting platforms included); and do not
treat obscure hostnames as security, because NSEC walking, CT logs, and
passive DNS reveal them.

## Practical examples

### A read-only audit of a zone

```bash
#!/usr/bin/env bash
# scripts/audit-zone.sh: read-only security checks for one zone (needs dig and delv)
set -uo pipefail
ZONE="${1:?usage: audit-zone.sh example.com}"
NS_LIST=$(dig +short NS "$ZONE")

echo "== DNSSEC: DS at the parent, keys in the zone, and a validated answer"
dig +short DS "$ZONE"
dig +short DNSKEY "$ZONE" | awk '{print "flags", $1, "alg", $3}'
delv "$ZONE" SOA 2>&1 | head -n 1            # "; fully validated" or "; unsigned answer"
dig +short NSEC3PARAM "$ZONE"                 # hash, flags, iterations, salt (empty if NSEC)

echo "== Certificates: who may issue"
dig +short CAA "$ZONE"

echo "== Every nameserver: same serial, no zone transfers, no recursion"
for ns in $NS_LIST; do
  serial=$(dig +short +norecurse @"$ns" "$ZONE" SOA | awk '{print $3}')
  if dig @"$ns" "$ZONE" AXFR +time=3 +tries=1 | grep -qE '[[:space:]]IN[[:space:]]+SOA[[:space:]]'; then
    axfr="OPEN"; else axfr="refused"; fi
  if dig @"$ns" example.org A +recurse +time=3 | grep -q 'flags:.* ra'; then
    rec="RECURSION ON"; else rec="no recursion"; fi
  printf '%-32s serial=%s axfr=%s %s\n' "$ns" "$serial" "$axfr" "$rec"
done

echo "== Wildcards hide missing records"
dig +short "audit-$RANDOM.$ZONE" A
```

```text
; example output for a healthy signed zone (abbreviated)
== DNSSEC: DS at the parent, keys in the zone, and a validated answer
370 13 2 <digest>
flags 257 alg 13
flags 256 alg 13
; fully validated
== Certificates: who may issue
0 issue "letsencrypt.org"
0 iodef "mailto:security@example.com"
== Every nameserver: same serial, no zone transfers, no recursion
ns-2048.awsdns-64.com.           serial=1 axfr=refused no recursion
ada.ns.cloudflare.com.           serial=2026112801 axfr=refused no recursion
== Wildcards hide missing records
```

Different serials across providers are expected with API sync (each
provider keeps its own); with zone transfers they must match. An empty
last section is good: no wildcard answers for random names.

### Signing a Route 53 zone with Terraform, with alarms

```hcl
# infra/dns/dnssec.tf: sign example.com in Route 53, publish the DS, and alarm on key problems
terraform {
  required_version = ">= 1.6"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

# Route 53 DNSSEC keys and its CloudWatch metrics live in us-east-1
provider "aws" {
  region = "us-east-1"
}

data "aws_caller_identity" "current" {}

data "aws_route53_zone" "main" {
  name = "example.com"
}

# The key-signing key lives in KMS: asymmetric ECC P-256, used only to sign
resource "aws_kms_key" "dnssec_ksk" {
  description              = "Route 53 DNSSEC KSK for example.com"
  customer_master_key_spec = "ECC_NIST_P256"
  key_usage                = "SIGN_VERIFY"
  deletion_window_in_days  = 30
  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid       = "AllowRoute53DnssecToUseTheKey"
        Effect    = "Allow"
        Principal = { Service = "dnssec-route53.amazonaws.com" }
        Action    = ["kms:DescribeKey", "kms:GetPublicKey", "kms:Sign"]
        Resource  = "*"
        Condition = {
          StringEquals = { "aws:SourceAccount" = data.aws_caller_identity.current.account_id }
          ArnLike      = { "aws:SourceArn" = "arn:aws:route53:::hostedzone/*" }
        }
      },
      {
        Sid       = "AllowRoute53DnssecToCreateGrants"
        Effect    = "Allow"
        Principal = { Service = "dnssec-route53.amazonaws.com" }
        Action    = "kms:CreateGrant"
        Resource  = "*"
        Condition = { Bool = { "kms:GrantIsForAWSResource" = "true" } }
      },
      {
        Sid       = "AllowAccountAdministration"
        Effect    = "Allow"
        Principal = { AWS = "arn:aws:iam::${data.aws_caller_identity.current.account_id}:root" }
        Action    = "kms:*"
        Resource  = "*"
      },
    ]
  })

  lifecycle {
    prevent_destroy = true # deleting the KSK while the DS exists makes the domain fail validation
  }
}

resource "aws_route53_key_signing_key" "main" {
  hosted_zone_id             = data.aws_route53_zone.main.id
  key_management_service_arn = aws_kms_key.dnssec_ksk.arn
  name                       = "example_com_ksk_2026"
}

resource "aws_route53_hosted_zone_dnssec" "main" {
  hosted_zone_id = aws_route53_key_signing_key.main.hosted_zone_id
  depends_on     = [aws_route53_key_signing_key.main]
}

# Step 2, applied only after the signed zone has been served for a full max TTL:
# publish the DS at the .com registry (for a domain registered through Route 53)
resource "aws_route53domains_delegation_signer_record" "main" {
  domain_name = "example.com"
  signing_attributes {
    algorithm  = aws_route53_key_signing_key.main.signing_algorithm_type # 13: ECDSAP256SHA256
    flags      = aws_route53_key_signing_key.main.flag                   # 257: a KSK
    public_key = aws_route53_key_signing_key.main.public_key
  }
  depends_on = [aws_route53_hosted_zone_dnssec.main]
}

# Page someone if signing breaks or the KMS key becomes unusable
resource "aws_cloudwatch_metric_alarm" "dnssec" {
  for_each = toset(["DNSSECInternalFailure", "DNSSECKeySigningKeysNeedingAction"])

  alarm_name          = "example-com-${each.key}"
  namespace           = "AWS/Route53"
  metric_name         = each.key
  dimensions          = { HostedZoneId = data.aws_route53_zone.main.zone_id }
  statistic           = "Sum"
  period              = 14400 # long window: these metrics are not per-minute; match the interval in the Route 53 docs
  evaluation_periods  = 1
  comparison_operator = "GreaterThanThreshold"
  threshold           = 0
  treat_missing_data  = "notBreaching"
  alarm_actions       = [var.alarm_topic_arn]
}

variable "alarm_topic_arn" {
  type        = string
  description = "SNS topic that pages the on-call engineer"
}

output "ds_record" {
  value = aws_route53_key_signing_key.main.ds_record # for registrars outside Route 53
}
```

- Apply in two stages: first everything except the DS resource
  (`terraform apply -target` on the signing resources, or comment it
  out), wait out the zone's maximum TTL, then apply the DS.
- If someone disables the KMS key or removes Route 53's permission, the
  KSK goes to `ACTION_NEEDED`, the alarm fires, and you have until the
  existing signatures expire to fix it.
- For a domain registered elsewhere, give the registrar the `ds_record`
  output instead of using the Route 53 Domains resource.

### Least privilege for an ACME DNS-01 client on Route 53

The policy file, `acme-dns01-policy.json`, lets a certificate client
change only the TXT challenge records:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["route53:ListHostedZones", "route53:GetChange"],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": "route53:ChangeResourceRecordSets",
      "Resource": "arn:aws:route53:::hostedzone/Z11111112222222333333",
      "Condition": {
        "ForAllValues:StringEquals": {
          "route53:ChangeResourceRecordSetsNormalizedRecordNames": [
            "_acme-challenge.example.com",
            "_acme-challenge.api.example.com"
          ],
          "route53:ChangeResourceRecordSetsRecordTypes": ["TXT"]
        }
      }
    }
  ]
}
```

Names must be lowercase without the trailing dot. A leaked credential can
then only create challenge records, which together with a CAA
`accounturi` limit is not enough to get a certificate from another
account.

### Finding dangling records

```js
// scripts/find-dangling.mjs: flag records that point at things you may no longer own
// usage: node scripts/find-dangling.mjs records.json   (records: [{ "name", "type", "value" }])
import { readFile } from "node:fs/promises";
import { Resolver } from "node:dns/promises";
import { BlockList, isIPv6 } from "node:net";
import { pathToFileURL } from "node:url";

// Address ranges you own or reserve: anything else in an A/AAAA record needs a human look
const OWNED = new BlockList();
OWNED.addSubnet("198.51.100.0", 24, "ipv4");
OWNED.addSubnet("2001:db8::", 32, "ipv6");

const GONE = new Set(["ENOTFOUND", "ESERVFAIL", "EREFUSED"]); // NXDOMAIN, broken, or lame

async function exists(resolver, host) {
  for (const lookup of ["resolve4", "resolve6"]) {
    try {
      await resolver[lookup](host);
      return true;
    } catch (err) {
      if (!["ENODATA", ...GONE].includes(err.code)) throw err; // timeouts are not proof
    }
  }
  return false;
}

export async function audit(records, { resolver = new Resolver(), serverFor } = {}) {
  // serverFor(ip) returns a resolver that asks one authoritative server directly
  serverFor ??= (ip) => { const r = new Resolver(); r.setServers([ip]); return r; };
  const findings = [];
  const flag = (r, why) => findings.push(`${r.type.padEnd(5)} ${r.name} -> ${r.value}: ${why}`);

  for (const r of records) {
    const target = String(r.value).replace(/\.$/, "");
    if (r.type === "CNAME" || r.type === "MX") {
      const host = r.type === "MX" ? target.split(/\s+/).pop() : target;
      if (!(await exists(resolver, host))) flag(r, "target does not resolve (claimable?)");
    } else if (r.type === "A" || r.type === "AAAA") {
      if (!OWNED.check(target, isIPv6(target) ? "ipv6" : "ipv4")) flag(r, "address outside owned ranges");
    } else if (r.type === "NS") {
      // A delegated subdomain: the listed server must answer authoritatively for it
      try {
        const [ip] = await resolver.resolve4(target);
        await serverFor(ip).resolveSoa(r.name);
      } catch (err) {
        if (GONE.has(err.code)) flag(r, `delegation is lame (${err.code}): zone deleted at the provider?`);
        else throw err;
      }
    }
  }
  return findings;
}

if (import.meta.url === pathToFileURL(process.argv[1]).href) {
  const records = JSON.parse(await readFile(process.argv[2] ?? "records.json", "utf8"));
  const findings = await audit(records);
  findings.forEach((f) => console.log(f));
  console.log(`${findings.length} finding(s) in ${records.length} records`);
  process.exitCode = findings.length ? 1 : 0;
}
```

Output from a test run with a stub resolver that imitates a deleted web
app, a released IP, and a deleted delegated zone:

```text
CNAME promo.example.com -> example-promo.azurewebsites.net.: target does not resolve (claimable?)
A     legacy.example.com -> 203.0.113.80: address outside owned ranges
NS    old.example.com -> ns-9.awsdns-09.org.: delegation is lame (EREFUSED): zone deleted at the provider?
```

Feed it from your DNS-as-code files or a provider export, run it daily,
and treat every finding as urgent. "Does not resolve" is only a hint:
some platforms keep a deleted name resolving, so also check that each
target still belongs to one of your accounts.

## Best practices

- Protect registrar and DNS accounts like production root access:
  security-key MFA, few admins, scoped tokens, registry lock for the main
  domain.
- Enable DNSSEC with managed signing, a staged rollout, alarms on the
  signer, and a written rollback that removes the DS first.
- Prefer algorithm 13 and DS digest type 2; use NSEC3 with 0 iterations
  and no salt, or compact denial, where you want to limit enumeration.
- Keep CAA complete (every CA your platforms use) and pin your ACME
  account with `accounturi` where supported.
- Monitor Certificate Transparency, NS and DS changes, and audit logs.
- Remove DNS records before deleting the resources they point to, and
  scan for dangling records on a schedule.
- Run no open recursion on authoritative servers; leave public-facing
  authoritative DNS to anycast providers.

## In production

- **Validating users get SERVFAIL; others are fine.**
  *Detect:* `dig` through 1.1.1.1 or 8.8.8.8 fails while `dig +cd`
  works; `delv` or DNSViz names the broken link; EDE 9 or 10. *Cause:* a
  DS at the parent that matches no DNSKEY after a provider change or a
  botched KSK rollover. *Fix:* publish the matching key or remove the DS,
  then wait out the parent's DS TTL (a day at `.com`).
- **Everything fails validation at once, weeks after enabling DNSSEC.**
  *Detect:* EDE 7 (Signature Expired) and RRSIG expiration times in the
  past. *Cause:* the signer stopped re-signing; on Route 53 the KMS key
  was disabled or its policy changed. *Fix:* restore the key or signer,
  and keep the `DNSSECKeySigningKeysNeedingAction` alarm.
- **Certificate renewals fail with a CAA error.**
  *Detect:* the CA reports CAA forbids issuance, or a SERVFAIL during
  the CAA lookup. *Cause:* a platform's CA missing from CAA, an
  `accounturi` for an old account, or broken DNSSEC. *Fix:* correct CAA,
  fix validation, retry.
- **A certificate for your domain appears in CT logs that nobody
  requested.**
  *Detect:* the CT monitor alert. *Cause:* a dangling record claimed by
  someone else, a compromised DNS account, or a platform you forgot.
  *Fix:* find which record let the CA validate, remove it, ask the CA to
  revoke, and rotate DNS credentials.
- **Your authoritative servers appear in an abuse report.**
  *Detect:* query logs full of `ANY` queries from a few spoofed
  addresses. *Cause:* open recursion or no rate limiting on a
  self-hosted server. *Fix:* disable recursion, enable response rate
  limiting, or move public serving to a provider.

## Important terminology

- **KSK and ZSK:** The key that signs the DNSKEY set (pointed to by the
  DS) and the key that signs everything else.
- **RRSIG:** A signature over one record set, valid between two times.
- **DS record:** The parent's hash of your KSK.
- **Trust anchor:** A key a resolver trusts without proof; for the
  public DNS, the root KSK.
- **Secure, insecure, bogus:** Validated, provably unsigned, or failed.
- **NSEC, NSEC3, compact denial:** Ways to prove non-existence, with
  different exposure to zone walking.
- **CDS and CDNSKEY:** Records a child publishes so its parent can update
  the DS automatically.
- **CAA `accounturi`:** A CAA parameter that restricts issuance to one CA
  account.
- **Registry lock:** Registry-side locks lifted only after out-of-band
  verification.
- **Dangling record:** A record whose target you no longer control.

## Common mistakes and misconceptions

- Believing DNSSEC encrypts queries; it signs answers.
- Turning off signing before removing the DS.
- Changing DNS providers without planning the DS (see the migration
  lesson).
- Adding CAA for one CA and breaking a CDN's certificate renewals.
- Thinking NSEC3 makes hostnames secret.
- Deleting a cloud resource before its DNS record.
- Treating a takeover as cosmetic when parent-domain cookies were exposed.

## Revision questions

1. Why does a zone usually have both a KSK and a ZSK, and which change
   requires the registrar?
2. A name returns SERVFAIL from 8.8.8.8 but resolves with `dig +cd`.
   What does that tell you, and which EDE codes would you expect for a DS
   that matches no key?
3. Your zone's longest TTL is 86,400 s and the `.com` DS TTL is 86,400 s.
   If you must roll back DNSSEC, what is the minimum safe order and wait
   before you can stop signing? (Remove the DS, wait at least one DS TTL,
   one day, so no resolver still holds it; only then stop signing.)
4. Why does RFC 9276 recommend zero extra NSEC3 iterations?
5. What does `accounturi` add to a CAA record, and which attack does it
   stop?
6. Which dangling-record type gives an attacker the most control, and
   why?
7. How does Multi-Perspective Issuance Corroboration make DNS or BGP
   hijacking less useful for obtaining certificates?
8. Write the two Route 53 alarms you would add after enabling DNSSEC and
   explain what each catches.

## Further learning

- [RFC 4033: DNS Security Introduction and Requirements](https://www.rfc-editor.org/rfc/rfc4033)
- [RFC 9276: Guidance for NSEC3 Parameter Settings](https://www.rfc-editor.org/rfc/rfc9276)
- [RFC 8657: CAA Record Extensions for Account URI and ACME Method Binding](https://www.rfc-editor.org/rfc/rfc8657)
- [Amazon Route 53: Enabling DNSSEC signing and establishing a chain of trust](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec-enable-signing.html)
- [Amazon Route 53: IAM policy conditions for fine-grained access](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/specifying-rrset-conditions.html)
- [CA/Browser Forum Baseline Requirements](https://cabforum.org/working-groups/server/baseline-requirements/documents/)
- [DNSViz](https://dnsviz.net/)
- Next: [private DNS and split horizon](private-dns-and-split-horizon.md). Back to the [domains and DNS configuration overview](../domains-and-dns-configuration.md).
