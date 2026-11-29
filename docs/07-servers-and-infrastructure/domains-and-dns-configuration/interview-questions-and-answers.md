# Domains and DNS Configuration Interview Questions and Answers

These questions review registrars and DNS providers, authoritative DNS
hosting and DNS as code, DNSSEC and DNS security, private DNS and split
horizon, and email sending services. Record types, connecting domains to
hosting, and SPF, DKIM, and DMARC are reviewed in the DevOps section's
[domains, DNS and email questions](../../08-devops-and-deployment/domains-dns-and-email/interview-questions-and-answers.md).
Try answering each one before reading the answer.

## Domain registrars and DNS providers

### 1. Who are ICANN, IANA, a registry, and a registrar, and which holds the real list of .com names?

ICANN sets policy for generic TLDs, accredits registrars, and signs
registry agreements. IANA (operated by PTI) maintains the root zone: the
NS and DS records of every TLD. The registry operator (Verisign for
`.com`) runs the only authoritative database of names in its TLD and the
TLD nameservers. Registrars are the accredited companies that sell names
and talk to the registry over EPP; resellers sell through registrars.

### 2. What is EPP, and why should a registrant care?

EPP is the protocol registrars use to `create`, `renew`, `update`
(nameservers, DS records, status codes), and `transfer` names at the
registry. The registrar's dashboard is only a view of the registry's
database, so when something looks wrong, check RDAP at the registry: it
shows the real status codes, nameservers, DNSSEC flag, and expiry date.

### 3. What changes for developers when a domain is on an HSTS-preloaded TLD such as .dev?

Browsers ship with the whole TLD on the HSTS preload list, so every name
under it is HTTPS-only before the first visit: no plain HTTP, no
click-through on certificate errors. Staging sites and local tools on
such names need valid certificates. `.dev`, `.app`, and `.page` are
examples; `.dev` was also a popular "internal" suffix before it became a
public TLD.

### 4. What are the rules for moving a generic TLD domain to another registrar?

Under ICANN's 2024 Transfer Policy: get the AuthInfo code (the registrar
must provide it within five calendar days), request the transfer at the
gaining registrar, and the losing registrar confirms within 24 hours; if
it neither approves nor refuses within five days, the registry approves.
Transfers may be refused within 60 days of creation or a previous
transfer, a 60-day lock follows a registrant change unless you opted out,
and a completed transfer adds a year. The Board adopted further changes
in June 2026 (a single-use Transfer Authorization Code, a 720-hour
post-transfer lock) that apply once implemented.

### 5. How does registry lock differ from the registrar's transfer lock?

The transfer lock sets `clientTransferProhibited`, which anyone with
access to the registrar account can remove. Registry lock sets `server*`
statuses at the registry (for `.com`, Verisign's service through
participating registrars), and lifting them needs out-of-band
verification such as a phone call with a security phrase. It protects
against a fully compromised registrar account or a social-engineered
support desk.

### 6. What do you pay for in a registration, and why do renewal prices differ between registrars?

The registry's wholesale price, a small ICANN fee for generic TLDs, and
the registrar's margin. Registrars differ in margin: at cost (Cloudflare
Registrar), a thin margin (Porkbun), or a discounted first year followed
by higher renewals. Registries can raise wholesale prices within their
contracts (for `.com`, up to 7% a year in four of every six years), and
premium names can carry premium renewals.

### 7. Why keep the registrar and the DNS host at different companies, and when not?

Separating them lets you pick DNS for features (APIs, routing, private
zones, a second provider) and the registrar for account security and
price, and a problem in one account does not take both down. Keeping
them together (Cloudflare for both, or Route 53 for both) is simpler when
one access model and one bill matter more than independence.

### 8. What does Cloudflare Registrar require, and when does that matter?

It sells at the registry and ICANN price with no markup, but every
domain must use Cloudflare's nameservers; using another DNS host means
moving the registration elsewhere. It matters when you want a different
primary DNS provider, or DNSSEC and NS changes under your own control
with another host.

### 9. How do Route 53, Cloudflare DNS, Azure DNS, and Google Cloud DNS differ?

Route 53, Azure DNS, and Cloud DNS bill per zone plus per query;
Cloudflare does not charge for queries on its Free to Business plans.
Route 53 adds alias records, routing policies with health checks, and
hosted zone tiers with change guardrails; it and Azure DNS do no zone
transfers, while Cloudflare offers them on Enterprise. All four sign
with DNSSEC (Cloud DNS defaults to RSA, the others to ECDSA P-256), and
Azure DNS and Cloud DNS advertise 100% SLAs.

### 10. How would you monitor many domains automatically?

Query RDAP daily for each domain (the IANA bootstrap file names the RDAP
server per TLD) and alert on an expiry closer than 60 days, missing
client locks, a `redemptionPeriod` status, nameservers that differ from
the expected set, and a DNSSEC flag that changed. The nameserver check is
the one that catches a hijack.

## Authoritative DNS hosting and DNS as code

### 11. What is the difference between a domain and a zone?

A domain is a name and everything under it; a zone is the part of the
tree that one set of nameservers answers for. A parent creates a zone
cut by publishing NS records for a child (`dev.example.com`), after which
the child's servers are authoritative below that point.

### 12. What is glue, and when is it required?

Glue is a copy of a nameserver's address stored in the parent zone. It is
required when the nameserver lives inside the zone it serves
(`ns1.example.com` for `example.com`), because resolvers could not look it
up otherwise. RFC 9471 requires servers to include all in-domain glue in
referrals or set the truncation flag. Change the server's IP and you must
update the glue at the registrar.

### 13. How does an authoritative server choose between an answer, a referral, NODATA, and NXDOMAIN?

It walks its zone: matching records get an answer with `aa`; a name at or
below a zone cut gets a referral (no `aa`, NS in the authority section,
plus glue); a name that exists without the requested type gets NODATA
(`NOERROR`, empty answer, SOA in authority); a name that does not exist
gets `NXDOMAIN` with the SOA. Wildcards synthesise answers only for names
that do not exist.

### 14. What do the SOA record's fields control?

MNAME (primary server), RNAME (contact mailbox), SERIAL (zone version that
secondaries compare), REFRESH (how often secondaries check), RETRY (after
a failed check), EXPIRE (how long secondaries keep answering without the
primary), and MINIMUM (the cap on negative caching). Route 53's default is
`1 7200 900 1209600 86400`, and it never changes the serial itself.

### 15. How long is an NXDOMAIN cached in a default Route 53 zone?

The smaller of the SOA record's TTL (900 seconds) and its minimum field
(86,400): 900 seconds. Someone who looked up `beta.example.com` before
you created it may keep getting NXDOMAIN for 15 minutes. Route 53 also
charges for negative answers, so raising these values cuts cost but
lengthens outages after an accidental deletion.

### 16. Why can't you simply lower an SOA serial?

Secondaries compare serials with 32-bit serial-number arithmetic (RFC
1982) and only accept a value ahead by less than 2^31. To go back, add
2,147,483,647 (wrapping past 2^32), let every secondary transfer, then set
the value you want, which now counts as an increase.

### 17. What is a lame delegation, and how do you find one?

A nameserver listed in the delegation that does not serve the zone: it
answers `REFUSED`, or without the `aa` flag. Find it by taking the NS set
from `dig +trace` (or the parent's referral) and querying each server with
`+norecurse`. Lame servers slow resolution and, when the provider lets
anyone create that zone, invite takeover.

### 18. How do AXFR, IXFR, NOTIFY, and TSIG work together?

When the primary's serial changes it sends NOTIFY; each secondary queries
the SOA, sees a higher serial, and pulls changes with IXFR (only the
differences) or AXFR (the whole zone) over TCP. TSIG signs the messages
with a shared HMAC key so only key holders can transfer, and its
timestamp means clocks must agree. A hidden primary is a primary that is
not in the NS set, so only secondaries talk to it.

### 19. Zone transfers or API sync for two DNS providers?

Transfers copy one zone exactly, signatures included, but both providers
must support them, and Route 53 and Azure DNS do not. API sync with
OctoDNS or DNSControl works with any provider and lets each keep its own
features, but the tool must own every record, and DNSSEC needs a
multi-signer setup (RFC 8901) or no signing.

### 20. How does TTL drive authoritative query volume?

Each resolver asks at most once per TTL per name, so queries per day are
roughly the number of resolver caches times 86,400 divided by the TTL.
With 30,000 caches, a 60-second TTL gives 43.2 million queries a day and
a 300-second TTL 8.64 million: five times fewer queries and a five times
smaller per-query bill, at the cost of slower changes.

### 21. Compare Terraform, OctoDNS, and DNSControl.

Terraform manages only the records it declares, keeps them in state, and
ignores the rest, so drift can accumulate. OctoDNS (YAML, provider
plugins) and DNSControl (JavaScript) treat the file as the whole zone and
delete undeclared records unless told otherwise (`octodns.excluded`,
`IGNORE`, `NO_PURGE`). OctoDNS refuses plans that update or delete more
than 30% of a zone of 10 or more records, or change the apex NS set,
without `--force`.

## DNSSEC, CAA and DNS security

### 22. What do DNSKEY, RRSIG, DS, and NSEC or NSEC3 records do, and why two keys?

DNSKEY publishes the zone's public keys, RRSIG holds a time-limited
signature over each record set, DS in the parent holds a hash of the
key-signing key, and NSEC or NSEC3 prove that names or types do not
exist. The KSK (flag 257) signs only the DNSKEY set and is what the DS
points at, so changing it needs a registrar change; the ZSK (flag 256)
signs everything else and can rotate freely.

### 23. What are secure, insecure, and bogus answers?

Secure: every link from the root key to the RRSIG verifies, and the
resolver sets the `ad` flag. Insecure: the parent proves there is no DS,
so the answer is returned unvalidated. Bogus: a DS that matches no key, an
expired or missing signature, or a broken chain, so the resolver returns
SERVFAIL, often with an Extended DNS Error (6 Bogus, 7 Signature Expired,
9 DNSKEY Missing). An answer that works only with `dig +cd` is bogus.

### 24. Which DNSSEC algorithm would you choose today?

Algorithm 13, ECDSA P-256 with SHA-256, as Route 53, Cloudflare, and
Azure DNS use: small keys and signatures keep answers under the
1,232-byte EDNS size and avoid fragmentation. RSA/SHA-256 (8) remains
widespread and valid; Ed25519 (15) is newest. Use DS digest type 2
(SHA-256).

### 25. How do NSEC, NSEC3, and compact denial differ?

NSEC lists the next existing name, so anyone can walk the zone, though
resolvers can reuse NSEC records to answer for other missing names.
NSEC3 hashes names first; RFC 9276 recommends 0 extra iterations and no
salt because more work hurts servers more than attackers. Compact
denial (RFC 9824), used by Azure DNS, signs a "no records of this type"
answer on the fly for every missing name, leaving nothing to walk.

### 26. Describe a safe way to enable DNSSEC.

Lower TTLs and the SOA negative TTL; sign the zone without publishing a
DS and wait the old maximum TTL; publish the DS at the registrar; watch
for two weeks with alarms on the signer (for Route 53,
`DNSSECInternalFailure` and `DNSSECKeySigningKeysNeedingAction`); then
raise TTLs. To roll back, remove the DS first, wait out its TTL, and only
then stop signing.

### 27. How do ZSK and KSK rollovers differ, and what are CDS records?

A ZSK rollover is internal: pre-publish the new key, switch signing, wait
the longest TTL, remove the old key. A KSK rollover changes the DS at the
parent: double-DS (publish both, wait the parent's DS TTL, remove the
old). CDS and CDNSKEY records let the child publish the DS it wants, so
registries that scan for them update it automatically.

### 28. What happened to the root KSK in 2026?

The new root key-signing key, KSK-2024 (key tag 38696), began signing the
root zone on 11 October 2026. Validating resolver operators should confirm
it is in their trust anchors rather than assume automatic updates (RFC
5011 or vendor updates) worked.

### 29. What do CAA `accounturi` and `validationmethods` add?

They bind issuance to one ACME account and to chosen challenge types
(RFC 8657), for example `0 issue "letsencrypt.org; accounturi=<url>;
validationmethods=dns-01"`. Someone who can serve a file on your web
server, or who has their own account at the same CA, still cannot obtain
a certificate.

### 30. How are certificate rules changing, and what does that mean for DNS?

Maximum certificate lifetime is 200 days since 15 March 2026, 100 days
from March 2027, and 47 days from March 2029, with domain-validation reuse
falling to 10 days. CAs must corroborate validation and CAA checks from
network perspectives at least 500 km apart. A new method checks a
standing TXT record at `_validation-persist.<domain>` naming the CA and
account. DNS automation for certificates is now mandatory, not optional.

### 31. Which kinds of dangling records exist, and which is worst?

A CNAME to a deleted cloud resource, an NS delegation to a deleted
hosted zone, an A record to a released IP, and a CNAME or MX into a
third-party domain that lapsed. The NS case is worst: whoever claims the
zone controls every name under it and can pass DNS-01 challenges for
all of them.

### 32. How does DNS amplification work, and what should authoritative operators do?

Attackers send small queries with the victim's spoofed source address to
servers that return large answers; CISA lists an amplification factor of
28 to 54 for DNS. Run no open recursion on authoritative servers, answer
`ANY` minimally (RFC 8482), enable response rate limiting, prefer compact
ECDSA signatures, and rely on networks filtering spoofed sources (BCP 38).

### 33. How do you give an ACME DNS-01 client least privilege on Route 53?

Allow `route53:ChangeResourceRecordSets` on one hosted zone with
`ForAllValues:StringEquals` conditions on
`route53:ChangeResourceRecordSetsNormalizedRecordNames` (the
`_acme-challenge` names, lowercase without the trailing dot) and
`route53:ChangeResourceRecordSetsRecordTypes` (`TXT`), plus
`ListHostedZones` and `GetChange`. Combined with CAA `accounturi`, a leaked
key cannot get certificates from another account.

## Private DNS and split horizon

### 34. How does a Node.js process on Linux resolve a hostname?

`http`, `net`, and `fetch` call `dns.lookup()`, which runs glibc's
`getaddrinfo()` on libuv's threadpool. NSS reads `/etc/nsswitch.conf`
(`hosts: files dns`), checks `/etc/hosts`, then sends a DNS query to the
server in `/etc/resolv.conf`, often systemd-resolved's stub at
`127.0.0.53`, which forwards to the cloud's VPC resolver. That resolver
applies forwarding rules, then private zones, then public recursion.

### 35. Why does the difference between `dns.lookup()` and `dns.resolve4()` matter?

`lookup()` uses the operating system (so `/etc/hosts` and NSS apply) but
blocks one of libuv's four default threads per lookup, shared with file
system and crypto work; slow DNS can stall unrelated work. `resolve4()`
uses c-ares, queries DNS servers directly and asynchronously, and ignores
`/etc/hosts`. Node.js caches neither.

### 36. What do `search` and `ndots` do in resolv.conf?

A name with fewer dots than `ndots` (default 1) is tried with each search
suffix before being tried as-is. With `ndots:2` and `search
svc.example.com`, `api.prod` is tried as `api.prod.svc.example.com` first.
Kubernetes sets `ndots:5`, which makes external lookups try several
search domains first. Also remember: at most three nameservers, a 5-second
timeout, and 2 attempts by default.

### 37. What are systemd-resolved routing domains, and what is 127.0.0.54?

A routing domain such as `~corp.example.com` sends names under it to a
particular link's DNS server without adding it to the search list; `~.`
makes a link the default route. `127.0.0.53` is the full stub (cache,
DNSSEC, LLMNR, mDNS); `127.0.0.54` only proxies queries to the upstream
servers.

### 38. Where is the built-in resolver in AWS, Azure, and Google Cloud?

AWS: the VPC base address + 2, `169.254.169.253`, or `fd00:ec2::253`,
limited to 1,024 packets per second per network interface (shared with
metadata and NTP). Azure: `168.63.129.16`. Google Cloud: the metadata
server, `169.254.169.254`. AWS renamed its resolver Route 53 VPC Resolver
when it launched Route 53 Global Resolver.

### 39. What happens when a private zone matches a name but lacks the record?

All three clouds return NXDOMAIN; the resolver does not fall back to
public DNS. A private `example.com` zone therefore hides `www.example.com`
inside the VPC. Fixes: copy the public records, use Route 53's public DNS
fallback (an `ADVANCED`-tier feature that never covers the apex or
wildcards) or Azure's fallback to internet for Private Link zones, or
better, use a private subdomain such as `internal.example.com`.

### 40. How do inbound and outbound resolver endpoints work?

Inbound endpoints are addresses in your subnets that on-premises DNS
servers use as conditional-forwarder targets to resolve cloud names,
private zones included. Outbound endpoints with forwarding rules send
named domains, such as `corp.example.com`, from the cloud resolver to
on-premises servers. On AWS the most specific rule wins and a rule beats
a private zone of the same name; forwarding to VPC + 2 from outside is
unsupported.

### 41. What is split-horizon DNS, and what breaks?

The same name returns different answers inside and outside a network,
for example an internal load balancer for VPC clients. Breakage: missing
names inside the private copy, certificate validation that needs public
DNS, laptops that cache a private answer and move networks, validating
resolvers that reject unsigned private overrides, and confusing
debugging. Short TTLs and keeping both zones in code help.

### 42. Which names should internal services use?

A subdomain of a domain you own (`internal.example.com`) or the reserved
`.internal`, which ICANN set aside permanently in 2024. `home.arpa` is for
home networks, `.local` belongs to multicast DNS, and `.test`,
`.example`, `.invalid`, `.localhost` are special-use. Never invent a TLD.

### 43. How do private endpoints rely on DNS?

A private endpoint gives a cloud service a private IP in your network,
and a private zone (for example a `privatelink` zone on Azure) overrides
the service's public name so clients inside resolve the private address.
If the zone is not linked to the network, or clients use DNS servers that
do not forward to the cloud resolver, traffic silently goes to the
public endpoint.

## Email sending services

### 44. What does an email sending service do that your own SMTP server does not?

It brings IP reputation and managed pools, per-destination queues and
retries, DKIM signing, bounce and complaint processing with feedback
loops, a suppression list, events by webhook, templates, analytics,
inbound processing, and a team that handles blocklists and abuse.

### 45. SMTP or an HTTP API?

SMTP (port 587 with STARTTLS) works with any provider and with software
that only speaks SMTP, and needs pooled connections for throughput. HTTP
APIs give clear status codes, tags, metadata, templates, batch sends, and
idempotency keys. Use the API for new code, SMTP for legacy software or a
provider-neutral fallback.

### 46. Why send email from a worker through an outbox?

The request handler records the email in the same transaction as the
business change and returns; a worker sends it. A provider outage then
delays mail instead of failing sign-ups, nothing is sent for rolled-back
transactions, retries and rate limits live in one place, and spikes such
as digests are smoothed.

### 47. How do you make sends idempotent?

Give each logical email a stable key, such as `pwreset:<userId>:<tokenId>`,
pass it as the provider's idempotency key where supported (Resend keeps
keys for 24 hours), and record the provider's message ID before
acknowledging the job. Retry only `429`, `5xx`, timeouts, and SMTP `4xx`.

### 48. Which events must update the suppression list, and why are opens unreliable?

Hard bounces and complaints immediately; soft bounces after repeated
failures; unsubscribes for their category. Deliveries, deferrals, opens,
and clicks must not. Opens come from a tracking image, and privacy
features in mail clients preload images, so open rates are inflated.

### 49. How do you secure email provider webhooks?

Verify every request with the provider's mechanism (Mailgun's
HMAC-SHA256 over timestamp and token with the webhook signing key,
SendGrid's ECDSA signature header, SNS message signatures for SES),
compare in constant time, reject stale timestamps and replayed tokens,
answer `2xx` quickly, and make processing idempotent because events can
repeat or arrive out of order.

### 50. How does inbound email reach an application?

An MX record for a dedicated subdomain (`reply.example.com`) points at a
provider's inbound service, which parses each message and posts it to
your endpoint or stores it (SES receipt rules to S3 and Lambda, SendGrid
Inbound Parse, Mailgun Routes, Postmark inbound, Cloudflare Email
Workers). Sign reply addresses, strip quoted text, and treat attachments
as untrusted uploads.

### 51. Why is self-hosting outbound mail on a cloud VM rarely worth it?

Outbound port 25 is blocked by default on AWS and Google Cloud and on most
Azure subscriptions; a new cloud IP has no reputation or a bad one; and
you must run reverse DNS, TLS, DKIM, bounce handling, feedback loops,
blocklist monitoring, and on-call. Relaying through a provider on port
587 keeps their reputation.

### 52. How would you choose a sending service?

SES for large volume on AWS at the lowest unit cost, building more
yourself; Postmark for transactional deliverability and logs; Resend for
developer experience and a quick start; Mailgun for inbound routes or an
EU region; Brevo, SendGrid, or Mailchimp Transactional when marketing
campaigns live alongside. Avoid Azure Communication Services Email for
new work: it is retiring on 30 September 2028.

## Scenario-based questions

### 53. After a change pushed to two DNS providers, some users get NXDOMAIN for a new record. What do you check?

**What to check first:** query each nameserver in the delegation directly
with `dig @<ns> name +norecurse`.

**How to confirm:** one provider returns the record, the other returns
NXDOMAIN; the sync job's log shows a failure for that provider, or the
record was added by hand at one of them.

**Likely causes and fixes:** a partial sync or a console edit. Re-run the
sync from code, alert on per-provider differences, and remember that
resolvers that already cached the NXDOMAIN keep it for the negative TTL.
See [authoritative DNS hosting and DNS as code](authoritative-dns-hosting-and-dns-as-code.md).

### 54. Overnight, the site serves a phishing page with a valid certificate, and nobody changed DNS in code. What happened?

**What to check first:** the delegation at the registry (RDAP, or
`dig +norecurse NS example.com @a.gtld-servers.net`) and Certificate
Transparency logs.

**How to confirm:** the NS set points at unknown nameservers, the
registrar's audit log shows a login or support-assisted change, and CT
shows a new certificate.

**Likely causes and fixes:** a compromised registrar account or social
engineering. Restore the nameservers, rotate credentials, enforce
security-key MFA, ask the CA to revoke, add registry lock, and alert on NS
changes. See [DNSSEC, CAA and DNS security](dnssec-caa-and-dns-security.md).

### 55. A week after enabling DNSSEC on Route 53, every validating resolver returns SERVFAIL. What do you check?

**What to check first:** `dig +dnssec example.com SOA` and `dig +cd`, and
the `DNSSECKeySigningKeysNeedingAction` metric.

**How to confirm:** answers work with `+cd`; EDE 7 (Signature Expired);
the KSK is in `ACTION_NEEDED` because the KMS key was disabled or its
policy changed.

**Likely causes and fixes:** the signer cannot use its KMS key. Restore
the key and its policy so signing resumes; if that is impossible quickly,
remove the DS and wait out its TTL. Keep the alarms paging. See
[DNSSEC, CAA and DNS security](dnssec-caa-and-dns-security.md).

### 56. Inside the VPC, `www.example.com` and email verification lookups stopped working after the team created a private zone. Why?

**What to check first:** `dig www.example.com` from an instance and the
list of private zones associated with the VPC.

**How to confirm:** NXDOMAIN inside, a normal answer outside; a private
hosted zone named `example.com` holds only `api`.

**Likely causes and fixes:** a private zone owns its whole namespace and
does not fall back to public DNS. Copy the needed records, enable public
DNS fallback on the zone (ADVANCED tier, not for the apex), or replace it
with `internal.example.com`. See
[private DNS and split horizon](private-dns-and-split-horizon.md).

### 57. Office users cannot resolve `db.internal.example.com`, but VPC instances can. What do you check?

**What to check first:** the office DNS servers' conditional forwarders
and the inbound endpoint's addresses.

**How to confirm:** `dig @10.0.9.10 db.internal.example.com` from the
office times out (blocked) or works (then the forwarder is missing).

**Likely causes and fixes:** no conditional forwarder for
`internal.example.com`, a forwarder pointing at VPC + 2 instead of the
inbound endpoint, or a security group missing UDP and TCP 53 from the
office range. Fix the forwarder with every endpoint address and open
both protocols. See [private DNS and split horizon](private-dns-and-split-horizon.md).

### 58. A Node.js API's latency rises with traffic while CPU stays low, and logs show `EAI_AGAIN`. What is going on?

**What to check first:** how many new outbound connections the service
opens and where DNS queries go.

**How to confirm:** no keep-alive on outbound HTTP clients, many
concurrent `dns.lookup()` calls, and on EC2 the ENA
`linklocal_allowance_exceeded` counter rising.

**Likely causes and fixes:** every request resolves again through
libuv's four-thread pool and the VPC resolver's 1,024 packets per second
limit is hit. Enable keep-alive agents, add a TTL-aware cache or a local
caching resolver, and size `UV_THREADPOOL_SIZE` after measuring. See
[private DNS and split horizon](private-dns-and-split-horizon.md).

### 59. After the dev team's AWS account was closed, `test.dev.example.com` serves someone else's content. How?

**What to check first:** the NS records for `dev.example.com` in the
production zone, and who answers for them.

**How to confirm:** the delegation still points at the deleted zone's
nameservers, which now host a zone for `dev.example.com` created by
someone else (or answer `REFUSED`).

**Likely causes and fixes:** a dangling NS delegation. Delete the
delegation, treat it as a security incident (check CT logs and cookies
scoped to `example.com`), and add delegation removal to the
account-closure checklist and a scheduled dangling-record scan. See
[DNSSEC, CAA and DNS security](dnssec-caa-and-dns-security.md).

### 60. The DNS pipeline stops with "Too many deletes". What do you do?

**What to check first:** the dry-run plan: which records it wants to
delete and why.

**How to confirm:** the deletes are records created by hand or by
another tool (for example ExternalDNS) that are not in the YAML.

**Likely causes and fixes:** OctoDNS's 30% safety threshold caught an
ownership gap. Import the records (`octodns-dump`) or exclude them, then
re-run; never pass `--force` without reading the plan. See
[authoritative DNS hosting and DNS as code](authoritative-dns-hosting-and-dns-as-code.md).

### 61. A managed secondary keeps serving old records after edits on the BIND hidden primary. What do you check?

**What to check first:** SOA serials on the primary and on the
secondary's servers.

**How to confirm:** the primary's serial increased, the secondary's did
not; the primary's log shows NOTIFY not acknowledged or transfers
refused with `BADTIME` or `BADKEY`.

**Likely causes and fixes:** NOTIFY or transfer ports blocked from the
provider's addresses, a TSIG key mismatch, or clock drift beyond TSIG's
fudge window. Open the ports for the provider's ranges, fix the key, run
NTP, and alert on serial differences. See
[authoritative DNS hosting and DNS as code](authoritative-dns-hosting-and-dns-as-code.md).

### 62. Users receive the same password reset email twice. Why?

**What to check first:** the worker's logs for that job and the provider
message IDs recorded for it.

**How to confirm:** two provider message IDs for one job; the first
request timed out on the client side but succeeded at the provider.

**Likely causes and fixes:** a retry without idempotency. Send a stable
idempotency key per logical email, record the message ID before
acknowledging the job, and keep retries to `429`, `5xx`, and timeouts. See
[email sending services](email-sending-services.md).

### 63. The email provider pauses the account a day after the team imported old users. What happened, and what now?

**What to check first:** bounce and complaint rates in the provider's
dashboard for the last day.

**How to confirm:** a spike of hard bounces and complaints from the
imported addresses; bounce events reached a webhook that was not
processing them.

**Likely causes and fixes:** an old, unverified list. Stop the campaign,
suppress every hard bounce and complaint, process events from now on,
send only to opted-in recent users, and work with the provider's
compliance team to reinstate the account. See
[email sending services](email-sending-services.md).

### 64. The site shows the registrar's parking page, although auto-renew was switched on. What do you check?

**What to check first:** the domain's status and expiry date in RDAP at
the registry, not in the registrar's dashboard.

**How to confirm:** RDAP shows `autoRenewPeriod` or `redemptionPeriod`
and an expiration date in the past; the registrar's renewal and payment
emails went to an address nobody reads.

**Likely causes and fixes:** the renewal charge failed (an expired card)
or the notices reached a former employee. Renew or restore immediately
(restoring from redemption costs far more than renewing), move the
contacts to a role mailbox, keep a valid payment method, and add an RDAP
expiry check to monitoring. See
[domain registrars and DNS providers](domain-registrars-and-dns-providers.md).

## Further learning

- [Domains and DNS configuration overview](../domains-and-dns-configuration.md)
- [Domain registrars and DNS providers](domain-registrars-and-dns-providers.md) ·
  [Authoritative DNS hosting and DNS as code](authoritative-dns-hosting-and-dns-as-code.md) ·
  [DNSSEC, CAA and DNS security](dnssec-caa-and-dns-security.md) ·
  [Private DNS and split horizon](private-dns-and-split-horizon.md) ·
  [Email sending services](email-sending-services.md)
- [Cheat sheet](cheat-sheet.md)
- [RFC 1034: Domain Names, Concepts and Facilities](https://www.rfc-editor.org/rfc/rfc1034)
- [DNSViz](https://dnsviz.net/)
