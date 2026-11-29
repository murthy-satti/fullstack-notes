# Storage

Storage is where an application's bytes live when no process is holding
them in memory: the operating system and code on a server's disk, the
database's data files, user uploads and exports, logs, backups, and
archives. Underneath every product there are only three ways to store
data: **block storage** (a raw disk that one server formats with a file
system), **file storage** (a shared file system that many servers mount
over the network), and **object storage** (whole files addressed by key
over HTTP). They differ in latency, in who can share them, in how they
fail, and in how they are billed, so choosing the right one for each kind
of data is one of the first infrastructure decisions a team makes.

## What storage provides

- **Persistence:** data survives process restarts, reboots, and (for
  network storage) the loss of the server that wrote it.
- **Sharing:** a disk belongs to one server, a file share to many
  servers, and a bucket to any client on the internet that holds a valid
  credential or signed URL.
- **Performance you can buy:** IOPS, throughput, and latency are
  properties of the device or of a cloud volume type, and you size them
  like CPU and memory.
- **Durability and recovery:** replication, erasure coding, snapshots,
  and versioning keep data safe from failed disks, lost zones, and human
  mistakes.
- **Cost control:** storage classes, lifecycle rules, and the choice of
  provider decide whether storing and serving a terabyte is cheap or
  expensive, with egress usually the biggest line.

## How a typical storage layout works

1. The browser uploads an attachment straight to an object storage
   bucket with a short-lived presigned URL that the TaskFlow API signed;
   the bytes never pass through the API servers.
2. Downloads go through a CDN, which serves cached copies and reads the
   bucket only on a cache miss.
3. Each API server boots from a network block volume and keeps only
   temporary files on local NVMe, which is erased when the server stops.
4. MongoDB keeps its data files on SSD block volumes, one per replica set
   member, in different availability zones (or the team uses a managed
   database that hides those disks).
5. A shared file system over NFS or SMB appears only when some software
   insists on a shared POSIX directory.
6. Snapshots, replication, and backups protect each layer against a
   different kind of failure: a dead disk, a lost zone, or a bad command.

![Diagram: the browser fetches files through a CDN that reads an object storage bucket on a cache miss, and uploads files straight to the bucket with a presigned PUT URL; the browser calls the TaskFlow API servers, which boot from network block volumes, use local NVMe only for temporary files, sign upload and download URLs, and write exports to the bucket; the API queries a MongoDB replica set whose data files sit on SSD block volumes in different zones; an optional shared file system over NFS or SMB serves only software that needs a shared POSIX directory; below, snapshots copy changed blocks of the volumes into object storage, replication keeps copies in other zones and regions, and backups are independent copies in another account or region.](storage-overview.svg)

## Practical example

A read-only inventory of the storage a Linux server is using, followed
by a check of a bucket from the same machine:

```bash
# storage-inventory.sh: what is attached, how it is mounted, and how busy it is
lsblk -o NAME,SIZE,TYPE,ROTA,MODEL,MOUNTPOINTS   # disks, partitions, HDD (ROTA=1) or SSD
findmnt -t ext4,xfs,nfs4,cifs                    # local and network file systems in use
df -hT                                           # space used per file system
iostat -xz 1 3                                   # per-device IOPS, latency (r_await, w_await), queue size
aws s3 ls s3://example-taskflow-uploads/tasks/ --recursive --summarize --human-readable | tail -n 2
```

`ROTA=1` marks a spinning disk, an NVMe device appears as `nvme0n1`, and
on EC2 a network EBS volume also appears as an NVMe device whose model is
`Amazon Elastic Block Store`. The last line counts the objects and bytes
under one key prefix, which is the closest thing an object store has to
"the size of a folder".

## Storage topic map

**Storage models**

- [Block, file, and object storage](storage/block-file-and-object-storage.md):
  how each model works underneath, latency and consistency, local versus
  network disks, NFS and SMB shared file systems, managed file services,
  and the hybrids that mount buckets as file systems.

**Performance and protection**

- [Disks, RAID, and IOPS](storage/disks-raid-and-iops.md): HDD, SATA SSD,
  and NVMe, IOPS and throughput math, queue depth, RAID levels and rebuild
  risk, cloud volume types and burst credits, and benchmarking with fio.
- [Snapshots, replication, and durability](storage/snapshots-replication-and-durability.md):
  copy-on-write and incremental snapshots, consistent snapshots,
  synchronous and asynchronous replication, erasure coding, and what
  "eleven nines" really means.

**Choosing a provider**

- [Storage options across providers](storage/storage-options-across-providers.md):
  block, file, object, and archive storage on AWS, Azure, Google Cloud,
  Oracle Cloud, and the budget providers; every common use case per
  storage type; egress as the main cost driver; which to pick.

**Review:** [interview questions and answers](storage/interview-questions-and-answers.md) · [cheat sheet](storage/cheat-sheet.md)

## Developer perspective and common misconceptions

For a web developer, the practical rules are short: treat servers as
disposable and keep nothing on them that cannot be rebuilt, put user
files in object storage, give databases fast block storage (or a managed
service), and decide how data is protected before the first incident.
The economics of object storage, archive tiers, and presigned uploads are
covered in the DevOps section's
[object and file storage](../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md)
and [backup and archive storage](../08-devops-and-deployment/hosting-and-platforms/backup-and-archive-storage.md)
lessons; this subject explains the mechanisms underneath and compares
the options.

- "The cloud disk is replicated, so it is backed up." Replication copies
  a deletion or a corrupting write within milliseconds; only an
  independent copy with its own retention is a backup.
- "A bucket is a remote folder." There are no real directories, objects
  cannot be edited in place, and a rename is a copy plus a delete.
- "More disk space means a faster disk." Only on older volume types such
  as AWS `gp2`; current types such as `gp3`, Azure Premium SSD v2, and
  Google Hyperdisk let you set IOPS and throughput independently of size.
- "A shared file system makes scaling easy." It moves every file
  operation onto the network and adds a single point of contention; most
  web apps scale further with object storage and a database.
- "Eleven nines of durability means my data is safe." It describes
  hardware failures inside the provider, not accidental deletes,
  ransomware, or a closed account.

## Further learning

- [Amazon EBS volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [Azure managed disk types](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types)
- [Google Cloud Hyperdisk](https://docs.cloud.google.com/compute/docs/disks/hyperdisks)
- [Amazon S3 user guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [Linux nfs(5) manual page](https://man7.org/linux/man-pages/man5/nfs.5.html)
- [Storage interview questions and answers](storage/interview-questions-and-answers.md)
