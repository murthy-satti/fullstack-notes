# Secure Access to Private Servers

Servers in private subnets have no public address, which is the point,
but engineers still need a shell during an incident, a tunnel to a
database for a migration, or a browser session to an internal dashboard.
This lesson compares every common way to provide that access: the classic
bastion host, the cloud-native services (AWS Systems Manager Session
Manager, EC2 Instance Connect Endpoint, Azure Bastion, Google Cloud IAP),
VPNs and WireGuard, overlay networks such as Tailscale, and zero-trust
products such as Cloudflare Tunnel with Access, Teleport, and AWS
Verified Access. For each it explains the mechanism, what you manage, the
limits, and the pricing model, and it ends with which to choose for which
situation.

Client-side SSH (keys, `ProxyJump`, certificates) and server hardening are
in [SSH and remote access](../../08-devops-and-deployment/linux-server-operations/ssh-and-remote-access.md),
and the zero-trust reasoning and a first comparison of bastions, Session
Manager, and IAP are in
[network security in the cloud](../../08-devops-and-deployment/devsecops-and-cloud-security/network-security-in-the-cloud.md).
This page goes into how each option works and how to choose.

## Why it matters

The admin path is the most privileged route into production, and the
classic one is also the most exposed: a bastion with port 22 open, a
shared key copied to five laptops, and logs on the very machine an
attacker would target. Removing the inbound port, tying every session to
a single sign-on identity with MFA, and recording what happened turns
the admin path from a liability into an audit trail.

The choice also shapes daily work. A tool that cannot forward a database
port pushes people to open security groups "for a minute"; a tool limited
to one cloud fails the day the team adds a second; a per-user product can
cost more than the servers for a small team, while a free native tool may
lack the session recording an auditor asks for.

## Real-world usage

- **AWS (an identity-aware proxy instead of a bastion).** The
  [EC2 Instance Connect Endpoint guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-with-ec2-instance-connect-endpoint.html)
  describes it as "an identity-aware TCP proxy" whose traffic "is
  authenticated and authorized before it reaches your VPC", with every
  connection attempt logged to CloudTrail and "no additional cost" beyond
  cross-zone data transfer.
- **Microsoft (Bastion tiers).** The
  [Azure Bastion SKU comparison](https://learn.microsoft.com/en-us/azure/bastion/bastion-sku-comparison)
  offers a free Developer tier for dev and test, and for production says
  "The cost difference between Standard and Premium is marginal. Premium
  SKU is the recommended choice for production deployments", because
  Premium adds session recording and private-only deployment.
- **Tailscale (how overlays reach machines behind NAT).** The engineering
  post
  [How NAT traversal works](https://tailscale.com/blog/how-nat-traversal-works)
  explains how two devices behind NAT and firewalls establish a direct
  WireGuard connection, and how relays carry traffic when no direct path
  exists, which is why overlay access works from hotel Wi-Fi to a private
  subnet without inbound ports on either side.
- **Teleport (licensing matters when choosing).** Teleport's
  [Community Edition license announcement](https://goteleport.com/blog/teleport-community-license/)
  states that from Teleport 16, companies may use the Community Edition
  only "on the condition they have less than 100 employees and less than
  $10MM in annual revenue"; larger companies need a commercial plan.
- **AWS Verified Access (beyond HTTP).** AWS
  [announced in February 2025](https://aws.amazon.com/about-aws/whats-new/2025/02/aws-verified-access-zero-trust-resources-non-https-protocols/)
  that Verified Access, its identity-aware proxy, also supports non-HTTP
  resources such as SSH, RDP, and databases, through a client installed on
  the user's device.

**Popular tools and providers:** OpenSSH with `ProxyJump`; AWS Systems
Manager Session Manager, EC2 Instance Connect Endpoint, AWS Verified
Access, and AWS Client VPN; Azure Bastion and Microsoft Entra ID login
for VMs; Google Cloud IAP TCP forwarding and OS Login; WireGuard and
OpenVPN; Tailscale, Headscale, and NetBird; Cloudflare Tunnel and
Cloudflare Access; Teleport; HashiCorp Boundary; Twingate.

## How it works

### What every access path must provide

| Property | Question it answers | Weak form | Strong form |
|---|---|---|---|
| Reachability | How do packets get to a host with no public IP? | An open inbound port on the internet | An outbound-only agent or a managed proxy |
| Authentication | Who is this? | A shared key or password | SSO with MFA, per person, device checks |
| Authorization | May this person reach this host and port now? | Anyone with the key | Per-request policy (tags, groups, time) |
| Audit | What happened? | Logs on the server | Central connection logs, session recording |
| Revocation | How fast does access end? | Edit `authorized_keys` everywhere | Disable the identity, or short-lived credentials expire |

Every option below is a different trade among these five. They fall into
four patterns:

![Diagram: four ways to reach a private VM. 1, bastion host: the engineer's SSH key reaches port 22 of a bastion in a public subnet, which reaches port 22 of the VM; inbound 22 is open to known ranges, keys must be issued and revoked, logs live on the box, and you patch it. 2, agent dials out (Session Manager, Cloudflare Tunnel, Teleport): the engineer reaches an access service on 443 that checks identity, and an agent on the VM has dialed out to that service on 443, so there is no inbound port and identity and logging live in the service. 3, identity-aware proxy (EIC Endpoint, Google IAP, Azure Bastion, Verified Access): the engineer reaches a managed proxy on 443 that checks IAM, which opens port 22 on the VM; the VM allows 22 only from the proxy, needs no agent, and every connection is authorized and logged. 4, private network overlay (WireGuard, Tailscale, client VPN): the engineer's device joins the network through a VPN gateway or subnet router over UDP and reaches the VM on any port, so per-host rules and ACLs are needed.](access-patterns-compared.svg)

### The options, one by one

**Bastion host (jump box).** *What it is:* a hardened VM in a public
subnet with SSH open to known address ranges; engineers use
`ssh -J bastion target`, so the bastion only relays encrypted traffic.
*You manage:* everything: the VM, patching, keys or SSH certificates,
logs, availability. *Provider manages:* the VM's hardware. *Typical use:*
environments where no managed option is allowed or available, small
budget hosts. Configuration and hardening are in
[SSH and remote access](../../08-devops-and-deployment/linux-server-operations/ssh-and-remote-access.md).

**AWS Systems Manager Session Manager.** *What it is:* the SSM Agent on
each instance keeps an outbound HTTPS channel to Systems Manager; a user
starts a session through the AWS API, IAM decides, and Systems Manager
relays an encrypted data channel. *You manage:* the agent (preinstalled on
Amazon Linux and many AMIs), the instance profile that lets it register,
a path to the `ssm` and `ssmmessages` endpoints (plus `ec2messages` for
agents older than version 3.3.40.0), IAM policies, and logging settings.
*Provider manages:* the relay, authentication, and CloudTrail records.
*Typical use:* shells, port forwards, and SSH or `scp` tunnelled through
the session, for fleets of any size, including autoscaled instances that
come and go. Shell sessions can be logged to S3 or CloudWatch Logs; port
forwarding and SSH sessions cannot, because their contents are encrypted
end to end. No charge on EC2; on-premises and other-cloud machines
registered with Systems Manager are billed per session since September
30, 2026.

![Diagram: a sequence with lifelines for the engineer's CLI with the session plugin, IAM and CloudTrail, Systems Manager (ssm and ssmmessages), the SSM Agent on a private instance, and S3 or CloudWatch logs. 0: at boot the agent dials out on 443. 1: the engineer runs aws ssm start-session with a target instance. 2: Systems Manager asks IAM whether this user may start a session; IAM allows it and CloudTrail records the event. 3: the CLI receives a stream URL and token. 4: the plugin opens a WebSocket. 5: Systems Manager tells the agent to open a data channel. 6: shell input and output flow over TLS. 7: the agent sends the output to the logs. Shell sessions can be logged; port-forwarding and SSH sessions are end to end encrypted and their contents are not.](session-manager-flow.svg)

**EC2 Instance Connect and EC2 Instance Connect Endpoint.** *What it
is:* EC2 Instance Connect pushes a one-time public key to the instance's
metadata for 60 seconds, so no long-lived keys are needed; the
**Endpoint** is an identity-aware TCP proxy with a network interface in
one subnet of the VPC that opens connections to private instances on SSH
(22) or RDP (3389) after an IAM check. *You manage:* the endpoint, its
security group, an inbound rule on the instances from that group, and IAM
policies (`ec2-instance-connect:OpenTunnel` with conditions on port,
private IP range, and `maxTunnelDuration`). *Provider manages:* the
proxy, authentication, and logging of every attempt to CloudTrail.
*Limits:* 5 endpoints per Region, 1 per VPC and 1 per subnet, 20
concurrent connections per endpoint, 1 hour maximum per connection, and
throttling of high-volume transfers. *Typical use:* occasional admin
access with no agent and no bastion; not for fleets of operators or bulk
data.

**Azure Bastion.** *What it is:* a managed bastion that Azure deploys in
a dedicated `AzureBastionSubnet` (`/26` or larger) of your VNet; users
connect from the portal over TLS, or with their own SSH and RDP clients
through the CLI (the "native client"), and Bastion opens RDP or SSH to
the VM's private address. *You manage:* the SKU, the subnet, and RBAC;
VMs need no public IP. *Provider manages:* the hosts, patching, and
scaling. *Tiers:*

| SKU | What it adds | Price model |
|---|---|---|
| Developer | Shared, one VM connection at a time, same VNet only, no dedicated subnet | Free (dev and test only) |
| Basic | Dedicated, 2 fixed instances (40 RDP or 80 SSH sessions), peered VNets | Hourly plus outbound data |
| Standard | Native client (CLI), IP-based connection, shareable links, custom ports, file transfer, host scaling 2 to 50 instances | Hourly per instance plus data |
| Premium | Everything in Standard plus session recording and private-only deployment (no public IP) | Hourly per instance plus data |

With the native client and Microsoft Entra ID login on the VM, engineers
sign in with their organizational identity instead of local keys.

**Google Cloud IAP TCP forwarding and OS Login.** *What it is:* IAP wraps
any TCP connection (SSH, RDP, or a database port) in HTTPS to Google,
checks IAM, and connects to the VM's internal address from the range
`35.235.240.0/20`. **OS Login** maps IAM identities to Linux accounts, so
the `roles/compute.osLogin` and `roles/compute.osAdminLogin` roles replace
SSH keys in metadata. *You manage:* a firewall rule allowing that range,
IAM bindings (`roles/iap.tunnelResourceAccessor`), and OS Login.
*Provider manages:* the proxy and authentication. No charge for Google
Cloud resources. *Typical use:* the default admin path on Google Cloud.

**Client VPNs and WireGuard.** *What it is:* a tunnel that makes the
engineer's device part of the private network. **WireGuard** is a small,
modern VPN in the Linux kernel: each peer has a key pair, traffic is UDP
(port 51820 by convention), and a server does not answer packets from
unknown keys, so the open port is invisible to scanners. OpenVPN, AWS
Client VPN, and Azure VPN Gateway's point-to-site mode are managed or
older alternatives. *You manage:* the gateway (unless managed), keys per
device, routing, and per-host firewall rules, because the VPN grants
network access, not per-application access. *Typical use:* reaching many
ports and hosts, legacy protocols, offices.

**Tailscale (and Headscale, NetBird).** *What it is:* a mesh of WireGuard
connections between devices. A coordination server distributes public
keys and access rules; devices connect to each other directly using NAT
traversal and fall back to encrypted relays (DERP) when no direct path
exists. A **subnet router** in the VPC advertises its range to the
network, so private hosts need no agent; **Tailscale SSH** can replace
SSH keys with identity. *You manage:* the access policy and subnet
routers. *Provider manages:* coordination, key distribution, relays.
Headscale is an open-source, self-hosted coordination server, and NetBird
is an open-source alternative with its own management service. *Typical
use:* small teams across several clouds, offices, and home labs.

**Cloudflare Tunnel with Cloudflare Access.** *What it is:* the
`cloudflared` daemon on a host (or a replica set of them) opens
outbound-only connections to Cloudflare, by default four connections to
at least two data centers on port 7844 using QUIC or HTTP/2; Cloudflare
then publishes the internal service on a hostname. **Access** policies
require SSO, MFA, and optional device posture per application, and SSH
can be rendered in the browser. *You manage:* `cloudflared`, DNS names,
policies. *Provider manages:* the edge, identity integration, and
logging. Cloudflare Zero Trust has a free plan for small teams. Note that SSH
and TCP services see the connection coming from `cloudflared`, not from
the user's address. *Typical use:* internal web apps and SSH for small
teams, servers anywhere (any cloud, a home lab), no inbound ports.

**Teleport.** *What it is:* an access platform for SSH, Kubernetes,
databases, RDP, and web apps. Agents on resources dial out to a Teleport
proxy (a reverse tunnel), users authenticate with SSO, and Teleport
issues **short-lived certificates** per session and records sessions.
*You manage:* the cluster (self-hosted) or only agents (Teleport's cloud
offering). *Typical use:* larger engineering organizations with audit
requirements across many resource types. The Community Edition license
limits company use by size since version 16.

**AWS Verified Access.** *What it is:* an identity-aware proxy that
evaluates each request against policies using identity (IAM Identity
Center or an OIDC provider) and device trust before forwarding to an
application in your VPC; non-HTTP resources such as SSH and RDP use a
connectivity client on the user's device. Billed per endpoint hour and
per connection. *Typical use:* replacing a VPN for internal applications
on AWS.

### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| Bastion host | Self-run SSH jump VM | VM, patching, keys, logs, HA | Manual | VM hours, public IPv4, disk | Only a provider's free VM | Works anywhere, any tool | Open port, keys, you run it | None |
| Session Manager | Agent dials out to AWS | Agent, roles, endpoints, IAM | Any fleet size | No charge on EC2; per session for non-AWS machines | Yes (EC2) | No inbound ports, IAM, logging | AWS only, agent needed, no logs for tunnels | High |
| EIC Endpoint | AWS identity-aware TCP proxy | Endpoint, SGs, IAM | 20 connections per endpoint, 1 per VPC | No extra charge (cross-zone data) | Yes | No agent, no bastion | 1 hour limit, not for bulk data | High |
| Azure Bastion | Managed bastion in your VNet | SKU, subnet, RBAC | 2 to 50 instances | Hourly per instance plus data | Developer tier (dev/test) | Portal and native clients, recording (Premium) | Hourly cost, Azure only | High |
| Google IAP | Identity-aware TCP forwarding | Firewall rule, IAM, OS Login | Managed | No charge for Google Cloud resources | Yes | Any TCP port, IAM per VM | Google Cloud only | High |
| WireGuard | Self-run VPN | Gateway, keys, routes, rules | Manual | A small VM | Software is free | Fast, simple, any protocol | Network-wide access, key distribution | None |
| Tailscale | Managed WireGuard mesh | Policy, subnet routers | Managed | Per user (paid plans) | Yes (personal plan) | Multi-cloud, direct paths, easy | Third-party control plane | Medium |
| Cloudflare Tunnel + Access | Outbound tunnel plus identity proxy | `cloudflared`, policies, DNS | Replicas | Per user beyond the free plan | Free plan for small teams | No inbound ports, browser SSH, SSO | Traffic through Cloudflare, source IP hidden | Medium |
| Teleport | Access platform with certificates | Cluster or agents | Large teams | Per user or resource (commercial) | Community Edition within license limits | Short-lived certs, recording, many protocols | Another system to run or buy | Medium |
| AWS Verified Access | Identity-aware proxy on AWS | Policies, endpoints | Managed | Per endpoint hour and connection | No | Per-request device and identity checks | AWS only, client for non-HTTP | High |

## When to use and when not to use

Prefer, in order: no access at all (immutable servers, logs and metrics
shipped off the host, deploys by pipeline); then the cloud's native
identity-aware path; then an overlay or platform when you span several
environments or need recording; and a bastion only when nothing else is
permitted.

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | The native free path (Session Manager or EIC Endpoint, IAP, Azure Bastion Developer) | Tailscale's free plan | No extra cost, no open port, nothing to run |
| Early startup | Session Manager or IAP behind SSO with MFA | Tailscale or Cloudflare Access when servers span clouds | IAM-based, logged, scales with the team |
| Large steady fleet | Session Manager with tag-based IAM and automation (Run Command) instead of shells | Teleport for many engineers and resource types | Works on any number of instances; EIC Endpoint's 20 connections do not fit fleets |
| Spiky, autoscaled instances | Agent-based (Session Manager, IAP) so new instances are reachable at boot | Teleport agents that auto-join | No keys to distribute to instances that live for an hour |
| Global team or several clouds | Tailscale (direct paths, relays everywhere) | Cloudflare Tunnel + Access | Cloud-native tools stop at their cloud's edge |
| Compliance-heavy | Recording plus short-lived credentials: Azure Bastion Premium, Session Manager shell logging with KMS, or Teleport | Verified Access for per-request device checks | Auditors ask who did what, from which device, and for how long |
| Large files and heavy transfers | Move data through object storage, not the admin path; for interactive bulk copies, WireGuard or Tailscale direct paths | `rsync` over SSH through Session Manager | EIC Endpoint throttles bulk data; browser bastions are not file pipes |
| Team with no ops people | Native managed tools (Session Manager, IAP, Azure Bastion) | Cloudflare Access | Nothing to patch or host |

![Diagram: a decision chain. Servers in one cloud and access only SSH, RDP, or a few port forwards? Yes: native tools, Session Manager or EIC Endpoint on AWS, Azure Bastion, IAP TCP forwarding on Google Cloud. No: do staff need private web apps rather than shells? Yes: an identity-aware proxy such as Cloudflare Access, IAP for HTTPS, or AWS Verified Access. No: many ports or whole networks across clouds, offices, and home labs? Yes: an overlay, Tailscale (managed) or WireGuard (self-run) with tight ACLs. No: a large team whose audits demand recordings and short-lived certificates? Yes: an access platform such as Teleport, or Azure Bastion Premium recording. Otherwise: Cloudflare Tunnel with Access, or a hardened bastion with ProxyJump as a last resort.](secure-access-decision-tree.svg)

### Cheaper to more expensive

1. **Native tools with no extra charge:** Session Manager on EC2, EC2
   Instance Connect Endpoint, Google IAP; you pay only for instances and
   data transfer. Azure Bastion Developer is free for dev and test.
2. **Free tiers of managed services:** Cloudflare Zero Trust (up to 50
   users), Tailscale's personal plan, Teleport Community Edition within
   its license terms.
3. **Self-run gateways:** a small WireGuard or bastion VM, its public
   IPv4 address, and your time.
4. **Per-user plans:** Tailscale, Cloudflare, and similar products beyond
   their free tiers; costs grow with headcount, not servers.
5. **Hourly managed gateways:** Azure Bastion Basic to Premium (per
   instance hour), AWS Client VPN (per association hour and connection
   hour), AWS Verified Access (per endpoint hour and connection).
6. **Enterprise access platforms:** Teleport and similar products on
   commercial terms, priced per user or resource.

## Practical examples

### SSH and file copies through Session Manager

```bash
# ~/.ssh/config: instance IDs as host names, tunnelled through Session Manager
Host i-* mi-*
    User ec2-user
    ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters 'portNumber=%p'"
```

```bash
# Requires the AWS CLI, the Session Manager plugin, and a key the instance accepts
ssh i-0123456789abcdef0
rsync -av ./migration/ i-0123456789abcdef0:/tmp/migration/

# Check that the on-call role may start SSH-type sessions (needed for scp and rsync)
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/oncall \
  --action-names ssm:StartSession \
  --resource-arns arn:aws:ssm:us-east-1::document/AWS-StartSSHSession
```

Plain shells and port forwards need no SSH key at all (see the commands
in [network security in the cloud](../../08-devops-and-deployment/devsecops-and-cloud-security/network-security-in-the-cloud.md#session-manager-instead-of-ssh));
SSH over Session Manager is for tools that speak SSH, and its session
contents are not logged.

### An EC2 Instance Connect Endpoint (Terraform, IAM, CLI)

```hcl
# access/eice.tf: SSH to private instances through an EC2 Instance Connect Endpoint (no bastion, no public IPs)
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

data "aws_subnet" "app_a" {
  vpc_id = data.aws_vpc.main.id
  tags   = { Name = "taskflow-app-us-east-1a" }
}

data "aws_security_group" "api" {
  vpc_id = data.aws_vpc.main.id
  name   = "taskflow-api"
}

resource "aws_security_group" "eice" {
  name        = "taskflow-eice"
  description = "EC2 Instance Connect Endpoint: SSH out to the API hosts only"
  vpc_id      = data.aws_vpc.main.id
}

resource "aws_vpc_security_group_egress_rule" "eice_to_api_ssh" {
  security_group_id            = aws_security_group.eice.id
  referenced_security_group_id = data.aws_security_group.api.id
  ip_protocol                  = "tcp"
  from_port                    = 22
  to_port                      = 22
}

resource "aws_vpc_security_group_ingress_rule" "api_ssh_from_eice" {
  security_group_id            = data.aws_security_group.api.id
  referenced_security_group_id = aws_security_group.eice.id
  ip_protocol                  = "tcp"
  from_port                    = 22
  to_port                      = 22
  description                  = "SSH only through the Instance Connect Endpoint"
}

# One endpoint per VPC (and per subnet) is allowed; it reaches every subnet the routes allow
resource "aws_ec2_instance_connect_endpoint" "main" {
  subnet_id          = data.aws_subnet.app_a.id
  security_group_ids = [aws_security_group.eice.id]
  preserve_client_ip = false # instances see the endpoint's private IP as the source
  tags               = { Name = "taskflow-eice" }
}

output "eice_id" {
  value = aws_ec2_instance_connect_endpoint.main.id
}
```

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TunnelToAppSubnetsOnSsh",
      "Effect": "Allow",
      "Action": "ec2-instance-connect:OpenTunnel",
      "Resource": "arn:aws:ec2:us-east-1:111122223333:instance-connect-endpoint/eice-0123456789abcdef0",
      "Condition": {
        "NumericEquals": { "ec2-instance-connect:remotePort": "22" },
        "IpAddress": { "ec2-instance-connect:privateIpAddress": "10.20.16.0/20" },
        "NumericLessThanEquals": { "ec2-instance-connect:maxTunnelDuration": "1800" }
      }
    },
    {
      "Sid": "PushOneTimeKeyAsEc2User",
      "Effect": "Allow",
      "Action": "ec2-instance-connect:SendSSHPublicKey",
      "Resource": "*",
      "Condition": { "StringEquals": { "ec2:osuser": "ec2-user" } }
    },
    {
      "Sid": "Describe",
      "Effect": "Allow",
      "Action": ["ec2:DescribeInstances", "ec2:DescribeInstanceConnectEndpoints"],
      "Resource": "*"
    }
  ]
}
```

```bash
# Connect: the CLI opens the tunnel, pushes a one-time key, and runs ssh
aws ec2-instance-connect ssh --instance-id i-0123456789abcdef0 \
  --connection-type eice --eice-options maxTunnelDuration=1800

# Or open a local tunnel and use any SSH client or tool
aws ec2-instance-connect open-tunnel --instance-id i-0123456789abcdef0 \
  --remote-port 22 --local-port 2222 --max-tunnel-duration 1800
ssh -p 2222 ec2-user@localhost
```

The policy allows tunnels only to port 22 in the app subnets of zone a
for at most 30 minutes; because that is shorter than the 3,600-second
default, every command must ask for a shorter tunnel
(`--eice-options maxTunnelDuration=1800` for `ssh`,
`--max-tunnel-duration` for `open-tunnel`). The Terraform
validates with Terraform 1.17.2 and AWS provider 6.74.0.

### Azure Bastion with the native client and Entra ID

```bash
# Requires the Standard or Premium SKU, the Azure CLI bastion and ssh extensions, and
# the AADSSHLoginForLinux extension plus a VM login role on the target VM
az extension add --name bastion
az extension add --name ssh

az network bastion ssh --name bas-taskflow --resource-group rg-taskflow-network \
  --target-resource-id <vm-resource-id> --auth-type AAD

# A local tunnel for other tools (database clients, scp)
az network bastion tunnel --name bas-taskflow --resource-group rg-taskflow-network \
  --target-resource-id <vm-resource-id> --resource-port 22 --port 2222
```

### Google Cloud IAP to a database port, with OS Login

```bash
# Turn on OS Login for the project and grant login and tunnel rights to a group
gcloud compute project-info add-metadata --metadata enable-oslogin=TRUE
gcloud projects add-iam-policy-binding <project-id> \
  --member=group:oncall@example.com --role=roles/compute.osLogin
gcloud projects add-iam-policy-binding <project-id> \
  --member=group:oncall@example.com --role=roles/iap.tunnelResourceAccessor

# A shell, and a tunnel from the laptop's port 27017 to a private MongoDB VM
gcloud compute ssh taskflow-db-1 --zone=us-central1-a --tunnel-through-iap
gcloud compute start-iap-tunnel taskflow-db-1 27017 \
  --local-host-port=localhost:27017 --zone=us-central1-a
```

The VM's firewall must allow the port from `35.235.240.0/20`, as in the
baseline policy in
[firewalls, security groups, and network ACLs](firewalls-security-groups-and-network-acls.md#google-cloud-rules-by-service-account-plus-a-baseline-policy-terraform).

### A self-run WireGuard gateway into the VPC

```ini
# /etc/wireguard/wg0.conf on the gateway VM (public subnet, UDP 51820 open in its security group)
[Interface]
Address = 10.250.0.1/24
ListenPort = 51820
PrivateKey = <gateway-private-key>
# Clients' packets leave as the gateway's own VPC address: no VPC route changes needed
PostUp = iptables -t nat -A POSTROUTING -s 10.250.0.0/24 -o ens5 -j MASQUERADE
PostDown = iptables -t nat -D POSTROUTING -s 10.250.0.0/24 -o ens5 -j MASQUERADE

[Peer]
# one engineer's laptop
PublicKey = <laptop-public-key>
AllowedIPs = 10.250.0.2/32
```

```ini
# wg0.conf on the laptop: only the VPC range goes through the tunnel (split tunnel)
[Interface]
Address = 10.250.0.2/32
PrivateKey = <laptop-private-key>
DNS = 10.20.0.2

[Peer]
PublicKey = <gateway-public-key>
Endpoint = vpn.example.com:51820
AllowedIPs = 10.20.0.0/16
PersistentKeepalive = 25
```

```bash
# On the gateway: keys, forwarding, and the service
umask 077 && wg genkey | tee /etc/wireguard/gateway.key | wg pubkey > /etc/wireguard/gateway.pub
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-wireguard.conf
sudo sysctl -p /etc/sysctl.d/99-wireguard.conf
sudo systemctl enable --now wg-quick@wg0
sudo wg show    # peers, latest handshakes, bytes transferred
```

`AllowedIPs` is both a routing table and an access list: on the gateway
it says which source address a peer may use, on the laptop which
destinations go through the tunnel. The client range `10.250.0.0/24`
comes from the address plan's VPN-client block, so it never overlaps a
VPC. If the
host firewall's forward policy is drop (as with `ufw`), allow forwarding
from `wg0` to the VPC interface too.

### Tailscale: a subnet router and an access policy

```bash
# On a small VM in the VPC: forward packets and advertise the VPC range to the tailnet
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-tailscale.conf
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --advertise-routes=10.20.0.0/16 --advertise-tags=tag:aws-prod-router
```

The policy below uses the long-standing `acls` syntax, which still
works; Tailscale now recommends the newer `grants` syntax for new
policies.

```json
{
  "groups": {
    "group:oncall": ["oncall-1@example.com", "oncall-2@example.com"]
  },
  "tagOwners": {
    "tag:aws-prod-router": ["group:oncall"]
  },
  "autoApprovers": {
    "routes": { "10.20.0.0/16": ["tag:aws-prod-router"] }
  },
  "acls": [
    {
      "action": "accept",
      "src": ["group:oncall"],
      "dst": ["10.20.16.0/20:22", "10.20.32.0/22:27017"]
    }
  ]
}
```

The subnet router masquerades traffic by default, so private hosts see
the router's VPC address and need no agent or route changes; the policy
admits the on-call group to SSH in the app subnets and MongoDB in the
data subnets, and nothing else.

### Cloudflare Tunnel for SSH, behind Access

```yaml
# /etc/cloudflared/config.yml: SSH on a private VM, published through an outbound-only tunnel
tunnel: <tunnel-uuid>
credentials-file: /etc/cloudflared/<tunnel-uuid>.json
ingress:
  - hostname: ssh-api-1.example.com
    service: ssh://localhost:22
  - service: http_status:404
```

```bash
# On the VM: create the tunnel, point a DNS name at it, run it as a service
cloudflared tunnel login
cloudflared tunnel create taskflow-admin
cloudflared tunnel route dns taskflow-admin ssh-api-1.example.com
sudo cloudflared service install

# On the laptop (~/.ssh/config): authenticate through Access, then SSH as usual
# Host ssh-api-1.example.com
#     ProxyCommand cloudflared access ssh --hostname %h
ssh deploy@ssh-api-1.example.com
```

The final `ingress` rule is a catch-all that returns 404 for any other
hostname. An Access application on `ssh-api-1.example.com` decides who
may connect (for example, the on-call group with MFA from managed
devices); without that policy, the hostname would be reachable by anyone
who can reach Cloudflare.

## Best practices

- Aim for no human access in normal operations: immutable deploys,
  centralized logs and metrics, and automation for routine tasks.
- Close inbound administrative ports on every server; prefer agents that
  dial out or identity-aware proxies.
- Tie every session to an individual identity with MFA through SSO; no
  shared keys, no shared accounts.
- Authorize narrowly: tags or groups per environment, specific ports,
  short maximum durations.
- Log every connection centrally (CloudTrail, Azure activity logs, Cloud
  Audit Logs, the vendor's logs) and record sessions where audits demand
  it.
- Prefer short-lived credentials (one-time keys, certificates, tokens)
  over long-lived SSH keys.
- Route admin tools through endpoints (for example `ssm` and
  `ssmmessages`) so access works without NAT or the internet.
- Treat VPNs and overlays as network access: pair them with per-host
  firewall rules and policies.
- Rehearse "break glass" access (console serial access, an emergency
  role) before you need it.

## In production

- **Session Manager cannot reach a new instance.**
  *Detect:* the instance is missing from Fleet Manager; `start-session`
  fails with a target-not-connected error. *Cause:* no instance profile
  allowing registration, no route to the `ssm` and `ssmmessages`
  endpoints, or an old agent that still needs `ec2messages`. *Fix:* attach
  the managed instance policy, add the endpoints, update the agent.
- **EIC Endpoint connections fail after a few people connect.**
  *Detect:* errors when opening new tunnels while others are active.
  *Cause:* the limit of 20 concurrent connections per endpoint (and only
  one endpoint per VPC). *Fix:* use Session Manager for fleet access and
  keep EIC Endpoint for occasional use.
- **A database dump over an EIC tunnel crawls or stops at one hour.**
  *Detect:* throughput collapses, or the tunnel closes at the duration
  limit. *Cause:* the endpoint throttles high-volume transfers and ends
  connections after at most 3,600 seconds. *Fix:* write the dump to
  object storage from inside the VPC and download it from there.
- **Azure Bastion native client commands fail.**
  *Detect:* `az network bastion ssh` reports that the feature is not
  supported. *Cause:* the Developer or Basic SKU. *Fix:* upgrade to
  Standard or Premium (downgrades are not possible).
- **IAP tunnels time out.**
  *Detect:* `start-iap-tunnel` reports a connection failure to the VM.
  *Cause:* no firewall rule allowing `35.235.240.0/20` on that port, or
  the user lacks `roles/iap.tunnelResourceAccessor`. *Fix:* add the rule
  and binding; `gcloud compute ssh --troubleshoot` checks the path.
- **A departed engineer could still connect for days.**
  *Detect:* an access review finds a key in `authorized_keys` on a
  bastion, or a WireGuard peer still configured. *Cause:* access based on
  long-lived keys instead of identity. *Fix:* remove it now, then move to
  SSO-backed tools or short-lived certificates so disabling the identity
  ends access everywhere.
- **The VPN works but everyone can reach every database port.**
  *Detect:* a review of security groups shows rules allowing the whole
  VPN client range. *Cause:* the VPN was treated as authorization.
  *Fix:* per-group rules (overlay ACLs, security groups by role), or
  move to per-application access.

## Important terminology

- **Bastion host (jump box):** a hardened server used only as a relay to
  private servers.
- **ProxyJump:** the SSH option that tunnels a session through a jump
  host end to end.
- **Identity-aware proxy:** a proxy that authorizes each connection by
  user identity and context before forwarding it.
- **Agent-based access:** an agent on the host that dials out to a broker,
  so no inbound port is needed.
- **Session Manager:** AWS Systems Manager's agent-based shell and
  tunnel service.
- **EC2 Instance Connect Endpoint:** AWS's identity-aware TCP proxy into a
  VPC.
- **Azure Bastion:** Azure's managed bastion, in four SKUs.
- **IAP TCP forwarding / OS Login:** Google Cloud's identity-aware tunnel
  and IAM-to-Linux account mapping.
- **WireGuard:** a minimal VPN protocol with public-key peers over UDP.
- **Overlay network (mesh VPN):** devices connected directly by encrypted
  tunnels under a central policy, such as Tailscale.
- **Subnet router:** a node that advertises a private range into an
  overlay network.
- **Short-lived certificate:** an SSH or TLS credential that expires
  within hours.
- **Session recording:** a stored replay or log of what happened in a
  session.

## Common mistakes and misconceptions

- Keeping a bastion "just in case" after moving to a managed tool.
- Assuming Session Manager logs everything; port forwards and SSH
  sessions are not logged.
- Using EC2 Instance Connect Endpoint for a whole operations team or for
  bulk transfers.
- Treating VPN membership as permission to reach everything.
- Copying one SSH key to every engineer and server.
- Forgetting egress: agent-based tools need outbound 443 to their
  endpoints.
- Picking Azure Bastion Developer or Basic and expecting native clients.
- Exposing a Cloudflare Tunnel hostname without an Access policy.

## Revision questions

1. Name the five properties an admin access path must provide and how a
   bastion host and Session Manager each provide them.
2. Explain why Session Manager needs no inbound security group rule, and
   which endpoints an instance in a subnet without NAT needs.
3. What does an EC2 Instance Connect Endpoint check, and what are its
   concurrency and duration limits?
4. Which Azure Bastion SKU do you need for native SSH clients, for session
   recording, and for a deployment without a public IP?
5. Scenario: twelve engineers, servers in AWS and Google Cloud, a home lab
   for testing, and no budget for per-hour gateways. What would you
   choose, and what is the runner-up?
6. Calculation: an EIC Endpoint policy sets `maxTunnelDuration` to 1,800
   seconds. A migration needs four hours of interactive work. How many
   times must the engineer reconnect at minimum, and what would you use
   instead? (Four hours is 14,400 seconds, which is 8 sessions of 1,800,
   so at least 7 reconnects; better a Session Manager session or a job
   that runs inside the VPC.)
7. Why does WireGuard's `AllowedIPs` act as both a route and an access
   list?
8. What changes for a company that grows past 100 employees while using
   Teleport Community Edition?

## Further learning

- [AWS Systems Manager Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html)
  and [SSH connections through Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-getting-started-enable-ssh-connections.html)
- [Amazon EC2: EC2 Instance Connect Endpoint](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect-with-ec2-instance-connect-endpoint.html)
- [Azure Bastion SKU comparison](https://learn.microsoft.com/en-us/azure/bastion/bastion-sku-comparison)
- [Google Cloud: Using IAP for TCP forwarding](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)
  and [OS Login](https://docs.cloud.google.com/compute/docs/oslogin)
- [WireGuard quick start](https://www.wireguard.com/quickstart/)
- [Tailscale: Subnet routers](https://tailscale.com/kb/1019/subnets)
- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)
- [AWS Verified Access](https://docs.aws.amazon.com/verified-access/latest/ug/what-is-verified-access.html)
- [Teleport documentation](https://goteleport.com/docs/)
- Next: [cloud networking interview questions and answers](interview-questions-and-answers.md). Back to the [cloud networking overview](../cloud-networking.md).
