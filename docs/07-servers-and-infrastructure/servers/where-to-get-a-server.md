# Where to Get a Server

You can get a server in many shapes: a slice of a shared web host, a
managed WordPress plan, a VPS, a cloud instance, a rented dedicated
machine, or your own hardware in a colocation facility. Each step along
that ladder gives you more control and more work. This lesson maps the
ladder, explains what each provider actually sells (AWS, Azure, Google
Cloud, Oracle Cloud, DigitalOcean, Akamai Cloud, Vultr, Hetzner,
OVHcloud, Scaleway, and bare-metal hosts), how instance families,
x86 vs Arm, and purchase models (on-demand, commitments, spot) shape the
bill, where GPU servers fit, and how to choose the operating system that
runs on whatever you buy.

Platforms, serverless containers, and functions, where you never see the
server, are compared in
[choosing where to run software](../../08-devops-and-deployment/hosting-and-platforms/choosing-where-to-run-software.md)
and [running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md);
commitment and spot strategy in depth is in
[cost optimization and cloud bills](../../08-devops-and-deployment/hosting-and-platforms/cost-optimization-and-cloud-bills.md).
Costs here are relative only: what you are billed for and which options
are cheaper or more expensive, and why.

## Why it matters

The provider decides much more than the price of a vCPU. It decides
whether egress is included or metered, which managed services sit next
to your VM, which regions and compliance contracts exist, how long
support takes to answer, and whether the product will still exist in
five years. The purchase model can change the same server's cost
several-fold, and the operating system decides how long you get security
patches before a forced migration.

Choosing too far up the ladder (a hyperscaler with a dozen metered
extras for a brochure site) wastes money; choosing too far down (a
budget VPS for a regulated product, or a single dedicated server with
no one to replace its disks) creates risk.

## Real-world usage

- **Ahrefs: colocation over cloud.**
  [How Ahrefs saved US$400M in 3 years by not going to the cloud](https://tech.ahrefs.com/how-ahrefs-saved-us-400m-in-3-years-by-not-going-to-the-cloud-8939dd930af8)
  (March 2023) describes about 850 of its own servers in a rented
  colocation data center in Singapore and estimates that one comparable
  EC2 instance cost as much as 11.3 of its colocated servers: "If we used
  a cloud-only approach, our infrastructure costs would be 10+ times
  higher." Large, steady, storage-heavy fleets with their own operations
  team are where owning hardware wins.
- **Equinix Metal: bare metal products can disappear.** Equinix's
  [Metal documentation](https://docs.equinix.com/metal/) states that
  "Equinix Metal was sunset on June 30, 2026", after customers were given
  end-of-sale and end-of-life notice. Keep servers reproducible from code
  so a provider exit is a migration, not a rebuild.
- **Amazon Linux 2 reached end of support.** The
  [Amazon Linux 2 FAQ](https://aws.amazon.com/amazon-linux-2/faqs/) says
  "Amazon Linux 2 reached its end of support on 2026-06-30"; fleets still
  on it stopped receiving standard security updates. The OS is part of
  the purchase decision, with its own expiry date.
- **Spot capacity is a different product.** Google's
  [Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot)
  offer "up to 91% discounts" with a preemption notice of 0 seconds by
  default (120 seconds optional), followed by a best-effort shutdown
  period of up to 30 seconds, and Azure evicts Spot VMs "with 30
  seconds' notice"
  ([Azure Spot VMs](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)):
  the same machine at a fraction of the price, for work that can be
  interrupted.

**Popular tools and providers:** Amazon EC2 and Lightsail, Azure Virtual
Machines, Google Compute Engine, Oracle Cloud Infrastructure, DigitalOcean,
Akamai Cloud (Linode), Vultr, Hetzner, OVHcloud, Scaleway, cPanel and
Plesk, managed WordPress hosts, and Terraform or each provider's CLI.

## How it works

### The hosting ladder

![Diagram: six rungs. Shared hosting: you manage site files, plugins and content; the provider runs the OS, web server, PHP, database and a cPanel or Plesk panel; fits brochure sites and small WordPress. Managed WordPress: you manage content, theme and plugins; the provider handles WordPress updates, caching, CDN and backups. VPS: you have root and manage the OS, web stack and security; the provider runs hardware, hypervisor and network. Cloud instance: you manage OS, app, scaling and backups; the provider adds APIs and managed services around the VM. Dedicated server: you manage the whole machine, OS and RAID; the provider swaps hardware and supplies power and network. Colocation: you own servers, network gear and spares; the provider supplies space, power, cooling and security. Control and operations work grow to the right; entry price is lowest on the left, cost per unit of steady compute usually lowest toward the right at scale. Managed hosting at any rung means the provider also patches, monitors and backs up.](hosting-ladder.svg)

- **Shared hosting.** Hundreds of customers' sites on one server, each
  confined to its own account. A control panel (cPanel or Plesk, both now
  owned by WebPros) manages domains, email, PHP versions, databases, and
  one-click installers. No root, noisy neighbors, PHP and MySQL only in
  practice; the cheapest way to put a WordPress or brochure site online.
- **Managed WordPress.** The host runs and tunes WordPress itself:
  updates, caching, a CDN, staging copies, backups, and malware scanning.
  More expensive than shared hosting, far less work than a VPS.
- **VPS (virtual private server).** A VM with root access at a fixed
  monthly price, usually with bandwidth included. **Unmanaged** means you
  patch and secure it; **managed** means the provider (or a managed
  service provider) also patches, monitors, and backs it up, at a higher
  price.
- **Cloud instance.** A VM in a hyperscaler or developer cloud, created
  by API in seconds, billed by the second or hour, and surrounded by
  managed databases, load balancers, queues, and identity. You pay
  separately for disks, IP addresses, and data transfer out.
- **Dedicated server and bare metal.** A whole physical machine rented
  monthly (or hourly from cloud bare-metal offerings): no neighbors, no
  hypervisor, all cores and disks yours, and hardware failures handled by
  the provider's technicians on your ticket.
- **Colocation and on-premises.** Your own hardware in someone else's
  building (or your own): the lowest unit cost for large steady fleets,
  but capital, lead times, spares, and people (see the data center
  section of [server hardware and sizing](server-hardware-and-sizing.md)).

### What each provider sells

- **AWS: Amazon EC2 and Lightsail.** EC2 has hundreds of instance types
  on the Nitro system (x86 and Graviton), billed per second for Linux,
  with EBS disks, public IPv4 addresses, and egress billed separately.
  Lightsail bundles a VM, disk, IPv4, and a transfer allowance into a
  flat monthly price. Pick AWS for breadth of services, regions, and
  compliance programs.
- **Microsoft Azure Virtual Machines.** Hyper-V-based VMs (Intel, AMD,
  and Cobalt Arm), deep integration with Entra ID, Windows Server
  licensing benefits for existing Microsoft customers, and Azure Boost
  networking on newer sizes.
- **Google Compute Engine.** KVM-based VMs with live migration during
  host maintenance, custom machine types (choose vCPUs and memory),
  automatic sustained use discounts on older series, and Axion Arm
  machine types.
- **Oracle Cloud Infrastructure (OCI).** Flexible shapes priced per OCPU
  and GB of memory, Ampere Arm shapes, and a generous Always Free tier:
  Arm capacity equivalent to 2 OCPUs and 12 GB of memory, two small AMD
  VMs, and 10 TB of outbound data per month
  ([Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)).
- **DigitalOcean Droplets.** Simple VMs with included transfer: Basic
  (shared vCPU) and dedicated-vCPU General Purpose, CPU-, Memory-, and
  Storage-Optimized Droplets, plus GPU Droplets, managed databases,
  Spaces object storage, and App Platform.
- **Akamai Cloud (Linode).** Shared and dedicated CPU, high-memory, and
  GPU plans with included transfer, backed by Akamai's CDN and security
  network.
- **Vultr.** Shared and dedicated "optimized" cloud compute, bare metal,
  and cloud GPUs in many cities worldwide.
- **Hetzner.** Very low-priced cloud servers (shared and dedicated vCPU,
  x86 and Arm) in Germany, Finland, the US, and Singapore, plus dedicated
  root servers and a server auction of used machines in its German and
  Finnish data centers. Fewer managed services, and a reputation for
  value rather than breadth.
- **OVHcloud.** A European provider with VPS, OpenStack-based Public
  Cloud instances, and a large range of dedicated bare-metal servers,
  including low-cost "Eco" lines.
- **Scaleway.** A French provider with Instances, Elastic Metal
  (on-demand bare metal), Dedibox dedicated servers, and Apple silicon
  Macs as a service.
- **Bare metal elsewhere.** Hyperscalers offer bare-metal instance types
  (`.metal` on EC2, bare metal shapes on OCI, C3 bare metal on Google);
  specialists such as Latitude.sh and phoenixNAP sell bare metal by the
  hour or month.

### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| Shared hosting | An account on a shared server with cPanel or Plesk | Site files and apps | Upgrade the plan | Flat monthly | Rare | Cheapest, no ops | No root, neighbors, PHP-centric | Low |
| Managed WordPress | A tuned WordPress platform | Content and plugins | Plan tiers | Flat monthly by sites or visits | No | Speed, updates, backups done | WordPress only | Low to medium |
| Hyperscaler VM (EC2, Azure, GCE) | API-driven VMs in a large cloud | OS up | Autoscaling groups | Per second or hour, plus disks, IPv4, egress | Credits or a small always-free VM | Services, regions, compliance, commitments | Metered extras, egress fees, complexity | Medium (around the VM) |
| Oracle Cloud | Hyperscaler with flexible shapes | OS up | Instance pools | Per OCPU and GB-hour | Yes: Arm Always Free | Generous free tier and egress allowance | Smaller ecosystem | Medium |
| Developer clouds (DigitalOcean, Akamai, Vultr) | Simple VMs plus core managed services | OS up | Manual or basic autoscaling | Flat monthly caps with included transfer | Trial credits | Simple, predictable, bandwidth included | Fewer services and regions | Low |
| Budget clouds (Hetzner, OVHcloud, Scaleway) | Low-cost VMs and dedicated servers | OS up | Manual, API | Hourly with a monthly cap; dedicated monthly | Rare | Lowest price per vCPU and per TB | Fewer regions, services, compliance options | Low |
| Dedicated or bare metal | A whole physical machine | Everything above the hardware | Order more machines | Monthly (or hourly bare metal) | No | All cores, no neighbors, no hypervisor | Provisioning time, failures are yours to route around | Low |
| Colocation | Your hardware in a provider's facility | Everything, including hardware | Buy and rack | Rack space, power, cross-connects, plus capital | No | Lowest unit cost at scale | Capital, staff, lead times | Low (you own it) |

### Instance families across providers

| Family | AWS | Azure | Google Cloud | Use it for |
|---|---|---|---|---|
| General purpose | M (`m8g`, `m8i`, `m9g`) | D (`Dsv6`, `Dpsv6`, `Dpsv7`) | N4, N4A, C4A `standard`, E2 | Web and API servers, most apps |
| Compute optimized | C (`c8g`, `c8i`) | F (`Fasv7`) | C4, C4A `highcpu`, H-series | CPU-bound services, encoding, batch |
| Memory optimized | R, X, U (`r8g`, `x8g`) | E, M (`Esv6`, `Epsv7`) | `highmem` types, M-series, X4 | Caches, in-memory analytics, big databases |
| Storage optimized | I, D (`i8g`) | L (`Lsv4`) | Z3 | Self-managed databases and search on local NVMe |
| Accelerated | G, P, Inf, Trn | NC, ND, NV | A3, A4, G2 | Inference, training, rendering, video |
| Burstable | T (`t4g`, `t9g`) | B (`Bsv2`, `Bpsv2`) | E2 shared-core | Mostly idle, spiky workloads |

Arm options: AWS Graviton (`g` in the name), Azure Cobalt (`p` in the
size), Google Axion (`C4A`, `N4A`), Ampere on Oracle and Hetzner.
Providers price Arm below comparable x86 per vCPU and claim better
price-performance; measure your own CPU time per request on both (see
[server hardware and sizing](server-hardware-and-sizing.md)).

### Purchase models

| Model | AWS | Azure | Google Cloud | Trade-off |
|---|---|---|---|---|
| On-demand | On-Demand | Pay-as-you-go | On-demand | Most expensive per hour; no commitment |
| Automatic discount | None | None | Sustained use discounts on N1, N2, N2D, C2, M1, M2 | Free money on older series only |
| Commitment | Savings Plans, Reserved Instances | Reservations, savings plan for compute | Committed use discounts (resource- or spend-based) | Cheaper for 1 or 3 years; you pay even if idle |
| Spare capacity | Spot (two-minute interruption notice) | Spot (30 seconds' notice) | Spot (0 or 120 seconds' notice) | Cheapest; can vanish at any time |
| Isolation | Dedicated Instances and Hosts | Dedicated Host | Sole-tenant nodes | Premium for compliance or per-socket licenses |
| Guaranteed capacity | On-Demand Capacity Reservations | Capacity reservations | Reservations | Billed whether used or not |

Budget and developer clouds mostly bill hourly up to a monthly cap and
include a transfer allowance, which matters more than the vCPU price for
traffic-heavy servers: hyperscaler egress is metered per GB, while
budget providers include terabytes. Roughly cheaper to more expensive
for one steady VM of the same size: budget clouds and rented dedicated
servers; developer clouds; a hyperscaler instance on a 3-year
commitment; on a 1-year commitment; on-demand; on a dedicated host.
Spot capacity can undercut all of them, but it is not steady capacity.

### GPU servers, briefly

GPU capacity comes from the hyperscalers (EC2 `g6`, `p5`, `p6` families,
Azure NC and ND, Google A3, A4, and G2), from developer and budget clouds
(DigitalOcean GPU Droplets, Vultr Cloud GPU, Akamai, Hetzner GPU servers,
OVHcloud, Scaleway), and from GPU-specialist clouds. GPU instances cost
many times a CPU server of the same size and are often capacity
constrained, so reservations and spot matter even more. Size them by GPU
memory, as described in
[GPU capacity and scaling](../../06-ai-and-machine-learning/deployment-cost-and-performance/gpu-capacity-and-scaling.md).

### Choosing the server operating system

| OS | Family and packages | Support (as of November 2026) | Cost | Best for |
|---|---|---|---|---|
| Ubuntu 26.04 LTS (and 24.04) | Debian family; `apt`, snaps | 5 years standard; 10 with Ubuntu Pro (ESM); 15 with the Legacy add-on (26.04: May 2031, 2036, 2041) | Free; Pro is a paid subscription, free for personal use on a few machines | The default for cloud servers and most tutorials |
| Debian 13 "trixie" | `apt` | Security support to August 2028, LTS to June 2030 | Free, community | Lean, conservative servers and container base images |
| Red Hat Enterprise Linux 10 | Built from CentOS Stream; `dnf`, RPM, SELinux enforcing | 10-year life cycle (maintenance to 2035), paid extensions | Subscription; free developer subscription for individuals | Enterprise and certified vendor software, compliance |
| Rocky Linux 10, AlmaLinux 10 | RHEL-compatible rebuilds; `dnf` | Follow RHEL 10, to 2035 | Free | RHEL compatibility without a subscription |
| Amazon Linux 2023 | Fedora-based; `dnf` with versioned repositories | Standard to June 2027, maintenance to June 2029; Amazon Linux 2 ended June 2026 | Free on AWS | AWS-only fleets, tight AWS integration |
| Windows Server 2025 | Windows; Windows Update, PowerShell | Mainstream to November 2029, extended to November 2034 | Per-core licence, included in cloud VM prices (so Windows VMs cost more) | .NET Framework, IIS, Active Directory, Windows-only software |
| Container OSes: Bottlerocket, Flatcar, Talos Linux, Fedora CoreOS, Container-Optimized OS, Azure Linux | Image-based, minimal, no package manager or no shell | Rolling, tied to the platform | Free | Kubernetes and ECS nodes only |

![Diagram: a timeline from 2019 to 2038 with standard support in dark bars and extended phases in light bars, and November 2026 marked. Ubuntu 22.04 to 2027 then Pro to 2032; Ubuntu 24.04 to 2029 then 2034; Ubuntu 26.04 to 2031 then 2036. Debian 12 security to June 2026 and LTS to 2028; Debian 13 to 2028 and LTS to 2030. RHEL 8 full support to 2024 and maintenance to 2029; RHEL 9 to 2027 and 2032; RHEL 10 with Rocky and Alma 10 to 2030 and 2035. Amazon Linux 2023 standard to 2027 and maintenance to 2029. Windows Server 2019 mainstream to 2024 and extended to 2029; 2022 to October 2026 and 2031; 2025 to 2029 and 2034.](os-support-lifecycles.svg)

How they differ underneath, in short: Ubuntu and Debian share `apt` and
`.deb` packages; RHEL, Rocky, AlmaLinux, and Amazon Linux share `dnf`
and RPM; SUSE Linux Enterprise uses `zypper`. Container-optimized OSes
(Bottlerocket from AWS, Flatcar Container Linux, a CNCF project, Talos
Linux, managed entirely through an API
with no SSH or shell) update by swapping a whole read-only image, which
removes configuration drift but also the ability to install anything.
The day-to-day administration of Ubuntu is in
[Linux server operations](../../08-devops-and-deployment/linux-server-operations.md),
and OS concepts in
[Operating Systems and Linux](../../09-operating-systems-and-linux/index.md).

OS verdicts:

- **Most web apps and side projects:** Ubuntu 26.04 LTS; runner-up
  Debian 13, for a leaner base with fewer moving parts.
- **AWS-only fleets:** Ubuntu LTS or Amazon Linux 2023; move anything
  still on Amazon Linux 2 now.
- **Enterprise, certified software, or audits that name an OS:** RHEL 10;
  runner-up Ubuntu Pro, which adds FIPS-certified modules and hardening
  tooling.
- **RHEL compatibility without a subscription:** Rocky Linux or
  AlmaLinux 10.
- **Kubernetes nodes:** the platform default (Bottlerocket or Amazon
  Linux 2023 on EKS, Container-Optimized OS on GKE, Azure Linux or
  Ubuntu on AKS); Talos or Flatcar for clusters you run yourself.
- **Windows-only software:** Windows Server 2025, preferably Server Core
  (no desktop) to shrink the patch surface.

## When to use and when not to use

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | A budget VPS (Hetzner Cloud, DigitalOcean) or Oracle's Always Free Arm | Lightsail | Lowest fixed price, bandwidth included, nothing metered to surprise you |
| Early startup | A hyperscaler VM or container service with credits, or a developer cloud | Managed platform (see 08 hosting) | Managed databases and growth room without migrating later |
| Steady high traffic | Hyperscaler instances on commitments, or dedicated servers | Colocation at very large scale | Steady load is where commitments and owned hardware pay off |
| Spiky traffic | Hyperscaler autoscaling groups with on-demand plus spot | Budget VMs sized for the peak | Pay for the spike only; spot for retryable work |
| Global audience | A hyperscaler in two or three regions plus a CDN | Vultr or DigitalOcean regions near users | Region choice and private backbones; cache at the edge |
| Compliance-heavy (healthcare) | AWS, Azure, or Google Cloud under their BAA, using eligible services only ([AWS](https://aws.amazon.com/compliance/hipaa-compliance/), [Azure](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-hipaa-us), [Google Cloud](https://cloud.google.com/security/compliance/hipaa)) | Oracle Cloud, after checking its compliance offerings | Contracts, audit reports, and controls exist; a BAA alone does not make you compliant |
| Heavy egress, large files | Budget or dedicated servers with included transfer; object storage plus a CDN for files | Oracle Cloud (large free egress allowance) | Metered hyperscaler egress dominates bills for traffic-heavy servers |
| Team with no ops people | Managed WordPress, shared hosting, or a platform (no server at all) | A managed VPS | Patching, backups, and monitoring done for you |

![Diagram: a decision tree. 1, is it just a WordPress or brochure site? Yes: managed WordPress or shared hosting. No: 2, does it need a whole OS? No: a platform or serverless containers. Yes: 3, does it need many managed services, regions, or a compliance contract such as a HIPAA BAA? Yes: a hyperscaler VM such as EC2, Azure VMs or Compute Engine, with Oracle for Arm. No: 4, is the load steady and heavy or the egress large, with people who can run hardware? Yes: dedicated or bare metal from Hetzner, OVHcloud or Scaleway, or colocation. No: a developer or budget VPS from DigitalOcean, Akamai, Vultr, Hetzner Cloud or Lightsail. Then pick the purchase model: on-demand to start, commitments for the steady baseline, spot for retryable work.](server-buying-decision-tree.svg)

Do not buy a dedicated server without monitoring and a plan for disk
failures, a hyperscaler without budgets and alerts, or spot capacity for
the only copy of anything.

## Practical examples

### The same Ubuntu 26.04 Arm server on three clouds

All three use the same `cloud-init.yaml` (a baseline like the one in
[setting up a production server](../../08-devops-and-deployment/linux-server-operations/setting-up-a-production-server.md)).

```bash
# AWS: Graviton c8g.large, latest Ubuntu 26.04 AMI resolved from Canonical's public SSM parameter
aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/canonical/ubuntu/server/26.04/stable/current/arm64/hvm/ebs-gp3/ami-id \
  --instance-type c8g.large \
  --key-name ops \
  --subnet-id subnet-0123456789abcdef0 \
  --security-group-ids sg-0123456789abcdef0 \
  --metadata-options HttpTokens=required \
  --user-data file://cloud-init.yaml \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=taskflow-api-1}]'

# Azure: Cobalt 100 D2ps_v6 in zone 1, Canonical's Ubuntu 26.04 Arm image
az vm create \
  --resource-group rg-taskflow \
  --name taskflow-api-1 \
  --image Canonical:ubuntu-26_04-lts:server-arm64:latest \
  --size Standard_D2ps_v6 \
  --zone 1 \
  --admin-username ops \
  --ssh-key-values ~/.ssh/id_ed25519.pub \
  --custom-data cloud-init.yaml

# Google Cloud: Axion c4a-standard-2 (C4A boots from Hyperdisk)
gcloud compute instances create taskflow-api-1 \
  --zone=us-central1-a \
  --machine-type=c4a-standard-2 \
  --image-family=ubuntu-2604-lts-arm64 \
  --image-project=ubuntu-os-cloud \
  --boot-disk-type=hyperdisk-balanced \
  --metadata-from-file=user-data=cloud-init.yaml
```

The same servers as interruptible capacity add one or two flags each:

```bash
aws ec2 run-instances ... --instance-market-options 'MarketType=spot'
az vm create ... --priority Spot --eviction-policy Delete --max-price -1
gcloud compute instances create ... --provisioning-model=SPOT --instance-termination-action=DELETE
```

`--max-price -1` on Azure means "never evict for price, only for
capacity, and never pay more than the regular price".

### The same server as code

```hcl
# infra/api-server.tf: an Ubuntu 26.04 server on Graviton; set use_spot = true for interruptible copies
terraform {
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

variable "use_spot" {
  type    = bool
  default = false
}

# Canonical publishes the current Ubuntu AMI IDs as public SSM parameters
data "aws_ssm_parameter" "ubuntu_2604_arm64" {
  name = "/aws/service/canonical/ubuntu/server/26.04/stable/current/arm64/hvm/ebs-gp3/ami-id"
}

resource "aws_instance" "api" {
  ami           = data.aws_ssm_parameter.ubuntu_2604_arm64.value
  instance_type = "c8g.large"
  user_data     = file("${path.module}/cloud-init.yaml")

  dynamic "instance_market_options" {
    for_each = var.use_spot ? [1] : []
    content {
      market_type = "spot"
      spot_options {
        spot_instance_type             = "one-time"
        instance_interruption_behavior = "terminate"
      }
    }
  }

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  root_block_device {
    volume_type = "gp3"
    volume_size = 20
  }

  tags = {
    Name = "taskflow-api-1"
  }
}

output "instance_id" {
  value = aws_instance.api.id
}
```

`terraform validate` passes with AWS provider 6.x. Because the AMI comes
from a parameter, every new apply picks up Canonical's latest patched
image; pin the AMI ID instead if you need identical rebuilds. For fleets,
put spot and on-demand capacity in one Auto Scaling group with a mixed
instances policy (see
[autoscaling server fleets](../../08-devops-and-deployment/load-balancing-and-multi-server/autoscaling-server-fleets.md)).

### Check the OS and its support status

```bash
# os-support.sh: which OS is this, and how long is it supported? (read-only)
. /etc/os-release && echo "$PRETTY_NAME"
uname -r                                     # running kernel
if command -v pro >/dev/null; then pro status; fi                 # Ubuntu: Pro and ESM services
if command -v dnf >/dev/null; then sudo dnf check-release-update; fi  # Amazon Linux 2023: newer release?
cat /etc/debian_version 2>/dev/null          # Debian point release
```

## Best practices

- Start from the hard constraints (whole OS or not, compliance contract,
  egress volume, regions), then the team you have, then price.
- Compare total cost: compute plus disks, IP addresses, egress, backups,
  support, and people, not the vCPU price alone.
- Begin on-demand, measure for a few weeks, then commit only to the
  steady baseline; use spot for stateless, retryable work.
- Keep servers reproducible (cloud-init, images, Terraform), so changing
  provider or recovering from a provider exit is routine.
- Prefer an LTS OS with at least three years of support left, and put the
  end-of-support date in your calendar.
- On dedicated servers, use RAID or replicated storage, monitor disks,
  and keep a second machine or a tested restore.
- On hyperscalers, set budgets and anomaly alerts from day one.

## In production

- **The bill is several times the VM price.**
  *Detect:* the cost explorer shows data transfer, IPv4 addresses, NAT,
  and disks as large lines. *Cause:* metered extras around the VM.
  *Fix:* serve files from object storage and a CDN, remove idle IPs and
  disks, or move traffic-heavy servers to a provider with included
  transfer.
- **Spot instances vanish during a batch run and the job restarts from
  zero.** *Detect:* interruption notices in instance metadata or
  scheduled events; jobs without checkpoints. *Cause:* spare capacity was
  reclaimed. *Fix:* checkpoint work, diversify across instance types and
  zones, and keep on-demand capacity for the critical part.
- **A dedicated server's disk fails at night.**
  *Detect:* RAID degraded alerts or I/O errors in `journalctl -k`.
  *Cause:* hardware failure, which is yours to handle on bare metal.
  *Fix:* replace the disk via the provider's support ticket, rebuild the
  array, and keep a replica or backups on another machine.
- **Security scanners flag the OS as end of life.**
  *Detect:* `/etc/os-release` shows Amazon Linux 2, Ubuntu 20.04 without
  Pro, or Debian 11 after its LTS. *Cause:* the release's support ended.
  *Fix:* rebuild on a supported release from code; buy extended support
  only as a bridge.
- **A launch fails with "insufficient capacity" in one zone.**
  *Detect:* `InsufficientInstanceCapacity` or a zonal resource
  exhaustion error. *Cause:* the instance type is sold out in that zone.
  *Fix:* allow several instance types and zones, or reserve capacity for
  critical launches.

## Important terminology

- **Shared hosting:** many customers' sites on one server, managed with a
  control panel.
- **VPS:** a virtual machine with root access sold at a fixed price.
- **Managed vs unmanaged hosting:** whether the provider also patches,
  monitors, and backs up the server.
- **Dedicated server / bare metal:** a whole physical machine rented to
  one customer.
- **Colocation:** renting space, power, and cooling for your own servers.
- **Instance family:** a group of instance types with the same CPU and
  memory ratio.
- **On-demand:** pay per second or hour with no commitment.
- **Savings Plan, reservation, committed use discount:** a lower price
  for a 1- or 3-year commitment.
- **Spot capacity:** spare capacity sold at a discount that the provider
  can reclaim.
- **Egress:** data sent out of the provider's network, often metered.
- **LTS:** a long-term support OS release.
- **End of life:** the date a release stops receiving security fixes.

## Common mistakes and misconceptions

- Comparing providers on vCPU price and ignoring egress, IPv4, and disk
  charges.
- Assuming budget providers are always cheaper: for a workload that
  needs managed databases, queues, and IAM, building them yourself costs
  more.
- Buying a 3-year commitment before measuring steady usage.
- Running the only copy of a database on spot capacity.
- Picking an OS release with a year of support left and forgetting it.
- Treating "managed hosting" as backups you never test.
- Believing a BAA or certification makes your application compliant.

## Revision questions

1. Place shared hosting, managed WordPress, VPS, cloud instance,
   dedicated server, and colocation on the ladder, and say what you manage
   on each.
2. What is the difference between managed and unmanaged hosting?
3. Why can a budget provider be far cheaper than a hyperscaler for a
   traffic-heavy server, and when is it not the right choice?
4. Compare the interruption notice for spot capacity on AWS, Azure, and
   Google Cloud.
5. A service runs 10 instances all day and peaks at 25 for two hours.
   What would you commit to, and how would you buy the rest? (Commit to
   about 10; run the peak on-demand, plus spot for retryable work.)
6. Which OS would you choose for a new Node.js API on AWS, and why?
   What happened to Amazon Linux 2 in June 2026?
7. When does colocation beat the cloud, according to Ahrefs' numbers, and
   what does it require?
8. What do the letters in `Standard_D2ps_v6` and `c8g.large` tell you?

## Further learning

- [Amazon EC2 purchasing options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html)
- [Azure Spot Virtual Machines](https://learn.microsoft.com/en-us/azure/virtual-machines/spot-vms)
- [Compute Engine Spot VMs](https://docs.cloud.google.com/compute/docs/instances/spot)
- [Compute Engine sustained use discounts](https://docs.cloud.google.com/compute/docs/sustained-use-discounts)
- [Oracle Cloud Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
- [Ubuntu release cycle](https://ubuntu.com/about/release-cycle)
- [Debian LTS](https://wiki.debian.org/LTS)
- [Amazon Linux 2023 release cadence](https://docs.aws.amazon.com/linux/al2023/ug/release-cadence.html)
- [Windows Server 2025 lifecycle](https://learn.microsoft.com/en-us/lifecycle/products/windows-server-2025)
- Next: [hosting a server at home](hosting-a-server-at-home.md). Back to the [servers overview](../servers.md).
