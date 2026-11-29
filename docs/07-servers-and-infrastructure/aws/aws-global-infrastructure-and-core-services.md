# AWS Global Infrastructure and Core Services

AWS is easiest to learn as three layers. Underneath is physical
infrastructure: partitions, Regions, Availability Zones, and an edge
network, which decide where code runs and what fails together. On top sit
a few dozen core services that almost every web application uses. Around
everything is the account: the root user, IAM, AWS Organizations, and
billing controls, which decide who can do what and how big the bill can
get.

This lesson covers all three: the layout and which services are zonal,
regional, or global; a catalogue of core services with what each is and
what it is used for; the tools and quotas; services that were renamed or
closed; and a safe setup for a new account. IAM policy evaluation and
least privilege are covered in depth in
[identity and access management](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md)
and are not repeated here.

## Why it matters

Most AWS mistakes are layout mistakes. A database in one Availability Zone
dies with that zone. An API in `us-east-1` serving users in India adds
around 200 ms to every round trip. A recovery plan that edits Route 53
records during a `us-east-1` outage depends on a control plane that may be
impaired at that moment.

The catalogue matters because AWS has more than two hundred services that
overlap. Knowing the forty or so a web application needs keeps a team from
building a queue on a database or a website on a public bucket. And a new
account with a root password, no MFA, and no budget is one leaked key away
from an expensive weekend.

## Real-world usage

- **The October 2025 us-east-1 event.** AWS's
  [post-event summary](https://aws.amazon.com/message/101925/) describes a
  race condition in DynamoDB's automated DNS management that left its
  Regional endpoint with no IP addresses on October 19-20, 2025; EC2
  launches, NLB health checks, Lambda, ECS, Fargate, STS, and IAM console
  sign-in in that Region were affected for hours because they depend on
  DynamoDB internally. A Region is a real failure domain.
- **Global services have a home Region.** The whitepaper
  [AWS fault isolation boundaries](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/global-services.html)
  says the control plane of most global services "is hosted in a single
  AWS Region, while their data plane is globally distributed" (`us-east-1`
  for IAM, Organizations, Route 53, and CloudFront) and advises removing
  "global service control plane dependencies in your recovery path".
- **Products get closed.** AWS closed
  [App Runner](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)
  to new customers and recommends ECS Express Mode instead; the
  [AWS lifecycle changes](https://docs.aws.amazon.com/general/latest/gr/service-lifecycle.html)
  page defines the maintenance, sunset, and shutdown stages.
- **Sovereignty as a partition.** The
  [AWS European Sovereign Cloud](https://aws.amazon.com/blogs/aws/opening-the-aws-european-sovereign-cloud/)
  opened in January 2026 as a separate partition (`aws-eusc`, Region
  `eusc-de-east-1` in Brandenburg) operated by EU residents.

**Popular tools and providers:** the AWS Management Console, AWS CLI v2,
AWS CloudShell, the AWS SDKs (JavaScript v3, boto3, Java, Go),
CloudFormation and the AWS CDK, Terraform and OpenTofu, Pulumi, and the
AWS Toolkit for VS Code and JetBrains IDEs.

## How it works

### Partitions, Regions, Availability Zones, and the edge

![Diagram: a dashed box for the aws partition notes that aws-cn, aws-us-gov, and aws-eusc are separate partitions; inside it a Region such as us-east-1 contains three Availability Zones, use1-az1 to use1-az3, each one or more data centers with their own power and network, joined by redundant low-latency links; regional services such as S3, DynamoDB, Lambda, SQS, and ALB span the zones; below the Region, global services keep their control plane in us-east-1 and their data plane everywhere: IAM, Route 53, CloudFront, Organizations, and ACM for CloudFront; on the right a Local Zone, a Wavelength Zone, and Outposts extend a parent Region, and the edge network of 750+ points of presence and 15 regional edge caches runs CloudFront, Route 53, Global Accelerator, WAF, and Shield; chips at the bottom give examples of zonal, regional, and global resources.](aws-infrastructure-hierarchy.svg)

| Level | What it is | Late 2026 | What you decide |
|---|---|---|---|
| Partition | A separate copy of AWS with its own accounts and IAM: `aws`, `aws-cn`, `aws-us-gov`, `aws-eusc` | 4 | Usually nothing |
| Region | A geographic area such as `us-east-1` or `ap-south-1` with its own copy of most services | 39 Regions, 2 announced | Law, latency, services, price |
| Availability Zone | One or more data centers with independent power and networking, linked by redundant low-latency fiber | 124; at least 3 per Region | Spread production over 2-3 |
| Local Zone | Compute and storage in a metro area, attached to a parent Region | 30+ metros | Single-digit ms for one city |
| Wavelength Zone, Outposts | AWS inside a 5G carrier network; AWS racks in your data center | Per site | Mobile edge; on-premises data |
| Edge location (PoP) | CloudFront, Route 53, Global Accelerator, WAF, and Shield endpoints | 750+ PoPs, 15 regional edge caches | Nothing: anycast and DNS steer users |

Sources: [AWS global infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/),
[CloudFront features](https://aws.amazon.com/cloudfront/features/).

**AZ names versus AZ IDs.** A zone has a name (`us-east-1a`) and an ID
(`use1-az1`). In the oldest Regions, accounts created before November 2025
have names mapped independently, so your `us-east-1a` may be another
account's `us-east-1c`. The ID is the same building everywhere; use it when
two accounts must agree on a zone (shared subnets, PrivateLink).

**Opt-in Regions.** Regions launched after March 20, 2019 (such as
`ap-east-1` and `me-central-1`) are disabled in a new account until
enabled; calls to them fail even for administrators.

### Zonal, regional, and global services

| Scope | Examples | Survives an AZ failure? | Lesson |
|---|---|---|---|
| Zonal | EC2 instance, EBS volume, subnet, single-AZ RDS, S3 Express One Zone bucket | No | Run copies in two or more AZs |
| Regional | VPC, S3 bucket, DynamoDB table, Lambda function, SQS queue, ALB | Yes | A Regional event can still hit it |
| Global | IAM roles, Route 53 zones, CloudFront distributions, Organizations | Data plane yes; control plane lives in one Region | Do not change them during recovery |

- **The data plane is what you need during an outage.** Route 53
  answering queries, IAM authorizing calls, and CloudFront serving cache
  are data plane work and run everywhere; creating records or editing
  policies are control plane calls. A failover that flips pre-built
  health checks keeps working; one that creates records may not. That is
  **static stability**: everything recovery needs exists in advance.
- **Some APIs still route through `us-east-1`.** Every `CreateBucket` and
  `DeleteBucket` checks global name uniqueness there, and the STS and
  console global endpoints live there. Use Regional endpoints (the SDKs
  do by default) and keep bucket creation off the recovery path.

### Choosing a Region

Decide in this order: legal residency, latency to users, service
availability, price. **Worked example:** TaskFlow Web loads a board with
four sequential API calls from Bengaluru:

```text
API in ap-south-1 (Mumbai):     RTT about 20 ms   4 x 20  =  80 ms of network wait
API in us-east-1 (N. Virginia): RTT about 220 ms  4 x 220 = 880 ms of network wait
A new HTTPS connection first costs 2 more RTTs (TCP + TLS 1.3): 40 ms versus 440 ms
```

The RTTs are typical public-internet figures, not guarantees; measure
with `curl -w` from users' networks. A CDN fixes only the static part.
`us-east-1` usually gets services first at the lowest prices; newer
Regions can cost more and lack some services, so check the
[Regional services list](https://aws.amazon.com/about-aws/global-infrastructure/regional-product-services/).

### The core services, by job

![Diagram: twelve boxes group the core AWS services by job, the same grouping as the tables below: compute, containers, serverless code, storage, databases, networking, identity and secrets, protection, integration, observability, build and deploy, and data and AI, each listing four or five services from EC2 and Lambda to CloudWatch and Bedrock.](aws-core-services-map.svg)

**Compute and containers** (all covered in [compute on AWS](compute-on-aws.md))

| Service | What it is | Used for |
|---|---|---|
| Amazon EC2 | Virtual machines on the Nitro hypervisor; x86 and Graviton Arm | Any server software, self-hosted databases, CI runners, GPUs |
| EC2 Auto Scaling | Groups that keep N healthy instances and scale by metrics or schedule | Self-healing, elastic fleets behind a load balancer |
| Amazon Lightsail | Bundled VPS with disk, IPv4, and transfer at a flat monthly price | One small server: WordPress, side projects |
| AWS Elastic Beanstalk | PaaS that builds EC2, Auto Scaling, and a load balancer in your account | Code-to-server without designing the pieces |
| Amazon ECS | AWS's container orchestrator: task definitions and services | Containerized APIs and workers |
| AWS Fargate | Serverless compute for ECS and EKS tasks | Containers with no servers to patch |
| ECS Express Mode | One API call creates an ECS service on Fargate, ALB, scaling, networking | AWS's replacement for App Runner |
| Amazon EKS | Managed Kubernetes; Auto Mode also manages nodes | Teams standardized on Kubernetes |
| Amazon ECR | Private and public container registry with scanning | Images for ECS, EKS, Lambda, EC2 |
| AWS Lambda | Event Functions in Firecracker microVMs, plus Web Functions and MicroVMs | Event handlers, APIs, file processing, glue |
| Amazon API Gateway | REST, HTTP, and WebSocket APIs with auth, throttling, usage plans | A managed front door for functions and services |
| AWS Batch | Managed job queues on EC2, Spot, or Fargate | Large batch and HPC jobs |

**Storage and databases**

| Service | What it is | Used for | Deeper |
|---|---|---|---|
| Amazon S3 | Object storage over HTTPS, 11 nines durability, storage classes | Uploads, media, static sites, backups, data lakes | [S3 in depth](amazon-s3-in-depth.md) |
| S3 Glacier classes | Instant, Flexible, and Deep Archive classes inside S3 | Archives kept for years | [Backup and archive](../../08-devops-and-deployment/hosting-and-platforms/backup-and-archive-storage.md) |
| Amazon EBS | Block volumes for one instance in one AZ (gp3, io2) | Boot disks, self-hosted databases | [Disks and IOPS](../storage/disks-raid-and-iops.md) |
| Amazon EFS | Managed NFS that many instances, tasks, and functions mount | Shared POSIX directories | [Block, file, object](../storage/block-file-and-object-storage.md) |
| Amazon FSx | Managed Windows File Server, Lustre, NetApp ONTAP, OpenZFS | Windows shares, HPC scratch | [Block, file, object](../storage/block-file-and-object-storage.md) |
| AWS Backup | Central backup plans and vaults across services | Policy-driven, cross-account backups | [Backups](../../08-devops-and-deployment/backups.md) |
| Amazon RDS | Managed PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2 | Relational apps | [Data layer](taskflow-on-aws-reference-architecture.md#choosing-the-data-layer-on-aws) |
| Amazon Aurora | MySQL/PostgreSQL-compatible engine on 3-AZ distributed storage; Serverless v2 | Highly available relational databases | [Data layer](taskflow-on-aws-reference-architecture.md#choosing-the-data-layer-on-aws) |
| Amazon DynamoDB | Serverless key-value and document database | Sessions, profiles, high-scale lookups | [Data layer](taskflow-on-aws-reference-architecture.md#choosing-the-data-layer-on-aws) |
| Amazon DocumentDB | MongoDB-compatible document database (8.0 API) | MongoDB workloads, AWS-managed | [Data layer](taskflow-on-aws-reference-architecture.md#choosing-the-data-layer-on-aws) |
| ElastiCache, MemoryDB | Managed Valkey, Redis OSS, Memcached; MemoryDB is durable | Caches, sessions, rate limits | [Redis](../../05-application-architecture/redis.md) |

**Networking, identity, and protection**

| Service | What it is | Used for | Deeper |
|---|---|---|---|
| Amazon VPC | Private network: CIDR, subnets per AZ, routes, security groups | Isolating everything you run | [VPCs and CIDR](../cloud-networking/vpcs-subnets-and-cidr-planning.md) |
| Elastic Load Balancing | ALB (HTTP), NLB (TCP/UDP), Gateway Load Balancer | Spreading traffic over AZs | [Load balancer options](../load-balancing/load-balancer-options-compared.md) |
| ELB for Envoy | A load balancer type (GA November 25, 2026) running AWS-managed open-source Envoy proxies on dedicated instances | Envoy extensibility (Wasm, Lua, external processing), Kubernetes ingress via Envoy Gateway, replacing self-managed Envoy | [Load balancer options](../load-balancing/load-balancer-options-compared.md) |
| Amazon Route 53 | DNS with health checks and routing policies, domains, VPC resolvers | Domains, failover, private DNS | [DNS providers](../domains-and-dns-configuration/domain-registrars-and-dns-providers.md) |
| Amazon CloudFront | CDN with 750+ PoPs, edge functions, flat-rate plans | Caching files, TLS and WAF before APIs | [CDN providers](../cdn/cdn-providers-compared.md) |
| AWS Global Accelerator | Two static anycast IPs over the AWS backbone | Fast Regional failover, non-HTTP traffic | [Global traffic](../../08-devops-and-deployment/load-balancing-and-multi-server/global-traffic-management.md) |
| AWS IAM | Users, roles, and JSON policies authorizing every call | Least privilege for people and workloads | [IAM](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md) |
| IAM Identity Center | SSO into many accounts with permission sets | How engineers sign in | This page, below |
| Amazon Cognito | User pools and identity pools; plans Lite, Essentials, Plus | Login for your app's users | [Auth](../../03-backend-development/backend-concepts/authentication-and-authorization.md) |
| AWS KMS | Managed keys and envelope encryption | Encryption at rest with audit | [S3 in depth](amazon-s3-in-depth.md) |
| Secrets Manager | Encrypted secrets with rotation (Parameter Store: free, simpler) | Database passwords, API keys | [Secrets](../../08-devops-and-deployment/environment-variables/secrets-management.md) |
| Certificate Manager | Free public TLS certificates for CloudFront, ALB, API Gateway; 198-day validity | HTTPS without renewal chores | [TLS](../../08-devops-and-deployment/ssl-certificates/tls-and-certificate-fundamentals.md) |
| AWS WAF, Shield | Web firewall rules; DDoS protection (Standard free, Advanced paid) | Blocking bots, injection, floods | [WAF and DDoS](../../08-devops-and-deployment/devsecops-and-cloud-security/edge-protection-waf-ddos-and-bots.md) |
| Amazon GuardDuty | Threat detection over CloudTrail, flow, and DNS logs | Spotting leaked keys and mining | [IAM](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md) |

**Integration, operations, data, and AI**

| Service | What it is | Used for | Deeper |
|---|---|---|---|
| Amazon SQS | Managed queues (standard, FIFO), messages up to 1 MiB | Background jobs, smoothing spikes | [SQS and SNS](../../05-application-architecture/message-queues/cloud-queues-sqs-and-sns.md) |
| Amazon SNS | Pub/sub topics fanning out to queues, functions, HTTP, email, SMS | One event, many subscribers | [SQS and SNS](../../05-application-architecture/message-queues/cloud-queues-sqs-and-sns.md) |
| Amazon EventBridge | Event buses with rules, Pipes, and Scheduler | Reacting to events, cron jobs | [Compute on AWS](compute-on-aws.md) |
| AWS Step Functions | State machines: Standard (up to a year) and Express (up to 5 minutes) | Multi-step workflows with retries | [Compute on AWS](compute-on-aws.md) |
| Amazon SES | Email sending and receiving, DKIM, sandbox for new accounts | Password resets, notifications | [Email sending services](../domains-and-dns-configuration/email-sending-services.md) |
| Amazon CloudWatch | Metrics, logs, alarms, dashboards, Logs Insights | Monitoring every service | [Metrics](../../08-devops-and-deployment/monitoring-and-logging/metrics-and-dashboards.md) |
| AWS CloudTrail | Record of every API call (90 days of management events free) | Audit and investigations | [IAM](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md) |
| AWS Config | Resource configuration history and compliance rules | "Who opened port 22, and when?" | [Compliance](../../08-devops-and-deployment/devsecops-and-cloud-security/compliance-and-audit-readiness.md) |
| Systems Manager | Session Manager, Parameter Store, Patch Manager, Run Command | Shell without SSH, patching fleets | [Private access](../cloud-networking/secure-access-to-private-servers.md) |
| CloudFormation, CDK | AWS's IaC: templates, and CDK to write them in TypeScript | Repeatable stacks | [Terraform](../../08-devops-and-deployment/infrastructure-as-code/terraform-in-practice.md) |
| AWS Amplify | Frontend hosting from Git (static and SSR) plus a backend toolkit | Shipping React or Next.js apps | [Hosting websites](../../08-devops-and-deployment/hosting-and-platforms/hosting-websites-and-frontends.md) |
| Amazon Athena | Serverless SQL over files in S3, billed per data scanned | Querying logs and data lakes | [S3 in depth](amazon-s3-in-depth.md) |
| Kinesis, Data Firehose | Ordered streams; Firehose loads them into S3 or OpenSearch | Clickstreams, telemetry, logs | [Kafka](../../05-application-architecture/message-queues/apache-kafka.md) |
| Amazon OpenSearch | Managed OpenSearch clusters and Serverless | Full-text, log, and vector search | [Data layer](taskflow-on-aws-reference-architecture.md#choosing-the-data-layer-on-aws) |
| Amazon Bedrock | API access to foundation models from several providers, plus agents | Generative AI features without hosting models | [Bedrock docs](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html) |

### Tools and the credential chain

Every tool is a client for the same SigV4-signed APIs:

- **Console:** for learning and looking; recreate anything important in
  code.
- **AWS CLI v2:** the standard CLI. `aws configure sso` for people,
  `--query` (JMESPath) for scripting, `aws <service> wait` to block until
  ready. CLI v1 entered maintenance in August 2026 and reaches end of
  support on July 15, 2027.
- **SDK for JavaScript v3:** one package per service
  (`@aws-sdk/client-s3`), `client.send(new Command())`, async paginators.
  Version 3.968.0 and later need Node.js 20+; the v2 `aws-sdk` package is
  out of support.
- **AWS CloudShell:** a browser shell already signed in as you, 1 GB of
  persistent home per Region (deleted after 120 days unused), 20-30 minute
  idle timeout, optional VPC environments.
- **Infrastructure as code:** CloudFormation and CDK are native; Terraform
  covers AWS and everything else.

No tool should hold keys in code. The CLI and SDKs try, in order:
environment variables, the profile in `~/.aws/config` (SSO or role), a web
identity token (CI, EKS), the ECS task role, then the EC2 instance role
through IMDSv2. The same code runs on a laptop with SSO and in Fargate.

### Service quotas

| Quota (default, per Region) | Value | Symptom when hit |
|---|---|---|
| Lambda concurrent executions | 1,000 (lower on new accounts) | `TooManyRequestsException`, throttles |
| EC2 On-Demand capacity | vCPUs per instance family group | `VcpuLimitExceeded` |
| API Gateway throughput | 10,000 requests/s, burst 5,000 | 429 responses |
| S3 general purpose buckets (per account) | 10,000, raisable to 1 million | `TooManyBuckets` |
| IAM roles; managed policy size | 1,000 (raisable); 6,144 characters (fixed) | `LimitExceeded`; policy rejected |
| Accounts in an organization | 10 to start | Account creation fails |

Most are raisable in Service Quotas; ask days before a launch or load
test, not during it.

### Services that changed or closed

AWS moves services to **maintenance** (no new customers or features), then
**sunset** (a shutdown date, often 12 months out):

| Service or name | Status (late 2026) | Use instead |
|---|---|---|
| AWS App Runner | Closed to new customers (existing customers continue) | ECS Express Mode |
| S3 Object Lambda | Closed to new customers November 7, 2025 | CloudFront with a Lambda function URL origin |
| S3 Select, Glacier Select | Closed to new customers July 2024 | Athena, or filter after `GetObject` |
| Amazon Glacier (original vault service) | Closed to new customers December 2025 | S3 Glacier storage classes (unaffected) |
| Timestream for LiveAnalytics | Closed to new customers June 2025 | Timestream for InfluxDB |
| Cloud9, CloudSearch, Data Pipeline | Closed to new customers July 2024 | IDE toolkits and CloudShell; OpenSearch; Glue or Step Functions |
| CodeCommit | Closed in 2024, generally available again November 2025 | Fine, though most teams use GitHub or GitLab |
| QLDB, App Mesh, Elastic Transcoder, Pinpoint engagement | Ended (July 2025, Sept 2026, Nov 2025, Oct 2026) | Aurora PostgreSQL; ECS Service Connect or VPC Lattice; MediaConvert; Connect or SES |
| CloudTrail Lake | Closed to new customers May 31, 2026 | Trails to S3, queried with Athena |
| X-Ray SDKs and daemon | End of support February 25, 2027 | OpenTelemetry (ADOT, CloudWatch agent) |
| Amazon Linux 2 | End of support June 30, 2026 | Amazon Linux 2023 (to 2029) |
| Renamed | Kinesis Data Firehose, Elasticsearch Service, AWS SSO, Lambda functions, Q Developer in the console | Amazon Data Firehose, OpenSearch Service, IAM Identity Center, Lambda Event Functions, AWS assistant |

### Setting up an AWS account safely

A new account starts with one identity, the **root user** (sign-up email
and password), which can do anything, including closing the account:

1. **Lock down root.** AWS now enforces MFA on root users of every account
   type; use a passkey or security key, a team mailbox as the root email,
   a vaulted password, and no root access keys. Root is needed only for a
   short list of tasks: closing a standalone account or changing its root
   email, restoring a locked-out IAM administrator, S3 MFA Delete, and
   unlocking a bucket or queue whose policy denies everyone.
2. **Create an organization.** The first account becomes the
   **management account** (billing and governance only, no workloads);
   create member accounts such as `taskflow-dev` and `taskflow-prod`. With
   **centralized root access**, member accounts can have no root
   credentials at all.
3. **Sign people in with IAM Identity Center**, not IAM users: connect
   your identity provider, create permission sets (`Developer`,
   `ReadOnly`), assign groups to accounts. Everyone gets temporary
   credentials; nobody holds an access key.
4. **Give workloads roles:** EC2 instance profiles, ECS task roles, Lambda
   execution roles, GitHub Actions through OIDC.
5. **Add guardrails.** **SCPs** cap what principals in an account can do
   (deny unused Regions, deny leaving the organization, protect
   CloudTrail); **RCPs** cap what can be done to resources (for example,
   no access from outside the organization). Neither grants anything.
6. **Turn on audit and safe defaults:** an organization CloudTrail trail,
   GuardDuty, IAM Access Analyzer, account-level S3 Block Public Access,
   EBS encryption by default, IMDSv2 as the instance default.
7. **Control the bill:** AWS Budgets with actual and forecast alerts, Cost
   Anomaly Detection (on by default for new Cost Explorer users), cost
   allocation tags, and a billing alarm.

| Identity | Credentials | Use it for |
|---|---|---|
| Root user | Email, password, MFA | Root-only tasks, nothing else |
| IAM user | Password and/or keys that never expire | Break-glass, tools that only accept keys |
| IAM role | Temporary STS credentials (15 minutes to 12 hours) | Workloads, CI, cross-account access |
| Identity Center user | SSO session, then role credentials per account | People |

**Free Tier.** Accounts created since July 2025 choose a **Free plan**
(credits on select services for up to six months, no charges, the account
closes at the end unless upgraded) or a **Paid plan** (all services,
credits applied first); 30+ services also have always-free allowances.
The Free plan is for learning, not production.

## When to use and when not to use

| Need | Use | Avoid |
|---|---|---|
| Survive a data-center failure | Two or three AZs in one Region | One AZ; multi-Region before multi-AZ |
| Survive a Regional outage | A second Region with replicated data and pre-built failover | Recovery steps that create resources |
| Users in one country | The nearest Region that has your services | `us-east-1` by habit |
| Data residency law | A Region in that jurisdiction plus an SCP; a sovereign partition for the strictest cases | Policy on paper only |
| Engineers' access | IAM Identity Center with MFA | IAM users with access keys |
| Separate environments | One account per environment | Naming conventions in a shared account |

AWS is the default when you need breadth (many managed services, Regions,
and compliance programs). One small app on one VPS is simpler on a budget
provider; see [developer and budget clouds](../cloud-providers/developer-and-budget-clouds.md)
and [cloud providers](../cloud-providers.md).

## Practical examples

### CLI profiles with single sign-on

```ini
# ~/.aws/config: one SSO session, one profile per account and role
[sso-session example]
sso_start_url = https://example.awsapps.com/start
sso_region = us-east-1
sso_registration_scopes = sso:account:access

[profile taskflow-dev]
sso_session = example
sso_account_id = 111122223333
sso_role_name = Developer
region = us-east-1

[profile taskflow-prod-read]
sso_session = example
sso_account_id = 444455556666
sso_role_name = ReadOnly
region = us-east-1
```

```bash
# One browser login covers every profile that uses the session
aws sso login --sso-session example
AWS_PROFILE=taskflow-prod-read aws sts get-caller-identity
AWS_PROFILE=taskflow-dev aws ec2 describe-availability-zones \
  --filters Name=zone-type,Values=availability-zone \
  --query 'AvailabilityZones[].[ZoneName,ZoneId]' --output text
```

Example output of the last command (your mapping may differ):

```text
us-east-1a	use1-az1
us-east-1b	use1-az2
us-east-1c	use1-az4
```

### The SDK v3 and the credential chain

```js
// scripts/aws-whoami.mjs: which account am I in, which zones exist, what is my Lambda quota?
// Run: AWS_PROFILE=taskflow-dev AWS_REGION=us-east-1 node scripts/aws-whoami.mjs
import { STSClient, GetCallerIdentityCommand } from "@aws-sdk/client-sts";
import { EC2Client, DescribeAvailabilityZonesCommand } from "@aws-sdk/client-ec2";
import { ServiceQuotasClient, paginateListServiceQuotas } from "@aws-sdk/client-service-quotas";

const region = process.env.AWS_REGION ?? "us-east-1";
// No keys in code: the default chain finds env vars, the AWS_PROFILE profile (SSO),
// a web identity token, the ECS task role, or the EC2 instance role (IMDSv2).
const sts = new STSClient({ region });
const ec2 = new EC2Client({ region });
const quotas = new ServiceQuotasClient({ region });

const me = await sts.send(new GetCallerIdentityCommand({}));
console.log(`account ${me.Account}, identity ${me.Arn}`);

const { AvailabilityZones = [] } = await ec2.send(
  new DescribeAvailabilityZonesCommand({
    Filters: [{ Name: "zone-type", Values: ["availability-zone"] }],
  }),
);
for (const az of AvailabilityZones) console.log(`${az.ZoneName} -> ${az.ZoneId}`);

// Paginators hide NextToken handling: one loop walks every page.
for await (const page of paginateListServiceQuotas({ client: quotas }, { ServiceCode: "lambda" })) {
  for (const q of page.Quotas ?? []) {
    if (q.QuotaName === "Concurrent executions") console.log(`Lambda concurrency quota: ${q.Value}`);
  }
}
```

Install `@aws-sdk/client-sts`, `@aws-sdk/client-ec2`, and
`@aws-sdk/client-service-quotas` in a `"type": "module"` package. In a
Fargate task the same file finds the task role instead of the SSO profile.

### A Region guardrail as a service control policy

Adapted from AWS's published
[Region-controls example](https://github.com/aws-samples/service-control-policy-examples):
deny everything outside `us-east-1` and `us-west-2` except global services
and a break-glass role.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAllOutsideApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "a4b:*", "acm:*", "aws-marketplace-management:*", "aws-marketplace:*",
        "aws-portal:*", "budgets:*", "ce:*", "chime:*", "cloudfront:*",
        "config:*", "cur:*", "directconnect:*", "ec2:DescribeRegions",
        "ec2:DescribeTransitGateways", "ec2:DescribeVpnGateways", "fms:*",
        "globalaccelerator:*", "health:*", "iam:*", "importexport:*", "kms:*",
        "mobileanalytics:*", "networkmanager:*", "organizations:*", "pricing:*",
        "route53:*", "route53domains:*", "route53-recovery-cluster:*",
        "route53-recovery-control-config:*", "route53-recovery-readiness:*",
        "s3:GetAccountPublic*", "s3:ListAllMyBuckets",
        "s3:ListMultiRegionAccessPoints", "s3:PutAccountPublic*", "shield:*",
        "sts:*", "support:*", "trustedadvisor:*", "waf-regional:*", "waf:*",
        "wafv2:*", "wellarchitected:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["us-east-1", "us-west-2"] },
        "ArnNotLike": { "aws:PrincipalARN": "arn:aws:iam::*:role/break-glass-admin" }
      }
    }
  ]
}
```

- **`Deny` with `NotAction`** means "deny everything except these", so
  IAM, STS, CloudFront, Route 53, and billing keep working; their calls
  target `us-east-1` or no Region.
- **`aws:RequestedRegion`** is the Region a call targets, so a leaked key
  cannot start instances in a far-away Region: the cheapest cap on a
  compromise.
- **SCPs never grant**, apply to every principal in member accounts
  (including root), not the management account, and allow up to 10,240
  characters and ten per target. Test on a sandbox OU first. Other
  guardrails are in
  [identity and access management](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md#organization-guardrails-with-scps).

### A budget and a billing alarm

```json
{
  "BudgetName": "taskflow-monthly",
  "BudgetLimit": { "Amount": "<monthly-limit>", "Unit": "USD" },
  "TimeUnit": "MONTHLY",
  "BudgetType": "COST"
}
```

```json
[
  {
    "Notification": { "NotificationType": "FORECASTED", "ComparisonOperator": "GREATER_THAN", "Threshold": 100, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [{ "SubscriptionType": "EMAIL", "Address": "billing@example.com" }]
  }
]
```

```bash
# budget.json and notifications.json are the files above; replace <monthly-limit> first
aws budgets create-budget --account-id 111122223333 \
  --budget file://budget.json --notifications-with-subscribers file://notifications.json

# Billing metrics exist only in us-east-1, after enabling CloudWatch billing alerts in Billing preferences
aws cloudwatch put-metric-alarm --region us-east-1 --alarm-name billing-estimated-charges \
  --namespace AWS/Billing --metric-name EstimatedCharges --dimensions Name=Currency,Value=USD \
  --statistic Maximum --period 21600 --evaluation-periods 1 \
  --threshold "$BILLING_ALARM_LIMIT" --comparison-operator GreaterThanThreshold \
  --alarm-actions arn:aws:sns:us-east-1:111122223333:billing-alerts
```

A forecast alert fires early in a runaway month; an actual-spend alert
fires when the money is gone. Neither stops spending; Budgets **actions**
can apply an IAM policy or SCP, or stop EC2 and RDS instances, at a
threshold. Tags and cost reports are in
[cost optimization and cloud bills](../../08-devops-and-deployment/hosting-and-platforms/cost-optimization-and-cloud-bills.md).

## Best practices

- Choose the Region deliberately (law, latency, services, price); moving
  later means migrating data.
- Spread production over at least two AZs, three for anything that elects
  a leader; use AZ IDs across accounts.
- Recover with data planes only: pre-build standby resources, health
  checks, and DNS records.
- One account per environment; no workloads in the management account.
- People through Identity Center with MFA, workloads through roles, root
  locked away.
- Region and audit SCPs, tested on a sandbox OU first.
- Budgets with forecast alerts and Cost Anomaly Detection on day one.
- Everything in infrastructure as code; watch the lifecycle page for the
  services you use.

## In production

- **"AccessDenied" in a new Region, even for an administrator.**
  *Detect:* CloudTrail shows an explicit deny from an SCP, or an opt-in
  error. *Cause:* a Region SCP, or an opt-in Region never enabled.
  *Fix:* review and update the SCP, or `aws account enable-region`.
- **Launch-day throttling.**
  *Detect:* `VcpuLimitExceeded`, Lambda 429s, or API Gateway 429s at a
  flat ceiling. *Cause:* default quotas, lower on new accounts. *Fix:*
  check Service Quotas and request increases days ahead.
- **A command changed the wrong environment.**
  *Detect:* `aws sts get-caller-identity` shows an unexpected account.
  *Cause:* a stale `AWS_PROFILE` or default profile. *Fix:* no default
  profile, read-only production roles by default, the account in the
  prompt.
- **A surprise bill from an unused Region.**
  *Detect:* Cost Explorer by Region shows EC2 or GPU spend; GuardDuty
  reports crypto-mining. *Cause:* a leaked key. *Fix:* the
  [leaked-key runbook](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md#responding-to-a-leaked-access-key),
  a Region SCP, roles instead of keys.
- **Failover stalls during a `us-east-1` event.**
  *Detect:* runbook steps that create Route 53 records or IAM roles time
  out. *Cause:* those control planes live in `us-east-1`. *Fix:*
  pre-provision failover records and health checks, rehearse without the
  console.

## Important terminology

- **Partition:** A separate instance of AWS (`aws`, `aws-cn`,
  `aws-us-gov`, `aws-eusc`).
- **Region / Availability Zone:** A geographic area / one or more isolated
  data centers inside it.
- **AZ ID:** The account-independent zone identifier, such as `use1-az1`.
- **Local Zone, Wavelength Zone, Outposts:** Extensions of a Region into a
  city, a 5G network, or your data center.
- **Control plane / data plane:** APIs that change resources / the parts
  that serve traffic.
- **Static stability:** Staying up without control plane changes during a
  failure.
- **Service quota:** A per-account, per-Region limit.
- **Management account, OU:** The organization's billing and policy
  account; a folder of accounts.
- **SCP / RCP:** Organization policies capping what principals can do /
  what can be done to resources; they never grant.
- **Permission set:** An Identity Center template that becomes a role in
  each assigned account.

## Common mistakes and misconceptions

- Treating `us-east-1a` in two accounts as the same building.
- Calling a single-AZ deployment "highly available", or going
  multi-Region before multi-AZ.
- Believing global services cannot fail.
- Daily work as root or with IAM user keys.
- Expecting an SCP to grant permissions or to restrict the management
  account.
- Creating a billing alarm outside `us-east-1`.
- Starting new projects on services in maintenance (App Runner, S3 Object
  Lambda).

## Revision questions

1. What do a Region, an Availability Zone, and a Local Zone each protect
   you from or give you?
2. Why should two accounts sharing a subnet compare AZ IDs, not names?
3. Classify as zonal, regional, or global: an EBS volume, an S3 bucket, an
   IAM role, an ALB, a Route 53 hosted zone.
4. A disaster recovery runbook creates Route 53 records when `us-east-1`
   fails. What is wrong, and how should it change?
5. **Calculation.** Two AZs each have 99.9% availability and fail
   independently. What is the availability of a service that runs in both
   if either can carry the load? (Answer: both down = 0.001 x 0.001 =
   0.000001, so 99.9999%; shared Regional dependencies make it lower in
   practice.)
6. Five sequential API calls at 180 ms RTT: how much wait does a Region 15
   ms away remove? (Answer: 900 ms versus 75 ms, so 825 ms.)
7. Why does the Region SCP use `NotAction`, and what must it exempt?
8. List the first-hour steps to secure a brand-new AWS account.

## Further learning

- [AWS global infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [Availability Zones (AWS docs)](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html)
- [AWS fault isolation boundaries](https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/abstract-and-introduction.html)
- [AWS lifecycle changes](https://docs.aws.amazon.com/general/latest/gr/service-lifecycle.html)
- [Root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)
- [Service control policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
- [AWS SDK for JavaScript v3 developer guide](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/welcome.html)
- Next: [compute on AWS](compute-on-aws.md). Back to the [AWS overview](../aws.md).
