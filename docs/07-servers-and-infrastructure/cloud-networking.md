# Cloud Networking

Cloud networking is the private network you rent inside a cloud provider
and the controls around it: an address space you choose (a VPC on AWS and
Google Cloud, a VNet on Azure), subnets, route tables that decide where
each packet goes next, gateways, firewalls, private connections to cloud
services, other networks, and offices, and the paths engineers use to
reach servers that have no public address. It is all software on the
provider's hosts, which is why a whole network can be created from a
Terraform file in minutes, and why one wrong route or rule can expose a
database just as quickly.

## What cloud networking provides

- **Isolation by default:** nobody else's traffic enters a VPC unless you
  add a gateway, a peering, or an endpoint.
- **Your own address plan:** CIDR ranges you pick (for example
  `10.20.0.0/16`), split into subnets per tier and zone, unique across
  every network you will ever connect.
- **Routing you control:** route tables send traffic to an internet
  gateway, a NAT gateway, a VPN, a peering, or a transit hub.
- **Layered firewalls:** security groups (AWS), network security groups
  (Azure), and firewall rules and policies (Google Cloud), plus
  stateless subnet ACLs and host firewalls.
- **Private connectivity:** NAT for outbound-only access, endpoints and
  Private Link for cloud services, peering and hubs between networks, VPN
  or dedicated links to offices.
- **Access without open ports:** Session Manager, Azure Bastion, and
  Google Cloud IAP replace the internet-facing bastion host.

## How a typical cloud network works

1. TaskFlow's production VPC uses `10.20.0.0/16` in one region. Each zone
   has a public subnet, a private app subnet, and an isolated data subnet;
   each subnet's route table decides whether its default route goes to the
   internet gateway, to a NAT gateway, or nowhere.
2. A user's HTTPS request enters through the internet gateway and reaches
   the load balancer, the only resource users can reach. Its security
   group allows port 443 from anywhere.
3. The load balancer forwards to API tasks on port 3000. Their security
   group admits only traffic from the load balancer's security group, so
   no address list has to be maintained as tasks come and go.
4. The API reaches MongoDB through a private endpoint in the isolated
   subnet, AWS services (S3, Secrets Manager) through VPC endpoints, and a
   payment provider on the internet through the NAT gateway, which allows
   replies but never new inbound connections.
5. A transit gateway attachment connects the VPC to the office network
   and to other VPCs, whose address ranges were planned not to overlap.
6. An engineer opens a shell on an API host through Session Manager: the
   agent on the host dials out to AWS, so no inbound port is open at all.

![Diagram: a VPC 10.20.0.0/16, topic 1, has a public subnet routed to the internet gateway, a private app subnet routed to the NAT gateway, and an isolated subnet with no default route. Users reach the load balancer through the internet gateway on 443; it forwards to the API tasks on 3000, whose security group, topic 2, admits only the load balancer's group. The API reaches a database endpoint on 27017 that connects to managed MongoDB over PrivateLink, calls a payment API through the NAT gateway, topic 3, reaches S3 and Secrets Manager through VPC endpoints, and reaches the office and other VPCs through a transit gateway attachment. An engineer reaches the API tasks through Session Manager, topic 4, with no inbound port. A legend names the four topics.](cloud-networking-overview.svg)

## Practical example

Two questions answer most "why can't X reach Y" tickets: which address
range is this resource in, and where does its subnet send the packet? The
same read-only checks exist on all three clouds:

```bash
# where-does-it-go.sh: read-only checks of address space and routes on each cloud
# AWS: each subnet's range, zone, and free addresses
aws ec2 describe-subnets --filters Name=vpc-id,Values=vpc-0abc1234 \
  --query 'Subnets[].[SubnetId,AvailabilityZone,CidrBlock,AvailableIpAddressCount]' --output table

# AWS: the routes of the table associated with one subnet
# (no result means the subnet silently uses the VPC's main route table)
aws ec2 describe-route-tables --filters Name=association.subnet-id,Values=subnet-0abc1234 \
  --query 'RouteTables[].Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId,TransitGatewayId,State]' \
  --output table

# Azure: the routes a VM's network interface really uses (system plus user-defined)
az network nic show-effective-route-table --resource-group rg-taskflow \
  --name taskflow-api-nic --output table

# Google Cloud: subnet ranges and routes of one VPC network
gcloud compute networks subnets list --network=taskflow-vpc
gcloud compute routes list --filter="network:taskflow-vpc"
```

An exhausted subnet, a default route pointing somewhere unexpected, and a
subnet nobody associated with a route table are the usual findings.

## Cloud networking topic map

**Address space and routing**

- [VPCs, subnets, and CIDR planning](cloud-networking/vpcs-subnets-and-cidr-planning.md): VPC and VNet models on AWS, Azure, and Google Cloud, CIDR math, reserved addresses, route tables, IPv6, and a CIDR calculator.

**Filtering traffic**

- [Firewalls, security groups, and network ACLs](cloud-networking/firewalls-security-groups-and-network-acls.md): stateful and stateless filtering, security groups, NACLs, NSGs, Google Cloud firewall policies, host firewalls, and the TaskFlow rule set.

**Connecting networks**

- [NAT, private endpoints, and peering](cloud-networking/nat-private-endpoints-and-peering.md): NAT gateways and port math, endpoints and Private Link, peering, transit hubs, VPN and dedicated links, and egress as a cost driver.

**Reaching private servers**

- [Secure access to private servers](cloud-networking/secure-access-to-private-servers.md): bastions, Session Manager, EC2 Instance Connect Endpoint, Azure Bastion, IAP, WireGuard, Tailscale, Cloudflare Tunnel, and which to pick.

**Review:** [interview questions and answers](cloud-networking/interview-questions-and-answers.md) · [cheat sheet](cloud-networking/cheat-sheet.md)

## Developer perspective and common misconceptions

Cloud network mistakes are cheap to prevent and expensive to fix:
renumbering a VPC that overlaps a partner's network means rebuilding
everything in it. Plan the address space once, keep every route and rule
in code, and treat the network as a security control. The security view
(zones, egress filtering, zero trust) is covered in
[network security in the cloud](../08-devops-and-deployment/devsecops-and-cloud-security/network-security-in-the-cloud.md),
and the basic VPC building blocks in
[cloud building blocks](../08-devops-and-deployment/infrastructure-as-code/cloud-building-blocks.md);
this subject goes deeper into how each piece works and what each provider
does differently.

- "A private subnet is secure." It only lacks a route from the internet;
  security groups, IAM, and TLS still decide what can talk to what.
- "A NAT gateway is a firewall." It blocks unsolicited inbound
  connections as a side effect but lets every outbound connection through.
- "VPCs are the same on every cloud." An AWS VPC is regional with zonal
  subnets, an Azure VNet is regional with subnets that span zones, and a
  Google Cloud VPC is global with regional subnets.
- "Peering is transitive." It never is: if A peers with B and B with C, A
  still cannot reach C.
- "`/24` means 256 usable addresses." AWS and Azure reserve 5 addresses
  in every subnet and Google Cloud reserves 4.

## Further learning

- [Amazon VPC User Guide: How Amazon VPC works](https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html)
- [Azure Virtual Network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Google Cloud: VPC networks](https://docs.cloud.google.com/vpc/docs/vpc)
- [IP addressing](../01-networking-and-protocols/ip-addressing.md) and
  [VPNs and tunneling](../01-networking-and-protocols/vpn-and-tunneling.md)
  in the networking section
- [Private DNS and split-horizon](domains-and-dns-configuration/private-dns-and-split-horizon.md)
  for name resolution inside a VPC
- [Cloud networking interview questions and answers](cloud-networking/interview-questions-and-answers.md)
