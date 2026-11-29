# Cloud Providers Interview Questions and Answers

These questions review the cloud provider landscape and the comparison
of AWS, Azure, and Google Cloud, Microsoft Azure core services, Google
Cloud core services, developer and budget clouds, backend as a service,
where to run databases, caches, queues and search, organizing accounts,
environments and resources, and multi-tenant SaaS infrastructure. Try
answering each one before reading the answer.

## Cloud provider landscape and comparison

### 1. What are IaaS, PaaS, FaaS, and SaaS? Give an example of each.

IaaS rents VMs, disks, and networks that you operate (Compute Engine,
Azure Virtual Machines). PaaS builds and runs your code while you manage
code and configuration (App Service, App Engine). FaaS runs a handler per
event and bills per invocation (Azure Functions, Cloud Run functions).
SaaS is a finished application (Microsoft 365, Google Workspace). Each
step moves more of the stack to the provider; data, identities, and
access rules always remain yours.

### 2. What is the shared responsibility model, and what does Google mean by "shared fate"?

The provider secures the cloud itself (data centres, hardware,
hypervisor, network) and the customer secures what they put in it
(configuration, identities, data, code); the line moves with the service
model. Google argues that this split "stops short" of good outcomes and
calls its approach shared fate: the provider also helps with secure
defaults, blueprints, and guidance.

### 3. What are the main families of cloud providers?

Hyperscalers (AWS, Azure, Google Cloud) with hundreds of services;
enterprise and regional clouds (Oracle, IBM, Alibaba, Huawei) strong in
a niche or home market; developer clouds (DigitalOcean, Akamai Cloud,
Vultr); budget and bare-metal hosts (Hetzner, OVHcloud, Scaleway); edge
and app platforms (Cloudflare, Vercel, Render, Fly.io); sovereign clouds
(AWS European Sovereign Cloud, S3NS, Bleu, STACKIT); GPU neoclouds
(CoreWeave, Nebius); and private or hybrid setups (Outposts, Azure Local).

### 4. Who leads the cloud market in late 2026, and why do analysts' numbers differ?

Synergy Research Group's Q3 2026 figures put Amazon at 26%, Microsoft at
19%, and Google at 16% of a $167.7 billion quarter that grew 55% in a
year. Gartner's IaaS-only ranking for 2024 had Amazon at 37.7%. The
numbers differ because Gartner counts only IaaS while Synergy adds PaaS
and hosted private cloud, and because Microsoft does not report Azure as
a separate segment. The stable trend: AWS leads but loses share, Google
gains, AI drives growth.

### 5. How is a cloud bill calculated?

Resources emit usage records (VM-seconds, GB-months, requests, GB
transferred). The billing system multiplies each quantity by the SKU
price for that region, with volume tiers, then applies discounts
(commitments, sustained use) and credits, adds tax, and invoices the
billing account. Tags or labels split the bill by team. Budgets alert on
spend but never stop it unless you automate an action.

### 6. Rank the purchase options from cheapest to most expensive per hour.

Spot capacity (reclaimable at short notice) < three-year commitments
(Savings Plans, reservations, committed use discounts) < one-year
commitments < Google's automatic sustained use discounts < on-demand.
Commit only to the steady floor of usage; keep peaks on demand or Spot.
AWS states Savings Plans save up to 72%.

### 7. How do the big three charge for traffic between zones and to the internet?

Inbound traffic is free everywhere. Internet egress is billed per GB
after a small allowance on all three. Between zones in one region, AWS
and Google Cloud charge per GB, while Azure stopped charging in 2024.
Google also sells a cheaper Standard network tier that uses the public
internet for more of the path than its Premium backbone.

### 8. Compare the free tiers of AWS, Azure, Google Cloud, and Oracle Cloud.

AWS: up to $200 in credits, a free plan for six months, and 30+
always-free services. Azure: $200 credit for 30 days, popular services
free for 12 months, and 65+ always-free services. Google Cloud: $300 for
90 days plus a Free Tier (one `e2-micro` VM and 5 GB-months of Cloud
Storage in US regions, 2 million Cloud Run requests). Oracle: a $300
trial plus the largest Always Free tier (Arm capacity of 2 OCPUs and 12
GB, 10 TB egress a month).

### 9. Why buy a paid support plan, and what changed on AWS?

Basic support on all three covers billing and account questions, not
technical cases, so production needs a paid tier. AWS now sells Business
Support+, Enterprise Support, and Unified Operations; Developer,
Business, and Enterprise On-Ramp end on 1 January 2027. Azure sells
Developer, Standard, Professional Direct, and Unified; Google sells
Standard, Enhanced, and Premium.

### 10. What creates lock-in, and how has leaving become cheaper?

From cheap to expensive to undo: container images, infrastructure code,
managed data APIs (DynamoDB, Cosmos DB, Firestore), identity and
permissions, commitments, data volume, and skills. All three hyperscalers
waived egress fees for customers moving data out from 2024, and the EU
Data Act bans switching charges, including egress for switching, from 12
January 2027.

### 11. What does multi-cloud usually mean in practice?

Different workloads on different clouds (analytics on BigQuery, the core
on AWS, identity on Entra ID), or a second cloud for capacity or
leverage, as with Snap's AWS commitment beside Google Cloud or OpenAI's
AWS deal beside Azure. Running one application active-active across two
clouds is rare because every service, IAM model, and network must be
duplicated.

### 12. Compare the account hierarchy and network scope on AWS, Azure, and Google Cloud.

AWS: accounts grouped in an organization with organizational units and
service control policies; a regional VPC with a subnet per AZ. Azure: an
Entra tenant, management groups, subscriptions, and resource groups,
governed by Azure Policy; a regional VNet whose subnets span zones.
Google Cloud: organization, folders, and projects with Organization
Policy; a global VPC with regional subnets.

### 13. Map EC2, Lambda, S3, DynamoDB, CloudFront, Route 53, and Secrets Manager to Azure and Google Cloud.

Azure: Virtual Machines, Functions, Blob Storage, Cosmos DB, Front Door,
Azure DNS, Key Vault. Google Cloud: Compute Engine, Cloud Run functions,
Cloud Storage, Firestore (or Bigtable), Cloud CDN on the global load
balancer, Cloud DNS, Secret Manager.

### 14. When would you choose Oracle Cloud?

When Oracle Database is central (Exadata, Autonomous AI Database, or
Oracle Database@AWS, @Azure, @Google Cloud for running it inside another
cloud), when egress volume is very high (10 TB a month is included), or
for its large Always Free tier for learning. It has a smaller ecosystem
for general web workloads.

### 15. How do you choose a primary cloud for a new product?

Check hard constraints first (regions, compliance contracts, required
managed services), then the company's existing contracts, identity
system, and skills, which usually decide: stay on the existing cloud;
Azure for Microsoft-centric companies; Oracle for Oracle Database;
Google Cloud for analytics, Kubernetes, or Gemini; AWS as the default.
A small, simple, cost-driven product may not need a hyperscaler at all.
Record the decision with a weighted scorecard.

## Microsoft Azure core services

### 16. What is a Microsoft Entra tenant, and how does it relate to subscriptions?

A tenant is one Entra ID directory: users, groups, app registrations,
and managed identities. Every Azure subscription trusts exactly one
tenant for authentication, so the tenant decides who can sign in; role
assignments inside the subscription decide what they may do.

### 17. What are management groups, subscriptions, and resource groups for?

Management groups organise subscriptions (up to six levels below the
root) so policies and roles apply to many at once. A subscription is the
billing, quota, and isolation boundary, usually one per environment. A
resource group holds resources with a shared lifecycle; every resource
is in exactly one, and deleting the group deletes its contents.

### 18. What does Azure Resource Manager check on every request?

It authenticates the caller with an Entra token, checks Azure RBAC role
assignments at the target scope or any parent, evaluates Azure Policy
(which can deny, audit, or modify), and honours resource locks
(`CanNotDelete`, `ReadOnly`). Only then does the resource provider, such
as `Microsoft.App`, act, and the activity log records it.

### 19. What are managed identities, and when do you use system-assigned or user-assigned?

Entra identities attached to Azure resources that get tokens
automatically, with no secrets. A system-assigned identity is created
and deleted with its resource; a user-assigned identity is a separate
resource that can be shared and prepared in advance, for example so its
role assignments exist before a Container App first starts.

### 20. How does a GitHub Actions pipeline deploy to Azure without a stored secret?

With workload identity federation: an Entra app registration or
user-assigned identity trusts GitHub's OIDC issuer for a specific
repository and branch, the workflow presents its OIDC token, and Entra
returns a short-lived access token. No client secret is stored in
GitHub.

### 21. When do you choose App Service, Container Apps, AKS, or Functions?

App Service for a web app or API from code with little ops. Container
Apps for containerised APIs and workers that scale on HTTP or queue
length, including to zero. AKS when you run many services and have
Kubernetes skills. Functions (Flex Consumption) for event-driven glue:
webhooks, timers, queue messages.

### 22. What is Blob Storage used for, and what are its tiers and redundancy options?

Object storage for uploads, media, backups, logs, static websites, and a
data lake (with a hierarchical namespace as Data Lake Storage). Access
tiers are Hot, Cool, Cold, and Archive; redundancy ranges from LRS (one
data centre) and ZRS (three zones) to GRS and GZRS (copied to the paired
region).

### 23. Compare Azure SQL Database, Azure Database for PostgreSQL, Cosmos DB, and Azure DocumentDB.

Azure SQL Database is managed SQL Server (serverless, Hyperscale, a free
offer). Azure Database for PostgreSQL flexible server is managed
PostgreSQL for most new relational apps. Cosmos DB is globally
distributed NoSQL billed in request units with five consistency levels.
Azure DocumentDB (formerly Cosmos DB for MongoDB vCore) is the
MongoDB-compatible choice for apps using MongoDB drivers.

### 24. Front Door, Application Gateway, Load Balancer, or Traffic Manager?

Front Door is a global anycast layer 7 entry with CDN and WAF.
Application Gateway is a regional layer 7 load balancer with optional
WAF. Load Balancer is regional layer 4 for TCP and UDP. Traffic Manager
routes by DNS, so it can fail over any protocol between regions but
never sees the traffic itself.

### 25. What is Key Vault, and what changed with API version 2026-02-01?

Key Vault stores secrets, keys, and certificates, read by apps through
managed identities. From API version 2026-02-01, new vaults default to
Azure RBAC for data-plane access instead of access policies, and older
control-plane API versions retire on 27 February 2027.

### 26. Which Azure services were renamed or are retiring?

Azure AD became Microsoft Entra ID. Azure Cache for Redis retires (Basic,
Standard, Premium on 30 September 2028; Enterprise on 31 March 2027) in
favour of Azure Managed Redis. Front Door classic retires 31 March 2027.
The Functions Linux Consumption plan retires 30 September 2028 (use Flex
Consumption). Cosmos DB for MongoDB vCore became Azure DocumentDB, and
Azure AI Foundry, Azure AI Services, and Azure AI Search became Microsoft
Foundry, Foundry Tools, and Foundry IQ.

### 27. What is Azure Hybrid Benefit, and why does "Stopped (deallocated)" matter?

Hybrid Benefit removes the Windows Server or SQL Server licence charge
from Azure prices when you bring eligible existing licences. A VM shut
down inside the OS is "Stopped" and still bills for compute; only
"Stopped (deallocated)" stops compute charges.

### 28. What changed for outbound internet access from new Azure VNets?

Subnets in VNets created with API versions released after 31 March 2026
are private by default, so VMs no longer get an implicit outbound IP.
They need an explicit method, normally a NAT Gateway, or a public IP,
load balancer outbound rules, or a firewall.

## Google Cloud core services

### 29. Explain the organization, folders, projects, and billing account.

The organization is the root node for a Cloud Identity or Workspace
domain. Folders group projects by environment or team and carry IAM and
policies. A project is the unit of isolation, quotas, enabled APIs, and
billing. A Cloud Billing account pays for every project linked to it.

### 30. What is the difference between a project ID, name, and number?

The project ID is a globally unique, permanent string of 6 to 30
lowercase letters, digits, and hyphens that can never be reused. The
name is a changeable label. The number is generated by Google and
appears in service agent identities.

### 31. How does Google Cloud IAM work?

Allow policies on resources bind principals (users, groups, service
accounts, domains, workload identity pools) to roles: basic (too broad),
predefined, or custom. Policies are inherited down the hierarchy, the
effective permission is the union of allows, deny policies override
allows, and conditions can limit a binding.

### 32. What is a service account, and how do workloads and CI authenticate without keys?

A service account is a workload identity that is also a resource you
grant roles on. Cloud Run, VMs, and functions run as a service account
and get short-lived tokens from the metadata server. External systems
such as GitHub Actions use Workload Identity Federation to exchange their
OIDC tokens. New organizations block service account key creation by
default.

### 33. What are global, regional, and zonal resources?

Global: VPC networks, the global external Application Load Balancer,
Cloud DNS, IAM, images. Regional: subnets, Cloud Run, Cloud SQL,
regional buckets, Artifact Registry. Zonal: VMs, persistent disks, zonal
GKE clusters, which fail with their zone. Scope decides how much one
failure takes out.

### 34. What is special about Google's VPC and global load balancer?

A VPC network is global: subnets in many regions talk privately without
peering. The global external Application Load Balancer announces one
anycast IP worldwide, so users enter Google's network at the nearest
edge and are routed to the closest healthy backend, which can be Cloud
Run, GKE, VMs, or a bucket.

### 35. Compare Cloud Run services, jobs, worker pools, and functions.

Services answer HTTP with many requests per instance and can scale to
zero. Jobs run tasks to completion, for example a nightly export from
Cloud Scheduler. Worker pools run always-on background workers without an
HTTP endpoint, such as queue consumers. Cloud Run functions are
functions deployed and billed as Cloud Run services.

### 36. GKE Autopilot or Standard?

Autopilot: Google runs the nodes and bills per pod, with secure defaults;
the right default for most teams. Standard: you manage node pools,
machine types, and upgrades, for special hardware or tuning. Autopilot
compute classes can also be used per workload inside Standard clusters.

### 37. When do you use Cloud SQL, AlloyDB, Spanner, Firestore, Bigtable, or BigQuery?

Cloud SQL for most relational apps; AlloyDB for demanding PostgreSQL;
Spanner for globally distributed, strongly consistent relational data;
Firestore for serverless documents (with MongoDB compatibility in
Enterprise edition); Bigtable for very high-throughput wide-column data;
BigQuery for analytics billed per data scanned or by slots.

### 38. How do sustained use discounts work? Give a worked example.

They apply automatically to N1, N2, N2D, C2, and M1/M2 VMs (not E2 or
the newest series). For N1, each quarter of the month is billed at 100%,
80%, 60%, then 40% of on-demand, so a full month costs 70% (30% off) and
half a month costs 90% of the hours used (10% off).

### 39. What do Google's secure-by-default organization policies enforce?

For organizations created on or after 3 May 2024: no service account key
creation or upload, no automatic Editor grants to default service
accounts, IAM members restricted to your domain, restricted
essential-contact domains, restricted protocol forwarding, and uniform
bucket-level access on Cloud Storage.

### 40. Which Google Cloud products were renamed or retired?

Cloud Functions became Cloud Run functions; Container Registry stopped
accepting writes on 18 March 2025 in favour of Artifact Registry;
Deployment Manager support ended on 1 April 2026 (use Infrastructure
Manager or Terraform); Vertex AI became the Gemini Enterprise Agent
Platform in April 2026; spend-based CUDs became price discounts rather
than credits from January 2026.

### 41. How does a Cloud Run service sign Cloud Storage URLs without a key file?

The client library signs through the IAM signBlob API as the service's
own service account. That account needs `roles/iam.serviceAccountTokenCreator`
on itself and the IAM Credentials API enabled; the URL is a V4 signed
URL with a short expiry and a fixed `Content-Type`.

## Developer and budget clouds

### 42. Why are budget providers cheaper, and what do you give up?

Fewer products, bundled bandwidth from their own networks, less built-in
redundancy, owned hardware in cheaper locations, lean support, and flat
pricing. You give up breadth of managed services, regions and zones,
fast support, and often compliance contracts. In 2026 some also showed
price volatility when memory costs rose.

### 43. What does DigitalOcean sell, and what is each product used for?

Droplets (VMs for web servers and APIs), GPU Droplets, App Platform
(PaaS), DOKS (Kubernetes), Functions, Spaces (S3-compatible storage with
a CDN), Volumes and Network File Storage, Managed Databases (PostgreSQL,
MySQL, MongoDB, Valkey, Kafka, OpenSearch), load balancers, VPC, and
firewalls.

### 44. What does Hetzner sell, and what changed in 2026?

Cloud servers (shared x86 and Arm, dedicated vCPU), dedicated root
servers, Storage Box for backups, S3-compatible Object Storage, volumes,
load balancers, firewalls, and private networks, from Germany, Finland,
the US, and Singapore. Prices rose for all products on 1 April 2026 and
again for new orders on 15 June 2026, and new cloud servers were
sometimes unavailable.

### 45. When would you choose OVHcloud or Scaleway?

OVHcloud for European data residency, dedicated servers with traffic and
anti-DDoS included, and SecNumCloud-qualified offers. Scaleway for a
European cloud with serverless containers and jobs, Kubernetes Kapsule,
and Apple silicon Mac minis for iOS builds.

### 46. What do you get from Oracle Cloud's Always Free tier, and what are the catches?

Two AMD micro VMs, Ampere A1 capacity of 2 OCPUs and 12 GB, 200 GB of
block storage, 20 GB of object storage, two Autonomous AI Databases, a
load balancer, and 10 TB of outbound data a month. Free compute must be
in your home region, capacity can run out, and instances idle for seven
days may be reclaimed.

### 47. What does Cloudflare offer as a platform, and what are its limits?

Workers (code in V8 isolates), static assets, R2 (S3-compatible storage
with no egress fees), D1 (serverless SQLite), KV, Durable Objects,
Queues, Hyperdrive, Workers AI, and Containers (GA in April 2026).
Workers are not a full Node.js server, and D1 is SQLite, not a large
PostgreSQL cluster.

### 48. Compare Coolify, Dokku, and CapRover.

All three give git-push deploys and TLS on your own server. Coolify has
a web dashboard, builds from Git webhooks, and manages databases and
several servers. Dokku is a command-line "mini Heroku" on one host
(`git push dokku main`). CapRover adds a web UI on Docker Swarm for small
clusters. None removes patching, backups, or monitoring.

### 49. What is cloud-init, and why is it useful across providers?

The standard first-boot configuration system for Linux cloud images:
user data creates users and SSH keys, installs packages, writes files,
and runs commands. Because DigitalOcean, Hetzner, Vultr, Akamai, OVHcloud,
Scaleway, and Oracle all accept it, one file provisions the same server
anywhere. It must start with `#cloud-config`.

### 50. When should you not use a budget provider?

When you need many managed services, zone-level redundancy in many
regions, enterprise support, or compliance contracts such as a HIPAA BAA
that the provider does not document. Also avoid running production on a
free tier.

### 51. What are IBM Cloud and Alibaba Cloud known for?

IBM Cloud: regulated industries, Red Hat OpenShift, IBM Z and Power
systems, and watsonx AI. Alibaba Cloud: China's largest cloud and fourth
worldwide in Gartner's 2024 IaaS ranking (7.2%), the usual choice for
serving users in mainland China alongside Huawei Cloud and Tencent Cloud.

## Backend as a service

### 52. What is a backend as a service, and what does it replace?

A hosted bundle of auth, a database with a generated API (or typed
functions), file storage, realtime subscriptions, and serverless
functions, used directly from the browser or mobile app through one SDK.
It replaces the API routes, auth flows, upload glue, and WebSocket server
you would otherwise write and run; it does not replace your data model
or your business rules.

### 53. Why does authorization move into the database with a BaaS, and how does Supabase do it?

Clients reach the data service directly, so no code of yours sits in
between to check rights. Supabase uses PostgreSQL row-level security:
PostgREST runs each request as the `authenticated` role with the user's
JWT claims, and policies such as "a membership exists for
`auth.uid()`" filter every query. Rows the user may not see are simply
absent; failed `with check` inserts are rejected.

### 54. What is the difference between Supabase's publishable and secret keys?

The publishable key ships in front-end code and only reaches what RLS
allows. The secret key (like the legacy `service_role` key) bypasses
every policy, so it belongs only in servers and functions. The legacy
`anon` and `service_role` keys are being deprecated in early 2027.

### 55. Compare Firebase, Supabase, Convex, and PocketBase.

Firebase: Firestore with offline sync and push, Security Rules,
per-operation pricing, not self-hostable. Supabase: full Postgres with
RLS, open source, a `pg_dump` exit path. Convex: reactive TypeScript
queries and transactional mutations, self-hostable under a fair-source
licence. PocketBase: one binary with SQLite on your own server, pre-1.0.

### 56. When does a BaaS hurt, and what is a sensible middle path?

When the logic is the product (multi-step workflows, payments, complex
validation), when compliance needs contracts or controls the provider
cannot give, when chatty reads make per-operation pricing explode, and
for long jobs or heavy reporting. A common middle path is a BaaS for auth
and storage plus a small API or functions that own the business rules,
so each rule lives in one place.

## Where to run databases, caches, queues and search

### 57. What are the four ways to run a backing service, and what do you manage in each?

Self-hosted (you run everything above the hardware), a managed instance
such as RDS or Cloud SQL (you choose size, schema, connections, and the
maintenance window; the provider patches, backs up, and fails over),
serverless and usage-based such as DynamoDB, SQS, or Neon (you own the
data model, limits, and cost alarms), and a vendor's own cloud such as
Atlas or Confluent Cloud (you choose the plan and the network link). The
data, schema, indexes, and access control stay yours in all four.

### 58. Why do serverless functions exhaust relational database connections, and what fixes it?

Each environment or container opens its own pool, and relational
databases allot memory per connection: 300 function environments with
two connections each open 600. Fixes: a pooler in front (RDS Proxy, the
built-in PgBouncer of Azure Database for PostgreSQL flexible server,
Neon's pooled endpoint, Supabase's pooler), smaller per-instance pools,
capped concurrency, or HTTP-based drivers built for serverless callers.

### 59. Why does the location of a backing service matter as much as the product?

Every query is a round trip. A page running 30 queries in sequence waits
about 15 ms on the network with the database in the same zone (0.5 ms
each) but 1.2 seconds with it in another region (40 ms each). Cross-zone,
cross-region, and internet transfer are also billed per GB, so run
vendor services in the app's own cloud and region and reach them over a
private endpoint.

### 60. Compare MongoDB Atlas, Amazon DocumentDB, and Azure DocumentDB for TaskFlow.

Atlas runs MongoDB itself on AWS, Azure, or Google Cloud with every
feature (Atlas Search, Vector Search, change streams, current versions).
DocumentDB is AWS's own engine with MongoDB 4.0, 5.0, and 8.0 API
compatibility; Azure DocumentDB is the open-source DocumentDB engine.
Compatible is not identical, so run the application's full test suite
against the target before moving.

### 61. When do you choose a Kafka-class event stream over a queue?

When several consumers need to read and replay the same ordered events,
at high and steady throughput. Serverless queues (SQS, Pub/Sub, Service
Bus Standard) bill per request or volume with no idle cost and suit
background jobs; streams (MSK, Confluent Cloud, Event Hubs, Kinesis) bill
per broker-hour, partition, or capacity unit. Adding Kafka where a simple
queue would do is a common mistake.

### 62. How did licence changes reshape caches and search?

After Redis changed its licence, the Linux Foundation launched the
open-source Valkey fork in March 2024, and clouds now offer Valkey
alongside or instead of Redis; Redis added AGPLv3 as an option in May
2025. AWS moved OpenSearch to the OpenSearch Software Foundation in
September 2024, and Elastic added AGPL for Elasticsearch the same year.

## Organizing accounts, environments and resources

### 63. Why is a separate account, subscription, or project a stronger environment boundary than a separate VPC?

Identity, quotas, and billing are scoped to the account, subscription, or
project. A VPC separates packets, not API calls: anyone allowed to call
`DeleteBucket` in the account can delete the production bucket from any
network. Resource groups inside one Azure subscription also share its
quotas and inherit its role assignments. With separate containers, a dev
mistake ends in `AccessDenied`, and a staging load test cannot use up
production's quotas.

### 64. How do you lay out dev, staging, and production on AWS, Azure, and Google Cloud?

AWS: one account per environment, in Prod and NonProd OUs under a
Workloads OU, next to Security, Infrastructure, and Sandbox OUs. Azure:
`sub-taskflow-dev`, `-staging`, and `-prod` side by side in the same
management group; Microsoft advises against management groups per
environment, so dev runs under the policies production will meet.
Google Cloud: environment folders, each holding a project per
environment. The management account or root holds billing and policy,
never workloads.

### 65. What belongs in a resource name, and what belongs in a tag?

Names hold only what never changes: resource type, workload,
environment, region when there is more than one, and an instance number,
with one spelling per environment (`dev`, `staging`, `prod`). Owner,
team, and cost center change, so they go in tags. Global names need an
organization prefix (S3 buckets, Azure storage accounts, Google Cloud
project IDs), and Azure storage account names allow only 3 to 24
lowercase letters and digits.

### 66. Does an AWS tag policy make tags mandatory? How do you enforce a tagging standard?

No: a tag policy standardizes the tags that exist, and untagged
resources do not even show as noncompliant unless the key is listed in
`report_required_tag_for`. Enforce in layers: apply tags by default in
IaC (`default_tags`, `default_labels`), block at deploy (Terraform's
`tag_policy_compliance = "error"`, the CloudFormation hook, an SCP on
`aws:RequestTag`, Azure Policy deny, Google Cloud custom organization
policies or CI plan checks), then detect and fix with compliance
reports. Tags are not inherited from containers; Azure needs a modify
policy or Cost Management tag inheritance.

### 67. How do you report cost per environment and per team?

Split by container first: AWS linked account, Azure subscription or
resource group, Google Cloud project. Within shared containers use tags:
on AWS the management account activates cost allocation tags (up to 24
hours to appear and 24 more to activate) and can backfill up to twelve
months; Azure cost analysis groups by tag; the Google Cloud BigQuery
billing export carries resource labels and project labels. Share common
costs by a rule (traffic, requests, CPU), show back before charging
back, and track the untagged share until it falls.

### 68. How do you keep sandboxes safe and cheap?

Give each sandbox its own account, subscription, or project with no
route to production, cheap guardrails (allowed regions, no large
instance families), a budget, and automatic cleanup. Budgets only alert,
so add actions: AWS budget actions can attach a deny SCP or stop EC2 and
RDS instances; Azure budgets trigger action groups, and a Sandboxes
management group can be the default for new subscriptions; Google Cloud
budgets publish to Pub/Sub, where a function can disable billing on
disposable projects.

## Multi-tenant SaaS infrastructure

### 69. What are the pool, bridge, and silo models, and what does every model share?

Pool: tenants share compute and data (a tenant column on every row).
Silo: each tenant gets dedicated resources, up to its own database,
VPC, or account. Bridge: a mix chosen per layer, such as shared API
services with a database per tenant. Every model shares one control
plane (tenant registry, onboarding, identity, billing, deployment), which
is what separates SaaS from hosting a copy per customer.

### 70. Where must the tenant ID come from, and how do you stop a missing filter from leaking data?

From the verified identity token (a `tenant_id` claim), never from a URL,
header, or body the client controls. A request context carries it and a
data-access layer adds it to every query, insert, and aggregation, so
route code never touches the raw collection. Add a second wall where the
store allows it, such as PostgreSQL row-level security or a database user
scoped to one tenant's database.

### 71. Compare a shared schema, schema per tenant, and database per tenant.

A shared schema with a tenant column is cheapest, has one migration, and
makes cross-tenant analytics easy, but a missing filter leaks data and
per-tenant restore is a filtered export. Schema per tenant (PostgreSQL)
separates data but multiplies migrations. Database per tenant gives
per-tenant backup, restore, and users, but connection counts and
fleet-wide changes need tooling. MongoDB has no row-level security, so a
shared collection relies on the application's filter.

### 72. How do you move one tenant from the shared pool into its own silo?

Provision the silo stamp through the onboarding pipeline, copy the
tenant's data filtered by its tenant ID, catch up the changes made during
the copy (a filtered change stream or a short write freeze for that
tenant), switch the tenant's registry row so the router sends it to the
silo, verify with smoke tests and document counts, and delete the pooled
copy after the agreed retention. The application code does not change.

### 73. How do you keep a noisy neighbour from hurting other tenants?

Per-tenant rate limits and quotas by plan (answered with `429` and
`Retry-After`), per-tenant or fair queues for background jobs, limits on
expensive queries and exports, dedicated pools or silos for the largest
tenants, more stamps as a deployment fills up, and the tenant ID on every
metric and log so you can see who is causing the load.

### 74. How do per-tenant keys, residency, and cost tracking work?

A KMS key per tenant enables audit per tenant, customer-controlled keys,
and crypto-shredding: deleting the key (AWS KMS waits 7 to 30 days)
makes that tenant's encrypted data, backups included, unreadable.
Residency pins a tenant to a regional stamp through the registry, and
logs, backups, and indexes must stay there too. Silo costs split by a
`tenant_id` cost allocation tag; pooled costs are apportioned by metered
usage per tenant.

## Scenario-based questions

### 75. A company running Microsoft 365, SQL Server, and .NET asks whether to build a new portal on AWS or Azure. What do you recommend?

**What to check first:** existing Microsoft agreements, the identity
system staff use, SQL Server licences, and the team's skills.

**How to confirm:** list the managed services the portal needs and
check they exist in the target region; price with Azure Hybrid Benefit
applied.

**Likely causes and fixes:** with Entra ID, SQL Server licences, and
.NET skills in place, Azure usually wins on identity integration and
licence cost; choose AWS only if a required service or the team's
experience points there. See
[cloud provider landscape and comparison](cloud-provider-landscape.md).

### 76. The monthly cloud bill doubled while traffic stayed flat. How do you investigate?

**What to check first:** cost by service and usage type for the last
two months.

**How to confirm:** look for new NAT, public IPv4, logging, inter-zone,
or egress lines, and resources without tags.

**Likely causes and fixes:** a NAT path for traffic that could use
private endpoints, verbose logs without retention, chatty cross-zone
traffic, or forgotten resources. Fix the design, set retention, delete
orphans, and add budgets and anomaly alerts. See
[cloud provider landscape and comparison](cloud-provider-landscape.md).

### 77. An Azure deployment fails with `RequestDisallowedByPolicy`. What do you do?

**What to check first:** the policy assignment named in the error and
its scope (management group or subscription).

**How to confirm:** read the policy definition: allowed regions, SKUs,
required tags, or no public endpoints.

**Likely causes and fixes:** the template uses a blocked region or SKU,
or misses a tag. Comply, or request a time-limited exemption with a
reason; never remove the policy to unblock one deployment. See
[Microsoft Azure core services](microsoft-azure-core-services.md).

### 78. A new Azure VM in a freshly created VNet cannot install packages. Why?

**What to check first:** whether the subnet is private and what
outbound method exists.

**How to confirm:** the subnet's `defaultOutboundAccess` is false, and
there is no NAT Gateway, public IP, or load balancer outbound rule.

**Likely causes and fixes:** new VNets created with recent API versions
default to private subnets. Attach a NAT Gateway to the subnet, or route
through a firewall. See
[Microsoft Azure core services](microsoft-azure-core-services.md).

### 79. After moving a connection string into Key Vault, a Container App revision never becomes healthy. How do you fix it?

**What to check first:** the revision's system logs and the secret
reference.

**How to confirm:** the identity named in the secret reference lacks
the Key Vault Secrets User role, the secret name is wrong, or the role
assignment was created after the revision started.

**Likely causes and fixes:** use a user-assigned identity, assign the
role before the app deploys (`dependsOn` in Bicep), and confirm the
secret exists. Also check that `targetPort` matches the app's port. See
[Microsoft Azure core services](microsoft-azure-core-services.md).

### 80. A Cloud Run service made public still returns 403 to every user. Why?

**What to check first:** the service's IAM policy for
`roles/run.invoker`.

**How to confirm:** adding `allUsers` fails or is missing; the
organization enforces domain-restricted sharing.

**Likely causes and fixes:** the secure-by-default policy blocks
`allUsers`. Put the service behind the global external load balancer,
grant invoker to specific principals, or request a policy exception for
that project. See
[Google Cloud core services](google-cloud-core-services.md).

### 81. A deployment script fails with "API has not been used in project ... or it is disabled". What happened?

**What to check first:** which API the error names and which project
the CLI is pointing at (`gcloud config get project`).

**How to confirm:** `gcloud services list --enabled` lacks the API.

**Likely causes and fixes:** APIs are enabled per project, and new
projects have few enabled. Run `gcloud services enable <api>` and add it
to the bootstrap script or Terraform. See
[Google Cloud core services](google-cloud-core-services.md).

### 82. Generating signed upload URLs on Cloud Run fails with a `signBlob` permission error. How do you fix it?

**What to check first:** which service account the service runs as.

**How to confirm:** that account lacks
`roles/iam.serviceAccountTokenCreator` on itself, or the IAM Credentials
API is disabled.

**Likely causes and fixes:** without a key file, the library signs
through IAM. Grant the role on the service account to itself and enable
`iamcredentials.googleapis.com`; never download a key to fix it. See
[Google Cloud core services](google-cloud-core-services.md).

### 83. A hobby API on Oracle Cloud's Always Free tier disappeared. What happened?

**What to check first:** the instance state and Oracle's notifications.

**How to confirm:** the instance was stopped or reclaimed after a week
of low CPU, network, and memory use.

**Likely causes and fixes:** idle reclamation of Always Free compute.
Keep real work on it, accept the risk for hobbies, or move to a paid
shape; keep backups elsewhere. See
[developer and budget clouds](developer-and-budget-clouds.md).

### 84. Your autoscaling script on a budget host cannot create servers during a traffic spike. What do you change?

**What to check first:** the error (unavailable type, out of capacity,
or account limit).

**How to confirm:** the same request succeeds with another server type
or location.

**Likely causes and fixes:** limited stock, as seen at some budget hosts
in 2026, or an account limit. Allow alternative types and locations in
the script, raise account limits early, and keep warm capacity for
known peaks. See
[developer and budget clouds](developer-and-budget-clouds.md).

### 85. A startup wants to move its API from a hyperscaler to a budget host to save money. What do you check?

**What to check first:** which managed services the app uses and who
will operate replacements.

**How to confirm:** list compliance contracts, regions, and support
needs; price the move including your own time and egress for the data.

**Likely causes and fixes:** savings are real for a simple container
plus a database, but managed databases, backups, monitoring, and
on-call become your work. Keep the app portable, move gradually, and
keep off-provider backups. See
[developer and budget clouds](developer-and-budget-clouds.md).

### 86. A Cloudflare Worker that handles file uploads fails with resource-limit errors. How do you fix it?

**What to check first:** Workers logs for CPU or memory limit errors and
the size of failing uploads.

**How to confirm:** failures correlate with large bodies or code that
buffers the whole file.

**Likely causes and fixes:** buffering instead of streaming, or bodies
above the plan's request limit. Stream `request.body` straight to R2,
send large files directly to R2 with presigned URLs, or move heavy
processing to a queue consumer or Container. See
[developer and budget clouds](developer-and-budget-clouds.md).

## Further learning

- [Cloud provider landscape and comparison](cloud-provider-landscape.md)
- [Microsoft Azure core services](microsoft-azure-core-services.md)
- [Google Cloud core services](google-cloud-core-services.md)
- [Developer and budget clouds](developer-and-budget-clouds.md)
- [Backend as a service vs your own servers](backend-as-a-service.md)
- [Where to run databases, caches, queues and search](managed-backing-services.md)
- [Organizing accounts, environments and resources](organizing-accounts-environments-and-resources.md)
- [Multi-tenant SaaS infrastructure](multi-tenant-saas-infrastructure.md)
- [Google Cloud: compare AWS and Azure services to Google Cloud](https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)
- [Microsoft: Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/)
- Back to the [cloud providers overview](../cloud-providers.md) · [cheat sheet](cheat-sheet.md)
