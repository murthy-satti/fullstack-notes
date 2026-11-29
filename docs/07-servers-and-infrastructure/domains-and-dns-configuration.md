# Domains and DNS Configuration

Domains and DNS configuration is the infrastructure side of naming: where
you register `example.com`, which company runs the nameservers that answer
for it, how those servers are kept identical and signed, who may change
any of it, and how names resolve inside private networks. Record types
and pointing names at hosting are covered in the DevOps section's
[domains, DNS and email](../08-devops-and-deployment/domains-dns-and-email.md);
this subject goes underneath: the provider market, how authoritative DNS
is served and replicated, the controls that stop hijacking, and the
resolvers and private zones applications use on every connection.

## What domains and DNS configuration provide

- **A choice of providers per layer:** the registrar (who sells and renews
  the name), the authoritative DNS host (who answers queries), and the
  resolvers your servers use can be three different companies, each picked
  for its own strengths.
- **Availability you design:** anycast nameservers, two providers serving
  the same zone, and sensible TTLs decide whether a provider outage or a
  bad change is invisible or takes everything down.
- **Changes you can review:** zones kept as code (Terraform, OctoDNS,
  DNSControl) give pull requests, history, and a rebuild path.
- **Integrity:** registrar and registry locks, DNSSEC, and CAA make it hard
  for anyone else to redirect your names or obtain certificates for them.
- **Private naming:** private zones, VPC resolvers, and forwarding rules
  let internal services use stable names that never appear on the
  internet.
- **Reliable outbound email:** a sending service that signs and delivers
  TaskFlow's password resets and notifications under your domain.

## How a typical domain setup works

1. You register `example.com` at a registrar. The registrar talks to the
   `.com` registry over EPP and sends it your nameservers and, with
   DNSSEC, a DS record. Locks on the registration block transfers and
   changes.
2. The registry publishes the **delegation**: NS records for
   `example.com` in the `.com` zone, which resolvers cache for up to two
   days.
3. Two authoritative providers serve the same zone from anycast
   nameservers. A CI pipeline pushes every reviewed change from Git to
   both, so neither one is a single point of failure.
4. A browser's recursive resolver follows the referral from the `.com`
   servers, queries one of your nameservers, validates the DNSSEC
   signatures, and caches the answer for its TTL.
5. Inside the VPC, the TaskFlow API asks the VPC resolver for
   `db.internal.example.com`. A private zone answers it, a forwarding
   rule sends `corp.example.com` to the on-premises DNS servers, and every
   other name resolves publicly.
6. Monitoring watches the expiry date, the NS and DS records at the
   registry, Certificate Transparency logs, and records that point at
   deleted resources.

![Diagram: three bands. Control: the registrar renews the domain, applies locks, and sends NS and DS to the .com registry, which publishes the delegation pointing at two authoritative DNS providers serving the same signed zone from anycast nameservers; the zone lives as code in Git and a CI pipeline previews changes on pull requests and pushes them to both providers through their APIs. Public lookup: a browser asks a recursive resolver for app.example.com; the resolver gets a referral from the registry's servers, queries provider A or B, and caches the answer for its TTL; monitoring checks expiry, NS and DS changes, CT logs, and dangling records. Private lookup: a TaskFlow API task asks the VPC resolver at VPC+2 for db.internal.example.com, which a private zone visible only to linked VPCs answers; a forwarding rule sends corp.example.com to on-premises DNS, and other names resolve publicly.](domains-and-dns-configuration-overview.svg)

## Practical example

Four read-only checks show the delegation, whether every nameserver serves
the same version of the zone, whether DNSSEC is linked to the parent, and
which certificate authorities may issue:

```bash
# What does the .com registry publish for example.com? (a referral, so read the authority section)
dig +norecurse +noall +authority NS example.com @a.gtld-servers.net

# Ask every authoritative server for its SOA: the serials should match
dig +nssearch example.com

# Is the zone linked into the DNSSEC chain? (a DS record at the parent)
dig +short DS example.com

# Which CAs may issue certificates for the domain?
dig +short CAA example.com
```

```text
; example output (documentation names)
example.com.  172800  IN  NS  ns1.dns-host-a.example.net.
example.com.  172800  IN  NS  ns2.dns-host-b.example.net.
SOA ns1.dns-host-a.example.net. hostmaster.example.com. 2026112801 7200 900 1209600 300 from server 192.0.2.53 in 12 ms.
SOA ns1.dns-host-a.example.net. hostmaster.example.com. 2026112801 7200 900 1209600 300 from server 198.51.100.53 in 31 ms.
370 13 2 <digest>
0 issue "letsencrypt.org"
```

Matching serials mean both providers serve the same zone version, a DS
record means validating resolvers check signatures, and a CAA set limits
who can issue.

## Domains and DNS configuration topic map

**Choosing providers**

- [Domain registrars and DNS providers](domains-and-dns-configuration/domain-registrars-and-dns-providers.md):
  ICANN, registries, TLD types, transfers, and which registrar and DNS
  host to pick.

**Running the zone**

- [Authoritative DNS hosting and DNS as code](domains-and-dns-configuration/authoritative-dns-hosting-and-dns-as-code.md):
  delegation and glue, SOA and NS in depth, anycast, secondary and
  multi-provider DNS, TTL math, and Terraform, OctoDNS, and DNSControl.

**Protecting the domain**

- [DNSSEC, CAA and DNS security](domains-and-dns-configuration/dnssec-caa-and-dns-security.md):
  the chain of trust, enabling and rolling keys safely, CAA, subdomain
  takeover, hijacking, amplification, and auditing a zone.

**Inside your network**

- [Private DNS and split horizon](domains-and-dns-configuration/private-dns-and-split-horizon.md):
  how a process resolves a name, private zones on AWS, Azure, and Google
  Cloud, hybrid resolvers, split-horizon designs, and internal names.

**Email from your domain**

- [Email sending services](domains-and-dns-configuration/email-sending-services.md):
  SMTP and API sending, the main providers, bounces and complaints,
  inbound mail, and which service to pick.

**Review:** [interview questions and answers](domains-and-dns-configuration/interview-questions-and-answers.md) · [cheat sheet](domains-and-dns-configuration/cheat-sheet.md)

## Developer perspective and common misconceptions

Treat the domain as the most critical dependency you own: the CDN, the
API, mail, and certificate renewals all hang off it. Keep the registrar
account behind MFA, the zone in code, and the expiry date in monitoring.

- "The registrar is my DNS provider." Often the same company, but two
  separate roles; you can and often should choose them separately.
- "Anycast nameservers make a second provider unnecessary." Anycast
  survives server and site failures inside one provider, not a provider-wide
  outage or a bad configuration push.
- "DNSSEC encrypts DNS." It signs answers so they cannot be forged; it
  hides nothing. Encryption between client and resolver is DoH or DoT.
- "A private zone only adds names." On AWS and Google Cloud, a private
  zone for `example.com` answers every name under it, so a public name
  missing from the private zone returns NXDOMAIN inside the VPC.
- "Internal names can use any made-up TLD." Use a subdomain of a domain
  you own, or the reserved `.internal`; invented TLDs such as `.dev` have
  become real ones.

## Further learning

- [RFC 1034: Domain Names, Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [ICANN: Information for domain name registrants](https://www.icann.org/registrants)
- [Amazon Route 53 Developer Guide](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html)
- [Cloudflare DNS documentation](https://developers.cloudflare.com/dns/)
- [DNSViz: DNSSEC and delegation visualizer](https://dnsviz.net/)
- [Domains and DNS configuration interview questions and answers](domains-and-dns-configuration/interview-questions-and-answers.md)
