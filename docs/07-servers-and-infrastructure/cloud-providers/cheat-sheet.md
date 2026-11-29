# Cloud Providers Cheat Sheet

Quick revision of the cloud providers lessons, for the day before an
interview or a choice of provider.

## Key commands

| Command | What it does |
|---|---|
| `az group create --name rg-taskflow-prod --location westeurope` | Creates an Azure resource group |
| `az deployment group what-if --resource-group rg-taskflow-prod --template-file main.bicep` | Previews every change a Bicep deployment would make |
| `az deployment sub create --location westeurope --template-file budget.bicep` | Deploys a subscription-scope template (a budget) |
| `az vm deallocate --resource-group <rg> --name <vm>` | Stops compute billing for a VM ("Stopped" alone still bills) |
| `az role assignment list --assignee <id> --all` | Shows an identity's role assignments when a deployment hits `AuthorizationFailed` |
| `gcloud projects create <id> --folder=<folder-id>` | Creates a Google Cloud project in a folder |
| `gcloud billing projects link <id> --billing-account=<account>` | Links a project to a billing account |
| `gcloud services enable run.googleapis.com` | Enables an API in the current project |
| `gcloud run deploy <service> --image=<image> --service-account=<sa>` | Deploys a Cloud Run service with its own identity |
| `gcloud billing budgets create --billing-account=<account> --budget-amount=200USD --threshold-rule=percent=0.8` | Creates a budget alert (it never stops spending) |
| `hcloud server create --type <type> --image ubuntu-24.04 --user-data-from-file cloud-init.yaml` | Creates a Hetzner Cloud server with cloud-init |
| `doctl compute droplet create <name> --size s-1vcpu-2gb --user-data-file cloud-init.yaml` | Creates a DigitalOcean Droplet with cloud-init |
| `npx wrangler d1 migrations apply taskflow --remote` | Applies D1 migrations on Cloudflare |
| `git push dokku main` | Deploys an app to a Dokku server |

## Key configuration

```text
// Azure: give the app a user-assigned identity, grant roles first, then reference Key Vault
identity: { type: 'UserAssigned', userAssignedIdentities: { '${apiId.id}': {} } }
dependsOn: [readSecrets, writeUploads, signUploads]
secrets: [ { name: 'mongodb-uri', keyVaultUrl: '${vault.properties.vaultUri}secrets/mongodb-uri', identity: apiId.id } ]
```

```hcl
# Google Cloud: Cloud Run reads a secret as its own service account
template {
  service_account                  = google_service_account.api.email
  max_instance_request_concurrency = 80
}
```

Signing uploads without keys: Azure uses a **user delegation SAS**
(Storage Blob Delegator on the account plus Storage Blob Data Contributor
on the container); Google Cloud uses **V4 signed URLs** via IAM signBlob
(`roles/iam.serviceAccountTokenCreator` on the service account itself).

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| A default primary cloud | AWS | Widest catalogue, most regions, most engineers |
| Entra ID, Windows, SQL Server, .NET | Azure | Identity integration, Azure Hybrid Benefit |
| Analytics, Kubernetes, Gemini | Google Cloud | BigQuery, GKE Autopilot, Cloud Run, global load balancer |
| Oracle Database or very heavy egress | Oracle Cloud | Oracle Database home, 10 TB monthly egress allowance |
| A simple stack and a predictable bill | DigitalOcean, Akamai Cloud, Vultr | Few products, transfer included |
| Lowest cost per core, steady load | Hetzner, OVHcloud | Dedicated servers, big traffic allowances (re-check 2026 prices) |
| Edge logic or no egress fees | Cloudflare Workers and R2 | Global isolates, no egress on R2 |
| Git-push deploys at VPS prices | Coolify, Dokku, CapRover | You still own the server |
| Auth, data, files, realtime without an API | Supabase (SQL, Postgres exit) or Firebase (mobile, offline) | Policies replace route checks |
| Logic-heavy product or strict compliance | Your own API; a BaaS only for auth or files | Rules stay in testable code |
| A database, cache, or queue with no ops team | Managed or serverless in the app's cloud and region (RDS, Cloud SQL, Atlas, SQS, ElastiCache) | Patching, backups, failover bought; private link, low latency |
| Spiky backing-service load | DynamoDB on demand, Aurora Serverless v2 or Neon, SQS or Pub/Sub, ElastiCache Serverless | Capacity follows the spike; set usage limits |
| Keep dev mistakes out of production | An account, subscription, or project per environment | Identity, quotas, and billing are scoped to it; a VPC is not |
| Many small tenants and a few enterprise ones | Pool plus a silo tier (vertical partition) | Pay for isolation only where it is sold |
| Azure container API | Container Apps | Scale to zero, revisions, KEDA rules |
| Google Cloud container API | Cloud Run service | Concurrency per instance, scale to zero |

## Numbers and defaults to remember

- Market share, Synergy Q3 2026: Amazon 26%, Microsoft 19%, Google 16%;
  quarter $167.7 billion, up 55% in a year. Gartner IaaS 2024: Amazon
  37.7%.
- Free tiers: AWS up to $200 credits (free plan 6 months); Azure $200 for
  30 days plus 12 months of services; Google Cloud $300 for 90 days;
  Oracle $300 plus Always Free (2 OCPUs and 12 GB Arm, 10 TB egress a
  month).
- Azure: management groups up to 6 levels; SQL Database free offer
  100,000 vCore-seconds a month per database; no charge between zones.
- Google Cloud: 43 regions, 130 zones; project ID 6-30 characters,
  permanent; sustained use discount up to 30% (N1) and 20% (N2, N2D, C2);
  full month on N1 costs 70% of on-demand.
- AWS support: Developer, Business, and Enterprise On-Ramp end 1 January
  2027 (Business Support+, Enterprise Support, Unified Operations remain).
- Retirements: Azure Cache for Redis Enterprise 31 Mar 2027 and Basic to
  Premium 30 Sep 2028; Front Door classic 31 Mar 2027; Functions Linux
  Consumption 30 Sep 2028; Google Deployment Manager support ended
  1 Apr 2026; Container Registry writes stopped 18 Mar 2025.
- EU Data Act: switching charges, including egress for switching,
  banned from 12 January 2027.
- BaaS: Supabase free projects pause after a week idle; its `anon` and
  `service_role` keys give way to publishable and secret keys (old ones
  deprecated early 2027); Cloud Storage for Firebase needs the Blaze plan
  since 3 February 2026; Firestore's free quota is 50,000 reads a day.
- Backing services: 30 sequential queries cost about 15 ms of network
  time in the same zone (0.5 ms each) but 1.2 s from another region
  (40 ms each); 300 function environments with pools of 2 open 600
  database connections, so use a pooler (RDS Proxy, PgBouncer).
- Organizing: nesting limits are 5 levels of AWS OUs, 6 of Azure
  management groups, 10 of Google Cloud folders; Azure storage account
  names are 3-24 lowercase letters and digits; AWS cost allocation tags
  take up to 24 h to appear and 24 h to activate, and backfill up to
  12 months; Google Cloud labels are lowercase only.
- Multi-tenant: pool shares, silo dedicates, bridge mixes per layer, and
  the control plane is always shared. PostgreSQL row-level security needs
  `FORCE ROW LEVEL SECURITY`, a role without `BYPASSRLS`, and a
  transaction-local `set_config('app.tenant_id', ..., true)`. Per-tenant
  token buckets by plan answer `429` with `Retry-After`; bulk jobs go to
  per-tenant queues. Silo cost splits by a `tenant_id` cost allocation
  tag, pool cost by metered usage; AWS KMS key deletion waits 7 to 30
  days (crypto-shredding).

## Top mistakes

- **Choosing by feature checklist.** Contracts, identity, and skills
  decide more; record the reasons in a scorecard.
- **Believing budgets cap spend.** They alert; automate an action if you
  need a stop.
- **One subscription or project for everything.** Separate environments
  at the billing and isolation boundary.
- **Keys and connection strings in config.** Use managed identities,
  service accounts, and Key Vault or Secret Manager.
- **Building on retiring services.** Check renames and retirement dates
  before starting.
- **Production on a free tier or a single budget VM.** Free compute can
  be reclaimed; one VM is one failure away from an outage.
- **Assuming the same names mean the same scope.** An AWS VPC is
  regional; a Google VPC is global.
- **A BaaS table without row-level security, or a secret key in the
  browser.** With a BaaS, policies are the only guard.
- **A backing service in another region or cloud, or "compatible"
  treated as identical.** Keep it in the app's region over a private
  endpoint, and test DocumentDB-style engines with the full suite.
- **Believing a tag policy makes tags mandatory, or that tags inherit.**
  Apply tags by default in IaC, block missing ones at deploy, and keep
  owner and cost center out of names.
- **Taking the tenant ID from client input.** Read it from the verified
  token and enforce it in a data-access layer, not by hand in each query.

## Where to go deeper

- [Cloud provider landscape and comparison](cloud-provider-landscape.md)
- [Microsoft Azure core services](microsoft-azure-core-services.md)
- [Google Cloud core services](google-cloud-core-services.md)
- [Developer and budget clouds](developer-and-budget-clouds.md)
- [Backend as a service vs your own servers](backend-as-a-service.md)
- [Where to run databases, caches, queues and search](managed-backing-services.md)
- [Organizing accounts, environments and resources](organizing-accounts-environments-and-resources.md)
- [Multi-tenant SaaS infrastructure](multi-tenant-saas-infrastructure.md)
- [Cloud providers interview questions and answers](interview-questions-and-answers.md)

Back to the [cloud providers overview](../cloud-providers.md).
