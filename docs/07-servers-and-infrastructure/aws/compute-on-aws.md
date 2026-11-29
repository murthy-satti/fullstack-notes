# Compute on AWS

AWS offers a ladder of ways to run code, from a virtual machine you patch
yourself to a function that exists only while it handles an event. Each
rung hands more work to AWS and takes away some control: EC2 and Auto
Scaling, Lightsail, Elastic Beanstalk, ECS on EC2 or Fargate, ECS Express
Mode, EKS, Lambda (Event Functions, Web Functions, MicroVMs, Managed
Instances), and AWS Batch, with API Gateway, Step Functions, and
EventBridge Scheduler around them.

This lesson explains how each one works underneath, what you manage, how
it bills (relative, not prices), and which to pick. The cross-provider view
(Cloud Run, Azure Container Apps, Render, budget VMs) with worked prices is
in [running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md),
and the general serverless model in
[serverless architecture](../../05-application-architecture/software-architecture/serverless-architecture.md);
this page goes deeper on the AWS products themselves.

## Why it matters

The compute choice fixes how the TaskFlow API scales, how it fails, and
how the bill grows. An EC2 fleet holds database connections and WebSockets
but needs patching and capacity planning. Fargate removes the servers but
costs more per vCPU. Lambda scales from zero to thousands of environments
in seconds but multiplies database connections and adds cold starts.
Choosing per workload (Fargate for the API, Lambda for events, Batch for
heavy jobs) usually beats forcing everything into one model. And the menu
changes: App Runner closed to new customers in 2026, and Lambda grew five
new variants in a year, so an old blog post often points at a product in
maintenance.

## Real-world usage

- **Graviton savings.** In the
  [Paytm case study](https://aws.amazon.com/solutions/case-studies/paytm-graviton-case-study/),
  the payments company reports an overall cost reduction of up to 35% of
  its EC2 spend and up to 30% better application performance after moving
  part of its payment gateway to Graviton (Arm) instances: instance family
  choice is a cost lever, not a detail.
- **App Runner to ECS Express Mode.** AWS's
  [availability notice](https://docs.aws.amazon.com/apprunner/latest/dg/apprunner-availability-change.html)
  says that with ECS Express Mode, "with a single API call, you provide a
  container image and two IAM roles", and ECS creates "an ECS service on
  Fargate, an Application Load Balancer, auto scaling, and networking", at
  no extra charge beyond those resources.
- **Functions on your own EC2 capacity.** The
  [Lambda Managed Instances guide](https://docs.aws.amazon.com/lambda/latest/dg/lambda-managed-instances.html)
  positions it for "high volume-predictable workloads", lets one
  environment serve many concurrent invocations, and prices it as the EC2
  instance plus a 15% management fee, with Savings Plans applying to the
  EC2 part.
- **Longer functions.** In November 2026 AWS
  [raised the timeout](https://aws.amazon.com/about-aws/whats-new/2026/11/aws-lambda-30-minute-ondemand-event-functions/)
  of on-demand Lambda Event Functions from 15 to 30 minutes.

**Popular tools and providers:** EC2 with Auto Scaling, ECS (Fargate, EC2,
Managed Instances, Express Mode), EKS with Karpenter or Auto Mode, Lambda
with SAM, CDK, Terraform, or the Serverless Framework, Step Functions, and
Docker for building images pushed to ECR.

## How it works

### The options and what each one is

| Option | What it is underneath | You manage | AWS manages |
|---|---|---|---|
| EC2 | A VM on the Nitro hypervisor with EBS disks | OS, patches, runtime, scaling setup | Hardware, hypervisor, network |
| Lightsail | A bundled VM (disk, IPv4, transfer) on the same infrastructure | OS and app | Everything below, simple networking |
| Elastic Beanstalk | Templates that create EC2, Auto Scaling, and an ALB in your account | App and settings | Platform updates, deployments |
| ECS on EC2 / Managed Instances | Containers placed on EC2 hosts you run, or that ECS runs for you | Task definitions (and hosts on plain EC2) | Scheduling, health, rollouts (and hosts) |
| ECS on Fargate | Each task in its own isolated microVM, no visible host | Image, CPU and memory, scaling | Hosts, patching, isolation |
| ECS Express Mode | One call that builds an ECS service on Fargate, an ALB, scaling, networking | Image, port, health path | The whole stack in your account |
| EKS | Managed Kubernetes control plane; nodes on EC2, Fargate, or Auto Mode | Manifests, add-ons, upgrades (fewer with Auto Mode) | Control plane, and nodes in Auto Mode |
| Lambda Event Functions | Handlers in Firecracker microVMs, one request per environment | Code and configuration | Everything else, scaling to zero |
| Lambda Web Functions | Your Node.js or Python HTTP server, many requests per environment | App code | HTTPS endpoint, scaling, multi-Region |
| AWS Batch | Job queues on EC2, Spot, or Fargate compute environments | Job definitions, queues | Scheduling and capacity |

### EC2: instances, images, and purchase options

**Reading an instance type.** In `c7gn.xlarge`, `c` is the series (compute
optimized), `7` the generation, `gn` the options (`g` Graviton, `n` network
optimized), and `xlarge` the size (4 vCPUs). Other option letters: `a` AMD,
`i` Intel, `d` local NVMe instance store, `e` extra memory or storage, `z`
high frequency, `flex` a cheaper variant that does not guarantee full CPU
all the time.

| Family | Letters | Use |
|---|---|---|
| General purpose | M (M9g with Graviton5 since June 2026, M8g, M8i, M8a) | Web and API servers, most apps |
| Burstable | T (T4g, T3) | Small or spiky servers; CPU credits accrue when idle |
| Compute optimized | C (C9g, C8g, C7i) | CPU-bound APIs, encoding, batch |
| Memory optimized | R, X, U | Caches, in-memory databases, analytics |
| Storage optimized | I, D | High-IOPS local NVMe, big local disks |
| Accelerated | P, G, Inf, Trn | Training and inference, graphics |

Graviton (Arm) instances are usually the cheapest per unit of performance;
Node.js and most container images run on them unchanged when built for
`arm64`.

**What an instance is made of:**

- **AMI:** the boot image (Amazon Linux 2023, Ubuntu, Bottlerocket for
  containers, or your own "golden image"). Amazon Linux 2 reached end of
  support on June 30, 2026.
- **EBS root volume:** a network disk that survives stop and start;
  **instance store** volumes (`d` types) are local NVMe and are wiped when
  the instance stops. Disk types and IOPS math are in
  [disks, RAID, and IOPS](../storage/disks-raid-and-iops.md).
- **User data:** a script that cloud-init runs as root on first boot (16 KB
  limit). Keep it small and idempotent; bake heavy setup into the AMI.
- **Instance profile:** the IAM role the instance's software uses, read
  from the metadata service. Require **IMDSv2** (token-based), which newly
  released instance types and Amazon Linux 2023 default to, and which
  blocks simple SSRF credential theft.
- **Networking:** an ENI in one subnet of one AZ, with security groups
  (see [firewalls and security groups](../cloud-networking/firewalls-security-groups-and-network-acls.md)).

**Purchase options, cheapest first for the same instance:**

| Option | How it works | Fits |
|---|---|---|
| Spot | Spare capacity at up to 90% off; reclaimed with a 2-minute notice | Stateless workers, CI, batch |
| Savings Plans (or older Reserved Instances) | Commit to a spend per hour for 1 or 3 years; Compute Savings Plans also cover Fargate and Lambda | The steady base of a fleet |
| On-Demand | Per-second billing (60-second minimum), no commitment | Spiky or new workloads |
| Capacity Reservations, Dedicated Hosts | Guaranteed capacity in an AZ; a whole physical server | Critical launches; licensing |

### Auto Scaling groups and launch templates

A **launch template** describes one instance (AMI, type, security groups,
role, user data, IMDS settings) and is versioned. An **Auto Scaling group
(ASG)** keeps between `min` and `max` instances running across the subnets
you give it, one per AZ at a time, and replaces any that fail health
checks:

- **Health checks:** `ELB` (the app answers) rather than `EC2` (the VM
  runs), with a grace period longer than app start-up.
- **Scaling:** target tracking (average CPU 50%, or requests per target),
  step, scheduled, and predictive policies.
- **Instance refresh** rolls a new template version through the group;
  a **mixed instances policy** spreads over several types and Spot, so one
  `InsufficientInstanceCapacity` error does not block scaling; **lifecycle
  hooks** and **warm pools** handle bootstrapping and faster scale-out.

Fleet patterns across providers (connection draining, scale-in
protection) are in
[autoscaling server fleets](../../08-devops-and-deployment/load-balancing-and-multi-server/autoscaling-server-fleets.md).

### Lightsail and Elastic Beanstalk

**Lightsail** sells VMs as fixed monthly bundles (SSD, public IPv4, a
transfer allowance) plus simple load balancers, databases, and container
services: the predictable way to run one server on AWS, with VPC peering
to the rest of AWS, but no Auto Scaling groups.

**Elastic Beanstalk** turns a code bundle or Dockerfile into EC2
instances, an ASG, and an ALB in your account, with platform updates and
deployment policies (all at once, rolling, immutable, traffic splitting).
Beanstalk itself is free; you pay for what it creates. New container
projects more often use ECS Express Mode.

### Containers: ECS, Fargate, EKS, and ECR

**ECS concepts.** A **task definition** lists containers, image, CPU and
memory, ports, environment, secrets, logging, and two roles: the
**execution role** (used by ECS to pull the image from ECR and fetch
secrets) and the **task role** (used by your code). A **service** keeps N
tasks running behind a load balancer target group and rolls out new task
definition revisions. A **capacity provider** decides where tasks run:

- **Fargate** (and **Fargate Spot**, reclaimable with a 2-minute warning):
  each task gets its own isolated environment with `awsvpc` networking (an
  ENI and security groups per task), from 0.25 vCPU with 512 MiB up to 32
  vCPU with 244 GB. No hosts to patch; you pay per vCPU-second and
  GB-second, more per unit than EC2.
- **EC2 Auto Scaling group:** you own the hosts (cheaper at steady load,
  more work, daemons and GPUs possible).
- **ECS Managed Instances** (September 2025): ECS provisions, patches
  (about every 14 days), and scales EC2 instances in your account; you pay
  EC2 plus a management charge. A middle ground between Fargate and
  self-managed hosts.

**ECS Express Mode** (late 2025) wraps all of this into one call; you can
edit the generated resources later. It is what AWS recommends to former
App Runner users.

**EKS** runs the Kubernetes control plane (billed per cluster-hour) and
leaves nodes to you: managed node groups, Karpenter, Fargate profiles, or
**EKS Auto Mode**, where AWS manages nodes, scaling, and core add-ons for an
extra per-instance charge. Choose EKS when the team already runs
Kubernetes or needs its ecosystem; for a few services, ECS is simpler. See
the [Kubernetes subject](../../08-devops-and-deployment/kubernetes.md).

**ECR** stores the images. Use immutable tags, scan on push, lifecycle
rules to expire old images, and VPC endpoints so private tasks pull without
a NAT gateway.

### Lambda: the compute primitives

| Primitive (since) | Model | Duration | Scales | Bills for |
|---|---|---|---|---|
| Event Functions (2014; renamed 2026) | A handler per event, one request per environment | Up to 30 minutes (November 2026) | To zero, up to 1,000 new environments per 10 s per function | Requests + GB-seconds |
| Web Functions (October 2026) | Your Node.js or Python HTTP server (Express, Hono) on a port, up to 64 concurrent requests per environment by default | Up to 15 minutes per request (default 30 s) | To zero; optional multi-Region endpoint | Requests + active CPU time + memory over the environment's life |
| MicroVMs (June 2026) | A dedicated VM per user or job that you start, suspend, and resume | Up to 8 hours | Under your control | Per second running + snapshot storage |
| Managed Instances (November 2025) | Event Functions on EC2 in your VPC, multi-concurrent | Up to 30 minutes sync, 90 async | By CPU use, to a minimum you set | EC2 price + 15% fee |
| Durable functions (December 2025) | Event Functions that checkpoint steps and can wait | Workflows up to one year | Like Event Functions | Normal compute (none while suspended in a wait) + durable operations, data written, retention |

The rest of this section is about **Event Functions**, still the default.

**Execution environment lifecycle.** On the first request (or when all
environments are busy), Lambda creates a Firecracker microVM, downloads
the code, starts the runtime, and runs everything at module scope: the
**INIT** phase, which is the cold start. Then it runs the handler
(**INVOKE**). The environment stays warm for later requests and is
eventually shut down. Put SDK clients and database connections at module
scope so warm requests reuse them; keep packages small; use **SnapStart**
(Java, Python, .NET, and container images) to restore from a snapshot, or
**provisioned concurrency** to keep N environments initialized (billed
while configured). A sequence diagram of a cold start is in
[running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md#cold-starts).

![Diagram: three invocation models share execution environments that each handle one request at a time; synchronous callers (API Gateway, function URL, SDK Invoke) get the response or error back and decide to retry; asynchronous sources (S3, SNS, EventBridge) go through Lambda's internal queue, which answers 202, retries twice, then uses a destination or dead-letter queue; event source mappings poll SQS, Kinesis, DynamoDB Streams, or Kafka in batches, and failed items return to the queue until a dead-letter queue takes them; concurrency equals requests per second times duration, 1,000 per Region by default, growing by up to 1,000 environments every 10 seconds per function.](lambda-invocation-models.svg)

**Invocation models** decide who retries:

- **Synchronous** (API Gateway, function URLs, ALB, SDK `Invoke`): the
  caller waits and gets the error; nobody retries unless the caller does.
- **Asynchronous** (S3, SNS, EventBridge, `InvocationType=Event`): Lambda
  queues the event, retries twice on error, keeps events up to 6 hours, then
  sends failures to an on-failure destination or a dead-letter queue.
- **Event source mapping** (SQS, Kinesis, DynamoDB Streams, Kafka, MQ,
  DocumentDB): Lambda polls and invokes with batches. Return
  `batchItemFailures` so only failed SQS messages are retried, and cap
  parallelism with the mapping's **maximum concurrency** (see the SQS page
  in [cloud queues](../../05-application-architecture/message-queues/cloud-queues-sqs-and-sns.md)).

Because events can arrive more than once, every handler must be
**idempotent**.

**Limits that shape designs (Event Functions):**

| Limit | Value |
|---|---|
| Memory | 128 MB to 10,240 MB (CPU scales with memory; 1,769 MB is about one vCPU) |
| Timeout | 30 minutes on demand (Managed Instances: up to 90 minutes for asynchronous and event source mapping invocations, except Amazon MQ and Amazon DocumentDB) |
| Payload | 6 MB request and response (sync), 200 MB streamed response, 1 MB async event |
| Package | 50 MB zipped upload, 250 MB unzipped with layers, 10 GB container image |
| `/tmp` storage | 512 MB to 10,240 MB |
| Environment variables | 4 KB total |
| Concurrency | 1,000 per Region by default (raisable); +1,000 environments per 10 s per function |

**Concurrency math.** Concurrency is requests per second times average
duration in seconds. TaskFlow's API on Event Functions at a peak of 1,200
requests per second:

```text
Normal: 1,200 req/s x 0.25 s = 300 concurrent environments          (fine)
Slow database day: 1,200 x 0.9 s = 1,080 concurrent > 1,000 quota   (throttling: 429s)
Database connections: 1,080 environments x pool of 2 = 2,160        (likely over the DB limit)
Same load on Web Functions (64 requests per environment): 1,080 / 64 = about 17 environments
```

A slow dependency, not traffic, pushed the function over its quota: the
first fix is the query. Then cap the function with **reserved concurrency**
(it both guarantees and limits capacity), raise the Region quota, or move
the API to a model with many requests per environment (Web Functions,
Fargate, Managed Instances).

### Front doors: function URLs, API Gateway, and ALB

| Front door | What it gives you | Choose it when |
|---|---|---|
| Lambda function URL | A free HTTPS endpoint on one function; auth `NONE` or `AWS_IAM`; CloudFront can sign requests with origin access control | One function behind CloudFront, webhooks |
| API Gateway HTTP API | Cheapest gateway: routes, JWT authorizers, CORS, automatic deploys, private integrations through VPC links, 30-second integration limit | Most new APIs in front of Lambda or private services |
| API Gateway REST API | Full feature set: API keys and usage plans, per-client throttling, request validation, caching, WAF, private and edge-optimized endpoints, response streaming, canary releases; 29-second default timeout, raisable for Regional and private APIs | Public APIs sold to customers, strict validation, WAF on the gateway |
| API Gateway WebSocket API | Holds client connections and invokes functions per message | Chat or live updates without servers |
| Application Load Balancer | Lambda as a target next to containers and instances | Mixing functions and containers under one domain |
| ELB for Envoy (GA November 2026) | AWS-managed Envoy proxies with custom filters (Wasm, Lua, external processing) | Containers needing Envoy features or Envoy Gateway ingress, without running Envoy yourself |

API Gateway's account default is 10,000 requests per second with a 5,000
burst per Region, and payloads up to 10 MB. Gateway features versus
reverse proxies are compared in
[API gateways and edge proxies](../reverse-proxy/api-gateways-and-edge-proxies.md).

### Orchestration and scheduling

- **Step Functions** runs state machines with built-in retries, catch
  blocks, parallel branches, and Distributed Map. **Standard** workflows
  last up to a year, run exactly once, and bill per state transition (use
  for orders, approvals, anything non-idempotent); **Express** workflows
  last up to five minutes, run at least once (async) or at most once
  (sync), and bill by executions, duration, and memory.
- **EventBridge Scheduler** creates one-time (`at(...)`) and recurring
  (`rate(...)`, `cron(...)`) schedules with time zones, retries, and
  dead-letter queues, targeting Lambda, SQS, ECS tasks, Step Functions,
  and most AWS APIs: the replacement for cron servers.
- **Lambda durable functions** keep simple multi-step logic in code
  (checkpoint, wait, resume) instead of a separate state machine.

### AWS Batch

Batch accepts **jobs** (a container image plus command and resources) into
**job queues** and runs them on **compute environments** (EC2, Spot,
Fargate, or EKS) that it scales from zero. Array jobs fan one definition
out to thousands of indexes, and dependencies chain jobs. There is no
charge for Batch itself. Use it for nightly reports, media processing, and
simulations that last minutes to hours; for event-driven work under 30
minutes, Lambda is simpler.

### What you pay for, relatively

EC2 and Lightsail bill instance time (plus EBS, public IPv4, and egress);
ECS and EKS on EC2 bill the instances (EKS adds a cluster fee); Fargate
bills vCPU and memory per second while tasks run; Lambda bills requests
and GB-seconds (Web Functions: active CPU and memory); API Gateway and
Step Functions bill per request or transition. For a **steady, always-on API** the order from cheaper to more expensive
per unit of work is usually: EC2 Spot, EC2 with Savings Plans, Lightsail
(transfer included), EC2 On-Demand and ECS on EC2, Fargate, then Lambda
Event Functions at high constant traffic. For **spiky or mostly idle**
work the order flips: Lambda and scale-to-zero options cost almost nothing
until used, while an idle EC2 instance or Fargate task bills every second.
The crossover math is worked out in
[running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md#what-taskflow-api-costs-on-each).

## When to use and when not to use

![Diagram: a decision tree taking the first yes; short event-triggered work goes to Lambda Event Functions with Step Functions; long batch jobs go to AWS Batch; an HTTP API with no servers to manage goes to ECS Express Mode or ECS on Fargate, or Lambda Web Functions to scale to zero; a Kubernetes team goes to EKS with Auto Mode; one small fixed-budget server goes to Lightsail; otherwise EC2 with Auto Scaling or ECS on EC2 or Managed Instances, with Savings Plans for the steady base.](aws-compute-decision-tree.svg)

| Option | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|
| EC2 + ASG | Instances by metric or schedule | Per second + EBS + IPv4 + egress | New-account credits | Full control, Spot and Savings Plans, any software | Patching, AMIs, capacity planning | Low |
| Lightsail | Manual | Flat monthly bundle | New-account credits | Predictable bill, transfer included | Few features, no ASG | Low |
| Elastic Beanstalk | ASG | Resources it creates | No extra | PaaS in your account | Opinionated, slower to evolve | Medium |
| ECS on Fargate / Express Mode | Tasks by metric | vCPU and GB per second | No | No servers, per-task isolation, ALB built in | Higher unit price, no GPUs | Medium |
| ECS on EC2 / Managed Instances | Tasks and hosts | EC2 (+ management charge) | No | Cheaper at steady load, GPUs, daemons | Host capacity to manage (less on Managed Instances) | Medium |
| EKS | Pods and nodes | Cluster fee + nodes | No | Portable Kubernetes, ecosystem | Complexity, upgrades | Low to medium |
| Lambda Event Functions | Per request, to zero | Requests + GB-seconds | Always-free monthly allowance | Zero idle cost, 200+ event sources | Cold starts, one request per environment, limits | High |
| Lambda Web Functions | Per request, to zero | Requests + active CPU + memory | Pay per use | Normal Express app, many requests per environment | New (October 2026), Node.js and Python only | Medium |
| AWS Batch | Compute environments from zero | Underlying EC2 or Fargate | No extra | Queues, retries, array jobs, Spot | Not for request/response | Medium |

### Which to choose

| Scenario | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | Lambda (Web Functions for an Express app) | Lightsail | Scales to zero inside the free allowance; Lightsail if you want a plain server |
| Early startup | ECS Express Mode on Fargate | Lambda Web Functions | A normal container, ALB, and autoscaling from one call; no servers to patch |
| Steady high traffic | ECS on EC2 or Managed Instances with Savings Plans and Graviton | EC2 ASG | Lowest unit cost at constant load, with ECS deployments |
| Spiky traffic | Lambda (Event or Web Functions) | Fargate with aggressive target tracking | Pays per use; watch database connections |
| Global audience | Fargate in two Regions behind CloudFront, or Web Functions multi-Region endpoints | Lambda@Edge or CloudFront Functions for light logic | Compute near users; data still has one home |
| Compliance-heavy (HIPAA BAA) | ECS on Fargate or EC2 in a dedicated account | Lambda | Eligible under AWS's [BAA](https://aws.amazon.com/compliance/hipaa-compliance/), private subnets, full audit; check each service is HIPAA-eligible |
| Heavy egress or large files | Any compute, with files served from S3 through CloudFront | Lightsail (transfer included) | Never stream big files through compute |
| No ops people | ECS Express Mode or Lambda | Elastic Beanstalk | Patching, scaling, and TLS handled |

Avoid Lambda Event Functions for chatty WebSocket servers and steady high
traffic, EKS without someone who owns Kubernetes, a single EC2 instance
for anything that must survive an AZ failure, and new projects on App
Runner.

## Practical examples

### TaskFlow API on EC2 with an Auto Scaling group (Terraform)

```hcl
# infra/ec2/main.tf: TaskFlow API on EC2, at least two instances across AZs behind an ALB target group
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

variable "private_subnet_ids" { type = list(string) } # one subnet per AZ
variable "app_security_group_id" { type = string }
variable "target_group_arn" { type = string }
variable "instance_profile_name" { type = string } # role: ssm:GetParameter on /taskflow/prod/*

# Latest Amazon Linux 2023 for Graviton (arm64), published by AWS as a public SSM parameter
data "aws_ssm_parameter" "al2023_arm64" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64"
}

resource "aws_launch_template" "api" {
  name_prefix            = "taskflow-api-"
  image_id               = data.aws_ssm_parameter.al2023_arm64.insecure_value
  instance_type          = "t4g.small"
  vpc_security_group_ids = [var.app_security_group_id]
  user_data              = filebase64("${path.module}/user-data.sh")

  iam_instance_profile {
    name = var.instance_profile_name
  }

  metadata_options {
    http_tokens                 = "required" # IMDSv2 only
    http_put_response_hop_limit = 2          # lets containers on the host reach IMDS
  }

  block_device_mappings {
    device_name = "/dev/xvda"
    ebs {
      volume_size = 20
      volume_type = "gp3"
      encrypted   = true
    }
  }

  tag_specifications {
    resource_type = "instance"
    tags          = { Name = "taskflow-api" }
  }
}

resource "aws_autoscaling_group" "api" {
  name                      = "taskflow-api"
  min_size                  = 2
  max_size                  = 6
  vpc_zone_identifier       = var.private_subnet_ids
  target_group_arns         = [var.target_group_arn]
  health_check_type         = "ELB" # replace instances the load balancer marks unhealthy
  health_check_grace_period = 120

  launch_template {
    id      = aws_launch_template.api.id
    version = aws_launch_template.api.latest_version
  }

  # A new launch template version (new AMI, new image tag) rolls through the group
  instance_refresh {
    strategy = "Rolling"
    preferences {
      min_healthy_percentage = 50
    }
  }

  lifecycle {
    ignore_changes = [desired_capacity] # owned by the scaling policy, not Terraform
  }
}

resource "aws_autoscaling_policy" "cpu_target" {
  name                   = "cpu-50-percent"
  autoscaling_group_name = aws_autoscaling_group.api.name
  policy_type            = "TargetTrackingScaling"

  target_tracking_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ASGAverageCPUUtilization"
    }
    target_value = 50
  }
}
```

```bash
#!/bin/bash
# infra/ec2/user-data.sh: runs once as root on first boot (cloud-init); installs Docker and starts the API
set -euo pipefail
dnf install -y docker
systemctl enable --now docker

# IMDSv2: get a session token first, then read the Region
TOKEN=$(curl -sS -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
REGION=$(curl -sS -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/region)

# The instance role allows reading this one SecureString; nothing secret is baked into the AMI
aws ssm get-parameter --region "$REGION" --name /taskflow/prod/mongodb-uri --with-decryption \
  --query Parameter.Value --output text | sed 's/^/MONGODB_URI=/' > /etc/taskflow.env
chmod 600 /etc/taskflow.env

docker run -d --name taskflow-api --restart=always -p 3000:3000 \
  --env-file /etc/taskflow.env -e NODE_ENV=production \
  ghcr.io/example/taskflow-api:1.9.0
```

- `min_size = 2` across private subnets in two AZs means one zone can fail
  while the other instance keeps serving.
- `health_check_type = "ELB"` replaces instances whose app stops answering,
  not only dead VMs; `instance_refresh` rolls new versions through the group.
- The AMI comes from AWS's public SSM parameter, so a plan after an AMI
  release creates a new template version and the refresh picks it up.
- Configuration passes `terraform validate` with Terraform 1.17 and AWS
  provider 6.x. The VPC, ALB, and target group come from the
  [reference architecture](taskflow-on-aws-reference-architecture.md).

### The same API with ECS Express Mode

```bash
# One call: ECS service on Fargate, ALB, target group, health checks, autoscaling, security groups
aws ecs create-express-gateway-service \
  --service-name taskflow-api \
  --execution-role-arn arn:aws:iam::111122223333:role/ecsTaskExecutionRole \
  --infrastructure-role-arn arn:aws:iam::111122223333:role/ecsInfrastructureRoleForExpressServices \
  --primary-container '{
      "image": "111122223333.dkr.ecr.us-east-1.amazonaws.com/taskflow-api:1.9.0",
      "containerPort": 3000,
      "environment": [{ "name": "NODE_ENV", "value": "production" }]
    }' \
  --health-check-path "/readyz" \
  --scaling-target '{"minTaskCount":2,"maxTaskCount":6}'
```

Provisioning takes a few minutes and prints a default URL; add a custom
domain and ACM certificate on the ALB afterwards. Everything it creates is
ordinary ECS, ALB, and VPC resources you can manage later in Terraform.

### Event-driven pieces with AWS SAM

```yaml
# infra/serverless/template.yaml: TaskFlow's event-driven pieces on Lambda (AWS SAM)
AWSTemplateFormatVersion: "2010-09-09"
Transform: AWS::Serverless-2016-10-31
Description: TaskFlow export worker, webhook endpoint, and nightly cleanup

Globals:
  Function:
    Runtime: nodejs24.x
    Architectures: [arm64]
    MemorySize: 512
    Timeout: 30
    LoggingConfig:
      LogFormat: JSON

Resources:
  ExportDeadLetterQueue:
    Type: AWS::SQS::Queue
    Properties:
      MessageRetentionPeriod: 1209600 # 14 days to inspect and redrive

  ExportQueue:
    Type: AWS::SQS::Queue
    Properties:
      VisibilityTimeout: 720 # at least 6 x the worker's timeout
      RedrivePolicy:
        deadLetterTargetArn: !GetAtt ExportDeadLetterQueue.Arn
        maxReceiveCount: 5

  ExportWorker:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: dist/
      Handler: export-worker.handler
      Timeout: 120
      Environment:
        Variables:
          EXPORTS_BUCKET: example-taskflow-uploads
          MONGODB_SECRET_ID: taskflow/prod/mongodb-uri # the name, not the value
      Policies:
        - S3WritePolicy:
            BucketName: example-taskflow-uploads
        - AWSSecretsManagerGetSecretValuePolicy:
            SecretArn: !Sub "arn:aws:secretsmanager:${AWS::Region}:${AWS::AccountId}:secret:taskflow/prod/mongodb-uri-*"
      Events:
        ExportJobs:
          Type: SQS
          Properties:
            Queue: !GetAtt ExportQueue.Arn
            BatchSize: 10
            MaximumBatchingWindowInSeconds: 5
            FunctionResponseTypes: [ReportBatchItemFailures]
            ScalingConfig:
              MaximumConcurrency: 20 # never more than 20 workers hit MongoDB

  WebhookReceiver:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: dist/
      Handler: webhook.handler
      Events:
        Webhook:
          Type: HttpApi
          Properties:
            Path: /webhooks/payments
            Method: POST

  NightlyCleanup:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: dist/
      Handler: cleanup.handler
      Timeout: 600
      Events:
        Nightly:
          Type: ScheduleV2
          Properties:
            ScheduleExpression: cron(30 2 * * ? *)
            ScheduleExpressionTimezone: Asia/Kolkata
            RetryPolicy:
              MaximumRetryAttempts: 2
```

- The SQS event source mapping polls the queue; `MaximumConcurrency: 20`
  caps parallel workers so a backlog of 10,000 exports cannot open
  thousands of database connections.
- `ReportBatchItemFailures` retries only failed messages; after five
  receives a message moves to the dead-letter queue.
- `ScheduleV2` creates an EventBridge Scheduler schedule with a time zone
  (2:30 AM in India) and retries; `HttpApi` creates an HTTP API route.
- The template passes `cfn-lint` (which understands the SAM transform);
  deploy with `sam build && sam deploy --guided`.

### The export worker handler

```ts
// src/export-worker.ts: SQS-triggered CSV export with partial batch failures (Lambda, Node.js 24)
import type { SQSEvent, SQSBatchResponse, SQSBatchItemFailure } from "aws-lambda";
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { SecretsManagerClient, GetSecretValueCommand } from "@aws-sdk/client-secrets-manager";
import { MongoClient } from "mongodb";

interface ExportJob {
  jobId: string;
  teamId: string;
}

// Module scope runs once per execution environment (INIT); warm invocations reuse it.
const s3 = new S3Client({});
const secrets = new SecretsManagerClient({});
const mongo: Promise<MongoClient> = secrets
  .send(new GetSecretValueCommand({ SecretId: process.env.MONGODB_SECRET_ID }))
  .then(({ SecretString }) => new MongoClient(SecretString!, { maxPoolSize: 2 }).connect());

const csvCell = (v: unknown): string => `"${String(v ?? "").replace(/"/g, '""')}"`;

export const handler = async (event: SQSEvent): Promise<SQSBatchResponse> => {
  const client = await mongo;
  const failures: SQSBatchItemFailure[] = [];

  for (const record of event.Records) {
    try {
      const job = JSON.parse(record.body) as ExportJob;
      const tasks = await client
        .db("taskflow")
        .collection("tasks")
        .find({ teamId: job.teamId }, { projection: { title: 1, status: 1, dueDate: 1 } })
        .toArray();

      const rows = tasks.map((t) => [t._id, t.title, t.status, t.dueDate].map(csvCell).join(","));
      // Idempotent: the key comes from the job ID, so a redelivered message overwrites the same file.
      await s3.send(
        new PutObjectCommand({
          Bucket: process.env.EXPORTS_BUCKET,
          Key: `exports/${job.teamId}/${job.jobId}.csv`,
          Body: ["id,title,status,dueDate", ...rows].join("\n"),
          ContentType: "text/csv",
        }),
      );
    } catch (err) {
      console.error(JSON.stringify({ msg: "export failed", messageId: record.messageId, err: String(err) }));
      failures.push({ itemIdentifier: record.messageId }); // only this message is retried
    }
  }
  return { batchItemFailures: failures };
};
```

The secret is read once per environment at INIT, never put in an
environment variable; the pool of two connections times the mapping's
maximum concurrency of 20 bounds the database to 40 connections from this
function. The file type-checks under `tsc --strict` with `@types/aws-lambda`.

## Best practices

- Choose per workload: containers for the long-running API, Lambda for
  events and glue, Batch for heavy jobs.
- Prefer Graviton (`arm64`) builds for EC2, Fargate, and Lambda.
- Run at least two instances or tasks in different AZs behind a load
  balancer with `ELB` health checks.
- Build immutable images (AMIs or containers) in CI; keep user data small.
- Require IMDSv2; give every instance, task, and function its own role.
- Buy Savings Plans for the steady base, use Spot for interruptible
  capacity, keep peaks On-Demand.
- For Lambda: initialize at module scope, keep handlers idempotent, cap
  concurrency in front of databases, and send failures to a DLQ.
- Put function URLs and APIs behind CloudFront and WAF for custom domains
  and protection.
- Check quotas (vCPUs, Lambda concurrency, API Gateway) before launches.

## In production

- **Lambda throttles during a database slowdown.**
  *Detect:* `Throttles` and `ConcurrentExecutions` metrics hit the quota
  while `Duration` rises. *Cause:* concurrency = requests x duration; slow
  queries multiply environments. *Fix:* fix the query, set reserved
  concurrency per function, add a cache, or move the API to a
  multi-concurrent model.
- **ASG instances cycle every few minutes.**
  *Detect:* activity history shows launches and terminations for failed
  ELB health checks. *Cause:* the grace period is shorter than app start
  time, or the health path needs the database. *Fix:* raise the grace
  period, and make the load balancer's health check a cheap readiness
  endpoint.
- **Fargate tasks stop with "CannotPullContainerError".**
  *Detect:* stopped-task reason in the ECS console or `describe-tasks`.
  *Cause:* private subnet without a NAT gateway or ECR VPC endpoints, or an
  execution role without ECR permissions. *Fix:* add ECR (api and dkr), S3,
  and CloudWatch Logs endpoints, or a NAT route; check the execution role.
- **SQS messages are processed many times.**
  *Detect:* duplicate exports; `ApproximateReceiveCount` above 1.
  *Cause:* visibility timeout shorter than processing, or a batch failing
  as a whole. *Fix:* visibility timeout at least six times the function
  timeout, `ReportBatchItemFailures`, idempotent writes.
- **API Gateway returns 504 after 29 seconds.**
  *Detect:* `IntegrationLatency` at the limit. *Cause:* synchronous work
  longer than the integration timeout. *Fix:* return `202 Accepted`, queue
  the job, let the client poll; or raise the Regional REST API timeout
  quota if the work truly must be synchronous.

## Important terminology

- **Instance type:** Series, generation, options, and size, as in
  `c7gn.xlarge`.
- **AMI / user data / instance profile:** Boot image / first-boot script /
  the role an instance uses.
- **Launch template / Auto Scaling group:** Versioned instance recipe / the
  group that keeps N instances healthy.
- **Spot, Savings Plans, On-Demand:** Reclaimable discounted capacity,
  committed spend, and pay-as-you-go.
- **Task definition / service / capacity provider (ECS):** Container
  recipe / N running tasks / where tasks run.
- **Execution role vs task role:** What ECS uses to start a task versus
  what your code uses.
- **Execution environment / cold start:** A Lambda microVM / the INIT work
  when a new one is created.
- **Reserved vs provisioned concurrency:** A cap and guarantee for a
  function versus pre-initialized environments.
- **Event source mapping:** Lambda's poller for queues and streams.
- **Standard vs Express workflow:** Step Functions' long exactly-once
  versus short high-volume modes.

## Common mistakes and misconceptions

- Running one EC2 instance and calling it production.
- `EC2` health checks on an ASG behind a load balancer.
- Thinking Fargate is always cheaper because there are no servers; per
  unit it costs more than EC2.
- Large database pools in every Lambda environment.
- Assuming Lambda's timeout is still 15 minutes, or that every event
  source allows 30.
- Synchronous APIs for work longer than the gateway timeout.
- Non-idempotent handlers for at-least-once events.
- EKS for two services and no Kubernetes owner.
- Starting new projects on App Runner or Amazon Linux 2.

## Revision questions

1. Decode `m8gd.2xlarge` and say what happens to its local disk on stop.
2. Explain the difference between an ECS execution role and a task role,
   and which one reads the app's database secret at runtime.
3. Compare Fargate, ECS Managed Instances, and ECS on self-managed EC2:
   who patches the hosts, and how does each bill?
4. **Calculation.** A function averages 400 ms at 900 requests per second.
   How many concurrent environments does it need, and what happens if a
   dependency slows it to 1.5 s? (Answer: 900 x 0.4 = 360; 900 x 1.5 =
   1,350, above the default 1,000, so requests are throttled.)
5. Which invocation model retries automatically, how many times, and where
   do failures go for each?
6. When would you put an HTTP API, a REST API, or a function URL in front of
   a function?
7. Pick compute for: a nightly two-hour video job, a webhook receiver, the
   TaskFlow API, and a Kubernetes-standardized platform team. Justify each.
8. Why does `MaximumConcurrency` on an SQS event source protect a database
   better than a bigger pool?

## Further learning

- [Amazon EC2 instance types](https://aws.amazon.com/ec2/instance-types/)
- [EC2 Auto Scaling user guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
- [Amazon ECS developer guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [What is AWS Lambda?](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Lambda quotas](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
- [Choose between REST APIs and HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [Step Functions workflow types](https://docs.aws.amazon.com/step-functions/latest/dg/choosing-workflow-type.html)
- [AWS SAM developer guide](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- Next: [Amazon S3 in depth](amazon-s3-in-depth.md). Back to the [AWS overview](../aws.md).
