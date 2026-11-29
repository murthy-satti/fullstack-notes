# Private DNS and Split Horizon

Not every name belongs on the internet. TaskFlow's database, its internal
load balancer, an on-premises directory, and a cloud service reached over
a private endpoint all need names that only machines inside the network
can resolve, and sometimes the same name (`api.example.com`) should give
a private address inside the network and a public one outside. This
lesson follows a name from the application's function call to the
packet, then covers the resolvers built into cloud networks, private
zones on AWS, Azure, and Google Cloud, hybrid resolution between a VPC
and an office or data centre, split-horizon designs and their traps, and
how to name internal services.

Kubernetes Service names, CoreDNS, and the `ndots:5` trap are covered in
[pods, deployments and services](../../08-devops-and-deployment/kubernetes/pods-deployments-and-services.md);
service discovery more broadly in
[service discovery and service mesh](../../08-devops-and-deployment/load-balancing-and-multi-server/service-discovery-and-service-mesh.md);
and DNS filtering and query logging in VPCs in
[network security in the cloud](../../08-devops-and-deployment/devsecops-and-cloud-security/network-security-in-the-cloud.md).

## Why it matters

Private DNS failures look like application bugs: a connection string
that works on a laptop but not in the VPC, a deploy that cannot reach the
database because a private zone shadows a public name, a Node.js service
whose latency climbs because every request blocks on a DNS lookup in a
four-thread pool, or a VPN user who resolves the internal API to its
public address and is blocked by the firewall. Each comes from a precise
rule about which resolver answers which name, and in what order.

Private DNS is also a security boundary. Internal hostnames, private IPs,
and the shape of your network stay off the public internet, and private
endpoints for cloud services (S3, Azure Storage, managed databases) only
work if the right private zone overrides the public name.

## Real-world usage

- **A private zone owns its whole namespace.** AWS's
  [private hosted zone considerations](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-considerations.html)
  state that when a private zone matches a query and the name does not
  exist in it, the VPC Resolver "returns NXDOMAIN ... and doesn't retry
  the query against public DNS", unless public DNS fallback is enabled on
  the zone (an `ADVANCED`-tier feature).
- **Azure's fix for Private Link zones.** Microsoft's
  [fallback to internet](https://learn.microsoft.com/en-us/azure/dns/private-dns-fallback)
  guide describes the `NxDomainRedirect` resolution policy on a virtual
  network link, which retries a query publicly when a `privatelink` zone
  answers NXDOMAIN, for resources whose private endpoints live in another
  team's zone.
- **A documented resolution order.** Google Cloud's
  [VPC name resolution order](https://docs.cloud.google.com/dns/docs/vpc-name-res-order)
  lists the steps: outbound server policy, response policies, private
  zones (including forwarding and peering zones), Compute Engine internal
  DNS, then public DNS.
- **A TLD for private networks.** In July 2024 the ICANN Board
  ([Resolution 2024.07.29.06](https://www.icann.org/en/board-activities-and-meetings/materials/approved-resolutions-special-meeting-of-the-icann-board-29-07-2024-en))
  reserved `.internal` permanently for private use, so it will never be
  delegated in the public root.
- **Containers have their own resolver.** Docker's
  [networking documentation](https://docs.docker.com/engine/network/)
  explains that containers on a user-defined network use the embedded DNS
  server at `127.0.0.11`, which resolves other containers by name and
  forwards everything else to the host's DNS servers.

**Popular tools and providers:** Route 53 private hosted zones, Route 53
VPC Resolver and Global Resolver, Route 53 Profiles; Azure Private DNS
and Azure DNS Private Resolver; Google Cloud DNS private, forwarding, and
peering zones; systemd-resolved, dnsmasq, Unbound, BIND, CoreDNS,
Docker's embedded DNS, and Consul DNS.

## How it works

### From a function call to a DNS packet

![Diagram: the TaskFlow API on Node.js 24 connects to db.internal.example.com. dns.lookup calls getaddrinfo on the libuv threadpool and is used by http, net, and fetch; it reads the hosts line of /etc/nsswitch.conf, files then dns: files means /etc/hosts, dns means /etc/resolv.conf with nameserver 127.0.0.53, search, and ndots. dns.resolve functions use c-ares, read servers from resolv.conf, and skip /etc/hosts. The systemd-resolved stub at 127.0.0.53 caches and routes by routing domains, then forwards to the VPC resolver at VPC+2 or 169.254.169.253, limited to 1,024 packets per second per interface, which checks forwarding rules first (corp.example.com to on-premises DNS through an outbound endpoint), then private zones (internal.example.com, NXDOMAIN if a name is missing), then public DNS by recursion.](name-resolution-path.svg)

On Linux, almost every program resolves names through glibc's
`getaddrinfo()`:

- **`/etc/nsswitch.conf`** decides the sources and their order; a typical
  server line is `hosts: files dns`. `files` is **`/etc/hosts`**, checked
  first, which is why a stale entry there overrides DNS for every program
  on the machine.
- **`/etc/resolv.conf`** configures the DNS client. At most three
  `nameserver` lines are used (`MAXNS`); `search` lists suffixes tried
  for short names; `options ndots:n` (default 1) sets how many dots a
  name needs before it is tried as-is first; `timeout:n` (default 5 s)
  and `attempts:n` (default 2) decide how long a dead server stalls
  every lookup; `rotate` spreads load across servers.
- **systemd-resolved** (Ubuntu, Fedora, and others) points resolv.conf at
  its stub, `127.0.0.53`, which caches, validates DNSSEC if enabled, and
  sends each name to the right link's servers using *routing domains*
  (`~corp.example.com` means "send names under corp.example.com to this
  link's DNS server"). A second stub, `127.0.0.54`, only proxies queries
  upstream. `resolvectl status` shows what is really configured.

Node.js adds its own details:

- `dns.lookup()` (used implicitly by `http`, `net`, `fetch`, and most
  database drivers) calls `getaddrinfo()` on libuv's threadpool, which
  has **4 threads by default** (`UV_THREADPOOL_SIZE`), shared with file
  system and crypto work. Slow DNS therefore stalls unrelated work.
- `dns.resolve4()` and friends use c-ares, ask DNS servers directly, and
  ignore `/etc/hosts`.
- **Node.js does not cache DNS results.** Every new connection resolves
  again; keep-alive agents and a small cache (example below) avoid that.
- Results come back in the order the resolver returned them, and
  `net.connect` tries IPv6 and IPv4 addresses with Happy Eyeballs
  (`autoSelectFamily`) by default in current versions.

Containers add one more hop: Docker's embedded server at `127.0.0.11` on
user-defined networks, and in Kubernetes, CoreDNS with search domains and
`ndots:5`, which turns one external lookup into several.

### The resolver every cloud network gives you

| Cloud | Built-in resolver | What it answers | Limits and notes |
|---|---|---|---|
| AWS | Route 53 VPC Resolver at the VPC base address + 2, `169.254.169.253`, `fd00:ec2::253` | Private hosted zones, EC2 names, public names | 1,024 packets per second per network interface (shared with instance metadata and NTP); cannot be filtered by security groups |
| Azure | `168.63.129.16` | Private DNS zones linked to the VNet, VM names, public names | Custom DNS servers on the VNet replace it for VMs |
| Google Cloud | The metadata server, `169.254.169.254` | Private, forwarding, and peering zones, Compute Engine internal names (`VM.ZONE.c.PROJECT.internal`), public names | Evaluated in the documented order above |

AWS renamed its resolver in 2025: "Route 53 Resolver" is now **Route 53
VPC Resolver**, to distinguish it from **Route 53 Global Resolver**,
an anycast resolver reachable
from the internet by authorised clients such as offices and remote
workers, with DNS filtering and DNS over HTTPS or TLS.

### Private zones on AWS, Azure, and Google Cloud

| | Route 53 private hosted zone | Azure Private DNS zone | Cloud DNS private zone |
|---|---|---|---|
| Visible to | Associated VPCs, any account (via association authorization) or via Route 53 Profiles | Virtual networks with a virtual network link | VPC networks listed in the zone's visibility |
| Automatic VM records | No (EC2 has its own names) | Autoregistration on one link per VNet | Compute Engine internal DNS |
| Name exists in a matching zone but not the record | NXDOMAIN; optional public DNS fallback (`ADVANCED` tier) | NXDOMAIN; fallback to internet only for Private Link zones | NXDOMAIN |
| Overlapping zones | Most specific zone wins; a forwarding rule for the same name wins over a zone | Most specific zone wins | Most specific zone wins |
| Requirements | `enableDnsSupport` and `enableDnsHostnames` on the VPC | VNet using Azure-provided DNS (or a resolver that forwards to it) | VMs using the metadata server |

The NXDOMAIN row is the trap that catches everyone. A private zone named
`example.com`, created to override one record, makes every other
`example.com` name (`www`, `app`, verification records) disappear inside
the VPC. Either copy every public record into it, enable the provider's
fallback where it exists, or (best) create the private zone for a
subdomain such as `internal.example.com` and leave `example.com` alone.

**Private endpoints use the same mechanism.** An interface endpoint for a
cloud service (AWS PrivateLink "private DNS", Azure Private Link, Google
Private Service Connect) works by placing a private zone in front of the
service's public name, so `example-taskflow-uploads.blob.core.windows.net`
resolves to a private IP inside the VNet and to the public IP outside.
The networking side is covered in
[NAT, private endpoints and peering](../cloud-networking/nat-private-endpoints-and-peering.md).

### Hybrid DNS: inbound and outbound endpoints

![Diagram: inside an AWS VPC 10.0.0.0/16, a TaskFlow API task asks the VPC resolver at 10.0.0.2 for api.example.com; the private zone example.com, linked only to this VPC, answers 10.0.2.20, while the public zone example.com answers internet users with 198.51.100.20, the load balancer: the same name with two answers. For corp.example.com the resolver follows a forwarding rule to an outbound endpoint, across the VPN or Direct Connect, to the corporate DNS servers. In the other direction, an office laptop asks the corporate DNS servers for db.internal.example.com; they forward internal.example.com to the inbound endpoint at 10.0.9.10 and 10.0.10.10, which hands the query to the VPC resolver.](hybrid-dns-and-split-horizon.svg)

The built-in resolvers answer only for clients inside the cloud network,
and forwarding queries to the VPC + 2 address from outside is
unsupported. Endpoints bridge the gap:

- **Inbound endpoints** are IP addresses in your subnets that accept
  queries from on-premises DNS servers (configured there as conditional
  forwarders) and answer them as the cloud resolver would, private zones
  included.
- **Outbound endpoints** plus **forwarding rules** send queries for named
  domains (`corp.example.com`) from the cloud resolver to on-premises
  servers.

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Service | Route 53 VPC Resolver endpoints and rules | Azure DNS Private Resolver | Cloud DNS |
| Inbound | Inbound endpoint (one network interface per address, two or more AZs) | Inbound endpoint in a dedicated subnet delegated to `Microsoft.Network/dnsResolvers` | Inbound server policy |
| Outbound | Outbound endpoint plus rules of type forward, system, or delegation; most specific wins; shared with AWS RAM | Outbound endpoint plus a forwarding ruleset (up to 1,000 rules) linked to VNets | Forwarding zone with target name servers |
| Sharing across accounts | AWS RAM, Route 53 Profiles | Ruleset links to many VNets | DNS peering zones, cross-project binding |

Plan for capacity and failure: put endpoint addresses in at least two
zones, give on-premises forwarders every address, and remember that the
VPN or Direct Connect link is now on the DNS path. Azure documents a
limit of 10,000 queries per second per endpoint and subnets between /28
and /24.

### Split horizon: designs and traps

Split horizon (split-view) DNS gives different answers to the same name
depending on who asks. Typical uses: send internal clients to an
internal load balancer instead of hairpinning through the internet,
override a cloud service's public name with a private endpoint, or hide
staging systems.

| Design | How | Trade-off |
|---|---|---|
| Same zone name, public and private | Route 53 public and private zones both named `example.com`; Azure and Google the same | Every public name must be duplicated or fall back; two copies to keep in sync |
| Separate internal subdomain | `internal.example.com` exists only privately | Clean; names differ inside and outside, so configuration must use the right one |
| Views on one server | BIND `view` blocks with `match-clients` | Full control; you run the servers |
| Per-client override | `/etc/hosts`, a VPN's routing domain | Quick for one machine; invisible drift if left behind |

What breaks with split horizon:

- **Missing names** inside, as described above.
- **Certificates.** Public CAs validate through public DNS; an internal
  name that exists only privately needs a private CA, or a public name
  that also resolves publicly for validation (DNS-01 on the public zone
  works for names that only resolve privately).
- **Caches crossing boundaries.** A laptop that resolved
  `api.example.com` at the office keeps the private address on the hotel
  network until the TTL expires; keep private TTLs short.
- **DNSSEC.** Private zones are usually unsigned; a validating resolver
  that sees a signed public parent and an unsigned private override can
  reject the private answer. Cloud resolvers handle their own private
  zones; on-premises validating resolvers need negative trust anchors or
  forwarding exemptions.
- **Debugging.** "It resolves for me" means nothing until you know which
  view answered; always say where the query came from.

### Naming internal services

| Choice | Status | Use |
|---|---|---|
| Subdomain of a domain you own (`internal.example.com`) | Always safe | The default for companies |
| `.internal` | Reserved for private use by ICANN in 2024 | Private networks where a company domain is impractical |
| `home.arpa` | RFC 8375 | Home networks |
| `.local` | Multicast DNS (RFC 6762) | Avoid for unicast DNS; Azure's docs warn against it |
| `.test`, `.example`, `.invalid`, `.localhost` | Special-use (RFC 6761) | Tests and documentation |
| An invented TLD (`.corp`, `.dev`, `.app`) | Unsafe | Names collide when the TLD is delegated: `.dev` and `.app` are now real, HSTS-preloaded TLDs |

## When to use and when not to use

| Situation | Approach |
|---|---|
| Internal names for databases, queues, internal load balancers | A private zone for `internal.example.com`, managed in code |
| Internal clients should reach `api.example.com` privately | Split horizon with every public record copied (or fallback enabled), short TTLs |
| A VPC and an office network must resolve each other | Inbound and outbound endpoints with conditional forwarders on both sides |
| Many accounts or VPCs need the same DNS setup | Route 53 Profiles, Azure ruleset links, Google DNS peering |
| One developer needs to test a new server | `curl --resolve` or a temporary `/etc/hosts` entry, removed afterwards |
| Service discovery for short-lived containers | The orchestrator's DNS (CoreDNS) or a service registry, not hand-made records |

Do not point every VM at a self-managed DNS server "for control" when the
cloud resolver plus private zones does the job; you take on its
availability and lose features such as private endpoint resolution. Do
not create a private zone with the same name as your public zone unless
you mean to own every name in it.

## Practical examples

### Route 53: a private zone, split horizon, and hybrid forwarding (Terraform)

```hcl
# infra/dns/private.tf: private zones, a split-horizon record, and hybrid forwarding for the TaskFlow VPC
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
  region = "us-east-1"
}

variable "vpc_id" {
  type = string
}

variable "resolver_subnet_ids" {
  type        = list(string)
  description = "Two private subnets in different Availability Zones"
}

variable "onprem_cidr" {
  type    = string
  default = "10.10.0.0/16"
}

variable "onprem_dns_ips" {
  type    = list(string)
  default = ["10.10.0.2", "10.10.0.3"]
}

variable "api_internal_lb" {
  type        = object({ dns_name = string, zone_id = string })
  description = "The internal load balancer in front of TaskFlow API"
}

# 1. A private zone for internal-only names
resource "aws_route53_zone" "internal" {
  name = "internal.example.com"
  vpc {
    vpc_id = var.vpc_id
  }
}

resource "aws_route53_record" "db" {
  zone_id = aws_route53_zone.internal.zone_id
  name    = "db.internal.example.com"
  type    = "A"
  ttl     = 60
  records = ["10.0.2.15"]
}

# 2. Split horizon: inside the VPC, api.example.com goes to the internal load balancer
resource "aws_route53_zone" "split" {
  name = "example.com"
  vpc {
    vpc_id = var.vpc_id
  }
}

resource "aws_route53_record" "api_private" {
  zone_id = aws_route53_zone.split.zone_id
  name    = "api.example.com"
  type    = "A"
  alias {
    name                   = var.api_internal_lb.dns_name
    zone_id                = var.api_internal_lb.zone_id
    evaluate_target_health = true
  }
}

# 3. Hybrid DNS: endpoints in two AZs, reachable only from the VPC and the office network
resource "aws_security_group" "resolver" {
  name   = "route53-resolver-endpoints"
  vpc_id = var.vpc_id

  ingress {
    description = "DNS from on-premises resolvers"
    from_port   = 53
    to_port     = 53
    protocol    = "udp"
    cidr_blocks = [var.onprem_cidr]
  }
  ingress {
    description = "DNS over TCP from on-premises resolvers"
    from_port   = 53
    to_port     = 53
    protocol    = "tcp"
    cidr_blocks = [var.onprem_cidr]
  }
  egress {
    description = "DNS to on-premises servers"
    from_port   = 53
    to_port     = 53
    protocol    = "udp"
    cidr_blocks = [var.onprem_cidr]
  }
  egress {
    description = "DNS over TCP to on-premises servers"
    from_port   = 53
    to_port     = 53
    protocol    = "tcp"
    cidr_blocks = [var.onprem_cidr]
  }
}

resource "aws_route53_resolver_endpoint" "inbound" {
  name               = "taskflow-inbound"
  direction          = "INBOUND"
  security_group_ids = [aws_security_group.resolver.id]
  dynamic "ip_address" {
    for_each = var.resolver_subnet_ids
    content {
      subnet_id = ip_address.value
    }
  }
}

resource "aws_route53_resolver_endpoint" "outbound" {
  name               = "taskflow-outbound"
  direction          = "OUTBOUND"
  security_group_ids = [aws_security_group.resolver.id]
  dynamic "ip_address" {
    for_each = var.resolver_subnet_ids
    content {
      subnet_id = ip_address.value
    }
  }
}

# Queries for corp.example.com (and below) leave through the outbound endpoint
resource "aws_route53_resolver_rule" "corp" {
  name                 = "forward-corp-example-com"
  domain_name          = "corp.example.com"
  rule_type            = "FORWARD"
  resolver_endpoint_id = aws_route53_resolver_endpoint.outbound.id
  dynamic "target_ip" {
    for_each = var.onprem_dns_ips
    content {
      ip   = target_ip.value
      port = 53
    }
  }
}

resource "aws_route53_resolver_rule_association" "corp" {
  resolver_rule_id = aws_route53_resolver_rule.corp.id
  vpc_id           = var.vpc_id
}

# Give these addresses to the on-premises DNS team as conditional-forwarder targets
output "inbound_endpoint_ips" {
  value = [for ip in aws_route53_resolver_endpoint.inbound.ip_address : ip.ip]
}
```

The private `example.com` zone now hides every public `example.com` name
inside the VPC. Either add the public records the VPC needs to it, or
move the zone to the `ADVANCED` tier and turn on public DNS fallback:

```bash
aws route53 update-hosted-zone-tier --hosted-zone-id Z11111112222222333333 --hosted-zone-tier ADVANCED
aws route53 update-hosted-zone-features --hosted-zone-id Z11111112222222333333 --enable-public-dns-fallback
```

Fallback never applies to the apex or to names covered by a wildcard, so
apex records such as MX must still be copied.

### Azure: a private zone with autoregistration (CLI)

```bash
# A private zone, linked to the VNet with automatic VM registration
az network private-dns zone create -g rg-taskflow -n internal.example.com
az network private-dns link vnet create -g rg-taskflow -z internal.example.com \
  -n taskflow-vnet-link -v taskflow-vnet --registration-enabled true
az network private-dns record-set a add-record -g rg-taskflow -z internal.example.com \
  -n db -a 10.1.2.15

# From a VM in the VNet: the Azure resolver answers from the zone
dig +short db.internal.example.com @168.63.129.16
```

A VNet can have autoregistration on only one linked zone. Turning
autoregistration off on a link deletes the records it created, and they
cannot be restored.

### Google Cloud: private and forwarding zones (gcloud)

```bash
# Private zone visible only to the taskflow-vpc network
gcloud dns managed-zones create internal-example \
  --dns-name=internal.example.com. --visibility=private \
  --networks=taskflow-vpc --description="TaskFlow internal names"
gcloud dns record-sets create db.internal.example.com. --zone=internal-example \
  --type=A --ttl=60 --rrdatas=10.2.2.15

# Forwarding zone: corp.example.com goes to the on-premises servers over the VPN
gcloud dns managed-zones create corp-forward \
  --dns-name=corp.example.com. --visibility=private --networks=taskflow-vpc \
  --forwarding-targets=10.10.0.2,10.10.0.3 --description="On-premises zone"
```

### Routing a VPN domain with systemd-resolved

```ini
# /etc/systemd/resolved.conf.d/corp.conf: send corp.example.com (only) to the office DNS server
[Resolve]
DNS=10.10.0.2
Domains=~corp.example.com
```

```bash
sudo systemctl restart systemd-resolved
resolvectl status | grep -A3 'Global'        # the routing domain and server
resolvectl query db.corp.example.com          # resolved through 10.10.0.2
getent hosts db.corp.example.com              # what getaddrinfo (and Node.js lookup) sees

# Per link instead (for example a WireGuard interface named wg0), until the next restart
sudo resolvectl dns wg0 10.10.0.2
sudo resolvectl domain wg0 '~corp.example.com'
```

The `~` makes `corp.example.com` a routing-only domain: names under it go
to that server, but it is not added to the search list. Without the `~`
it would also be a search domain.

### A TTL-aware DNS cache for outbound HTTPS in Node.js

Node.js resolves every new connection through the four-thread pool. For
a service that calls the same partner API thousands of times a minute,
a small cache that respects TTLs removes that work:

```js
// src/dns-cache.mjs: a small TTL-aware DNS cache for outbound HTTPS calls (Node.js 22+)
import { Resolver } from "node:dns/promises";
import { Agent } from "node:https";

const resolver = new Resolver({ timeout: 2000, tries: 2 });
const cache = new Map(); // hostname -> { addresses, expires }

export async function resolveCached(hostname, {
  now = Date.now,
  resolve4 = (h) => resolver.resolve4(h, { ttl: true }), // [{ address, ttl }]
} = {}) {
  const hit = cache.get(hostname);
  if (hit && hit.expires > now()) return hit.addresses;
  const records = await resolve4(hostname);
  const ttl = Math.min(Math.max(Math.min(...records.map((r) => r.ttl)), 5), 60); // honour TTL, clamp 5-60 s
  const addresses = records.map((r) => r.address);
  cache.set(hostname, { addresses, expires: now() + ttl * 1000 });
  return addresses;
}

// net calls lookup(hostname, options, callback); with autoSelectFamily it asks for all addresses
export function cachedLookup(hostname, options, callback) {
  resolveCached(hostname).then((addresses) => {
    if (options.all) return callback(null, addresses.map((address) => ({ address, family: 4 })));
    callback(null, addresses[Math.floor(Math.random() * addresses.length)], 4);
  }, callback);
}

export const agent = new Agent({ keepAlive: true, maxSockets: 50, lookup: cachedLookup });
```

```js
// src/partner-client.mjs: use the agent for one partner API
import https from "node:https";
import { agent } from "./dns-cache.mjs";

https.get("https://partner-api.example.net/v1/status", { agent }, (res) => {
  console.log(res.statusCode);
  res.resume();
});
```

- The cache honours the record's TTL but clamps it to 5 to 60 seconds, so
  a failover with a 60-second TTL is still followed.
- Because it uses `resolve4`, it skips `/etc/hosts` and IPv6; use it for
  external APIs, not for names you override locally.
- Keep-alive does most of the work: a reused connection needs no lookup
  at all. Recycle connections periodically so DNS changes are noticed.

### Debugging private resolution

```bash
getent hosts db.internal.example.com          # the answer applications get (NSS, /etc/hosts included)
dig db.internal.example.com                   # through resolv.conf's server (the stub)
dig @169.254.169.253 db.internal.example.com  # straight to the AWS VPC resolver, bypassing the stub
resolvectl query api.example.com              # which link and server answered on systemd-resolved
cat /etc/hosts; cat /etc/resolv.conf          # stale overrides and the real nameserver
```

On Windows, `Resolve-DnsName db.internal.example.com` uses the system
resolver and `Resolve-DnsName ... -Server 10.0.9.10` asks an inbound
endpoint directly. Comparing `getent` with `dig` separates `/etc/hosts`
and NSS problems from DNS problems.

## Best practices

- Name internal services under a subdomain you own, or `.internal`;
  never invent TLDs or use `.local` for unicast DNS.
- Prefer a private subdomain zone over a private copy of the public apex
  zone; if you need split horizon, keep both zones in code and short TTLs.
- Keep VMs on the cloud's resolver; add endpoints and rules for hybrid
  needs instead of self-managed DNS servers.
- Put resolver endpoints in two or more zones and give forwarders every
  address.
- Check `/etc/hosts`, the stub, and the VPC resolver separately when
  debugging; record where each query came from.
- In Node.js, reuse connections with keep-alive, cache lookups for hot
  hostnames, and raise `UV_THREADPOOL_SIZE` only after measuring.
- Watch DNS throttling (the 1,024 packets per second per interface limit
  on AWS) on hosts that resolve heavily; add a local cache.

## In production

- **A deploy cannot reach `www.example.com` from inside the VPC, but the
  site is up.**
  *Detect:* `dig www.example.com` in the VPC returns NXDOMAIN; outside it
  resolves. *Cause:* a private zone named `example.com` without that
  record. *Fix:* add the record, enable public DNS fallback, or replace
  the zone with an internal subdomain.
- **Lookups fail intermittently on busy EC2 hosts.**
  *Detect:* `EAI_AGAIN` or timeouts in application logs; the ENA
  driver's `linklocal_allowance_exceeded` counter (`ethtool -S eth0`)
  rises. *Cause:* more than 1,024 packets per second to the VPC resolver. *Fix:* cache locally
  (systemd-resolved, dnsmasq, or an application cache) and reuse
  connections.
- **Node.js latency rises with traffic although CPU is low.**
  *Detect:* event-loop delay is normal, but DNS and file operations queue;
  many concurrent outbound connections. *Cause:* `dns.lookup()` saturating
  libuv's four-thread pool. *Fix:* keep-alive agents, a TTL-aware cache,
  or a larger `UV_THREADPOOL_SIZE` after measuring.
- **Office users cannot resolve cloud-internal names.**
  *Detect:* `nslookup db.internal.example.com` from the office returns
  NXDOMAIN; from the VPC it works. *Cause:* no conditional forwarder to
  the inbound endpoint, or the endpoint's security group blocks the
  office range. *Fix:* add the forwarder for every endpoint address and
  allow UDP and TCP 53.
- **A private endpoint is created, but traffic still goes over the
  internet.**
  *Detect:* the service name resolves to a public IP inside the VNet.
  *Cause:* the `privatelink` zone is not linked to that VNet, or clients
  use custom DNS servers that do not forward to the cloud resolver.
  *Fix:* link the zone (or forward to the resolver), then re-test.
- **One server keeps talking to a retired host.**
  *Detect:* `getent hosts` differs from `dig`. *Cause:* a forgotten
  `/etc/hosts` entry. *Fix:* remove it and manage hosts files with
  configuration management, if at all.

## Important terminology

- **Stub resolver:** The client side of DNS on a host (glibc, c-ares, or a
  local stub such as `127.0.0.53`).
- **NSS:** The Name Service Switch, which orders sources such as
  `/etc/hosts` and DNS.
- **Search list and ndots:** Suffixes tried for short names, and the
  number of dots that makes a name be tried as-is first.
- **Routing domain:** A systemd-resolved domain that selects which DNS
  server handles a name.
- **Private zone:** A zone visible only from linked networks.
- **Inbound and outbound endpoints:** Resolver addresses that accept
  queries from outside a VPC, or send them out of it.
- **Forwarding rule (conditional forwarder):** A rule that sends one
  domain's queries to specific servers.
- **Split horizon:** Different answers for the same name depending on
  where the query comes from.
- **Autoregistration:** Automatic records for VMs in an Azure private
  zone.

## Common mistakes and misconceptions

- Creating a private zone for the public apex to override one record.
- Assuming `dns.resolve4()` and `dns.lookup()` return the same thing.
- Forwarding on-premises queries to the VPC + 2 address instead of an
  inbound endpoint.
- Using `.local` or an invented TLD for internal names.
- Leaving `/etc/hosts` entries behind after testing.
- Expecting Node.js to cache DNS.
- Testing from a laptop and concluding the VPC resolves the same way.
- Forgetting TCP port 53 in security groups and firewalls.

## Revision questions

1. Trace a call to `fetch("https://db.internal.example.com")` on an
   Ubuntu EC2 instance from Node.js to the answer, naming each file,
   process, and resolver involved.
2. Why does creating a private zone for `example.com` break
   `www.example.com` inside the VPC, and what are three fixes?
3. With `options ndots:2` and `search svc.example.com`, which names are
   tried, and in what order, for `api.prod`? (`api.prod` has one dot,
   fewer than 2, so `api.prod.svc.example.com` first, then `api.prod`.)
4. How do inbound and outbound endpoints differ, and which one does an
   office DNS server forward to?
5. When does a forwarding rule win over a private zone on AWS?
6. Name two things that break with split-horizon DNS and how to mitigate
   each.
7. A busy Node.js service makes 2,000 outbound HTTPS requests per second
   to one host without keep-alive. What happens to DNS, and what would
   you change?
8. Which internal naming choice would you use for a company network, and
   why not `.local`?

## Further learning

- [Amazon Route 53: What is Route 53 VPC Resolver?](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html)
- [Amazon Route 53: Public DNS fallback for private hosted zones](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-public-dns-fallback.html)
- [Azure DNS Private Resolver overview](https://learn.microsoft.com/en-us/azure/dns/dns-private-resolver-overview)
- [Azure Private DNS overview](https://learn.microsoft.com/en-us/azure/dns/private-dns-overview)
- [Google Cloud DNS: VPC name resolution order](https://docs.cloud.google.com/dns/docs/vpc-name-res-order)
- [systemd-resolved.service manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)
- [resolv.conf(5)](https://man7.org/linux/man-pages/man5/resolv.conf.5.html)
- [Node.js: DNS implementation considerations](https://nodejs.org/api/dns.html#implementation-considerations)
- Next: [email sending services](email-sending-services.md). Back to the [domains and DNS configuration overview](../domains-and-dns-configuration.md).
