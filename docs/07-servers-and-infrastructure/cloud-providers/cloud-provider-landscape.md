# Cloud Provider Landscape and Comparison

"The cloud" is several markets: hyperscalers with hundreds of services,
niche enterprise clouds, developer clouds and budget hosts, app
platforms, sovereign clouds, and GPU clouds. This lesson maps them with
dated market figures, explains billing, free tiers, support plans, and
lock-in, then compares AWS, Azure, and Google Cloud service by service
and says which to pick when.

Where each workload should run (VM, PaaS, containers, or functions) is
in
[choosing where to run software](../../08-devops-and-deployment/hosting-and-platforms/choosing-where-to-run-software.md);
cutting a bill is in
[cost optimization and cloud bills](../../08-devops-and-deployment/hosting-and-platforms/cost-optimization-and-cloud-bills.md).

## Why it matters

The provider you pick in the first month tends to stay for years. Your
identities, network, data, deployment pipelines, discounts, and the
team's skills all accumulate in one place, and moving terabytes or
rewriting code against another set of APIs is a project, not a setting.
Knowing the landscape lets you choose deliberately: a hyperscaler where
breadth or compliance matters, a developer cloud or budget host where a
simple stack and a small bill matter, and a niche provider only where it
is clearly better.

Most companies are also multi-cloud by accident (the website on one
platform, the API on a hyperscaler, data in a third service), so
reading a bill and translating "S3" into "Blob Storage" or "Cloud
Storage" are everyday skills.

## Real-world usage

- **The market keeps concentrating while growing.** Synergy Research
  Group's
  [Q3 2026 update](https://www.techinsights.com/node/61958) (30 October
  2026) puts enterprise spending on cloud infrastructure services at an
  estimated $167.7 billion for the quarter, up 55% in a year, with
  Amazon at 26%, Microsoft at 19%, and Google at 16%; it says
  AI-specific cloud services are now about a third of the market.
- **Multi-cloud by contract.** Snap's 2017 IPO filing showed a
  [five-year, $2 billion commitment to Google Cloud](https://techcrunch.com/2017/02/02/snap-commits-2-billion-over-5-years-for-google-cloud-infrastructure/)
  for most of its hosting, and an amendment added a $1 billion AWS
  commitment for redundant infrastructure: one primary cloud and a second
  for resilience and leverage.
- **Multi-cloud for capacity.** After its exclusive arrangement with
  Microsoft ended, OpenAI signed a
  [$38 billion, multi-year agreement with AWS](https://www.aboutamazon.com/news/aws/aws-open-ai-workloads-compute-infrastructure)
  (3 November 2025) for GPU capacity, while continuing on Azure and with
  other providers: at AI scale, the constraint is capacity, not features.
- **Sovereignty became a product.** AWS opened the
  [AWS European Sovereign Cloud](https://aws.amazon.com/blogs/aws/opening-the-aws-european-sovereign-cloud)
  in Brandenburg, Germany, in January 2026, a region operated
  independently of the other AWS regions; Microsoft completed its
  [EU Data Boundary](https://blogs.microsoft.com/on-the-issues/2025/02/26/microsoft-completes-landmark-eu-data-boundary-offering-enhanced-data-residency-and-transparency/)
  in February 2025.

**Popular tools and providers:** AWS, Microsoft Azure, Google Cloud,
Oracle Cloud, IBM Cloud, Alibaba Cloud, DigitalOcean, Akamai Cloud,
Hetzner, OVHcloud, Cloudflare, CoreWeave, and the native cost tools (AWS
Cost Explorer, Azure Cost Management, Google Cloud Billing reports).

## How it works

### Service models

| Model | You get | You still manage | AWS / Azure / Google Cloud examples |
|---|---|---|---|
| IaaS | VMs, disks, networks | OS, runtime, scaling, patches | EC2 / Virtual Machines / Compute Engine |
| CaaS | A place to run container images | Images, scaling settings (and nodes on Kubernetes) | ECS, EKS / Container Apps, AKS / Cloud Run, GKE |
| PaaS | A platform that builds and runs your code | Code, configuration, instance size | Elastic Beanstalk / App Service / App Engine |
| FaaS | Code run per event, billed per invocation | Handler code, memory, timeouts | Lambda / Azure Functions / Cloud Run functions |
| DBaaS | A managed database engine | Schema, indexes, queries, sizing | RDS / Azure SQL Database / Cloud SQL |
| SaaS | A finished application | Users, data, configuration | Amazon WorkMail / Microsoft 365 / Google Workspace |

Each step down the list moves more of the stack to the provider; data,
identities, and access rules always stay with you (the full grid is in
[choosing where to run software](../../08-devops-and-deployment/hosting-and-platforms/choosing-where-to-run-software.md)).
Google calls its version
[shared fate](https://docs.cloud.google.com/architecture/framework/security/shared-responsibility-shared-fate):
the provider also helps with secure defaults and blueprints.

### Provider families

![Diagram: eight cloud provider families in late 2026. Hyperscalers: AWS, Microsoft Azure, and Google Cloud, with hundreds of managed services, the most regions, and audits, picked for breadth, scale, enterprise deals, and compliance. Enterprise and regional clouds: Oracle Cloud, IBM Cloud, Alibaba Cloud, and Huawei Cloud, strong in a niche or home market. Developer clouds: DigitalOcean, Akamai Cloud (Linode), and Vultr, with simple VMs, Kubernetes, and databases and transfer included. Budget and bare-metal hosts: Hetzner, OVHcloud, Scaleway, and Leaseweb, with low cost per core and dedicated servers. Edge and app platforms: Cloudflare, Vercel, Netlify, Render, Fly.io, and Railway, with git-push deploys and almost no operations. Sovereign clouds: AWS European Sovereign Cloud, S3NS, Bleu, and STACKIT, operated in the EU under local legal control. GPU neoclouds: CoreWeave, Nebius, Lambda, and Crusoe, for AI training and inference. Private and hybrid: your own racks or colocation, AWS Outposts, and Azure Local. Teams mix families: a hyperscaler core, an app platform for the frontend, and a niche cloud where it wins.](cloud-provider-families.svg)

Hyperscalers design their own data centres, networks, and chips (AWS
Graviton, Microsoft Cobalt, Google Axion); breadth and compliance are the
product, complexity and metered extras the cost. Developer clouds,
budget hosts, and app platforms are covered in
[developer and budget clouds](developer-and-budget-clouds.md). Two
families need a note:

- **Sovereign clouds** are run by EU-controlled operators, sometimes on
  hyperscaler technology: S3NS (Thales, using Google Cloud technology)
  and Bleu (Orange and Capgemini, using Microsoft technology) both target
  France's SecNumCloud qualification; check each operator's current
  status before relying on it.
- **Government and China regions** are separate partitions with their
  own accounts and endpoints: AWS GovCloud (US) and Azure Government in
  the US, and in China AWS regions operated by local partners and Azure
  operated by 21Vianet.

### Market share, and why the numbers differ

![Diagram: grouped bar chart of worldwide cloud infrastructure services spending share from Synergy Research Group. Amazon (AWS) fell from 29 percent in Q3 2025 to 26 percent in Q3 2026, Microsoft (Azure) from 20 to 19 percent, Google Cloud rose from 13 to 16 percent, and all other providers together, including Oracle, Alibaba, and the neoclouds, rose from 38 to 39 percent, while the quarterly market grew 55 percent in a year, driven by AI.](cloud-market-share.svg)

| Source and period | AWS | Microsoft | Google | Market measured |
|---|---|---|---|---|
| [Synergy, Q3 2026](https://www.techinsights.com/node/61958) (30 Oct 2026) | 26% | 19% | 16% | IaaS, PaaS, and hosted private cloud: $167.7B in the quarter |
| [Synergy, Q3 2025](https://www.srgresearch.com/articles/cloud-market-growth-rate-rises-again-in-q3-biggest-ever-sequential-increase) (31 Oct 2025) | 29% | 20% | 13% | Same definition: $106.9B in the quarter |
| [Gartner, IaaS 2024](https://www.gartner.com/en/newsroom/press-releases/2025-08-06-gartner-says-worldwide-iaas-public-cloud-services-market-grew-22-point-5-percent-in-2024) (6 Aug 2025) | 37.7% | 23.9% | 9.0% | IaaS only, full year: $171.8B; Alibaba 7.2%, Huawei 4.1% |

Analysts disagree because Gartner counts only IaaS while Synergy adds
PaaS and hosted private cloud, and because Microsoft does not report
Azure as its own segment. Remember the trend: AWS leads but is losing
share, Microsoft is steady, Google is gaining, and AI drives the growth.

### How cloud billing works

Every provider bills the same way underneath: resources emit **usage
records**, the billing system multiplies quantity by the **SKU price**
for that region (with volume tiers), applies **discounts** and
**credits**, and issues an invoice per billing account. What differs is
the vocabulary and the hierarchy:

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Who pays | Management account of an organization (consolidated billing) | Billing account; billing profile and invoice section (Microsoft Customer Agreement) | Cloud Billing account |
| What is billed | Member accounts | Subscriptions | Projects linked to the billing account |
| Cost labels | Tags (activated as cost allocation tags) | Tags | Labels |
| Native tools | Cost Explorer, Budgets, Data Exports | Cost Management, budgets, exports | Billing reports, budgets, export to BigQuery |

What you are billed for falls into a handful of meters:

- **Time:** VM, container, and database hours, billed per second on the
  big three (Linux EC2 and Compute Engine with a one-minute minimum).
- **Provisioned capacity:** GB-months of disk, provisioned IOPS,
  reserved throughput (Cosmos DB request units).
- **Requests and operations:** per million function invocations, API
  calls, or storage operations.
- **Data transfer:** inbound is free; outbound to the internet is billed
  per GB after a small free allowance; traffic between regions is
  billed. Between zones of one region, AWS and Google Cloud charge per GB
  while Azure
  [stopped charging in 2024](https://www.infoq.com/news/2024/06/azure-az-transfer-fees/).
- **Licences and support:** Windows Server and SQL Server licences in the
  hourly price (unless you bring your own), and paid support plans.

**Purchase options, cheaper to more expensive per hour:** spot capacity
(reclaimable at short notice) < three-year commitments < one-year
commitments < Google's automatic sustained use discounts < on-demand.
AWS states Savings Plans save up to 72%.

Budgets **alert but do not stop spending** unless you automate an
action, and compute is often a minority of the bill once NAT gateways,
load balancers, public IPv4 addresses, logs, and egress are added.

### Free tiers (checked November 2026)

| Provider | Trial | Always free (examples) | Watch out for |
|---|---|---|---|
| [AWS](https://aws.amazon.com/free/) | Up to $200 credits; the free plan lasts 6 months or until credits run out | 30+ services within monthly limits | The free plan closes at the end |
| [Azure](https://azure.microsoft.com/en-us/pricing/purchase-options/azure-account) | $200 credit for 30 days | Popular services free for 12 months (new customers), 65+ always-free | Move to pay-as-you-go within 30 days to keep them |
| [Google Cloud](https://docs.cloud.google.com/free/docs/free-cloud-features) | $300 credit for 90 days | One `e2-micro` VM and 5 GB-months of Cloud Storage in US regions, 2 million Cloud Run requests | Workloads stop when the trial ends unless you upgrade |
| [Oracle Cloud](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm) | $300 credit | Two AMD micro VMs, Arm capacity of 2 OCPUs and 12 GB, 200 GB block storage, 10 TB egress a month | Idle Always Free instances may be reclaimed |
| Cloudflare | None needed | Workers (100,000 requests a day), R2 with no egress fees | Workers are not a full Node.js server |

### Support plans

| Provider | Free tier | Paid tiers (late 2026) | How paid support is billed |
|---|---|---|---|
| [AWS](https://docs.aws.amazon.com/awssupport/latest/user/aws-support-plans.html) | Basic | Business Support+, Enterprise Support, Unified Operations; Developer, Business, and Enterprise On-Ramp end on 1 January 2027 | Monthly minimum per account or a share of usage, whichever is higher |
| [Azure](https://azure.microsoft.com/en-us/support/plans/) | Basic | Developer, Standard, Professional Direct, Unified | Flat monthly fees for the first three; Unified is negotiated |
| [Google Cloud](https://cloud.google.com/support) | Basic | Standard, Enhanced, Premium | Minimum or a percentage of monthly spend; Premium through sales |

Without a paid plan you cannot open technical support cases on any of
the three, only billing and account questions, so put a production system on
at least the first production-grade tier (Business Support+, Standard on
Azure, Enhanced on Google Cloud).

### Lock-in and the multi-cloud reality

Lock-in has layers, from cheap to expensive to undo: container images,
infrastructure code, managed data APIs (DynamoDB, Cosmos DB, Firestore),
identity and permissions, commitments, data volume, and people's skills.
Leaving got cheaper. Google, AWS, and Microsoft all waived internet
egress fees for customers moving their data out (from early 2024), and
the EU Data Act bans switching charges, including egress fees for
switching, from 12 January 2027; until then they may only cover the
provider's direct costs.

Multi-cloud in practice means **different workloads on different
clouds** (analytics on BigQuery, the core on AWS, identity on Entra ID),
or a second cloud for capacity or negotiating leverage, as in the Snap
and OpenAI examples. Running **one application active-active across two
clouds** is rare, because every managed service, IAM model, and network
must be duplicated and kept in sync. Hybrid products bring cloud APIs to
your own hardware: Azure Arc and Azure Local, AWS Outposts, and Google
Distributed Cloud.

### AWS, Azure, and Google Cloud compared

#### What each provider is

**AWS:** the oldest and largest public cloud (EC2 and S3 launched in
2006), with the broadest catalogue, the most regions, and the largest
pool of engineers who know it. You manage accounts, IAM, networks, and
the services you pick; AWS manages everything below. Typical use: startups and
enterprises that want the default choice and the deepest ecosystem. AWS
has its own subject: [AWS](../aws.md).

**Microsoft Azure:** Microsoft's cloud, tightly integrated with
Microsoft Entra ID (the identity system behind Microsoft 365), Windows
Server, SQL Server, .NET, and enterprise licensing, all managed through
one API (Azure Resource Manager). Typical use: organisations already
standardised on Microsoft, hybrid estates, and access to OpenAI models
through Microsoft Foundry. See
[Microsoft Azure core services](microsoft-azure-core-services.md).

**Google Cloud:** the cloud built on Google's own infrastructure and
global network, strong in data and analytics (BigQuery), Kubernetes
(GKE), serverless containers (Cloud Run), and AI (Gemini models, TPUs).
One external Application Load Balancer can serve the whole world from a
single anycast IP. Typical use: data-heavy
products, Kubernetes-first teams, and AI workloads. See
[Google Cloud core services](google-cloud-core-services.md).

**Oracle Cloud Infrastructure (OCI):** Oracle's cloud, the natural home
for Oracle Database (Exadata, Autonomous AI Database), with low egress
prices, the most generous always-free tier, and Oracle Database also
offered inside AWS, Azure, and Google Cloud data centres (Oracle
Database@AWS, @Azure, @Google Cloud). Typical use: Oracle-centric
enterprises and large GPU contracts.

#### Concepts that differ

| Concept | AWS | Azure | Google Cloud |
|---|---|---|---|
| Isolation and billing unit | Account | Subscription (resources also in resource groups) | Project |
| Grouping above it | Organization, organizational units | Management groups (up to six levels) | Organization, folders |
| Guardrails | Service control policies | Azure Policy | Organization Policy |
| Identity for people | IAM Identity Center, federated | Microsoft Entra ID | Cloud Identity or Google Workspace, Workforce Identity Federation |
| Identity for workloads | IAM roles | Managed identities | Service accounts |
| Private network scope | Regional VPC; subnet per AZ | Regional VNet; subnets span zones | Global VPC; regional subnets |
| Zone names | Per-account mapping (use AZ IDs to compare) | Logical zones 1, 2, 3 mapped per subscription | Fixed names such as `europe-west1-b` |
| Native IaC | CloudFormation, CDK | Bicep, ARM templates | Infrastructure Manager (Terraform) |

Subnet and peering differences matter when you design networks; they are
covered in [cloud networking](../cloud-networking.md).

#### Most-used services mapped

| Job | AWS | Azure | Google Cloud | Oracle Cloud |
|---|---|---|---|---|
| Virtual machines | [EC2](../aws/compute-on-aws.md) | Virtual Machines | Compute Engine | Compute |
| VM autoscaling group | EC2 Auto Scaling | Virtual Machine Scale Sets | Managed instance groups | Instance pools |
| Web app PaaS | Elastic Beanstalk | App Service | App Engine | — |
| Serverless containers | ECS on Fargate (ECS Express Mode) | Container Apps | Cloud Run | Container Instances |
| Kubernetes | EKS | AKS | GKE | Kubernetes Engine (OKE) |
| Functions | [Lambda](../aws/compute-on-aws.md) | Azure Functions | Cloud Run functions | Functions |
| Container registry | ECR | Container Registry | Artifact Registry | Container Registry |
| Object storage | [S3](../aws/amazon-s3-in-depth.md) | Blob Storage | Cloud Storage | Object Storage |
| Block storage | EBS | Managed Disks | Persistent Disk, Hyperdisk | Block Volume |
| File shares | EFS, FSx | Azure Files, Azure NetApp Files | Filestore | File Storage |
| Relational database | [RDS, Aurora](../aws/aws-global-infrastructure-and-core-services.md) | Azure SQL Database, Azure Database for PostgreSQL and MySQL | Cloud SQL, AlloyDB | Base Database, MySQL HeatWave |
| Global distributed SQL | Aurora DSQL | — | Spanner | — |
| NoSQL key-value and document | DynamoDB | Cosmos DB | Firestore, Bigtable | NoSQL Database |
| MongoDB-compatible | DocumentDB | Azure DocumentDB | Firestore with MongoDB compatibility | Database API for MongoDB |
| In-memory cache | ElastiCache (Valkey) | Azure Managed Redis | Memorystore (Valkey) | OCI Cache |
| Data warehouse | Redshift | Microsoft Fabric (and Synapse) | BigQuery | Autonomous AI Lakehouse |
| Queue | SQS | Service Bus queues, Queue Storage | Cloud Tasks, Pub/Sub | Queue |
| Pub/sub and events | SNS, EventBridge | Service Bus topics, Event Grid | Pub/Sub, Eventarc | Notifications, Events |
| Event streaming | Kinesis, MSK | Event Hubs | Pub/Sub, Managed Service for Apache Kafka | Streaming |
| Workflows | Step Functions | Logic Apps, Durable Functions | Workflows | — |
| Private network | VPC | Virtual Network | VPC | Virtual Cloud Network |
| Load balancing | ALB, NLB | Application Gateway, Load Balancer | Cloud Load Balancing | Load Balancer |
| CDN and global entry | CloudFront | Front Door | Cloud CDN, Media CDN | — |
| DNS | Route 53 | Azure DNS | Cloud DNS | DNS |
| WAF and DDoS | AWS WAF, Shield | Front Door WAF, DDoS Protection | Cloud Armor | Web Application Firewall |
| Secrets and keys | Secrets Manager, KMS | Key Vault | Secret Manager, Cloud KMS | Vault |
| Monitoring and logs | CloudWatch, X-Ray | Azure Monitor, Application Insights | Cloud Monitoring, Cloud Logging, Cloud Trace | Monitoring, Logging |
| Audit trail | CloudTrail | Activity log | Cloud Audit Logs | Audit |
| CI/CD | CodePipeline, CodeBuild | Azure Pipelines, GitHub Actions | Cloud Build, Cloud Deploy | DevOps |
| Static sites | S3 + CloudFront, Amplify Hosting | Static Web Apps | Firebase Hosting | — |
| Transactional email | SES | Communication Services Email | — (use a third party) | Email Delivery |
| Generative AI platform | Bedrock | Microsoft Foundry | Gemini Enterprise Agent Platform (formerly Vertex AI) | Generative AI |
| Cost tools | Cost Explorer, Budgets | Cost Management | Billing reports, budgets | Cost Analysis, Budgets |

"—" means no direct first-party equivalent. Recent renames to watch:
Vertex AI became the Gemini Enterprise Agent Platform (April 2026), Azure
AI Foundry became Microsoft Foundry (November 2025), Azure Cosmos DB for
MongoDB (vCore) became Azure DocumentDB, and Google's Container Registry
was shut down in favour of Artifact Registry (2025).

#### Pricing-model differences, in words

- **Discounts for steady use:** Google applies **sustained use
  discounts** automatically (up to 30%) on older series such as N1, N2,
  N2D, and C2, but not on E2 or the newest series; AWS and Azure give
  nothing without a commitment.
- **Commitments:** AWS Savings Plans commit to a dollar amount per hour
  across instance families and even Fargate and Lambda; Azure has
  reservations (specific size and region) and a compute savings plan;
  Google has resource-based committed use discounts (vCPUs and memory in
  a region) and spend-based Flex CUDs, which since January 2026 apply as
  lower prices rather than credits.
- **Licences:** Azure Hybrid Benefit lets you reuse existing Windows
  Server and SQL Server licences, often the deciding cost factor for
  Microsoft-heavy estates.
- **Network:** all three charge for internet egress; Google sells a
  cheaper Standard network tier next to its Premium global backbone, and
  Azure has a similar routing preference. Azure does not charge between
  zones; AWS and Google do.

#### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| AWS | Hyperscaler, broadest catalogue | Accounts, IAM, VPCs, services | Any scale | Per second/request/GB; Savings Plans, Spot | Credits + 30+ always-free | Widest catalogue and regions, largest hiring pool, mature Lambda and S3 | Overlapping services, complex IAM, NAT and cross-AZ charges | Medium to high |
| Azure | Hyperscaler, Microsoft-integrated | Subscriptions, RBAC, VNets, services | Any scale | Same shape; reservations, Hybrid Benefit | $200 credit + 12 months + always-free | Entra ID, Windows and SQL Server licensing, hybrid (Arc), OpenAI models | Service sprawl, frequent renames, capacity limits in busy regions | Medium to high |
| Google Cloud | Hyperscaler, data and Kubernetes strength | Projects, IAM, VPCs, services | Any scale | Same shape; automatic SUDs, CUDs | $300 credit + always-free | BigQuery, GKE, Cloud Run, global anycast LB, AI and TPUs | Smaller catalogue and partner ecosystem, fewer regions | Medium |
| Oracle Cloud | Enterprise cloud, Oracle Database home | Compartments, IAM, VCNs | Large | Per hour/GB; low egress | Large always-free | Oracle Database, low egress, multicloud database offers | Smaller ecosystem for web workloads | Medium (high for Oracle DB) |
| Developer clouds | DigitalOcean, Akamai, Vultr | VMs or managed basics | Moderate | Flat monthly with transfer | Credits for new users | Simplicity, predictable bills | Fewer services and regions | Low |
| App platforms | Render, Fly.io, Vercel, Cloudflare | Code and config | Automatic | Per instance or usage | Often a free plan | Speed, no ops | Price per unit, platform limits | Low to medium |

## When to use and when not to use

Pick a **hyperscaler** for many managed services, specific regions,
enterprise contracts, compliance, or large scale; a **developer cloud,
budget host, or app platform** for a simple stack, a small team, and a
predictable bill; a **niche provider** (Oracle, sovereign, GPU) only
where it is clearly best. Avoid true multi-cloud for one application
unless a regulator demands it, and new work on retiring products.

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | A developer cloud or app platform, or the free tiers of Cloudflare and Google Cloud | Oracle Cloud's always-free tier | Little to manage, small or zero bill; hyperscaler extras (NAT, IPv4) cost more than the VM |
| Early startup | The hyperscaler the founders know, using its serverless containers and a managed database | A developer cloud plus an app platform | Startup credit programmes, room to grow, hiring pool |
| Steady high traffic | AWS, Azure, or Google Cloud with commitments | Budget hosts or owned hardware for the steady base | Commitments cut 50-70%; a budget host wins only if you can run servers |
| Spiky traffic | Any hyperscaler's functions or scale-to-zero containers (Lambda, Cloud Run, Container Apps) | Cloudflare Workers | Pay for bursts, not idle capacity |
| Global audience | Google Cloud (global anycast load balancer) or AWS with CloudFront | Cloudflare in front of any provider | Edge caching and one global entry point matter more than the origin cloud |
| Compliance-heavy | AWS, Azure, or Google Cloud under their HIPAA BAAs and audit reports ([AWS](https://aws.amazon.com/compliance/hipaa-compliance/), [Azure](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-hipaa-us), [Google Cloud](https://cloud.google.com/security/compliance/hipaa)); a sovereign cloud for EU rules | Oracle Cloud | Contracts, certifications, and audit logging are mature; use only covered services |
| Heavy egress or large files | Oracle Cloud, Cloudflare R2, or budget hosts with large included transfer | A hyperscaler behind a CDN with committed pricing | Hyperscaler egress per GB is the highest in the market |
| Team with no ops people | An app platform or a hyperscaler's most managed services (App Service, Cloud Run, ECS Express Mode) | A developer cloud's App Platform | Nobody patches servers or runs clusters |

![Diagram: decision tree for choosing a primary cloud. If the team is small, the stack simple, and the lowest bill matters most, use a developer or budget cloud or an app platform. Otherwise, if the company already runs on one cloud with a contract and skills, stay on it. Otherwise, if the company is Microsoft-centric with Entra ID, Windows, SQL Server, and .NET, choose Azure. Otherwise, if Oracle Database is at the core or egress is very heavy, choose Oracle Cloud or Oracle Database inside another cloud. Otherwise, if analytics, Kubernetes, or Gemini models are at the core, choose Google Cloud. Otherwise the default is AWS for the widest catalogue, most regions, and most engineers. On every branch, confirm the region, compliance needs, and that each managed service exists there.](choosing-a-cloud-decision-tree.svg)

**Cheaper to more expensive, per vCPU of steady compute:** budget hosts
and bare metal (Hetzner, OVHcloud) < developer clouds and Oracle Cloud <
hyperscalers with three-year commitments < hyperscalers on demand < app
platforms (you pay for the convenience). **Per GB of egress:** Cloudflare
R2 (none) and Oracle's 10 TB monthly allowance < budget and developer
clouds with pooled allowances < hyperscalers. Budget hosts raised prices
sharply in 2026 as memory costs rose, so re-check before relying on the
ranking (see [developer and budget clouds](developer-and-budget-clouds.md)).

## Practical examples

### A weighted provider scorecard

Feature lists overlap; what differs is how well each provider fits your
team. Score each criterion 1 to 5 together, weight what matters for this
product, and keep the file with the decision record:

```js
// scripts/provider-scorecard.mjs: weighted scoring of cloud providers for one product
// Scores are your team's own 1-5 judgements; weights say what matters for this product.
const weights = {
  servicesWeNeed: 0.25,  // every managed service on the shortlist exists in our region
  teamSkills: 0.2,       // people who have run it in production
  identityFit: 0.15,     // works with the identity system we already use
  complianceRegion: 0.15,// region, certifications, contract terms (for example a BAA)
  costAtOurShape: 0.15,  // relative cost for our traffic shape, including egress
  exitCost: 0.1,         // how hard it is to leave (higher score = easier)
};

const providers = {
  AWS:            { servicesWeNeed: 5, teamSkills: 4, identityFit: 3, complianceRegion: 5, costAtOurShape: 3, exitCost: 3 },
  Azure:          { servicesWeNeed: 4, teamSkills: 2, identityFit: 5, complianceRegion: 5, costAtOurShape: 3, exitCost: 3 },
  "Google Cloud": { servicesWeNeed: 4, teamSkills: 3, identityFit: 3, complianceRegion: 5, costAtOurShape: 4, exitCost: 4 },
  DigitalOcean:   { servicesWeNeed: 3, teamSkills: 4, identityFit: 2, complianceRegion: 2, costAtOurShape: 5, exitCost: 5 },
};

const totalWeight = Object.values(weights).reduce((a, b) => a + b, 0);
if (Math.abs(totalWeight - 1) > 1e-9) throw new Error(`weights sum to ${totalWeight}, not 1`);

function score(ratings) {
  return Object.entries(weights).reduce((sum, [criterion, w]) => {
    const r = ratings[criterion];
    if (!(r >= 1 && r <= 5)) throw new Error(`missing or invalid rating for ${criterion}`);
    return sum + w * r;
  }, 0);
}

const ranked = Object.entries(providers)
  .map(([name, ratings]) => ({ name, score: score(ratings) }))
  .sort((a, b) => b.score - a.score);

for (const { name, score: s } of ranked) {
  console.log(`${name.padEnd(13)} ${s.toFixed(2)} / 5  (${Math.round((s / 5) * 100)}%)`);
}
```

```text
$ node scripts/provider-scorecard.mjs
AWS           4.00 / 5  (80%)
Google Cloud  3.80 / 5  (76%)
Azure         3.65 / 5  (73%)
DigitalOcean  3.40 / 5  (68%)
```

Change one weight (a healthcare product raises `complianceRegion`, a
Microsoft shop rates `identityFit` 5 for Azure) and the order changes,
which is the point: the scorecard records *why* you chose.

### Sustained use discount, worked

Google's sustained use discount is incremental. For an N1 VM (maximum
30%), each quarter of the month is billed at a lower share of the
on-demand price: the first 25% at 100%, the next 25% at 80%, then 60%,
then 40%.

```text
VM running the whole month:   (100 + 80 + 60 + 40) / 4 = 70% of on-demand  -> 30% off
VM running half the month:    (100 + 80) / 2          = 90% of the hours used -> 10% off
VM running 20% of the month:  100%                     -> no discount
```

No action or commitment is needed, which is why short-lived test VMs get
nothing and always-on servers get the full discount.

## Best practices

- Decide on one primary provider per product, write down why
  (scorecard, constraints), and revisit only when a constraint changes.
- Separate environments into separate accounts, subscriptions, or
  projects from the first day; it is the cleanest boundary for
  permissions and billing.
- Put a budget alert and a cost-anomaly alert on every billing scope
  before the first deployment (AWS Budgets, an Azure
  [budget in Bicep](microsoft-azure-core-services.md#a-subscription-budget-in-bicep),
  a Google Cloud
  [billing budget](google-cloud-core-services.md#a-project-from-zero-with-gcloud)).
- Tag or label every resource with `app`, `env`, and `team`; Google
  labels must be lowercase, so use lowercase everywhere.
- Prefer portable building blocks where they are cheap (container
  images, PostgreSQL or MongoDB, Terraform or OpenTofu) and accept
  lock-in deliberately where a managed service saves real work.
- Buy a production-grade support plan before you need it.
- Track deprecation and retirement pages for every service you use.

## In production

- **A trial account stops working mid-demo.**
  *Detect:* resources unreachable, a console banner about an ended
  trial. *Cause:* the free plan or trial reached its credit or time
  limit. *Fix:* upgrade to a paid account before launch; Google allows
  recovery within 30 days of trial end by upgrading.
- **The bill grows with no traffic growth.**
  *Detect:* cost reports by service show NAT, public IPv4, logging, or
  inter-zone transfer rising. *Cause:* metered extras, not compute.
  *Fix:* filter the bill by usage type, add private endpoints, set log
  retention, and re-check cross-zone chatter.
- **A region cannot create the VM size you need.**
  *Detect:* allocation or "quota exceeded" errors. *Cause:* regional
  quotas or capacity limits, common for GPUs and busy Azure regions.
  *Fix:* request quota increases early, allow alternative sizes and
  zones, or reserve capacity.
- **A service you rely on is announced for retirement.**
  *Detect:* retirement emails, Azure Advisor or Service Health notices,
  deprecation pages. *Cause:* product lifecycle (for example Azure Cache
  for Redis, Front Door classic, Google Deployment Manager). *Fix:*
  plan the migration to the named replacement with the dates in the
  notice; keep infrastructure as code so the move is mechanical.
- **Cost reports cannot split spend by team.**
  *Detect:* a large "untagged" share. *Cause:* tags missing or, on AWS,
  not activated for cost allocation. *Fix:* enforce tags with policy and
  activate cost allocation tags.

## Important terminology

- **Hyperscaler:** a provider operating at global scale with its own
  data centres, network, and hundreds of services (AWS, Azure, Google
  Cloud).
- **Neocloud:** a provider specialised in renting GPU capacity for AI.
- **Sovereign cloud:** a cloud operated under the legal control of a
  region (usually the EU), with local staff and data residency.
- **SKU:** a priced unit in a provider's catalogue, such as one vCPU-hour
  of a machine series in one region.
- **Sustained use discount (SUD):** Google's automatic discount for VMs
  that run most of the month.
- **Committed use discount (CUD), Savings Plan, reservation:** lower
  prices for a one- or three-year commitment.
- **Egress:** data leaving the provider's network, billed per GB.
- **Data gravity:** the tendency of applications to stay where their
  data is, because moving data is slow and costly.

## Common mistakes and misconceptions

- Choosing a provider from a feature checklist when skills, identity,
  and contracts decide most of the cost.
- Quoting one market-share number without the source, period, and
  definition.
- Believing a budget caps spending, or that a free tier is free
  production hosting.
- Assuming the same service name means the same behaviour (an AWS VPC
  is regional, a Google VPC is global).
- Planning "multi-cloud for resilience" for one application without
  pricing the duplicated operations.

## Revision questions

1. Name four provider families beyond the hyperscalers and one situation
   in which each is the best choice.
2. Why do Synergy and Gartner report different market shares for the
   same providers?
3. Map these AWS services to Azure and Google Cloud: EC2, Lambda, S3,
   DynamoDB, CloudFront, Route 53, Secrets Manager.
4. What is the isolation and billing unit on each of AWS, Azure, and
   Google Cloud, and what sits above it?
5. A Google Cloud N1 VM runs for the first 75% of the month. With the
   incremental sustained use discount (100%, 80%, 60%, 40% per quarter
   of the month), what do you pay relative to on-demand for the hours
   used? (Answer: (100 + 80 + 60) / 3 = 80%, a 20% discount.)
6. What changed for cloud egress fees with the EU Data Act, and from
   when?
7. Which support tier would you buy for a production API on each of the
   big three, and why does it matter during an incident?
8. A Microsoft-centric company with SQL Server and Entra ID asks which
   cloud to use for a new customer portal. What do you recommend, and
   what would change your answer?

## Further learning

- [Synergy Research Group (TechInsights): cloud market updates](https://www.techinsights.com/node/61958)
- [Google Cloud: compare AWS and Azure services to Google Cloud](https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)
- [Microsoft: Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/)
- [Google Cloud: sustained use discounts](https://docs.cloud.google.com/compute/docs/sustained-use-discounts)
- [AWS: What are Savings Plans?](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)
- [AWS shared responsibility model](https://aws.amazon.com/compliance/shared-responsibility-model/)
- Next: [microsoft azure core services](microsoft-azure-core-services.md). Back to the [cloud providers overview](../cloud-providers.md).
