# AWS

Amazon Web Services (AWS) is the largest public cloud: more than two
hundred services, from virtual machines and object storage to managed
databases, queues, functions, and AI models, that you rent by the second,
the request, or the gigabyte and control entirely through APIs. Every
console click, CLI command, and Terraform plan is an HTTPS call that IAM
authorizes, so learning AWS means learning three things at once: the
physical layout (Regions and Availability Zones), the handful of services
that almost every application uses, and the account and permission model
that decides who can call what. This subject uses the TaskFlow API
(Node.js 24, Express, MongoDB) and TaskFlow Web (a React and Vite static
build) as its running example.

## What AWS provides

- **Global infrastructure on demand:** 39 Regions with 124 Availability
  Zones in late 2026, plus 750+ CloudFront points of presence, so you can
  place servers near users and survive a data-center failure without
  owning one.
- **Building blocks at every level of abstraction:** EC2 virtual machines,
  containers on ECS, EKS, and Fargate, Lambda functions, and managed
  databases, so the same account can run a legacy VM and a serverless API.
- **Storage that never fills up:** Amazon S3 for files of any size, with
  storage classes from millisecond access to archives restored in hours.
- **One permission system for everything:** IAM roles and policies,
  multi-account guardrails in AWS Organizations, and CloudTrail recording
  every API call.
- **Pay for use, with a bill to manage:** most services bill per second,
  per request, or per gigabyte, and data leaving AWS (egress) is billed
  separately, so budgets and alerts are part of the setup, not an extra.

## How a typical AWS deployment works

1. A user's browser asks **Route 53** for the address of
   `app.example.com` and gets the nearest **CloudFront** edge location.
2. CloudFront terminates TLS with a free **ACM** certificate, runs **AWS
   WAF** rules, and serves the cached React build. On a cache miss it reads
   the files from a private **S3** bucket.
3. API calls to `api.example.com` pass through CloudFront too (same WAF,
   no caching) to an **Application Load Balancer**, which spreads them
   across **ECS tasks on Fargate** in two Availability Zones, so one zone
   can fail without an outage.
4. The tasks assume an **IAM role** (no access keys), read the database
   URI from **Secrets Manager**, and query **MongoDB Atlas** or **Amazon
   DocumentDB** over a private connection.
5. Slow work such as CSV exports goes onto an **SQS** queue that worker
   tasks consume; uploads go straight from the browser to S3 with
   **presigned URLs**, so file bytes never pass through the API.
6. **CloudWatch** collects logs, metrics, and alarms, **CloudTrail**
   records every API call, and **AWS Budgets** warns before the bill
   surprises anyone.

![Diagram: users ask Route 53 for the address of app.example.com and send HTTPS to CloudFront, which runs WAF rules, terminates TLS with an ACM certificate, and caches at 750+ points of presence; inside one Region, CloudFront reads the static web app from a private S3 web bucket through origin access control and forwards API calls to an Application Load Balancer; the load balancer sends them to an ECS service on Fargate with one API task in each of two Availability Zones; the tasks pull their image from ECR, read secrets from Secrets Manager, queue export jobs on SQS for worker tasks, and query MongoDB Atlas or DocumentDB over a private link; VPC endpoints give private access to S3, ECR, and logs; browsers upload files straight to the S3 uploads bucket with presigned PUT URLs; a band at the bottom lists what applies everywhere: IAM roles, CloudWatch logs and alarms, CloudTrail audit, Budgets, and one account per environment.](aws-overview.svg)

## Practical example

The first five minutes with the AWS CLI v2 on a laptop, signing in
through IAM Identity Center instead of creating access keys:

```bash
# aws-first-steps.sh: sign in with SSO, check who you are, look around
aws configure sso                         # one-time: start URL, Region, account, role -> profile "taskflow-dev"
aws sso login --profile taskflow-dev      # opens the browser; credentials last for the session only
aws sts get-caller-identity --profile taskflow-dev   # which account and role am I using?
aws ec2 describe-availability-zones --region us-east-1 \
  --query 'AvailabilityZones[].ZoneName' --output text --profile taskflow-dev
aws s3 ls --profile taskflow-dev          # buckets in the account (all Regions)
```

Example output of `get-caller-identity` (account ID is a placeholder):

```text
{
    "UserId": "AROAEXAMPLEID:dev@example.com",
    "Account": "111122223333",
    "Arn": "arn:aws:sts::111122223333:assumed-role/AWSReservedSSO_Developer_0123456789abcdef/dev@example.com"
}
```

The `assumed-role` ARN shows that the CLI holds temporary role
credentials, not a long-lived key. Run `get-caller-identity` first
whenever a command is denied: half of all "access denied" puzzles are the
wrong profile or the wrong account.

## AWS topic map

**Foundations**

- [AWS global infrastructure and core services](aws/aws-global-infrastructure-and-core-services.md):
  Regions, AZs, edge, the catalogue of core services and what each is
  used for, tooling and quotas, and setting up an account safely.

**Running code**

- [Compute on AWS](aws/compute-on-aws.md): EC2, Auto Scaling,
  Lightsail, Elastic Beanstalk, ECS, Fargate, EKS, Lambda, API Gateway,
  Step Functions, Batch, and which to pick.

**Storing data**

- [Amazon S3 in depth](aws/amazon-s3-in-depth.md): how S3 works, security,
  presigned URLs, events, static websites, and a use-case catalogue with a
  recipe for each.

**Putting it together**

- [TaskFlow on AWS: reference architecture](aws/taskflow-on-aws-reference-architecture.md):
  the whole stack end to end, choosing the data layer (RDS, Aurora,
  DynamoDB, DocumentDB or MongoDB Atlas, ElastiCache, EBS, EFS, FSx,
  OpenSearch), Terraform, scaling, and what to cut on a small budget.

**Review:** [interview questions and answers](aws/interview-questions-and-answers.md) · [cheat sheet](aws/cheat-sheet.md)

## Developer perspective and common misconceptions

Treat AWS as an API, not a website. Build in a separate account per
environment, keep every resource in Terraform or CDK, give workloads
roles instead of keys, and put a budget alert on the account before the
first deploy. The broader comparisons (AWS against Azure and Google Cloud,
budget providers, PaaS) live in
[cloud providers](cloud-providers.md) and
[hosting and platforms](../08-devops-and-deployment/hosting-and-platforms.md);
networking inside a VPC lives in [cloud networking](cloud-networking.md).

- "AWS is secure by default, so my data is safe." AWS secures the
  hardware, hypervisor, and its services; your IAM policies, bucket
  settings, security groups, and patches are yours (the shared
  responsibility model).
- "A Region is a data center." A Region is a cluster of Availability
  Zones, each of which is one or more data centers with separate power and
  networking. Multi-AZ survives a building failure; multi-Region survives
  a Regional outage, at much higher cost and complexity.
- "Serverless means free when small." Lambda and S3 cost almost nothing at
  low volume, but NAT gateways, load balancers, public IPv4 addresses, and
  egress bill by the hour or gigabyte whether or not anyone uses the app.
- "The root user is the admin account." The root user is for a handful
  of account-level tasks only; daily work happens through roles.
- "S3 is just a disk in the cloud." It is an HTTP object store: no partial
  writes, no file locks, and keys are not real folders.
- "Old blog posts still apply." Services change fast: App Runner closed
  to new customers in April 2026, Lambda's maximum timeout became 30
  minutes in November 2026, and S3 objects can now be 50 TB. Check the
  current documentation.

## Further learning

- [AWS global infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)
- [AWS documentation](https://docs.aws.amazon.com/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [AWS CLI v2 user guide](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
- [AWS lifecycle changes (services in maintenance or sunset)](https://docs.aws.amazon.com/general/latest/gr/service-lifecycle.html)
- [AWS interview questions and answers](aws/interview-questions-and-answers.md)
