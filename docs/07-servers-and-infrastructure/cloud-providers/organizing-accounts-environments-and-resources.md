# Organizing Accounts, Environments and Resources

Every cloud gives you containers inside containers: AWS has an
organization of accounts grouped into organizational units (OUs), Azure a
tenant with management groups, subscriptions, and resource groups, Google
Cloud an organization with folders and projects. Which container holds an
environment, what each resource is called, and which tags it carries
decide how far a mistake spreads, who can touch production, and whether
anyone can read the bill.

This lesson places TaskFlow's dev, staging, and production on all three
clouds, works through a naming scheme and a tagging standard, enforces
both in code, turns tags into cost reports, and compares a small team's
setup with a large company's landing zone. The hierarchies are introduced
in [Azure core services](microsoft-azure-core-services.md#tenant-management-groups-subscriptions-resource-groups)
and [Google Cloud core services](google-cloud-core-services.md#organization-folders-projects-and-billing);
the first steps on a new AWS organization are in
[setting up an AWS account safely](../aws/aws-global-infrastructure-and-core-services.md#setting-up-an-aws-account-safely).

## Why it matters

- **Blast radius.** With dev and production in one account, a cleanup
  script, a wrong Terraform workspace, or a leaked dev key reaches
  production. In separate accounts, subscriptions, or projects the same
  mistake ends in `AccessDenied`, and "who can read production data?"
  becomes one list of group assignments.
- **Quotas belong to the container.** Lambda concurrency, vCPU quotas,
  and API rate limits are counted per account, subscription, or project:
  a staging load test in a shared account throttles production.
- **Names are forever.** Google Cloud project IDs can never be changed or
  reused, most Azure names are fixed at creation, and S3 bucket and Azure
  storage account names are global.
- **Spend nobody can attribute, nobody owns.** Allocation starts with
  accounts and tags; untagged spend lands in a pot every team assumes is
  someone else's.

## Real-world usage

- **AWS's recommended OUs.** The whitepaper
  [Organizing your AWS environment using multiple accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/recommended-ous-and-accounts.html)
  recommends Security and Infrastructure OUs, a Workloads OU for "both
  production and non-production environments", a Sandbox OU, and
  procedural OUs such as Suspended and Policy Staging.
- **Lighter landing zones.** Since AWS Control Tower landing zone 4.0
  (November 2025), integrations such as AWS Config and CloudTrail are
  optional, the OU structure is yours, and a
  [controls-only setup](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-control-tower-controls-dedicated-experience)
  applies Control Tower's guardrails without a full landing zone.
- **Azure separates environments by subscription.** Microsoft's
  [management group guidance](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-management-groups):
  "Don't create management groups for production, testing, and
  development environments. If necessary, separate these groups into
  different subscriptions in the same management group."
- **Google's foundation names.** The
  [enterprise foundations blueprint](https://docs.cloud.google.com/architecture/blueprints/security-foundations/summary)
  creates folders such as `fldr-production` and `fldr-nonproduction` and
  names projects `prj-<env code>-<description>-<random id>`, for example
  `prj-c-logging-a1b2`; the suffix exists because project IDs are global.
- **Required tags at plan time.** Since
  [20 November 2025](https://aws.amazon.com/about-aws/whats-new/2025/11/validate-enforce-required-tags-cloudformation-terraform-pulumi/),
  AWS tag policies can mark tags as required, and CloudFormation,
  Terraform, and Pulumi check them before creating anything.

**Popular tools and providers:** AWS Organizations, Control Tower,
Landing Zone Accelerator, IAM Identity Center; Azure Policy, Azure
landing zone modules; Google Cloud Organization Policy,
`terraform-example-foundation`; Terraform, OpenTofu, Pulumi, Cloud
Custodian; OpenCost and Kubecost.

## How it works

### Pick the environment boundary

| | AWS | Azure | Google Cloud |
|---|---|---|---|
| Hierarchy | Organization, OUs (5 levels), accounts | Tenant, management groups (6 levels), subscriptions, resource groups | Organization, folders (10 levels), projects |
| Environment boundary | Account | Subscription | Project |
| Environments grouped by | Prod and non-prod OUs under Workloads | Workload type (Corp, Online); environments side by side | Environment folders |
| Guardrails attach to | OUs: SCPs, RCPs, tag policies | Management groups: Azure Policy | Folders: organization policies, IAM |
| People get access at | Account, through permission sets | Subscription or resource group | Project or folder |

The boundary is the account, subscription, or project because identity,
quotas, and billing are scoped to it. A separate VPC separates packets,
not API calls: anyone allowed to call `DeleteBucket` in the account can
delete the production bucket without touching its VPC. AWS and Google
Cloud put environments in separate OUs or folders so non-production can
get looser guardrails; Azure's landing zone keeps them in one management
group so dev runs under the policies production will meet, with real
differences in per-subscription parameters or exemptions.

![Diagram: three columns place TaskFlow on each cloud. AWS: organization root, Security and Infrastructure OUs, a Workloads OU with a Prod OU (taskflow-prod) and a NonProd OU (taskflow-staging, taskflow-dev), and a Sandbox OU. Azure: tenant and intermediate root, Platform and Landing zones groups, an Online group holding the prod, staging, and dev subscriptions side by side, and a Sandboxes group. Google Cloud: organization, fldr-common, fldr-network, environment folders holding one project each, and an optional sandbox folder.](environment-placement-across-clouds.svg)

Two kinds of shared container appear early: **security** (a log archive
that receives every audit log and that workload admins cannot edit) and
**shared infrastructure** (network hub, CI runners, registry, DNS).
Preview environments per pull request live inside dev as stacks or
namespaces, not as new accounts; see
[preview environments](../../08-devops-and-deployment/deployment-strategies/environments-and-promotion.md#preview-environments-per-pull-request).

### Naming: permanent facts in names, the rest in tags

Microsoft's naming guide states the rule: "Include only information that
remains constant in the name. Use tags to capture other details."
Resource type, workload, environment, region (if there are several), and
an instance number go into names; owner and cost center change, so they
go into tags.

- **One spelling per environment:** `dev`, `staging`, `prod`. A
  `production` here and a `prd` there breaks every filter.
- **Global names need a prefix:** S3 buckets (outside the account
  regional namespace), Azure storage accounts and key vaults, and Google
  Cloud project IDs are unique across all customers.
- **Follow the strictest rule:** Azure storage account names allow only 3
  to 24 lowercase letters and digits, so they drop the hyphens.
- **Nothing secret or personal** in names or tags: both are plain text,
  readable by anyone with read access and copied into billing data.

| Thing | Pattern | dev | prod |
|---|---|---|---|
| AWS account | `<workload>-<env>` | `taskflow-dev` | `taskflow-prod` |
| Account root email | one mailbox per account | `aws-taskflow-dev@example.com` | `aws-taskflow-prod@example.com` |
| Azure subscription | `sub-<workload>-<env>` | `sub-taskflow-dev` | `sub-taskflow-prod` |
| Azure resource group | `rg-<workload>-<component>-<env>` | `rg-taskflow-app-dev` | `rg-taskflow-app-prod` |
| Azure storage account | `st<workload><env><nn>` | `sttaskflowdev01` | `sttaskflowprod01` |
| Azure key vault | `kv-<workload>-<env>-<nn>` | `kv-taskflow-dev-01` | `kv-taskflow-prod-01` |
| Google Cloud project ID | `<org>-<workload>-<env>` | `example-taskflow-dev` | `example-taskflow-prod` |
| S3 bucket | `<org>-<workload>-<env>-<purpose>` | `example-taskflow-dev-uploads` | `example-taskflow-prod-uploads` |
| DNS name | `<service>.<env>.<domain>`; prod at the apex | `api.dev.example.com` | `api.example.com` |

### A tagging standard

| Key | Example values | Why |
|---|---|---|
| `app` | `taskflow` | Groups every resource of a workload |
| `env` | `dev`, `staging`, `prod`, `sandbox` | Filters, policies, cost per environment |
| `owner` | `team-platform` | Who is asked and paged; a team, never a person |
| `cost-center` | `cc-1042` | Finance's code for chargeback |
| `data-class` | `public`, `internal`, `confidential`, `restricted` | Drives encryption, backup, access reviews |
| `managed-by` | `terraform` | Warns people off hand edits |
| `expires-on` | `2026-12-31` | Sandboxes only; read by the cleanup job |

Use lowercase keys with hyphens: AWS tag keys are case-sensitive, Azure
tag names are case-insensitive but values are not, and Google Cloud
labels allow only lowercase, so lowercase is the one spelling that works
everywhere.

| | AWS tags | Azure tags | Google Cloud labels |
|---|---|---|---|
| Per resource | 50 user tags | 50 per resource, resource group, subscription | 64 |
| Key length | 1 to 128 | Up to 512 (128 on storage) | 1 to 63, starts with a lowercase letter |
| Value length | 0 to 256 | Up to 256 | 0 to 63 |
| Inherited | No (propagation per service) | No (Azure Policy can copy them) | No; project labels reach billing data |

Because nothing inherits tags from its container, one environment per
account, subscription, or project is the most reliable label of all: the
container says `env`, and bills split by account, subscription, or
project with no tags. Tags then split costs inside a container (API
versus workers) and in shared ones. Google Cloud's separate **tags**
(Resource Manager tags) are inherited and can drive IAM and organization
policy conditions; labels cannot.

### Enforcing the standard

A tag standard that lives only in a wiki decays within weeks: console
clicks, service-created resources, and hurried applies arrive untagged.
Enforcement works in layers:

1. **Apply by default.** The Terraform AWS provider's `default_tags`
   and the Google provider's `default_labels` stamp every resource; the
   `azurerm` provider has no provider-wide default, so modules merge a
   `local.tags` map. Auto Scaling groups and ECS services need tag
   propagation turned on.
2. **Block at deploy.** AWS tag policies fix keys, case, and allowed
   values: `enforced_for` rejects tagging calls with a wrong value, and
   the keys in `report_required_tag_for` are checked before creation by
   the Terraform provider (`tag_policy_compliance`, version 6.22.0 or
   later), the CloudFormation hook
   `AWS::TagPolicies::TaggingComplianceValidator`, and a Pulumi policy
   pack. An SCP denying a create call when `aws:RequestTag/cost-center` is
   null stops console users too. Azure Policy's deny built-ins ("Require
   a tag on resource groups") reject the request. Google Cloud custom
   organization policy constraints can test `resource.labels` on
   supported resource types; a CI check of the plan covers the rest.
3. **Detect and fix.** AWS tag policy compliance reports and the Config
   rule `required-tags`; Azure Policy compliance with remediation tasks;
   Cloud Asset Inventory searches on Google Cloud.

A tag policy alone requires nothing: AWS notes that "untagged resources
don't appear as noncompliant in results". It standardizes the tags that
exist; the first two layers make them exist.

![Diagram: a grid of five stages, Define, Apply by default, Block at deploy, Detect and fix, and Allocate cost, with one row each for AWS, Azure, and Google Cloud naming the mechanism used at each stage. A dashed arrow returns from Allocate to Apply: report the untagged share of spend monthly and fix the source.](tag-governance-pipeline.svg)

### Cost allocation by account and tag

- **AWS.** Cost Explorer splits by linked account with no setup. Tags
  reach billing data only after the management account activates them as
  cost allocation tags: a key takes up to 24 hours to appear and up to 24
  more to activate. A backfill applies the activation to earlier months,
  up to twelve back, once per 24 hours. Cost categories map accounts and
  tags to teams; split-charge rules share common costs.
- **Azure.** Cost analysis groups by subscription, resource group, or
  tag. The **tag inheritance** setting (Enterprise Agreement, Microsoft
  Customer Agreement, partner Azure plans) copies subscription and
  resource group tags onto usage records, not onto resources, within
  about 24 hours.
- **Google Cloud.** The BigQuery billing export carries resource `labels`
  and `project.labels`, so labelling the project tags every line it
  bills.

Shared costs (network hub, shared cluster, support) need a rule, such as
by share of traffic or CPU. Report each team's share monthly (showback)
before billing its budget (chargeback); see
[tags, accounts, and cost allocation](../../08-devops-and-deployment/hosting-and-platforms/cost-optimization-and-cloud-bills.md#tags-accounts-and-cost-allocation).

### Networking, DNS, and access per environment

**Address space.** Each environment gets a VPC from a supernet that
overlaps nothing: TaskFlow production `10.20.0.0/16` from the production
block `10.16.0.0/12`, staging `10.36.0.0/16` and dev `10.40.0.0/16` from
the non-production block `10.32.0.0/12`, as in
[VPCs, subnets, and CIDR planning](../cloud-networking/vpcs-subnets-and-cidr-planning.md#planning-address-space-for-growth-peering-and-kubernetes).
A hub (AWS Transit Gateway, an Azure hub in the Connectivity
subscription, a Shared VPC host project per environment on Google Cloud)
routes every environment to shared services but never to each other.

**DNS.** Keep `example.com` in production or a DNS account and delegate
`dev.example.com` and `staging.example.com` to zones in their own
accounts, which then own their records and certificates; see
[delegating dev.example.com to another account](../domains-and-dns-configuration/authoritative-dns-hosting-and-dns-as-code.md#delegating-devexamplecom-to-another-account-terraform).
A cookie set with `Domain=example.com` is also sent to `dev.example.com`:
use host-only cookies, or a separate domain such as `example.net` for
non-production, so a compromised dev app cannot read production sessions.

**Access.** Assign groups, never people, per environment:

| Group | taskflow-dev | taskflow-staging | taskflow-prod |
|---|---|---|---|
| `taskflow-developers` | `Developer` | `Developer` | `ReadOnly` |
| `platform-oncall` | `Admin` | `Admin` | `Operator`; `Admin` just in time |
| CI deploy role (OIDC) | branch `main` | tag `v*` | tag `v*` plus approval |

On AWS these are IAM Identity Center groups mapped to permission sets
per account; on Azure, Entra groups with RBAC on the subscription and
Privileged Identity Management; on Google Cloud, groups bound on folders
or projects, with Privileged Access Manager. Role design is in
[identity and access management](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md).

### Sandboxes and budgets

A sandbox needs isolation (its own account, subscription, or project, no
route to production), cheap guardrails (allowed regions, no large
instance families), a budget, and automatic cleanup. Budgets only alert
unless something acts on them:

- **AWS** budget actions attach an SCP or IAM policy, or stop chosen EC2
  and RDS instances, at a threshold.
  [Innovation Sandbox on AWS](https://docs.aws.amazon.com/solutions/latest/innovation-sandbox-on-aws/solution-overview.html)
  leases pooled accounts with a budget or time limit, then wipes them
  with aws-nuke and returns them to the pool.
- **Azure** budgets notify action groups, which can run automation; a
  Sandboxes management group set as the default for new subscriptions
  catches personal and trial subscriptions.
- **Google Cloud** budgets publish to Pub/Sub; a function can disable
  billing on the project, which stops every service and may delete
  resources, so use it only for disposable projects.

### A small team versus a landing zone

| Aspect | Small team (TaskFlow today) | Large company |
|---|---|---|
| AWS | Management account; `taskflow-dev`, `-staging`, `-prod`; a few sandboxes; Identity Center; organization trail | Control Tower or Landing Zone Accelerator; Security, Infrastructure, Workloads, Sandbox, Suspended, Policy Staging OUs; vended accounts |
| Azure | One management group; three subscriptions; resource groups per component | Landing zone: Platform (Management, Connectivity, Identity, Security), Landing zones (Corp, Online), Sandboxes, Decommissioned; subscription vending |
| Google Cloud | Organization, two or three folders, a project per environment | Foundations blueprint: bootstrap, common, network, environment folders; project factory |
| Tags | Five keys in `default_tags`; a monthly untagged report | Tag policies, Azure Policy, CI checks, chargeback |
| Network | One VPC per environment, no peering | Hub and spoke with IP address management |
| Owner | One engineer, a few hours a month | A platform team |

Name the small setup's OUs and folders like the large layout, and growing
up means adding containers, not renaming them.

## When to use and when not to use

| Need | Use | Avoid |
|---|---|---|
| Keep dev mistakes out of production | Separate accounts, subscriptions, or projects | Separate VPCs or resource groups in one account |
| Many short-lived preview environments | Stacks or namespaces in the dev account | An account per pull request (closed accounts linger up to 90 days) |
| Free experimentation | Sandboxes with budgets and cleanup | Personal resources scattered through dev |
| Different guardrails for prod and non-prod | OUs or folders per environment (AWS, Google Cloud); per-subscription parameters (Azure) | Management groups per environment on Azure |
| Cost per team in a shared cluster | Labels plus OpenCost or Kubecost | An account per team for one cluster |

## Practical examples

### The organization and its tag dictionary (AWS)

The dictionary, saved as `org/tag-policy.json`. Each value may hold one
`*` wildcard, and `@@none` stops child policies from respelling a key:

```json
{
  "tags": {
    "env": {
      "tag_key": { "@@assign": "env", "@@operators_allowed_for_child_policies": ["@@none"] },
      "tag_value": { "@@assign": ["dev", "staging", "prod", "sandbox"] },
      "enforced_for": { "@@assign": ["ec2:ALL_SUPPORTED", "rds:ALL_SUPPORTED"] },
      "report_required_tag_for": { "@@assign": ["ec2:ALL_SUPPORTED", "rds:ALL_SUPPORTED", "s3:ALL_SUPPORTED"] }
    },
    "cost-center": {
      "tag_key": { "@@assign": "cost-center", "@@operators_allowed_for_child_policies": ["@@none"] },
      "tag_value": { "@@assign": ["cc-*"] },
      "report_required_tag_for": { "@@assign": ["ec2:ALL_SUPPORTED", "rds:ALL_SUPPORTED", "s3:ALL_SUPPORTED"] }
    },
    "data-class": {
      "tag_key": { "@@assign": "data-class" },
      "tag_value": { "@@assign": ["public", "internal", "confidential", "restricted"] }
    }
  }
}
```

`owner` follows the same shape with `team-*`. The OUs, a workload
account, and the attachment:

```hcl
# org/main.tf: OUs, a workload account, and the tag policy (run in the management account)
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 6.22" }
  }
}

provider "aws" {
  region = "us-east-1"
}

# The organization must have TAG_POLICY in its enabled policy types.
data "aws_organizations_organization" "this" {}

locals {
  root_id = data.aws_organizations_organization.this.roots[0].id
}

resource "aws_organizations_organizational_unit" "workloads" {
  name      = "Workloads"
  parent_id = local.root_id
}

resource "aws_organizations_organizational_unit" "env" {
  for_each  = toset(["Prod", "NonProd"])
  name      = each.key
  parent_id = aws_organizations_organizational_unit.workloads.id
}

resource "aws_organizations_account" "taskflow_prod" {
  name      = "taskflow-prod"
  email     = "aws-taskflow-prod@example.com" # one mailbox per account
  parent_id = aws_organizations_organizational_unit.env["Prod"].id
  role_name = "OrganizationAccountAccessRole"
  tags      = { env = "prod", owner = "team-platform", "cost-center" = "cc-1042" }

  lifecycle {
    ignore_changes = [role_name] # the API never returns it
  }
}

resource "aws_organizations_policy" "tags" {
  name    = "tag-standard"
  type    = "TAG_POLICY"
  content = file("${path.module}/tag-policy.json")
}

# Attach at the root so every OU, sandboxes included, inherits the dictionary.
resource "aws_organizations_policy_attachment" "tags" {
  policy_id = aws_organizations_policy.tags.id
  target_id = local.root_id
}
```

In each workload account the provider stamps the tags and fails the plan
when a required one is missing; the identity running Terraform needs
`tag:ListRequiredTags`:

```hcl
# workload/providers.tf: every resource in a TaskFlow account gets the standard tags
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = ">= 6.22" }
  }
}

variable "env" {
  type = string
  validation {
    condition     = contains(["dev", "staging", "prod"], var.env)
    error_message = "env must be dev, staging, or prod."
  }
}

provider "aws" {
  region = "us-east-1"

  # Fail the plan when a resource lacks a tag that the organization's
  # tag policy lists under report_required_tag_for.
  tag_policy_compliance = "error"

  default_tags {
    tags = {
      app           = "taskflow"
      env           = var.env
      owner         = "team-platform"
      "cost-center" = "cc-1042"
      "managed-by"  = "terraform"
    }
  }
}

resource "aws_s3_bucket" "uploads" {
  bucket = "example-taskflow-${var.env}-uploads"
  tags   = { "data-class" = "confidential" } # merged with default_tags
}
```

Roll a new required key out with `"warning"` (or in a Policy Staging OU)
first, then switch to `"error"` once plans are clean. On Google Cloud the
equivalent is labels at creation:
`gcloud projects create example-taskflow-prod --folder=<fldr-production-id> --labels=app=taskflow,env=prod,owner=team-platform,cost-center=cc-1042`.

### Require a tag and copy it down (Azure)

```bash
# azure/tag-guardrails.sh: require env on resource groups, copy it down to resources
set -euo pipefail
MG="<landing-zones-mg-id>"
SCOPE="/providers/Microsoft.Management/managementGroups/$MG"

# Built-in "Require a tag on resource groups" (deny)
az policy assignment create --name require-env-rg \
  --display-name "Require env on resource groups" --scope "$SCOPE" \
  --policy 96670d01-0a4d-4649-9c89-2d3abc0a5025 \
  --params '{ "tagName": { "value": "env" } }'

# Built-in "Inherit a tag from the resource group if missing" (modify);
# modify needs a managed identity that may write tags
az policy assignment create --name inherit-env \
  --display-name "Inherit env from the resource group" --scope "$SCOPE" \
  --policy ea3f2387-9b95-492a-a190-fcdc54f7b070 \
  --params '{ "tagName": { "value": "env" } }' \
  --mi-system-assigned --location westeurope \
  --identity-scope "$SCOPE" --role Contributor

# Modify acts on create and update only: remediate what already exists
az policy remediation create --management-group "$MG" --name inherit-env-existing \
  --policy-assignment "$SCOPE/providers/Microsoft.Authorization/policyAssignments/inherit-env"
```

Every resource group must now carry `env`, and resources take it from
their group unless they set their own. Repeat for `owner` and
`cost-center`, or bundle the assignments into one initiative.

### Cost per environment from the bill

On AWS, activate the keys, backfill, and group by tag:

```bash
# cost/cost-by-env.sh: run with management-account credentials
set -euo pipefail

# 1. Make the tag keys visible to billing (up to 24 h to appear, then up to 24 h to activate)
aws ce update-cost-allocation-tags-status --cost-allocation-tags-status \
  TagKey=env,Status=Active TagKey=cost-center,Status=Active TagKey=app,Status=Active

# 2. Apply the activation to earlier months: first day of a month, at most 12 months back
aws ce start-cost-allocation-tag-backfill --backfill-from 2026-01-01T00:00:00Z

# 3. Spend per env value for October; keys come back as env$prod, env$dev, ...
#    and env$ (empty value) collects spend that has no env tag
aws ce get-cost-and-usage --time-period Start=2026-10-01,End=2026-11-01 \
  --granularity MONTHLY --metrics UnblendedCost --group-by Type=TAG,Key=env \
  --query 'ResultsByTime[0].Groups[].[Keys[0],Metrics.UnblendedCost.Amount]' \
  --output text
```

On Google Cloud, query the BigQuery billing export. Credits are negative
amounts, so adding them gives the net cost; a `NULL` cost center is spend
on unlabelled resources:

```sql
-- cost/gcp-cost-by-env.sql: net cost per environment and cost center for one invoice month
SELECT
  (SELECT value FROM UNNEST(project.labels) WHERE key = 'env') AS env,
  (SELECT value FROM UNNEST(labels) WHERE key = 'cost-center') AS cost_center,
  ROUND(SUM(cost)
    + SUM(IFNULL((SELECT SUM(c.amount) FROM UNNEST(credits) AS c), 0)), 2) AS net_cost
FROM `example-billing.billing_export.gcp_billing_export_v1_XXXXXX_XXXXXX_XXXXXX`
WHERE invoice.month = '202610'
GROUP BY env, cost_center
ORDER BY net_cost DESC;
```

### A sandbox that locks itself at its budget (AWS)

Created in the management account for a budget scoped to one sandbox
account; running resources continue until the nightly cleanup:

```bash
# sandbox/sandbox-budget-action.sh: at 100% of a sandbox budget, attach a deny SCP to that account
set -euo pipefail
aws budgets create-budget-action \
  --account-id 111122223333 \
  --budget-name sandbox-dev01-monthly \
  --notification-type ACTUAL \
  --action-type APPLY_SCP_POLICY \
  --action-threshold ActionThresholdValue=100,ActionThresholdType=PERCENTAGE \
  --definition 'ScpActionDefinition={PolicyId=<deny-create-scp-id>,TargetIds=[<sandbox-account-id>]}' \
  --execution-role-arn arn:aws:iam::111122223333:role/budget-actions \
  --approval-model AUTOMATIC \
  --subscribers SubscriptionType=EMAIL,Address=platform-team@example.com
```

## Best practices

- One environment per account, subscription, or project from day one;
  splitting a shared one later costs far more.
- Write the naming and tagging standard once, as code: the tag policy,
  the Azure Policy assignments, the Terraform defaults.
- Tag by default, block missing tags at deploy, and report the untagged
  share of spend every month.
- Grant access to groups per environment; production write access is just
  in time and logged.
- Give every environment a non-overlapping address range and its own
  delegated DNS zone.
- Stage new guardrails (Policy Staging OU, Azure `DoNotEnforce` mode,
  Terraform `"warning"`) before enforcing them.

## In production

- **The untagged share of spend keeps growing.** *Detect:* `env$` in
  Cost Explorer, `NULL` rows in the BigQuery export. *Cause:* console
  resources, services that cannot tag on create, keys never activated.
  *Fix:* default tags in IaC; activate and backfill the keys.
- **Plans fail after a tag policy change.** *Detect:* the plan names the
  resource and the missing key. *Cause:* a key was added to
  `report_required_tag_for` while providers run in `"error"` mode.
  *Fix:* add it to `default_tags`; stage policy changes in warning mode.
- **One environment shows up as `Prod`, `prod`, and `production`.**
  *Detect:* three groups in a cost report. *Cause:* no allowed values,
  and AWS tags are case-sensitive. *Fix:* allowed values with
  `enforced_for`; retag with Tag Editor or Terraform.
- **A staging job wrote to the production bucket.** *Detect:* CloudTrail
  shows a staging role or key on a production resource. *Cause:* a
  shared account or long-lived keys. *Fix:* separate accounts and CI
  roles trusted only for their environment's branch or tag.
- **A sandbox ran up a large bill despite its alert.** *Detect:* the
  budget email fired days earlier. *Cause:* budgets only notify. *Fix:*
  a budget action that attaches a deny SCP, plus nightly cleanup.

## Important terminology

- **Landing zone:** a pre-built, governed multi-account or
  multi-subscription setup (identity, logging, network, guardrails) that
  workloads are placed into.
- **Organizational unit (OU), management group, folder:** the AWS, Azure,
  and Google Cloud containers that carry policies for the accounts,
  subscriptions, or projects inside them.
- **Account or subscription vending:** creating an account, subscription,
  or project from a request with its baseline applied automatically.
- **Cost allocation tag:** an AWS tag key activated so it appears in
  billing data.
- **Label:** Google Cloud's key-value pair for filtering and billing;
  Resource Manager tags are a separate, inherited mechanism.
- **Showback and chargeback:** reporting each team's costs to it, and
  billing them to its budget.

## Common mistakes and misconceptions

- "A tag policy makes tags mandatory." It standardizes tags that exist;
  only IaC checks of `report_required_tag_for` or an SCP block untagged
  creation.
- "Separate VPCs separate environments." Networks do not limit API calls.
- Creating Azure management groups called prod and dev.
- Putting a person's name in `owner`, or owner and cost center in names.
- Treating a budget as a spending cap.

## Revision questions

1. Why is a separate account, subscription, or project a stronger
   environment boundary than a separate VPC?
2. Where do TaskFlow's three Azure subscriptions go in a landing zone,
   and why not into management groups per environment?
3. The non-production supernet is `10.32.0.0/12` and each environment
   gets a `/16`. How many fit, and which is the last? (Answer:
   2^(16-12) = 16 networks, `10.32.0.0/16` to `10.47.0.0/16`.)
4. A shared NAT gateway processed 3.5 TB for production, 1 TB for
   staging, and 0.5 TB for dev. What share of its cost does each carry if
   split by bytes? (Answer: 3.5 / 5 = 70%, 1 / 5 = 20%, 0.5 / 5 = 10%.)
5. A tag policy with allowed `env` values is attached at the root, yet
   `env$` is a large group in Cost Explorer. Give two causes and fixes.
6. Why does `CostCenter` work as an AWS tag key but not as a Google Cloud
   label key?
7. An Azure modify policy was assigned, but last year's resources still
   lack `env`. Why, and what fixes it?

## Further learning

- [Organizing your AWS environment using multiple accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- [Tag policies in AWS Organizations](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_tag-policies.html)
- [Azure naming convention](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/azure-best-practices/resource-naming)
- [Policy definitions for tagging Azure resources](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-policies)
- [Google Cloud labels](https://docs.cloud.google.com/resource-manager/docs/labels-overview)
- [Export Cloud Billing data to BigQuery](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery)
- Next: [multi-tenant SaaS infrastructure](multi-tenant-saas-infrastructure.md). Back to the [cloud providers overview](../cloud-providers.md).
