# TaskFlow on AWS: Reference Architecture

This lesson assembles the previous ones into one production design for
TaskFlow: TaskFlow Web (a React and Vite static build at
`app.example.com`) and TaskFlow API (Node.js 24, Express, MongoDB at
`api.example.com`), with uploads at `cdn.example.com`. It covers the
request paths, networking, identity, the choice of database and other
storage on AWS, observability, how the system scales, what drives the
bill, and what to cut when the budget is small, with a Terraform excerpt
that passes `terraform validate`.

It is one good answer, not the only one. The generic version of this
architecture (VPC, security groups, task roles) is in
[cloud building blocks](../../08-devops-and-deployment/infrastructure-as-code/cloud-building-blocks.md);
here every choice is made with the AWS services of late 2026.

## Why it matters

Individual services are easy; the joints between them are where outages
and bills come from: a load balancer exposed to the internet when only the
CDN should be, a NAT gateway carrying gigabytes of image pulls, a database
that accepts connections from anywhere, a secret baked into an image, a
single-AZ worker that silently stops. A reference architecture makes each
joint deliberate and gives the team a baseline to review changes against.

## Real-world usage

- **Multi-AZ as the default.** The AWS Well-Architected Reliability
  pillar's practice
  [REL10-BP01](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/rel_fault_isolation_multiaz_region_system.html)
  says to deploy the workload to multiple locations, starting with
  multiple Availability Zones in a Region, which is the shape used here.
- **A private origin behind the CDN.** CloudFront
  [VPC origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html)
  (November 2024) let a distribution reach an internal ALB in private
  subnets, so the load balancer has no public address at all.
- **Private database connectivity.** MongoDB's
  [private endpoint docs](https://www.mongodb.com/docs/atlas/security-cluster-private-endpoint/)
  state that AWS PrivateLink to Atlas is available for dedicated clusters
  M10 and higher, not for Free or Flex clusters, which is why the
  production tier below starts at M10.
- **Replacing App Runner.** AWS
  [recommends ECS Express Mode](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)
  to former App Runner users; this design uses the same building blocks
  (ECS on Fargate behind an ALB) spelled out in Terraform.

**Popular tools and providers:** Route 53, ACM, CloudFront, AWS WAF, ALB,
ECS on Fargate, ECR, SQS, S3, Secrets Manager, CloudWatch, MongoDB Atlas
(or Amazon DocumentDB), Terraform, and GitHub Actions with OIDC.

## How it works

### The architecture

![Diagram: users resolve app.example.com and api.example.com through Route 53, which also validates the ACM certificate, and send HTTPS to CloudFront, which runs WAF managed and rate rules, caches the web app read from a private S3 web bucket through origin access control, and forwards uncached /api traffic through a VPC origin to an internal Application Load Balancer; browsers upload attachments straight to the S3 uploads bucket with presigned PUT URLs; in a VPC with private subnets in two Availability Zones, the ALB sends requests to one API task per zone on ECS Fargate, worker tasks run in both zones, and endpoint network interfaces in each zone reach ECR, CloudWatch Logs, Secrets Manager, SQS, and MongoDB Atlas over PrivateLink; an S3 gateway endpoint carries S3 traffic and a NAT gateway only the remaining internet egress; Atlas runs an M10 or larger replica set across three zones.](taskflow-aws-architecture.svg)

| Layer | Service | Choice and reason |
|---|---|---|
| DNS and certificates | Route 53, ACM | Alias records to CloudFront; ACM certificate for `app`, `api`, and `cdn` (CloudFront certificates live in `us-east-1`) |
| Edge | CloudFront + AWS WAF | One entry point: TLS, caching, managed rule groups, a rate-based rule, Shield Standard |
| Web app | S3 (private) + OAC | Static build cached at the edge; no servers |
| API | Internal ALB, ECS on Fargate (Graviton) | Normal Express server, two or more tasks across AZs, no hosts to patch |
| Background work | SQS + Fargate worker service | CSV exports and emails off the request path |
| Files | S3 uploads bucket + presigned URLs | Bytes bypass the API; private, versioned, KMS-encrypted |
| Database | MongoDB Atlas M10+ on AWS via PrivateLink | Same engine TaskFlow already uses; replica set over three AZs |
| Secrets | Secrets Manager | Injected into tasks at start by the execution role |
| Observability | CloudWatch Logs, Container Insights, alarms; OpenTelemetry for traces | One place to look; X-Ray SDKs reach end of support in February 2027 |
| Audit and threats | CloudTrail, GuardDuty, Config | Who did what, and alerts on odd behaviour |

### The request paths

1. **Web app.** The browser loads `https://app.example.com/`; CloudFront
   serves `index.html` (never cached) and hashed assets (cached for a
   year) from the private bucket.
2. **API call.** `https://api.example.com/tasks` hits the same edge, passes
   WAF, skips the cache (the managed `CachingDisabled` cache policy with
   the `AllViewerExceptHostHeader` origin request policy, which with
   caching off forwards the `Authorization` header, cookies, and query
   strings; see AWS's
   [Authorization header guide](https://repost.aws/knowledge-center/cloudfront-authorization-header)),
   and travels through the VPC origin to the internal ALB, which picks a
   healthy task in either AZ.
3. **Upload.** The API signs a 5-minute presigned PUT; the browser sends
   the bytes straight to S3; an S3 event triggers a check; the browser then
   tells the API to record the key (see
   [Amazon S3 in depth](amazon-s3-in-depth.md)).
4. **Export.** The API puts `{ jobId, teamId }` on the SQS queue and
   returns `202 Accepted`; a worker task long-polls the queue, writes the
   CSV to S3, deletes the message, and the client fetches a presigned
   download link.
5. **Deploy.** GitHub Actions assumes a deploy role through OIDC, pushes
   an image to ECR, and registers a new task definition; ECS starts new
   tasks, waits for ALB health checks, then drains old ones, and the
   deployment circuit breaker rolls back a release whose tasks keep
   failing.

### Networking

Details of subnets and routing are in
[VPCs, subnets, and CIDR planning](../cloud-networking/vpcs-subnets-and-cidr-planning.md);
the choices that matter here:

- **Only CloudFront is public.** The ALB is internal; CloudFront reaches
  it through the VPC origin and its managed security group. A direct
  request to the ALB from the internet has nowhere to go.
- **Security groups chain by reference:** ALB accepts 443 only from the
  CloudFront VPC origin security group; tasks accept port 3000 only from
  the ALB's security group; endpoint ENIs accept 443 only from tasks (see
  [firewalls and security groups](../cloud-networking/firewalls-security-groups-and-network-acls.md)).
- **Endpoints before NAT.** The S3 **gateway** endpoint is free and keeps
  S3 traffic off the NAT gateway. **Interface** endpoints (ECR, Logs,
  Secrets Manager, SQS) bill per hour per AZ plus per GB, so a handful of
  them can cost more than one NAT gateway at low traffic; they win when
  data volume is high (image pulls, logs) or when they let you remove NAT
  entirely. The trade-off is worked through in
  [NAT, private endpoints, and peering](../cloud-networking/nat-private-endpoints-and-peering.md).
- **Atlas over PrivateLink:** an interface endpoint in each AZ connects to
  the Atlas cluster's endpoint service; the connection string uses the
  private hostnames, and Atlas's IP access list can stay empty.

### Identity and secrets

- **Execution role** (used by ECS): pull from ECR, read the one
  `taskflow/prod/mongodb-uri` secret, write to the log group.
- **Task role** (used by the app): `s3:PutObject` and `s3:GetObject` on
  `example-taskflow-uploads/teams/*`, `kms:GenerateDataKey` and
  `kms:Decrypt` on its key, `sqs:SendMessage` on the exports queue. The
  least-privilege policy and its trust policy are written out in
  [identity and access management](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md#a-least-privilege-task-role-for-taskflow-api).
- **Secrets** are injected as environment variables when a task starts.
  A rotated secret reaches running tasks only after a new deployment
  (`aws ecs update-service --force-new-deployment`), so rotation and
  redeploy go together; the app could also read Secrets Manager itself
  and cache the value.
- **People** use IAM Identity Center with read-only production roles;
  CI uses OIDC; nobody has access keys.

### Choosing the data layer on AWS

![Diagram: six questions, one per kind of data; documents with existing MongoDB code lead to MongoDB Atlas on AWS with DocumentDB 8.0 as the AWS-native runner-up; relational data with joins and transactions leads to Aurora PostgreSQL or RDS, with Aurora DSQL for multi-Region active-active writes; key-value lookups with known access patterns lead to DynamoDB; caches, sessions, and rate limits lead to ElastiCache for Valkey, or MemoryDB when it must be durable; full-text, log, or vector search leads to OpenSearch Service; files lead to S3, with EFS or S3 Files for shared directories, EBS for one disk, and FSx for Windows or HPC; most apps combine one primary database, a cache, and S3.](aws-data-layer-decision.svg)

| Service | What it is | Used for | Scaling and availability | Billed for (relative) |
|---|---|---|---|---|
| Amazon RDS | Managed PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2 on EBS | Conventional relational apps | Bigger instance, read replicas; Multi-AZ standby (or a Multi-AZ cluster with two readable standbys) | Instance hours (about twice for Multi-AZ), storage, backups beyond the free allocation |
| Amazon Aurora | MySQL/PostgreSQL-compatible engine on a storage layer with six copies across three AZs, up to 256 TiB | Relational apps that need fast failover and many readers | Up to 15 replicas sharing storage; Serverless v2 scales in capacity units and can pause at 0; Global Database across Regions | Instance or capacity-unit hours, storage, I/O (or I/O-Optimized) |
| Aurora DSQL | Serverless, PostgreSQL-compatible distributed SQL, GA May 2025 | Active-active writes in two Regions with strong consistency | Scales automatically; multi-Region clusters with a witness Region | Per use (distributed processing units) and storage |
| Amazon DynamoDB | Serverless key-value and document store, partitioned by key; items up to 400 KB | Sessions, carts, profiles, idempotency keys, any lookup by key | On-demand or provisioned capacity; global tables (eventual or strong multi-Region consistency) | Per request (or provisioned capacity) and storage |
| Amazon DocumentDB | MongoDB-API database on AWS's own engine (8.0 API compatibility), serverless option | MongoDB workloads that must stay AWS-native (IAM auth, AWS support, one bill) | Up to 15 replicas on shared storage, elastic clusters for sharding | Instance or serverless capacity, storage, I/O |
| MongoDB Atlas on AWS | MongoDB's own managed service in your chosen AWS Region | The real MongoDB: latest versions, Atlas Search and Vector Search, change streams | Replica sets across AZs, sharding, multi-Region | Cluster tier per hour (Flex for dev, M10+ for production) |
| ElastiCache / MemoryDB | Managed Valkey, Redis OSS, Memcached; MemoryDB adds a durable log | Caching, sessions, rate limits, queues, leaderboards | Node-based clusters or ElastiCache Serverless | Node hours or data stored plus processing units; Valkey is the cheaper engine |
| Amazon OpenSearch Service | Managed OpenSearch clusters and Serverless collections | Full-text search, log analytics, vector search | Data nodes and replicas across AZs | Instance hours and storage, or capacity units |
| EBS / EFS / FSx | Block disk for one instance; managed NFS; managed Windows, Lustre, ONTAP, OpenZFS | Self-hosted databases; shared directories; Windows shares and HPC | Per volume; elastic; per file system | Provisioned GB (and IOPS); GB used; capacity and throughput |

Other databases exist for narrower jobs: **Neptune** (graphs),
**Keyspaces** (Cassandra-compatible), **Timestream for InfluxDB** (time
series; Timestream for LiveAnalytics is closed to new customers),
**Redshift** (data warehouse), and **S3 Tables** or Athena for analytics
on files. Prices, failover behaviour, and Terraform for RDS, Aurora
Serverless v2, and DynamoDB are in
[managed databases](../../08-devops-and-deployment/hosting-and-platforms/managed-databases.md).

**DocumentDB or MongoDB Atlas?**

| | MongoDB Atlas on AWS | Amazon DocumentDB |
|---|---|---|
| Engine | MongoDB itself | AWS's engine implementing the MongoDB API; some operators and features differ, so check the supported-API list |
| Features | Atlas Search, Vector Search, Atlas Triggers, change streams, multi-cloud clusters | AWS IAM authentication, CloudWatch metrics, AWS Backup, serverless capacity, elastic clusters |
| Network | PrivateLink (M10+) or VPC peering into your VPC | Lives in your VPC |
| Billing and support | Through MongoDB (also via AWS Marketplace) | One AWS bill and AWS Support |
| Lock-in | MongoDB, portable across clouds | AWS |

**TaskFlow's choice:** MongoDB Atlas M10 or larger in the same Region as
the API, over PrivateLink, because the code already depends on MongoDB
features (change streams for live updates, Atlas Search for task search)
and the team wants the same engine locally and in production. Runner-up:
DocumentDB 8.0, if the organization requires everything inside AWS and a
test run of the app's queries passes. Add **ElastiCache for Valkey**
(serverless) when rate limiting and session data need shared fast
storage, and keep every file in **S3**. If TaskFlow were starting fresh on
relational data, Aurora PostgreSQL Serverless v2 would be the pick.

### Observability

- **Logs:** JSON to stdout, the `awslogs` driver to CloudWatch Logs with
  30-day retention; Logs Insights for queries; long-term archive to S3.
- **Metrics and alarms:** ALB `HTTPCode_Target_5XX_Count` and
  `TargetResponseTime` (p99), healthy host count per target group, ECS CPU
  and memory per service, SQS `ApproximateAgeOfOldestMessage`, Atlas
  connections and replication lag, CloudFront 5xx rate, WAF blocked
  requests. Each alarm notifies an SNS topic wired to chat or paging.
- **Traces:** the AWS Distro for OpenTelemetry collector as a sidecar,
  sending to X-Ray or another backend (not the X-Ray SDK).
- **Audit:** an organization CloudTrail trail, GuardDuty, and Config
  rules for public buckets and open security groups.

### How it scales

The capacity check in
[running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md#a-capacity-check-before-trusting-a-flat-line)
measured about 15 requests per second per 0.5-vCPU task at 60% CPU. So:

```text
Target tracking on ALBRequestCountPerTarget: 15 req/s x 60 s = 900 requests per task per minute
Normal day, 60 req/s:           60 / 15  =  4 tasks (min 2, one per AZ, so 4)
Launch peak, 300 req/s:        300 / 15  = 20 tasks (max_capacity = 20)
MongoDB connections at peak:    20 tasks x maxPoolSize 10 = 200 connections (check the Atlas tier limit)
Exports: 600 jobs queued, 30 s each, 4 worker tasks x 2 jobs at a time:
                                600 x 30 / 8 = 2,250 s, about 38 minutes to drain
```

- **API tasks** scale on requests per task, with a short scale-out
  cooldown and a long scale-in cooldown so a spike does not flap.
- **Workers** scale on backlog per task (`ApproximateNumberOfMessages`
  divided by running tasks) with a target such as 50 messages per worker,
  and the oldest-message alarm catches a stuck queue.
- **The database** scales by tier (vertical) and read preference
  (secondaries for reports); sharding only when one replica set is not
  enough.
- **Static files and media** scale with CloudFront; the origin sees only
  cache misses.

### What drives the bill (relative)

From usually largest to smallest for this design at modest traffic:

1. **Fargate tasks** running all day (API and workers): vCPU and memory per
   second; Graviton and a Compute Savings Plan on the steady base lower it.
2. **The Atlas cluster tier**, billed per hour whether busy or idle.
3. **NAT gateway** hours per AZ plus every GB processed: the line that
   surprises teams; endpoints and fewer image pulls shrink it.
4. **The ALB** hours plus capacity units.
5. **CloudFront** data transfer and requests, or a flat-rate plan that
   bundles WAF and some S3 storage.
6. **Interface endpoints** per hour per AZ each.
7. **Public IPv4 addresses** (billed per hour), **CloudWatch Logs**
   ingestion, **WAF** web ACLs, rules, and requests, and **Secrets
   Manager** per secret.
8. **S3** storage and requests: usually small next to the rest.

### What to cut on a small budget

| Tier | Compute | Database | Network and edge | What you give up |
|---|---|---|---|---|
| Starter | Lambda Web Functions (scale to zero) or one Lightsail instance | Atlas Flex or Free, TLS and an IP access list | CloudFront free or Pro flat-rate plan, no NAT, no ALB | Multi-AZ compute, private database link, some headroom |
| Growth | ECS Express Mode: two Fargate tasks behind a public ALB | Atlas M10 with PrivateLink | One NAT gateway, S3 gateway endpoint, WAF on CloudFront | Survives an AZ failure except for the NAT path |
| Production (this page) | Fargate API and worker services, autoscaled | Atlas M10+ (or DocumentDB) in three AZs | Internal ALB via VPC origin, NAT per AZ or interface endpoints, full alarms | Nothing; costs the most |

Cut in this order: idle environments (scale staging to zero at night),
then NAT (endpoints or no private egress), then compute size (Graviton,
right-sizing, Savings Plans), and only last the second AZ.

## When to use and when not to use

| Situation | This architecture? | Instead |
|---|---|---|
| A product API with steady traffic and a small team | Yes | |
| A prototype or side project | No | The Starter tier, or a PaaS from [cloud providers](../cloud-providers.md) |
| Spiky, event-driven back office | Partly | Lambda Event Functions and Step Functions for the jobs |
| Needs Envoy features (Wasm filters, Envoy Gateway) | Swap the ALB | ELB for Envoy (GA November 2026) |
| Users on several continents with low-latency writes | Extend | Second Region, Atlas multi-Region or Aurora DSQL, Route 53 latency routing |
| Strict compliance (for example HIPAA) | Yes, in a dedicated account | Confirm each service is eligible under the AWS BAA and Atlas's own BAA terms |

## Practical examples

### The API service in Terraform (excerpt)

```hcl
# infra/app/api.tf (excerpt): TaskFlow API on ECS Fargate behind the internal ALB, scaled by requests per task
terraform {
  required_version = ">= 1.11"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

variable "private_subnet_ids" { type = list(string) }
variable "api_security_group_id" { type = string }
variable "target_group_arn" { type = string }
variable "alb_arn_suffix" { type = string }          # app/taskflow-internal/<id>
variable "target_group_arn_suffix" { type = string } # targetgroup/taskflow-api/<id>
variable "image" { type = string }                   # <account>.dkr.ecr.us-east-1.amazonaws.com/taskflow-api:1.9.0
variable "mongodb_secret_arn" { type = string }
variable "execution_role_arn" { type = string } # pulls from ECR, reads the secret, writes logs
variable "task_role_arn" { type = string }      # what the app itself may call: S3 uploads, SQS
variable "export_queue_name" { type = string }
variable "alerts_topic_arn" { type = string }

resource "aws_ecs_cluster" "main" {
  name = "taskflow"
  setting {
    name  = "containerInsights"
    value = "enabled"
  }
}

resource "aws_cloudwatch_log_group" "api" {
  name              = "/ecs/taskflow-api"
  retention_in_days = 30
}

resource "aws_ecs_task_definition" "api" {
  family                   = "taskflow-api"
  requires_compatibilities = ["FARGATE"]
  network_mode             = "awsvpc"
  cpu                      = "512"  # 0.5 vCPU
  memory                   = "1024" # 1 GB
  execution_role_arn       = var.execution_role_arn
  task_role_arn            = var.task_role_arn

  runtime_platform {
    operating_system_family = "LINUX"
    cpu_architecture        = "ARM64" # Graviton
  }

  container_definitions = jsonencode([{
    name         = "api"
    image        = var.image
    essential    = true
    portMappings = [{ containerPort = 3000, protocol = "tcp" }]
    stopTimeout  = 30 # SIGTERM, then SIGKILL after 30 s: the app drains within 25 s
    environment = [
      { name = "NODE_ENV", value = "production" },
      { name = "UPLOADS_BUCKET", value = "example-taskflow-uploads" },
    ]
    # Injected by ECS at task start from Secrets Manager; never stored in the task definition
    secrets = [{ name = "MONGODB_URI", valueFrom = var.mongodb_secret_arn }]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.api.name
        "awslogs-region"        = "us-east-1"
        "awslogs-stream-prefix" = "api"
      }
    }
  }])
}

resource "aws_ecs_service" "api" {
  name                               = "taskflow-api"
  cluster                            = aws_ecs_cluster.main.id
  task_definition                    = aws_ecs_task_definition.api.arn
  desired_count                      = 2
  launch_type                        = "FARGATE"
  health_check_grace_period_seconds  = 30
  deployment_minimum_healthy_percent = 100 # start new tasks before stopping old ones
  deployment_maximum_percent         = 200

  network_configuration {
    subnets          = var.private_subnet_ids # one per AZ
    security_groups  = [var.api_security_group_id]
    assign_public_ip = false
  }

  load_balancer {
    target_group_arn = var.target_group_arn
    container_name   = "api"
    container_port   = 3000
  }

  deployment_circuit_breaker {
    enable   = true
    rollback = true # a release whose tasks keep failing rolls back on its own
  }

  lifecycle {
    ignore_changes = [desired_count] # owned by autoscaling
  }
}

resource "aws_appautoscaling_target" "api" {
  service_namespace  = "ecs"
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.api.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  min_capacity       = 2
  max_capacity       = 20
}

resource "aws_appautoscaling_policy" "requests_per_task" {
  name               = "alb-requests-per-task"
  policy_type        = "TargetTrackingScaling"
  service_namespace  = aws_appautoscaling_target.api.service_namespace
  resource_id        = aws_appautoscaling_target.api.resource_id
  scalable_dimension = aws_appautoscaling_target.api.scalable_dimension

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ALBRequestCountPerTarget"
      resource_label         = "${var.alb_arn_suffix}/${var.target_group_arn_suffix}"
    }
    target_value       = 900 # requests per task per minute = 15 per second
    scale_out_cooldown = 60
    scale_in_cooldown  = 300
  }
}

# Page someone when export jobs wait too long (workers down, poison message, or too few workers)
resource "aws_cloudwatch_metric_alarm" "exports_backlog" {
  alarm_name          = "taskflow-exports-oldest-message"
  namespace           = "AWS/SQS"
  metric_name         = "ApproximateAgeOfOldestMessage"
  dimensions          = { QueueName = var.export_queue_name }
  statistic           = "Maximum"
  period              = 60
  evaluation_periods  = 5
  threshold           = 900 # 15 minutes
  comparison_operator = "GreaterThanThreshold"
  alarm_actions       = [var.alerts_topic_arn]
}
```

- `secrets` makes the **execution role** read the secret at task start;
  the value never appears in the task definition, Terraform state, or the
  console.
- `deployment_minimum_healthy_percent = 100` and `maximum_percent = 200`
  start the new tasks first; with `stopTimeout = 30` the app has time to
  drain (graceful shutdown is in
  [deploying backend services](../../08-devops-and-deployment/deployment-strategies/deploying-backend-services.md)).
- `ALBRequestCountPerTarget` scales on load the app actually feels, which
  tracks better than CPU for an I/O-bound Node.js API.
- The VPC, ALB, CloudFront distribution, and buckets come from other
  modules; the excerpt validates on its own with Terraform 1.17 and AWS
  provider 6.x.

### Ship a release and verify it from outside

```bash
# deploy.sh: build for Graviton, push, roll out, and wait for a steady state
IMAGE=111122223333.dkr.ecr.us-east-1.amazonaws.com/taskflow-api:1.9.0
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin "${IMAGE%%/*}"
docker buildx build --platform linux/arm64 -t "$IMAGE" --push .
terraform -chdir=infra/app apply -var "image=$IMAGE"
aws ecs wait services-stable --cluster taskflow --services taskflow-api

# From the outside: the API answers through CloudFront, and the ALB is not reachable directly
curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' https://api.example.com/readyz
curl -sSI https://app.example.com/ | grep -iE '^(x-cache|via|cache-control):'
```

Example output of the last command (CloudFront serving `index.html`,
which is marked `no-cache`):

```text
cache-control: no-cache
x-cache: RefreshHit from cloudfront
via: 1.1 0123456789abcdef.cloudfront.net (CloudFront)
```

## Best practices

- Put CloudFront and WAF in front of everything public, and keep the ALB,
  tasks, and database private.
- Run at least two tasks in different AZs for every service, including
  workers.
- Use roles everywhere: execution and task roles per service, OIDC for CI,
  Identity Center for people.
- Inject secrets at runtime, rotate them with a redeploy, and never bake
  them into images.
- Prefer the S3 gateway endpoint and needed interface endpoints to heavy
  NAT traffic.
- Scale the API on requests per task and workers on backlog per task; set
  database pool sizes from the maximum task count.
- Alarm on user-facing symptoms (5xx rate, p99 latency, oldest message
  age), not only CPU.
- Keep everything in Terraform, one account per environment, and a staging
  copy of the same stack.

## In production

- **502 or 503 from CloudFront after a deploy.**
  *Detect:* CloudFront 5xx metrics and ALB `HealthyHostCount` at 0 for a
  target group. *Cause:* new tasks failed health checks (wrong port, a
  missing secret) while old ones were stopped. *Fix:* keep minimum healthy
  at 100%, use the circuit breaker, and check the stopped-task reason.
- **Tasks cannot start: "ResourceInitializationError: unable to pull
  secrets".** *Detect:* stopped-task reason in ECS. *Cause:* the
  execution role lacks `secretsmanager:GetSecretValue` (or `kms:Decrypt`),
  or no route to Secrets Manager from private subnets. *Fix:* grant the
  permission and add the Secrets Manager endpoint or a NAT route.
- **The NAT gateway line jumps.**
  *Detect:* Cost Explorer shows `NatGateway-Bytes` growth matching deploys.
  *Cause:* image pulls and S3 or log traffic through NAT. *Fix:* S3 gateway
  endpoint, ECR and Logs interface endpoints, smaller images.
- **Exports stop being produced.**
  *Detect:* the `ApproximateAgeOfOldestMessage` alarm. *Cause:* worker
  tasks crash-looping, a poison message, or too few workers. *Fix:* check
  the worker logs and the dead-letter queue, scale on backlog per task.
- **Database connection errors during a traffic spike.**
  *Detect:* Atlas connection count near the tier limit while ECS scales
  out. *Cause:* tasks x pool size exceeds the limit. *Fix:* lower
  `maxPoolSize`, cap `max_capacity`, or move to a larger tier.
- **Users see an old web app after a release.**
  *Detect:* `x-cache: Hit` for `index.html`. *Cause:* `index.html`
  uploaded without `no-cache` or not invalidated. *Fix:* upload hashed
  assets first and `index.html` last with `no-cache`, then invalidate it.

## Important terminology

- **Reference architecture:** A reviewed, repeatable design for a type of
  application.
- **VPC origin:** A CloudFront origin inside private subnets.
- **Internal ALB:** A load balancer with only private addresses.
- **Gateway vs interface endpoint:** A free route-table entry for S3 and
  DynamoDB versus a billed ENI for other AWS APIs.
- **PrivateLink:** Private connectivity to a service in another VPC or
  account, such as Atlas.
- **Execution role vs task role:** What ECS uses to start a task versus
  what the code uses.
- **Deployment circuit breaker:** ECS's automatic rollback of failing
  deployments.
- **Target tracking:** Scaling to keep a metric (requests per task) at a
  target.
- **Backlog per task:** Queue depth divided by workers, the scaling signal
  for consumers.

## Common mistakes and misconceptions

- An internet-facing ALB next to CloudFront, so attackers skip the WAF.
- One worker task, or workers in one AZ.
- Secrets in environment variables of the task definition or in images.
- Every AWS call through a NAT gateway.
- Scaling a Node.js API on CPU alone while latency climbs.
- Forgetting that more tasks means more database connections.
- Choosing DocumentDB without testing the app's real queries, or Atlas
  Flex for production that needs PrivateLink.
- Building the whole production tier for a prototype.

## Revision questions

1. Trace an API request from the browser to MongoDB and name every
   security control it passes.
2. Why is the ALB internal, and what makes CloudFront able to reach it?
3. Which role reads the database secret, and which role writes uploads to
   S3?
4. **Calculation.** Each task handles 15 requests per second. Peak traffic
   is 420 requests per second with `maxPoolSize` 10. How many tasks and
   database connections does the peak need? (Answer: 420 / 15 = 28 tasks,
   so raise `max_capacity` above 20; 28 x 10 = 280 connections.)
5. When would you pick DocumentDB over Atlas, Aurora over both, or
   DynamoDB as the main store?
6. Rank this design's cost drivers and say which one you would cut first
   for a startup, and why.
7. What changes to make TaskFlow survive a Regional outage?
8. A secret was rotated but tasks still use the old value. Why, and what
   do you do?

## Further learning

- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [CloudFront VPC origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-vpc-origins.html)
- [Amazon ECS service auto scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-auto-scaling.html)
- [Pass Secrets Manager secrets to ECS containers](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- [MongoDB Atlas private endpoints](https://www.mongodb.com/docs/atlas/security-cluster-private-endpoint/)
- [Amazon DocumentDB supported MongoDB APIs](https://docs.aws.amazon.com/documentdb/latest/devguide/mongo-apis.html)
- [Aurora DSQL user guide](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/what-is-aurora-dsql.html)
- Next: [AWS interview questions and answers](interview-questions-and-answers.md). Back to the [AWS overview](../aws.md).
