# Storage Interview Questions and Answers

These questions review block, file, and object storage (including NFS
and SMB), disks, RAID, and IOPS, snapshots, replication, and durability,
and storage options across providers. Try answering each one before
reading the answer.

## Block, file, and object storage

### 1. What are block, file, and object storage, and what is each used for?

Block storage is a raw disk of numbered blocks that one server formats
with a file system: boot disks and databases. File storage is a file
system on a server that many clients mount over NFS or SMB: legacy
shared folders, Windows shares, HPC scratch. Object storage stores whole
objects under keys in buckets, accessed over HTTP: uploads, media,
backups, logs, static sites. Rule of thumb: files to objects, databases
to disks, shared POSIX directories only when software insists.

### 2. Why can two servers not mount the same ext4 or XFS volume at once?

Each kernel caches blocks and metadata and assumes it is the only
writer. Two of them overwrite each other's allocation maps and journals,
corrupting the file system. Shared block devices (EBS Multi-Attach on
`io1`/`io2`, Azure shared disks) need a cluster file system or an
application that coordinates writes itself, such as a clustered
database with fencing.

### 3. Where is the data when `write()` returns, and what does `fsync()` change?

In the kernel's page cache in RAM; it reaches the device seconds later
when dirty pages are flushed. `fsync()` blocks until the device confirms
the file's data and metadata are durable, including a flush of the
drive's volatile write cache. Without it, a power cut can lose data the
application believed was written. Databases call `fsync` on every
commit.

### 4. How do you replace a file so readers never see a partial version?

Write the new content to a temporary file in the same directory,
`fsync` it, `rename()` it over the old name, then `fsync` the directory.
`rename` is atomic within one file system, so readers see the old or the
new file; the two `fsync` calls make both the data and the rename
survive a crash.

### 5. Compare local NVMe with a network volume such as EBS.

Local NVMe sits on the host's PCIe bus: tens of microseconds per I/O and
very high IOPS, included in the instance price, but erased when the
instance stops or terminates (it survives a reboot). A network volume
adds about 0.5 to 2 ms per I/O but persists independently of the
server, can be detached, resized, and snapshotted, and is replicated
within its zone. Use local NVMe for caches, scratch, and data replicated
elsewhere.

### 6. What consistency does Amazon S3 provide?

Strong read-after-write consistency for every `PUT`, `DELETE`, and
`LIST` since December 2020: after a successful write, every read and
listing returns the new state. A `PUT` replaces the whole object
atomically. There are no locks or partial updates, but conditional
writes give compare-and-swap. Cloud Storage and Azure Blob Storage are
also strongly consistent.

### 7. How do S3 conditional writes work, and what are they good for?

`If-None-Match: *` creates an object only if the key does not exist;
`If-Match: "<etag>"` replaces it only if its ETag is unchanged since you
read it. A losing request gets `412 Precondition Failed` (or `409
Conflict` when a concurrent delete wins). Uses: one-time job claims,
write-once outputs, leader election, and optimistic updates of small
manifests with a read-modify-write retry loop.

### 8. How does S3 scale request rates?

S3 supports at least 3,500 writes and 11,000 reads per second per
partitioned prefix, and splits busy prefixes into more partitions over
time, returning `503 Slow Down` while it scales. A prefix is any leading
part of the key; slashes are not special. Spread hot traffic over many
prefixes, ramp up gradually, and retry with exponential backoff.

### 9. A single S3 request takes 100 ms. How can a job still move gigabytes per second?

Through parallelism: many concurrent requests, ranged `GET`s of one
large object in parallel, and multipart uploads (parts of 5 MiB to
5 GiB, up to 10,000 parts, objects up to 50 TB). 100,000 small objects
at 30 ms each take 50 minutes sequentially and under a minute with 64
concurrent requests; latency per request matters, aggregate throughput
scales.

### 10. What changed between NFSv3 and NFSv4?

NFSv3 has a stateless server and relies on side protocols (rpcbind,
mountd, the NLM lock manager, statd) on extra ports, usually with
`AUTH_SYS`. NFSv4 is stateful, uses only TCP 2049, builds locking in with
leases, supports Kerberos (`krb5`, `krb5i`, `krb5p`), delegations, and
compound requests; 4.1 adds sessions and pNFS, and 4.2 adds server-side
copy and sparse files. Linux clients try 4.2 first.

### 11. What is close-to-open consistency?

NFS's guarantee: when a client closes a file it flushes pending writes,
and when another client opens the file it revalidates attributes and
drops stale cached data, so it sees everything written before the close.
Between those points cached data can be stale. Attribute caches default
to 3 to 60 seconds for files and 30 to 60 for directories; `actimeo`
and `noac` tune or disable them at a performance cost.

### 12. What is the difference between hard and soft NFS mounts?

A `hard` mount (the default) retries forever when the server stops
answering: processes block in state `D` and resume when it returns. A
`soft` mount fails the request after `retrans` retries of `timeo` (60 s
for TCP) with an I/O error, which can silently corrupt data in
applications that do not expect write errors. Use `hard` for anything
that writes.

### 13. Why are small-file workloads slow on a network file system?

Every `open`, `stat`, and `readdir` is a round trip of about 1 ms,
compared with microseconds locally. 40,000 files with 4 metadata
operations each is 160,000 round trips: about 160 seconds on NFS against
about 3 seconds on local NVMe. Throughput for large files is fine (1 MiB
transfers, `nconnect`); metadata-heavy work such as `npm ci` or `git
status` belongs on local disk.

### 14. When do you choose SMB instead of NFS?

SMB is the Windows file protocol (TCP 445) with Active Directory
authentication and Windows ACLs, leases for safe client caching, and
encryption in SMB 3. Choose it for Windows clients and apps, user home
folders, and lift-and-shift of Windows file servers (FSx for Windows
File Server, Azure Files SMB). Choose NFS for Linux servers. Azure Files
serves a share over one protocol, not both.

### 15. What breaks when you mount a bucket as a file system?

FUSE clients translate file calls into object requests. Sequential reads
and writing new files work well; random writes in the middle of a file,
appends (except on S3 Express One Zone with Mountpoint), renames
(copy plus delete per key, refused by Mountpoint on general purpose
buckets), locks, and `chmod` do not. Databases and editors that save by
rename do not belong on a mounted bucket.

## Disks, RAID, and IOPS

### 16. How are IOPS, throughput, and latency related?

Throughput = IOPS x I/O size, and by Little's law, queue depth = IOPS x
latency. A `gp3` volume at 3,000 IOPS and 125 MiB/s is IOPS-bound with
16 KiB I/O (46.9 MiB/s) and throughput-bound with 256 KiB I/O (500
IOPS). Know which limit the workload hits before buying more of the
other.

### 17. Why can a single-threaded application not use a 16,000 IOPS volume?

With one I/O in flight, IOPS = 1 / latency: at 0.6 ms that is about
1,667 IOPS no matter what is provisioned. Reaching 16,000 IOPS at 1 ms
needs 16 I/Os in flight, from more threads, connections, or asynchronous
I/O. AWS suggests an average queue depth of one per 1,000 provisioned
IOPS.

### 18. Estimate the random IOPS of a 7,200 rpm hard disk.

One rotation takes 60,000 / 7,200 = 8.33 ms, so the average rotational
wait is 4.17 ms. With an 8.5 ms average seek, each random I/O takes
about 12.7 ms: 1,000 / 12.67 = about 79 IOPS. Sequential transfers avoid
seeks and reach a few hundred MB/s, which is why HDDs suit backups and
scans, not databases.

### 19. What makes NVMe faster than SATA SSDs?

SATA SSDs use AHCI, designed for hard disks: one queue of 32 commands on
a 6 Gb/s link (about 600 MB/s). NVMe talks over PCIe with up to 65,535
I/O queues of 65,536 commands, so each CPU core gets its own queue and
latency drops; a PCIe 4.0 x4 link carries about 7.9 GB/s, PCIe 5.0 x4
about 15.8 GB/s.

### 20. What are write amplification and TRIM?

Flash is written in pages but erased in large blocks, so the SSD's FTL
writes new data elsewhere and garbage-collects old blocks, copying valid
pages: the drive writes more than the host sent. TRIM (`discard`,
`fstrim`) tells the drive which blocks are free, reducing copying and
keeping write latency stable. Endurance is rated in TBW or drive writes
per day.

### 21. Compare RAID 0, 1, 5, 6, and 10.

RAID 0 stripes for speed with no redundancy. RAID 1 mirrors (50%
usable, survives all but one disk). RAID 5 adds one parity block per
stripe ((n - 1)/n usable, survives one failure, write penalty 4). RAID 6
adds two ((n - 2)/n, survives two, penalty 6). RAID 10 stripes mirrored
pairs (50% usable, one failure per pair, penalty 2). Databases prefer
RAID 10; bulk storage uses RAID 6 or RAIDZ2.

### 22. Why does a small write cost 4 I/Os on RAID 5? Calculate effective IOPS.

The controller reads the old data and old parity, computes the new
parity, and writes both. Effective IOPS = raw / (read fraction + write
fraction x penalty). Six 150-IOPS disks (900 raw) at 70% reads: RAID 5
gives 900 / (0.7 + 0.3 x 4) = 474 IOPS; RAID 10 gives 900 / 1.3 = 692.

### 23. Why are large RAID 5 arrays risky to rebuild?

A rebuild reads every surviving disk while the array has no redundancy.
At the desktop drive spec of one unrecoverable read error per 10^14
bits, reading 20 TB (1.6 x 10^14 bits) finishes without an error only
about 20% of the time (85% at 10^15). Rebuilds of large disks also take
a day or more. Field error rates are usually lower than the spec, but
RAID 6, RAID 10, regular scrubs, and erasure coding across servers are
the standard answers.

### 24. How do `gp2` burst credits work, and why prefer `gp3`?

`gp2` gives 3 IOPS per GiB and lets volumes under 1 TiB burst to 3,000
IOPS from a bucket of 5.4 million credits, refilled at 3 credits per GiB
per second. A 100 GiB volume (300 IOPS baseline) can burst for 5.4M /
2,700 = 2,000 seconds, then drops to 300. `gp3` includes 3,000 IOPS and
125 MiB/s at any size, buys more independently, has no credits, and
costs less per GiB.

### 25. Why does AWS advise against RAID 1, 5, and 6 on EBS, and when is RAID 0 useful?

EBS already replicates each volume inside its zone, so mirroring adds
bandwidth without durability, and parity consumes IOPS (20 to 30% fewer
usable IOPS than RAID 0). RAID 0 across volumes aggregates IOPS and
throughput beyond one volume's maximum; snapshot the set with
multi-volume snapshots so the members stay consistent.

### 26. How do Azure and Google Cloud volume types compare with EBS?

All three now offer SSD volumes that include a 3,000 IOPS baseline and
let you buy IOPS and throughput independently of size: AWS `gp3`, Azure
Premium SSD v2, Google Hyperdisk Balanced. The highest-performance
tiers are `io2` Block Express (256,000 IOPS), Ultra Disk (400,000), and
Hyperdisk Extreme (350,000). Older types (`gp2`, Premium SSD P-sizes,
Persistent Disk) tie performance to size. The VM also has disk limits.

### 27. How do you benchmark a disk so the numbers mean something?

Use `fio` with `direct=1` so the page cache is bypassed, a test file
larger than RAM (or an empty raw device, never one with data), block
sizes and queue depths that match the workload, `runtime` and
`ramp_time` long enough to drain burst credits, and initialized volumes
if restored from snapshots. Compare results with the provisioned and
instance limits, and read latency percentiles, not only IOPS.

## Snapshots, replication, and durability

### 28. Compare copy-on-write and redirect-on-write snapshots.

Copy-on-write copies a block's old contents into a snapshot area before
its first overwrite: extra I/O on writes, and classic LVM snapshots
become invalid if that area fills. Redirect-on-write writes new data to a
new place and leaves the snapshot pointing at the old blocks: almost
free, used by ZFS, Btrfs, thin LVM, and arrays. Both share the fate of
the storage they live on.

### 29. How do incremental EBS snapshots work, and what happens when you delete one?

The first snapshot copies all written blocks into regional object
storage; later ones copy only changed blocks and reference the rest.
Snapshots of 10, 4, and 2 GiB store 16 GiB in total. Deleting a snapshot
removes only blocks no other snapshot references, so every remaining
snapshot still restores a complete volume.

### 30. Why is a volume restored from a snapshot slow at first?

Its blocks are fetched lazily from object storage on first access, so
early reads pay a large penalty. Fixes: read every block once with `fio`
or `dd`, enable fast snapshot restore, or set a provisioned
initialization rate of 100 to 300 MiB/s (500 GiB of snapshot data at
300 MiB/s takes about 28 minutes).

### 31. What is the difference between crash-consistent and application-consistent snapshots?

Crash-consistent captures the volume as if the power failed: buffered
writes are missing, and journaling file systems and WAL-based databases
recover on start. Application-consistent first flushes and pauses writes
(`fsfreeze`, `db.fsyncLock()`, Windows VSS), giving an image that starts
cleanly. Crash-consistent is enough when one volume holds the data and
its log, or when all volumes are captured at the same instant.

### 32. A database keeps data and journal on two volumes. How do you snapshot it safely?

Capture both at the same instant with a multi-volume crash-consistent
snapshot (EBS `create-snapshots` for an instance), or lock or freeze the
database while taking both. Snapshotting them one after another can
produce a pair that does not restore. MongoDB's documentation requires
locking in this layout.

### 33. Explain synchronous and asynchronous replication.

Synchronous replication acknowledges a write only after the replica
stores it: zero data loss on failover, but every write pays the round
trip. Asynchronous replication acknowledges at once and ships the write
later: fast writes, but a failure loses the replication lag (the RPO).
Light in fiber covers about 200 km per millisecond, so synchronous is
used between zones and asynchronous between distant regions.

### 34. Give examples of replication scope in the cloud.

Within a zone: EBS and Persistent Disk replicate synchronously; Azure
LRS keeps three copies. Across zones: Azure ZRS writes all three zones
before acknowledging; Regional Persistent Disk and Hyperdisk Balanced
High Availability mirror two zones. Across regions, asynchronously: S3
Cross-Region Replication (Replication Time Control: 99.9% of objects
within 15 minutes), Azure GRS and GZRS (Geo priority replication targets
15 minutes), and Cloud Storage dual-region (default 99.9% within an
hour, turbo replication 15 minutes).

### 35. Why is replication not a backup?

Replication copies every change, including `DROP TABLE`, a bad
migration, ransomware encryption, and deletions, to every copy within
seconds. A backup is an independent copy from a point in time with its
own retention, ideally in another account and immutable. Replication
protects availability; backups protect recoverability.

### 36. What is erasure coding, and how does it compare with replication?

Data is split into k data shards plus m parity shards, and any k of the
k + m rebuild it. Reed-Solomon 6 + 3 stores 1.5x the data and survives
three lost shards; three replicas store 3x and survive two. The costs
are repair work (read k shards and compute) and more nodes per read, so
object stores use erasure coding while block storage mostly replicates.
Backblaze uses 17 + 3 (1.18x).

### 37. What is the difference between durability and availability?

Durability is the probability that stored data is not lost over a year
(S3 and Cloud Storage: eleven nines; Azure: 11 nines LRS, 12 ZRS, 16 GRS
and GZRS). Availability is the share of time requests succeed (for
example at least 99.9% for Azure LRS reads), usually backed by an SLA
with credits. Data can be durable but temporarily unavailable.

### 38. What does eleven nines of durability mean in practice?

An annual loss probability of 10^-11 per object: with 10 million objects
you expect to lose one about every 10,000 years, and with a billion
objects one about every 100 years. It describes hardware failures inside
the provider, not deletions, attacks, or account closure.

### 39. Why does repair speed matter so much for durability?

Data is lost only if enough further pieces fail before the first failure
is repaired. With a 1.36% disk failure rate, three replicas repaired in
24 hours give about 10 nines, and in 2 hours about 12; an erasure code
with three parity shards does better at half the storage. Real losses
come from correlated failures, which is why pieces are spread across
zones.

### 40. How durable is a cloud block volume, and what follows?

AWS designs `gp3` for 99.8 to 99.9% durability (an annual failure rate
of at most 0.2%) and `io2` Block Express for 99.999%. A fleet of 500
`gp3` volumes should expect about one volume loss a year, so every
volume that matters needs snapshots or a replica.

## Storage options across providers

### 41. What are you billed for with each type of storage?

Block: provisioned size whether used or not, plus provisioned IOPS and
throughput on current types, and snapshot storage. File: stored or
provisioned GB plus throughput. Object: stored GB-month, requests,
egress, retrieval from cold classes, and minimum durations and sizes.
Archive: very cheap storage, expensive and slow retrieval, long
minimums.

### 42. Why is egress usually the main storage cost?

Storage is billed once a month per GB; egress is billed every time a GB
leaves. On the hyperscalers one GB of internet egress costs several
times one GB-month of standard storage, so with downloads five times the
stored data, storage is only about 5% of the bill. Download-heavy
services choose providers and CDN plans by their egress model.

### 43. Where do data transfer charges hide besides internet egress?

Cross-region replication and reads, traffic between availability zones
(billed per GB each way on AWS), NAT gateway processing of traffic from
private subnets to S3 (avoidable with a free S3 gateway endpoint), and
retrieval fees from infrequent-access and archive classes. Migrations
are egress too.

### 44. Compare Cloudflare R2, Backblaze B2, and Wasabi.

All three are S3-compatible. R2 has no egress fees and integrates with
Workers; it suits public downloads. B2 is very cheap per TB with free
egress up to three times the stored data and through partner CDNs; it
suits bulk and backup data. Wasabi charges a flat price per TB with a
1 TB and 90-day minimum and expects egress not to exceed stored data;
it suits backups. None has an archive tier.

### 45. What is distinctive about Oracle Cloud storage?

Block volume performance is bought as volume performance units per GB,
from Lower Cost (0) through Balanced (10, the default) to Ultra High
Performance (up to 120 VPUs and 300,000 IOPS). The first 10 TB of
outbound data per month is free, and the Always Free tier includes 200
GB of block storage and 20 GB of object storage.

### 46. What should you check before building on a budget provider's storage?

Limits and missing features: Hetzner volumes have no snapshots or
backups and its object storage limits requests per bucket and IP;
DigitalOcean and Akamai volumes attach to one server in one location;
regions are few; compliance programs are smaller; "free egress" has
conditions. They are excellent for price when the design accounts for
these.

### 47. List the common use cases of object storage.

User uploads and documents, images and video behind a CDN, static
websites and SPAs, backups and database dumps, logs and data lakes
queried with SQL, build artifacts and release downloads, Terraform
state with locking, ML datasets and model weights, data exchange with
partners, and event-driven processing triggered by uploads.

### 48. When is file storage the right choice?

When software needs a shared POSIX or Windows directory and cannot be
changed: a CMS's uploads folder, legacy reporting tools, Windows home
folders and department shares, Kubernetes `ReadWriteMany` volumes, ML
training data read as files by many nodes, and HPC scratch on Lustre.
Not for sessions, queues, SQLite, or `node_modules`.

### 49. What should a team consider before self-hosting object storage?

Who replaces disks, upgrades, and guarantees durability; whether the
software is maintained (the MinIO community repository was archived in
April 2026 and points to commercial editions); and the alternatives:
Ceph's RADOS Gateway for large clusters, Garage or SeaweedFS for smaller
ones. Self-hosting pays off at large, steady scale or for on-premises
requirements.

## Scenario-based questions

### 50. After a deploy, uploaded attachments return 404. What happened?

**What to check first:** where the application writes uploads and
whether the instances were replaced.

**How to confirm:** database rows point at local paths such as
`/srv/app/uploads/...` that do not exist on the new instances.

**Likely causes and fixes:** uploads were stored on instance or container
disks, which disappear with the server. Store them in object storage
with presigned uploads, keep only the key in the database, and treat
servers as disposable. See
[block, file, and object storage](block-file-and-object-storage.md).

### 51. Database latency doubles every afternoon and recovers overnight. Why?

**What to check first:** the volume type and its `BurstBalance` metric.

**How to confirm:** `BurstBalance` falls to 0 in the afternoon and IOPS
flatten at the volume's baseline (3 IOPS per GiB on `gp2`).

**Likely causes and fixes:** a `gp2` volume runs out of burst credits
under the daily peak. Migrate it to `gp3` online with the IOPS the peak
needs, and alarm on latency and queue length. See
[disks, RAID, and IOPS](disks-raid-and-iops.md).

### 52. A volume is provisioned for 16,000 IOPS but the database gets about 3,000. Why?

**What to check first:** the queue depth (`aqu-sz`, `VolumeQueueLength`)
and the instance type's disk limits.

**How to confirm:** a queue near 1 to 2 means too little I/O in flight;
throughput or IOPS pinned at the instance's maximum means the instance
is the cap.

**Likely causes and fixes:** single-threaded or low-concurrency I/O, or
an instance too small for the volume. Raise concurrency, choose an
instance with more EBS bandwidth, and stop paying for unused IOPS. See
[disks, RAID, and IOPS](disks-raid-and-iops.md).

### 53. A database restored from last night's snapshot is very slow for its first hour. Why?

**What to check first:** whether the volume was initialized.

**How to confirm:** high read latency that falls steadily, on a volume
created from a snapshot without fast snapshot restore or an
initialization rate.

**Likely causes and fixes:** blocks are loaded lazily from object
storage on first read. Initialize the volume with `fio` or `dd`, use
fast snapshot restore, or create it with a provisioned initialization
rate, and put that step in the restore runbook. See
[snapshots, replication, and durability](snapshots-replication-and-durability.md).

### 54. Every web server hangs at once and the load average reaches 200. What do you check?

**What to check first:** `dmesg` and processes in state `D`.

**How to confirm:** messages such as `nfs: server ... not responding,
still trying` and blocked processes waiting on an NFS mount.

**Likely causes and fixes:** the NFS server or its network path is down
and clients use `hard` mounts, as they should for writes. Restore the
server; then remove the share from the request path (uploads to object
storage, code and dependencies on local disk) so one file server cannot
stall the fleet. See
[block, file, and object storage](block-file-and-object-storage.md).

### 55. A worker polling a shared NFS directory misses new files for up to a minute. Why?

**What to check first:** the mount's attribute cache options.

**How to confirm:** the file is visible on the writer and appears on the
worker after 30 to 60 seconds, the default directory attribute cache
range.

**Likely causes and fixes:** directory attribute caching on the client.
Lowering `acdirmin`/`acdirmax` or `lookupcache=none` helps at a
performance cost; the better design signals new work through a queue
instead of polling a directory. See
[block, file, and object storage](block-file-and-object-storage.md).

### 56. A batch job writing to S3 fails with `503 Slow Down`. What do you do?

**What to check first:** the request rate per key prefix.

**How to confirm:** errors rise with concurrency and concentrate on one
prefix, such as `exports/2026-11-28/`.

**Likely causes and fixes:** the prefix is above its current partition
capacity (at least 3,500 writes per second). Retry with exponential
backoff, ramp up gradually, and spread keys across more prefixes, for
example with a short hash at the start of the key. See
[block, file, and object storage](block-file-and-object-storage.md).

### 57. The storage bill is ten times the cost of the stored data. Where do you look?

**What to check first:** cost grouped by usage type for S3 and data
transfer.

**How to confirm:** `DataTransfer-Out-Bytes`, NAT gateway processing,
or inter-region transfer leads the report, not `TimedStorage`.

**Likely causes and fixes:** public files served straight from a bucket,
private subnets reaching S3 through NAT, or cross-region reads. Put a CDN
in front, add an S3 gateway endpoint, keep readers in-region, and
consider a zero-egress provider for downloads. See
[storage options across providers](storage-options-across-providers.md).

### 58. A RAID 5 array of six 16 TB disks failed during a rebuild. What happened, and what would you change?

**What to check first:** the kernel log and `mdadm --detail` from the
rebuild.

**How to confirm:** read errors on a surviving member, or a second disk
marked faulty, during the resync.

**Likely causes and fixes:** an unrecoverable read error or a correlated
second failure while the array had no redundancy, made likely by a
multi-day rebuild of large disks. Restore from backup and rebuild as
RAID 6 or RAID 10, add hot spares and monthly scrubs, and alert on
degraded arrays immediately. See
[disks, RAID, and IOPS](disks-raid-and-iops.md).

### 59. A database restored from snapshots of its two volumes refuses to start. Why?

**What to check first:** how the two snapshots were taken.

**How to confirm:** the data and journal snapshots have different start
times, and the database reports a corrupt or inconsistent journal.

**Likely causes and fixes:** the volumes were captured at different
instants, so the pair never existed together. Use multi-volume
crash-consistent snapshots or freeze or lock the database during the
snapshot, and test restores on a schedule. See
[snapshots, replication, and durability](snapshots-replication-and-durability.md).

### 60. After failing over to the DR region, the last 20 minutes of uploads are missing. Why?

**What to check first:** the replication configuration and its lag
metrics.

**How to confirm:** the missing objects exist in the primary bucket's
inventory but not in the replica, and replication metrics showed a
backlog before the failure.

**Likely causes and fixes:** cross-region replication is asynchronous,
so the lag is lost data. Enable Replication Time Control (99.9% within
15 minutes) and alarms on lag, document the RPO honestly, and use
synchronous zone-redundant storage where zero loss within a region is
required. See
[snapshots, replication, and durability](snapshots-replication-and-durability.md).

## Further learning

- [Storage overview](../storage.md)
- [Block, file, and object storage](block-file-and-object-storage.md) ·
  [Disks, RAID, and IOPS](disks-raid-and-iops.md) ·
  [Snapshots, replication, and durability](snapshots-replication-and-durability.md) ·
  [Storage options across providers](storage-options-across-providers.md)
- [Storage cheat sheet](cheat-sheet.md)
- [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Linux nfs(5) manual page](https://man7.org/linux/man-pages/man5/nfs.5.html)
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
