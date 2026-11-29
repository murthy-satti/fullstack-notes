# Cloud Networking Cheat Sheet

Quick revision of the cloud networking lessons, for the day before an
interview or a change to a VPC.

## Key commands

| Command | What it does |
|---|---|
| `aws ec2 describe-subnets --query 'Subnets[].[SubnetId,CidrBlock,AvailableIpAddressCount]'` | Free addresses per subnet |
| `aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=<subnet-id>` | Routes of a subnet's table (empty: it uses the main table) |
| `aws ec2 create-network-insights-path ...` then `start-network-insights-analysis` | Reachability Analyzer: which component blocks a path |
| `az network nic show-effective-route-table -g <rg> -n <nic>` | Routes a NIC really uses (system plus user-defined) |
| `az network watcher test-ip-flow --vm <vm> --direction Inbound ...` | Names the NSG rule that allows or denies a 5-tuple |
| `gcloud compute networks subnets expand-ip-range <subnet> --prefix-length=19` | Grows a Google Cloud subnet (never shrinks) |
| `gcloud compute firewall-rules list --filter="network:<vpc>" --sort-by=priority` | Google VPC firewall rules in evaluation order |
| `aws ssm start-session --target <instance-id>` | Shell through Session Manager, no inbound port |
| `aws ec2-instance-connect ssh --instance-id <id> --connection-type eice` | SSH through an EC2 Instance Connect Endpoint |
| `az network bastion ssh --name <bastion> -g <rg> --target-resource-id <vm-id> --auth-type AAD` | Native SSH through Azure Bastion (Standard or Premium) |
| `gcloud compute start-iap-tunnel <vm> 27017 --local-host-port=localhost:27017` | IAP tunnel from the laptop to a private port |
| `node cidr.mjs plan 10.20.0.0/18 public=900 app=3000 data=500` | Places subnets for host counts (calculator in the VPC lesson) |

```text
CIDR math
  addresses in a /n        2^(32-n)          /20 = 4,096   /24 = 256   /28 = 16
  /m blocks inside a /n    2^(m-n)           /16 holds sixteen /20s or four /18s
  alignment                a block starts on a multiple of its size (/20s step by 16 in the third octet)
  membership               (address AND mask) == network     47 AND 240 = 32, so 10.20.47.x is in 10.20.32.0/20
  usable per subnet        AWS and Azure: size - 5           Google Cloud: size - 4
```

## Key configuration

```hcl
# Terraform: compute subnet ranges instead of typing them
locals {
  zone_blocks  = [for i in range(3) : cidrsubnet("10.20.0.0/16", 2, i)] # a /18 per zone
  app_cidrs    = [for b in local.zone_blocks : cidrsubnet(b, 2, 1)]       # 10.20.16.0/20, ...
  data_cidrs   = [for b in local.zone_blocks : cidrsubnet(b, 4, 8)]       # 10.20.32.0/22, ...
}

# Security groups by reference: the API accepts 3000 only from the load balancer's group
resource "aws_vpc_security_group_ingress_rule" "api_from_alb" {
  security_group_id            = aws_security_group.api.id
  referenced_security_group_id = aws_security_group.alb.id
  ip_protocol                  = "tcp"
  from_port                    = 3000
  to_port                      = 3000
}
```

- Stateless NACL: pair every allow with a return rule for ports 1024 to
  65535.
- Azure NSG: end with your own deny at 4096 and re-allow
  `AzureLoadBalancer` for probes; set `default_outbound_access_enabled =
  false` on subnets explicitly.
- Endpoints: S3 gateway endpoint on the app route tables; interface
  endpoints with `private_dns_enabled = true` for `ecr.api`, `ecr.dkr`,
  `logs`, `secretsmanager`, `ssm`, `ssmmessages`.
- NAT: AWS `availability_mode = "regional"`, or one zonal NAT gateway per
  zone with zone-local routes.

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| A production network | Custom VPC with a unique, planned range | Defaults overlap everywhere and cannot be renumbered |
| Tier-to-tier rules | Security group references, ASGs, service accounts | Rules follow roles, not addresses |
| A subnet-wide deny | NACL, subnet NSG, hierarchical policy | Security groups cannot deny |
| Outbound internet from private subnets | NAT per zone (or regional), Azure NAT Gateway, Cloud NAT | Replies only; zone failures stay contained |
| Cheap private S3 or DynamoDB access | Gateway endpoint | No charge, no NAT processing |
| A PaaS resource with no public exposure | Private endpoint plus private DNS | Private IP, public access can be disabled |
| Two or three VPCs | Peering | Simple, no hub to pay for |
| Many VPCs, VPNs, accounts | Transit Gateway, Virtual WAN, NCC | One attachment per network, route domains |
| Overlapping networks | PrivateLink, PSC, Private Link service | Connect services, not networks |
| Admin access in one cloud | Session Manager or EIC Endpoint, Azure Bastion, IAP | No inbound port, IAM, logged |
| Admin access across clouds | Tailscale or WireGuard; Cloudflare Tunnel + Access | Works outside one provider |

## Numbers and defaults to remember

- AWS VPC blocks `/16` to `/28`, 5 per VPC (up to 50); subnets `/16` to
  `/28`; 5 reserved addresses; default VPC `172.31.0.0/16` with a `/20`
  per zone.
- Azure subnets `/29` to `/2`, 5 reserved, IPv6 exactly `/64`; Google
  ranges `/29` up to `/4` (recommended `/8` at most), 4 reserved; auto
  mode a `/20` per region in `10.128.0.0/9`.
- Security groups: 60 inbound and 60 outbound rules, 5 groups per
  interface (up to 16), product at most 1,000. NACLs: 20 rules each way
  (up to 40), numbered 1 to 32766.
- Tracked TCP idle timeout: 432,000 s by default, 350 s on Nitro v6;
  Google tracking stays active with a packet every 10 minutes.
- NSG priorities 100 to 4096; defaults 65000, 65001, 65500; 2,000 rules
  per NSG. Google rule priority 0 to 65535, default 1000.
- NAT: AWS about 55,000 connections per IP per destination, idle 350 s,
  8 IPs zonal, 32 per zone regional; Azure 50,000 per IP per destination,
  16 IPs, idle 4 min (up to 120); Cloud NAT 64,512 ports per IP, 64 per VM
  by default.
- Peering: AWS 50 per VPC (up to 125); Azure 650 per VNet; never
  transitive; mesh = `n(n-1)/2`.
- Transit Gateway: 5,000 attachments, up to 100 Gbps per VPC attachment
  per zone. AWS VPN: up to 1.25 Gbps per standard tunnel, 5 Gbps
  large-bandwidth, MTU 1446.
- EIC Endpoint: 1 per VPC, 5 per Region, 20 connections, 1 hour. Azure
  Bastion subnet `/26`; IAP range `35.235.240.0/20`.

## Top mistakes

- **Using `10.0.0.0/16` everywhere.** Peering and VPNs fail later; plan
  unique ranges from the start.
- **Counting 256 addresses in a `/24`.** Reserved addresses, pods, and
  rolling deploys eat the rest.
- **Forgetting the main route table.** Unassociated subnets inherit it.
- **NACL without return rules.** Requests arrive, replies die.
- **Relying on `AllowVNetInBound`.** It covers peered and on-premises
  networks.
- **One NAT gateway for all zones, and S3 through NAT.** A zone outage
  cuts egress; the bill grows.
- **An endpoint without private DNS.** Traffic still takes the public
  path.
- **Expecting peering to be transitive.** Peer directly or use a hub.
- **Leaving SSH open "for emergencies".** Use Session Manager, IAP, or
  Azure Bastion.

## Where to go deeper

- [VPCs, subnets, and CIDR planning](vpcs-subnets-and-cidr-planning.md)
- [Firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md)
- [NAT, private endpoints, and peering](nat-private-endpoints-and-peering.md)
- [Secure access to private servers](secure-access-to-private-servers.md)
- [Cloud networking interview questions and answers](interview-questions-and-answers.md)

Back to the [cloud networking overview](../cloud-networking.md).
