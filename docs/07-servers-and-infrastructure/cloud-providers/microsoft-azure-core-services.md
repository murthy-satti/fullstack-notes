# Microsoft Azure Core Services

Microsoft Azure is the second-largest public cloud and the default choice
for organisations built on Microsoft: its identity system, Microsoft
Entra ID, is the same one behind Microsoft 365, and it runs Windows
Server, SQL Server, and .NET workloads with licensing advantages no other
cloud has. Underneath, it is a general-purpose cloud with VMs,
containers, functions, object storage, databases, and global networking,
all managed through one API, Azure Resource Manager.

This lesson explains how Azure organises accounts and permissions, then
catalogues the most-used services by job: what each one is, what it is
used for, and its AWS equivalent. It ends with TaskFlow deployed on Azure
in Bicep. The side-by-side comparison with AWS and Google Cloud is in
[cloud provider landscape and comparison](cloud-provider-landscape.md).

## Why it matters

Many employers run on Azure because they already pay Microsoft for
identity, email, and Office, and Azure plugs into that: staff sign in to
the portal with their work account, apps get identities without secrets,
and existing Windows Server and SQL Server licences can be reused. A
developer who joins such a company will meet subscriptions, resource
groups, managed identities, and Bicep on day one.

Azure also renames and retires services more often than most clouds
(Azure AD became Entra ID, Azure Cache for Redis is being replaced,
Front Door classic retires), so knowing the current names, and what
replaced what, avoids building on a service that is already closing.

## Real-world usage

- **Scale.** Microsoft's
  [fiscal 2025 results](https://www.microsoft.com/en-us/investor/earnings/fy-2025-q4/press-release-webcast)
  (30 July 2025) state that "Azure surpassed $75 billion in revenue, up
  34 percent" for the year; Synergy places Microsoft second in cloud
  infrastructure share at 19% in Q3 2026 (see the
  [landscape](cloud-provider-landscape.md)).
- **AI workloads.** Under the
  [revised Microsoft-OpenAI agreement](https://blogs.microsoft.com/blog/2025/10/28/the-next-chapter-of-the-microsoft-openai-partnership/)
  (28 October 2025), OpenAI "contracted to purchase an incremental $250B
  of Azure services", and Microsoft keeps Azure API exclusivity for
  OpenAI's models, which is why GPT models are available to Azure
  customers through Microsoft Foundry.
- **Data residency.** Microsoft
  [completed the EU Data Boundary](https://blogs.microsoft.com/on-the-issues/2025/02/26/microsoft-completes-landmark-eu-data-boundary-offering-enhanced-data-residency-and-transparency/)
  in February 2025, so EU and EFTA customer data for core services is
  stored and processed inside the EU.
- **MongoDB-compatible databases.** In November 2025 Microsoft renamed
  the vCore-based Cosmos DB for MongoDB to
  [Azure DocumentDB](https://devblogs.microsoft.com/cosmosdb/azure-documentdb-is-now-generally-available/),
  built on the open-source DocumentDB engine governed by the Linux
  Foundation: the natural home for a MongoDB app such as TaskFlow on
  Azure.

**Popular tools and providers:** Azure portal, Azure CLI (`az`), Azure
PowerShell, Cloud Shell, Bicep, ARM templates, Azure Developer CLI
(`azd`), Terraform (`azurerm` and `azapi` providers), GitHub Actions,
and Azure DevOps.

## How it works

### Tenant, management groups, subscriptions, resource groups

![Diagram: on the left, the Azure hierarchy. A Microsoft Entra tenant holds users, groups, app registrations, and managed identities; under it the tenant root management group, then mg-workloads next to mg-platform and a sandbox group; mg-workloads contains the subscriptions sub-taskflow-prod and sub-taskflow-dev; production holds resource groups rg-taskflow-app with the Container App, Key Vault, and identity, and rg-taskflow-data with the storage account, DocumentDB, and logs; dev holds rg-taskflow-dev with smaller sizes. Roles and policies set at any level apply to every scope below. On the right, every API call from the portal, CLI, Bicep, or Terraform goes to Azure Resource Manager at management.azure.com, which authenticates the caller with an Entra ID token, authorizes with Azure RBAC at that scope or above, applies Azure Policy, which can deny, audit, or modify, and checks resource locks; a failure returns 403 Forbidden, a policy denial, or ScopeLocked; otherwise the resource provider such as Microsoft.App or Microsoft.Storage creates or changes the resource and the activity log records who did what.](azure-resource-hierarchy.svg)

- **Microsoft Entra tenant:** your organisation's identity directory
  (users, groups, app registrations, managed identities). Every
  subscription trusts exactly one tenant.
- **Management groups:** folders for subscriptions, up to six levels
  deep (not counting the root and the subscription level), used to apply
  Azure Policy and role assignments to many subscriptions at once.
- **Subscription:** the billing and isolation boundary, with its own
  quotas. Separate subscriptions for production and development are the
  norm.
- **Resource group:** a container for resources that share a lifecycle.
  Every resource belongs to exactly one resource group; deleting the
  group deletes everything in it, which makes groups ideal for
  environments and experiments.
- **Resource:** a VM, storage account, database, and so on, identified
  by an ID such as
  `/subscriptions/<subscription-id>/resourceGroups/rg-taskflow-prod/providers/Microsoft.App/containerApps/taskflow-api`.

Every tool talks to **Azure Resource Manager (ARM)**. ARM authenticates
the caller with Entra ID, checks **Azure RBAC** role assignments at the
target scope or any parent (Owner, Contributor, Reader, and data-plane
roles such as Storage Blob Data Contributor), evaluates **Azure Policy**
(for example "only West Europe", "tags required", "no public storage"),
honours **resource locks** (`CanNotDelete`, `ReadOnly`), and hands the
request to a **resource provider** (`Microsoft.Web`, `Microsoft.App`),
which must be registered in the subscription before first use.

### Identities: people, apps, and workloads

People sign in with Entra ID accounts (with MFA and Conditional Access).
Workloads should use **managed identities**: an identity attached to a
Container App, VM, or Function that obtains tokens automatically, so no
secret is stored anywhere. A **user-assigned** identity is created
separately and can be shared or prepared before the app exists; a
**system-assigned** identity lives and dies with its resource. CI/CD
pipelines such as GitHub Actions use **workload identity federation**:
the pipeline's OIDC token is exchanged for an Entra token, again with no
stored secret. Deeper IAM design is in
[identity and access management](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md).

### Regions, zones, and special clouds

Azure has one of the largest region footprints of any cloud (see
Microsoft's Azure geographies page for the current list). Regions with
**availability zones** have at least three physically separate zones;
zone numbers (1, 2, 3) are logical and mapped per subscription. Many
regions have a **paired region** in the same geography for platform
updates and geo-redundant storage replication; some newer regions have
no pair. Separate clouds with their own endpoints exist for the US
government (Azure Government) and China (operated by 21Vianet).

### The most-used services, by job

Compute and containers:

| Service | What it is | Used for | AWS equivalent |
|---|---|---|---|
| Virtual Machines | Linux and Windows VMs; B (burstable), D (general), E (memory), F (compute), N (GPU) series, and Arm sizes on Microsoft's Cobalt CPUs | Lift-and-shift, custom software, Windows servers | EC2 |
| Virtual Machine Scale Sets | Groups of identical VMs with autoscaling | Stateless web tiers, batch fleets | EC2 Auto Scaling |
| App Service | PaaS for web apps and APIs from code or a container; plans from Free to Premium v4 and Isolated v2; deployment slots | Company websites, Node and .NET APIs with little ops | Elastic Beanstalk |
| Static Web Apps | Global static hosting with built-in API functions and pull-request previews | React or Vite SPAs, docs sites | Amplify Hosting |
| Container Apps | Serverless containers on managed Kubernetes (KEDA scaling, Dapr), scale to zero, revisions, jobs | APIs, queue workers, scheduled jobs | ECS on Fargate |
| Kubernetes Service (AKS) | Managed Kubernetes; Free, Standard, and Premium tiers; AKS Automatic preconfigures a production cluster | Many services, platform teams | EKS |
| Container Instances | Single containers started on demand | Short tasks, CI agents | Fargate tasks |
| Functions | Event-driven functions; Flex Consumption is the recommended serverless plan | Webhooks, queue and timer jobs | Lambda |

Storage:

| Service | What it is | Used for | AWS equivalent |
|---|---|---|---|
| Blob Storage | Object storage inside a storage account; Hot, Cool, Cold, and Archive tiers; LRS, ZRS, GRS, GZRS redundancy | User uploads, media, backups, static websites, logs, and a data lake (Data Lake Storage with a hierarchical namespace) | S3 |
| Azure Files | Managed SMB and NFS file shares | Lift-and-shift shares, shared volumes for containers | EFS, FSx for Windows |
| Managed Disks | Block storage: Standard HDD, Standard SSD, Premium SSD, Premium SSD v2, Ultra Disk | VM OS and data disks, self-managed databases | EBS |
| Queue and Table Storage | Simple queue and key-value table inside a storage account | Low-cost background jobs and lookups | SQS, DynamoDB (basic use) |
| Azure Backup | Backup vaults for VMs, disks, files, and databases | Scheduled backups with retention | AWS Backup |

How these compare with other providers' storage is in
[storage options across providers](../storage/storage-options-across-providers.md).

Databases:

| Service | What it is | Used for | AWS equivalent |
|---|---|---|---|
| Azure SQL Database | Managed SQL Server engine: serverless, Hyperscale, elastic pools; a free offer of 100,000 vCore-seconds a month per database | .NET line-of-business apps, multi-tenant SaaS | RDS for SQL Server |
| Azure SQL Managed Instance | Near-complete SQL Server instance compatibility | Moving existing SQL Server estates | RDS Custom for SQL Server |
| Azure Database for PostgreSQL and MySQL (flexible server) | Managed open-source engines (the older Single Server option is retired) | Most new relational apps, WordPress and PHP | RDS, Aurora |
| Cosmos DB | Globally distributed NoSQL with request-unit billing, five consistency levels, multi-region writes | Global low-latency apps, IoT, user profiles | DynamoDB |
| Azure DocumentDB | MongoDB-compatible vCore database (formerly Cosmos DB for MongoDB vCore) | MongoDB applications | Amazon DocumentDB |
| Azure Managed Redis | Managed Redis on Redis Enterprise software, replacing Azure Cache for Redis | Caching, sessions, rate limits | ElastiCache |
| Microsoft Fabric | SaaS analytics platform (warehouse, lakehouse, pipelines, Power BI) succeeding Synapse for new work | Reporting and analytics | Redshift |

Networking and delivery:

| Service | What it is | Used for | AWS equivalent |
|---|---|---|---|
| Virtual Network and NSGs | Private network with region-wide subnets; stateful network security groups | Isolating tiers | VPC, security groups |
| NAT Gateway | Explicit outbound internet access with fixed IPs | Egress from private subnets | NAT gateway |
| Load Balancer | Regional layer 4 load balancer | TCP and UDP services, VM pools | NLB |
| Application Gateway | Regional layer 7 load balancer with optional WAF | Path routing to VMs or AKS in one region | ALB with WAF |
| Front Door (Standard, Premium) | Global anycast layer 7 entry with CDN, TLS, and WAF | Global websites and APIs, static assets | CloudFront |
| Traffic Manager | DNS-based global traffic routing | Region failover for any protocol | Route 53 routing policies |
| Azure DNS | Public and private DNS zones | Hosting domains, internal names | Route 53 |
| Private Link | Private IP addresses for PaaS services | Databases and storage with no public endpoint | PrivateLink |
| VPN Gateway, ExpressRoute | Encrypted tunnels and private circuits | Office and data-centre connectivity | Site-to-Site VPN, Direct Connect |
| Azure Bastion | Browser and native SSH or RDP to private VMs | Admin access without public IPs | Session Manager |

Network design (VNets, NSGs, private endpoints) is covered in depth in
[cloud networking](../cloud-networking.md).

Identity, security, integration, operations, and AI:

| Service | What it is | Used for | AWS equivalent |
|---|---|---|---|
| Microsoft Entra ID | Identity provider with SSO, MFA, Conditional Access; Entra External ID for customer sign-in | Staff and app sign-in | IAM Identity Center, Cognito |
| Managed identities | Secret-free identities for Azure resources | Apps reaching Key Vault, Storage, SQL | IAM roles |
| Azure Policy | Guardrails evaluated on every request | Allowed regions, required tags, no public access | SCPs, AWS Config rules |
| Key Vault | Secrets, keys, and certificates | Connection strings, TLS certificates | Secrets Manager, KMS, ACM |
| Defender for Cloud | Posture management and workload protection | Finding misconfigurations | Security Hub, GuardDuty |
| Service Bus | Message broker with queues, topics, sessions, dead-lettering | Orders, background jobs, decoupling | SQS, SNS, Amazon MQ |
| Event Grid | Push-based event routing | Reacting to blob uploads and resource events | EventBridge |
| Event Hubs | Streaming ingestion with a Kafka-compatible endpoint | Telemetry, clickstreams | Kinesis, MSK |
| Logic Apps | Low-code workflows with connectors | Integrations, approvals | Step Functions |
| API Management | API gateway with a developer portal | Publishing and securing APIs | API Gateway |
| Azure Monitor | Metrics, alerts, Log Analytics (KQL), and Application Insights tracing | Dashboards, alerts, request traces | CloudWatch, X-Ray |
| Container Registry | Private OCI registry | Images, Helm charts | ECR |
| Microsoft Foundry | Model catalogue (including OpenAI models) and agent platform; Foundry Tools are the prebuilt speech, vision, language, and document services | AI features, chat, document extraction | Bedrock, Textract |
| Foundry IQ (Azure AI Search) | Managed full-text, vector, and hybrid search with agentic retrieval | Site search, RAG grounding | OpenSearch Service, Kendra |

### Renames and retirements to know (November 2026)

| Old name or option | Status | Use instead |
|---|---|---|
| Azure Active Directory | Renamed (2023) | Microsoft Entra ID |
| Azure Cache for Redis | Basic, Standard, Premium retire 30 Sep 2028; Enterprise tiers 31 Mar 2027 | [Azure Managed Redis](https://learn.microsoft.com/azure/azure-cache-for-redis/retirement-faq) |
| Front Door (classic), Azure CDN Standard from Microsoft (classic) | Retire 31 Mar 2027 and 30 Sep 2027 | [Front Door Standard or Premium](https://learn.microsoft.com/en-us/azure/frontdoor/classic-retirement-faq) |
| Functions Linux Consumption plan | Retires 30 Sep 2028 | [Flex Consumption](https://learn.microsoft.com/en-us/azure/azure-functions/consumption-plan) |
| PostgreSQL and MySQL Single Server | Retired | Flexible Server |
| Cosmos DB for MongoDB (vCore) | Renamed (Nov 2025) | Azure DocumentDB |
| Azure AI Foundry, Azure AI Services, Azure AI Search | Renamed | Microsoft Foundry, Foundry Tools, Foundry IQ |
| Default outbound internet access for VMs | New VNets created with API versions after 31 Mar 2026 use private subnets | [NAT Gateway or another explicit method](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access) |
| Key Vault access policies as the default | API 2026-02-01 makes Azure RBAC the default for new vaults | [Azure RBAC](https://learn.microsoft.com/azure/key-vault/general/access-control-default) |

### How Azure bills differently

The meters are the usual ones (per-second VM time, GB-months, requests,
egress); the levers are Azure-specific. In relative terms, from cheapest
to most expensive for steady compute: **Spot VMs** (evicted with 30
seconds' notice) < **reservations** (one or three years, a specific
size and region) and the **Azure savings plan for compute** (an hourly
spend commitment across compute services) < pay-as-you-go. **Azure
Hybrid Benefit** removes the Windows Server or SQL Server licence charge
when you bring existing licences, often the largest saving for Microsoft
shops, and Dev/Test pricing lowers rates for non-production
subscriptions. A VM that is **Stopped** inside the OS still bills; only
**Stopped (deallocated)** stops compute charges. Azure charges nothing
for traffic between availability zones, unlike AWS and Google Cloud.

## When to use and when not to use

Azure fits best when the organisation already uses Entra ID and
Microsoft 365, runs Windows Server, SQL Server, or .NET, has a Microsoft
enterprise agreement, needs hybrid management of on-premises servers
(Azure Arc), or wants OpenAI models under its own cloud contract. It is a
weaker fit for a small team with no Microsoft footprint that wants the
simplest possible platform, where a developer cloud or app platform is
quicker to learn.

Which Azure compute service for which job:

| Workload | Choose | Avoid |
|---|---|---|
| Static React build | Static Web Apps, or Blob static website behind Front Door | A VM running nginx |
| Node or .NET web app, little ops | App Service | AKS for one app |
| Containerised API and workers, scale to zero | Container Apps | Container Instances for long-running services |
| Many services, Kubernetes skills in the team | AKS (Standard tier, or AKS Automatic) | The Free tier for production (no SLA) |
| Event-driven glue, webhooks, timers | Functions on Flex Consumption | New apps on Linux Consumption |
| Full OS control, legacy Windows software | Virtual Machines or Scale Sets | Hand-built VMs without images |

## Practical examples

### TaskFlow API on Container Apps, in Bicep

The template creates a user-assigned identity first and grants it three
roles (read Key Vault secrets, write to the `uploads` container, and
sign user delegation SAS URLs), so the app never holds a secret or a
storage key. The MongoDB connection string lives only in Key Vault.

```text
// infra/azure/main.bicep: TaskFlow API on Container Apps with Key Vault, Blob uploads, and logs
param location string = resourceGroup().location
param image string = 'ghcr.io/example/taskflow-api:1.4.0'

var suffix = uniqueString(resourceGroup().id)
var roles = {
  keyVaultSecretsUser: '4633458b-17de-408a-b874-0445c86b69e6'
  storageBlobDataContributor: 'ba92f5b4-2d11-453d-a403-e96b0029c9fe'
  storageBlobDelegator: 'db58b8e5-c6ad-4a2a-8342-4190687cbf4a'
}

// One identity for the API, created first so its roles exist before the app starts
resource apiId 'Microsoft.ManagedIdentity/userAssignedIdentities@2023-01-31' = {
  name: 'id-taskflow-api'
  location: location
}

resource logs 'Microsoft.OperationalInsights/workspaces@2023-09-01' = {
  name: 'log-taskflow-prod'
  location: location
  properties: {
    sku: { name: 'PerGB2018' }
    retentionInDays: 30
  }
}

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: 'sttaskflow${suffix}'
  location: location
  sku: { name: 'Standard_ZRS' }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    allowSharedKeyAccess: false // Entra ID and user delegation SAS only
    minimumTlsVersion: 'TLS1_2'
  }
}

resource blobs 'Microsoft.Storage/storageAccounts/blobServices@2023-05-01' = {
  parent: storage
  name: 'default'
}

resource uploads 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-05-01' = {
  parent: blobs
  name: 'uploads'
  properties: { publicAccess: 'None' }
}

resource vault 'Microsoft.KeyVault/vaults@2023-07-01' = {
  name: 'kv-taskflow-${take(suffix, 8)}'
  location: location
  properties: {
    tenantId: subscription().tenantId
    sku: { family: 'A', name: 'standard' }
    enableRbacAuthorization: true
    enablePurgeProtection: true
  }
}

resource readSecrets 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(vault.id, apiId.id, roles.keyVaultSecretsUser)
  scope: vault
  properties: {
    principalId: apiId.properties.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', roles.keyVaultSecretsUser)
  }
}

resource writeUploads 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(uploads.id, apiId.id, roles.storageBlobDataContributor)
  scope: uploads
  properties: {
    principalId: apiId.properties.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', roles.storageBlobDataContributor)
  }
}

resource signUploads 'Microsoft.Authorization/roleAssignments@2022-04-01' = {
  name: guid(storage.id, apiId.id, roles.storageBlobDelegator)
  scope: storage
  properties: {
    principalId: apiId.properties.principalId
    principalType: 'ServicePrincipal'
    roleDefinitionId: subscriptionResourceId('Microsoft.Authorization/roleDefinitions', roles.storageBlobDelegator)
  }
}

resource env 'Microsoft.App/managedEnvironments@2024-03-01' = {
  name: 'cae-taskflow-prod'
  location: location
  properties: {
    appLogsConfiguration: {
      destination: 'log-analytics'
      logAnalyticsConfiguration: {
        customerId: logs.properties.customerId
        sharedKey: logs.listKeys().primarySharedKey
      }
    }
  }
}

resource api 'Microsoft.App/containerApps@2024-03-01' = {
  name: 'taskflow-api'
  location: location
  identity: {
    type: 'UserAssigned'
    userAssignedIdentities: { '${apiId.id}': {} }
  }
  dependsOn: [readSecrets, writeUploads, signUploads]
  properties: {
    managedEnvironmentId: env.id
    configuration: {
      ingress: { external: true, targetPort: 3000 }
      secrets: [
        {
          name: 'mongodb-uri' // the value lives only in Key Vault
          keyVaultUrl: '${vault.properties.vaultUri}secrets/mongodb-uri'
          identity: apiId.id
        }
      ]
    }
    template: {
      containers: [
        {
          name: 'api'
          image: image
          resources: { cpu: json('0.5'), memory: '1Gi' }
          env: [
            { name: 'MONGODB_URI', secretRef: 'mongodb-uri' }
            { name: 'UPLOADS_ACCOUNT', value: storage.name }
            { name: 'AZURE_CLIENT_ID', value: apiId.properties.clientId }
          ]
        }
      ]
      scale: {
        minReplicas: 1
        maxReplicas: 10
        rules: [
          { name: 'http', http: { metadata: { concurrentRequests: '50' } } }
        ]
      }
    }
  }
}

output apiUrl string = 'https://${api.properties.configuration.ingress.fqdn}'
```

```bash
# deploy.sh: preview, then deploy into one resource group
az group create --name rg-taskflow-prod --location westeurope
az deployment group what-if --resource-group rg-taskflow-prod --template-file infra/azure/main.bicep
az deployment group create --resource-group rg-taskflow-prod --template-file infra/azure/main.bicep
```

The template compiles without warnings with Bicep CLI 0.49.2. Store the
secret `mongodb-uri` in the vault before the first deployment (someone
with the Key Vault Secrets Officer role runs
`az keyvault secret set`), otherwise the revision fails to start.
`what-if` shows every create, change, and delete before anything
happens.

### Upload URLs without a storage key

Because shared-key access is disabled, the API signs uploads with a
**user delegation key** obtained through its managed identity. The
browser then `PUT`s the file straight to Blob Storage with the header
`x-ms-blob-type: BlockBlob`:

```js
// src/uploads.js: short-lived upload URLs signed with a user delegation key (no account key)
import { randomUUID } from "node:crypto";
import { DefaultAzureCredential } from "@azure/identity";
import {
  BlobServiceClient,
  BlobSASPermissions,
  SASProtocol,
  generateBlobSASQueryParameters,
} from "@azure/storage-blob";

const account = process.env.UPLOADS_ACCOUNT;
const service = new BlobServiceClient(
  `https://${account}.blob.core.windows.net`,
  new DefaultAzureCredential(), // the managed identity in Azure, your az login locally
);

let cached; // a delegation key can live up to 7 days; ours lives 2 hours, refreshed hourly
async function delegationKey() {
  const now = Date.now();
  if (!cached || cached.refreshAt < now) {
    const key = await service.getUserDelegationKey(
      new Date(now - 5 * 60_000),
      new Date(now + 2 * 3_600_000),
    );
    cached = { key, refreshAt: now + 3_600_000 };
  }
  return cached.key;
}

export async function createUploadUrl(userId) {
  const blobName = `users/${userId}/${randomUUID()}`;
  const now = Date.now();
  const sas = generateBlobSASQueryParameters(
    {
      containerName: "uploads",
      blobName,
      permissions: BlobSASPermissions.parse("cw"), // create and write this one blob only
      startsOn: new Date(now - 60_000),            // tolerate small clock skew
      expiresOn: new Date(now + 10 * 60_000),
      protocol: SASProtocol.Https,
    },
    await delegationKey(),
    account,
  ).toString();
  return { blobName, url: `https://${account}.blob.core.windows.net/uploads/${blobName}?${sas}` };
}
```

Checked with `@azure/storage-blob` 12.34 and `@azure/identity` 4.14 on
Node 24. `DefaultAzureCredential` picks up the user-assigned identity
from `AZURE_CLIENT_ID`; the container also needs a CORS rule allowing
`PUT` from `https://app.example.com`.

### A subscription budget in Bicep

```text
// infra/azure/budget.bicep: a monthly cost budget for the whole subscription
targetScope = 'subscription'

param amount int = 200
param startDate string = '2026-12-01'
param alertEmail string = 'ops@example.com'

resource monthly 'Microsoft.Consumption/budgets@2024-08-01' = {
  name: 'taskflow-monthly'
  properties: {
    category: 'Cost'
    amount: amount
    timeGrain: 'Monthly'
    timePeriod: {
      startDate: startDate
    }
    notifications: {
      actual80: {
        enabled: true
        operator: 'GreaterThanOrEqualTo'
        threshold: 80
        thresholdType: 'Actual'
        contactEmails: [alertEmail]
      }
      forecast100: {
        enabled: true
        operator: 'GreaterThan'
        threshold: 100
        thresholdType: 'Forecasted'
        contactEmails: [alertEmail]
      }
    }
  }
}
```

Deploy it with `az deployment sub create --location westeurope
--template-file infra/azure/budget.bicep`. The amount is in the billing
currency, the start date must be the first of a month, and the budget
only alerts; it never stops resources.

### TaskFlow on Azure, end to end

![Diagram: TaskFlow on Azure. Users resolve app., api., and cdn.example.com through Azure DNS and send HTTPS to Azure Front Door Premium, a global anycast entry with TLS, WAF, caching, and host-based routing. Front Door routes app. to Static Web Apps serving the React build, api. to a Container Apps environment inside a virtual network, and cdn. to Blob Storage, where browsers upload with short-lived SAS URLs. The environment runs taskflow-api with 1 to 10 replicas on an HTTP scale rule and taskflow-worker with 0 to 5 replicas scaled on queue length, each with a managed identity and revisions for safe rollouts. The API queries Azure DocumentDB or MongoDB Atlas over a private endpoint, the worker receives jobs from the Service Bus queue exports, the apps read secrets from Key Vault and pull images from Container Registry by identity, Microsoft Entra ID issues the identities' tokens, and logs and traces go to Azure Monitor with Application Insights and Log Analytics.](taskflow-on-azure.svg)

| Need | Azure choice | Note |
|---|---|---|
| Domains | Azure DNS | Or keep DNS at the registrar or Cloudflare |
| Global entry, TLS, WAF | Front Door Premium | Private Link to origins keeps them off the internet |
| Web app | Static Web Apps | Or a Blob static website behind Front Door |
| API and export worker | Container Apps | Worker scales from zero on Service Bus queue length |
| Database | Azure DocumentDB, or MongoDB Atlas on Azure | Private endpoint, zone-redundant |
| Uploads | Blob Storage with user delegation SAS | Lifecycle rule moves old files to Cool |
| Secrets | Key Vault with RBAC | Read through the managed identity |
| Observability | Application Insights and Log Analytics | Set retention and a daily cap |

For a small budget, drop Front Door (Container Apps and Static Web Apps
have their own HTTPS endpoints and managed certificates), use one
Container Apps environment for both apps, and start the database on its
smallest tier.

## Best practices

- Design the hierarchy first: management groups for guardrails, one
  subscription per environment, one resource group per lifecycle.
- Assign roles to Entra groups, not individuals, at the narrowest scope
  that works; use Privileged Identity Management for just-in-time admin
  access.
- Use managed identities and workload identity federation; disable
  shared-key access on storage accounts where you can.
- Enforce regions, tags, and "no public endpoints" with Azure Policy.
- Write everything in Bicep or Terraform and run `what-if` or `plan` in
  pull requests.
- Prefer zone-redundant options (ZRS storage, zone-redundant databases,
  Container Apps environments with zone redundancy) for production.
- Read Azure Advisor and Service Health retirement notices monthly.

## In production

- **`AuthorizationFailed` on a deployment that worked yesterday.**
  *Detect:* the error names the action and scope. *Cause:* a role
  assignment was removed or the pipeline's identity changed. *Fix:*
  check `az role assignment list --assignee <id> --all`; grant the
  smallest role at the right scope.
- **`RequestDisallowedByPolicy`.** *Detect:* the error names the policy
  assignment. *Cause:* Azure Policy blocks the region, SKU, or a missing
  tag. *Fix:* comply (add the tag, change the region) or request a
  policy exemption with a reason and an expiry.
- **A new VM cannot reach the internet.** *Detect:* package installs
  and outbound API calls time out. *Cause:* a private subnet (the
  default for new VNets created with recent API versions) with no
  explicit outbound path. *Fix:* attach a NAT Gateway to the subnet.
- **A Container App revision never becomes healthy.**
  *Detect:* the revision shows `Failed` or keeps restarting; system logs
  mention secrets or probes. *Cause:* the Key Vault secret is missing or
  the identity lacks access, or the app listens on a different port than
  `targetPort`. *Fix:* check the role assignment, the secret name, and
  the port.
- **The bill keeps charging for a "stopped" VM.** *Detect:* compute
  meters continue. *Cause:* shut down inside the OS, not deallocated.
  *Fix:* `az vm deallocate`, or auto-shutdown schedules for dev VMs.
- **`QuotaExceeded` when scaling out.** *Detect:* deployment errors per
  VM family. *Cause:* regional vCPU quotas. *Fix:* request increases
  before launch and spread across VM families.

## Important terminology

- **Microsoft Entra ID:** Microsoft's identity service (formerly Azure
  Active Directory).
- **Tenant:** one Entra directory; subscriptions trust exactly one.
- **Subscription:** Azure's billing and isolation boundary.
- **Resource group:** a lifecycle container for resources in one
  subscription.
- **Azure Resource Manager (ARM):** the control-plane API every tool
  calls; ARM templates and Bicep describe its resources.
- **Managed identity:** an Entra identity for an Azure resource,
  without secrets.
- **Azure Policy:** rules that deny, audit, or modify requests.
- **Request unit (RU):** Cosmos DB's normalised cost of an operation.
- **SAS:** a signed URL granting limited, time-bound access to storage;
  a user delegation SAS is signed with Entra credentials, not the
  account key.

## Common mistakes and misconceptions

- Putting production and development in one subscription and relying
  on naming to keep them apart.
- Granting Owner at subscription scope to apps and pipelines.
- Storing storage account keys or connection strings in app settings
  instead of using managed identities and Key Vault.
- Building new work on retiring options (Linux Consumption, Front Door
  classic, Azure Cache for Redis).
- Assuming a region pair or zone redundancy is automatic for every
  service; each service and SKU states its own options.

## Revision questions

1. Describe the path from tenant to resource and say where you would
   assign a role that every production app should inherit.
2. What does Azure Resource Manager check, in order, before a resource
   is created?
3. Compare system-assigned and user-assigned managed identities. Why
   does the Bicep example use a user-assigned one?
4. Map these Azure services to AWS: App Service, Container Apps, Blob
   Storage, Cosmos DB, Front Door, Key Vault, Service Bus, Azure Monitor.
5. When would you choose App Service over Container Apps, and AKS over
   both?
6. A Cosmos DB container serves 500 point reads (1 KB, about 1 RU each)
   and 100 writes (about 5 RU each) per second at peak. How many RU/s do
   you provision, with 30% headroom? (Answer: 500 + 500 = 1,000 RU/s;
   with headroom about 1,300 RU/s.)
7. Which Azure services announced retirements that a new project should
   avoid, and what replaces each?
8. Why does a user delegation SAS need two different role assignments in
   the example?

## Further learning

- [Azure Resource Manager overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview)
- [Azure management groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview)
- [Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
- [Bicep documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview)
- [Azure Container Apps overview](https://learn.microsoft.com/en-us/azure/container-apps/overview)
- [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/)
- Next: [google cloud core services](google-cloud-core-services.md). Back to the [cloud providers overview](../cloud-providers.md).
