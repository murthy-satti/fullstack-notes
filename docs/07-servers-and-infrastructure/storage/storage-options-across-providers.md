# Storage Options Across Providers

Every cloud sells the same four kinds of storage: **block** volumes for
servers, **file** shares, **object** storage, and **archive** tiers.
They differ in names, limits, durability options, surrounding services,
and above all in how they bill for data that leaves them. This lesson
maps the storage products of AWS, Azure, Google Cloud, Oracle Cloud, and
the developer and budget providers (Cloudflare R2, Backblaze B2, Wasabi,
DigitalOcean, Akamai, Vultr, Hetzner, OVHcloud, Scaleway), lists what
each type of storage is used for with a concrete example, explains
egress as the main cost driver, and recommends what to pick per
scenario.

Object storage classes, presigned uploads, and a priced egress
comparison are in
[object and file storage](../../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md);
archive tiers and immutability in
[backup and archive storage](../../08-devops-and-deployment/hosting-and-platforms/backup-and-archive-storage.md);
and step-by-step S3 recipes (static sites, CloudFront with OAC, event
triggers, multipart uploads) in
[Amazon S3 in depth](../aws/amazon-s3-in-depth.md). This page compares
providers and use cases across all storage types, with costs only in
relative terms.

## Why it matters

Storage is sticky. Compute can move in an afternoon; terabytes of
objects, database volumes, and file shares take weeks to copy and pay
egress on the way out. The first choice of where bytes live therefore
outlasts most other infrastructure decisions, and the wrong one shows up
as a bill dominated by data transfer, a database on a disk type that
cannot deliver its IOPS, or a budget provider whose limits a growing
product hits.

The right answer is rarely one provider for everything. A typical
production setup keeps databases and volumes next to the compute,
serves public files from object storage behind a CDN (sometimes on a
second, zero-egress provider), and sends backups to another account or
provider. Knowing the options per storage type makes those splits
deliberate rather than accidental.

## Real-world usage

- **Oracle Cloud's egress allowance.** Oracle's
  [Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
  include "10 TB per month of outbound data", 200 GB of block volume
  storage, and 20 GB of object storage, a very different egress model
  from the per-GB internet egress of the other hyperscalers.
- **Hetzner Object Storage limits.** Hetzner's
  [Object Storage overview](https://docs.hetzner.com/storage/object-storage/overview/)
  lists 100 TB and 50 million objects per bucket and up to 750 requests
  per second per bucket and source IP, and bills a base price that
  includes a storage and egress quota: budget stores are cheap, and
  their limits must be read before a design depends on them.
- **Automatic tiering everywhere.** Azure's
  [smart tier](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-smart)
  is generally available: it moves blobs from hot to cool after 30 days
  without access and to cold after 90, with no early-deletion or
  retrieval fees, joining S3 Intelligent-Tiering and Cloud Storage
  Autoclass.
- **Self-hosted object storage changes.** The
  [MinIO repository](https://github.com/minio/minio) was archived on
  April 25, 2026 and states that it is no longer maintained, pointing
  users to its commercial AIStor editions; teams self-hosting S3
  compatible storage now look at Ceph's RADOS Gateway, Garage, or
  SeaweedFS.
- **Regulation of switching charges.** The EU
  [Data Act](https://eur-lex.europa.eu/eli/reg/2023/2854/oj) bans
  charges for switching cloud providers, including the data egress of a
  switch, from 12 January 2027; normal day-to-day egress is still billed.

**Popular tools and providers:** AWS (EBS, EFS, FSx, S3), Azure
(Managed Disks, Azure Files, Blob Storage), Google Cloud (Hyperdisk,
Filestore, Cloud Storage), Oracle Cloud Infrastructure, Cloudflare R2,
Backblaze B2, Wasabi, DigitalOcean, Akamai Cloud, Vultr, Hetzner,
OVHcloud, Scaleway, Ceph, and `rclone` for moving data between them.

## How it works

### The storage map

| Provider | Block | File | Object | Archive |
|---|---|---|---|---|
| AWS | EBS (`gp3`, `io2`, `st1`, `sc1`), instance store | EFS, FSx (Windows, ONTAP, OpenZFS, Lustre), S3 Files | S3 (Standard to One Zone-IA, Express One Zone) | S3 Glacier Instant, Flexible, Deep Archive |
| Azure | Managed Disks (Premium SSD v2, Ultra, Premium, Standard), Elastic SAN | Azure Files (SMB, NFS), Azure NetApp Files | Blob Storage (Hot, Cool, Cold, smart tier), Data Lake Storage | Blob Archive tier |
| Google Cloud | Hyperdisk, Persistent Disk, Local SSD | Filestore, NetApp Volumes, Managed Lustre | Cloud Storage (Standard, Nearline, Coldline, Autoclass) | Cloud Storage Archive |
| Oracle Cloud | Block Volume (performance set in VPUs) | File Storage | Object Storage (Standard, Infrequent Access) | Archive Storage |
| Cloudflare | None | None | R2 (Standard, Infrequent Access) | None |
| Backblaze, Wasabi | None | None | B2; Wasabi Hot Cloud Storage | None |
| DigitalOcean | Volumes | Network File Storage | Spaces (with built-in CDN), Spaces Cold Storage | None |
| Akamai, Vultr | Block Storage | Vultr File System | Object Storage | None |
| Hetzner | Cloud Volumes | Storage Box (SFTP, SMB, WebDAV) | Object Storage | None |
| OVHcloud, Scaleway | Block Storage | File Storage | Object Storage with cold classes | OVHcloud Cold Archive, Scaleway Glacier |

### What you are billed for

| Type | Billed for | Main traps |
|---|---|---|
| Block | **Provisioned** size per month, whether used or not, plus provisioned IOPS and throughput on current types; snapshots per GB stored | Oversized volumes; unattached volumes; old snapshots |
| File | Stored GB (EFS, Azure Files pay-as-you-go) or provisioned capacity (Filestore, Azure Files provisioned), plus throughput | Per-GB prices several times object storage |
| Object | Stored GB-month, requests, egress, retrieval on cold classes, minimum durations and object sizes | Egress; small objects in cold classes |
| Archive | Very low GB-month, high retrieval and request prices, long minimums, restore delays | Early deletion; restoring everything at once |

### The options underneath

**AWS.** *What it is:* the widest catalog: EBS volumes replicated within
a zone, local instance store, EFS (elastic NFS across zones) and the FSx
family, and S3 with eight storage classes, plus newer layers on S3: S3
Files (a file system over a bucket, April 2026), S3 Tables (managed
Apache Iceberg tables), and S3 Vectors (vector storage, generally
available since December 2025). *You manage:* volume types and sizes,
file systems, bucket policies, lifecycle rules. *AWS manages:*
hardware, replication, durability. *Typical use:* everything for teams
already on AWS.

**Azure.** *What it is:* Managed Disks with performance set per disk,
Elastic SAN (a pool of iSCSI block storage shared by many VMs), Azure
Files (SMB and NFS shares) and Azure NetApp Files, and Blob Storage
inside storage accounts whose redundancy (LRS, ZRS, GRS, GZRS) you
choose once for everything in the account. *Typical use:* Microsoft and
Windows estates, Active Directory-integrated file shares, and
lift-and-shift of file servers with Azure File Sync.

**Google Cloud.** *What it is:* Hyperdisk volumes (newer machine series
support only Hyperdisk), Filestore for NFS, Managed Lustre, and Cloud
Storage, whose classes all return the first byte in milliseconds and
whose buckets can be regional, dual-region (with optional turbo
replication), or multi-region. *Typical use:* analytics and ML on
Cloud Storage with BigQuery and GKE, and dual-region buckets for simple
disaster recovery.

**Oracle Cloud (OCI).** *What it is:* Block Volume where performance is
bought as volume performance units (VPUs) per GB: Lower Cost (0 VPUs),
Balanced (10, the default), Higher Performance (20), and Ultra High
Performance (30 to 120, up to 300,000 IOPS per volume); NFS File
Storage; Object Storage with Standard, Infrequent Access, and Archive
tiers. *Distinctive:* the first 10 TB of outbound data per month is not
charged. *Typical use:* Oracle Database workloads and egress-heavy
services.

**Cloudflare R2, Backblaze B2, Wasabi.** *What they are:* S3-compatible
object stores with simpler pricing: R2 bills no egress at all and
integrates with Workers; B2 has one low-priced class with free egress up
to three times the stored data and through partner CDNs; Wasabi charges
a flat price per TB with a 90-day minimum and expects egress not to
exceed stored data. *You manage:* buckets, keys, lifecycle; nothing
else. *Typical use:* public downloads and media (R2), cheap bulk and
backup storage (B2, Wasabi). Details and conditions are in
[object and file storage](../../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md).

**DigitalOcean.** *What it is:* Volumes (1 GiB to 16 TiB, attached to
one Droplet, performance set by the Droplet type), Spaces (S3-compatible
with a built-in CDN, sold as a subscription with included storage and
transfer), and Network File Storage (managed NFS, generally available
in a few regions). *Typical use:* small teams on Droplets and DOKS that
want one simple bill.

**Akamai Cloud (Linode) and Vultr.** *What they are:* Akamai Block
Storage on NVMe (10 GB to 16 TB, 8,000 IOPS and 350 MB/s sustained,
attached to one Linode in the same data center) and S3-compatible
Object Storage; Vultr Block Storage, Object Storage, and Vultr File
System, shared volumes attached through virtiofs. *Typical use:*
budget VMs with generous transfer allowances.

**Hetzner.** *What it is:* Cloud Volumes (10 GB to 10 TB, every block on
three servers, one server at a time, up to 5,000 IOPS sustained, and no
snapshots or backups), S3-compatible Object Storage in Falkenstein,
Nuremberg, and Helsinki, and Storage Box (a RAID-protected storage host
reachable over SFTP, SMB, WebDAV, rsync, and BorgBackup). *Typical use:*
very low-cost servers and backups in Europe; plan your own snapshots
for volumes.

**OVHcloud and Scaleway.** *What they are:* European providers with
Block Storage, File Storage, and Object Storage. OVHcloud's object
classes run from High Performance and Standard to Infrequent Access,
Active Archive, and Cold Archive; Scaleway's are Standard Multi-AZ,
Standard One Zone, and Glacier (in its Paris and Amsterdam regions).
*Typical use:* EU data residency at moderate cost.

**Self-hosted.** *What it is:* your own servers running ZFS and NFS for
files, or Ceph, which provides block (RBD), file (CephFS), and S3
(RADOS Gateway) from one cluster; Garage and SeaweedFS are lighter S3
servers. *You manage:* everything, including disk replacement, upgrades,
and durability. *Typical use:* very large, steady data sets, on-premises
requirements, or an air-gapped backup copy.

### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| AWS storage | Full catalog: EBS, EFS, FSx, S3, Glacier | Types, sizes, policies, lifecycle | Volumes to 64 TiB; S3 unlimited | Provisioned GB and IOPS; stored GB, requests, egress | Credits for new accounts | Breadth, integrations, compliance programs | Per-GB egress, many knobs | Medium: S3 API portable, the rest is not |
| Azure storage | Managed Disks, Files, NetApp Files, Blob | Accounts, redundancy, tiers | Disks to 64 TiB; Blob unlimited | Same meters; disks billed by size tier or provisioned performance | 12 months of limited free amounts | Windows and AD integration, smart tier | Account-level settings, archive is offline | Medium |
| Google Cloud storage | Hyperdisk, Filestore, Cloud Storage | Disk performance, bucket location and class | Hyperdisk to 64 TiB; buckets unlimited | Same meters; dual-region replication | 5 GB-months of Cloud Storage, 30 GB of standard PD | Millisecond reads in every class, dual-region | Fewer file options | Medium |
| Oracle Cloud | Block Volume, File, Object, Archive | VPUs, buckets, tiers | Volumes and buckets scale per account limits | Stored GB plus VPUs; first 10 TB egress a month free | 200 GB block, 20 GB object, always free | Generous egress, simple performance knob | Smaller ecosystem | Medium |
| Cloudflare R2 | S3-compatible object store | Buckets, tokens | Unlimited | Stored GB and operations; no egress fees | Yes, monthly storage and operations | Zero egress, Workers integration | Object only, two classes | Low |
| Backblaze B2 | S3-compatible object store | Buckets, keys | Unlimited | Stored GB; egress free up to 3x stored | 10 GB | Very cheap bytes | Object only, one class | Low |
| Wasabi | S3-compatible hot storage | Buckets, keys | Unlimited | Flat per TB; 1 TB and 90-day minimums | No | Predictable bill | Not for download-heavy use | Low to medium |
| DigitalOcean | Volumes, Spaces, Network File Storage | Sizes, buckets | Volumes to 16 TiB | Monthly per size; Spaces subscription | No | Simple, CDN in Spaces | Fewer regions and features | Low |
| Hetzner | Volumes, Object Storage, Storage Box | Sizes, buckets, your own snapshots | Volumes to 10 TB; 100 TB per bucket | Monthly per size; object base price with included quota | No | Lowest prices, large traffic allowances | Few regions, no volume snapshots | Low |
| Akamai, Vultr, OVHcloud, Scaleway | Block, object, file on budget and EU clouds | Sizes, buckets | Per product limits | Monthly per size; stored GB plus transfer allowances | Varies | Low cost, EU options | Smaller catalogs | Low |
| Self-hosted (Ceph, ZFS) | Your own block, file, and S3 storage | Everything | As far as you buy hardware | Hardware, power, people | Not applicable | Lowest cost at large steady scale, full control | Operations burden, durability is yours | Low (hardware) |

### What each storage type is used for

![Diagram: three columns of use cases. Object storage: user uploads and attachments, images and video behind a CDN, static websites and single-page apps, backups and database dumps, logs and data lakes queried with SQL, build artifacts and release downloads, Terraform state with locking, ML datasets and model weights, data exchange with partners, and event triggers that start functions. Block storage: boot and OS disks, self-managed MongoDB and PostgreSQL, Kafka and OpenSearch indexes, CI build caches, and Kubernetes ReadWriteOnce volumes. File storage: CMS and legacy shared folders, Windows shares and home folders, Kubernetes ReadWriteMany volumes, HPC and ML scratch on Lustre, and lift-and-shift NAS. Rules of thumb: files users upload or download go to object storage; data a database writes in place to block storage; software that insists on a shared POSIX path to file storage; anything a server can rebuild to local NVMe; anything kept for years to archive tiers.](storage-use-case-map.svg)

| Use case | Storage | Concrete example |
|---|---|---|
| User uploads and documents | Object, private | Browser uploads an attachment to `example-taskflow-uploads/tasks/42/<uuid>` with a presigned `POST`; downloads use 5-minute presigned `GET` URLs |
| Images, video, large downloads | Object + CDN | `cdn.example.com` in front of the bucket; HLS video segments and installers served from edge caches ([video storage and streaming](../../08-devops-and-deployment/hosting-and-platforms/video-storage-and-streaming.md)) |
| Static websites and SPAs | Object + CDN | TaskFlow Web's Vite build synced to `example-taskflow-web`, served at `app.example.com` through a CDN with origin access control, or from R2 on a custom domain |
| Backups and database dumps | Object (another account), then archive | Nightly `mongodump` archives to a locked bucket, moved to an archive tier after 30 days |
| Logs and a data lake | Object | Load balancer and app logs partitioned by date (`logs/dt=2026-11-28/`) and queried with Athena or BigQuery external tables; Iceberg tables on S3 Tables |
| Build artifacts and releases | Object | CI uploads `taskflow-api-1.9.0.tar.gz` and its checksum; servers download them during deploys |
| Infrastructure state | Object | Terraform state in a versioned bucket with S3-native locking (`use_lockfile`) |
| ML datasets and model weights | Object, mounted or streamed | Training nodes read shards through a mounted bucket or the SDK; inference servers load weights at start |
| Data exchange with partners | Object | A partner uploads CSV files to its own prefix with scoped credentials; an event starts the import |
| Event-driven processing | Object + events | An upload event triggers a function that creates thumbnails ([S3 event notifications](../aws/amazon-s3-in-depth.md)) |
| Boot disks | Block | Each VM boots from a 30 GiB `gp3` or Premium SSD v2 volume built from an image |
| Self-managed databases and brokers | Block (SSD) | MongoDB secondaries on 500 GiB volumes with 6,000 IOPS; Kafka logs on throughput-optimized volumes |
| Caches and scratch | Local NVMe | Image processing temp files on instance store; a Redis replica's working set |
| Shared folders for legacy software | File (NFS) | A CMS that writes uploads to `/var/www/uploads` on EFS or Filestore |
| Windows shares | File (SMB) | Department shares on FSx for Windows File Server or Azure Files with AD permissions |
| HPC and ML scratch | File (Lustre) | FSx for Lustre linked to an S3 bucket for a training run |
| Compliance retention | Archive | Seven years of invoices in Glacier Deep Archive or Azure Archive under a retention lock |

### Egress: the cost that decides most choices

Storing a gigabyte is billed once a month; serving it is billed every
time it leaves. On the hyperscalers the list price of one GB of internet
egress is several times the price of storing that GB in a standard class
for a month (about four times in the worked example of
[object and file storage](../../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md)),
so the ratio of monthly downloads to stored data decides the bill:

```text
Relative units: storing 1 GB for a month = 1, sending 1 GB to the internet = 4
10 TB stored, downloads = 0.2 x stored per month:  storage 10,240 + egress  8,192  -> storage is 56% of the bill
10 TB stored, downloads = 5 x stored per month:    storage 10,240 + egress 204,800 -> storage is 5% of the bill
```

Where egress and transfer charges hide:

- **Internet egress** from buckets, load balancers, and VMs, per GB.
- **Between regions:** cross-region replication and reads from another
  region.
- **Between zones:** AWS bills data between availability zones per GB in
  each direction, which matters for database replication and chatty
  services.
- **NAT gateways:** private servers reaching S3 through a NAT gateway
  pay its per-GB processing charge; an S3 gateway endpoint, which has
  "no additional charge", removes it (see
  [NAT, private endpoints, and peering](../cloud-networking/nat-private-endpoints-and-peering.md)).
- **Retrieval** from infrequent-access and archive classes.

Cheaper paths: serve through a CDN (origin fetches from the same
provider's storage are often free and cache hits do not touch the
origin), keep compute and data in one region, compress, use a zero- or
low-egress provider for public downloads (R2, B2 with partner CDNs, OCI's
monthly allowance, budget providers' included traffic), or use a
flat-rate CDN plan.

**Ranking, cheaper to more expensive per GB stored:** archive tiers
(Deep Archive, Azure Archive, Cloud Storage Archive, OCI Archive);
cold object classes; budget object stores (B2, Wasabi, Hetzner);
hyperscaler standard object storage and R2; HDD block volumes; SSD block
volumes (`gp3`, Premium SSD v2, Hyperdisk Balanced); provisioned-IOPS
block (`io2`, Ultra Disk, Hyperdisk Extreme); managed NFS (EFS Standard,
Filestore); enterprise file services (FSx for ONTAP or Windows, NetApp).

**Ranking, cheaper to more expensive per GB served to the internet:**
R2 (no egress fee); OCI within its monthly free 10 TB and budget
providers within their included traffic (Hetzner, DigitalOcean, Akamai,
Vultr); B2 (free up to three times the stored data, and through partner
CDNs); hyperscaler storage behind a flat-rate CDN plan; hyperscaler
storage behind a pay-as-you-go CDN; hyperscaler storage served directly.

## When to use and when not to use

Use the storage services of the cloud your compute runs on for anything
that compute reads constantly: database volumes, file shares, private
uploads, logs. Use a second provider when egress or price clearly wins
(public media, large downloads, a backup copy in another trust domain).
Avoid splitting hot data from its compute across providers, building on
a budget store without checking its per-bucket limits, and self-hosting
storage without people who will replace disks at 3 a.m.

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | The VPS's own disk for the database, R2 for files | Backblaze B2 | R2's free tier and zero egress cost nothing at hobby scale; a VPS disk is already paid for |
| Early startup | The storage of your cloud: `gp3` or equivalent volumes, its object store with lifecycle rules, a managed database | R2 for public downloads | One account, one IAM model, no cross-cloud egress; move only buckets whose egress shows on the bill |
| Steady high traffic | Hyperscaler storage sized from metrics, behind a CDN with a committed or flat-rate plan | Dedicated servers with NVMe RAID 10 (Hetzner, OVHcloud) plus their object storage | Steady load rewards commitments; owned or dedicated hardware wins at large, predictable scale |
| Spiky traffic | Object storage behind a CDN; R2 or a flat-rate plan for public files | S3 or Cloud Storage with a pay-as-you-go CDN | Buckets scale without provisioning; capped egress turns a viral file into a non-event |
| Global audience | One origin bucket plus a global CDN; dual-region or replicated buckets for disaster recovery | R2 (served from Cloudflare's network) | Latency comes from the edge cache, so the origin's region matters little |
| Compliance-heavy (healthcare) | AWS, Azure, or Google Cloud storage under the provider's BAA, with CMK encryption and Object Lock | The same in a dedicated, locked-down account | [AWS](https://aws.amazon.com/compliance/hipaa-compliance/), [Azure](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-hipaa-us), and [Google Cloud](https://docs.cloud.google.com/docs/security/compliance/hipaa) state on their official pages that they sign a BAA for eligible services |
| Heavy egress, large files | Cloudflare R2 | B2 with a partner CDN, or OCI within its 10 TB monthly allowance | Egress is the bill; these models remove or cap it |
| Team with no ops people | Managed everything: the platform's object store and a managed database, no self-managed volumes | DigitalOcean Spaces and Managed Databases | Nothing to patch, resize, or snapshot by hand |

![Diagram: a decision tree. Does the compute run on AWS, Azure, or Google Cloud? If yes: is it public content downloaded more often than it is stored? If yes, use the cloud's bucket as origin behind a CDN, and R2 or a flat-rate CDN plan when egress dominates; if no, stay in that cloud and use its disks, file shares, and object store with no cross-cloud egress. If the compute is elsewhere: are compliance contracts such as a HIPAA BAA needed? If yes, use AWS, Azure, or Google Cloud storage in services and regions covered by the provider's agreement. If no: are the servers budget VMs at Hetzner, DigitalOcean, Akamai, Vultr, OVHcloud, or Scaleway? If yes, use that provider's volumes and S3-compatible object storage in the same location; if no, use a specialist object store: R2 for no egress fees, B2 for cheap bytes, Wasabi for backups. Data kept for years and rarely read belongs in an archive tier: S3 Glacier Deep Archive, Azure Archive, Cloud Storage Archive, or Oracle Archive, because R2, B2, and Wasabi have none (OVHcloud Cold Archive and Scaleway Glacier are the budget exceptions).](storage-provider-decision-tree.svg)

## Practical examples

### A storage plan for TaskFlow at three stages

| Data | MVP (one VPS) | Growth (one cloud, two zones) | Scale (multi-region) |
|---|---|---|---|
| MongoDB | On the VPS disk, nightly dump to a bucket | Managed MongoDB, or a replica set on SSD volumes across zones | Managed, multi-region, point-in-time recovery |
| Attachments | R2 or the cloud bucket, presigned uploads | Cloud bucket with lifecycle to infrequent access | Same, plus cross-region replication for DR |
| Public files | Same bucket on a custom domain | Bucket behind a CDN | CDN with a flat-rate or committed plan; R2 if egress dominates |
| Web app build | Served by nginx from the VPS | Bucket plus CDN | Same |
| Backups | Second provider (B2) | Separate account with Object Lock | Plus an archive tier for long retention |
| Shared files | None | None (avoid) | EFS or Filestore only for a tool that needs it |

### See where storage money goes (AWS)

```bash
# Last month's S3 cost grouped by usage type: storage, requests, and data transfer lines
aws ce get-cost-and-usage \
  --time-period Start=2026-10-01,End=2026-11-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --filter '{"Dimensions":{"Key":"SERVICE","Values":["Amazon Simple Storage Service"]}}' \
  --group-by Type=DIMENSION,Key=USAGE_TYPE \
  --query 'ResultsByTime[0].Groups[].[Keys[0],Metrics.UnblendedCost.Amount]' --output text | sort -k2 -nr | head
```

Usage types containing `TimedStorage` are storage; `Requests-Tier1` and
`Requests-Tier2` are writes and reads; `DataTransfer-Out-Bytes` is
internet egress. If transfer lines lead, the fix is a CDN or a
different delivery path, not a cheaper storage class. Run the same
query for Amazon EC2 to see EBS volumes and snapshots
(`EBS:VolumeUsage.gp3`, `EBS:SnapshotUsage`).

### Keep S3 traffic off the NAT gateway and lock Terraform state in S3

```hcl
# storage-network.tf: free S3 gateway endpoint for private subnets, and S3-native state locking
terraform {
  backend "s3" {
    bucket       = "example-taskflow-tfstate"
    key          = "prod/network/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true # lock file next to the state; DynamoDB locking is deprecated
  }
}

variable "region" {
  type    = string
  default = "us-east-1"
}

variable "vpc_id" {
  type = string
}

variable "private_route_table_ids" {
  type = list(string)
}

resource "aws_vpc_endpoint" "s3" {
  vpc_id            = var.vpc_id
  service_name      = "com.amazonaws.${var.region}.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = var.private_route_table_ids
  tags              = { Name = "taskflow-s3-gateway" }
}
```

Private servers reading and writing buckets in the same region now
route through the endpoint instead of the NAT gateway, and the state
bucket (versioned, private) holds both the state and its lock.

### Move data between providers with rclone

```ini
; ~/.config/rclone/rclone.conf: the same tool for S3, R2, B2, and Hetzner (placeholders only)
[aws]
type = s3
provider = AWS
env_auth = true
region = us-east-1

[r2]
type = s3
provider = Cloudflare
access_key_id = <access-key-id>
secret_access_key = <secret-access-key>
endpoint = https://<account-id>.r2.cloudflarestorage.com
region = auto

[b2]
type = b2
account = <application-key-id>
key = <application-key>

[hetzner]
type = s3
provider = Hetzner
access_key_id = <access-key-id>
secret_access_key = <secret-access-key>
region = hel1
endpoint = hel1.your-objectstorage.com
```

```bash
# Copy public files from S3 to R2, verify, then keep them in sync
rclone copy aws:example-taskflow-uploads/public r2:example-taskflow-public --transfers 32 --checksum --progress
rclone check aws:example-taskflow-uploads/public r2:example-taskflow-public --one-way
rclone sync aws:example-taskflow-uploads/public r2:example-taskflow-public --dry-run   # review deletions first
```

The copy itself is billed as egress by the source provider, so estimate
it before moving terabytes, and keep application code on the S3 API
with a configurable endpoint so that a provider change is configuration,
not a rewrite.

## Best practices

- Choose storage per kind of data, not one provider for everything.
- Keep hot data in the same region (and cloud) as the compute that reads
  it.
- Estimate egress before choosing: monthly downloads divided by stored
  data, priced on two or three providers.
- Put a CDN in front of anything public, and an S3 gateway endpoint (or
  the equivalent) in every VPC.
- Read the limits and conditions of budget and "free egress" offers:
  per-bucket request rates, minimum durations, fair-use policies.
- Keep a backup copy in another account or provider, and prefer
  open interfaces (S3 API, NFS, rclone) that make leaving possible.
- Tag every volume, share, and bucket with an owner and environment,
  and review unattached volumes and old snapshots monthly.
- Check the maintenance status of self-hosted storage software before
  building on it.

## In production

- **The storage bill is mostly data transfer.**
  *Detect:* `DataTransfer-Out-Bytes` (or the provider's egress meter)
  leads the cost report. *Cause:* public files served straight from a
  bucket, or cross-region reads. *Fix:* serve through a CDN, move public
  delivery to a zero- or low-egress option, and keep readers in-region.
- **NAT gateway charges grow with uploads and backups.**
  *Detect:* NAT data processing rises in step with S3 traffic. *Cause:*
  private subnets reach S3 through the NAT gateway. *Fix:* add an S3
  gateway endpoint to their route tables.
- **Volumes cost money after the servers are gone.**
  *Detect:* volumes in the `available` (unattached) state and snapshots
  of deleted volumes. *Cause:* volumes not set to delete on termination,
  snapshot policies without retention. *Fix:* review and delete, set
  retention rules, and tag ownership.
- **A budget object store starts returning errors at peak.**
  *Detect:* `503` or rate-limit responses from one bucket. *Cause:* a
  per-bucket request limit (for example 750 requests per second per
  bucket and IP on Hetzner Object Storage). *Fix:* spread traffic over
  buckets or put a CDN in front; move hot data to a provider with higher
  limits.
- **A migration between providers costs far more than planned.**
  *Detect:* an egress spike on the source's bill. *Cause:* the copy
  itself is internet egress. *Fix:* check exit programs and switching
  rules, copy only what is needed, and compress or deduplicate first.

## Important terminology

- **Egress:** data leaving a provider's network, usually billed per GB.
- **Storage class / access tier:** a per-object setting trading storage
  price for access price and speed.
- **Provisioned capacity:** storage billed by the size you reserve, not
  the data you write.
- **VPU (volume performance unit):** Oracle Cloud's unit for buying block
  volume performance per GB.
- **S3-compatible:** a service that accepts S3 API requests, usually
  with a different endpoint and some features missing.
- **Gateway endpoint:** a VPC route to S3 or DynamoDB that avoids NAT
  and the internet.
- **Flat-rate CDN plan:** a CDN price that covers traffic up to an
  allowance without per-GB billing.
- **Switching charges:** fees for moving data to another provider,
  regulated in the EU from 2027.

## Common mistakes and misconceptions

- Comparing providers on storage price per GB and ignoring egress and
  requests.
- Putting a database volume in one cloud and its readers in another.
- Assuming "S3-compatible" includes every S3 feature.
- Expecting a budget provider's volumes to have snapshots.
- Self-hosting storage software without checking that it is maintained.
- Treating EU switching rules as free day-to-day egress.
- Leaving unattached volumes and orphaned snapshots running for months.

## Revision questions

1. Name the block, file, object, and archive products of AWS, Azure,
   and Google Cloud.
2. What are you billed for with block, file, object, and archive
   storage, and which meter usually dominates for public downloads?
3. A team stores 4 TB and serves 12 TB a month. Using relative units of
   1 per GB stored and 4 per GB of egress, what share of the bill is
   storage? (Answer: 4,096 / (4,096 + 4 x 12,288) = 4,096 / 53,248, about
   8%.)
4. Give a concrete use case for object, block, file, local NVMe, and
   archive storage.
5. Why can an S3 gateway endpoint reduce a bill, and what does it cost?
6. When would you pick Cloudflare R2, Backblaze B2, or Wasabi, and what
   condition attaches to each one's egress?
7. What should a team check before building on Hetzner, DigitalOcean,
   or another budget provider's storage?
8. Pick storage for a healthcare startup on AWS with steady traffic and
   large PDF downloads, and justify each choice.

## Further learning

- [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Google Cloud storage classes](https://docs.cloud.google.com/storage/docs/storage-classes)
- [Oracle Cloud Block Volume performance](https://docs.oracle.com/en-us/iaas/Content/Block/Concepts/blockvolumeperformance.htm)
- [Cloudflare R2 documentation](https://developers.cloudflare.com/r2/)
- [rclone S3 documentation](https://rclone.org/s3/)
- Next: [storage interview questions and answers](interview-questions-and-answers.md). Back to the [storage overview](../storage.md).
