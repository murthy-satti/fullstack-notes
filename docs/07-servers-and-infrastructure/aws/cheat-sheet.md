# AWS Cheat Sheet

Quick revision of the AWS lessons, for the day before an interview or a
deploy.

## Key commands

| Command | What it does |
|---|---|
| `aws sso login --sso-session example` | Signs in once for every SSO profile in `~/.aws/config` |
| `aws sts get-caller-identity` | Shows the account and identity in use (run it first when denied) |
| `aws ec2 describe-availability-zones --query 'AvailabilityZones[].[ZoneName,ZoneId]'` | Maps zone names to account-independent AZ IDs |
| `aws service-quotas list-service-quotas --service-code lambda` | Lists quotas before a launch |
| `aws account list-regions --region-opt-status-contains ENABLED ENABLED_BY_DEFAULT` | Shows which Regions the account can use |
| `aws ecs create-express-gateway-service ...` | ECS Express Mode: Fargate service, ALB, scaling in one call |
| `aws ecs wait services-stable --cluster taskflow --services taskflow-api` | Blocks until a deployment settles |
| `aws s3api put-bucket-lifecycle-configuration --bucket <b> --lifecycle-configuration file://lifecycle.json` | Applies lifecycle rules |
| `aws s3api put-bucket-notification-configuration --bucket <b> --notification-configuration file://notification.json` | Sends S3 events to Lambda, SQS, SNS |
| `aws s3 cp dist/index.html s3://<web-bucket>/ --cache-control "no-cache"` | Deploys the SPA entry point last |
| `aws cloudfront create-invalidation --distribution-id <id> --paths "/index.html"` | Refreshes the edge copy |
| `aws budgets create-budget --account-id <id> --budget file://budget.json --notifications-with-subscribers file://notifications.json` | Forecast and actual spend alerts |

## Key configuration

```ts
// src/storage/presign.ts (excerpt): avoid the default-checksum trap; sign type and size
const s3 = new S3Client({ region, requestChecksumCalculation: "WHEN_REQUIRED" });
const url = await getSignedUrl(s3, new PutObjectCommand({ Bucket, Key, ContentType, ContentLength }),
  { expiresIn: 300, signableHeaders: new Set(["content-type", "content-length"]) });
```

```hcl
# envs/prod/backend.tf (excerpt): Terraform state in S3 with native locking
backend "s3" {
  bucket       = "example-taskflow-tfstate"
  key          = "prod/terraform.tfstate"
  region       = "us-east-1"
  encrypt      = true
  use_lockfile = true
}
```

```yaml
# infra/serverless/template.yaml (excerpt): SQS worker that retries only failed messages, capped at 20
Events:
  ExportJobs:
    Type: SQS
    Properties:
      Queue: !GetAtt ExportQueue.Arn
      FunctionResponseTypes: [ReportBatchItemFailures]
      ScalingConfig:
        MaximumConcurrency: 20
```

OAC bucket policy: allow `cloudfront.amazonaws.com` `s3:GetObject` with
`AWS:SourceArn` equal to your distribution ARN; deny
`aws:SecureTransport` false.

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| A container API without servers | ECS Express Mode or ECS on Fargate | ALB, scaling, per-task isolation |
| Lowest unit cost at steady load | ECS on EC2 or Managed Instances, Graviton, Savings Plans | EC2 pricing with commitments |
| Event handlers and glue | Lambda Event Functions | Zero idle cost, 200+ event sources |
| An Express app that scales to zero | Lambda Web Functions | Many requests per environment |
| Kubernetes | EKS (Auto Mode for less node work) | Ecosystem and portability |
| One small server | Lightsail | Flat bundle, transfer included |
| Long batch jobs | AWS Batch on Spot or Fargate | Queues, retries, array jobs |
| Public files or a website | Private S3 + CloudFront with OAC | HTTPS, cache, WAF, no public bucket |
| Unknown access pattern for large objects | S3 Intelligent-Tiering | No retrieval fees |
| Undeletable backups | Versioning + Object Lock (compliance) + cross-account replica | Survives stolen credentials |
| MongoDB on AWS | Atlas M10+ via PrivateLink; DocumentDB 8.0 runner-up | Same engine vs AWS-native |
| Relational from scratch | Aurora PostgreSQL (Serverless v2) or RDS | Managed failover, replicas |
| Key lookups at any scale | DynamoDB | Serverless, predictable latency |
| Engineers' access | IAM Identity Center + MFA | No long-lived keys |

## Numbers and defaults to remember

- 39 Regions, 124 AZs, at least 3 AZs per Region, 750+ CloudFront PoPs;
  opt-in Regions are those launched after March 20, 2019.
- Lambda Event Functions: 128-10,240 MB, 30-minute timeout on demand
  (November 2026), 6 MB sync payload, 1 MB async, 250 MB unzipped package,
  10 GB image, 1,000 concurrency per Region, +1,000 environments per 10 s
  per function; async retries twice, events kept up to 6 hours.
- API Gateway: 10,000 requests/s (burst 5,000) per Region; REST timeout
  29 s by default (raisable for Regional and private), HTTP API 30 s; 10 MB
  payloads.
- SQS messages up to 1 MiB; visibility timeout at least 6x the function
  timeout.
- Step Functions: Standard up to 1 year (exactly once), Express up to 5
  minutes.
- Fargate tasks: 0.25 vCPU / 512 MiB up to 32 vCPU / 244 GB.
- Spot: up to 90% off, 2-minute interruption notice.
- S3: objects up to 50 TB, single PUT 5 GB, parts 5 MiB-5 GiB, 10,000
  parts; 3,500 writes and 11,000 reads per second per partitioned prefix;
  10,000 buckets by default; presigned URLs up to 7 days (less with role
  credentials).
- S3 classes: IA minimum 30 days and 128 KB; Glacier Instant and
  Flexible 90 days; Deep Archive 180 days; objects under 128 KB are not
  transitioned by default.
- IAM: managed policy 6,144 characters; role sessions 1 to 12 hours. SCP
  10,240 characters and 10 per target; RCP 5,120 and 5.
- ACM public certificates: 198 days. Amazon Linux 2 ended June 30, 2026;
  CLI v1 support ends July 15, 2027; X-Ray SDKs February 25, 2027.

## Top mistakes

- **Building on closed services.** App Runner, S3 Object Lambda, S3 Select:
  use ECS Express Mode, CloudFront with Lambda, Athena.
- **Presigned PUT with default checksums.** Uploads fail; set
  `WHEN_REQUIRED`.
- **A public bucket or website endpoint for a site.** Use CloudFront with
  OAC.
- **Versioning without noncurrent expiry.** Storage grows forever.
- **One AZ, one task, one worker.** Run two of everything across AZs.
- **Internet-facing ALB next to CloudFront.** Attackers skip the WAF;
  use a VPC origin.
- **Big database pools in every function or task.** Multiply by maximum
  concurrency first.
- **Daily work as root or with access keys.** Identity Center and roles.
- **No budget alert.** Forecast alerts and a Region-deny SCP on day one.

## Where to go deeper

- [AWS global infrastructure and core services](aws-global-infrastructure-and-core-services.md)
- [Compute on AWS](compute-on-aws.md)
- [Amazon S3 in depth](amazon-s3-in-depth.md)
- [TaskFlow on AWS: reference architecture](taskflow-on-aws-reference-architecture.md)
- [AWS interview questions and answers](interview-questions-and-answers.md)

Back to the [AWS overview](../aws.md).
