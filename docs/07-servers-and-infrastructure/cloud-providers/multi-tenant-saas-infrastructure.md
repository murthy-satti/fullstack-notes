# Multi-Tenant SaaS Infrastructure

A SaaS product serves many customers, called **tenants**, from one
codebase and one operations team. Multi-tenancy is the set of decisions
about what those tenants share: the same API servers, the same database,
the same network, the same cloud account, or none of these. Sharing makes
each tenant cheap to serve and quick to onboard; isolation keeps one
tenant's data, load, and failures away from the others and wins
enterprise and regulated customers. This lesson covers the tenancy models
(pool, bridge, and silo), isolation at each layer of the stack, noisy
neighbor controls, per-tenant encryption keys and data residency, tenant
routing and onboarding automation, per-tenant cost tracking, and how
TaskFlow moves one enterprise customer from the shared pool into its own
silo.

The network side builds on [VPCs, subnets, and CIDR planning](../cloud-networking/vpcs-subnets-and-cidr-planning.md)
and [NAT, private endpoints, and peering](../cloud-networking/nat-private-endpoints-and-peering.md);
account structure is in
[organizing accounts, environments, and resources](organizing-accounts-environments-and-resources.md).

## Why it matters

The worst SaaS incident is not an outage; it is one tenant seeing
another tenant's data. In a shared database that takes a single query
without a tenant filter. The second most common complaint is the noisy
neighbor: one tenant's import job or traffic spike slows everyone else.
Both are architecture problems, solved by layers of isolation that do not
depend on every developer remembering every rule.

The model also decides the business. Cost per tenant sets the price of
the cheapest plan; the time to onboard a tenant sets how fast sales can
close; and an enterprise customer that demands its own database, its own
encryption key, data in its own region, or private connectivity from its
VPC is a deal you can or cannot sign.

## Real-world usage

- **AWS SaaS Lens.** The Well-Architected
  [SaaS Lens](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html)
  defines the three models used across the industry: in the silo model
  "tenants are provided dedicated resources", in the pool model "tenants
  share resources", and the bridge model acknowledges "that SaaS
  businesses aren't always exclusively silo or pool". It adds that even a
  silo "still relies on a shared identity, onboarding, and operational
  experience", which is what separates SaaS from hosting a copy per
  customer.
- **AWS SaaS Architecture Fundamentals.** The
  [whitepaper](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/saas-architecture-fundamentals.html)
  (August 2022, now marked for historical reference) starts from the
  point that SaaS "is used to describe a business and delivery model", not
  only a technology.
- **Azure Architecture Center.** The
  [tenancy models guide](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models)
  says "Selecting a tenancy model isn't only a technical decision. It's
  also a commercial decision", separates logical tenants from deployments
  (also called stamps), and describes automated single-tenant,
  fully multitenant, vertically partitioned, and horizontally partitioned
  deployments.
- **Noisy neighbors.** Azure's
  [Noisy Neighbor antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor)
  defines it as "when one tenant's performance is degraded because of the
  activities of another tenant" and lists per-tenant monitoring, quotas
  through throttling and rate limiting, more shards or stamps, and
  restricting expensive operations as the provider's tools.

**Popular tools and providers:** AWS Organizations (account per tenant),
PrivateLink endpoint services, AWS KMS, Amazon Cognito; Azure Deployment
Stamps, Microsoft Entra External ID, Azure Key Vault, Azure Private Link
service; Google Cloud projects per tenant, Identity Platform
multi-tenancy, Cloud KMS, Private Service Connect; PostgreSQL row-level
security; MongoDB with tenant-scoped access; Kubernetes namespaces and
resource quotas; Terraform for per-tenant provisioning.

## How it works

### Tenants, users, and the two planes

A tenant is the unit you isolate and bill: usually a customer
organization in B2B (with many users), sometimes a person or family in
B2C. Every SaaS system splits into two planes:

- **Control plane:** shared by all tenants regardless of model. It holds
  the **tenant registry** (ID, plan, tier, region, deployment, key,
  status), onboarding and offboarding, identity, billing and metering,
  deployment pipelines, and operations dashboards.
- **Application plane:** the product itself (TaskFlow's API, workers,
  database), deployed once for all pooled tenants or once per siloed
  tenant.

### Pool, bridge, and silo

![Diagram: a control plane shared by every model (registry, onboarding, identity, billing, deployment, operations) manages three models. Pool: shared API tasks and one database with a tenantId on every row and RLS; lowest cost, isolation in code. Bridge: shared API tasks, a database per tenant; medium cost, data separated. Silo: API tasks and a database per tenant; highest cost, the whole stack isolated. An arrow runs from more sharing (cheaper, faster onboarding) to more isolation (per-tenant SLAs and keys, higher cost).](saas-tenancy-models.svg)

Isolation is a spectrum chosen **per layer and per tier**, not one
switch:

| Layer | Pool | Bridge (typical) | Silo |
|---|---|---|---|
| Identity and control plane | Shared | Shared | Shared |
| Compute (API, workers) | Shared services | Shared, or a dedicated pool for heavy tenants | Dedicated per tenant |
| Data | Shared tables with a tenant column | Schema or database per tenant | Database or cluster per tenant |
| Network | Shared VPC | Shared VPC | VPC per tenant (or per stamp) |
| Cloud account | Shared | Shared | Optionally an account, subscription, or project per tenant |
| Cost per tenant | Lowest | Medium | Highest |
| Onboarding | A registry row | A database or schema | A stack, built by a pipeline |

Most products pool their many small tenants and offer a silo tier for
the few that pay for it, which Azure calls a vertically partitioned
deployment.

### Isolation at each layer

**Application.** The tenant ID comes from the verified identity token
(a `tenant_id` claim issued by the identity provider), never from a URL
parameter or request body that a user controls. A request context
carries it, and a data-access layer adds it to every query, insert, and
aggregation, so a developer cannot forget it. Tests should try to read
another tenant's data and expect failure.

**Database.** The options, from most to least shared:

| Option | How tenants are separated | Strengths | Weaknesses |
|---|---|---|---|
| Shared schema, tenant column | `tenantId` on every row and first in every index | Cheapest, one migration, easy cross-tenant analytics | A missing filter leaks data; noisy neighbors; per-tenant restore is a filtered export |
| Shared schema plus row-level security (PostgreSQL) | The database adds `tenant_id = current_setting(...)` to every query | A second wall behind application code | PostgreSQL only; superusers and `BYPASSRLS` roles skip it |
| Schema per tenant | One schema each (PostgreSQL) | Separation, per-tenant restore | Migrations multiply; catalog grows with tenant count |
| Database per tenant | One database each, on shared servers | Per-tenant backup, restore, and users | Connection and object counts grow; fleet-wide changes need tooling |
| Cluster per tenant | Dedicated database servers | Full performance and key isolation | Highest cost; a fleet to operate |

MongoDB has no row-level security, so a shared collection depends on the
application's filter (and on `tenantId` leading each compound index for
performance); database-per-tenant lets MongoDB's role-based access
control scope a database user to one tenant's database.

**Compute.** Shared services scale for everyone. Heavy or premium tenants
can get a dedicated pool: their own ECS service or Kubernetes node pool,
with requests routed there by tenant, or a namespace with resource
quotas. Full silos run a separate deployment per tenant.

**Network.** Pooled tenants share one VPC. Silo tenants can get a VPC per
tenant or per stamp, planned in the same non-overlapping address space.
Enterprise customers often want to call the API privately from their own
VPC: publish the service as an **AWS PrivateLink endpoint service** (an
interface endpoint in the customer's VPC, a Network Load Balancer on your
side), an **Azure Private Link service**, or a **Google Private Service
Connect** service attachment. Address translation in between means the
customer's ranges may overlap yours.

**Account.** A cloud account, subscription, or project per silo tenant
is the strongest boundary: separate IAM, quotas, billing, and blast
radius, at the cost of managing many accounts through automation.

### Noisy neighbors

Sharing guarantees that one tenant can hurt the others; the controls
limit how much:

- **Per-tenant rate limits and quotas** by plan (requests per second,
  concurrent jobs, storage), answered with `429` and `Retry-After`.
- **Per-tenant or fair queues** for background work, so one tenant's
  import of 500,000 tasks waits in its own line.
- **Limits on expensive operations:** maximum query time, page size, and
  export size; heavy exports run asynchronously.
- **Dedicated capacity** for the largest tenants (a separate pool or
  silo), and more **stamps** when one deployment reaches its limits.
- **Per-tenant telemetry:** tenant ID on every metric, log line, and
  trace, so "the database is slow" becomes "tenant t-1007 runs 70% of
  the queries".

### Encryption keys and data residency per tenant

With **envelope encryption**, data is encrypted with data keys that are
themselves encrypted by a key in a key service (AWS KMS, Azure Key Vault,
Google Cloud KMS). A key per tenant gives three things: an audit trail of
each tenant's key use, a way for enterprise tenants to bring or control
their own key, and **crypto-shredding**: scheduling deletion of a
tenant's key (AWS KMS enforces a waiting period of 7 to 30 days) makes
its remaining encrypted data, including backups, unreadable.

**Data residency** puts a tenant's data in a region it chooses. The
registry records the region, and the router sends the tenant to a stamp
there; backups, logs, search indexes, queues, and support tooling must
stay in that region too, or the promise is only partly true.

### Routing requests to the right deployment

![Diagram: a user of tenant t-2001 sends HTTPS with a JWT to the API gateway, which verifies it; the tenant router reads the tenant_id claim and looks up the tenant registry (t-1001 pool in us-1, t-2001 silo in eu-1, with keys, status, and limits). Pool tenants go to the shared stamp in us-east-1 with per-tenant rate limits, tenant-scoped queries, and RLS; t-2001 goes to its silo in eu-west-1 with dedicated services, its own KMS key, EU-only data, and a PrivateLink service for its VPC.](saas-tenant-request-routing.svg)

Routing can use a hostname (`t-2001.app.example.com` mapped by DNS or the
CDN), a path, or a token claim resolved by a router; whichever is used,
the registry is the source of truth, and moving a tenant between
deployments is an update to one row once its data has moved.

### Onboarding, offboarding, and cost per tenant

**Onboarding** is a control-plane workflow, idempotent so a failed step
can be retried: create the registry row (status `provisioning`), create
the tenant in the identity provider, provision the tier's resources (for
a pool tenant only configuration; for a silo tenant a pipeline that runs
Terraform with the tenant's variables), create keys, DNS names, and
certificates, register billing, run a smoke test as the tenant, then set
the status to `active`. **Offboarding** runs it backwards: disable, export
data if the contract requires, delete resources, and schedule the key
deletion.

**Cost per tenant** is easy in a silo: tag every resource with the
tenant ID, activate it as a cost allocation tag, and the bill splits
itself. In a pool the bill is one shared number, so meter usage in the
application (requests, CPU time, storage bytes, jobs) per tenant and
divide the shared cost by each tenant's share: if tenant t-1007 used 42%
of the measured CPU time on the shared API stamp, it is assigned 42% of
that stamp's bill. Comparing that with what the tenant pays shows which
plans are profitable.

## When to use and when not to use

| Situation | Model | Why |
|---|---|---|
| A new product, many small customers | Pool everything | Lowest cost, one deploy, fastest iteration |
| Many small tenants and a few large ones | Pool plus a silo tier (vertical partition) | Pay for isolation only where it is sold |
| One component causes most of the load (often the database) | Bridge: shared app, database per tenant or per tenant group | Contains noisy neighbors where they occur |
| Regulated customers that require dedicated infrastructure | Silo, possibly an account per tenant | Physical separation is a contract term |
| Customers in several jurisdictions | Regional stamps, tenants pinned by the registry | Residency without forking the product |
| Consumer apps (B2C) | Pool | Millions of tiny tenants; silos make no sense |

## Practical examples

### Tenant-scoped data access with MongoDB (Node.js)

```js
// src/tenancy/tenant-scope.mjs: every MongoDB call carries the tenant ID, or it does not run
export class TenantScopedCollection {
  constructor(collection, tenantId) {
    if (!tenantId) throw new Error("tenantId is required");
    this.collection = collection;
    this.tenantId = tenantId;
  }

  // Merge the tenant into a filter; a filter that names another tenant is a bug, not a query
  #scope(filter = {}) {
    if ("tenantId" in filter && filter.tenantId !== this.tenantId) {
      throw new Error("cross-tenant filter rejected");
    }
    return { ...filter, tenantId: this.tenantId };
  }

  find(filter, options) {
    return this.collection.find(this.#scope(filter), options);
  }

  findOne(filter, options) {
    return this.collection.findOne(this.#scope(filter), options);
  }

  insertOne(doc) {
    return this.collection.insertOne({ ...doc, tenantId: this.tenantId });
  }

  // tenantId never changes: reject pipeline updates and any operator that names it ($set, $unset, $rename, ...)
  updateOne(filter, update) {
    const touchesTenant = (op) =>
      op && typeof op === "object" && ("tenantId" in op || Object.values(op).includes("tenantId"));
    if (Array.isArray(update) || Object.values(update).some(touchesTenant)) {
      throw new Error("tenantId is immutable");
    }
    return this.collection.updateOne(this.#scope(filter), update);
  }

  deleteOne(filter) {
    return this.collection.deleteOne(this.#scope(filter));
  }

  // Aggregations must start by matching the tenant, before any $lookup or $group.
  // Later $lookup, $unionWith, $out, and $merge stages can still reach other
  // collections without the tenant filter: allow-list stages, or scope those too.
  aggregate(pipeline = []) {
    return this.collection.aggregate([{ $match: { tenantId: this.tenantId } }, ...pipeline]);
  }
}

// Express middleware: the tenant comes from the verified token, never from the request body
export function tenantContext(db, registry) {
  return async (req, res, next) => {
    const tenantId = req.auth?.claims?.tenant_id; // set by your JWT verifier (the property name varies by library)
    const tenant = tenantId ? await registry.get(tenantId) : null;
    if (!tenant || tenant.status !== "active") {
      return res.status(403).json({ error: "unknown or inactive tenant" });
    }
    req.tenant = tenant;
    req.tasks = new TenantScopedCollection(db.collection("tasks"), tenant.id);
    next();
  };
}
```

Route handlers use `req.tasks.find({ status: "open" })` and never see the
raw collection. Create indexes with the tenant first
(`{ tenantId: 1, status: 1, dueAt: 1 }`) so every scoped query uses them.
The code was tested with Node.js 22 against a stub collection: filters,
inserts, and aggregations receive the tenant, a cross-tenant filter and
any update that sets, unsets, or renames `tenantId` (or uses a pipeline)
throw, and an unknown tenant gets `403`.

### Row-level security in PostgreSQL as a second wall

```sql
-- db/rls.sql: PostgreSQL row-level security as a second wall behind the application's filters
CREATE TABLE tasks (
  tenant_id  uuid        NOT NULL,
  id         bigint      GENERATED ALWAYS AS IDENTITY,
  title      text        NOT NULL,
  status     text        NOT NULL DEFAULT 'open',
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (tenant_id, id)
);

ALTER TABLE tasks ENABLE ROW LEVEL SECURITY;
ALTER TABLE tasks FORCE ROW LEVEL SECURITY; -- apply to the table owner too

-- current_setting(..., true) returns NULL when never set and '' after a transaction-local
-- setting ends on a pooled connection; NULLIF turns both into NULL, so a forgotten SET matches no rows
CREATE POLICY tenant_isolation ON tasks
  USING (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid)
  WITH CHECK (tenant_id = NULLIF(current_setting('app.tenant_id', true), '')::uuid);

-- The application connects as a role without BYPASSRLS
CREATE ROLE taskflow_app LOGIN NOBYPASSRLS;
GRANT SELECT, INSERT, UPDATE, DELETE ON tasks TO taskflow_app;

-- Per request, inside one transaction (set_config's third argument true = transaction-local)
BEGIN;
SELECT set_config('app.tenant_id', '6f1c2a54-3b0e-4c55-9a43-2f8d7e1b9c10', true);
SELECT id, title FROM tasks WHERE status = 'open';
COMMIT;
```

Setting the tenant per transaction matters with connection pools: a
session-level setting would leak to the next request that borrows the
connection. The statements parse with PostgreSQL's own parser. How a
backend-as-a-service product applies the same idea is in
[backend as a service](backend-as-a-service.md).

### Per-tenant rate limits by plan

```js
// src/tenancy/tenant-limits.mjs: a token bucket per tenant, sized by plan (in-memory, per instance)
const PLANS = {
  basic: { ratePerSecond: 20, burst: 40 },
  business: { ratePerSecond: 100, burst: 200 },
  enterprise: { ratePerSecond: 500, burst: 1000 },
};

export class TenantRateLimiter {
  constructor(now = () => Date.now()) {
    this.now = now;
    this.buckets = new Map(); // tenantId -> { tokens, updatedAt }
  }

  take(tenantId, plan) {
    const { ratePerSecond, burst } = PLANS[plan];
    const t = this.now();
    const b = this.buckets.get(tenantId) ?? { tokens: burst, updatedAt: t };
    // Refill for the time since the last request, never above the burst size
    b.tokens = Math.min(burst, b.tokens + ((t - b.updatedAt) / 1000) * ratePerSecond);
    b.updatedAt = t;
    const allowed = b.tokens >= 1;
    if (allowed) b.tokens -= 1;
    this.buckets.set(tenantId, b);
    // When refused, tell the client how long until one token is back
    const retryAfterSeconds = allowed ? 0 : Math.ceil((1 - b.tokens) / ratePerSecond);
    return { allowed, retryAfterSeconds };
  }
}

export function rateLimitByTenant(limiter) {
  return (req, res, next) => {
    const { allowed, retryAfterSeconds } = limiter.take(req.tenant.id, req.tenant.plan);
    if (allowed) return next();
    res.set("Retry-After", String(retryAfterSeconds));
    return res.status(429).json({ error: "tenant rate limit exceeded" });
  };
}
```

Tested with a fake clock: a basic tenant gets 40 requests at once, then
20 per second, and its burst does not touch another tenant's bucket. The
buckets live in one process; with several API instances keep them in
Redis, as shown in
[rate limiting and throttling](../../03-backend-development/backend-concepts/rate-limiting-and-throttling.md).

### Per-tenant keys, queues, and cost tags (Terraform)

```hcl
# tenants/tenants.tf: per-tenant keys, queues, and cost tags, driven by the tenant registry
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
  default_tags {
    tags = { app = "taskflow" }
  }
}

# Exported from the control plane's tenant registry (one entry per paying tenant)
variable "tenants" {
  type = map(object({
    tier = string # "pool" or "silo"
    plan = string # "basic", "business", "enterprise"
  }))
  default = {
    "t-1001" = { tier = "pool", plan = "business" }
    "t-2001" = { tier = "silo", plan = "enterprise" }
  }
}

# A key per tenant: envelope encryption and crypto-shredding on offboarding
resource "aws_kms_key" "tenant" {
  for_each                = var.tenants
  description             = "TaskFlow data key for tenant ${each.key}"
  enable_key_rotation     = true
  deletion_window_in_days = 30
  tags                    = { tenant_id = each.key, tier = each.value.tier }
}

resource "aws_kms_alias" "tenant" {
  for_each      = var.tenants
  name          = "alias/taskflow/tenant/${each.key}"
  target_key_id = aws_kms_key.tenant[each.key].key_id
}

# Enterprise tenants get their own job queue, so a burst cannot delay anyone else
resource "aws_sqs_queue" "tenant_jobs" {
  for_each                   = { for id, t in var.tenants : id => t if t.plan == "enterprise" }
  name                       = "taskflow-jobs-${each.key}"
  kms_master_key_id          = aws_kms_key.tenant[each.key].arn
  visibility_timeout_seconds = 300
  tags                       = { tenant_id = each.key, tier = each.value.tier }
}

# Turn the tenant_id tag into a cost allocation tag for Cost Explorer and billing reports
resource "aws_ce_cost_allocation_tag" "tenant_id" {
  tag_key = "tenant_id"
  status  = "Active"
}
```

Validated with Terraform 1.17.2 and AWS provider 6.74.0. In a real
control plane the `tenants` map is generated from the registry, and a
silo tenant's pipeline also creates its VPC, services, and database from
a module.

### TaskFlow: moving tenant t-2001 from the pool to a silo

An enterprise customer signs for dedicated infrastructure in the EU, its
own key, and private access from its VPC. The move, step by step:

1. **Provision the silo stamp** through the onboarding pipeline: a VPC in
   eu-west-1 from the address plan, the API and worker services, a
   dedicated MongoDB cluster, the tenant's KMS key, and a PrivateLink
   endpoint service the customer connects to.
2. **Copy the data**, per collection, filtered by tenant (the restore
   keeps the `taskflow.<collection>` namespaces):

    ```bash
    # copy-tenant.sh: export one tenant's documents from the pool and load them into its silo
    set -euo pipefail
    TENANT=t-2001
    for c in tasks projects comments attachments; do
      mongodump --uri="$POOL_URI" --db=taskflow --collection="$c" \
        --query="{\"tenantId\":\"$TENANT\"}" --archive="$TENANT-$c.archive" --gzip
      mongorestore --uri="$SILO_URI" --archive="$TENANT-$c.archive" --gzip
    done
    ```

3. **Catch up** changes made during the copy (a change stream on the
   pooled collections filtered by `tenantId`, or a short write freeze for
   that one tenant).
4. **Switch** the registry row for t-2001 to `tier: silo`,
   `stamp: eu-1`; the router sends its next request to the silo.
5. **Verify** with smoke tests as the tenant and by comparing document
   counts per collection.
6. **Remove** the tenant's documents from the pool after the agreed
   retention, and note that older pool backups still contain them until
   they expire.

Nothing in the application changes: the same code, scoped by tenant,
runs in both deployments.

## Best practices

- Take the tenant ID only from the verified token, carry it in the
  request context, and enforce it in a data-access layer.
- Add a second wall where the data store allows it (row-level security,
  per-tenant database users, tenant-scoped IAM credentials).
- Put the tenant ID on every log line, metric, and trace.
- Keep one codebase and one control plane for every tier; vary only
  configuration and infrastructure.
- Make onboarding and offboarding automated, idempotent workflows.
- Enforce per-tenant limits for requests, jobs, and expensive queries
  from day one.
- Use a key per tenant for sensitive data, and plan crypto-shredding.
- Keep residency complete: data, backups, logs, indexes, and support
  access in the tenant's region.
- Test isolation continuously with cross-tenant access tests.

## In production

- **A customer reports seeing another company's tasks.**
  *Detect:* support ticket or an automated cross-tenant test fails.
  *Cause:* a query path that bypassed the scoped data-access layer (often
  an aggregation, export, or search index). *Fix:* disable the path,
  audit access logs by tenant, notify as required, then route all access
  through the scoped layer and add RLS or per-tenant users as a second
  wall.
- **Every tenant slows down at 9:00 every Monday.**
  *Detect:* per-tenant metrics show one tenant's import dominating
  database time. *Cause:* no per-tenant limits or queues. *Fix:* move bulk
  jobs to per-tenant queues, cap concurrency per plan, and give the
  tenant a dedicated pool if it pays for one.
- **Fleet-wide migrations take days.**
  *Detect:* a schema change must run against hundreds of tenant
  databases. *Cause:* database-per-tenant without migration tooling.
  *Fix:* batch migrations by stamp, make them backward compatible, and
  track each tenant's schema version in the registry.
- **Onboarding sometimes leaves half-built tenants.**
  *Detect:* registry rows stuck in `provisioning`. *Cause:* a
  non-idempotent workflow that failed midway. *Fix:* a state machine with
  retries per step, idempotent resource creation, and an alarm on
  tenants stuck longer than expected.
- **The pooled stamp's bill grows, but nobody knows which tenants drive
  it.** *Detect:* cost per tenant is unknown. *Cause:* no usage metering
  in the shared tier. *Fix:* meter requests, CPU time, and storage per
  tenant and apportion the shared bill by measured share.
- **A "EU-only" tenant's data appears in a US log index.**
  *Detect:* an audit finds tenant identifiers in another region's logs.
  *Cause:* shared logging or support tooling outside the stamp. *Fix:*
  regional log and backup destinations per stamp, and residency checks
  in the onboarding pipeline.

## Important terminology

- **Tenant:** the unit of isolation and billing, usually a customer
  organization.
- **Control plane / application plane:** shared tenant management, and
  the product the tenants use.
- **Tenant registry:** the record of each tenant's plan, tier, region,
  deployment, keys, and status.
- **Pool, bridge, silo:** shared resources, a mix per layer, dedicated
  resources.
- **Deployment stamp:** one complete deployment of the application plane
  that hosts a set of tenants.
- **Noisy neighbor:** one tenant degrading others through shared
  resources.
- **Row-level security (RLS):** database policies that restrict which
  rows a session can see.
- **Envelope encryption:** encrypting data keys with a master key in a
  key service.
- **Crypto-shredding:** making data unreadable by deleting its key.
- **Data residency:** keeping a tenant's data in a chosen region.

## Common mistakes and misconceptions

- Reading the tenant ID from a header or body the client controls.
- Relying on developers to add `tenantId` to every query by hand.
- Treating isolation as one choice for the whole system instead of per
  layer and tier.
- Building a custom fork per enterprise customer and calling it SaaS.
- Giving every tenant a silo from day one and paying for idle stacks.
- Forgetting indexes, caches, search clusters, and backups when isolating
  or deleting a tenant's data.
- Shipping residency for the database only.

## Revision questions

1. Define pool, bridge, and silo, and explain why even a silo shares a
   control plane.
2. Where must the tenant ID come from, and how does a data-access wrapper
   prevent cross-tenant queries?
3. Compare a shared schema with a tenant column, schema per tenant, and
   database per tenant on cost, isolation, and migrations.
4. Why does PostgreSQL row-level security need `FORCE ROW LEVEL SECURITY`,
   a role without `BYPASSRLS`, and a transaction-local setting?
5. Calculation: a basic tenant has a burst of 40 and 20 requests per
   second. It sends 60 requests per second, starting with a full bucket.
   After how long are requests rejected, and how many per second are
   rejected after that? (The bucket drains at 60 - 20 = 40 per second, so
   it empties after 1 second; then 20 are accepted and 40 rejected each
   second.)
6. How does a per-tenant key enable crypto-shredding, and what still
   needs attention during offboarding?
7. Describe the steps to move one tenant from a pooled database to its
   own silo without changing application code.
8. How do you work out the cost of a pooled tenant when the cloud bill
   shows only shared resources?

## Further learning

- [AWS Well-Architected SaaS Lens: silo, pool, and bridge models](https://docs.aws.amazon.com/wellarchitected/latest/saas-lens/silo-pool-and-bridge-models.html)
- [AWS whitepaper: SaaS Architecture Fundamentals](https://docs.aws.amazon.com/whitepapers/latest/saas-architecture-fundamentals/saas-architecture-fundamentals.html)
- [Azure: Architect multitenant solutions](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/overview)
  and [tenancy models](https://learn.microsoft.com/en-us/azure/architecture/guide/multitenant/considerations/tenancy-models)
- [Azure: Deployment Stamps pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/deployment-stamp)
  and [Noisy Neighbor antipattern](https://learn.microsoft.com/en-us/azure/architecture/antipatterns/noisy-neighbor/noisy-neighbor)
- [PostgreSQL: Row security policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [AWS PrivateLink: share your services](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-share-your-services.html)
- Next: [cloud providers interview questions and answers](interview-questions-and-answers.md). Back to the [cloud providers overview](../cloud-providers.md).
