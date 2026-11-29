# Cloud Providers

A cloud provider rents you computing resources (virtual machines,
containers, functions, storage, databases, networks, and hundreds of
managed services) over an API, billed by usage, from data centres it
builds and operates. Three hyperscalers, Amazon Web Services (AWS),
Microsoft Azure, and Google Cloud, hold roughly three fifths of the
market between them; around them sit Oracle Cloud and other enterprise
clouds, developer clouds such as DigitalOcean and Akamai Cloud, budget
and bare-metal providers such as Hetzner and OVHcloud, edge platforms such
as Cloudflare, and sovereign clouds built for data-residency rules. This
subject explains how the providers differ, what the core Azure and Google
Cloud services are for, how they map to AWS, and which provider fits
which situation.

## What cloud providers provide

- **Capacity on demand:** a VM in under a minute, a thousand containers
  for an hour, a database with a standby in another zone, without buying
  hardware.
- **Managed services:** databases, queues, object storage, identity, and
  monitoring that the provider patches, replicates, and scales.
- **A global footprint:** regions on several continents, each split into
  isolated zones, plus edge locations for DNS and CDN.
- **One identity and API layer:** every resource is created, secured, and
  audited through the same permission system and API, so it can be
  automated with infrastructure as code.
- **Usage-based billing:** you pay per second, per GB-month, per request,
  or per GB transferred, with discounts for commitments and spare
  capacity.
- **Compliance programmes:** audited certifications and contracts (such
  as a HIPAA BAA) that would take a small company years to obtain alone.

What it does not provide: a secure configuration. Data, identities,
access rules, and application code remain your responsibility on every
provider (see
[choosing where to run software](../08-devops-and-deployment/hosting-and-platforms/choosing-where-to-run-software.md)
for the full shared-responsibility split).

## How a typical cloud provider works

1. You sign up and get an **account structure**: an AWS account inside an
   organization, an Azure subscription inside a Microsoft Entra tenant, or
   a Google Cloud project inside an organization. It is the boundary for
   permissions, quotas, and billing.
2. You (or a pipeline) sign in through the provider's **identity
   service** and receive permissions scoped to that account, subscription,
   or project.
3. Every console click, CLI command, and Terraform plan becomes a call to
   the **control plane API**, which checks permissions and policies and
   then creates or changes resources.
4. Resources run in a **region** of your choice, spread across **zones**
   (separate data centres) for resilience; global services such as DNS
   and CDN run at the edge.
5. Each resource emits **usage records** (hours, GB-months, requests, GB
   transferred). The billing system prices them per SKU, applies
   discounts and credits, and sends one invoice per billing account.

![Diagram: users in browsers and apps send HTTPS requests to global edge services such as DNS, CDN, global load balancing, and WAF, which forward to a region; engineers and pipelines use the console, CLI and SDKs, infrastructure as code, and CI/CD; step 1, AWS IAM, Microsoft Entra ID, or Google Cloud IAM signs them in, scoped to an account, a subscription, or a project; step 2, the control plane API checks permissions and policy, then creates or changes resources; step 3, a region with three zones holds VMs, containers, and database copies in each zone plus regional managed services stored redundantly across zones; step 4, usage records are rated per SKU, discounts and credits are applied, and an invoice per billing account is produced while budgets alert on spend.](cloud-providers-overview.svg)

## Practical example

The same task, a private bucket for TaskFlow uploads, on three providers.
The commands show how differently each one scopes resources: AWS by
account and region, Azure by subscription, resource group, and storage
account, Google Cloud by project.

```bash
# create-uploads-bucket.sh: one private object store per provider

# AWS: the bucket lives in the account of your credentials, in one region
aws s3api create-bucket --bucket example-taskflow-uploads --region eu-west-1 \
  --create-bucket-configuration LocationConstraint=eu-west-1

# Azure: subscription -> resource group -> storage account -> container
az group create --name rg-taskflow-prod --location westeurope
az storage account create --name sttaskflowuploads --resource-group rg-taskflow-prod \
  --location westeurope --sku Standard_ZRS --kind StorageV2 --allow-blob-public-access false
az storage container create --account-name sttaskflowuploads --name uploads --auth-mode login

# Google Cloud: the bucket belongs to a project
gcloud storage buckets create gs://example-taskflow-uploads --project=example-taskflow-prod \
  --location=europe-west1 --uniform-bucket-level-access --public-access-prevention
```

Bucket names on S3 and Cloud Storage, and storage account names on Azure,
are globally unique, so real deployments add a suffix.

## Cloud providers topic map

**The market and the big three compared**

- [Cloud provider landscape and comparison](cloud-providers/cloud-provider-landscape.md):
  service models, provider families, market share, billing, free tiers,
  support plans, sovereign clouds, lock-in, a service-by-service map of
  AWS, Azure, Google Cloud, and Oracle, and which provider to pick.

**Azure and Google Cloud in depth** (AWS has its own subject: [AWS](aws.md))

- [Microsoft Azure core services](cloud-providers/microsoft-azure-core-services.md):
  tenants, subscriptions, and resource groups, and what every core Azure
  service is used for.
- [Google Cloud core services](cloud-providers/google-cloud-core-services.md):
  organizations, folders, and projects, and what every core Google Cloud
  service is used for.

**Beyond the hyperscalers**

- [Developer and budget clouds](cloud-providers/developer-and-budget-clouds.md):
  DigitalOcean, Akamai Cloud, Vultr, Hetzner, OVHcloud, Scaleway, Oracle
  Cloud, Cloudflare, PaaS platforms, and self-hosted PaaS.

**Building on a provider**

- [Backend as a service vs your own servers](cloud-providers/backend-as-a-service.md):
  Firebase, Supabase, Appwrite, PocketBase, Convex, Amplify, and Nhost;
  row-level security, lock-in, and when a custom API wins.
- [Where to run databases, caches, queues and search](cloud-providers/managed-backing-services.md):
  self-hosted, managed, serverless, or vendor cloud for each backing
  service; connections, distance, and which to pick.
- [Organizing accounts, environments and resources](cloud-providers/organizing-accounts-environments-and-resources.md):
  an account, subscription, or project per environment; naming, tagging,
  enforcement, cost allocation, sandboxes, and landing zones.
- [Multi-tenant SaaS infrastructure](cloud-providers/multi-tenant-saas-infrastructure.md):
  pool, bridge, and silo tenancy; isolation per layer, noisy neighbours,
  per-tenant keys and residency, onboarding, and cost per tenant.

**Review:** [interview questions and answers](cloud-providers/interview-questions-and-answers.md) · [cheat sheet](cloud-providers/cheat-sheet.md)

## Developer perspective and common misconceptions

For most applications the provider matters less than the architecture:
a containerised API, a managed database, object storage behind a CDN, and
infrastructure as code run well on any of the big three. The choice is
usually made by something else: an existing enterprise agreement, the
identity system the company already uses, a specific managed service, a
region or compliance need, or the team's experience. Where to run each
workload (VM, PaaS, containers, or functions) is covered in
[hosting and cloud platforms](../08-devops-and-deployment/hosting-and-platforms.md);
the networking every provider shares is in
[cloud networking](cloud-networking.md).

- "The cloud is always cheaper." Steady, large workloads can cost less on
  budget providers or owned hardware; the cloud wins on elasticity,
  managed services, and speed.
- "Multi-cloud avoids lock-in." Running one application across two
  clouds doubles the operations work; most companies are multi-cloud by
  workload, not by application.
- "Azure and Google Cloud are AWS with different names." The services
  map closely, but the account models, networking scopes, and IAM
  designs differ in ways that matter.
- "A free tier means free." Trials expire, always-free limits are
  per month and per region, and egress or public IP addresses are often
  billed from the first byte.
- "The provider backs up my data." Durability is built in; recovery from
  your own mistakes (deletes, bad migrations) needs backups you
  configure.

## Further learning

- [AWS documentation](https://docs.aws.amazon.com/)
- [Microsoft Azure documentation](https://learn.microsoft.com/en-us/azure/)
- [Google Cloud documentation](https://docs.cloud.google.com/docs)
- [Google Cloud: compare AWS and Azure services to Google Cloud](https://docs.cloud.google.com/docs/get-started/aws-azure-gcp-service-comparison)
- [Microsoft: Azure for AWS professionals](https://learn.microsoft.com/en-us/azure/architecture/aws-professional/)
