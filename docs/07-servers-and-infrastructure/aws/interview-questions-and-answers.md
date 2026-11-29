# AWS Interview Questions and Answers

These questions review AWS global infrastructure and core services, safe
account setup, compute (EC2, containers, Lambda, API Gateway), Amazon S3,
and the TaskFlow reference architecture with its data layer. Try
answering each one before reading the answer.

## AWS global infrastructure and core services

### 1. What is the difference between a Region, an Availability Zone, and an edge location?

A Region is a geographic area with its own copy of most services (39 in
late 2026). An Availability Zone is one or more data centers inside a
Region with independent power, cooling, and networking, linked to the
other AZs by low-latency fiber; every Region has at least three. Edge
locations (750+ points of presence) run CloudFront, Route 53, Global
Accelerator, WAF, and Shield close to users. Multi-AZ survives a building
failure; multi-Region survives a Regional event; edge locations cut
latency for cacheable content.

### 2. What is a partition?

A fully separate copy of AWS with its own accounts, IAM, and endpoints:
`aws` (commercial), `aws-cn` (China), `aws-us-gov` (GovCloud), and
`aws-eusc` (the European Sovereign Cloud, opened January 2026). ARNs
include the partition, and credentials from one partition do not work in
another. Partitions exist for legal and operational isolation.

### 3. Why should you compare AZ IDs rather than AZ names across accounts?

In the oldest Regions, accounts created before November 2025 map zone
names independently, so `us-east-1a` in one account may be a different
building from `us-east-1a` in another. The AZ ID (`use1-az1`) always
means the same place. Use IDs for shared subnets, PrivateLink, and
latency-sensitive placement.

### 4. Give examples of zonal, regional, and global resources.

Zonal: an EC2 instance, an EBS volume, a subnet, a single-AZ RDS instance.
Regional: a VPC, an S3 bucket, a DynamoDB table, a Lambda function, an SQS
queue, an ALB. Global: IAM roles, Route 53 hosted zones, CloudFront
distributions, Organizations. The scope tells you what an AZ or Regional
failure can take down.

### 5. What is static stability, and why does it matter for global services?

Static stability means a system keeps working during a failure without
making control plane changes. Global services such as IAM, Route 53, and
CloudFront run their data planes everywhere but their control planes in
one Region (`us-east-1`). Recovery that only relies on data planes
(pre-built health checks and failover records) keeps working; recovery
that creates records or roles during an outage may not.

### 6. How do you choose a Region for a new application?

In order: legal residency requirements, latency to most users, whether
every service you need exists there, then price. `us-east-1` usually gets
services first at the lowest prices; Regions launched after March 2019 are
opt-in and must be enabled. Measure latency from real user networks
rather than guessing.

### 7. What are service quotas, and how do you avoid being surprised by them?

Per-account, per-Region limits such as Lambda concurrency (1,000 by
default), EC2 vCPUs per instance family, API Gateway requests per second
(10,000 with a 5,000 burst), and S3 buckets (10,000). Most are adjustable
in Service Quotas, but increases can take time, and new accounts start
lower. Check and raise them days before a launch or load test.

### 8. Which AWS products changed status recently that you should not build on?

App Runner closed to new customers (use ECS Express
Mode); S3 Object Lambda (November 2025) and S3 Select (2024) closed; the
original Amazon Glacier vault service closed (S3 Glacier classes are
fine); Timestream for LiveAnalytics closed; App Mesh, Elastic Transcoder,
and Pinpoint engagement ended; X-Ray SDKs reach end of support in
February 2027 (use OpenTelemetry); Amazon Linux 2 ended in June 2026.
Lambda functions were renamed Event Functions.

### 9. What can only the root user do, and how do you protect it?

A short list: closing a standalone account or changing its root email,
restoring an IAM administrator who locked themselves out, enabling S3 MFA
Delete, fixing a bucket or SQS policy that denies everyone, and some
billing tasks. Protect it with MFA (now enforced on all account types), a
team mailbox, a vaulted password, and no access keys. In an organization,
centralized root access can remove member accounts' root credentials
entirely.

### 10. Compare IAM users, IAM roles, and IAM Identity Center.

IAM users have long-lived credentials and are reserved for break-glass
access or tools that only accept keys. Roles have no credentials; a
principal assumes them through STS and gets temporary credentials (15
minutes to 12 hours): workloads, CI, and cross-account access. Identity
Center is how people sign in: SSO from your identity provider into many
accounts through permission sets that become roles.

### 11. What do SCPs and RCPs do, and what can they not do?

Service control policies cap what principals in member accounts can do
(deny Regions, deny leaving the organization, protect CloudTrail); resource
control policies cap what can be done to resources (for example, no access
from outside the organization). Neither grants permissions, and neither
affects the management account. SCPs can be up to 10,240 characters with
ten per target; RCPs 5,120 characters with five.

### 12. How do you prevent a surprise AWS bill?

AWS Budgets with forecast alerts (they fire early in a runaway month),
Cost Anomaly Detection, a CloudWatch billing alarm (billing metrics exist
only in `us-east-1`), cost allocation tags, and an SCP that denies unused
Regions so a leaked key cannot start instances everywhere. Budget actions
can apply a restrictive policy or stop instances at a threshold. New
learners can use the Free plan, which cannot incur charges.

### 13. How do the AWS CLI and SDK v3 find credentials?

Through a fixed chain: environment variables, the named profile in
`~/.aws/config` (SSO or assume-role), a web identity token (CI, EKS), the
ECS task role, then the EC2 instance role through IMDSv2. The same code
therefore runs with SSO on a laptop and with a task role in Fargate, with
no keys in code. `aws sts get-caller-identity` shows which identity won.

## Compute on AWS

### 14. Decode the instance type `c7gn.xlarge`.

`c` is the series (compute optimized), `7` the generation, `gn` the
options (`g` Graviton, `n` network optimized), and `xlarge` the size (4
vCPUs). Other option letters: `a` AMD, `i` Intel, `d` local NVMe instance
store, `e` extra memory or storage, `z` high frequency, `flex` a cheaper
variant without guaranteed full CPU. Graviton5 instances (M9g, C9g)
arrived in 2026.

### 15. Explain the EC2 purchase options.

On-Demand bills per second with no commitment. Savings Plans (or older
Reserved Instances) commit to a spend for one or three years; Compute
Savings Plans also cover Fargate and Lambda. Spot sells spare capacity at
up to 90% off, reclaimable with a two-minute notice. Capacity Reservations
guarantee capacity in an AZ. Commit only to the steady base, use Spot for
interruptible work, keep peaks On-Demand.

### 16. What is IMDSv2, and why require it?

The instance metadata service hands out the instance role's credentials.
IMDSv2 requires a session token obtained with a PUT request and a hop
limit, which blocks the simple SSRF attacks that tricked servers into
fetching credentials with a GET. Newly released instance types and
Amazon Linux 2023 default to IMDSv2 only; set it as the account default.

### 17. How does an Auto Scaling group keep an application healthy?

It launches instances from a versioned launch template across subnets in
several AZs, keeps the count between min and max, replaces instances that
fail health checks (use `ELB` checks so a dead app counts, with a grace
period), scales with target tracking, and rolls new template versions
through the group with instance refresh. A mixed instances policy spreads
across types and Spot to survive capacity shortages.

### 18. Compare Fargate, ECS on EC2, and ECS Managed Instances.

Fargate runs each task in its own isolated environment with no hosts to
manage, billed per vCPU and GB per second, more per unit than EC2. ECS on
EC2 places tasks on instances you run: cheaper at steady load, supports
GPUs and daemons, but you patch and scale hosts. Managed Instances (2025)
lets ECS provision and patch EC2 instances in your account for EC2 price
plus a management charge.

### 19. What is the difference between an ECS execution role and a task role?

The execution role is used by ECS to start the task: pull the image from
ECR, read secrets injected into the container, write logs. The task role
is what your code uses at runtime: S3, SQS, and so on. Mixing them gives
the app permissions it does not need.

### 20. When would you choose EKS over ECS?

When the team already runs Kubernetes, needs its ecosystem (Helm charts,
operators, service meshes), or wants portability across clouds. ECS is
simpler for a handful of services on AWS. EKS bills a control plane fee
per cluster; Auto Mode hands node management and core add-ons to AWS for
an extra per-instance charge.

### 21. What replaced App Runner, and what does it create?

ECS Express Mode. One API call with a container image and two IAM roles
creates an ECS service on Fargate, an Application Load Balancer with
health checks, autoscaling, security groups, and networking in your
account, at no extra charge beyond those resources. Everything it creates
can be managed later like normal ECS.

### 22. What Lambda compute types exist in late 2026?

Event Functions (the original type, renamed; handlers per event, one
request per environment, up to 30 minutes on demand); Web Functions
(October 2026: your Node.js or Python HTTP server, many concurrent
requests per environment, billed by active CPU and memory); MicroVMs (June
2026: per-user VMs up to 8 hours with suspend and resume); Managed
Instances (Event Functions on EC2 in your account, EC2 price plus 15%);
and durable functions (multi-step workflows up to a year).

### 23. What is a Lambda cold start, and how do you reduce it?

When no warm environment is free, Lambda creates a Firecracker microVM,
downloads the code, starts the runtime, and runs module-scope code (the
INIT phase) before the handler. Reduce it with small packages, lazy or
module-scope initialization done once, Graviton, SnapStart (Java,
Python, .NET, container images), or provisioned concurrency, which keeps
environments initialized and bills while configured.

### 24. How do you calculate Lambda concurrency, and what happens at the limit?

Concurrency is requests per second times average duration in seconds:
1,200 requests per second at 0.25 s needs 300 environments; at 0.9 s it
needs 1,080, above the default 1,000 quota, so requests are throttled
with 429s. Reserved concurrency both guarantees and caps a function;
provisioned concurrency pre-initializes environments. Each function adds
at most 1,000 environments every 10 seconds.

### 25. Who retries a failed Lambda invocation?

Synchronous callers (API Gateway, function URLs, SDK Invoke) get the error
and decide. Asynchronous invocations (S3, SNS, EventBridge) are queued by
Lambda, retried twice, kept up to 6 hours, then sent to an on-failure
destination or dead-letter queue. Event source mappings (SQS, Kinesis,
DynamoDB Streams, Kafka) retry batches; with `ReportBatchItemFailures`
only failed SQS messages return to the queue. Handlers must be idempotent.

### 26. API Gateway REST API, HTTP API, or a function URL?

HTTP APIs are the cheaper, simpler default: routes, JWT authorizers, CORS,
private integrations, a 30-second integration limit. REST APIs add API
keys and usage plans, per-client throttling, request validation, caching,
WAF, private and edge-optimized endpoints, canary releases, and response
streaming; their 29-second default timeout can be raised for Regional and
private APIs. A function URL is a free HTTPS endpoint on one function,
usually behind CloudFront.

### 27. Compare Step Functions Standard and Express workflows, and say where EventBridge Scheduler fits.

Standard workflows run up to one year, execute exactly once, keep 90 days
of history, and bill per state transition: orders, approvals, anything
non-idempotent. Express workflows run up to five minutes, at least once
(asynchronous) or at most once (synchronous), and bill by executions,
duration, and memory: high-volume event processing. EventBridge Scheduler
runs one-time and recurring schedules with time zones and retries against
Lambda, SQS, ECS, Step Functions, and most AWS APIs, replacing cron
servers.

## Amazon S3

### 28. How consistent is S3, and what are conditional writes for?

Since December 2020, every PUT, DELETE, and LIST is strongly consistent:
after a successful write, reads see it. Conditional writes add
compare-and-swap: `If-None-Match: *` creates only if absent (locks,
first-writer-wins), `If-Match: <etag>` updates or deletes only if
unchanged. Terraform's `use_lockfile` uses them to lock state without
DynamoDB.

### 29. What are partitioned prefixes, and how do you avoid `503 Slow Down`?

S3 supports at least 3,500 writes and 11,000 reads per second per
partitioned prefix and adds partitions as traffic grows; while it scales,
some requests get `503 Slow Down`. Spread hot traffic over many prefixes
(a short hash at the start of the key), ramp up gradually, and let the
SDK retry with backoff.

### 30. How do you choose a storage class, and what are the traps?

Standard for active data; Intelligent-Tiering for unknown access;
Standard-IA for monthly reads; One Zone-IA for re-creatable copies;
Glacier Instant Retrieval for quarterly reads; Glacier Flexible Retrieval
and Deep Archive for archives that can wait minutes to 48 hours; Express
One Zone for hot data next to compute. Traps: minimum durations (30, 90,
180 days), a 128 KB minimum billed size on IA and Instant Retrieval,
retrieval fees, and per-object transition charges on small objects.

### 31. What happens when you delete an object in a versioned bucket?

A DELETE without a version ID adds a delete marker as the current version;
a plain GET then returns 404, but every older version remains and can be
read by version ID. Deleting the marker restores the object. Only a
DELETE with a specific version ID removes data, which Object Lock or MFA
Delete can forbid. Old versions bill as storage until a noncurrent
lifecycle rule expires them.

### 32. What does S3 replication copy, and what does it not?

It copies new objects (and optionally delete markers) asynchronously to
another bucket in the same or another Region and account; both buckets
need versioning. It does not copy objects that existed before the rule
(use Batch Replication) or deletes of specific versions, so a replica
protects against malicious deletes. Replication Time Control replicates
99.9% of objects within 15 minutes, backed by an SLA.

### 33. Compare Object Lock governance mode, compliance mode, and legal hold.

All three make a version write-once. Governance mode can be overridden by
principals with `s3:BypassGovernanceRetention`; compliance mode cannot be
shortened or removed by anyone, including root, until the retention date;
a legal hold blocks deletion with no end date until someone removes it.
Object Lock requires versioning and suits backups and regulated records.

### 34. How does S3 decide whether a request is allowed?

The normal IAM evaluation (explicit deny wins, an allow is needed) across
identity policies, the bucket policy, access point policies, VPC endpoint
policies, SCPs, and RCPs, plus two S3 layers: Block Public Access, which
overrides anything that would make data public, and Object Ownership,
which by default disables ACLs. Presigned URLs carry the signer's
permissions.

### 35. Which encryption options does S3 offer, and what changed recently?

SSE-S3 is applied to every new object by default since January 2023.
SSE-KMS uses KMS keys with audited access (enable Bucket Keys to cut KMS
calls); DSSE-KMS adds a second layer; client-side encryption keeps
plaintext away from S3. SSE-C (customer-provided keys) has been blocked by
default on new buckets since April 2026. None of these replace access
control.

### 36. How does a presigned URL work, and how long does it last?

It is a normal S3 request with a SigV4 signature in the query string,
created locally with the server's credentials, so it allows exactly that
method on that key until it expires. With IAM user keys it can last up
to 7 days; with role credentials it dies when the session ends
(typically hours, not days), whatever the requested expiry. Only signed headers are
enforced, and the URL is a bearer token.

### 37. Why do browser uploads with presigned PUT URLs fail after upgrading SDK v3?

Since version 3.729.0 the SDK adds a CRC32 checksum to uploads by default.
In a presigned PUT this becomes `x-amz-checksum-crc32=AAAAAA==`, the
checksum of an empty body, so S3 rejects every real upload. Create the
presigning client with `requestChecksumCalculation: "WHEN_REQUIRED"`, and
sign `content-type` and `content-length` to enforce type and size.

### 38. When do you use multipart upload, and how do you pick a part size?

From about 100 MB, and always above 5 GB (the single-PUT limit). Parts are
5 MiB to 5 GiB, at most 10,000, uploaded in parallel and retried
individually, which allows objects up to 50 TB. Part size must be at
least object size / 10,000: a 500 GiB file needs at least 51.2 MiB, so 64
MiB (8,000 parts). Add a lifecycle rule to abort incomplete uploads.

### 39. S3 event notifications or EventBridge?

Notifications go to SNS, SQS (not FIFO), Lambda, or EventBridge with one
prefix and suffix filter per rule. EventBridge receives all bucket events
and filters on any field, fans out to many targets, archives and replays,
and reaches FIFO queues and Step Functions. Both are at least once, not
ordered, and usually arrive within seconds. Keys arrive URL-encoded.

### 40. Why serve a website from S3 through CloudFront with OAC instead of the website endpoint?

The website endpoint is HTTP only, needs public objects, and supports
only GET and HEAD. CloudFront with origin access control keeps the bucket
private (the bucket policy allows only that distribution), adds HTTPS on
your domain with ACM, caching at the edge, WAF, and signed URLs for
private media. AWS itself recommends CloudFront or Amplify Hosting for
HTTPS sites.

### 41. Name the main uses of S3 and the feature each relies on.

User uploads (presigned PUT, CORS), documents (versioning, SSE-KMS,
download-only URLs), static sites (CloudFront and OAC), video (MediaConvert
and signed cookies), backups (Glacier classes, Object Lock, cross-account
replication), logs and data lakes (date prefixes, Athena, S3 Tables), build
artifacts (versioned keys, CI role), Terraform state (`use_lockfile`),
partner exchange (prefix-scoped policies, access points, Transfer Family
SFTP), event triggers (notifications to Lambda), and embeddings (S3
Vectors).

## TaskFlow on AWS and the data layer

### 42. Walk through the TaskFlow production architecture.

Route 53 and ACM in front of CloudFront with WAF. CloudFront serves the
React build from a private S3 bucket through OAC and forwards uncached
`/api` traffic through a VPC origin to an internal ALB, which spreads it
over ECS Fargate tasks in two AZs. Workers consume an SQS queue for
exports. Uploads go to S3 with presigned URLs. MongoDB Atlas is reached
over PrivateLink, secrets come from Secrets Manager, and CloudWatch,
CloudTrail, and GuardDuty watch it all.

### 43. Why is TaskFlow's ALB internal?

So the only public entry point is CloudFront, where WAF, rate limiting,
and TLS policies apply. CloudFront reaches the internal ALB through a VPC
origin (available since November 2024). An internet-facing ALB next to
CloudFront would let attackers bypass the WAF.

### 44. VPC endpoints or a NAT gateway for private tasks?

The S3 gateway endpoint is free and should always be used. Interface
endpoints (ECR, Logs, Secrets Manager, SQS) bill per hour per AZ plus per
GB, so a few of them can cost more than one NAT gateway at low traffic;
they win when data volume is high or when they let you remove NAT
entirely. NAT bills per hour per AZ plus every GB processed, which makes
image pulls and log traffic through it expensive.

### 45. How do secrets reach ECS tasks, and what happens when one rotates?

The task definition's `secrets` section names a Secrets Manager ARN; the
execution role reads it at task start and injects it as an environment
variable, so it is never stored in the task definition or image. Running
tasks keep the old value until replaced, so rotation must trigger a new
deployment, or the app must read and cache the secret itself.

### 46. MongoDB Atlas, DocumentDB, Aurora, or DynamoDB for TaskFlow?

TaskFlow already uses MongoDB features (change streams, search), so Atlas
on AWS (M10 or larger, for PrivateLink) keeps the same engine everywhere.
DocumentDB 8.0 is the AWS-native runner-up if the app's real queries pass
on it. Aurora PostgreSQL would be the pick for relational data from
scratch; DynamoDB for key-based access at any scale with access patterns
designed up front.

### 47. When is DynamoDB the right choice, and what does it demand?

For lookups by key at any scale with single-digit-millisecond latency and
no servers: sessions, carts, idempotency keys, profiles. It demands that
you design keys and secondary indexes for every access pattern up front,
because there are no joins and scans are expensive. Items are capped at
400 KB; global tables add multi-Region replication, now with an optional
strong-consistency mode.

### 48. ElastiCache or MemoryDB?

Both run Valkey or Redis OSS. ElastiCache is a cache: fast, with
replication, but treat the data as re-creatable (Valkey is the cheaper
engine, and there is a serverless option). MemoryDB adds a durable
multi-AZ transaction log, so it can be the primary database for data that
must survive failures at in-memory speed.

### 49. How does TaskFlow scale, and what limits it?

API tasks scale on ALB requests per task (900 per minute, about 15 per
second per 0.5-vCPU task), so 300 requests per second needs 20 tasks.
Workers scale on queue backlog per task. The limit is usually the database:
20 tasks with a pool of 10 open 200 connections, which must fit the Atlas
tier's limit. Static files scale with CloudFront.

## Scenario-based questions

### 50. An administrator gets AccessDenied for every call in a Region the team just started using. What do you check?

**What to check first:** the error message and CloudTrail event for an
explicit deny, and whether the Region is opt-in.

**How to confirm:** CloudTrail shows `errorCode: AccessDenied` with an
SCP mentioned in the message, or `aws account list-regions` shows the
Region as disabled.

**Likely causes and fixes:** a Region-deny SCP (add the Region after
review) or an opt-in Region that was never enabled (`aws account
enable-region`). IAM permissions alone cannot override an SCP. See
[global infrastructure and core services](aws-global-infrastructure-and-core-services.md).

### 51. Browser uploads to S3 started failing right after a dependency update. What happened?

**What to check first:** the presigned URL's query string and the S3
error body.

**How to confirm:** the URL contains `x-amz-checksum-crc32=AAAAAA==` and
`x-amz-sdk-checksum-algorithm`; S3 reports a checksum or signature
mismatch.

**Likely causes and fixes:** SDK v3 3.729.0 and later add default
checksums, baking the empty-body checksum into the URL. Set
`requestChecksumCalculation: "WHEN_REQUIRED"` on the presigning client
and add a test that uploads a real file through a presigned URL. See
[Amazon S3 in depth](amazon-s3-in-depth.md).

### 52. A Lambda-based API returns 429s whenever the database slows down. Why?

**What to check first:** `ConcurrentExecutions`, `Throttles`, and
`Duration` for the function.

**How to confirm:** concurrency reaches the account or reserved limit
exactly when duration rises.

**Likely causes and fixes:** concurrency is requests times duration, so a
slow dependency multiplies environments until the quota throttles them,
and the extra environments open more database connections. Fix the slow
query, add caching, cap and raise quotas deliberately, or move the API to
a multi-concurrent model (Web Functions, Fargate). See
[compute on AWS](compute-on-aws.md).

### 53. Monday's bill shows GPU instances in a Region nobody uses. What do you do?

**What to check first:** GuardDuty findings and CloudTrail
`RunInstances` events in that Region.

**How to confirm:** the calls came from an access key or role session
your team does not recognize.

**Likely causes and fixes:** a leaked access key. Disable it at once,
terminate the instances, look for persistence (new users, keys, roles),
replace keys with roles, and add a Region-deny SCP and forecast budget
alerts. See
[global infrastructure and core services](aws-global-infrastructure-and-core-services.md).

### 54. New Fargate tasks stop immediately with "ResourceInitializationError". How do you fix it?

**What to check first:** the stopped-task reason in ECS.

**How to confirm:** it mentions pulling the image or retrieving secrets,
and the tasks run in private subnets.

**Likely causes and fixes:** the execution role lacks ECR, Secrets
Manager, or KMS permissions, or the subnets have no route to those
services (no NAT and no ECR, S3, Logs, or Secrets Manager endpoints). Fix
the role or add the endpoints. See
[TaskFlow on AWS](taskflow-on-aws-reference-architecture.md).

### 55. S3 storage keeps growing although users delete files. Why?

**What to check first:** Storage Lens or bucket metrics for noncurrent
version bytes and incomplete multipart upload bytes.

**How to confirm:** listing versions shows many noncurrent versions and
delete markers; `list-multipart-uploads` shows old uploads.

**Likely causes and fixes:** versioning without expiry, and abandoned
uploads. Add `NoncurrentVersionExpiration`,
`AbortIncompleteMultipartUpload`, and `ExpiredObjectDeleteMarker`
lifecycle rules. See [Amazon S3 in depth](amazon-s3-in-depth.md).

### 56. Some customers receive the same export email two or three times. What is wrong?

**What to check first:** the SQS queue's visibility timeout against the
worker's processing time, and `ApproximateReceiveCount` on messages.

**How to confirm:** jobs that took longer than the visibility timeout
were delivered again; or a whole batch was retried after one failure.

**Likely causes and fixes:** visibility timeout too short (set it to at
least six times the function timeout), no partial batch responses, and a
non-idempotent handler. Use `ReportBatchItemFailures` and record sent jobs
by job ID. See [compute on AWS](compute-on-aws.md).

### 57. A report endpoint behind API Gateway returns 504 after about 29 seconds. What do you change?

**What to check first:** API Gateway `IntegrationLatency` and the
function's duration.

**How to confirm:** latency sits at the integration timeout while the
function keeps running.

**Likely causes and fixes:** synchronous work longer than the gateway
allows. Return `202 Accepted`, queue the job, and let the client poll or
receive a notification; only if it must stay synchronous, raise the
Regional REST API timeout quota. See [compute on AWS](compute-on-aws.md).

### 58. CloudFront returns 502 to every API call right after a release. Where do you look?

**What to check first:** ALB `HealthyHostCount` for the API target group
and ECS service events.

**How to confirm:** healthy hosts dropped to zero as old tasks drained
and new tasks failed health checks.

**Likely causes and fixes:** a release that cannot start (missing secret,
wrong port, failing readiness check) combined with a deployment that
stops old tasks first. Keep minimum healthy at 100%, enable the
deployment circuit breaker with rollback, and fix the release. See
[TaskFlow on AWS](taskflow-on-aws-reference-architecture.md).

### 59. An S3-triggered function runs nonstop and the bucket fills with copies. What happened?

**What to check first:** the notification's prefix filter and where the
function writes.

**How to confirm:** each invocation writes an object under the prefix
that triggers it; invocations grow without user traffic.

**Likely causes and fixes:** a recursive loop. Write outputs to another
prefix or bucket, filter the notification, delete the copies, and keep
Lambda's recursive loop detection on as a backstop. See
[Amazon S3 in depth](amazon-s3-in-depth.md).

### 60. The NAT gateway costs more than the Fargate tasks. Why, and how do you fix it?

**What to check first:** Cost Explorer usage types for
`NatGateway-Bytes` and VPC flow logs by destination.

**How to confirm:** most bytes go to S3, ECR, or CloudWatch Logs
endpoints, often spiking at each deployment.

**Likely causes and fixes:** AWS API traffic routed through NAT. Add the
free S3 gateway endpoint, interface endpoints for ECR and Logs, shrink
images, and remove NAT where nothing else needs the internet. See
[TaskFlow on AWS](taskflow-on-aws-reference-architecture.md).

## Further learning

- [AWS documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS lifecycle changes](https://docs.aws.amazon.com/general/latest/gr/service-lifecycle.html)
- [AWS cheat sheet](cheat-sheet.md)
- Back to the [AWS overview](../aws.md).
