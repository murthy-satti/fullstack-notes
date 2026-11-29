# VPCs, Subnets, and CIDR Planning

A virtual private cloud (VPC on AWS and Google Cloud, virtual network or
VNet on Azure) is an isolated network you define inside a provider's data
centers: you choose its IP address ranges, divide them into subnets,
decide with route tables where every packet goes next, and attach
gateways to the internet and to other networks. Every server, container
task, load balancer, and managed database you run sits in one. This lesson
explains how the three big providers model it underneath, the CIDR math
you need to plan it (with worked numbers and a runnable calculator), how
route tables pick a next hop, how IPv6 fits in, and how to plan address
space that still works when you add zones, regions, Kubernetes, peering,
and an office VPN years later.

The basic building blocks (a two-zone VPC with public and private subnets
built with the community Terraform module) are introduced in
[cloud building blocks](../../08-devops-and-deployment/infrastructure-as-code/cloud-building-blocks.md);
this page goes underneath them and across providers.

## Why it matters

Address space is the one network decision that is nearly impossible to
change later. On AWS you cannot resize a VPC's CIDR block, only add up to
five blocks by default; on Azure you cannot change the range of a subnet
that still holds resources; on every cloud, two networks with overlapping
ranges cannot be peered or routed to each other. A team that gives every
environment `10.0.0.0/16` "because it is the default" discovers the
problem on the day it needs a VPN to a partner, a peering to a shared
services VPC, or a merger, and the fix is to rebuild networks.

Subnet sizing fails in the opposite direction. A `/24` per tier looked
generous until each Kubernetes pod took a VPC address and a rolling deploy
doubled the task count for a few minutes: deploys then fail with "no free
addresses" at the worst moment. And route tables are where most
connectivity tickets end: a subnet that silently uses the main route
table, a default route pointing at the wrong gateway, or a private range
nobody routed that falls into `0.0.0.0/0` and disappears.

## Real-world usage

- **Slack (overlapping ranges block connectivity).** In
  [Building the next evolution of cloud networks at Slack](https://slack.engineering/building-the-next-evolution-of-cloud-networks-at-slack/)
  (2020), Slack's engineers explain that with hundreds of AWS accounts
  "the mis-management of CIDR ranges meant that we couldn't peer VPCs with
  overlapping CIDR ranges", which "led to a lot of administrative
  overhead". They moved to VPCs shared from central networking accounts
  and a Transit Gateway per region, peered between regions.
- **Google Cloud (the VPC is software on every host).** The NSDI 2018
  paper
  [Andromeda: Performance, Isolation, and Velocity at Scale in Cloud Network Virtualization](https://www.usenix.org/conference/nsdi18/presentation/dalton)
  describes the network virtualization stack behind Google Cloud VPCs:
  "Andromeda is designed around a flexible hierarchy of flow processing
  paths", with a fast path on each host and gateways for the long tail.
  That design is why a Google VPC can be global and why there is no
  physical router to size.
- **AWS (public IPv4 is now a cost line).** In
  [New - AWS Public IPv4 Address Charge + Public IP Insights](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/),
  AWS announced that from February 1, 2024 every public IPv4 address is
  billed per hour, attached or idle, citing the growing scarcity of IPv4.
  Designs that keep servers on private addresses behind load balancers
  and NAT, and that add IPv6, became cheaper as well as safer.
- **Amazon EKS (pods consume VPC addresses).** The
  [EKS custom networking guide](https://docs.aws.amazon.com/eks/latest/userguide/cni-custom-network.html)
  exists because the VPC CNI gives every pod a VPC address: when "there's
  a limited number of IPv4 addresses that are available in the subnet",
  pods can be placed in other subnets, typically carved from a secondary
  CIDR block, or the cluster can use IPv6 instead.

**Popular tools and providers:** Amazon VPC with VPC IPAM, Azure Virtual
Network with Azure Virtual Network Manager (and its IPAM pools), Google
Cloud VPC with Shared VPC, Terraform (`cidrsubnet()`), the community
`terraform-aws-modules/vpc` module, and the equivalent private networks
of smaller clouds: Oracle Cloud's virtual cloud networks (VCNs),
DigitalOcean VPC networks, Hetzner Cloud Networks, and Akamai Cloud VPCs.

## How it works

### What a virtual network is underneath

There is no switch with your name on it. Each physical host runs a
virtual switch (on AWS in the Nitro cards, on Google Cloud in Andromeda,
on Azure in the host's software-defined networking stack). When your VM
sends a packet to `10.20.33.15`, the host looks up which physical machine
runs that address in your VPC, wraps the packet in an outer packet
addressed to that machine (encapsulation), and the receiving host unwraps
it and delivers it. A mapping service tells hosts where every virtual
address lives. Three consequences follow:

- **Layer 3 only.** There is no broadcast, no multicast by default, and
  no ARP spoofing: Azure's FAQ says plainly that "virtual networks are
  Layer 3 overlays" without Layer 2 semantics. Tools that rely on
  broadcast (some clustering software, gratuitous ARP failover) need
  provider-specific alternatives.
- **The router is virtual and everywhere.** The `.1` address of a subnet
  is an implicit router implemented on every host; it never becomes a
  bottleneck, and you never patch it.
- **Isolation is enforced by the mapping.** Two customers can both use
  `10.0.0.0/16` because each packet is tagged with its VPC before it
  crosses the physical network.

### The three providers compared

![Diagram: three panels. AWS: a VPC 10.20.0.0/16 in us-east-1 is divided across zones a, b, and c, each with its own public /22 and app /20 subnet, because an AWS subnet lives in one zone. Azure: a VNet 10.21.0.0/16 has subnets drawn as bars across zones 1, 2, and 3, because Azure subnets are regional. Google Cloud: one global VPC contains a us-central1 subnet and a europe-west1 subnet, because the network spans regions and subnets are regional. Notes repeat the reserved addresses (5, 5, and 4) and the smallest subnets (/28, /29, /29).](vpc-scope-aws-azure-google.svg)

| | AWS VPC | Azure VNet | Google Cloud VPC |
|---|---|---|---|
| Scope of the network | One region | One region (spans its availability zones) | Global |
| Scope of a subnet | One availability zone | The whole region; each VM picks a zone | One region, all its zones |
| Allowed subnet sizes (IPv4) | `/16` to `/28` | `/29` to `/2` | `/29` up to `/4` (Google recommends at most `/8`) |
| Network size | Blocks of `/16` to `/28`; 5 blocks by default, up to 50 | One or more address prefixes (address space) | Defined by its subnets |
| Reserved per subnet | 5 (network, router, DNS, future, broadcast) | 5 (network, gateway, two for DNS, broadcast) | 4 in primary ranges (network, gateway, second-to-last, broadcast); none in secondary ranges |
| Grow a subnet | Not possible; add subnets or VPC CIDR blocks | Only while the subnet is empty | Expand the primary range in place, never shrink |
| Default network | Default VPC `172.31.0.0/16` with a public `/20` per zone | None | `default` auto mode network with a `/20` per region inside `10.128.0.0/9` |
| "Public" means | Subnet route table sends `0.0.0.0/0` to an internet gateway | A public IP or explicit outbound method on the resource | An external IP on the VM (plus the default route) |
| IPv6 | Amazon-provided `/56` per VPC (or `/44` to `/60` from IPAM or your own range); subnets `/44` to `/64` | Dual stack; subnets exactly `/64` | Dual stack or IPv6-only; `/64` per subnet, internal ranges from a `/48` ULA |

The reserved addresses explain why a `/24` never holds 256 servers. On
AWS, in `10.20.1.0/24`, `.0` is the network address, `.1` the VPC router,
`.2` the Amazon DNS resolver (the VPC base plus two; the base of every
subnet plus two is reserved too), `.3` is held for future use, and `.255`
is the broadcast address that a VPC does not support anyway. Azure
reserves `.0`, `.1` (default gateway), `.2` and `.3` (to map Azure DNS),
and the last address. Google Cloud reserves the network address, the
gateway (`.1`), the second-to-last address for future use, and the last.

### CIDR math, worked

A CIDR block such as `10.20.16.0/20` means "the first 20 bits are the
network, the remaining 12 bits number the hosts". Everything follows from
powers of two:

- Block size: `2^(32 - prefix)`. A `/20` has `2^12 = 4,096` addresses.
- Subnets of `/m` inside a `/n`: `2^(m - n)`. A `/16` holds sixteen `/20`
  blocks or four `/18` blocks.
- Alignment: a block must start on a multiple of its own size. `/20`
  blocks step by 16 in the third octet (`10.20.0.0`, `10.20.16.0`,
  `10.20.32.0`); `10.20.8.0/20` is not a valid network. Given as a VPC
  CIDR through the AWS CLI or API, it is silently changed to its
  canonical form, `10.20.0.0/20`, which is not the range you planned.
- Mask: a `/20` mask is twenty ones, `255.255.240.0`. An address is inside
  the block when `address AND mask` equals the network address.

| Prefix | Addresses | Usable on AWS and Azure | Usable on Google Cloud | Typical use |
|---|---|---|---|---|
| `/16` | 65,536 | 65,531 | 65,532 | A whole VPC (the largest AWS block) |
| `/18` | 16,384 | 16,379 | 16,380 | One zone's share of a `/16` |
| `/19` | 8,192 | 8,187 | 8,188 | A large app or pod subnet |
| `/20` | 4,096 | 4,091 | 4,092 | App subnet; AWS default subnets; Google auto mode subnets |
| `/22` | 1,024 | 1,019 | 1,020 | Public or data subnet |
| `/24` | 256 | 251 | 252 | A small tier |
| `/26` | 64 | 59 | 60 | Minimum `AzureBastionSubnet` |
| `/27` | 32 | 27 | 28 | Azure `GatewaySubnet` (the recommended minimum) |
| `/28` | 16 | 11 | 12 | Smallest AWS subnet |
| `/29` | 8 | not allowed on AWS; 3 on Azure | 4 | Smallest Azure and Google subnet |

![Diagram: the VPC 10.20.0.0/16 with 65,536 addresses is split into four /18 blocks of 16,384 addresses: AZ a 10.20.0.0/18, AZ b 10.20.64.0/18, AZ c 10.20.128.0/18, and a spare 10.20.192.0/18 for a fourth zone. A zoom of AZ a shows a public /22 at 10.20.0.0, free space, the app /20 at 10.20.16.0 with 4,091 usable addresses on AWS, a data /22 at 10.20.32.0, and free space from 10.20.36.0 to 10.20.63.255 for growth. Below, a worked check: 10.20.37.200 in binary is 00001010.00010100.0010 0101.11001000, the /20 mask 255.255.240.0 is twenty ones and twelve zeros, and their AND is 10.20.32.0, the network address, so the first 20 bits match and the address is inside 10.20.32.0 to 10.20.47.255.](cidr-plan-taskflow-vpc.svg)

Worked example: is `10.20.48.1` in `10.20.32.0/20`? Only the third octet
matters here, because the mask's third octet is `240` and the fourth is
`0`. `48` is `0011 0000`; `48 AND 240 = 48`, not `32`, so the address
belongs to the next block, `10.20.48.0/20`. The range of `10.20.32.0/20`
ends at `10.20.47.255`.

### Public, private, and isolated subnets: route tables decide

A subnet is not public because of a checkbox; it is public because of
where its packets can go. Each provider expresses that differently:

- **AWS.** Every subnet is associated with exactly one route table; if
  you never associate one, it silently uses the VPC's **main route
  table**. Every table has a `local` route for each VPC CIDR block. A
  subnet is public when its table sends `0.0.0.0/0` to an **internet
  gateway** (IGW); a private subnet sends it to a NAT gateway; an isolated
  subnet has no default route at all. The IGW performs one-to-one
  translation between an instance's private address and its public IPv4
  address: the instance itself only ever sees `10.20.x.y`.
- **Azure.** Each subnet gets **system routes** automatically: the VNet's
  address space to "Virtual network", `0.0.0.0/0` to "Internet", and the
  unused private ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`,
  `100.64.0.0/10`) to "None", which drops them. **User-defined routes**
  (UDRs) in a route table override them, typically `0.0.0.0/0` to a
  firewall's private IP ("Virtual appliance"). Since API versions released
  after March 31, 2026, new VNets create **private subnets** by default
  (`defaultOutboundAccess = false`): VMs get no implicit internet access
  until you attach a NAT gateway, a public IP, a load balancer outbound
  rule, or a firewall route.
- **Google Cloud.** Routes belong to the VPC network, not to subnets.
  Subnet routes are created automatically and always win for their
  ranges; a default route sends `0.0.0.0/0` to the **default internet
  gateway**, but only VMs with an external IP (or traffic through Cloud
  NAT) can use it. Custom static routes can target instances, internal
  load balancers, or VPN tunnels, and can be scoped to VMs with network
  tags.

All three pick a route the same way: the **longest prefix match** wins,
and only among equal prefixes do priorities apply (on AWS static routes
beat prefix-list routes, which beat propagated VPN and Direct Connect
routes; on Azure a UDR beats a BGP route, which beats a system route; on
Google Cloud a lower priority number wins).

![Diagram: the app subnet's route table lists 10.20.0.0/16 local, 10.36.0.0/16 to a staging peering, 10.200.0.0/16 to a transit gateway, the S3 prefix list to the S3 endpoint, 0.0.0.0/0 to the NAT gateway, and ::/0 to the egress-only gateway. Five packets: 10.20.33.15 stays local because /16 beats /0; 10.36.4.7 uses the peering; an S3 address uses the endpoint because its prefix is longer than /0; 198.51.100.20 matches only /0 and goes to NAT; 10.40.0.9, a range nobody routed, falls to /0 and never arrives.](route-table-longest-prefix.svg)

### Internet gateways, public IPs, and IPv6 egress

- **Public IPv4 addresses** are translated, not configured on the VM. On
  AWS an Elastic IP or auto-assigned public address maps one-to-one to a
  private address at the internet gateway; Azure public IP resources and
  Google external IPs work the same way. Every public IPv4 address is now
  a billed resource on AWS, which is one more reason to keep them on load
  balancers and NAT gateways only.
- **IPv6 addresses are global and not translated.** A VM in an IPv6
  subnet has an address that is reachable if the route table and
  firewall allow it. For "outbound only" IPv6, AWS has the
  **egress-only internet gateway**: it lets connections out and their
  replies back in, and blocks connections that start on the internet.
  Azure and Google Cloud express the same intent with firewall rules (and
  Google with internal, ULA-based IPv6 ranges that are not reachable from
  the internet at all).
- **IPv6-only subnets** exist on AWS and Google Cloud. They need a way to
  reach IPv4-only services: **DNS64** synthesizes IPv6 addresses for
  IPv4-only names, and **NAT64** on a NAT gateway translates the traffic
  (AWS NAT gateways and Azure NAT Gateway StandardV2 support NAT64 with
  the well-known prefix `64:ff9b::/96`).

### Planning address space for growth, peering, and Kubernetes

Treat the address plan as an organization-wide document, not a VPC
setting. A plan that survives years of growth:

1. **Reserve a supernet per purpose.** For example `10.16.0.0/12` for
   cloud production, `10.32.0.0/12` for non-production, `10.200.0.0/16`
   for offices, and `10.250.0.0/16` for VPN clients. Nothing outside the
   plan is ever used.
2. **Give each VPC a `/16` from its supernet** (or a `/18` or `/19` for
   small ones), unique across every cloud, region, account, and on-premises
   network, even ones that "will never be connected".
3. **Inside a VPC, give each zone the same-size block** (a `/18` each in
   a `/16`, leaving the fourth for a future zone) and the same layout of
   tiers inside it, so routes and firewall rules follow a pattern.
4. **Leave free space next to each tier** so a subnet can be replaced by
   a larger one, and keep a spare block for whatever comes next.
5. **Avoid ranges that collide with tools:** `172.17.0.0/16` is Docker's
   default bridge (AWS's own documentation warns that some AWS services
   use it), `192.168.0.0/16` is what home routers hand out to people on
   the VPN, and `10.0.0.0/16` is everyone's default.
6. **Record allocations in a tool, not a spreadsheet.** Amazon VPC IPAM
   and Azure Virtual Network Manager IPAM pools hand out non-overlapping
   blocks from pools and can enforce them with policy; Terraform's
   `cidrsubnet()` keeps the math in code.

Kubernetes changes the numbers, because pods may take network addresses:

| Platform networking | Where pod addresses come from | Planning rule |
|---|---|---|
| Amazon EKS with the VPC CNI | VPC subnets (each pod gets a VPC IPv4 address; nodes also keep warm spares) | Size pod subnets for nodes x max pods plus warm addresses, or use a secondary CIDR (often from `100.64.0.0/10`) with custom networking, or an IPv6 cluster |
| GKE (VPC-native) | A subnet **secondary range** for pods and one for services; on Standard clusters with the default 110 pods per node, each node gets a `/24` of the pod range | A `/14` pod range serves `2^(24-14) = 1,024` nodes; secondary ranges have no reserved addresses |
| AKS with Azure CNI Overlay | A private overlay CIDR that is not part of the VNet; nodes use VNet addresses | Only nodes consume VNet space; the overlay range must still not overlap anything the pods talk to |

Worked example: an EKS cluster with 30 nodes running up to 30 pods each
needs about 900 pod addresses plus warm spares per node, say 1,200. A
`/22` (1,019 usable) per zone is too small if one zone must take all
nodes during a zone failure; a `/20` per zone (4,091 usable) leaves room
for surges and growth. The same cluster on GKE Standard would need a pod
secondary range of `/19` or larger: 30 nodes x one `/24` each needs 30
`/24` blocks, a `/20` holds only 16, and a `/19` holds 32.

### Changing address space later

| Need | AWS | Azure | Google Cloud |
|---|---|---|---|
| More addresses in the network | Associate a secondary CIDR block (5 per VPC by default, up to 50), within the RFC 1918 mixing rules | Add an address prefix to the VNet (peered VNets then need their peering synced) | Add subnets or secondary ranges anywhere; the network has no single range |
| A bigger subnet | Create a new, larger subnet and move workloads | Change the prefix only while the subnet is empty | `gcloud compute networks subnets expand-ip-range` (expand only) |
| Fix an overlap with a partner | Renumber, or hide one side behind private NAT or PrivateLink | Renumber, or private endpoints | Renumber, or Private NAT and Private Service Connect |

AWS adds two restrictions to secondary blocks: a VPC created from
`10.0.0.0/8` cannot add blocks from `172.16.0.0/12` or `192.168.0.0/16`,
and nothing from `198.19.0.0/16`, while publicly routable ranges and
`100.64.0.0/10` are allowed. Plan secondary blocks with those rules in
mind.

## When to use and when not to use

| Situation | Choose | Avoid |
|---|---|---|
| Learning, a throwaway experiment | The AWS default VPC or Google's `default` network | Using them for anything that will be connected to other networks later |
| Any production environment | A custom VPC (Google: custom mode) with a planned, unique range | Auto mode, the default VPC, or `10.0.0.0/16` everywhere |
| Several environments or teams | One VPC per environment (or account) from a central plan, connected by a hub | One huge flat VPC shared by everything without segmentation |
| Many accounts or projects that need the same network | AWS VPC sharing (RAM) or Google Shared VPC | Dozens of peerings between identical VPCs |
| Kubernetes with large pod counts | Larger pod subnets, secondary ranges, or IPv6 | `/24` subnets shared by nodes and pods |
| Regions in more than one continent on Google Cloud | One global VPC with regional subnets | A VPC per region joined by VPN when no isolation is needed |
| IPv4 scarcity or public-IP cost | Dual stack now, IPv6-only subnets where software allows | Public IPv4 on every instance |

## Practical examples

### A CIDR calculator in JavaScript

The calculator below answers the questions you ask while planning: what
range does a block cover, how many usable addresses does each provider
give, does an address belong to it, do two blocks overlap, and where do
my subnets go. It uses plain numbers instead of 32-bit bitwise operators,
because JavaScript's `&` and `<<` work on signed 32-bit integers and turn
addresses above `128.0.0.0` negative.

```js
// cidr.mjs: IPv4 CIDR calculator and subnet planner (Node.js 22+, no dependencies)
import { pathToFileURL } from "node:url";

// Addresses each provider reserves in every subnet (AWS and Azure: 5, Google Cloud: 4)
export const RESERVED = { aws: 5, azure: 5, gcp: 4 };
// Smallest subnet each provider allows
export const MIN_PREFIX = { aws: 28, azure: 29, gcp: 29 };

export function ipToInt(ip) {
  const parts = ip.split(".");
  if (parts.length !== 4) throw new Error(`not an IPv4 address: ${ip}`);
  return parts.reduce((acc, part) => {
    if (!/^\d{1,3}$/.test(part) || Number(part) > 255) {
      throw new Error(`bad octet "${part}" in ${ip}`);
    }
    return acc * 256 + Number(part);
  }, 0);
}

export function intToIp(n) {
  return [24, 16, 8, 0].map((shift) => Math.floor(n / 2 ** shift) % 256).join(".");
}

export function parseCidr(cidr) {
  const [ip, len] = cidr.split("/");
  const prefix = Number(len);
  if (!Number.isInteger(prefix) || prefix < 0 || prefix > 32) {
    throw new Error(`bad prefix length in ${cidr}`);
  }
  const size = 2 ** (32 - prefix);
  const base = ipToInt(ip);
  const network = base - (base % size); // clear the host bits
  return {
    cidr: `${intToIp(network)}/${prefix}`,
    canonical: network === base, // false for input such as 10.20.5.0/16
    prefix,
    network,
    broadcast: network + size - 1,
    size,
  };
}

export function usable(cidr, provider) {
  return Math.max(0, parseCidr(cidr).size - RESERVED[provider]);
}

export function contains(cidr, ip) {
  const block = parseCidr(cidr);
  const n = ipToInt(ip);
  return n >= block.network && n <= block.broadcast;
}

export function overlaps(a, b) {
  const x = parseCidr(a);
  const y = parseCidr(b);
  return x.network <= y.broadcast && y.network <= x.broadcast;
}

export function split(cidr, newPrefix) {
  const block = parseCidr(cidr);
  if (newPrefix < block.prefix) throw new Error(`/${newPrefix} is larger than ${block.cidr}`);
  const step = 2 ** (32 - newPrefix);
  const out = [];
  for (let n = block.network; n <= block.broadcast; n += step) out.push(`${intToIp(n)}/${newPrefix}`);
  return out;
}

// Smallest prefix whose usable addresses (after the provider's reservations) cover `hosts`
export function prefixForHosts(hosts, provider) {
  for (let prefix = MIN_PREFIX[provider]; prefix >= 0; prefix--) {
    if (2 ** (32 - prefix) - RESERVED[provider] >= hosts) return prefix;
  }
  throw new Error(`${hosts} hosts do not fit in IPv4`);
}

// Place subnets inside a parent block, largest first, so every block stays aligned
export function plan(parentCidr, requests, provider = "aws") {
  const parent = parseCidr(parentCidr);
  const wanted = requests
    .map((r) => ({ ...r, prefix: r.prefix ?? prefixForHosts(r.hosts, provider) }))
    .sort((a, b) => a.prefix - b.prefix);
  let cursor = parent.network;
  const result = wanted.map((r) => {
    const size = 2 ** (32 - r.prefix);
    cursor = Math.ceil(cursor / size) * size; // align to the block size
    if (cursor + size - 1 > parent.broadcast) {
      throw new Error(`no room for ${r.name} (/${r.prefix}) in ${parent.cidr}`);
    }
    const cidr = `${intToIp(cursor)}/${r.prefix}`;
    cursor += size;
    return { name: r.name, cidr, usable: size - RESERVED[provider] };
  });
  const used = cursor - parent.network;
  return { subnets: result, free: parent.size - used, nextFree: intToIp(cursor) };
}

// Command line: node cidr.mjs info|contains|overlaps|split|plan ...
// (skipped when another module imports this file)
const runDirectly = process.argv[1] && import.meta.url === pathToFileURL(process.argv[1]).href;
if (runDirectly) {
  try {
    cli(process.argv.slice(2));
  } catch (err) {
    console.error(`error: ${err.message}`);
    process.exit(1);
  }
}

function cli([cmd, ...args]) {
  if (cmd === "info") {
    const b = parseCidr(args[0]);
    console.log({
      cidr: b.cidr,
      canonical: b.canonical,
      first: intToIp(b.network),
      last: intToIp(b.broadcast),
      total: b.size,
      usableAws: usable(b.cidr, "aws"),
      usableAzure: usable(b.cidr, "azure"),
      usableGcp: usable(b.cidr, "gcp"),
    });
  } else if (cmd === "contains") {
    console.log(contains(args[0], args[1]));
  } else if (cmd === "overlaps") {
    console.log(overlaps(args[0], args[1]));
  } else if (cmd === "split") {
    console.log(split(args[0], Number(args[1])).join("\n"));
  } else if (cmd === "plan") {
    // node cidr.mjs plan 10.20.0.0/18 public=250 app=3000 data=200
    const requests = args.slice(1).map((a) => {
      const [name, hosts] = a.split("=");
      return { name, hosts: Number(hosts) };
    });
    console.log(plan(args[0], requests, process.env.PROVIDER ?? "aws"));
  } else {
    console.error("usage: node cidr.mjs info|contains|overlaps|split|plan ...");
    process.exit(1);
  }
}
```

Running it (output from Node.js 22):

```bash
$ node cidr.mjs info 10.20.8.0/20      # a typo: not aligned to a /20 boundary
{
  cidr: '10.20.0.0/20',
  canonical: false,
  first: '10.20.0.0',
  last: '10.20.15.255',
  total: 4096,
  usableAws: 4091,
  usableAzure: 4091,
  usableGcp: 4092
}
$ node cidr.mjs contains 10.20.32.0/20 10.20.48.1
false
$ node cidr.mjs overlaps 10.20.0.0/16 10.20.128.0/17    # a "new" VPC inside an old one
true
$ node cidr.mjs plan 10.20.0.0/18 public=900 app=3000 data=500
{
  subnets: [
    { name: 'app', cidr: '10.20.0.0/20', usable: 4091 },
    { name: 'public', cidr: '10.20.16.0/22', usable: 1019 },
    { name: 'data', cidr: '10.20.20.0/23', usable: 507 }
  ],
  free: 10752,
  nextFree: '10.20.22.0'
}
$ node cidr.mjs plan 10.20.0.0/24 a=200 b=100
error: no room for b (/25) in 10.20.0.0/24
```

The planner allocates the largest blocks first: because every block size
is a power of two and each later block is no larger than the one before,
the cursor stays aligned and nothing is wasted between subnets. The
`plan` output for 3,000 app hosts is a `/20`, because a `/21` holds only
2,043 usable addresses on AWS.

### An AWS VPC with every route explicit (Terraform)

This version avoids the community module so that every piece is visible:
one `/18` per zone, three tiers per zone computed with `cidrsubnet()`,
dual-stack public and app subnets, an empty main route table, and an
explicit route table for every subnet.

```hcl
# network/vpc.tf: TaskFlow VPC, three tiers in three zones, dual-stack, every route explicit
terraform {
  required_version = ">= 1.11"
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

variable "vpc_cidr" {
  type    = string
  default = "10.20.0.0/16"
}

locals {
  azs = ["us-east-1a", "us-east-1b", "us-east-1c"]

  # One /18 per zone (indexes 0-2); index 3 (10.20.192.0/18) stays free for a fourth zone
  zone_blocks = [for i, az in local.azs : cidrsubnet(var.vpc_cidr, 2, i)]

  # Inside each /18: public = first /22, app = second /20, data = ninth /22
  public_cidrs = [for b in local.zone_blocks : cidrsubnet(b, 4, 0)] # 10.20.0.0/22, 10.20.64.0/22, ...
  app_cidrs    = [for b in local.zone_blocks : cidrsubnet(b, 2, 1)] # 10.20.16.0/20, 10.20.80.0/20, ...
  data_cidrs   = [for b in local.zone_blocks : cidrsubnet(b, 4, 8)] # 10.20.32.0/22, 10.20.96.0/22, ...
}

resource "aws_vpc" "main" {
  cidr_block                       = var.vpc_cidr
  assign_generated_ipv6_cidr_block = true # Amazon-provided /56
  enable_dns_support               = true
  enable_dns_hostnames             = true
  tags                             = { Name = "taskflow-prod" }
}

# Keep the main route table empty (local routes only): a subnet that is never
# associated with a table falls back to it and must not reach the internet by accident
resource "aws_default_route_table" "main" {
  default_route_table_id = aws_vpc.main.default_route_table_id
  tags                   = { Name = "taskflow-prod-main-unused" }
}

resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

resource "aws_egress_only_internet_gateway" "eigw" {
  vpc_id = aws_vpc.main.id # outbound-only IPv6, like NAT but without translation
}

resource "aws_subnet" "public" {
  count                   = length(local.azs)
  vpc_id                  = aws_vpc.main.id
  availability_zone       = local.azs[count.index]
  cidr_block              = local.public_cidrs[count.index]
  ipv6_cidr_block         = cidrsubnet(aws_vpc.main.ipv6_cidr_block, 8, count.index)
  map_public_ip_on_launch = false # load balancers and NAT gateways get their own addresses
  tags                    = { Name = "taskflow-public-${local.azs[count.index]}", tier = "public" }
}

resource "aws_subnet" "app" {
  count                           = length(local.azs)
  vpc_id                          = aws_vpc.main.id
  availability_zone               = local.azs[count.index]
  cidr_block                      = local.app_cidrs[count.index]
  ipv6_cidr_block                 = cidrsubnet(aws_vpc.main.ipv6_cidr_block, 8, 16 + count.index)
  assign_ipv6_address_on_creation = true
  tags                            = { Name = "taskflow-app-${local.azs[count.index]}", tier = "app" }
}

resource "aws_subnet" "data" {
  count             = length(local.azs)
  vpc_id            = aws_vpc.main.id
  availability_zone = local.azs[count.index]
  cidr_block        = local.data_cidrs[count.index]
  tags              = { Name = "taskflow-data-${local.azs[count.index]}", tier = "data" }
}

# Public tier: both default routes to the internet gateway
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
  route {
    ipv6_cidr_block = "::/0"
    gateway_id      = aws_internet_gateway.igw.id
  }
  tags = { Name = "taskflow-public" }
}

# App tier: IPv6 out through the egress-only gateway; the IPv4 default route to a
# NAT gateway is added in nat.tf (see the NAT page)
resource "aws_route_table" "app" {
  count  = length(local.azs)
  vpc_id = aws_vpc.main.id
  route {
    ipv6_cidr_block        = "::/0"
    egress_only_gateway_id = aws_egress_only_internet_gateway.eigw.id
  }
  tags = { Name = "taskflow-app-${local.azs[count.index]}" }
}

# Data tier: an explicit table with only the local routes
resource "aws_route_table" "data" {
  vpc_id = aws_vpc.main.id
  tags   = { Name = "taskflow-data" }
}

resource "aws_route_table_association" "public" {
  count          = length(local.azs)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "app" {
  count          = length(local.azs)
  subnet_id      = aws_subnet.app[count.index].id
  route_table_id = aws_route_table.app[count.index].id
}

resource "aws_route_table_association" "data" {
  count          = length(local.azs)
  subnet_id      = aws_subnet.data[count.index].id
  route_table_id = aws_route_table.data.id
}

output "subnets" {
  value = {
    public = local.public_cidrs
    app    = local.app_cidrs
    data   = local.data_cidrs
  }
}
```

- `cidrsubnet(prefix, newbits, netnum)` adds `newbits` to the prefix and
  picks block number `netnum`: `cidrsubnet("10.20.0.0/18", 2, 1)` is the
  second `/20`, `10.20.16.0/20`; `cidrsubnet("10.20.0.0/18", 4, 8)` is
  the ninth `/22`, `10.20.32.0/22`. `terraform console` evaluates them
  before you apply anything.
- The IPv6 subnets take `/64` blocks out of the VPC's `/56`
  (`cidrsubnet(ipv6_cidr_block, 8, n)`), numbered so that public subnets
  use 0 to 2 and app subnets 16 to 18.
- `aws_default_route_table` adopts the main route table and removes any
  routes it had, so a forgotten association can never inherit an internet
  route.
- The configuration validates with Terraform 1.17.2 and AWS provider
  6.74.0. The NAT gateway route for the app tier is in the
  [NAT page](nat-private-endpoints-and-peering.md#practical-examples).

### The Azure equivalent: a VNet with private subnets (Terraform)

```hcl
# network/vnet.tf: the Azure equivalent, one VNet whose subnets span every zone in the region
terraform {
  required_version = ">= 1.11"
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
  }
}

provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

variable "subscription_id" {
  type = string
}

resource "azurerm_resource_group" "net" {
  name     = "rg-taskflow-network"
  location = "eastus2"
}

resource "azurerm_virtual_network" "main" {
  name                = "vnet-taskflow-prod"
  location            = azurerm_resource_group.net.location
  resource_group_name = azurerm_resource_group.net.name
  address_space       = ["10.21.0.0/16"] # must not overlap the AWS VPC 10.20.0.0/16
}

# Azure requires these exact names for Bastion and VPN gateways
resource "azurerm_subnet" "bastion" {
  name                 = "AzureBastionSubnet"
  resource_group_name  = azurerm_resource_group.net.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.21.0.0/26"] # /26 is the minimum for Azure Bastion
}

resource "azurerm_subnet" "gateway" {
  name                 = "GatewaySubnet"
  resource_group_name  = azurerm_resource_group.net.name
  virtual_network_name = azurerm_virtual_network.main.name
  address_prefixes     = ["10.21.1.0/27"]
}

resource "azurerm_subnet" "app" {
  name                            = "snet-app"
  resource_group_name             = azurerm_resource_group.net.name
  virtual_network_name            = azurerm_virtual_network.main.name
  address_prefixes                = ["10.21.16.0/20"]
  default_outbound_access_enabled = false # private subnet: outbound needs a NAT gateway
}

resource "azurerm_subnet" "data" {
  name                              = "snet-data"
  resource_group_name               = azurerm_resource_group.net.name
  virtual_network_name              = azurerm_virtual_network.main.name
  address_prefixes                  = ["10.21.32.0/22"]
  default_outbound_access_enabled   = false
  private_endpoint_network_policies = "Enabled" # let NSGs and route tables apply to private endpoints
}
```

Set `default_outbound_access_enabled = false` explicitly even though new
API versions default to private subnets: tools that pin older API
versions (Terraform providers can) leave the property unset, which means
"allowed". Changing it later only affects a VM after it is stopped and
deallocated. Validated with AzureRM provider 4.81.0.

### A Google Cloud custom-mode VPC with secondary ranges (gcloud)

```bash
# gcp-network.sh: custom-mode VPC, a dual-stack subnet with GKE ranges, then grow it
gcloud compute networks create taskflow-vpc \
  --subnet-mode=custom \
  --bgp-routing-mode=regional \
  --enable-ula-internal-ipv6

# Primary range for nodes and VMs; secondary ranges for pods and services
# (100.64.0.0/10 addresses keep pod ranges out of the RFC 1918 plan)
gcloud compute networks subnets create app-us-central1 \
  --network=taskflow-vpc --region=us-central1 \
  --range=10.22.32.0/20 \
  --secondary-range=pods=100.64.0.0/14,services=100.68.0.0/20 \
  --stack-type=IPV4_IPV6 --ipv6-access-type=INTERNAL \
  --enable-private-ip-google-access

# Later: grow the primary range from /20 to /19 (10.22.32.0/19 must not overlap anything)
gcloud compute networks subnets expand-ip-range app-us-central1 \
  --region=us-central1 --prefix-length=19
```

`--enable-private-ip-google-access` lets VMs without external addresses
reach Google APIs. Expansion is one-way: a subnet can grow into free
space next to it, never shrink.

## Best practices

- Write the address plan first, organization-wide, with a supernet per
  purpose and a unique `/16` (or smaller) per VPC; never reuse a range,
  even between "unrelated" environments.
- Give every zone the same-size block and the same tier layout, and keep
  a spare block for another zone or tier.
- Size subnets for peak plus surge: rolling deploys, blue-green
  environments, and pods all take addresses temporarily.
- Keep only load balancers and NAT gateways in public subnets; give
  nothing else a public IPv4 address.
- Associate every subnet with an explicit route table and leave the
  main route table without an internet route.
- Use custom-mode networks; delete or ignore default networks in
  production accounts and projects (an organization policy can skip
  creating them).
- Add IPv6 now where your software supports it; it removes the address
  pressure that drives most renumbering.
- Keep VPCs, subnets, and routes in Terraform, and compute ranges with
  `cidrsubnet()` or an IPAM pool rather than typing them.

## In production

- **Deploys fail with "insufficient free addresses" in one zone.**
  *Detect:* ECS or EKS events about subnet capacity;
  `AvailableIpAddressCount` near zero for that subnet. *Cause:* subnets
  sized for steady state, not for rolling surges or pod density.
  *Fix:* add a larger subnet (or a secondary CIDR block) and move
  workloads; next time size for peak x 2.
- **A peering or VPN cannot be created, or routes are ignored.**
  *Detect:* the request fails with an overlap error, or the more specific
  local route wins. *Cause:* both networks use the same range (often the
  default `10.0.0.0/16` or `172.31.0.0/16`). *Fix:* renumber one side, or
  connect through PrivateLink, Private Service Connect, or private NAT;
  then adopt a central plan with an IPAM tool.
- **Containers on a VM cannot reach some private addresses.**
  *Detect:* timeouts only from inside Docker, only for `172.17.x.x`
  destinations. *Cause:* the VPC or a peered network uses
  `172.17.0.0/16`, which Docker's bridge also claims, so the host routes
  those packets to the bridge. *Fix:* move Docker's default address pool
  (`default-address-pools` in `daemon.json`) or stop using that range.
- **A "private" subnet reaches the internet directly.**
  *Detect:* flow logs show traffic from private addresses leaving
  through the internet gateway; instances got public IPs. *Cause:* the
  subnet was never associated with its route table and fell back to a
  main route table that had a `0.0.0.0/0` route to the IGW. *Fix:*
  explicit associations for every subnet, an empty main table, and
  `map_public_ip_on_launch = false`.
- **New Azure VMs cannot download packages after a template update.**
  *Detect:* timeouts to package mirrors and Windows activation failures
  in a newly created VNet only. *Cause:* the new API version made the
  subnets private (`defaultOutboundAccess = false`) and nothing provides
  outbound access. *Fix:* attach a NAT gateway (or a firewall route) to
  the subnet; do not rely on implicit outbound access.
- **GKE cannot add nodes although the subnet has free addresses.**
  *Detect:* node pool scale-up errors about IP space. *Cause:* the pod
  secondary range is exhausted (each node takes a `/24` by default).
  *Fix:* add an additional pod range to the cluster or lower the maximum
  pods per node; plan pod ranges from node counts.
- **Adding a secondary CIDR block is rejected.**
  *Detect:* an error that the block is restricted. *Cause:* RFC 1918
  mixing rules (a `10.0.0.0/8` VPC cannot add `192.168.0.0/16`) or a route
  table already has a route for that range. *Fix:* pick a block from the
  same RFC 1918 range, or from `100.64.0.0/10`.

## Important terminology

- **VPC / VNet:** a provider's isolated virtual network with
  customer-chosen address ranges.
- **CIDR block:** an address range written as a prefix and a length, such
  as `10.20.16.0/20`.
- **Prefix length / mask:** how many leading bits identify the network
  (`/20` = `255.255.240.0`).
- **Subnet:** a slice of the network's range; zonal on AWS, regional on
  Azure and Google Cloud.
- **Reserved addresses:** addresses the provider keeps in each subnet (5
  on AWS and Azure, 4 on Google Cloud).
- **Route table / route:** destination prefixes and next hops; the most
  specific match wins.
- **Main route table:** the AWS table used by any subnet without an
  explicit association.
- **Internet gateway:** the AWS VPC component that translates between
  private and public IPv4 addresses and routes to the internet.
- **Egress-only internet gateway:** outbound-only IPv6 access on AWS.
- **Secondary CIDR block / secondary range:** extra ranges added to a VPC
  (AWS) or a subnet (Google Cloud, for pods and services).
- **Default outbound access:** Azure's implicit internet access for VMs,
  disabled by default in new VNets' private subnets.
- **IPAM:** IP address management; pools that allocate non-overlapping
  blocks (Amazon VPC IPAM, Azure Virtual Network Manager IPAM).
- **Encapsulation / overlay:** wrapping virtual-network packets inside
  packets addressed to physical hosts.

## Common mistakes and misconceptions

- Using the default VPC or `10.0.0.0/16` for production and every
  environment.
- Counting 256 usable addresses in a `/24`, or forgetting that pods and
  rolling deploys take addresses.
- Typing a block that is not aligned (`10.20.8.0/20`) and getting a
  silently "corrected" range you did not plan.
- Thinking an AWS subnet can span zones, or that an Azure subnet is
  zonal.
- Believing a subnet is private because of its name, while its route
  table (or the main table) points to an internet gateway.
- Planning IPv4 only, then running out of private space in large
  container platforms.
- Assuming you can shrink or freely resize subnets later on every cloud.
- Forgetting VPN client pools and office ranges in the address plan.

## Revision questions

1. Compare the scope of a network and a subnet on AWS, Azure, and Google
   Cloud, and explain how that changes the way you spread a service
   across three zones.
2. List the five reserved addresses in an AWS `/24` and what each is for.
   How many usable addresses does a `/22` have on AWS and on Google Cloud?
   (1,019 and 1,020.)
3. Is `10.20.47.255` inside `10.20.32.0/20`? Is `10.20.48.0`? Show the
   AND with the mask.
4. A packet to `10.36.4.7` leaves a subnet whose route table has
   `10.20.0.0/16 local`, `10.36.0.0/16 pcx-...`, and `0.0.0.0/0 nat-...`.
   Which route is used and why?
5. Calculation: a team needs three zones, each with a public tier for 50
   addresses, an app tier for 2,500 tasks at peak, and a data tier for 300
   endpoints, on AWS. Which prefix does each tier need, and does it fit in
   a `/18` per zone? (Public `/26` (59 usable), app `/20` (`/21` gives only
   2,043), data `/23` (507); together 64 + 4,096 + 512 = 4,672 addresses,
   which fits easily in a `/18` of 16,384.)
6. Why does a GKE pod range of `/14` support about 1,024 nodes by
   default?
7. What happens to a new Azure VM in a VNet created with a 2026 API
   version if nobody attaches a NAT gateway, and why did Microsoft make
   that change?
8. Your VPC is `10.0.0.0/16` and a partner's is too. List three ways to
   connect specific services between them.

## Further learning

- [Amazon VPC: VPC CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html)
  and [subnet CIDR blocks](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)
- [Amazon VPC: How route priority works](https://docs.aws.amazon.com/vpc/latest/userguide/route-tables-priority.html)
- [Amazon VPC quotas](https://docs.aws.amazon.com/vpc/latest/userguide/amazon-vpc-limits.html)
- [Azure Virtual Network FAQ](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-faq)
  and [virtual network traffic routing](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-udr-overview)
- [Azure: Default outbound access](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)
- [Google Cloud: Subnets](https://docs.cloud.google.com/vpc/docs/subnets)
  and [routes](https://docs.cloud.google.com/vpc/docs/routes)
- [Google Cloud: VPC-native clusters and alias IP ranges](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/alias-ips)
- [Terraform: cidrsubnet function](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet)
- Next: [firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md). Back to the [cloud networking overview](../cloud-networking.md).
