# Amazon S3 in Depth

Amazon S3 (Simple Storage Service) is AWS's object store: you put whole
files (objects) under names (keys) in containers (buckets), and read them
back over HTTPS from anywhere your permissions allow. It is also the most
reused building block on AWS: the same bucket feature set stores user
uploads, hosts static websites, keeps backups for years, feeds data lakes,
holds Terraform state, and triggers functions.

This lesson goes beneath the basics. It covers how S3 names, stores, and
scales objects; storage classes and lifecycle; versioning, replication, and
Object Lock; access control and encryption; presigned URLs, multipart
uploads, and events; CloudFront and static website hosting; and a
**use-case catalogue** with a working recipe for each job. Provider
comparisons, prices, egress math, and presigned **POST** forms are in
[object and file storage](../../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md);
archive classes and Object Lock retention in
[backup and archive storage](../../08-devops-and-deployment/hosting-and-platforms/backup-and-archive-storage.md).

## Why it matters

Almost every AWS architecture has a bucket in it, and most S3 incidents
are configuration, not outages: a bucket made public "to make images
work", a presigned URL that silently fails after an SDK upgrade, an
event that triggers itself in a loop, versioning that quietly doubles the
storage bill, or a lifecycle rule that moves tiny objects into a class
where they cost more. Knowing how S3 behaves underneath (strong
consistency, prefixes and request rates, delete markers, what a signature
covers) turns these from surprises into design decisions.

## Real-world usage

- **Scale.** AWS's
  [twentieth-anniversary post](https://aws.amazon.com/blogs/aws/twenty-years-of-amazon-s3-and-building-whats-next/)
  (March 2026) says S3 "stores more than 500 trillion objects and serves
  more than 200 million requests per second globally across hundreds of
  exabytes of data", and that the maximum object size grew from 5 GB in
  2006 to 50 TB (December 2025).
- **Consistency.** Since December 2020, S3 provides
  [strong read-after-write consistency](https://aws.amazon.com/s3/consistency/)
  for every PUT, DELETE, and LIST in all Regions at no cost, which is why
  tools that once needed extra consistency layers on top of S3 dropped
  them.
- **Locking with conditional writes.** Terraform 1.11's S3 backend can
  lock state with `use_lockfile`, a lock file created with an S3
  conditional write (`If-None-Match`), so the separate DynamoDB lock table
  is no longer needed
  ([S3 backend docs](https://developer.hashicorp.com/terraform/language/backend/s3)).
- **Secure by default keeps tightening.** New buckets block public access
  and disable ACLs (since April 2023), encrypt with SSE-S3 (since January
  2023), and, since April 2026,
  [reject SSE-C writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/default-s3-c-encryption-setting-faq.html)
  unless you re-enable them.

**Popular tools and providers:** the AWS CLI (`aws s3` and `aws s3api`),
SDK v3 packages (`@aws-sdk/client-s3`, `s3-request-presigner`,
`lib-storage`), rclone and s5cmd for bulk copies, Mountpoint for Amazon
S3, Terraform's `aws_s3_*` resources, and S3-compatible stores (R2, B2,
MinIO) that reuse the same API.

## How it works

### Buckets, keys, and objects

- **Bucket types.** *General purpose buckets* are the classic kind
  (10,000 per account by default, up to 1 million). *Directory buckets*
  hold S3 Express One Zone data in one AZ for single-digit-millisecond
  access. *Table buckets* (S3 Tables) store Apache Iceberg tables, and
  *vector buckets* (S3 Vectors, GA December 2025) store embeddings for
  similarity search.
- **Names.** Bucket names are 3-63 lowercase characters and, in the
  default namespace, unique across all AWS accounts. Since March 2026 you
  can instead create buckets in your **account regional namespace**
  (names ending in `-<account-id>-<region>-an`), which no other account
  can take.
- **Keys.** A key is the full name, such as
  `teams/t1/tasks/42/9f3c.pdf`. Slashes are ordinary characters: there are
  no folders, only prefixes that consoles display as folders.
- **Objects.** Bytes plus system metadata (size, ETag, `Content-Type`,
  storage class, checksum) and up to 2 KB of user metadata, plus up to 10
  tags. Objects are immutable: an update writes a whole new object (or a
  new version). A single PUT can be up to 5 GB; multipart uploads build
  objects up to 50 TB.
- **Consistency.** After a successful write or delete, every read and
  LIST sees it. **Conditional writes** (`If-None-Match: *` to create only
  if absent, `If-Match: <etag>` to update only if unchanged, and
  conditional deletes since September 2025) give you compare-and-swap for
  locks and safe concurrent updates.
- **Request rates.** S3 supports at least 3,500 PUT/COPY/POST/DELETE and
  11,000 GET/HEAD requests per second per **partitioned prefix**, and adds
  partitions as traffic grows; while it scales you may see `503 Slow
  Down`. Spread hot traffic over many prefixes (for example a short hash at
  the start of the key) and retry with backoff, which the SDKs do.

### Storage classes and lifecycle

The class is a per-object setting. Prices and the cost ladder are in
[object and file storage](../../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md#amazon-s3-and-its-storage-classes);
the behaviour that matters for design is:

| Class | Access | AZs | Minimum duration | Minimum billed size | Typical use |
|---|---|---|---|---|---|
| Standard | Milliseconds | 3+ | None | None | Active data, the default |
| Intelligent-Tiering | Milliseconds (optional archive tiers: hours) | 3+ | None | Objects under 128 KB stay in the frequent tier | Unknown or changing access |
| Standard-IA | Milliseconds, per-GB retrieval fee | 3+ | 30 days | 128 KB | Read about monthly |
| One Zone-IA | Milliseconds, retrieval fee | 1 | 30 days | 128 KB | Re-creatable copies |
| Express One Zone | Single-digit milliseconds | 1 (you choose) | None | None | Hot data read by compute in the same AZ |
| Glacier Instant Retrieval | Milliseconds, higher retrieval fee | 3+ | 90 days | 128 KB | Archives read quarterly |
| Glacier Flexible Retrieval | Restore first: minutes to 12 hours | 3+ | 90 days | 40 KB overhead | Archives read yearly |
| Glacier Deep Archive | Restore first: within 12 or 48 hours | 3+ | 180 days | 40 KB overhead | Compliance records |

All classes are designed for 11 nines (99.999999999%) of durability;
availability ranges from 99.99% (Standard) to 99.5% (One Zone-IA).
**Intelligent-Tiering** moves each object to an infrequent tier after 30
days without access and to an archive-instant tier after 90, with no
retrieval fees, for a small per-object monitoring fee.

**Lifecycle rules** act on objects by prefix, tag, or size:

- **Transitions** move objects to colder classes after N days. Objects
  must spend 30 days in Standard before moving to Standard-IA or One
  Zone-IA, and since September 2024 objects under 128 KB are not
  transitioned by default, because per-object transition charges would
  exceed the savings.
- **Expirations** delete current versions after N days; in a versioned
  bucket they add a delete marker instead.
- **Noncurrent version rules** expire old versions after N days, keeping
  the newest few (`NewerNoncurrentVersions`).
- **`AbortIncompleteMultipartUpload`** deletes parts of uploads that never
  finished; they are billed but invisible in normal listings.
- **`ExpiredObjectDeleteMarker`** removes delete markers that no longer
  hide any version.

### Versioning, replication, and Object Lock

![Diagram: six steps on one versioned key; PUT creates v1, a second PUT stacks v2 on top, a DELETE without a version ID adds a delete marker so GET returns 404, a GET with versionId v2 still returns 200, deleting the marker restores v2, and a lifecycle rule later expires the noncurrent v1; a note says only a DELETE with a version ID removes data, Object Lock or MFA Delete can forbid it, and replication never copies version-specific deletes.](s3-versioning-delete-markers.svg)

**Versioning** (states: unversioned, enabled, suspended; once enabled it
can only be suspended) keeps every version of every key. It protects
against overwrites, accidental deletes, and ransomware-style deletes by
ordinary credentials, and it is required for replication and Object Lock.
Pair it with a noncurrent-version lifecycle rule, or storage grows with
every save.

**Replication** copies new objects asynchronously to another bucket in the
same Region (SRR) or another Region (CRR), in the same or another account:

- Both buckets need versioning; the source needs an IAM role S3 assumes.
- Only objects written after the rule exists replicate; use **S3 Batch
  Replication** for existing objects.
- Delete markers replicate only if you enable it; deletes of specific
  versions never do, so a replica is also a guard against malicious
  deletes.
- **Replication Time Control** replicates most objects in seconds and
  99.9% within 15 minutes, backed by an SLA, with metrics and
  missed-threshold events.
- Since November 2026, rules can exclude prefixes or tags and replicate
  objects encrypted with multi-Region KMS keys.

**Object Lock** makes versions write-once-read-many for a retention
period. **Governance mode** can be bypassed by principals with
`s3:BypassGovernanceRetention`; **compliance mode** cannot be shortened or
removed by anyone, including the root user, until it expires. A **legal
hold** blocks deletion with no end date until removed. Object Lock can be
enabled on existing versioned buckets; the configuration example is in
[backup and archive storage](../../08-devops-and-deployment/hosting-and-platforms/backup-and-archive-storage.md#locking-the-bucket-with-object-lock).

### Who can read a bucket

S3 evaluates access the IAM way (explicit deny wins, otherwise an allow is
needed; see
[identity and access management](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md)),
with S3-specific layers on top:

1. **Block Public Access** (four settings, at the account and bucket
   level, on by default) overrides any policy or ACL that would make data
   public. Keep it on at the account level; serve public files through
   CloudFront instead.
2. **Object Ownership** defaults to *bucket owner enforced*: ACLs are
   disabled and the bucket owner owns every object. Use policies, not ACLs.
3. **Bucket policies** (resource policies) grant other accounts, services
   such as CloudFront, or conditions such as `aws:SecureTransport` and
   `aws:SourceVpce`. **Identity policies** grant your own roles.
4. **Access points** give each application or partner its own hostname
   and policy on a shared bucket; **VPC endpoint policies** limit what can
   be reached through a gateway endpoint; **RCPs** in Organizations can
   forbid access from outside the organization.
5. **Presigned URLs** carry the signer's permissions for one request.

### Encryption

| Option | Who holds the key | Notes |
|---|---|---|
| SSE-S3 | S3 | Default for every new object since January 2023; no setup |
| SSE-KMS | AWS KMS (AWS managed or your customer managed key) | Key policies and CloudTrail audit of every decrypt; enable **S3 Bucket Keys** to cut KMS requests (and their cost and throttling) |
| DSSE-KMS | KMS, two layers | For rules that require dual-layer encryption |
| SSE-C | You send the key with each request | Blocked by default on new buckets since April 2026; re-enable per bucket |
| Client-side | You, before upload | S3 never sees plaintext |

Encryption at rest does not replace access control: anyone allowed to
`GetObject` (and `kms:Decrypt`, for SSE-KMS) reads plaintext. Deny
non-TLS requests with `aws:SecureTransport`.

### Presigned URLs

![Diagram: the browser asks the TaskFlow API for an upload URL; the API checks rights, chooses the key, and signs a five-minute PUT with type and length signed; the browser PUTs the bytes straight to S3, which answers 200 or 403; S3 sends an ObjectCreated event to a Lambda check that quarantines bad uploads; the browser then tells the API, which saves the key on the task; downloads use a five-minute presigned GET with Content-Disposition attachment.](s3-presigned-upload-flow.svg)

A presigned URL is an ordinary S3 request whose SigV4 signature sits in
the query string (`X-Amz-Credential`, `X-Amz-Signature`, `X-Amz-Expires`,
`X-Amz-SignedHeaders`). Signing happens locally, with no call to AWS, using
the server's credentials. Rules that matter:

- **Expiry** is up to 7 days with long-term IAM user keys, but a URL
  signed with **role credentials dies when the session does** (temporary
  credentials on ECS, EC2, and Lambda typically last hours, not days),
  whatever `expiresIn` says. Short
  expiries (5 minutes) are the norm.
- **Only signed parts are enforced.** By default the SDK signs just the
  `host` header, so a client may send any `Content-Type`. Sign
  `content-type` and `content-length` (as below) to make S3 reject
  anything else with 403. A presigned **POST** policy can enforce a size
  *range*; see the 08 lesson linked above.
- **The checksum trap.** Since SDK for JavaScript 3.729.0, clients add a
  CRC32 checksum by default. In a presigned PUT this becomes
  `x-amz-checksum-crc32=AAAAAA==`, the checksum of an *empty* body, so
  every real upload fails. Create the presigning client with
  `requestChecksumCalculation: "WHEN_REQUIRED"`.
- **It is a bearer token.** Anyone with the URL can use it until it
  expires. Never log full URLs; S3 server access logs and CloudTrail
  record the signer, not the person who used it.
- **Policies still apply:** a bucket policy can deny presigned requests
  older than N milliseconds with `s3:signatureAge`, or from outside a
  network with `aws:SourceIp`.

### Multipart uploads

Large objects upload in **parts** of 5 MiB to 5 GiB (the last part may be
smaller), at most 10,000 parts, numbered 1 to 10,000, uploaded in any
order and in parallel, then assembled by `CompleteMultipartUpload`. That
gives the 50 TB maximum (10,000 x 5 GiB is 48.8 TiB). Use it from about
100 MB: a failed part is retried alone, and parallel parts fill the
network. Choose the part size from the file size: a 500 GiB file needs
parts of at least 500 x 1,024 / 10,000 = 51.2 MiB, so use 64 MiB (8,000
parts). Unfinished uploads keep their parts until aborted, hence the
lifecycle rule. For downloads, parallel ranged GETs do the same job.

### Event notifications and EventBridge

S3 can notify **SNS, SQS (standard, not FIFO), Lambda, or EventBridge**
when objects are created, removed, restored, replicated, transitioned,
expired, tagged, or locked. Delivery is **at least once**, usually within
seconds and sometimes a minute or more, and **not ordered**. Direct
notifications filter on one prefix and suffix per rule, and two rules may
not overlap for the same event type. **EventBridge** receives every event
from the bucket and filters on any field (size, key patterns, requester),
fans out to many targets, archives and replays, and reaches FIFO queues
and Step Functions. Use direct notifications for one simple consumer;
EventBridge for anything richer.

Two traps: object keys in events are **URL-encoded** (spaces become `+`),
and a function that writes back to the prefix that triggers it creates an
**infinite loop**. Lambda's recursive loop detection (on by default)
stops loops made only of Lambda, S3, SQS, SNS, and EventBridge custom
buses, but not loops through other services such as DynamoDB, so filter
by prefix or write to another bucket anyway.

### S3 behind CloudFront, and static website hosting

The recommended way to serve files publicly is a **private bucket behind
CloudFront with origin access control (OAC)**: CloudFront signs its origin
requests with SigV4, and the bucket policy allows only that distribution
(by `AWS:SourceArn`). OAC replaced the legacy origin access identity and
supports SSE-KMS buckets and all methods. You get HTTPS with an ACM
certificate on your domain, caching at 750+ PoPs, WAF, signed URLs or
cookies for private media, and no direct public access to the bucket. The
full Terraform for TaskFlow Web is in
[hosting websites and frontends](../../08-devops-and-deployment/hosting-and-platforms/hosting-websites-and-frontends.md);
caching rules are in [how a CDN works](../cdn/how-a-cdn-works.md).

S3 also has a built-in **static website hosting** feature, which is
different:

| | REST endpoint (use with CloudFront OAC) | Website endpoint (`bucket.s3-website-<region>.amazonaws.com`) |
|---|---|---|
| HTTPS | Yes | No, HTTP only |
| Private content | Yes | No: objects must be public |
| Index and error documents, redirect rules | No (use CloudFront default root object and functions) | Yes |
| Methods | All S3 operations | GET and HEAD only |
| Errors | XML | HTML pages |

The website endpoint suits only throwaway public demos; AWS itself
recommends CloudFront or Amplify Hosting for HTTPS. For a single-page app
behind CloudFront, map 403 and 404 responses to `/index.html` with a 200,
or rewrite paths with a CloudFront Function.

### More S3 tools worth knowing

- **Inventory** (object lists), **Storage Lens** (usage dashboards), and
  **Batch Operations** (copy, tag, restore, or invoke Lambda on billions
  of objects); **S3 Metadata** and **S3 Tables** (managed Iceberg).
- **Mountpoint for Amazon S3** (high-throughput, read-mostly mounts) and
  **S3 Files** (April 2026: a bucket as an NFS 4.1/4.2 file system with
  locking, built on EFS).
- **Transfer Acceleration** for long-distance uploads; **Requester Pays**
  to bill downloaders.
- Closed to new customers: **S3 Object Lambda** (November 2025) and **S3
  Select** (July 2024).

## When to use and when not to use

| Need | Use S3? | Instead or in addition |
|---|---|---|
| Files of any size shared by many servers | Yes | |
| Public downloads at volume | Yes, behind CloudFront | R2 or a flat-rate CDN plan if egress dominates |
| A disk for a database | No | EBS, or a managed database |
| Many small random writes, appends, file locks | No | EBS, EFS, S3 Files, or a database |
| Strict POSIX semantics for legacy software | Not directly | EFS, FSx, or S3 Files |
| Millisecond reads of hot data by compute | Sometimes | S3 Express One Zone, ElastiCache |
| Records that must never be altered | Yes | Versioning + Object Lock (compliance mode) |
| Querying data without loading it | Yes | Athena or S3 Tables over the bucket |

## Practical examples

### The use-case catalogue

![Diagram: a private S3 bucket in the center surrounded by ten uses, each with the feature behind it, matching the table below: uploads, static websites, video, documents, backups, logs and data lake, event triggers, build artifacts, Terraform state, and partner exchange.](s3-use-case-map.svg)

| Use | Bucket settings that make it work | Recipe below |
|---|---|---|
| User uploads | Private, CORS for the app origin, presigned PUT, lifecycle abort-multipart | 1 |
| Event triggers | Notification or EventBridge rule, prefix filter, idempotent consumer | 2 |
| Documents and attachments | Versioning, SSE-KMS with Bucket Keys, download-only presigned GET | 3 |
| Static website or SPA | Private bucket, CloudFront OAC, cache headers | 4 |
| Video and media | Raw and output prefixes, MediaConvert, CloudFront signed cookies | 5 |
| Backups and archives | Multipart, Glacier classes, Object Lock, cross-account replica | 6 |
| Logs and data lake | Hive-style date prefixes, Athena, lifecycle | 7 |
| Build artifacts | Versioned keys, CI role through OIDC, expiry | 8 |
| Terraform state | Versioning, encryption, `use_lockfile` | 9 |
| Partner data exchange | Prefix-scoped bucket policy or access point, SFTP, presigned URLs | 10 |

Other uses follow the same pattern: embeddings for semantic search in **S3
Vectors**, file-based tools on **S3 Files**, application config and
feature-flag files read at startup, and ML training data on **Express One
Zone**.

### 1. User uploads with presigned PUT and GET

```ts
// src/storage/presign.ts: presigned PUT (upload) and GET (download) URLs for TaskFlow attachments
import { randomUUID } from "node:crypto";
import { S3Client, PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

// Since SDK 3.729.0 the client adds a CRC32 checksum to uploads by default. In a presigned PUT
// that becomes x-amz-checksum-crc32=AAAAAA== (the checksum of an EMPTY body), so real uploads fail.
// WHEN_REQUIRED turns that off for operations that do not require a checksum.
const s3 = new S3Client({ region: process.env.AWS_REGION, requestChecksumCalculation: "WHEN_REQUIRED" });

const BUCKET = process.env.UPLOADS_BUCKET ?? "example-taskflow-uploads";
const MAX_BYTES = 25 * 1024 * 1024; // 25 MiB
const EXTENSIONS = new Map([
  ["application/pdf", "pdf"],
  ["image/png", "png"],
  ["image/jpeg", "jpg"],
]);

export async function createUploadUrl(teamId: string, taskId: string, contentType: string, size: number) {
  const ext = EXTENSIONS.get(contentType);
  if (!ext) throw Object.assign(new Error("unsupported file type"), { status: 400 });
  if (!Number.isInteger(size) || size < 1 || size > MAX_BYTES) {
    throw Object.assign(new Error("file too large"), { status: 413 });
  }
  // The server chooses the key: tenant and task in the prefix, a random name, never the user's filename.
  const key = `teams/${teamId}/tasks/${taskId}/${randomUUID()}.${ext}`;
  const url = await getSignedUrl(
    s3,
    new PutObjectCommand({ Bucket: BUCKET, Key: key, ContentType: contentType, ContentLength: size }),
    // Signing these headers means the browser must send exactly this type and exactly this size.
    { expiresIn: 300, signableHeaders: new Set(["content-type", "content-length"]) },
  );
  return { key, url, headers: { "Content-Type": contentType } };
}

export function createDownloadUrl(key: string, filename: string) {
  const safeName = filename.replace(/["\\\r\n]/g, "");
  return getSignedUrl(
    s3,
    new GetObjectCommand({
      Bucket: BUCKET,
      Key: key,
      ResponseContentDisposition: `attachment; filename="${safeName}"`, // download, never render inline
    }),
    { expiresIn: 300 },
  );
}
```

```ts
// web/src/upload.ts: the browser sends the file straight to S3 (fetch sets Content-Length itself)
export async function uploadAttachment(taskId: string, file: File): Promise<string> {
  const res = await fetch(`/api/tasks/${taskId}/attachments/upload-url`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ contentType: file.type, size: file.size }),
  });
  if (!res.ok) throw new Error(`upload refused: ${res.status}`);
  const { url, key, headers } = await res.json();
  const put = await fetch(url, { method: "PUT", headers, body: file });
  if (!put.ok) throw new Error(`S3 rejected the upload: ${put.status}`);
  return key; // then POST /api/tasks/:id/attachments { key } so the API records it
}
```

Run offline against fake credentials, the URL's signed headers are
`content-length;content-type;host` and it carries no checksum parameter.
The bucket also needs a CORS rule for `https://app.example.com` allowing
`PUT` (example in the 08 lesson).

### 2. Event triggers: check every upload with Lambda

```json
{
  "LambdaFunctionConfigurations": [
    {
      "Id": "check-new-uploads",
      "LambdaFunctionArn": "arn:aws:lambda:us-east-1:111122223333:function:taskflow-upload-check",
      "Events": ["s3:ObjectCreated:*"],
      "Filter": {
        "Key": { "FilterRules": [{ "Name": "prefix", "Value": "teams/" }] }
      }
    }
  ]
}
```

```bash
# Allow S3 (only this bucket, only this account) to invoke the function, then attach the notification
aws lambda add-permission --function-name taskflow-upload-check \
  --statement-id s3-uploads --action lambda:InvokeFunction --principal s3.amazonaws.com \
  --source-arn arn:aws:s3:::example-taskflow-uploads --source-account 111122223333
aws s3api put-bucket-notification-configuration --bucket example-taskflow-uploads \
  --notification-configuration file://notification.json
```

```ts
// src/upload-check.ts: Lambda triggered by S3 ObjectCreated; quarantines uploads that break the rules
import type { S3Event } from "aws-lambda";
import { S3Client, HeadObjectCommand, CopyObjectCommand, DeleteObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({});
const MAX_BYTES = 25 * 1024 * 1024;
const ALLOWED = new Set(["application/pdf", "image/png", "image/jpeg"]);

export const handler = async (event: S3Event): Promise<void> => {
  for (const record of event.Records) {
    const bucket = record.s3.bucket.name;
    // Keys arrive URL-encoded, with spaces as "+": decode before using them.
    const key = decodeURIComponent(record.s3.object.key.replace(/\+/g, " "));
    const head = await s3.send(new HeadObjectCommand({ Bucket: bucket, Key: key }));

    const ok = (head.ContentLength ?? 0) <= MAX_BYTES && ALLOWED.has(head.ContentType ?? "");
    if (ok) continue;

    // Move it out of the served prefix; the notification filters on "teams/", so this cannot loop.
    await s3.send(
      new CopyObjectCommand({
        Bucket: bucket,
        Key: `quarantine/${key}`,
        CopySource: `${bucket}/${encodeURIComponent(key)}`,
      }),
    );
    await s3.send(new DeleteObjectCommand({ Bucket: bucket, Key: key }));
    console.warn(JSON.stringify({ msg: "upload quarantined", key, size: head.ContentLength, type: head.ContentType }));
  }
};
```

The same trigger pattern runs virus scans, thumbnails, and text
extraction; for slow work, send the event to SQS first and let a worker
drain it.

### 3. Documents and attachments: versioned, KMS-encrypted, tidy

```bash
# Versioning plus default SSE-KMS with an S3 Bucket Key
aws s3api put-bucket-versioning --bucket example-taskflow-uploads \
  --versioning-configuration Status=Enabled
aws s3api put-bucket-encryption --bucket example-taskflow-uploads \
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"aws:kms","KMSMasterKeyID":"alias/taskflow-uploads"},"BucketKeyEnabled":true}]}'
aws s3api put-bucket-lifecycle-configuration --bucket example-taskflow-uploads \
  --lifecycle-configuration file://lifecycle.json
```

```json
{
  "Rules": [
    {
      "ID": "uploads-tiering-and-cleanup",
      "Status": "Enabled",
      "Filter": { "Prefix": "teams/" },
      "Transitions": [{ "Days": 30, "StorageClass": "INTELLIGENT_TIERING" }],
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30 },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    },
    { "ID": "exports-expire", "Status": "Enabled", "Filter": { "Prefix": "exports/" }, "Expiration": { "Days": 7 } },
    { "ID": "quarantine-expire", "Status": "Enabled", "Filter": { "Prefix": "quarantine/" }, "Expiration": { "Days": 14 } },
    { "ID": "remove-expired-delete-markers", "Status": "Enabled", "Filter": {}, "Expiration": { "ExpiredObjectDeleteMarker": true } }
  ]
}
```

The rule has no `NewerNoncurrentVersions`: every upload gets a new random
key, so each key has at most one old version, and keeping "the newest
three" would mean old versions of deleted attachments never expire.

Downloads always go through `createDownloadUrl` with
`Content-Disposition: attachment`, so an uploaded HTML or SVG file can
never run in the app's origin. The task role needs `kms:Decrypt` and
`kms:GenerateDataKey` on the key, or every request fails with
`AccessDenied`.

### 4. Static website or single-page app behind CloudFront

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOnlyOurCloudFrontDistribution",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-taskflow-web/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "arn:aws:cloudfront::111122223333:distribution/EDFDVBD6EXAMPLE"
        }
      }
    },
    {
      "Sid": "DenyPlainHttp",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::example-taskflow-web", "arn:aws:s3:::example-taskflow-web/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
```

```bash
# deploy-web.sh: hashed assets first (cached for a year), index.html last (never cached), then invalidate it
aws s3 sync dist/assets s3://example-taskflow-web/assets \
  --cache-control "public, max-age=31536000, immutable"
aws s3 cp dist/index.html s3://example-taskflow-web/index.html --cache-control "no-cache"
aws cloudfront create-invalidation --distribution-id EDFDVBD6EXAMPLE --paths "/index.html"
```

Old hashed assets stay in the bucket (no `--delete`), so a user holding an
older `index.html` can still load its scripts; a lifecycle rule can remove
them weeks later.

### 5. Video and media

Upload originals to `raw/` with multipart (recipe 6 or browser multipart
through presigned part URLs), trigger an AWS Elemental **MediaConvert**
job from the upload event (Elastic Transcoder ended in November 2025), let
it write HLS renditions to `video/<id>/`, and serve them through
CloudFront with **signed cookies** so a whole playlist and its segments
are authorized at once. Keep originals in Glacier Instant Retrieval after
processing. The pipeline, ladders, and costs are in
[video storage and streaming](../../08-devops-and-deployment/hosting-and-platforms/video-storage-and-streaming.md)
and [delivering images, video, and large files](../cdn/delivering-images-video-and-large-files.md).

### 6. Backups and archives

```ts
// scripts/upload-backup.ts: stream a large file to S3 with parallel multipart upload (SDK v3 lib-storage)
import { createReadStream } from "node:fs";
import { S3Client } from "@aws-sdk/client-s3";
import { Upload } from "@aws-sdk/lib-storage";

const [file, key] = process.argv.slice(2);
const s3 = new S3Client({ region: process.env.AWS_REGION });

const upload = new Upload({
  client: s3,
  params: {
    Bucket: "example-taskflow-backups",
    Key: key,
    Body: createReadStream(file),
    StorageClass: "STANDARD_IA",
    ChecksumAlgorithm: "CRC32", // per-part checksums, verified by S3
  },
  partSize: 64 * 1024 * 1024, // 64 MiB parts: a 200 GiB file is 3,200 parts (limit 10,000)
  queueSize: 4, // four parts in flight at once
  leavePartsOnError: false, // abort the upload, so no orphaned parts are billed
});

upload.on("httpUploadProgress", (p) => console.log(`${p.loaded ?? 0} bytes sent`));
await upload.done();
console.log(`uploaded s3://example-taskflow-backups/${key}`);
```

Then make the copy hard to destroy: Object Lock in compliance mode for the
retention period, lifecycle to Glacier Flexible Retrieval or Deep Archive,
and replication to a bucket in a separate backup account that production
credentials cannot touch. Lifecycle and lock configurations are in
[backup and archive storage](../../08-devops-and-deployment/hosting-and-platforms/backup-and-archive-storage.md);
AWS Backup can manage S3 backups as policy too.

### 7. Logs and a data lake with Athena

Ship TaskFlow API's JSON logs with Amazon Data Firehose to
`s3://example-taskflow-logs/api/dt=!{timestamp:yyyy-MM-dd}/` (Hive-style
date prefixes), then query them in place:

```sql
-- athena/taskflow_api_logs.sql: a table over JSON logs, with partition projection on the date prefix
CREATE EXTERNAL TABLE taskflow_api_logs (
  `time` string,
  level int,
  msg string,
  method string,
  path string,
  status int,
  duration_ms double,
  request_id string
)
PARTITIONED BY (dt string)
ROW FORMAT SERDE 'org.openx.data.jsonserde.JsonSerDe'
LOCATION 's3://example-taskflow-logs/api/'
TBLPROPERTIES (
  'projection.enabled' = 'true',
  'projection.dt.type' = 'date',
  'projection.dt.format' = 'yyyy-MM-dd',
  'projection.dt.range' = '2026-01-01,NOW',
  'projection.dt.interval' = '1',
  'projection.dt.interval.unit' = 'DAYS'
);

-- Slowest failing routes last week: only seven days of prefixes are scanned
SELECT path, count(*) AS errors, approx_percentile(duration_ms, 0.99) AS p99_ms
FROM taskflow_api_logs
WHERE dt BETWEEN '2026-11-20' AND '2026-11-27' AND status >= 500
GROUP BY path
ORDER BY errors DESC
LIMIT 20;
```

Athena bills by data scanned, so date partitions (and compressed columnar
formats such as Parquet, which Firehose can convert to) cut both cost and
time. ALB, CloudFront, VPC flow, and CloudTrail logs land in S3 the same
way. For tables that are updated, not just appended, use **S3 Tables**
(managed Iceberg).

### 8. Build artifacts

```bash
# In CI, after assuming a deploy role through OIDC (no stored keys): one immutable path per version
aws s3 cp dist/taskflow-api-1.9.0.tar.gz \
  s3://example-taskflow-artifacts/taskflow-api/1.9.0/ --checksum-algorithm SHA256
aws s3api head-object --bucket example-taskflow-artifacts \
  --key taskflow-api/1.9.0/taskflow-api-1.9.0.tar.gz --checksum-mode ENABLED
```

Never overwrite a version path; expire old builds with a lifecycle rule,
and give production servers read-only access to the artifacts prefix.
Promotion between environments is in
[artifacts and environment promotion](../../08-devops-and-deployment/ci-cd/artifacts-and-environment-promotion.md).

### 9. Terraform state

```hcl
# envs/prod/backend.tf: Terraform state in S3 with native locking (no DynamoDB table needed)
terraform {
  required_version = ">= 1.11"
  backend "s3" {
    bucket       = "example-taskflow-tfstate"
    key          = "prod/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # writes prod/terraform.tfstate.tflock with an S3 conditional write
  }
}
```

The state bucket needs versioning (to recover a corrupted state), Block
Public Access, and tight IAM, because state can contain secrets. Creating
it is covered in
[Terraform in practice](../../08-devops-and-deployment/infrastructure-as-code/terraform-in-practice.md#bootstrapping-the-state-bucket).

### 10. Data exchange with partners

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PartnerListsOnlyItsPrefix",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/partner-a-reader" },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::example-taskflow-exchange",
      "Condition": { "StringLike": { "s3:prefix": ["partner-a/*"] } }
    },
    {
      "Sid": "PartnerReadsAndWritesOnlyItsPrefix",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::444455556666:role/partner-a-reader" },
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::example-taskflow-exchange/partner-a/*"
    }
  ]
}
```

Cross-account access needs both sides: this bucket policy, and an identity
policy on the partner's role allowing the same actions. Alternatives by
partner type: an **access point** per partner (its own policy and
hostname), **AWS Transfer Family** for partners who only speak SFTP (files
land in S3), **presigned URLs** for one-off files, and **Requester Pays**
when partners download large public datasets at their own cost. With
Object Ownership enforced, objects the partner uploads belong to you.

## Best practices

- Keep Block Public Access on at the account level and ACLs disabled;
  serve public content through CloudFront with OAC.
- Let the server choose keys; put tenant and resource IDs in the prefix
  so policies and lifecycle rules can target them.
- Use short presigned URLs with signed `content-type` and
  `content-length`, `requestChecksumCalculation: "WHEN_REQUIRED"` on the
  presigning client, and download URLs with `attachment` disposition.
- Turn on versioning where data matters, and always pair it with
  noncurrent-version expiration and abort-multipart rules.
- Use SSE-KMS with Bucket Keys for sensitive data; deny non-TLS access.
- Replicate critical data to another account (and Region) and lock
  backups with Object Lock.
- Make event consumers idempotent and loop-proof; prefer EventBridge for
  complex routing.
- Spread hot keys across prefixes; let the SDK retry `503 Slow Down`.
- Watch Storage Lens and Inventory for growth in noncurrent versions,
  incomplete uploads, and small objects in IA classes.

## In production

- **Browser uploads fail with 400 or 403 after an SDK upgrade.**
  *Detect:* the presigned URL contains `x-amz-checksum-crc32=AAAAAA==`;
  S3 reports a checksum or signature mismatch. *Cause:* default checksums
  in SDK 3.729.0 and later. *Fix:* `requestChecksumCalculation:
  "WHEN_REQUIRED"` on the presigning client.
- **Presigned links expire early.**
  *Detect:* `ExpiredToken` or `AccessDenied` well before `X-Amz-Expires`.
  *Cause:* the URL was signed with role credentials whose session ended.
  *Fix:* keep expiries short and sign on demand; sign long-lived links
  with a dedicated signing role session long enough for the need.
- **Storage keeps growing though users delete files.**
  *Detect:* Storage Lens shows noncurrent version or incomplete multipart
  bytes rising. *Cause:* versioning without expiry; abandoned uploads.
  *Fix:* noncurrent-version and abort-multipart lifecycle rules.
- **`503 Slow Down` during a bulk import.**
  *Detect:* throttling errors concentrated on one prefix. *Cause:*
  traffic beyond a partitioned prefix's rate before S3 scales. *Fix:*
  spread keys over prefixes, ramp up gradually, use SDK retries with
  backoff.
- **A Lambda bill explodes after a new trigger.**
  *Detect:* invocation count grows without user traffic; objects multiply.
  *Cause:* the function writes to the prefix that triggers it. *Fix:*
  separate input and output prefixes or buckets, filter the notification,
  and rely on recursive loop detection only as a backstop.
- **`AccessDenied` on objects after enabling SSE-KMS.**
  *Detect:* CloudTrail shows `kms:Decrypt` or `kms:GenerateDataKey`
  denied for the app role. *Cause:* the role can use S3 but not the key.
  *Fix:* grant the KMS actions in the key policy or role policy, scoped
  with `kms:ViaService`.

## Important terminology

- **Bucket / key / object:** The container, the full name, the stored
  bytes plus metadata.
- **Prefix:** The leading part of a key; the unit S3 partitions for
  request rate.
- **Storage class:** A per-object setting trading storage price for access
  speed and fees.
- **Lifecycle rule:** An automatic transition or expiration by age,
  prefix, tag, or size.
- **Version / delete marker:** A stored copy of a key / a placeholder that
  hides it.
- **SRR / CRR / RTC:** Same-Region, Cross-Region replication, and
  Replication Time Control.
- **Object Lock (governance, compliance, legal hold):** Write-once
  retention with or without an override.
- **Block Public Access / Object Ownership:** The public-access override
  / the ACL setting.
- **OAC:** CloudFront's origin access control for private S3 origins.
- **Presigned URL:** A time-limited request signed with the server's
  credentials.
- **Multipart upload:** An object assembled from up to 10,000 parts.
- **Conditional write:** A PUT or DELETE that succeeds only if the object
  is absent or unchanged.

## Common mistakes and misconceptions

- Thinking S3 has folders, or that renaming a "folder" is cheap: it is a
  copy and delete of every object.
- Making a bucket public to serve images or a website.
- Using the website endpoint and expecting HTTPS.
- Trusting the client's `Content-Type`, filename, or key.
- Believing a presigned URL lasts as long as `expiresIn` when signed with
  role credentials.
- Enabling versioning without a noncurrent-version rule.
- Expecting replication to copy existing objects or version deletes.
- Moving small or short-lived objects to IA or Glacier classes.
- Assuming events arrive once, in order, and instantly.
- Building on S3 Object Lambda or S3 Select today.

## Revision questions

1. Why does S3 need no extra consistency layer since 2020, and what do
   conditional writes add on top?
2. Explain what happens, step by step, when a versioned object is
   deleted without a version ID, and how to restore it.
3. **Calculation.** You must upload a 500 GiB database dump. What is the
   smallest whole-MiB part size that fits within 10,000 parts, and what
   would you use? (Answer: 500 x 1,024 / 10,000 = 51.2 MiB, so at least 52
   MiB; use 64 MiB for 8,000 parts.)
4. A job reads 20,000 objects per second under one prefix. What happens,
   and how do you design keys to avoid it?
5. Why does a presigned PUT created with SDK v3 3.729.0 or later fail for
   every non-empty upload unless configured, and what is the fix?
6. Compare the website endpoint with CloudFront plus OAC for a React app.
7. Which settings turn a bucket into a safe backup target that a stolen
   production credential cannot wipe?
8. Design partner access for three partners who must each see only their
   own files. Which S3 features do you use?

## Further learning

- [Amazon S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
- [Optimizing S3 performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [Storage classes compared](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [Event notifications](https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html)
- [Website endpoints](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteEndpoints.html)
- [Data integrity with checksums in the SDK for JavaScript](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/s3-checksums.html)
- Next: [TaskFlow on AWS: reference architecture](taskflow-on-aws-reference-architecture.md). Back to the [AWS overview](../aws.md).
