# Cloud Networking Interview Questions and Answers

These questions review VPCs, subnets, and CIDR planning; firewalls,
security groups, and network ACLs; NAT, private endpoints, and peering;
and secure access to private servers, on AWS, Azure, and Google Cloud.
Try answering each one before reading the answer.

## VPCs, subnets, and CIDR planning

### 1. What is a VPC, and what is "virtual" about it?

A VPC (a VNet on Azure) is an isolated network with address ranges you
choose, inside the provider's data centers. Nothing is a physical switch:
each host's virtual switch looks up where the destination address lives,
encapsulates the packet to that physical host, and the receiver unwraps
it. A mapping service keeps customers apart, so two customers can both
use `10.0.0.0/16`. The network is Layer 3 only: no broadcast, and the
subnet router at `.1` is implemented on every host.

### 2. How do AWS, Azure, and Google Cloud differ in network and subnet scope?

An AWS VPC belongs to one region and each subnet to one Availability
Zone, so a three-zone service needs a subnet per zone per tier. An Azure
VNet is regional and its subnets span all zones; each VM picks its zone.
A Google Cloud VPC is global and its subnets are regional, so one network
can hold subnets in many regions without peering.

### 3. How many usable addresses does a `/24` have on each provider, and why?

256 addresses minus the reserved ones: 251 on AWS and Azure (5 reserved:
network, router, DNS, future use or a second DNS address, broadcast) and
252 on Google Cloud (4 reserved: network, gateway, second-to-last,
broadcast). Google's secondary ranges reserve nothing.

### 4. How many `/20` subnets fit in a `/16`, and which are the first three in `10.20.0.0/16`?

`2^(20-16) = 16`. Each `/20` holds 4,096 addresses, 16 in the third octet,
so they start at `10.20.0.0/20`, `10.20.16.0/20`, `10.20.32.0/20`. A block
must start on a multiple of its size: `10.20.8.0/20` is not a valid
network, and AWS silently changes such a VPC CIDR to `10.20.0.0/20`.

### 5. Is `10.20.47.255` inside `10.20.32.0/20`? Show the method.

AND the address with the mask and compare with the network. The `/20`
mask is `255.255.240.0`; only the third octet matters: `47 AND 240 = 32`,
which equals the network's `32`, so yes. The range is `10.20.32.0` to
`10.20.47.255`; `10.20.48.0` already belongs to the next `/20`.

### 6. What makes a subnet "public" on each cloud?

On AWS, its route table sends `0.0.0.0/0` to an internet gateway (and
resources there can have public IPs). On Azure there is no route-based
notion: a VM reaches the internet through an explicit method (public IP,
NAT gateway, load balancer outbound rule, firewall); since API versions
released after March 31, 2026, new VNets get private subnets with no
implicit internet access. On Google Cloud, a VM with an external IP uses
the default route to the default internet gateway.

### 7. How does a route table choose between overlapping routes?

Longest prefix match first: a `/16` beats `/0`. Only for identical
prefixes do priorities apply: on AWS static routes beat prefix-list
routes, which beat propagated VPN and Direct Connect routes; on Azure a
user-defined route beats BGP, which beats a system route; on Google Cloud
the lower priority number wins. Anything not matched more specifically
falls to the default route.

### 8. What is AWS's main route table, and why is it a risk?

Every subnet not explicitly associated with a route table uses the
VPC's main table. If someone adds an internet route to it, every
forgotten subnet becomes public. Keep the main table with only local
routes (Terraform's `aws_default_route_table` removes its routes) and
associate every subnet explicitly.

### 9. What does an internet gateway do for an instance with a public IPv4 address?

It translates one-to-one between the instance's private address and its
public address and routes to the internet. The instance never sees the
public address on its interface. Every public IPv4 address is billed per
hour on AWS, which is one reason to keep them on load balancers and NAT.

### 10. How do you give IPv6 instances outbound-only access?

IPv6 addresses are global and not translated, so "private" becomes a
firewall decision. AWS has the egress-only internet gateway, which lets
connections out and replies back and blocks new inbound connections;
Azure and Google use firewall rules, and Google can give subnets internal
ULA IPv6 ranges. IPv6-only workloads reach IPv4-only services through
NAT64 with DNS64.

### 11. How would you plan address space for an organization with dozens of VPCs?

Reserve supernets per purpose (production, non-production, offices, VPN
clients), give each VPC a unique block (often a `/16`), give each zone the
same-size block inside it with the same tier layout, and leave spare
blocks. Avoid `172.17.0.0/16` (Docker), `192.168.0.0/16` (home networks),
and everyone's default `10.0.0.0/16`. Allocate from an IPAM tool (Amazon
VPC IPAM, Azure Virtual Network Manager IPAM) rather than a spreadsheet.

### 12. A subnet is full. Can you resize it?

AWS: no; add a subnet, or a secondary VPC CIDR block (5 per VPC by
default, up to 50), and move workloads. Azure: only while the subnet is
empty; otherwise add an address prefix to the VNet and a new subnet.
Google Cloud: expand the primary range in place with `expand-ip-range`,
never shrink.

### 13. How do Kubernetes pods change subnet sizing?

On EKS with the VPC CNI each pod takes a VPC address, plus warm spares
per node, so pod subnets must be sized for nodes x pods, or use a
secondary CIDR (often from `100.64.0.0/10`) or IPv6. On GKE pods come from
a subnet secondary range, a `/24` per node by default on Standard
clusters, so a `/14` serves 1,024 nodes. With AKS Azure CNI Overlay pods
use a private overlay range and only nodes consume VNet addresses.

## Firewalls, security groups, and network ACLs

### 14. What is the difference between stateful and stateless filtering?

A stateful filter records each allowed connection in a tracking table
and admits its return packets automatically. A stateless filter judges
every packet alone, so a reply from port 443 to the client's ephemeral
port (32768 to 60999 on Linux, 49152 to 65535 on Windows, 1024 to 65535
from AWS NAT gateways and load balancers) needs its own allow rule.
Security groups, NSGs, and Google firewall rules are stateful; AWS
network ACLs are stateless.

### 15. How does an AWS security group evaluate rules?

Allow rules only, no deny. All rules of all groups on a network
interface (5 by default, up to 16) are combined, and order does not
matter. Sources are CIDRs, prefix lists, or other security groups. Quotas:
60 inbound and 60 outbound rules per group, and rules x groups per
interface may not exceed 1,000; a prefix list counts as its maximum size.

### 16. What does referencing a security group mean, and where does it work?

"Allow 3000 from `sg-alb`" admits any interface that carries the load
balancer's group, so rules follow roles as tasks come and go. References
work within a VPC, across same-Region VPC peering, and across a
same-Region transit gateway for inbound rules once referencing is enabled
on the gateway and attachments.

### 17. What do the AWS security group defaults allow?

The VPC's default group allows all traffic between its members and all
outbound traffic. A new group has no inbound rules and an allow-all
outbound rule. Terraform's `aws_security_group` deletes that outbound
rule, so egress must be declared; Security Hub CSPM control EC2.2 expects
the default group to allow nothing.

### 18. What is an untracked flow on AWS, and why does it matter?

If a rule allows TCP or UDP from `0.0.0.0/0` (or `::/0`) and the other
direction allows everything, the flow is not kept in the tracking table.
Removing the rule drops an untracked connection immediately, while a
tracked one survives until it closes or times out. Untracked flows also
do not consume tracking capacity, which matters on busy proxies.

### 19. What are `conntrack_allowance_exceeded` and the Nitro v6 timeout?

Each instance can track a limited number of connections; when the table
is full, new packets are dropped and this ENA metric counts them. Idle
tracked TCP connections expire after 432,000 seconds by default, but after
350 seconds on Nitro v6 instance types, so long-idle database pools need
keepalives under 5 minutes or a longer configured timeout.

### 20. How do AWS network ACLs work, and what are they good for?

One ACL per subnet, evaluated when traffic enters or leaves the subnet
(never within it); numbered rules 1 to 32766 from the lowest, first match
wins, and a final `*` rule denies. The default ACL allows everything; a
custom one denies everything until rules are added. They do not filter
Amazon DNS, DHCP, instance metadata, or Time Sync. Use them for explicit
denies and coarse guard rails, with return rules for ephemeral ports.

### 21. What are Azure's default NSG rules, and which one surprises people?

Inbound: `AllowVNetInBound` (65000), `AllowAzureLoadBalancerInBound`
(65001), `DenyAllInbound` (65500); outbound: `AllowVnetOutBound`,
`AllowInternetOutBound`, `DenyAllOutBound`. `AllowVNetInBound` uses the
`VirtualNetwork` tag, which includes peered VNets and on-premises ranges,
so without your own deny at a lower number every VM in a hub-and-spoke
network can reach your ports.

### 22. In what order are subnet and NIC NSGs evaluated?

Inbound: the subnet's NSG, then the NIC's; outbound: the NIC's, then the
subnet's. Both must allow the flow. Rules have priorities 100 to 4096,
lower first, first match wins. Azure Virtual Network Manager security
admin rules are evaluated before both, and their `Deny` and `Always
allow` actions end evaluation.

### 23. What are service tags and application security groups?

Service tags are Microsoft-maintained names for address sets
(`Internet`, `VirtualNetwork`, `AzureLoadBalancer`, `Storage.EastUS2`).
Application security groups are named roles that network interfaces
join, so rules say "from `asg-api` to `asg-db` on 27017" instead of
addresses, like AWS security group references.

### 24. How do Google Cloud VPC firewall rules target VMs?

Rules belong to the global network and have a direction, a priority from
0 to 65535 (default 1000, lower wins), and targets: all instances,
network tags, or service accounts (not both in one rule). Implied rules
deny all ingress and allow all egress. The `default` network adds
`default-allow-ssh` and `default-allow-rdp` from `0.0.0.0/0`, which should
be removed in production.

### 25. In which order does Google Cloud evaluate firewall policies and rules?

By default (`AFTER_CLASSIC_FIREWALL`): hierarchical policies (organization,
then folders), then VPC firewall rules, then the global network firewall
policy, then regional network firewall policies, then the implied rules.
So a VPC rule allowing SSH matches before a network policy's deny is
consulted; use a hierarchical policy or switch the network to
`BEFORE_CLASSIC_FIREWALL`.

### 26. Why is `ufw` not enough on a Docker host?

Ports that Docker publishes are handled by Docker's own NAT rules before
`ufw`'s rules see the traffic, so a container published on
`0.0.0.0:27017` is reachable despite `ufw deny`. Use the cloud firewall
as the real control and publish containers on `127.0.0.1` where possible.

## NAT, private endpoints, and peering

### 27. How does a NAT gateway work, and why does it block inbound connections?

It rewrites the private source address and port of each outbound
connection to its public address and a free port, records the mapping,
and rewrites replies back. A packet from the internet with no mapping is
dropped. That is not filtering: every outbound destination is allowed, so
NAT is not a firewall.

### 28. What limits how many connections a NAT address can carry?

Mappings must be unique per destination IP, port, and protocol, so one
address supports about 55,000 simultaneous connections to one
destination on AWS (50,000 on Azure). Connections to different
destinations can reuse ports. Hitting the limit shows up as AWS
`ErrorPortAllocation`; add IPs (up to 8 on a zonal NAT gateway, 32 per zone
on a regional one) or reuse connections.

### 29. What is the difference between a zonal and a regional AWS NAT gateway?

A zonal NAT gateway lives in one public subnet in one zone; you need one
per zone and zone-local routes for resilience. A regional NAT gateway
(November 2025) belongs to the VPC, needs no public subnet, has its own
route table, follows workloads into zones (expansion can take up to an
hour), and takes one NAT ID in every route table. It does not support
private NAT or constrained zones.

### 30. How does Azure NAT Gateway decide what traffic it handles?

Associating it with a subnet makes it that subnet's outbound path, with
no route table change; it takes precedence over instance public IPs and
load balancer outbound rules, but a user-defined route to a firewall or
gateway overrides it. Standard is zonal; StandardV2 is zone-redundant,
supports IPv6 and NAT64, and reaches 100 Gbps. TCP idle timeout is 4
minutes by default, up to 120.

### 31. How is Google Cloud NAT different, and what does "64 ports per VM" mean?

There is no gateway appliance: Andromeda performs NAT on each host,
configured on a Cloud Router. Each NAT IP has 64,512 ports, handed out per
VM; with the default 64, one IP serves 1,008 VMs, but each VM can hold
only 64 simultaneous connections to the same destination. Dynamic port
allocation grows a busy VM's share up to a maximum.

### 32. Why do idle connections through NAT break, and how do you prevent it?

The NAT forgets a mapping after its idle timeout (350 seconds on AWS NAT
gateways, 4 minutes by default on Azure) and answers later packets with a
reset. Send TCP keepalives, or set pool idle timeouts, below the NAT's
timeout.

### 33. Gateway endpoints versus interface endpoints on AWS?

Gateway endpoints exist only for S3 and DynamoDB, add prefix-list routes
to route tables, cost nothing, and work only from inside the VPC.
Interface endpoints (PrivateLink) put a network interface in each chosen
subnet for most AWS services, SaaS, and your own services behind a
Network Load Balancer; they bill per hour per zone and per GB and are
reachable from peered networks and on-premises.

### 34. Why is private DNS half of a private endpoint?

Clients use the service's normal hostname. Unless DNS inside the VPC
resolves that name to the endpoint's private addresses (AWS
`private_dns_enabled`, an Azure `privatelink` zone linked to the VNet,
Google PSC DNS), traffic still goes to the public address through NAT,
and the endpoint sits unused.

### 35. Compare Azure private endpoints, Azure service endpoints, and Google's options.

An Azure private endpoint gives one resource a private IP in your subnet,
works from peered networks and on-premises, and lets you disable public
access. A service endpoint is older and route-based: traffic reaches the
public endpoint over the backbone, identified as your subnet. On Google
Cloud, Private Google Access lets VMs without external IPs use Google
APIs, Private Service Connect provides private endpoints with address
translation, and private services access is a peering-based connection
for services such as Cloud SQL.

### 36. What are the rules of VPC peering?

No overlapping ranges, not transitive (A-B and B-C do not give A-C, nor
can A use B's NAT or VPN), and routes and rules on both sides (AWS needs
explicit routes; Azure and Google exchange subnet routes automatically).
A full mesh of `n` VPCs needs `n(n-1)/2` peerings: 10 for five VPCs, 190
for twenty.

### 37. When do you need a transit hub, and what is appliance mode?

When the number of VPCs, accounts, and VPNs makes a mesh unmanageable.
An AWS Transit Gateway (or Azure Virtual WAN, Google Network Connectivity
Center) takes one attachment per network and route tables per domain
(keep production and development apart). Appliance mode on the attachment
of an inspection VPC keeps both directions of a flow in one zone so a
stateful firewall sees the whole connection.

### 38. Site-to-site VPN or a dedicated link?

A VPN runs IPsec over the internet, takes an hour to set up, and is
limited per tunnel (AWS up to 1.25 Gbps per standard tunnel, 5 Gbps for
large-bandwidth tunnels; MTU 1446). Dedicated links (Direct Connect,
ExpressRoute, Interconnect) give steady latency, higher bandwidth, and
cheaper egress per GB, but take weeks and are not encrypted by default.
Both need redundancy: one tunnel or circuit has no availability
guarantee.

### 39. Rank these paths for one gigabyte, cheapest first: NAT to the internet, gateway endpoint, cross-zone, same-zone private, interface endpoint.

Same-zone private (generally free), gateway endpoint (no charge),
cross-zone (a small per-GB fee, both directions on AWS), interface
endpoint (hourly per zone plus a small per-GB fee), and NAT to the
internet (NAT processing plus internet egress), which is usually the
largest.

## Secure access to private servers

### 40. What must an admin access path provide?

Reachability to hosts without public IPs, authentication (SSO with MFA,
per person), authorization per host and port, an audit trail outside the
server, and fast revocation (disable an identity, or let short-lived
credentials expire).

### 41. Why are bastion hosts discouraged, and how should one be used if required?

A bastion is an internet-facing server to patch, an open port, keys to
issue and revoke, and logs on the box an attacker targets. If one is
required: port 22 only from known ranges, `ProxyJump` (never agent
forwarding), forwarding-only accounts, and keys or SSH certificates tied
to individuals.

### 42. How does Session Manager work without inbound ports?

The SSM Agent dials out on 443 to Systems Manager and keeps a channel
open. A user calls `StartSession`; IAM authorizes it (CloudTrail records
it); the CLI's session plugin opens a WebSocket and Systems Manager relays
a data channel to the agent. Private subnets without NAT need interface
endpoints for `ssm` and `ssmmessages` (and `ec2messages` for agents older
than 3.3.40.0).

### 43. What does Session Manager not log?

Shell sessions can be logged to S3 or CloudWatch Logs, but port
forwarding and SSH-over-Session-Manager sessions are encrypted end to end,
so their contents are not logged; only their start and end are recorded.

### 44. What is EC2 Instance Connect Endpoint, and what are its limits?

An identity-aware TCP proxy with a network interface in your VPC: after
an IAM check (`ec2-instance-connect:OpenTunnel`, with conditions on port,
private IP, and `maxTunnelDuration`), it opens SSH or RDP to a private
instance and logs every attempt. Limits: 1 endpoint per VPC, 5 per Region,
20 concurrent connections each, 1 hour per connection, throttled bulk
transfers. No extra charge.

### 45. Which Azure Bastion SKU do you need for native clients and for session recording?

Native client (`az network bastion ssh`), IP-based connection, shareable
links, and host scaling need Standard or Premium; session recording and
private-only deployment need Premium. Developer is free but shared, one VM
connection at a time, with no peering; Basic is dedicated with two fixed
instances.

### 46. How do IAP TCP forwarding and OS Login work together?

IAP tunnels any TCP port over HTTPS after an IAM check
(`roles/iap.tunnelResourceAccessor`) and connects to the VM from
`35.235.240.0/20`, so the VM needs no external IP. OS Login maps IAM
identities to Linux accounts (`roles/compute.osLogin` or `osAdminLogin`),
removing SSH keys from metadata. IAP has no charge for Google Cloud
resources.

### 47. What makes WireGuard simple, and what does `AllowedIPs` do?

Each peer is a key pair, traffic is UDP, and a server ignores packets
from unknown keys, so its port is invisible to scanners. `AllowedIPs` is
both the routing table (which destinations go to a peer) and the access
list (which source addresses a peer may use).

### 48. How does Tailscale reach machines behind NAT, and what is a subnet router?

A coordination server distributes WireGuard keys and policy; devices use
NAT traversal to connect directly and fall back to encrypted relays when
they cannot. A subnet router is a node in the VPC that advertises a range
(`--advertise-routes=10.20.0.0/16`) so hosts there are reachable without
an agent, subject to the tailnet's access policy.

### 49. How do Cloudflare Tunnel and Access protect an SSH server?

`cloudflared` on the server opens outbound connections to Cloudflare
(four, to at least two data centers), so no inbound port exists; Access
then requires SSO, MFA, and device checks per application before any
connection, and clients use `cloudflared access ssh` as a `ProxyCommand`
or a browser-rendered terminal. Without an Access policy the hostname is
public.

### 50. What does Teleport add, and what licensing detail matters?

Teleport issues short-lived certificates per session through SSO,
records sessions, and covers SSH, Kubernetes, databases, RDP, and web
apps, with agents that dial out to its proxy. Since Teleport 16 the
Community Edition may be used by companies only with fewer than 100
employees and less than $10 million in annual revenue.

### 51. VPN or zero-trust access: what is the real difference?

A VPN grants network access after one check, so everything the network
allows becomes reachable. Zero-trust access (IAP, Cloudflare Access,
Verified Access) authorizes each application or connection by identity
and device on every request. VPNs remain right for site-to-site links and
many-port needs, paired with per-host rules.

### 52. A startup runs on AWS and Google Cloud with six engineers. What access setup would you suggest?

Native paths inside each cloud (Session Manager and IAP, both free, behind
SSO with MFA) cover shells and port forwards. If engineers constantly need
both clouds and many ports, add Tailscale with subnet routers and a
tight policy. Avoid a bastion; revisit a platform like Teleport when audits
require recordings.

## Scenario-based questions

### 53. Deploys fail in one zone with "insufficient free addresses in subnet". What do you check?

**What to check first:** the subnet's free addresses
(`AvailableIpAddressCount`) and how many tasks or pods a rolling deploy
starts.

**How to confirm:** the number of addresses in use during a deploy
approaches the subnet's usable count; pods or warm addresses consume the
rest.

**Likely causes and fixes:** a subnet sized for steady state. Add a
larger subnet or a secondary CIDR block and move workloads, reduce warm
IP targets, or use IPv6; size the next plan for peak x 2. See
[VPCs, subnets, and CIDR planning](vpcs-subnets-and-cidr-planning.md).

### 54. A peering request to a partner's VPC is rejected. Why, and what are the options?

**What to check first:** both networks' CIDR blocks.

**How to confirm:** the ranges overlap (often both use `10.0.0.0/16` or
`172.31.0.0/16`).

**Likely causes and fixes:** overlapping address space. Connect the
specific services through PrivateLink, Private Service Connect, or
Private Link service, or use private NAT; renumber one side if a full
network connection is required; then adopt a central IPAM plan. See
[NAT, private endpoints, and peering](nat-private-endpoints-and-peering.md).

### 55. Instances in a private subnet cannot reach the internet. Where do you look?

**What to check first:** the subnet's route table: does `0.0.0.0/0`
point to a NAT gateway in an available state?

**How to confirm:** Reachability Analyzer or the effective routes; flow
logs show whether packets leave the instance and whether they are
rejected.

**Likely causes and fixes:** a missing or wrong default route, a NAT
gateway in a subnet without an internet route, security group egress
missing, or a NACL without return rules for ports 1024 to 65535. Fix the
broken link in that chain. See
[NAT, private endpoints, and peering](nat-private-endpoints-and-peering.md).

### 56. Database queries time out, but the database logs show the requests arriving. Why?

**What to check first:** the network ACL on the database subnets.

**How to confirm:** flow logs show `REJECT` for packets from port 27017
to high ports on the application hosts.

**Likely causes and fixes:** a stateless ACL admits requests and drops
replies. Add an outbound rule for ports 1024 to 65535 to the client
ranges (and inbound for connections the subnet opens). See
[firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md).

### 57. After moving to new instance types, idle database connections fail with resets every morning. What happened?

**What to check first:** the instance generation and the connection
pool's idle settings.

**How to confirm:** resets occur on the first use after more than about
350 seconds of idleness; the instances are Nitro v6, or the path crosses
a NAT gateway with the same 350-second idle timeout.

**Likely causes and fixes:** tracked connections expire after 350
seconds. Enable TCP keepalives below 5 minutes, shorten the pool's idle
timeout, or configure a longer `TcpEstablishedTimeout` on the interface.
See [firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md).

### 58. The NAT gateway costs more than the compute behind it. How do you reduce it?

**What to check first:** the top destinations of NAT traffic.

**How to confirm:** flow logs and NAT bytes metrics show S3, ECR, and
CloudWatch Logs as the largest destinations.

**Likely causes and fixes:** AWS service traffic going through NAT. Add
an S3 gateway endpoint and interface endpoints for ECR (`ecr.api`,
`ecr.dkr`) and logs, then compare the next month's NAT processing. See
[NAT, private endpoints, and peering](nat-private-endpoints-and-peering.md).

### 59. Calls to one payment API start failing under peak load, while other outbound calls work. What is going on?

**What to check first:** NAT port allocation errors (`ErrorPortAllocation`
on AWS, SNAT failures on Azure, allocation errors in Cloud NAT logs).

**How to confirm:** concurrent connections to that single destination IP
and port exceed about 55,000 per NAT address (or the per-VM port share on
Cloud NAT).

**Likely causes and fixes:** a new connection per request with no
reuse. Use keep-alive pools, add NAT addresses, or raise ports per VM on
Cloud NAT. See
[NAT, private endpoints, and peering](nat-private-endpoints-and-peering.md).

### 60. You created an interface endpoint for Secrets Manager, but traffic still goes through NAT. Why?

**What to check first:** what the service hostname resolves to from
inside the VPC.

**How to confirm:** `nslookup secretsmanager.us-east-1.amazonaws.com`
returns public addresses.

**Likely causes and fixes:** private DNS is disabled on the endpoint, or
VPC DNS settings are off (on Azure, the `privatelink` zone is not linked
to the VNet). Enable private DNS or link the zone. See
[NAT, private endpoints, and peering](nat-private-endpoints-and-peering.md).

### 61. VMs in a newly created Azure VNet cannot download packages or activate Windows. What changed?

**What to check first:** the subnet's `defaultOutboundAccess` property
and any outbound method.

**How to confirm:** the subnet is private (`false`) and has no NAT
gateway, public IP, load balancer outbound rule, or firewall route.

**Likely causes and fixes:** since API versions released after March 31,
2026, new VNets create private subnets. Attach a NAT gateway (or route
through Azure Firewall). See
[VPCs, subnets, and CIDR planning](vpcs-subnets-and-cidr-planning.md).

### 62. In a hub-and-spoke Azure network, VMs in every spoke can reach the database port. Why?

**What to check first:** the effective security rules on the database
NIC (or IP flow verify from a spoke VM).

**How to confirm:** `AllowVNetInBound` (65000) is the matching rule.

**Likely causes and fixes:** no custom deny, and the `VirtualNetwork`
tag includes peered VNets. Allow by application security group, add a
deny at 4096, re-allow `AzureLoadBalancer` if probes are needed, and
enforce baselines with security admin rules. See
[firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md).

### 63. SSH from the internet still works on a Google Cloud VM despite a network firewall policy that denies it. Why?

**What to check first:** firewall logs or Firewall Insights for the
matching rule.

**How to confirm:** `default-allow-ssh` (a VPC firewall rule) matches
before the network policy is evaluated.

**Likely causes and fixes:** the default `AFTER_CLASSIC_FIREWALL` order.
Delete the default rules, use a hierarchical policy, or set
`BEFORE_CLASSIC_FIREWALL`. See
[firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md).

### 64. Health checks fail right after a "deny everything else" NSG rule was added. Why?

**What to check first:** the NSG's rules at priorities below 4096 and the
probe source.

**How to confirm:** IP flow verify from the load balancer shows
`deny-other-inbound` matching.

**Likely causes and fixes:** a custom deny at 4096 also hides
`AllowAzureLoadBalancerInBound` (65001). Add an explicit allow for the
`AzureLoadBalancer` tag on the probe port (on Google Cloud, allow
`35.191.0.0/16` and `130.211.0.0/22`). See
[firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md).

### 65. Session Manager cannot connect to a new instance in a subnet without NAT. What do you check?

**What to check first:** whether the instance appears as managed in
Fleet Manager.

**How to confirm:** the agent's log shows it cannot reach the `ssm` or
`ssmmessages` endpoint, or the instance profile lacks the managed
instance policy.

**Likely causes and fixes:** missing interface endpoints, a missing role,
or an old agent that still needs `ec2messages`. Add the endpoints with
private DNS, attach the role, update the agent. See
[secure access to private servers](secure-access-to-private-servers.md).

### 66. An engineer who left last month could still reach production, and current engineers can reach every database through the VPN. How do you fix both?

**What to check first:** how access is granted: keys on bastions, VPN
peers, and the security group rules for the VPN client range.

**How to confirm:** a key or WireGuard peer for the departed engineer
still exists, and database security groups allow the whole VPN range.

**Likely causes and fixes:** access tied to long-lived keys and to
network membership. Remove the credentials now, move to SSO-backed access
(Session Manager, IAP, Azure Bastion with Entra ID, or an overlay with
per-group policy), and restrict databases to specific roles. See
[secure access to private servers](secure-access-to-private-servers.md).

## Further learning

- [Cloud networking overview](../cloud-networking.md)
- [VPCs, subnets, and CIDR planning](vpcs-subnets-and-cidr-planning.md) ·
  [Firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md) ·
  [NAT, private endpoints, and peering](nat-private-endpoints-and-peering.md) ·
  [Secure access to private servers](secure-access-to-private-servers.md)
- [Cloud networking cheat sheet](cheat-sheet.md)
- [Network security in the cloud](../../08-devops-and-deployment/devsecops-and-cloud-security/network-security-in-the-cloud.md)
