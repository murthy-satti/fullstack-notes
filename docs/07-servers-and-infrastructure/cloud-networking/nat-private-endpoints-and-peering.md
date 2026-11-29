# NAT, Private Endpoints, and Peering

A private subnet is only useful if its workloads can still reach what they
need: package mirrors and third-party APIs on the internet, the cloud's
own services (object storage, secrets, container registries), databases in
other VPCs, and the office network. This lesson covers the four ways out
of a VPC: **NAT** for outbound-only internet access, **private
endpoints** for cloud and partner services without the internet,
**peering and transit hubs** for other networks in the cloud, and **VPN
and dedicated links** for networks outside it. Each section explains the
mechanism, the numbers that limit it, how AWS, Azure, and Google Cloud
differ, and what it costs relative to the alternatives, because NAT
processing and egress are among the largest network items on a cloud
bill.

The security view of the same pieces (egress filtering, data perimeters,
bucket policies that require an endpoint) is in
[network security in the cloud](../../08-devops-and-deployment/devsecops-and-cloud-security/network-security-in-the-cloud.md).

## Why it matters

Getting traffic out of a private subnet looks solved once a NAT gateway
exists, and then three things happen. The bill shows NAT data processing
larger than the compute it serves, because container image pulls, S3
uploads, and log shipping all go through NAT when an endpoint would have
been free or cheaper. A busy worker fleet starts failing connections to
one partner API because a NAT address ran out of source ports for that
destination. And the first peering request to a shared services VPC
fails, or works for one VPC and not the next, because peering is not
transitive and nobody planned routes on both sides.

Hybrid connectivity has its own traps: VPN tunnels have per-tunnel
bandwidth limits and a smaller MTU, dedicated links take weeks to order,
and a single tunnel or circuit has no availability guarantee at all.

## Real-world usage

- **AWS regional NAT gateways.** AWS's
  [announcement](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-nat-gateway-regional-availability)
  (November 2025) and the
  [regional NAT gateway guide](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)
  describe a NAT gateway that "automatically expands and contracts across
  all AZs based on your workload's presence", needs no public subnet, and
  supports up to 32 IP addresses per Availability Zone, replacing the
  pattern of one zonal NAT gateway and one route table per zone.
- **Azure ends implicit internet access.** Microsoft's
  [default outbound access](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)
  page states that for API versions released after March 31, 2026, new
  virtual networks use private subnets, and that VMs there "need an
  explicit outbound method", with Azure NAT Gateway the recommended one.
- **Google Cloud NAT has no gateway machines.** The
  [Cloud NAT overview](https://docs.cloud.google.com/nat/docs/overview)
  explains that Cloud NAT is a distributed, software-based service, not
  proxy VMs or appliances: Google's Andromeda network stack performs the
  translation on each host, configured through a Cloud Router, so there is
  no gateway to size or place per zone.
- **Slack's move to transit gateways.** In
  [Building the next evolution of cloud networks at Slack](https://slack.engineering/building-the-next-evolution-of-cloud-networks-at-slack/)
  (2020), Slack's engineers describe how "we created a Transit Gateway in
  each region and attached it to the region's local VPC", peering the
  transit gateways between regions instead of managing VPC-to-VPC
  peerings.

**Popular tools and providers:** AWS NAT gateways, VPC endpoints and
PrivateLink, VPC peering, Transit Gateway, Cloud WAN, VPC Lattice,
Site-to-Site VPN, and Direct Connect; Azure NAT Gateway, Private Link and
private endpoints, service endpoints, VNet peering, Virtual WAN, VPN
Gateway, and ExpressRoute; Google Cloud NAT, Private Google Access,
Private Service Connect, VPC Network Peering, Shared VPC, Network
Connectivity Center, HA VPN, and Cloud Interconnect; and, for small
setups, self-managed NAT instances and WireGuard or IPsec gateways.

## How it works

### NAT: many private sources behind one public address

A NAT gateway performs **source NAT**: it rewrites the private source
address and port of each outbound connection to one of its public
addresses and a free port, remembers the mapping, and rewrites the
replies back. A packet that arrives without a mapping is dropped, which is
why NAT allows no inbound connections, and also why it is not a firewall:
every outbound destination is allowed.

![Diagram: three private hosts, 10.20.16.11:40001, 10.20.16.12:40001, and 10.20.80.7:52000, connect to a payment API at 198.51.100.20:443 through a NAT gateway with public address 203.0.113.10. Its table maps them to 203.0.113.10:1024, :1025, and :1026, so the two hosts that used the same private port stay apart. The API sees three connections from 203.0.113.10; the reply to :1025 returns to 10.20.16.12:40001, while a scanner's packet to 203.0.113.10 matches no entry and is dropped. A box explains that the limit applies per unique destination (198.51.100.20, 443, TCP): about 55,000 simultaneous connections per public IP on AWS, 50,000 on Azure, and on Cloud NAT 64,512 ports per IP handed out per VM, 64 by default; add public IPs or reuse connections to raise the ceiling.](nat-port-translation.svg)

The key number is **ports per destination**. A public IP has about 64,000
usable source ports, and a mapping must be unique for each combination of
public IP, public port, destination IP, destination port, and protocol.
Connections to *different* destinations can reuse the same public port;
connections to the *same* destination cannot. Hence the limits:

| | AWS NAT gateway (zonal) | AWS NAT gateway (regional) | Azure NAT Gateway | Google Cloud NAT |
|---|---|---|---|---|
| Where it lives | A public subnet in one zone | The VPC; its own route table; no public subnet | Associated with subnets; Standard is zonal, StandardV2 zone-redundant | Configured on a Cloud Router per region; no appliance |
| How traffic reaches it | A `0.0.0.0/0` route to it, per zone | A `0.0.0.0/0` route to one NAT ID from every zone | Automatic for associated subnets (it takes precedence over other outbound methods, unless a user-defined route sends traffic elsewhere) | Automatic for VMs without an external IP |
| Public IPv4 addresses | Up to 8 (2 by default) | Up to 32 per zone | Up to 16 (StandardV2 adds 16 IPv6) | Manual or automatic, many per gateway |
| Concurrent connections to one destination | About 55,000 per IP | About 55,000 per IP | 50,000 per IP | Ports allocated per VM (64 by default; dynamic allocation can grow it) |
| Throughput | 5 Gbps, scaling to 100 Gbps | See the regional NAT guide | 50 Gbps (Standard), 100 Gbps (StandardV2) | No gateway appliance in the path |
| Idle timeout (TCP) | 350 seconds, then RST | Not documented separately | 4 minutes by default, up to 120 | Configurable per gateway |
| Private NAT (overlapping ranges) | Yes (`connectivity_type = "private"`) | No | No | Yes (Private NAT) |

Details that cause incidents:

- **Zone failure domains.** A zonal NAT gateway serves its zone; if all
  private subnets route through one gateway, losing that zone cuts
  internet access for the others. Run one per zone, or use the regional
  mode, which also takes up to an hour to expand into a newly used zone
  (traffic crosses zones until then).
- **Idle timeouts.** A database driver or an HTTP agent that keeps an idle
  connection longer than the NAT's timeout gets a reset on its next
  write. TCP keepalives below the timeout (under 350 seconds for AWS,
  under 4 minutes for Azure by default) prevent it.
- **What is not supported.** AWS NAT gateways do not pass IPsec (use NAT
  traversal) or IP fragments of TCP and ICMP. Traffic cannot enter a NAT
  gateway through a VPC peering connection or a virtual private gateway
  (it can through a transit gateway).
- **Self-managed NAT instances** (an EC2 instance or VM with IP
  forwarding, and on AWS the source/destination check disabled) cost less
  for small, steady traffic but put patching, scaling, and failover on
  you.

**IPv6 needs no NAT.** Addresses are global, so outbound-only access is a
firewall decision: AWS's **egress-only internet gateway** admits replies
and blocks new inbound connections. For IPv6-only workloads that must
reach IPv4-only services, **NAT64** with **DNS64** (AWS NAT gateways with
Route 53 VPC Resolver's DNS64; Azure NAT Gateway StandardV2 with your own
DNS64) translates them.

### Private endpoints: cloud services without the internet

Without an endpoint, a VM in a private subnet reaches `s3.amazonaws.com`
or `mystorage.blob.core.windows.net` through NAT, on public addresses.
Endpoints keep that traffic on the provider's network, away from NAT
charges, and let you lock services to your network.

**AWS** has several kinds of VPC endpoints:

- **Gateway endpoints** (S3 and DynamoDB only) add a route for the
  service's prefix list to chosen route tables. No hourly or per-GB
  charge. They work only from inside the VPC, not from peered networks or
  on-premises.
- **Interface endpoints** (AWS PrivateLink) place a network interface with
  a private IP in each chosen subnet, for most AWS services, for SaaS
  products, and for your own **endpoint services** published behind a
  Network Load Balancer. Billed per hour per zone and per GB. Reachable
  from peered VPCs, transit gateways, and on-premises.
- **Resource endpoints** reach a single shared resource (an IP address, a
  domain name, or an RDS database) in another VPC without a load balancer;
  **service-network endpoints** reach a VPC Lattice service network; and
  **Gateway Load Balancer endpoints** send traffic through inspection
  appliances.
- **Endpoint policies** (IAM resource policies on the endpoint) limit what
  can be done through it, for example only TaskFlow's buckets.

**Azure** offers two generations:

- **Private endpoints** (Azure Private Link): a network interface with a
  private IP from your subnet that maps to one resource, such as one
  storage account's `blob` service. The resource can then disable public
  network access entirely. **Private Link service** publishes your own
  service behind a Standard Load Balancer to other tenants.
- **Service endpoints**: an older, route-based feature with no extra
  charge. Traffic goes over Microsoft's backbone to the service's public
  endpoint, identified as coming from your subnet, so the resource's
  firewall can allow that subnet. Private endpoints are usually preferred
  for new designs because they give the resource a private address that
  works from peered networks and on-premises too.

**Google Cloud** has three:

- **Private Google Access**, a subnet setting that lets VMs without
  external addresses reach Google APIs.
- **Private Service Connect (PSC)**: **endpoints** (an internal IP mapped
  to Google APIs or to a published service), **backends** (for load
  balancers), and **interfaces** (for producers to reach consumers). PSC
  translates addresses, so consumer and producer ranges need no
  coordination.
- **Private services access**: the older, VPC-peering-based connection to
  Google-managed services such as Cloud SQL, which requires a reserved
  range that must not overlap yours.

Private DNS is half of every endpoint: the endpoint only receives traffic
if the service's normal hostname resolves to it.

![Diagram: with an interface endpoint and private DNS, the API task asks the VPC resolver for secretsmanager.us-east-1.amazonaws.com and gets 10.20.16.50 and 10.20.80.50, the endpoint's interfaces in two zones, then connects over HTTPS to the endpoint and reaches Secrets Manager over PrivateLink on the AWS network only. Without private DNS, the same name resolves to a public address, so traffic follows 0.0.0.0/0 to the NAT gateway, charged per GB, then the internet gateway to the public endpoint. On Azure, account.blob.core.windows.net is a CNAME to account.privatelink.blob.core.windows.net, which the private DNS zone linked to the VNet answers with 10.21.32.5.](private-endpoint-dns.svg)

On AWS, `private_dns_enabled = true` creates that private zone for you.
On Azure, you create a **private DNS zone** (`privatelink.blob.core.windows.net`
for blobs), link it to the VNets that need it, and attach a zone group to
the endpoint so its record is maintained. Networks on-premises need their
DNS servers to forward those zones into the cloud (Route 53 VPC Resolver
inbound endpoints, Azure DNS Private Resolver); see
[private DNS and split-horizon](../domains-and-dns-configuration/private-dns-and-split-horizon.md).

### Connecting VPCs: peering, shared VPCs, and hubs

**Peering** connects two networks directly over the provider's backbone,
as if their ranges were one routing domain. Its rules are the same on all
three clouds:

- **No overlapping ranges.** Peering is refused (or, on Google Cloud,
  subnet routes conflict) when any ranges overlap.
- **Not transitive.** If A peers with B and B with C, A cannot reach C
  through B, and on AWS a VPC cannot use its peer's internet gateway, NAT
  gateway, or VPN either.
- **Routes and rules on both sides.** AWS requires a route to the peer's
  range in each side's route tables; Azure adds them automatically;
  Google Cloud exchanges subnet routes automatically and custom routes
  only when both sides export and import them.

| | AWS VPC peering | Azure VNet peering | Google VPC Network Peering |
|---|---|---|---|
| Scope | Same or different Region and account | Same or different region (global peering), subscription, or tenant | Same or different project or organization (networks are global) |
| Limit per network | 50 active by default, up to 125 | 650 | Quota per network (raise on request) |
| Security group references across it | Same Region only | ASGs are local to a VNet | Not across peers |
| Notable options | Inter-Region peering | Gateway transit: one hub's VPN or ExpressRoute gateway serves its peers | Import and export of custom routes |

A full mesh of `n` VPCs needs `n x (n - 1) / 2` peerings: 10 for five
VPCs, 190 for twenty, each with its routes and rules. Two patterns avoid
the mesh:

- **Share one network.** AWS VPC sharing (through Resource Access Manager)
  and Google **Shared VPC** let many accounts or projects place resources
  in subnets of one centrally managed network, which was half of Slack's
  answer.
- **Use a hub.** An **AWS Transit Gateway** is a regional router that VPCs,
  VPNs, and Direct Connect attach to once (up to 5,000 attachments, up to
  100 Gbps per VPC attachment per zone), with route tables that define
  which attachments reach which; **Cloud WAN** extends the idea globally
  with policy. On Azure, a **hub-and-spoke** VNet with Azure Firewall and
  gateway transit, or a managed **Virtual WAN** hub, plays the role, and
  Azure Virtual Network Manager can create the peerings for you. On Google
  Cloud, **Network Connectivity Center** connects VPC spokes and hybrid
  spokes (VPN, Interconnect, router appliances) through one hub.

![Diagram: on the left, five VPCs (prod 10.20.0.0/16, staging 10.36.0.0/16, shared 10.10.0.0/16, dev 10.40.0.0/16, analytics 10.50.0.0/16) are connected by a full mesh of 10 peerings; twenty VPCs would need 190, each needs routes and rules on both sides, and dev cannot reach prod through shared because peering is not transitive. On the right, the same five VPCs and an office VPN at 10.200.0.0/16 attach to one transit hub with route tables per domain: six attachments, dev and prod kept apart by route tables, and the office reaches all VPCs.](peering-mesh-vs-hub.svg)

Hubs are transitive by design, which is their point and their risk: a
route table that associates every attachment with every other turns the
hub into a flat network. Keep separate route tables (production,
non-production, shared services, on-premises) and propagate only what
each needs. A stateful firewall in a hub VPC needs **appliance mode** on
its transit gateway attachment, so both directions of a flow use the same
zone and the firewall sees the whole connection.

When two networks overlap and cannot be renumbered, connect **services**
instead of networks: PrivateLink endpoint services, VPC Lattice, Azure
Private Link service, or Private Service Connect publish one service with
address translation in between.

### Hybrid connectivity: VPN and dedicated links

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Site-to-site VPN | Site-to-Site VPN: two IPsec tunnels per connection; up to 1.25 Gbps per standard tunnel, up to 5 Gbps per large-bandwidth tunnel; ECMP over several tunnels through a transit gateway; MTU 1446 | VPN Gateway, zone-redundant SKUs VpnGw1AZ to VpnGw5AZ (the non-AZ SKUs are being retired); active-active option | HA VPN: two interfaces, 99.99% SLA when both are used toward the peer; up to 250,000 packets per second per tunnel |
| Dedicated link | Direct Connect: dedicated ports of 1, 10, 100, or 400 Gbps, or hosted connections from 50 Mbps to 25 Gbps through partners; MACsec on supported dedicated ports | ExpressRoute: circuits from 50 Mbps to 10 Gbps through providers, or ExpressRoute Direct ports; Local, Standard, and Premium SKUs set the geographic reach | Cloud Interconnect: Dedicated (10, 100, or 400 Gbps circuits) or Partner (50 Mbps to 50 Gbps attachments); Cross-Cloud Interconnect to other clouds |
| Many VPCs at once | Transit Gateway or a Direct Connect gateway | Gateway transit in a hub or Virtual WAN | Network Connectivity Center or Cloud Router with Shared VPC |

- **VPN first, dedicated later.** A site-to-site VPN runs over the
  internet, can be set up in an hour, and is encrypted by IPsec. A
  dedicated link gives steady latency and higher bandwidth, and data
  leaving the cloud over it is billed at lower per-GB rates than internet
  egress, but it takes weeks to provision and is not encrypted by default
  (run IPsec over it, or MACsec where offered).
- **Redundancy is your design.** One tunnel, one circuit, or one location
  has no availability guarantee. Use two tunnels to two customer devices,
  and two circuits in two locations for anything critical.
- **BGP, not static routes,** lets the cloud and the office learn each
  other's prefixes and fail over automatically; summarize prefixes to
  stay under route limits (100 routes from a customer device on an AWS
  virtual private gateway, 1,000 on a transit gateway).

### Egress and NAT as cost drivers

Network charges follow a few rules everywhere, even though the numbers
differ by provider and region:

- **Inbound data from the internet is free; outbound to the internet is
  billed per GB,** with tiered discounts at volume.
- **NAT gateways bill per hour and per GB processed,** on top of any
  egress the same bytes incur afterwards.
- **Traffic between zones** is billed per GB on AWS (in each direction)
  and on Google Cloud; traffic within one zone on private addresses is
  generally free.
- **Endpoints** trade NAT processing for their own pricing: gateway
  endpoints are free, interface and private endpoints bill per hour and
  per GB, usually well below NAT processing.
- **Peering and hubs** bill data transfer (Azure charges peering traffic
  in both directions; a transit gateway bills per attachment hour and per
  GB processed).
- **Public IPv4 addresses** are billed per hour on AWS since 2024, idle or
  not.

Cheaper to more expensive, for the same gigabyte leaving a private
subnet:

1. Same zone, private address (application to database in one zone).
2. Gateway endpoint to S3 or DynamoDB (no charge for the endpoint).
3. Across zones in one region (a small per-GB charge, both directions on AWS).
4. Interface or private endpoint (hourly per zone plus a small per-GB fee).
5. Through a transit hub or peering across regions (per-GB transfer plus
   hub processing).
6. Through a NAT gateway to the internet (NAT processing plus internet
   egress), the usual largest line.

Moving container image pulls, S3 traffic, and log shipping onto endpoints
is typically the biggest single saving in a private-subnet design; the
[cost optimization lesson](../../08-devops-and-deployment/hosting-and-platforms/cost-optimization-and-cloud-bills.md)
covers reading the bill.

## When to use and when not to use

| Need | Use | Avoid |
|---|---|---|
| Outbound internet from private subnets | A NAT gateway per zone, or AWS regional mode; Azure NAT Gateway; Cloud NAT | Public IPs on app servers; one zonal NAT for all zones |
| Heavy traffic to S3 or DynamoDB | Gateway endpoints | Paying NAT processing for it |
| AWS service APIs, ECR, logs from private subnets | Interface endpoints with private DNS | Endpoints for services you barely call (each costs per hour per zone) |
| A PaaS resource that should never be public | Private endpoint plus disabling its public access | Service endpoints alone when on-premises needs access |
| Two or three VPCs | Peering | A hub you do not need yet |
| Many VPCs, VPNs, and accounts | Transit Gateway or Cloud WAN, Virtual WAN, NCC | A growing peering mesh |
| Overlapping ranges that must talk | PrivateLink, PSC, Private Link service, private NAT | Renumbering under pressure |
| An office or data center | Redundant site-to-site VPN with BGP; a dedicated link when bandwidth or latency demands | A single tunnel without monitoring |

## Practical examples

### A regional NAT gateway on AWS (Terraform)

These files extend the `vpc.tf` module from
[VPCs, subnets, and CIDR planning](vpcs-subnets-and-cidr-planning.md#practical-examples).

```hcl
# network/nat.tf: one regional NAT gateway that follows workloads into every zone
resource "aws_nat_gateway" "regional" {
  vpc_id            = aws_vpc.main.id
  availability_mode = "regional" # no public subnet needed; AWS adds zones and IPs (automatic mode)
  connectivity_type = "public"
  tags              = { Name = "taskflow-nat" }
  depends_on        = [aws_internet_gateway.igw]
}

# Every app route table sends IPv4 internet traffic to the same NAT gateway ID
resource "aws_route" "app_default_v4" {
  count                  = length(local.azs)
  route_table_id         = aws_route_table.app[count.index].id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.regional.id
}
```

The classic design, still needed for private NAT, is one zonal NAT
gateway per zone with zone-local routes:

```hcl
# network/nat-zonal.tf: the classic alternative, one zonal NAT gateway per zone (instead of nat.tf)
resource "aws_eip" "nat" {
  count  = length(local.azs)
  domain = "vpc"
  tags   = { Name = "taskflow-nat-${local.azs[count.index]}" }
}

resource "aws_nat_gateway" "zonal" {
  count         = length(local.azs)
  subnet_id     = aws_subnet.public[count.index].id # lives in a public subnet
  allocation_id = aws_eip.nat[count.index].id
  tags          = { Name = "taskflow-nat-${local.azs[count.index]}" }
  depends_on    = [aws_internet_gateway.igw]
}

# Zone affinity: each zone's app subnet uses the NAT gateway in the same zone
resource "aws_route" "app_default_v4" {
  count                  = length(local.azs)
  route_table_id         = aws_route_table.app[count.index].id
  destination_cidr_block = "0.0.0.0/0"
  nat_gateway_id         = aws_nat_gateway.zonal[count.index].id
}
```

### Endpoints that take traffic off NAT (Terraform)

```hcl
# network/endpoints.tf: AWS service traffic without NAT gateway processing or an internet path
data "aws_region" "current" {}

# S3 (and the image layers ECR stores in S3): a route, no hourly or per-GB endpoint charge
resource "aws_vpc_endpoint" "s3" {
  vpc_id            = aws_vpc.main.id
  service_name      = "com.amazonaws.${data.aws_region.current.region}.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = aws_route_table.app[*].id
}

resource "aws_security_group" "endpoints" {
  name        = "taskflow-endpoints"
  description = "Interface endpoints: HTTPS from inside the VPC"
  vpc_id      = aws_vpc.main.id
}

resource "aws_vpc_security_group_ingress_rule" "endpoints_https" {
  security_group_id = aws_security_group.endpoints.id
  cidr_ipv4         = aws_vpc.main.cidr_block
  ip_protocol       = "tcp"
  from_port         = 443
  to_port           = 443
}

# Interface endpoints (PrivateLink): one ENI per zone; private DNS makes the normal
# service hostnames resolve to them, so SDKs and the ECS agent need no changes
resource "aws_vpc_endpoint" "interface" {
  for_each            = toset(["ecr.api", "ecr.dkr", "logs", "secretsmanager", "sts", "ssm", "ssmmessages"])
  vpc_id              = aws_vpc.main.id
  service_name        = "com.amazonaws.${data.aws_region.current.region}.${each.key}"
  vpc_endpoint_type   = "Interface"
  subnet_ids          = aws_subnet.app[*].id
  security_group_ids  = [aws_security_group.endpoints.id]
  private_dns_enabled = true
}
```

ECR needs three endpoints to pull an image privately: `ecr.api` for the
registry API, `ecr.dkr` for the Docker protocol, and S3 for the layers.
`ssm` and `ssmmessages` let Session Manager work without NAT (see
[secure access to private servers](secure-access-to-private-servers.md)).
Seven interface endpoints in three zones are 21 billed endpoint-hours per
hour, so add them for services you call heavily or need privately, not
by default for every service.

### Peering, a transit gateway, and an office VPN (Terraform)

```hcl
# network/connect.tf: a peering to shared services, and a transit gateway hub with a VPN to the office
variable "shared_vpc_id" {
  type = string
}

variable "shared_vpc_cidr" {
  type    = string
  default = "10.10.0.0/16"
}

# Peering: two VPCs, non-transitive, routes needed on BOTH sides (the shared side is not shown)
resource "aws_vpc_peering_connection" "prod_shared" {
  vpc_id      = aws_vpc.main.id
  peer_vpc_id = var.shared_vpc_id
  auto_accept = true # only for the same account and Region
  tags        = { Name = "taskflow-prod-to-shared" }
}

resource "aws_route" "to_shared" {
  count                     = length(local.azs)
  route_table_id            = aws_route_table.app[count.index].id
  destination_cidr_block    = var.shared_vpc_cidr
  vpc_peering_connection_id = aws_vpc_peering_connection.prod_shared.id
}

# Hub: one transit gateway per Region; every VPC and VPN attaches once
resource "aws_ec2_transit_gateway" "hub" {
  description                        = "TaskFlow regional hub"
  amazon_side_asn                    = 64512
  security_group_referencing_support = "enable"
  tags                               = { Name = "taskflow-hub" }
}

resource "aws_ec2_transit_gateway_vpc_attachment" "prod" {
  transit_gateway_id                 = aws_ec2_transit_gateway.hub.id
  vpc_id                             = aws_vpc.main.id
  subnet_ids                         = aws_subnet.app[*].id # one attachment ENI per zone
  security_group_referencing_support = "enable"
  tags                               = { Name = "taskflow-prod" }
}

resource "aws_customer_gateway" "office" {
  bgp_asn    = 65010
  ip_address = "203.0.113.10" # the office router's public address
  type       = "ipsec.1"
  tags       = { Name = "office" }
}

# Two IPsec tunnels with BGP; the office learns 10.20.0.0/16 and advertises 10.200.0.0/16
resource "aws_vpn_connection" "office" {
  customer_gateway_id = aws_customer_gateway.office.id
  transit_gateway_id  = aws_ec2_transit_gateway.hub.id
  type                = "ipsec.1"
  static_routes_only  = false
  tags                = { Name = "office-vpn" }
}

resource "aws_route" "to_office" {
  count                  = length(local.azs)
  route_table_id         = aws_route_table.app[count.index].id
  destination_cidr_block = "10.200.0.0/16"
  transit_gateway_id     = aws_ec2_transit_gateway.hub.id
}
```

All three files validate together with `vpc.tf` (Terraform 1.17.2, AWS
provider 6.74.0). In production, give transit gateway attachments their
own small subnets (a `/28` per zone) so their route tables can differ from
the workloads'.

### Azure: a zone-redundant NAT gateway and a private endpoint (Terraform)

```hcl
# network/azure-egress.tf: a zone-redundant NAT gateway and a private endpoint with private DNS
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

locals {
  rg       = "rg-taskflow-network"
  location = "eastus2"
}

data "azurerm_virtual_network" "main" {
  name                = "vnet-taskflow-prod"
  resource_group_name = local.rg
}

data "azurerm_subnet" "app" {
  name                 = "snet-app"
  virtual_network_name = data.azurerm_virtual_network.main.name
  resource_group_name  = local.rg
}

data "azurerm_subnet" "data" {
  name                 = "snet-data"
  virtual_network_name = data.azurerm_virtual_network.main.name
  resource_group_name  = local.rg
}

# Outbound: StandardV2 is zone redundant and needs StandardV2 public IPs
resource "azurerm_public_ip" "nat" {
  name                = "pip-taskflow-nat"
  location            = local.location
  resource_group_name = local.rg
  allocation_method   = "Static"
  sku                 = "StandardV2"
}

resource "azurerm_nat_gateway" "main" {
  name                    = "ng-taskflow"
  location                = local.location
  resource_group_name     = local.rg
  sku_name                = "StandardV2"
  idle_timeout_in_minutes = 4 # the default; raise it, or use keepalives, for long idle flows
}

resource "azurerm_nat_gateway_public_ip_association" "main" {
  nat_gateway_id       = azurerm_nat_gateway.main.id
  public_ip_address_id = azurerm_public_ip.nat.id
}

resource "azurerm_subnet_nat_gateway_association" "app" {
  subnet_id      = data.azurerm_subnet.app.id
  nat_gateway_id = azurerm_nat_gateway.main.id
}

# Private endpoint: the uploads storage account gets a private IP in the data subnet
variable "storage_account_id" {
  type = string
}

resource "azurerm_private_dns_zone" "blob" {
  name                = "privatelink.blob.core.windows.net"
  resource_group_name = local.rg
}

resource "azurerm_private_dns_zone_virtual_network_link" "blob" {
  name                  = "blob-to-vnet-taskflow-prod"
  resource_group_name   = local.rg
  private_dns_zone_name = azurerm_private_dns_zone.blob.name
  virtual_network_id    = data.azurerm_virtual_network.main.id
}

resource "azurerm_private_endpoint" "uploads_blob" {
  name                = "pe-taskflow-uploads-blob"
  location            = local.location
  resource_group_name = local.rg
  subnet_id           = data.azurerm_subnet.data.id

  private_service_connection {
    name                           = "uploads-blob"
    private_connection_resource_id = var.storage_account_id
    subresource_names              = ["blob"]
    is_manual_connection           = false
  }

  # Writes the A record (account name -> private IP) into the private DNS zone
  private_dns_zone_group {
    name                 = "blob"
    private_dns_zone_ids = [azurerm_private_dns_zone.blob.id]
  }
}
```

No route is needed: associating the NAT gateway with `snet-app` replaces
that subnet's default internet path, and it takes precedence over public
IPs on VMs and load balancer outbound rules. Validated with AzureRM
4.81.0, which accepts `StandardV2` for both the NAT gateway and its public
IP.

### Google Cloud: Cloud NAT and a Private Service Connect endpoint (gcloud)

```bash
# gcp-egress.sh: Cloud NAT for VMs without external IPs, and a private endpoint for Google APIs
gcloud compute routers create taskflow-router \
  --network=taskflow-vpc --region=us-central1

gcloud compute routers nats create taskflow-nat \
  --router=taskflow-router --region=us-central1 \
  --nat-all-subnet-ip-ranges --auto-allocate-nat-external-ips \
  --enable-dynamic-port-allocation --no-enable-endpoint-independent-mapping \
  --min-ports-per-vm=64 --max-ports-per-vm=4096 \
  --enable-logging --log-filter=ERRORS_ONLY

# PSC endpoint for all Google APIs: an internal IP outside every subnet range
gcloud compute addresses create psc-googleapis \
  --global --purpose=PRIVATE_SERVICE_CONNECT \
  --addresses=10.255.255.254 --network=taskflow-vpc
gcloud compute forwarding-rules create pscgoogleapis \
  --global --network=taskflow-vpc \
  --address=psc-googleapis --target-google-apis-bundle=all-apis
```

Dynamic port allocation starts each VM at 64 ports and doubles its
allocation up to 4,096 when it needs more, so a busy VM does not exhaust
its ports while quiet VMs hold few. Logging only errors records
allocation failures, the signal that ports are short. The forwarding rule
name for a Google APIs endpoint must be short and alphanumeric, which is
why it has no hyphens.

### How many NAT addresses do you need?

```js
// nat-budget.mjs: how many NAT IP addresses does a workload need? (Node.js 22+, no dependencies)

// Concurrent connections each public IP supports to ONE destination (IP, port, protocol)
const PER_DESTINATION = {
  awsZonal: { perIp: 55_000, maxIps: 8 }, // per zonal NAT gateway
  awsRegional: { perIp: 55_000, maxIps: 32 }, // per zone of a regional NAT gateway
  azure: { perIp: 50_000, maxIps: 16 }, // per NAT gateway
};
// Cloud NAT hands each VM a block of source ports per NAT IP
const CLOUD_NAT_PORTS_PER_IP = 64_512;

// Little's law: connections open at once = new connections per second x seconds each stays open
export function concurrent(newPerSecond, secondsOpen) {
  return Math.ceil(newPerSecond * secondsOpen);
}

export function ipsForDestination(connections, provider) {
  const { perIp, maxIps } = PER_DESTINATION[provider];
  const ips = Math.max(1, Math.ceil(connections / perIp));
  return { provider, ips, fits: ips <= maxIps, headroom: ips * perIp - connections };
}

// Cloud NAT (static allocation): each VM gets portsPerVm ports per NAT IP,
// which caps that VM's concurrent connections to one destination
export function cloudNat(vms, portsPerVm) {
  const vmsPerIp = Math.floor(CLOUD_NAT_PORTS_PER_IP / portsPerVm);
  return { vmsPerIp, ips: Math.ceil(vms / vmsPerIp), perVmToOneDestination: portsPerVm };
}

// Scenario: workers call one payment API endpoint (198.51.100.20:443, TCP)
const noReuse = concurrent(900, 70); // a new connection per request, each holding a port ~70 s
const pooled = 200; // a keep-alive pool of 200 connections shared by all workers

for (const [label, conns] of [["no connection reuse", noReuse], ["keep-alive pool", pooled]]) {
  console.log(`${label}: ${conns} concurrent connections to one destination`);
  for (const provider of Object.keys(PER_DESTINATION)) {
    console.log("  ", ipsForDestination(conns, provider));
  }
}
console.log("Cloud NAT, 40 VMs at the default 64 ports:", cloudNat(40, 64));
console.log("Cloud NAT, 40 VMs at 2048 ports each:", cloudNat(40, 2048));
```

Output from Node.js 22:

```text
no connection reuse: 63000 concurrent connections to one destination
   { provider: 'awsZonal', ips: 2, fits: true, headroom: 47000 }
   { provider: 'awsRegional', ips: 2, fits: true, headroom: 47000 }
   { provider: 'azure', ips: 2, fits: true, headroom: 37000 }
keep-alive pool: 200 concurrent connections to one destination
   { provider: 'awsZonal', ips: 1, fits: true, headroom: 54800 }
   { provider: 'awsRegional', ips: 1, fits: true, headroom: 54800 }
   { provider: 'azure', ips: 1, fits: true, headroom: 49800 }
Cloud NAT, 40 VMs at the default 64 ports: { vmsPerIp: 1008, ips: 1, perVmToOneDestination: 64 }
Cloud NAT, 40 VMs at 2048 ports each: { vmsPerIp: 31, ips: 2, perVmToOneDestination: 2048 }
```

The lesson is in the second block: reusing connections cuts the need from
63,000 ports to 200, which matters more than adding addresses. On Cloud
NAT, the default 64 ports per VM fit 1,008 VMs on one address but limit
each VM to 64 simultaneous connections to the same destination; a busy
worker needs dynamic allocation or a higher minimum.

## Best practices

- Give every zone its own NAT path (zonal gateways per zone, or AWS
  regional mode, Azure StandardV2, Cloud NAT), and alarm on port
  allocation errors and dropped packets.
- Reuse outbound connections (HTTP keep-alive agents, database pools) and
  send keepalives shorter than the NAT idle timeout.
- Put S3 and DynamoDB behind gateway endpoints on day one; add interface
  endpoints for the services that carry real traffic (ECR, logs, secrets,
  Session Manager).
- Always pair a private endpoint with private DNS, and disable public
  access on resources that only private clients use.
- Use peering for a handful of VPCs, and a hub (Transit Gateway, Virtual
  WAN, NCC) with separate route tables beyond that.
- Connect overlapping networks at the service level (PrivateLink, PSC,
  Private Link service) instead of renumbering under pressure.
- Run VPNs as two tunnels with BGP, monitor tunnel state, and plan a
  dedicated link with redundant circuits for steady heavy traffic.
- Tag and review NAT, endpoint, and transfer charges monthly; they hide
  in "EC2-Other" or "Bandwidth".

## In production

- **Outbound calls to one partner start failing under load.**
  *Detect:* AWS `ErrorPortAllocation` above zero, Azure SNAT connection
  failures, or Cloud NAT allocation errors in its logs; clients see
  connect timeouts to one destination only. *Cause:* too many concurrent
  connections to the same destination IP, port, and protocol for the NAT
  addresses. *Fix:* reuse connections, add NAT IPs (or raise Cloud NAT
  ports per VM), and spread traffic over destinations where the partner
  allows.
- **Idle connections die with "connection reset by peer".**
  *Detect:* `IdleTimeoutCount` rising on the AWS NAT gateway; resets on
  the first write after a quiet period. *Cause:* the connection sat idle
  longer than the NAT idle timeout. *Fix:* TCP keepalives or pool idle
  timeouts below 350 seconds (AWS) or 4 minutes (Azure default).
- **The NAT gateway costs more than the servers behind it.**
  *Detect:* NAT `BytesOutToDestination` and processed-bytes charges, with
  flow logs showing S3, ECR, and log endpoints as top destinations.
  *Cause:* AWS service traffic going through NAT. *Fix:* gateway endpoint
  for S3, interface endpoints for ECR and logs; check again a month later.
- **Instances in one zone lose internet access during a zone event.**
  *Detect:* only subnets routed through the failed zone's NAT are
  affected. *Cause:* one zonal NAT gateway for all zones. *Fix:* a NAT
  gateway per zone with zone-local routes, or regional mode.
- **A private endpoint exists but traffic still goes through NAT.**
  *Detect:* `nslookup` of the service name returns a public address from
  inside the VPC. *Cause:* private DNS not enabled (AWS), or the
  `privatelink` zone not linked to this VNet (Azure). *Fix:* enable
  private DNS or link the zone; for on-premises clients, forward the zone
  to a resolver inbound endpoint.
- **VPC A reaches B and B reaches C, but A cannot reach C.**
  *Detect:* a route to C's range is missing in A, or points at B.
  *Cause:* peering is not transitive. *Fix:* peer A and C directly, or
  move to a hub with route tables that allow it.
- **Large transfers over the VPN stall while small requests work.**
  *Detect:* hangs on big responses; packets larger than the tunnel MTU are
  dropped. *Cause:* MTU (1446 on AWS VPN) without MSS clamping on the
  customer device. *Fix:* clamp TCP MSS to 1406 or less on the customer
  gateway.

## Important terminology

- **Source NAT (SNAT):** rewriting the source address and port of
  outbound connections to a shared public address.
- **Port exhaustion:** no free source port left for a destination on any
  NAT address.
- **Zonal and regional NAT gateway:** AWS NAT gateways bound to one zone,
  or one gateway that follows workloads across zones.
- **Egress-only internet gateway:** outbound-only IPv6 access on AWS.
- **NAT64 / DNS64:** translation that lets IPv6-only clients reach IPv4
  services.
- **Gateway endpoint / interface endpoint:** AWS route-based endpoints
  for S3 and DynamoDB, and PrivateLink network interfaces for most
  services.
- **Private endpoint / service endpoint:** Azure's private IP for one
  resource, and its older route-based backbone access.
- **Private Service Connect:** Google Cloud's private endpoints with
  address translation.
- **Peering:** a direct, non-transitive link between two networks.
- **Transit gateway / hub:** a router that many networks attach to once.
- **Site-to-site VPN / dedicated link:** IPsec tunnels over the internet,
  and private circuits (Direct Connect, ExpressRoute, Interconnect).
- **BGP:** the routing protocol that exchanges prefixes over VPNs and
  dedicated links.

## Common mistakes and misconceptions

- Treating NAT as a firewall: it allows every outbound destination.
- One NAT gateway for three zones, then a zone outage takes all egress.
- Sending S3, ECR, and logs through NAT for years.
- Creating an interface endpoint but leaving private DNS off.
- Expecting peering to be transitive or to share a peer's NAT or VPN.
- Overlapping ranges that make peering impossible later.
- A single VPN tunnel or circuit treated as highly available.
- Opening a new connection for every outbound request.

## Revision questions

1. Explain how a NAT gateway maps two private hosts that both use source
   port 40001 to the same destination, and why an unsolicited inbound
   packet is dropped.
2. Calculation: workers open 1,200 new connections per second to one API
   endpoint, and each holds a NAT port for 60 seconds. How many
   concurrent connections is that, and how many public IPs does an AWS NAT
   gateway need? (72,000; two IPs, since one supports about 55,000.)
3. What changes when you replace three zonal NAT gateways with one
   regional NAT gateway, and what does the regional mode not support?
4. Why does S3 traffic through a gateway endpoint cost less than through
   NAT, and why can't an office network use that gateway endpoint?
5. A private endpoint exists for a storage account, but VMs still reach
   it on a public address. What is missing?
6. Five VPCs must all reach shared services and each other, and an office
   must reach all of them. Compare a peering mesh with a transit gateway
   in number of connections and in routing control.
7. Compare site-to-site VPN and a dedicated link on setup time,
   bandwidth, encryption, and egress pricing.
8. Rank these paths for one gigabyte, cheapest first: same-zone private,
   NAT to the internet, gateway endpoint, cross-zone, interface endpoint.

## Further learning

- [Amazon VPC: NAT gateway basics](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-basics.html)
  and [regional NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html)
- [AWS PrivateLink concepts](https://docs.aws.amazon.com/vpc/latest/privatelink/concepts.html)
- [AWS Transit Gateway](https://docs.aws.amazon.com/vpc/latest/tgw/what-is-transit-gateway.html)
  and [Site-to-Site VPN quotas](https://docs.aws.amazon.com/vpn/latest/s2svpn/vpn-limits.html)
- [Azure NAT Gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview),
  [private endpoints](https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview),
  and [VNet peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [Azure VPN Gateway SKUs](https://learn.microsoft.com/en-us/azure/vpn-gateway/about-gateway-skus)
- [Google Cloud NAT](https://docs.cloud.google.com/nat/docs/overview)
  and [ports and addresses](https://docs.cloud.google.com/nat/docs/ports-and-addresses)
- [Google Cloud: Private Service Connect](https://docs.cloud.google.com/vpc/docs/private-service-connect)
  and [Network Connectivity Center](https://docs.cloud.google.com/network-connectivity/docs/network-connectivity-center/concepts/overview)
- [Google Cloud Interconnect overview](https://docs.cloud.google.com/network-connectivity/docs/interconnect/concepts/overview)
- Next: [secure access to private servers](secure-access-to-private-servers.md). Back to the [cloud networking overview](../cloud-networking.md).
