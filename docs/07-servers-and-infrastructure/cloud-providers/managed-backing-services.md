# Where to Run Databases, Caches, Queues and Search

An application server rarely works alone. It leans on **backing
services**: a primary database, a cache such as Redis or Valkey, a queue
or event stream for background work, and often a search engine. Each of
them can run four ways: self-hosted on your own servers, as a managed
instance from a cloud provider, as a serverless service billed by use,
or from a specialist vendor's cloud (MongoDB Atlas, Confluent, Elastic,
Algolia). This lesson maps the options for each family across AWS,
Azure, Google Cloud, and independent providers, explains what you still
manage, how each scales and bills, where connection limits and
data-transfer charges bite, and which to pick per scenario.

How databases, Redis, and message queues work is covered in
[databases](../../04-databases/database-fundamentals.md),
[Redis](../../05-application-architecture/redis.md),
[caching](../../05-application-architecture/caching.md), and
[message queues](../../05-application-architecture/message-queues.md).
Detailed billing for RDS, Aurora, DynamoDB, Atlas, Supabase, Neon,
Firestore, Cosmos DB, Cloud SQL, ElastiCache, Upstash, and Redis Cloud
is in [managed databases](../../08-devops-and-deployment/hosting-and-platforms/managed-databases.md).
This page compares where to run all four families and why.

## Why it matters

Backing services hold the state, so they are the hardest part of an
application to move and the most expensive part to lose. Choosing where
they run decides who wakes up when a disk fills, how a traffic spike is
absorbed, and how the bill grows: a managed instance costs the same at
3 a.m. as at noon, while a serverless queue costs nothing when idle and
a great deal under a bug that loops.

Placement matters as much as the product: a database in another region
adds network time to every request and transfer charges to every byte,
and serverless functions can open hundreds of database connections in
seconds. Licences and product lists also change, so knowing the options
per family lets you choose deliberately.

## Real-world usage

- **Figma stayed on managed PostgreSQL.** In
  [How Figma's databases team lived to tell the scale](https://www.figma.com/blog/how-figmas-databases-team-lived-to-tell-the-scale/),
  Figma describes approaching the IOPS limits of Amazon RDS and choosing
  to shard horizontally at the application layer on RDS PostgreSQL
  rather than migrate to a new store, partly because the team had built
  years of expertise running "RDS Postgres in-house".
- **Licences reshaped the cache market.** The Linux Foundation
  [launched Valkey](https://www.linuxfoundation.org/press/linux-foundation-launches-open-source-valkey-community)
  in March 2024 as an open-source fork after Redis changed its licence,
  and Redis
  [added AGPLv3 as an option](https://redis.io/blog/agplv3/) in May 2025.
  Cloud providers now offer Valkey alongside or instead of Redis.
- **Search moved to foundations too.** AWS transferred OpenSearch to the
  [OpenSearch Software Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-opensearch-software-foundation-to-foster-open-collaboration-in-search-and-analytics)
  in September 2024, and Elastic
  [added AGPL](https://www.elastic.co/blog/elasticsearch-is-open-source-again)
  as a licence option for Elasticsearch the same year.
- **MongoDB compatibility became a category.** Amazon DocumentDB now
  supports
  [MongoDB 4.0, 5.0, and 8.0 compatibility](https://docs.aws.amazon.com/documentdb/latest/developerguide/compatibility.html),
  and Microsoft renamed vCore-based Cosmos DB for MongoDB to
  [Azure DocumentDB](https://devblogs.microsoft.com/cosmosdb/azure-documentdb-is-now-generally-available/),
  built on an open-source engine governed by the Linux Foundation.

**Popular tools and providers:** the managed databases, caches, queues,
and search services of AWS, Azure, and Google Cloud; MongoDB Atlas,
Neon, Supabase, PlanetScale, Turso, Upstash, Redis Cloud, Confluent
Cloud, CloudAMQP, Elastic Cloud, Algolia, Meilisearch, and Typesense.

## How it works

### Four ways to run a backing service

![Diagram: a grid of four operating models, with more operations bought from the provider towards the right. Self-hosted: you run everything, billed as VM and disk hours plus your time (PostgreSQL, MongoDB, Valkey, RabbitMQ, Kafka, OpenSearch on your VMs). Managed instance: you run schema, size, and connections while the provider patches, backs up, and fails over, billed in instance-hours doubled for HA (RDS, Cloud SQL, Azure flexible server, ElastiCache nodes, Azure Managed Redis, Amazon MQ, MSK, Service Bus Premium, OpenSearch domains). Serverless: you manage keys, limits, and the bill while capacity scales itself, billed by requests, data, or capacity units (Aurora Serverless v2, Neon, DynamoDB, ElastiCache Serverless, Upstash, SQS, SNS, Pub/Sub, MSK Serverless, OpenSearch and Elastic Serverless). Specialist SaaS: the vendor runs the whole service in a cloud region, billed by plan or usage (Atlas, PlanetScale, Supabase, Redis Cloud, Confluent Cloud, CloudAMQP, Algolia, Typesense Cloud).](backing-service-operating-models.svg)

Underneath, a managed instance is the same engine on servers the
provider runs for you; a serverless service is multi-tenant capacity
hidden behind an API with quotas; a specialist SaaS is the vendor's own
engine running in a cloud region you choose. Two rules hold across all
four. The data, its schema, indexes, and
access control remain yours. And the further right you go, the more the
bill follows usage rather than servers, which is cheap for small or
spiky loads and needs alarms for runaway ones.

### Connections, distance, and transfer charges

**Connection limits.** Relational databases allot memory per connection,
so each instance has a maximum. Eight API containers with pools of 20
open 160 connections; 300 concurrent function environments with two
each open 600, enough to exhaust a small instance in a spike. The fixes
are a pooler in front of the database (RDS Proxy on AWS, the built-in
PgBouncer of Azure Database for PostgreSQL flexible server, Neon's
pooled endpoint, Supabase's pooler) or HTTP-based drivers designed for
serverless callers (Neon's serverless driver, Upstash's REST API).
Sizing pools against the limit is worked through in
[managed databases](../../08-devops-and-deployment/hosting-and-platforms/managed-databases.md).

**Distance and transfer.** Every query is a network round trip, so the
location of a backing service relative to its callers is part of its
performance and its price:

![Diagram: the TaskFlow API in region A, zone a, calling a database in four possible places. Same zone: well under 1 ms per round trip and no transfer charge. Another zone in the same region: about 1 ms, with a per-GB charge each way on AWS and Google Cloud. Another region: tens of milliseconds and inter-region transfer billed per GB. Another cloud or a SaaS over the internet: tens of milliseconds and internet egress per GB, which a private link in the same region avoids. A worked example: a page that runs 30 queries one after another waits 30 x 0.5 ms = 15 ms in the same zone, but 30 x 40 ms = 1.2 seconds when the database is in another region.](backing-service-placement.svg)

Choose a vendor-run service (Atlas, Confluent Cloud, Elastic Cloud,
Redis Cloud) in the **same cloud provider and region** as the app, and
connect it with a private endpoint (AWS PrivateLink, Azure Private Link,
Google Private Service Connect, or VPC peering) rather than the public
internet (see
[NAT, private endpoints, and peering](../cloud-networking/nat-private-endpoints-and-peering.md)).
Writes to a replica in another zone are what make a managed database
highly available; reads can usually stay in the caller's zone.

### Relational databases

| Option | What it is | Distinctive points |
|---|---|---|
| Amazon RDS, Aurora | Managed PostgreSQL, MySQL, and others; Aurora with a distributed storage layer and Serverless v2 | Mature, Multi-AZ, Aurora DSQL for active-active multi-region SQL |
| Azure SQL Database, Azure Database for PostgreSQL and MySQL (flexible server) | Managed SQL Server and open-source engines | Serverless and Hyperscale tiers for SQL Server; built-in PgBouncer for PostgreSQL |
| Google Cloud SQL, AlloyDB, Spanner | Managed MySQL, PostgreSQL, SQL Server; PostgreSQL-compatible AlloyDB; global Spanner | AlloyDB for demanding PostgreSQL, Spanner for global strong consistency |
| Neon | Serverless PostgreSQL with separate storage and compute | Scale to zero, branches per pull request |
| Supabase | A PostgreSQL database per project plus auth, storage, and APIs | A Postgres you can reach directly, with a platform around it |
| PlanetScale | Managed PostgreSQL and Vitess (MySQL), plus Neki for sharded PostgreSQL | Single-node to sharded; Metal options on local NVMe |
| Turso | Hosted databases built on an SQLite-compatible engine with sync to local replicas | Embedded reads next to the app, small per-tenant databases |
| Self-hosted PostgreSQL | PostgreSQL on VMs, with Patroni or a Kubernetes operator such as CloudNativePG | Every extension and version; you run failover and backups |

PlanetScale's Metal options put the database on the server's local NVMe
for latency (see [disks, RAID, and IOPS](../storage/disks-raid-and-iops.md)),
relying on replication rather than network volumes for durability.

### MongoDB and document databases

TaskFlow uses MongoDB, so the choice is between the real engine and
compatible ones:

| Option | Engine | Use it when | Watch for |
|---|---|---|---|
| MongoDB Atlas | MongoDB itself, run by MongoDB on AWS, Azure, or Google Cloud | You want every MongoDB feature (Atlas Search, Vector Search, change streams, the latest versions) on any cloud | Dedicated tiers cost more than a small self-hosted VM |
| Amazon DocumentDB | AWS's own engine with MongoDB API compatibility (4.0, 5.0, 8.0) | You are all-in on AWS and your queries fit the compatibility list | Functional differences: test aggregations, indexes, and drivers |
| Azure DocumentDB | Open-source DocumentDB engine, formerly Cosmos DB for MongoDB vCore | You are on Azure and want a MongoDB-compatible vCore database | A different engine from MongoDB; test |
| Firestore with MongoDB compatibility | Firestore's serverless storage with a MongoDB API (Enterprise edition) | Serverless billing on Google Cloud for MongoDB drivers | Per-operation pricing; feature coverage |
| Self-hosted MongoDB | MongoDB Community Server (SSPL) or Percona Server for MongoDB on VMs or Kubernetes | Full control and a team that runs replica sets | Backups, upgrades, and failover are yours |

"Compatible" means the wire protocol and most commands work; it does not
mean identical behaviour. Run the application's own test suite against
the target before migrating.

### Redis and Valkey caches

| Option | What it is | Notes |
|---|---|---|
| Amazon ElastiCache | Valkey, Redis OSS, or Memcached on nodes, or ElastiCache Serverless | Valkey is the lower-priced engine on ElastiCache |
| Amazon MemoryDB | Durable Valkey- and Redis-compatible database | For data that must survive a restart without a separate database |
| Google Memorystore | Memorystore for Valkey (cluster mode enabled or disabled), for Redis Cluster, for Redis, and for Memcached | Inside your VPC |
| Azure Managed Redis | Redis Enterprise software as a first-party Azure service | Replaces Azure Cache for Redis (retiring in 2027 and 2028) |
| Upstash | Serverless Redis-compatible store billed per request, over TCP or HTTP | Functions and edge runtimes |
| Redis Cloud | Redis's own service on AWS, Azure, or Google Cloud | Redis modules and active-active replication |
| Self-hosted Valkey | BSD-licensed Valkey on a VM or in a cluster | Cheapest; you handle persistence and failover |

A cache is not the system of record: size it for the working set, set
TTLs, and expect it to be flushed (see
[Redis as a cache](../../05-application-architecture/redis/redis-as-a-cache.md)).

### Queues, pub/sub, and streams

| Job | AWS | Azure | Google Cloud | Independent and self-hosted |
|---|---|---|---|---|
| Work queue (one consumer per message) | SQS (standard, FIFO) | Service Bus queues, Queue Storage | Pub/Sub pull subscriptions, Cloud Tasks | CloudAMQP (RabbitMQ), Upstash QStash (HTTP), RabbitMQ |
| Fan-out and events | SNS, EventBridge | Service Bus topics, Event Grid | Pub/Sub, Eventarc | RabbitMQ exchanges |
| Event stream (replayable log) | Kinesis Data Streams, MSK (Standard or Express brokers, or Serverless) | Event Hubs (with a Kafka endpoint) | Managed Service for Apache Kafka | Confluent Cloud (Basic, Standard, Enterprise, Dedicated, Freight), Redpanda, Apache Kafka |
| Protocol broker (AMQP, MQTT, JMS) | Amazon MQ (RabbitMQ or ActiveMQ) | Service Bus (AMQP 1.0) | (use a partner) | CloudAMQP, self-hosted RabbitMQ |

The serverless queues (SQS, Pub/Sub, Service Bus Standard) bill per
request or per data volume and have no idle cost; Kafka-class streams
bill per broker-hour, partition, or capacity unit and suit high, steady
throughput. Upstash no longer offers Kafka: its current products are
Redis, QStash, Workflow, Vector, Search, Box, and Blob. Delivery
guarantees and patterns are in
[cloud queues: SQS and SNS](../../05-application-architecture/message-queues/cloud-queues-sqs-and-sns.md)
and [Apache Kafka](../../05-application-architecture/message-queues/apache-kafka.md).

### Search

| Option | What it is | Pricing model in words | Fits |
|---|---|---|---|
| Amazon OpenSearch Service | Managed OpenSearch domains, or OpenSearch Serverless measured in OpenSearch Compute Units | Instance-hours and storage; Serverless bills OCUs for indexing and search separately, with a minimum even when idle | Logs, observability, full-text and vector search on AWS |
| Elastic Cloud | Elasticsearch from Elastic, hosted or serverless, on all three clouds | Hosted by capacity; Serverless by usage | Full Elastic stack and features |
| Algolia | A search SaaS with an API and front-end widgets | Per search request and stored records | Site and e-commerce search with little operations |
| Meilisearch, Typesense | Open-source, typo-tolerant search engines with their own clouds | Self-hosted on a VM, or a plan in their cloud | Product and docs search, small teams |
| Atlas Search | Lucene-based search inside MongoDB Atlas | Part of the Atlas cluster | MongoDB apps that want search without a second store |
| PostgreSQL full-text and pgvector | Search features inside the database you already run | No extra service | Modest search and vector needs |
| Foundry IQ (Azure AI Search) | Azure's managed full-text, vector, and agentic retrieval service | Dedicated service tiers or serverless pricing | Search and RAG on Azure |

Start with the database's own search (PostgreSQL, Atlas Search) and add a
dedicated engine when relevance tuning, facets, or scale demand it; every
extra store needs a sync pipeline and a rebuild plan.

### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| Self-hosted on VMs or Kubernetes | Upstream engines on your servers | Everything above the hardware | Manual | VM, disk, and your time | Open source | Lowest money cost at steady scale, every feature | Backups, failover, upgrades, on-call | Low |
| Hyperscaler managed instances | RDS, Cloud SQL, Azure flexible server, ElastiCache nodes, MSK, OpenSearch domains | Size, schema, connections | Resize, replicas | Instance-hours, doubled for HA | Limited trials | Same cloud as the app, private networking, mature | Paying for idle, sizing work | Low to medium |
| Hyperscaler serverless | Aurora Serverless v2, DynamoDB, SQS, Pub/Sub, ElastiCache Serverless, OpenSearch Serverless | Data model, limits | Automatic | Per request, data, or capacity units | Some monthly free usage | No idle servers, scales with spikes | Runaway bills, quotas, minimums | Medium to high |
| Vendor clouds | Atlas, Confluent Cloud, Elastic Cloud, Redis Cloud | Plan, data model, network link | Plan or cluster size | Plan plus usage | Free tiers or credits | The full upstream engine on any cloud | Another contract, private link setup | Low to medium (upstream APIs) |
| Developer-friendly serverless | Neon, Supabase, PlanetScale, Turso, Upstash | Schema, limits | Automatic or plan-based | Usage or plan | Yes, small free plans | Fast start, branching, HTTP access | Region choice, newer services | Low to medium |
| Search SaaS | Algolia, Meilisearch Cloud, Typesense Cloud | Index settings | Plan | Requests, records, or plan | Small free plans | Relevance without operations | A second store to sync | Medium |

**Cheaper to more expensive for a small, always-on app** (relative):
free tiers (Atlas Free, Neon, Supabase, Upstash) < self-hosted on the
app's own VM (money only; your time is extra) < serverless services at
low traffic (DynamoDB on demand, SQS, Upstash, Neon) < one small managed
instance (RDS, Cloud SQL, an ElastiCache node) < managed instances with
high availability (two copies) < vendor dedicated tiers and provisioned
streaming (Atlas Dedicated, Confluent Standard and above, MSK, Elastic
Cloud). At steady high load the order changes: per-request billing can
cost more than a well-used instance, so compare at your real volume.

## When to use and when not to use

Buy operations where the team is thin: a managed or serverless service
removes patching, backups, and failover that most product teams should
not build. Self-host only with database skills and on-call cover, or at
a scale where the managed premium is large. Use a vendor's own cloud
when you need the complete upstream engine, and keep it in your cloud
and region. Avoid a backing service in a different region or cloud from
its callers, a specialist store added before the database's own
features run out, and serverless services without budget alarms.

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | Free tiers: Atlas Free or Neon, Upstash, and the database's own search | One VM running PostgreSQL or MongoDB and Valkey | No bill, nothing to patch; the VM teaches operations |
| Early startup | The hyperscaler's managed database (or Atlas in the same region), a serverless queue (SQS, Pub/Sub, Service Bus), a small managed cache | Supabase or Neon plus Upstash | Little operations, private networking, room to grow |
| Steady high traffic | Managed instances with commitments, Atlas Dedicated, Kafka-class streams sized to the load | Self-hosted on dedicated servers with a team that runs them | Instance billing beats per-request billing at steady volume |
| Spiky traffic | DynamoDB on demand, Aurora Serverless v2 or Neon, SQS or Pub/Sub, ElastiCache Serverless | A managed instance sized for peaks with a pooler | Capacity follows the spike; nothing idles at night |
| Global audience | A single-region primary with read replicas or caches near users; Aurora DSQL, Spanner, or Cosmos DB only for multi-region writes | Atlas Global Clusters | Multi-region writes cost latency and money; most apps need regional reads only |
| Compliance-heavy (healthcare) | Services covered by the provider's BAA ([AWS](https://aws.amazon.com/compliance/hipaa-compliance/), [Azure](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-hipaa-us), [Google Cloud](https://cloud.google.com/security/compliance/hipaa)), or [MongoDB Atlas](https://www.mongodb.com/products/platform/trust/hipaa) | Self-hosted inside the covered cloud account | Contracts, encryption, audit logs, and private networking; check each service is in scope |
| Heavy data transfer | Backing services in the same region and zone as the app, reached privately | Self-hosted next to the app | Cross-zone, cross-region, and internet transfer are billed per GB |
| Team with no ops people | Fully managed or serverless for every family | A vendor cloud for MongoDB (Atlas) | Nobody runs failover, upgrades, or restores by hand |

![Diagram: a decision tree for one backing service. If the team will run it, with skills and on-call, self-host on VMs or Kubernetes operators: cheapest at steady scale, but backups, failover, and upgrades are yours. Otherwise, if the load is spiky, idle at night, or tiny, use a serverless service such as Aurora Serverless v2, Neon, DynamoDB, Upstash, SQS, or Pub/Sub. Otherwise, if you need the full upstream engine and features, use the vendor's own cloud, such as Atlas, Confluent, Elastic, or Redis Cloud, in your cloud and region. Otherwise, if the app is already on a hyperscaler, use that cloud's managed service, such as RDS, Cloud SQL, Azure flexible server, ElastiCache, or SQS. Otherwise use the managed databases of the provider the app runs on, or Supabase or Neon. On every branch: same region as the app, private connectivity, connection limits, tested restores, and an exit path.](backing-services-decision-tree.svg)

## Practical examples

### TaskFlow's backing services at three stages

| Service | MVP | Growth on AWS | Larger scale |
|---|---|---|---|
| Database | Atlas Free or MongoDB on the VPS | Atlas Dedicated in the same region over PrivateLink, or DocumentDB after testing | Atlas with sharding or Global Clusters |
| Cache and sessions | None, or Valkey on the VPS | ElastiCache Serverless (Valkey) | ElastiCache nodes with reserved pricing |
| Export jobs | In-process with a database lock | SQS with a dead-letter queue | SQS, or MSK if events feed several consumers |
| Search | MongoDB text indexes | Atlas Search | Atlas Search, or OpenSearch for logs and analytics |

### A serverless cache and a job queue on AWS (Terraform)

```hcl
# backing-services.tf: a serverless Valkey cache and an export job queue with a dead-letter queue for TaskFlow
variable "private_subnet_ids" {
  type = list(string)
}

variable "cache_security_group_id" {
  type = string
}

# Valkey on ElastiCache Serverless: no nodes to size; billed for data stored and processing units used
resource "aws_elasticache_serverless_cache" "sessions" {
  engine             = "valkey"
  name               = "taskflow-sessions"
  subnet_ids         = var.private_subnet_ids
  security_group_ids = [var.cache_security_group_id]

  # Upper limits cap the bill if a bug floods the cache
  cache_usage_limits {
    data_storage {
      maximum = 5
      unit    = "GB"
    }
    ecpu_per_second {
      maximum = 5000
    }
  }

  snapshot_retention_limit = 1
  daily_snapshot_time      = "03:00"
}

resource "aws_sqs_queue" "exports_dlq" {
  name                      = "taskflow-exports-dlq"
  message_retention_seconds = 1209600 # 14 days to inspect failed jobs
}

resource "aws_sqs_queue" "exports" {
  name                       = "taskflow-exports"
  visibility_timeout_seconds = 900 # longer than the slowest export job
  receive_wait_time_seconds  = 20  # long polling: fewer empty, billed receives
  redrive_policy = jsonencode({
    deadLetterTargetArn = aws_sqs_queue.exports_dlq.arn
    maxReceiveCount     = 5
  })
}

resource "aws_sqs_queue_redrive_allow_policy" "exports_dlq" {
  queue_url = aws_sqs_queue.exports_dlq.id
  redrive_allow_policy = jsonencode({
    redrivePermission = "byQueue"
    sourceQueueArns   = [aws_sqs_queue.exports.arn]
  })
}

output "cache_endpoint" {
  value = aws_elasticache_serverless_cache.sessions.endpoint[0].address
}

output "exports_queue_url" {
  value = aws_sqs_queue.exports.url
}
```

The usage limits turn a runaway loop into throttling instead of a large
bill. ElastiCache Serverless always encrypts in transit, so clients
connect with `rediss://` and the endpoint above.

### The same services on a laptop

Development should use the same engines and protocols as production, so
switching provider is configuration, not code:

```yaml
# compose.yaml: the same backing services TaskFlow uses in the cloud, on a laptop
services:
  mongo:
    image: mongo:8.0
    ports: ["127.0.0.1:27017:27017"]
    volumes: [mongo-data:/data/db]

  valkey:
    image: valkey/valkey:9.0
    command: ["valkey-server", "--maxmemory", "256mb", "--maxmemory-policy", "allkeys-lru"]
    ports: ["127.0.0.1:6379:6379"]

  queue:
    image: softwaremill/elasticmq-native:1.7.1 # speaks the SQS API on port 9324
    ports: ["127.0.0.1:9324:9324"]

  search:
    image: getmeili/meilisearch:v1.58
    environment:
      # Laptop only: anywhere else, load the key from an env file or a secret store
      MEILI_MASTER_KEY: dev-only-master-key-change-me
    ports: ["127.0.0.1:7700:7700"]
    volumes: [meili-data:/meili_data]

volumes:
  mongo-data:
  meili-data:
```

```bash
# .env.local: the app reads only these variables; production values come from the secret store
MONGODB_URI=mongodb://127.0.0.1:27017/taskflow
VALKEY_URL=redis://127.0.0.1:6379
SQS_ENDPOINT=http://127.0.0.1:9324
SEARCH_URL=http://127.0.0.1:7700

# create the local queue once (the AWS CLI works against ElasticMQ)
aws sqs create-queue --endpoint-url http://127.0.0.1:9324 --queue-name taskflow-exports
```

In production the same variables point at Atlas, ElastiCache
(`rediss://<cache-endpoint>:6379`), the real SQS endpoint, and the
chosen search service.

## Best practices

- Choose per family: the database, cache, queue, and search can each
  sit in a different operating model.
- Keep every backing service in the app's region, reached privately, and
  put latency-critical reads in the caller's zone.
- Put a pooler or an HTTP driver between serverless code and relational
  databases, and alarm on connection counts.
- Set usage limits and budget alarms on serverless and per-request
  services.
- Prefer upstream engines and standard protocols (PostgreSQL, the
  MongoDB wire protocol, Redis protocol, AMQP, Kafka) so you can move.
- Test compatible engines (DocumentDB, Azure DocumentDB, Firestore's
  MongoDB API) with the real test suite before migrating.
- Use the database's own search and queue features first, and restore
  backups on a schedule whatever the provider promises.

## In production

- **The database refuses connections during a traffic spike.**
  *Detect:* "too many connections" errors while function or container
  counts climb. *Cause:* every instance opens its own pool. *Fix:* add
  RDS Proxy, PgBouncer, or the provider's pooler; shrink per-instance
  pools; cap concurrency.
- **p95 latency doubled after moving the database to a SaaS.**
  *Detect:* traces show each query taking tens of milliseconds of
  network time. *Cause:* the service runs in another region or is
  reached over the internet. *Fix:* redeploy it in the app's cloud and
  region and connect over a private endpoint.
- **A queue bill jumps overnight.**
  *Detect:* request counts on SQS or Pub/Sub rise with no traffic.
  *Cause:* a consumer that fails and retries forever, or short polling.
  *Fix:* a dead-letter queue with a receive limit, long polling, and an
  alarm on queue age and request count.
- **The cache evicts hot keys and the database load triples.**
  *Detect:* cache hit ratio falls and database CPU rises together.
  *Cause:* the cache is smaller than the working set, or the serverless
  usage limit is too low. *Fix:* size for the working set, review TTLs,
  and raise limits deliberately.
- **A migration to a MongoDB-compatible service breaks some queries.**
  *Detect:* errors on specific aggregation stages or index types.
  *Cause:* functional differences in the compatible engine. *Fix:* run
  the full test suite against the target first, or stay on MongoDB
  itself (Atlas or self-hosted).

## Important terminology

- **Backing service:** a service an application uses over the network,
  such as a database, cache, queue, or search engine.
- **Managed instance:** a database or broker on servers the provider
  operates for you, billed by size and time.
- **Serverless (usage-based) service:** capacity hidden behind an API,
  billed by requests, data, or capacity units.
- **Vendor cloud:** the software vendor's own managed service (Atlas,
  Confluent Cloud, Elastic Cloud, Redis Cloud).
- **Connection pooler:** a proxy that multiplexes many client connections
  onto fewer database connections.
- **Wire-protocol compatibility:** a different engine that accepts the
  same client protocol, such as DocumentDB for MongoDB drivers.
- **Event stream:** a replayable, partitioned log (Kafka, Kinesis, Event
  Hubs), unlike a queue that deletes consumed messages.

## Common mistakes and misconceptions

- Picking a database by its free tier and discovering the paid tier's
  price at launch.
- Running the database in a different region or cloud from the API.
- Treating "MongoDB-compatible" or "Redis-compatible" as identical.
- Using a cache as the only copy of data.
- Adding Kafka where a simple queue would do.
- Leaving serverless services without usage limits or alarms.
- Believing a managed service removes the need to test restores.

## Revision questions

1. Describe the four ways to run a backing service and what you manage
   in each.
2. Why do serverless functions exhaust relational database connections,
   and what are two fixes?
3. An endpoint makes 20 sequential queries. How much network time does it
   spend with the database in the same zone (0.5 ms per round trip) and
   in another region (35 ms)? (Answer: 10 ms and 700 ms.)
4. Compare MongoDB Atlas, Amazon DocumentDB, and Azure DocumentDB for
   TaskFlow. What would you test before moving?
5. When would you choose Kafka (MSK, Confluent Cloud, Event Hubs) over a
   queue such as SQS or Service Bus?
6. What changed in the Redis and Elasticsearch licences, and how did the
   providers respond?
7. Rank, cheapest to most expensive, the options for a small always-on
   app's database, and say when the order flips.
8. Pick backing services for a healthcare startup on Azure with spiky
   traffic, and justify each one.

## Further learning

- [Amazon ElastiCache Serverless](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html)
- [Amazon DocumentDB compatibility with MongoDB](https://docs.aws.amazon.com/documentdb/latest/developerguide/compatibility.html)
- [Memorystore for Valkey overview](https://docs.cloud.google.com/memorystore/docs/valkey/product-overview)
- [Amazon OpenSearch Serverless](https://docs.aws.amazon.com/opensearch-service/latest/developerguide/serverless-overview.html)
- [Confluent Cloud cluster types](https://docs.confluent.io/cloud/current/clusters/cluster-types.html)
- [Google Cloud Managed Service for Apache Kafka](https://docs.cloud.google.com/managed-service-for-apache-kafka/docs/overview)
- Next: [organizing accounts, environments and resources](organizing-accounts-environments-and-resources.md). Back to the [cloud providers overview](../cloud-providers.md).
