# Firewalls, Security Groups, and Network ACLs

Every cloud gives you at least two firewalls before a packet reaches your
code: one in the virtual network and one on the host. AWS has stateful
security groups on network interfaces and stateless network ACLs on
subnets; Azure has network security groups (NSGs) with application
security groups as named roles; Google Cloud has VPC firewall rules and
layered firewall policies that target VMs by service account or tag. This
lesson explains how each evaluates a packet, what "stateful" really means
(connection tracking, its timeouts and limits), where defaults allow more
than you think, how host firewalls fit underneath, and the TaskFlow rule
set in Terraform for all three providers.

The security reasoning (zones, egress control, endpoints, zero trust) is
in [network security in the cloud](../../08-devops-and-deployment/devsecops-and-cloud-security/network-security-in-the-cloud.md),
and hands-on `ufw` setup on a single server is in
[setting up a production server](../../08-devops-and-deployment/linux-server-operations/setting-up-a-production-server.md).
This page is about the mechanics.

## Why it matters

Most network-related cloud breaches start with one rule: a database
port, SSH, or an admin panel open to `0.0.0.0/0`, which scanners find
within hours. The operational failures are just as common: a stateless
rule that forgets return traffic, a deny-all that blocks health probes,
or a full connection-tracking table that silently drops packets. Both
come from not knowing how a firewall evaluates traffic, in which order,
and with which defaults. And rules are the cheapest least-privilege
control there is: "the API accepts 3000 only from the load balancer's
group" costs nothing and survives every application bug.

## Real-world usage

- **AWS Security Hub CSPM controls.** The
  [EC2 controls](https://docs.aws.amazon.com/securityhub/latest/userguide/ec2-controls.html)
  that posture tools check first are about security groups: "[EC2.13]
  Security groups should not allow ingress from 0.0.0.0/0 or ::/0 to port
  22", the same for port 3389 ([EC2.14]), "[EC2.19] Security groups should
  not allow unrestricted access to ports with high risk", and "[EC2.2] VPC
  default security groups should not allow inbound or outbound traffic".
- **AWS connection tracking.** The
  [security group connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html)
  page documents a 350-second idle timeout for tracked TCP connections
  on Nitro v6 instance types (5 days on others) and tells applications
  with "database connection pools" and other long-lived connections to
  send keepalives more often than every 5 minutes.
- **Docker and host firewalls.** Docker's
  [packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
  page warns that for a published container port "traffic to and from that
  container gets diverted before it goes through the ufw firewall
  settings", which is why the cloud firewall, not `ufw`, must be the
  control for container hosts.

**Popular tools and providers:** AWS security groups, network ACLs, AWS
Network Firewall, and Route 53 Resolver DNS Firewall; Azure network
security groups, application security groups, Azure Virtual Network
Manager security admin rules, and Azure Firewall; Google Cloud VPC
firewall rules, hierarchical and network firewall policies, and Cloud
NGFW; DigitalOcean Cloud Firewalls, Hetzner Cloud Firewalls, Akamai Cloud
Firewalls, and Oracle Cloud security lists and network security groups;
host firewalls `nftables`, `ufw`, `firewalld`, and Windows Defender
Firewall.

## How it works

### Stateful and stateless filtering

A **stateless** filter judges every packet on its own: source,
destination, protocol, and ports against an ordered list. A **stateful**
filter keeps a **connection-tracking table**. When a packet that starts
a connection is allowed (a TCP SYN, the first UDP datagram of a flow), the
filter records its 5-tuple; every later packet of that flow, in either
direction, matches the entry and is allowed without consulting the rules
again.

Worked example: a client at `198.51.100.7` opens a connection from its
ephemeral port 51514 to `10.20.0.25:443`. The reply travels from port 443
to port 51514. A stateful rule "allow tcp 443 inbound" admits both
directions. A stateless filter needs a second rule for the reply, and it
cannot know which client port will be used: Linux clients pick from
32768 to 60999 by default (`net.ipv4.ip_local_port_range`), Windows from
49152 to 65535, and AWS's NAT gateways, load balancers, and Lambda from
1024 to 65535. AWS's own guidance is therefore to allow 1024 to 65535 for
return traffic in network ACLs.

![Diagram: a client at 198.51.100.7:51514 connects to a server at 10.20.0.25:443. Through a stateful security group, the request creates a connection-tracking entry and the reply to port 51514 matches it, so no outbound rule is needed. Through a stateless network ACL that allows TCP 443 inbound but has no outbound rule for 1024 to 65535, the reply is judged alone and dropped; the fix is an outbound rule for the clients' ephemeral ports.](stateful-vs-stateless-filtering.svg)

Statefulness has a price: the tracking table lives on the host and has a
size limit per instance, and idle entries expire. Those two facts cause
the strangest production failures in this subject.

### AWS security groups in depth

A security group is attached to an **elastic network interface (ENI)**:
EC2 instances, ECS tasks in `awsvpc` mode, Lambda functions in a VPC, RDS
databases, load balancers, and interface endpoints all have ENIs.

- **Allow rules only.** There is no deny. All rules of all groups on an
  ENI (5 groups by default, up to 16) are combined into one allow list;
  order does not matter.
- **Sources and destinations** are CIDR blocks, **managed prefix lists**
  (for example AWS's list of S3 addresses in a Region), or **other
  security groups**, meaning "any interface that carries that group".
  References work in the same VPC, across same-Region peering, and across
  a same-Region transit gateway (inbound only, once enabled on it).
- **Defaults.** The VPC's **default security group** allows all traffic
  between its members and all outbound traffic. A new group has no
  inbound rules and an allow-all outbound rule, which Terraform's
  `aws_security_group` deletes, so egress must be declared.
- **Quotas.** 60 inbound and 60 outbound rules per group by default,
  counted separately for IPv4 and IPv6, and rules per group x groups per
  interface may not exceed 1,000. A prefix list counts as its **maximum**
  number of entries: a list sized for 20 entries uses 20 rules.
- **What it never filters.** DNS queries to the Route 53 VPC Resolver (the
  VPC's `.2` address) bypass security groups; filter DNS with Route 53
  Resolver DNS Firewall instead.

**Connection tracking, precisely.** Not every flow is tracked. If a rule
allows TCP or UDP from `0.0.0.0/0` (or `::/0`) and the opposite direction
also allows everything on all ports, the flow is **untracked**: replies
are allowed by the rules themselves. Flows through NAT gateways, Network
Load Balancers, interface endpoints, egress-only internet gateways, and a
few other services are always tracked. The difference matters when you
change a rule:

| Situation | Effect of removing the rule that allowed it |
|---|---|
| Tracked connection (for example SSH allowed from `203.0.113.4/32`) | The existing session continues until it closes or times out |
| Untracked connection (open in both directions to `0.0.0.0/0`) | Dropped immediately |
| Any connection through a network ACL deny | Dropped immediately (NACLs are stateless) |

Idle tracked connections expire: TCP established after 432,000 seconds by
default (350 seconds on Nitro v6 instance types), UDP after 30 seconds,
and UDP "streams" after 180 seconds; all three are configurable per
interface (TCP from 60 to 432,000 seconds). Each instance type can track
a limited number of connections; when the table is full, new packets are
dropped, and the ENA driver metric `conntrack_allowance_exceeded` counts
them (`conntrack_allowance_available` shows the headroom).

### AWS network ACLs

A network ACL is attached to subnets (each subnet has exactly one) and is
evaluated when traffic **enters or leaves the subnet**, never between two
interfaces in the same subnet.

- **Numbered rules, first match wins.** Rules are numbered 1 to 32766 and
  evaluated from the lowest; the first match allows or denies, and the
  `*` rule at the end denies everything else. Number in steps of 10 or
  100 so you can insert rules later.
- **Defaults.** The VPC's default ACL allows all traffic in and out. A
  **custom** ACL starts by denying everything until you add rules.
- **Quotas.** 20 inbound and 20 outbound rules per ACL by default, up to
  40 each; AWS notes that larger ACLs can affect network performance.
- **Not filtered:** Amazon DNS, DHCP, instance metadata, ECS task
  metadata, Windows license activation, Amazon Time Sync, and the VPC
  router's reserved addresses.
- **What they are good for:** explicit denies, which security groups
  cannot express (block an attacker's range during an incident, refuse
  every packet from the public subnets into the data subnets), and an
  extra layer that a single mistaken security group rule cannot open.

### Azure network security groups and application security groups

An NSG is a list of rules associated with a subnet, a network interface,
or both.

- **Priority 100 to 4096**, lower first, first match wins; two rules in
  the same direction cannot share a priority. Rules are stateful (Azure
  keeps a flow record), and like AWS's tracked flows, removing a rule
  does not cut existing connections.
- **Default rules** (priorities 65000 to 65500, cannot be deleted, only
  overridden): inbound `AllowVNetInBound` (65000), which uses the
  `VirtualNetwork` service tag and therefore includes the whole VNet,
  peered VNets, and on-premises ranges behind a gateway;
  `AllowAzureLoadBalancerInBound` (65001); `DenyAllInbound` (65500).
  Outbound: `AllowVnetOutBound` (65000), `AllowInternetOutBound` (65001),
  `DenyAllOutBound` (65500). The surprise is `AllowVNetInBound`: without
  a deny of your own, every VM in a large hub-and-spoke network can reach
  every port of yours.
- **Service tags** (`Internet`, `VirtualNetwork`, `AzureLoadBalancer`,
  `Storage.EastUS2`, ...) name Microsoft-maintained address sets, and
  **application security groups (ASGs)** are named roles that network
  interfaces join, giving Azure the "by reference" style of AWS security
  groups (up to 20 ASGs per IP configuration, 10 per rule).
- **Subnet and NIC NSGs are both evaluated.** Inbound: the subnet's NSG,
  then the NIC's; outbound: the NIC's, then the subnet's. Traffic must be
  allowed by both.
- **Platform traffic** to `168.63.129.16` and `169.254.169.254` (DHCP,
  DNS, probes, metadata) is not subject to NSGs unless targeted with the
  `AzurePlatformDNS`, `AzurePlatformIMDS`, or `AzurePlatformLKM` tags.
- **Above NSGs**, Azure Virtual Network Manager **security admin rules**
  are evaluated first across many VNets: `Allow` continues to the NSGs,
  while `Always allow` and `Deny` end evaluation. Central teams use them
  for guardrails that application teams cannot override.
- **Limits:** 5,000 NSGs per subscription and region, 2,000 rules per
  NSG.

**Azure Firewall** (Basic, Standard, Premium) is a different product: a
managed, stateful network firewall placed in a hub VNet, usually as the
next hop of a `0.0.0.0/0` user-defined route, with FQDN filtering,
threat intelligence, and (Premium) TLS inspection and IDPS.

### Google Cloud firewall rules and policies

- **VPC firewall rules** belong to a VPC network (global) and apply to
  instances in it. Each rule has a direction, a priority from 0 to 65535
  (default 1000, lower wins), an action, and **targets**: all instances,
  instances with a **network tag**, or instances running as a **service
  account** (not tags and service accounts in the same rule). Sources for
  ingress can be ranges, tags, or service accounts.
- **Implied rules** at the lowest priority deny all ingress and allow all
  egress. Rules are stateful; a tracked connection stays active as long
  as at least one packet passes every 10 minutes.
- **The `default` network** adds `default-allow-internal` (from
  `10.128.0.0/9`) and `default-allow-ssh`, `-rdp`, and `-icmp` (from
  `0.0.0.0/0`) at priority 65534. Traffic to the metadata server
  (`169.254.169.254`: DHCP, DNS, NTP) is always allowed; outbound TCP 25
  to external addresses is always blocked.
- **Firewall policies** add layers: **hierarchical policies** on the
  organization and folders (evaluated first, top-down, with a `goto_next`
  action to pass evaluation down), and **global** and **regional network
  firewall policies** attached to VPC networks. Policies can target VMs
  by **secure tags**, IAM-governed tags that a VM owner cannot simply add
  to their own VM, unlike network tags.
- **Cloud NGFW tiers:** Essentials (the rules and policies above, no
  extra cost), Standard (adds FQDN objects and threat intelligence), and
  Enterprise (adds Layer 7 inspection: intrusion prevention, URL
  filtering, and malware sandboxing).

![Diagram: inbound evaluation order per cloud. AWS: subnet network ACL (numbered, first match, stateless), then the interface's security groups (combined allow rules, stateful), then the host firewall. Azure: Virtual Network Manager security admin rules, then the subnet NSG, then the NIC NSG (both must allow; outbound reversed), then the host firewall. Google Cloud: hierarchical policies, VPC firewall rules, the global and then regional network firewall policy, then the implied rules, in the default AFTER_CLASSIC_FIREWALL order.](firewall-evaluation-order.svg)

The order matters in practice. With Google's default order, a VPC rule
that allows SSH from `0.0.0.0/0` (such as `default-allow-ssh`) matches
before a network firewall policy's deny is even consulted. Enforce
organization-wide denies in a hierarchical policy, or switch the network
to `BEFORE_CLASSIC_FIREWALL`.

### Firewalls on other clouds

| Provider | Network firewall | Attached to | Model |
|---|---|---|---|
| DigitalOcean | Cloud Firewalls | Droplets, by name or tag | Stateful allow lists; anything not allowed is dropped |
| Hetzner Cloud | Firewalls | Servers, directly or by label | Stateful allow lists, inbound and outbound |
| Akamai Cloud (Linode) | Cloud Firewalls | Compute instances (Linodes) | Rules with a default inbound and outbound policy |
| Oracle Cloud | Security lists and network security groups | Subnets (lists) and VNICs (groups) | Each rule can be stateful or stateless |

### Host firewalls underneath

The network firewall stops packets before they reach the VM; a host
firewall is the last layer and the only one that sees traffic between
containers and processes on the same machine.

- **nftables** is the Linux kernel's packet filter framework and the
  successor of iptables; `nft` configures it directly.
- **ufw** (Ubuntu) and **firewalld** (Red Hat family, with zones) are
  front ends that write nftables or iptables rules for you.
- **Windows Defender Firewall** has Domain, Private, and Public profiles,
  managed with `New-NetFirewallRule` or Group Policy.
- **Containers bypass the host's front end:** ports Docker publishes are
  handled by its own NAT rules before `ufw` sees them, so publish on
  `127.0.0.1` or rely on the cloud firewall.

### Layers, and which one does what

Each layer has one job: the edge (WAF and DDoS protection, see
[edge protection](../../08-devops-and-deployment/devsecops-and-cloud-security/edge-protection-waf-ddos-and-bots.md))
stops application attacks and floods; subnet rules (NACLs, subnet NSGs,
hierarchical policies) hold coarse denies and guardrails; workload rules
(security groups, ASGs, service-account rules) are the precise allow
lists; egress filters (AWS Network Firewall, Azure Firewall, Cloud NGFW,
DNS firewalls) allow outbound traffic by domain; host firewalls guard
local services; and the application binds to `127.0.0.1`, authenticates,
and uses TLS, which no network rule can replace.

![Diagram: TaskFlow's rules across the internet, public, app, and data subnets. taskflow-alb allows 443 from all and sends 3000 to the API; taskflow-api allows 3000 only from the load balancer's group and sends 27017 to the database and 443 out through the NAT gateway to a payment API; taskflow-worker allows nothing inbound; taskflow-db allows 27017 from the api, worker, and db groups. A scanner cannot reach the app subnets, which have no public IPs. The data-subnet NACL denies the public subnets, allows 27017 and ports 1024 to 65535 from the VPC, and denies everything else.](taskflow-firewall-rule-set.svg)

## When to use and when not to use

| Need | Use | Avoid |
|---|---|---|
| Allow one tier to reach another | Security group or ASG or service-account references | IP addresses of instances that come and go |
| Block a specific range now (incident) | NACL deny, NSG deny, hierarchical policy deny | Waiting for security group changes to drop tracked sessions |
| Org-wide rules teams cannot override | AVNM security admin rules, hierarchical firewall policies, AWS Firewall Manager | Trusting every team's rules |
| Filter outbound by domain name | AWS Network Firewall, Azure Firewall, Cloud NGFW Standard, DNS firewalls | Security groups (they only know addresses) |

## Practical examples

### The TaskFlow rule set on AWS (Terraform)

```hcl
# network/firewall.tf: TaskFlow security groups (precise, by reference) and a data-tier NACL (coarse)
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

data "aws_vpc" "main" {
  tags = { Name = "taskflow-prod" }
}

data "aws_subnets" "data" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.main.id]
  }
  tags = { tier = "data" }
}

locals {
  public_subnets = ["10.20.0.0/22", "10.20.64.0/22", "10.20.128.0/22"]
}

# One group per role; Terraform creates them without AWS's default allow-all egress rule
resource "aws_security_group" "alb" {
  name        = "taskflow-alb"
  description = "Public load balancer"
  vpc_id      = data.aws_vpc.main.id
}

resource "aws_security_group" "api" {
  name        = "taskflow-api"
  description = "API tasks"
  vpc_id      = data.aws_vpc.main.id
}

resource "aws_security_group" "worker" {
  name        = "taskflow-worker"
  description = "Queue workers: no inbound at all"
  vpc_id      = data.aws_vpc.main.id
}

resource "aws_security_group" "db" {
  name        = "taskflow-db"
  description = "MongoDB replica set members"
  vpc_id      = data.aws_vpc.main.id
}

# Load balancer: HTTPS from the world (add a cidr_ipv6 = "::/0" twin for IPv6), forwards only to the API
resource "aws_vpc_security_group_ingress_rule" "alb_https_v4" {
  security_group_id = aws_security_group.alb.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 443
  to_port           = 443
  description       = "HTTPS from anywhere"
}

resource "aws_vpc_security_group_egress_rule" "alb_to_api" {
  security_group_id            = aws_security_group.alb.id
  referenced_security_group_id = aws_security_group.api.id
  ip_protocol                  = "tcp"
  from_port                    = 3000
  to_port                      = 3000
  description                  = "Forward to API tasks (also used for health checks)"
}

# API: port 3000 only from the load balancer's group
resource "aws_vpc_security_group_ingress_rule" "api_from_alb" {
  security_group_id            = aws_security_group.api.id
  referenced_security_group_id = aws_security_group.alb.id
  ip_protocol                  = "tcp"
  from_port                    = 3000
  to_port                      = 3000
  description                  = "App port from the load balancer only"
}

# API and worker egress: the database, plus HTTPS (AWS APIs and the payment provider via NAT)
resource "aws_vpc_security_group_egress_rule" "app_to_db" {
  for_each                     = { api = aws_security_group.api.id, worker = aws_security_group.worker.id }
  security_group_id            = each.value
  referenced_security_group_id = aws_security_group.db.id
  ip_protocol                  = "tcp"
  from_port                    = 27017
  to_port                      = 27017
  description                  = "MongoDB"
}

resource "aws_vpc_security_group_egress_rule" "app_https_out" {
  for_each          = { api = aws_security_group.api.id, worker = aws_security_group.worker.id }
  security_group_id = each.value
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 443
  to_port           = 443
  description       = "HTTPS out; narrow with VPC endpoints and an egress filter"
}

# Database: 27017 from the API, the workers, and the other replica set members
resource "aws_vpc_security_group_ingress_rule" "db_from_app" {
  for_each = {
    api    = aws_security_group.api.id
    worker = aws_security_group.worker.id
    peers  = aws_security_group.db.id
  }
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = each.value
  ip_protocol                  = "tcp"
  from_port                    = 27017
  to_port                      = 27017
  description                  = "MongoDB from ${each.key}"
}

resource "aws_vpc_security_group_egress_rule" "db_to_peers" {
  security_group_id            = aws_security_group.db.id
  referenced_security_group_id = aws_security_group.db.id
  ip_protocol                  = "tcp"
  from_port                    = 27017
  to_port                      = 27017
  description                  = "Replication between members"
}

# Data subnets: a stateless guard rail that refuses the public tier outright
resource "aws_network_acl" "data" {
  vpc_id     = data.aws_vpc.main.id
  subnet_ids = data.aws_subnets.data.ids

  # Deny rules come first: the lowest number that matches wins
  dynamic "ingress" {
    for_each = local.public_subnets
    content {
      rule_no    = 100 + ingress.key
      action     = "deny"
      protocol   = "-1"
      cidr_block = ingress.value
      from_port  = 0
      to_port    = 0
    }
  }

  ingress {
    rule_no    = 200
    action     = "allow"
    protocol   = "tcp"
    cidr_block = data.aws_vpc.main.cidr_block
    from_port  = 27017
    to_port    = 27017
  }

  # Return traffic for connections the members open to each other
  ingress {
    rule_no    = 210
    action     = "allow"
    protocol   = "tcp"
    cidr_block = data.aws_vpc.main.cidr_block
    from_port  = 1024
    to_port    = 65535
  }

  # Responses to clients (their ephemeral ports) and replication to peers
  egress {
    rule_no    = 100
    action     = "allow"
    protocol   = "tcp"
    cidr_block = data.aws_vpc.main.cidr_block
    from_port  = 1024
    to_port    = 65535
  }

  tags = { Name = "taskflow-data" }
}
```

- Nothing in the security groups mentions an address except the public
  listener and the outbound HTTPS rule; the database accepts its port
  only from three roles.
- The NACL's denies for the public `/22` blocks come before rule 200
  (lower numbers first), so even a mistaken security group rule that
  admitted the load balancer's group could not open the database to the
  public tier.
- The outbound rule 100 (1024 to 65535) carries both replies to clients
  and replication to peers on 27017. Without it every query would time
  out: the NACL would admit the request and drop the reply.
- The DNS lookups the API makes need no rule: Route 53 VPC Resolver traffic
  bypasses security groups and NACLs.

### The app subnet's NSG on Azure (Terraform)

```hcl
# network/nsg.tf: TaskFlow on Azure, the app subnet's NSG with roles as application security groups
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
  appgw    = "10.21.2.0/24" # Application Gateway subnet
}

data "azurerm_subnet" "app" {
  name                 = "snet-app"
  virtual_network_name = "vnet-taskflow-prod"
  resource_group_name  = local.rg
}

# Roles, not addresses: NICs join these groups (azurerm_network_interface_application_security_group_association)
resource "azurerm_application_security_group" "api" {
  name                = "asg-taskflow-api"
  location            = local.location
  resource_group_name = local.rg
}

resource "azurerm_application_security_group" "db" {
  name                = "asg-taskflow-db"
  location            = local.location
  resource_group_name = local.rg
}

resource "azurerm_network_security_group" "app" {
  name                = "nsg-taskflow-app"
  location            = local.location
  resource_group_name = local.rg

  security_rule {
    name                                       = "allow-appgw-to-api"
    priority                                   = 100
    direction                                  = "Inbound"
    access                                     = "Allow"
    protocol                                   = "Tcp"
    source_address_prefix                      = local.appgw
    source_port_range                          = "*"
    destination_application_security_group_ids = [azurerm_application_security_group.api.id]
    destination_port_range                     = "3000"
  }

  # A custom deny at 4096 also hides the default AllowAzureLoadBalancerInBound (65001),
  # so health probes from an Azure Load Balancer need their own allow
  security_rule {
    name                       = "allow-azure-lb-probes"
    priority                   = 4000
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_address_prefix      = "AzureLoadBalancer"
    source_port_range          = "*"
    destination_address_prefix = "*"
    destination_port_range     = "3000"
  }

  # The default AllowVNetInBound (65000) would admit the whole VNet, peered VNets,
  # and on-premises ranges; this rule closes it
  security_rule {
    name                       = "deny-other-inbound"
    priority                   = 4096
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_address_prefix      = "*"
    source_port_range          = "*"
    destination_address_prefix = "*"
    destination_port_range     = "*"
  }

  security_rule {
    name                                       = "allow-api-to-db"
    priority                                   = 100
    direction                                  = "Outbound"
    access                                     = "Allow"
    protocol                                   = "Tcp"
    source_application_security_group_ids      = [azurerm_application_security_group.api.id]
    source_port_range                          = "*"
    destination_application_security_group_ids = [azurerm_application_security_group.db.id]
    destination_port_range                     = "27017"
  }

  security_rule {
    name                       = "allow-https-to-azure-and-internet"
    priority                   = 110
    direction                  = "Outbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_address_prefix      = "*"
    source_port_range          = "*"
    destination_address_prefix = "Internet" # service tag: public address space, including Azure's public endpoints
    destination_port_range     = "443"
  }

  security_rule {
    name                       = "deny-other-outbound"
    priority                   = 4096
    direction                  = "Outbound"
    access                     = "Deny"
    protocol                   = "*"
    source_address_prefix      = "*"
    source_port_range          = "*"
    destination_address_prefix = "*"
    destination_port_range     = "*"
  }
}

resource "azurerm_subnet_network_security_group_association" "app" {
  subnet_id                 = data.azurerm_subnet.app.id
  network_security_group_id = azurerm_network_security_group.app.id
}
```

The data subnet's NSG follows the same style (27017 from the `api` and
`db` ASGs, then a deny). Azure DNS keeps working despite
`deny-other-outbound`: platform traffic is not subject to NSGs.

### Google Cloud rules by service account, plus a baseline policy (Terraform)

```hcl
# network/gcp-firewall.tf: VPC firewall rules by service account, plus a baseline network firewall policy
terraform {
  required_version = ">= 1.11"
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 7.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = "us-central1"
}

variable "project_id" {
  type = string
}

data "google_compute_network" "vpc" {
  name = "taskflow-vpc"
}

# Identities the rules target: a VM runs as one of these service accounts
resource "google_service_account" "api" {
  account_id   = "taskflow-api"
  display_name = "TaskFlow API VMs"
}

resource "google_service_account" "db" {
  account_id   = "taskflow-db"
  display_name = "TaskFlow MongoDB VMs"
}

# Google's load balancer proxies and health checkers reach backends from these ranges
resource "google_compute_firewall" "lb_to_api" {
  name                    = "allow-lb-to-api"
  network                 = data.google_compute_network.vpc.id
  direction               = "INGRESS"
  priority                = 1000
  source_ranges           = ["35.191.0.0/16", "130.211.0.0/22"]
  target_service_accounts = [google_service_account.api.email]
  allow {
    protocol = "tcp"
    ports    = ["3000"]
  }
}

resource "google_compute_firewall" "api_to_db" {
  name                    = "allow-api-to-db"
  network                 = data.google_compute_network.vpc.id
  direction               = "INGRESS"
  priority                = 1000
  source_service_accounts = [google_service_account.api.email, google_service_account.db.email]
  target_service_accounts = [google_service_account.db.email]
  allow {
    protocol = "tcp"
    ports    = ["27017"]
  }
  log_config {
    metadata = "INCLUDE_ALL_METADATA"
  }
}

# Baseline for every VPC in the project: admin ports only from IAP's TCP forwarding range
resource "google_compute_network_firewall_policy" "baseline" {
  name        = "taskflow-baseline"
  description = "Admin access only through IAP"
}

resource "google_compute_network_firewall_policy_rule" "admin_from_iap" {
  firewall_policy = google_compute_network_firewall_policy.baseline.name
  rule_name       = "allow-admin-from-iap"
  priority        = 100
  direction       = "INGRESS"
  action          = "allow"
  match {
    src_ip_ranges = ["35.235.240.0/20"]
    layer4_configs {
      ip_protocol = "tcp"
      ports       = ["22", "3389"]
    }
  }
}

resource "google_compute_network_firewall_policy_rule" "deny_admin_elsewhere" {
  firewall_policy = google_compute_network_firewall_policy.baseline.name
  rule_name       = "deny-admin-from-anywhere-else"
  priority        = 200
  direction       = "INGRESS"
  action          = "deny"
  enable_logging  = true
  match {
    src_ip_ranges = ["0.0.0.0/0"]
    layer4_configs {
      ip_protocol = "tcp"
      ports       = ["22", "3389"]
    }
  }
}

resource "google_compute_network_firewall_policy_association" "vpc" {
  name              = "taskflow-vpc"
  firewall_policy   = google_compute_network_firewall_policy.baseline.name
  attachment_target = data.google_compute_network.vpc.id
}
```

Because the default order evaluates VPC firewall rules first, the
baseline only holds if no VPC rule allows SSH more widely; delete
`default-allow-ssh` and `default-allow-rdp`, or run
`gcloud compute networks update taskflow-vpc --network-firewall-policy-enforcement-order=BEFORE_CLASSIC_FIREWALL`.
All three configurations validate with Terraform 1.17.2 and the AWS
6.74.0, AzureRM 4.81.0, and Google 7.46.2 providers.

### Host firewalls for an API VM

```bash
# ufw (Ubuntu): default deny inbound, the app port only from inside the VPC
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 10.20.0.0/16 to any port 3000 proto tcp
sudo ufw enable
sudo ufw status numbered

```

```text
#!/usr/sbin/nft -f
# /etc/nftables.conf: the same policy written directly in nftables
flush ruleset

table inet filter {
  chain input {
    type filter hook input priority filter; policy drop;
    ct state established,related accept
    ct state invalid drop
    iif "lo" accept
    meta l4proto { icmp, ipv6-icmp } accept   # IPv6 needs ICMPv6 for neighbor discovery
    ip saddr 10.20.0.0/16 tcp dport 3000 accept
  }
  chain forward {
    type filter hook forward priority filter; policy drop;
  }
  chain output {
    type filter hook output priority filter; policy accept;
  }
}
```


`ct state established,related accept` is the connection tracking that
makes the host firewall stateful, and `sudo nft -c -f /etc/nftables.conf`
checks the file before `systemctl restart nftables` loads it. With
firewalld, add the VPC range as a source of the `internal` zone and open
`3000/tcp` there. On Windows
Server the same rule is `New-NetFirewallRule -Direction Inbound -Protocol
TCP -LocalPort 3000 -RemoteAddress 10.20.0.0/16 -Action Allow`.

### Finding the rule that blocks a flow

Each provider can analyze reachability from configuration, without
sending a packet:

```bash
# AWS: Reachability Analyzer from an API task's interface to the database on 27017
aws ec2 create-network-insights-path --source eni-0aaa1111bbbb2222c \
  --destination eni-0ddd3333eeee4444f --protocol tcp --destination-port 27017
aws ec2 start-network-insights-analysis --network-insights-path-id nip-0123456789abcdef0
aws ec2 describe-network-insights-analyses --network-insights-analysis-ids nia-0123456789abcdef0 \
  --query 'NetworkInsightsAnalyses[0].[NetworkPathFound,Explanations[0].ExplanationCode]'

# Azure: IP flow verify names the NSG rule that allows or denies a 5-tuple
az network watcher test-ip-flow --resource-group rg-taskflow --vm taskflow-api-1 \
  --direction Inbound --protocol TCP --local 10.21.16.4:3000 --remote 10.21.2.10:60000

```

When the configuration says "allowed" and traffic still fails, read the
flow logs. This script summarizes rejected flows from VPC Flow Logs in the
default format and flags rejected **replies**, the signature of a NACL
without its ephemeral-port rule:

```js
// flowlog-rejects.mjs: summarize REJECTed flows in VPC Flow Logs (default version 2 format)
// usage: node flowlog-rejects.mjs flows.log [top]
import { createReadStream } from "node:fs";
import { createInterface } from "node:readline";

const FIELDS = [
  "version", "account-id", "interface-id", "srcaddr", "dstaddr", "srcport", "dstport",
  "protocol", "packets", "bytes", "start", "end", "action", "log-status",
];
const PROTO = { 1: "icmp", 6: "tcp", 17: "udp", 58: "icmpv6" };

const [file, top = "10"] = process.argv.slice(2);
if (!file) {
  console.error("usage: node flowlog-rejects.mjs <file> [top]");
  process.exit(1);
}

const counts = new Map();
let total = 0;
let rejected = 0;
const lines = createInterface({ input: createReadStream(file), crlfDelay: Infinity });

for await (const line of lines) {
  const values = line.trim().split(/\s+/);
  if (values.length !== FIELDS.length || values[0] === "version") continue; // header or another format
  const r = Object.fromEntries(FIELDS.map((f, i) => [f, values[i]]));
  if (r["log-status"] !== "OK") continue; // NODATA and SKIPDATA records carry no flow
  total++;
  if (r.action !== "REJECT") continue;
  rejected++;
  // Heuristic: a low (server) port sending to a higher ephemeral port is a reply.
  // Rejected replies usually mean a stateless NACL lacks its ephemeral-port rule
  const reply = Number(r.srcport) < Number(r.dstport) && Number(r.dstport) >= 1024;
  const proto = PROTO[r.protocol] ?? r.protocol;
  const target = reply ? `${r.dstaddr}:ephemeral (reply)` : `${r.dstaddr}:${r.dstport} (request)`;
  const key = `${r["interface-id"]} ${proto} ${r.srcaddr} -> ${target}`;
  counts.set(key, (counts.get(key) ?? 0) + Number(r.packets));
}

console.log(`${rejected} of ${total} flow records rejected`);
const sorted = [...counts].sort((a, b) => b[1] - a[1]).slice(0, Number(top));
for (const [key, packets] of sorted) {
  console.log(`${String(packets).padStart(8)} packets  ${key}`);
}
```

Run against a sample file with a header line, two accepted requests, two
rejected scans, rejected replies from the database, and a `NODATA`
record (output from Node.js 22):

```text
4 of 6 flow records rejected
      43 packets  eni-0db0c0ffee0123456 tcp 10.20.33.15 -> 10.20.16.11:ephemeral (reply)
       3 packets  eni-0a1b2c3d4e5f60789 tcp 203.0.113.50 -> 10.20.0.25:22 (request)
       2 packets  eni-0a1b2c3d4e5f60789 tcp 203.0.113.51 -> 10.20.0.25:3389 (request)
```

The first line shows the database answering while something drops its
replies: the data subnet's NACL lacks outbound rule 100. The scans on 22
and 3389 are noise the security groups already refuse.

## Best practices

- Write rules by role (security group references, ASGs, service accounts,
  secure tags), not by instance address.
- Declare egress explicitly; remove the provider's allow-all outbound
  default where the tool does not already do it.
- Keep administrative ports closed to the internet everywhere; use the
  access paths in [secure access to private servers](secure-access-to-private-servers.md).
- Put organization-wide rules where teams cannot override them: AVNM
  security admin rules, hierarchical firewall policies, and AWS Firewall
  Manager security group policies.
- Keep NACLs coarse and pair every stateless allow with its return rule;
  end every Azure NSG with your own deny (re-allowing probes); delete
  Google's `default-allow-*` rules.
- Keep every rule in Terraform, review it in pull requests, and let an
  IaC scanner reject `0.0.0.0/0` on administrative and database ports.
- Turn on flow logs, and alarm on `conntrack_allowance_exceeded` on busy
  hosts.

## In production

- **Database connections die after a few idle minutes on new instances.**
  *Detect:* errors such as "connection reset" on the first query after a
  quiet period, only on Nitro v6 instance types. *Cause:* the 350-second
  default idle timeout for tracked TCP connections. *Fix:* TCP keepalives
  below 5 minutes in the driver or pool, or a longer
  `TcpEstablishedTimeout` on the interface.
- **Random packet loss on a busy proxy or NAT instance.**
  *Detect:* `conntrack_allowance_exceeded` rising in the ENA metrics while
  CPU is fine. *Cause:* the connection-tracking table is full.
  *Fix:* make the high-volume flows untracked (allow all in both
  directions for that interface and filter with NACLs), shorten idle
  timeouts, or use a larger instance.
- **Queries to the database time out, but its logs show the requests.**
  *Detect:* flow logs show `REJECT` from port 27017 to high ports.
  *Cause:* a NACL allows the requests in and has no outbound rule for the
  replies. *Fix:* add outbound (and, for connections the subnet opens,
  inbound) rules for 1024 to 65535.
- **Removing an SSH rule did not end an attacker's session.**
  *Detect:* the session is still visible after the change. *Cause:*
  tracked connections survive rule removal. *Fix:* add a NACL deny for the
  source (which drops it immediately), then remove the rule and rotate
  the credentials.
- **All VMs in a spoke VNet can reach the database port.**
  *Detect:* a review of effective security rules or IP flow verify shows
  `AllowVNetInBound` matching. *Cause:* no custom deny, so the default
  allows the whole VNet and its peers. *Fix:* allow by ASG and add a deny
  at 4096; enforce with security admin rules.
- **Load balancer health checks fail right after a deny-all was added.**
  *Detect:* targets marked unhealthy at the moment of the change.
  *Cause:* the deny at 4096 also overrides `AllowAzureLoadBalancerInBound`
  (or, on Google Cloud, the health-check ranges are not allowed).
  *Fix:* allow `AzureLoadBalancer`, or `35.191.0.0/16` and
  `130.211.0.0/22`, explicitly.

## Important terminology

- **Stateful / stateless filtering:** with or without a table of
  established connections that admits return traffic automatically.
- **Ephemeral port:** the client's temporary source port (1024 to 65535
  depending on the system).
- **Security group:** AWS's stateful allow list on network interfaces.
- **Network ACL:** AWS's stateless, numbered allow and deny list on
  subnets.
- **NSG / ASG:** Azure's network security group and application security
  group (a named role for interfaces).
- **VPC firewall rule / firewall policy:** Google Cloud's per-network
  rules and its hierarchical, global, and regional policies.
- **Secure tag:** an IAM-governed tag that Google firewall policies can
  target.
- **Untracked flow:** an AWS flow allowed in both directions by
  `0.0.0.0/0` rules, which is not kept in the tracking table.

## Common mistakes and misconceptions

- Writing a NACL allow without the matching return rule.
- Believing removing a rule ends existing sessions.
- Forgetting that Azure's `AllowVNetInBound` covers peered and on-premises
  networks.
- Expecting a network firewall policy on Google Cloud to override a VPC
  rule that matched first.
- Assuming a security group can deny one bad address (it cannot; use a
  NACL or a firewall).

## Revision questions

1. Explain how a stateful filter admits the reply to an allowed request,
   and why a stateless filter needs a rule for ports 1024 to 65535.
2. In which order does AWS evaluate a network ACL and a security group
   for a packet arriving from another subnet, and what changes for a
   packet from the same subnet?
3. An SSH session from `203.0.113.4` stays open after you delete the rule
   that allowed it. Why, and how do you cut it immediately?
4. Scenario: an Azure NSG has only `allow-appgw-to-api` (priority 100).
   Which other sources can reach port 3000, and which two rules would you
   add?
5. Calculation: an ENI carries 5 security groups at the default quota of
   60 rules each, and one rule references a prefix list with a maximum of
   50 entries. How many rules does that rule count as, and what is the
   highest per-group rule quota you could request with 5 groups per
   interface? (50 rules; 1,000 / 5 = 200 rules per group.)
6. Why does a Google network firewall policy deny for port 22 not stop
   SSH in a project that still has `default-allow-ssh`?
7. A database pool on a Nitro v6 instance loses connections after quiet
   nights. What is happening, and what are two fixes?

## Further learning

- [Amazon VPC: Security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
  and [network ACLs](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [Amazon EC2: Security group connection tracking](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-connection-tracking.html)
- [Azure network security groups overview](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
  and [application security groups](https://learn.microsoft.com/en-us/azure/virtual-network/application-security-groups)
- [Google Cloud: VPC firewall rules](https://docs.cloud.google.com/firewall/docs/firewalls)
  and [evaluation order for firewall policies and rules](https://docs.cloud.google.com/firewall/docs/firewall-policies-rule-eval-order)
- [nftables wiki](https://wiki.nftables.org/)
- [VPC Reachability Analyzer](https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html)
- Next: [NAT, private endpoints, and peering](nat-private-endpoints-and-peering.md). Back to the [cloud networking overview](../cloud-networking.md).
