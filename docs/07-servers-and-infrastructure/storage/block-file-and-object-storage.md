# Block, File, and Object Storage

Every storage product, from a laptop SSD to Amazon S3, is one of three
models. **Block storage** gives one server a raw disk: numbered blocks
that the operating system formats with a file system. **File storage**
puts that file system on a server and lets many clients share it over
the network with NFS or SMB. **Object storage** drops the file system
altogether: you `PUT` and `GET` whole objects by key over HTTP, and the
service spreads them across many machines and zones.

This lesson explains how each model works underneath, what latency and
consistency each one gives you, how local and network disks differ, how
NFS and SMB shares behave (caching, locking, and the performance traps),
which managed file services exist, and the hybrids that make a bucket
look like a file system. The economics of object storage classes and
presigned uploads are already covered in
[object and file storage](../../08-devops-and-deployment/hosting-and-platforms/object-and-file-storage.md);
this page goes underneath them.

## Why it matters

The model decides what your code can assume. A disk lets a database
update 4 KiB in place and `fsync` it in under a millisecond, but only
one server can use it. A file share lets ten servers open the same
file, but every `stat()` and `open()` becomes a network round trip and
two writers can still overwrite each other. A bucket scales to billions
of objects and any number of clients, but a single request takes tens
of milliseconds and you cannot change one byte without rewriting the
whole object.

Most storage incidents in web applications come from using one model
as if it were another: uploads lost with a replaced instance's local
disk, SQLite on an NFS share corrupted by broken locking, a
`node_modules` folder on a network file system, or a mounted bucket
that an application tries to edit in place.

## Real-world usage

- **Amazon S3 at twenty years.** The
  [S3 anniversary post](https://aws.amazon.com/blogs/aws/twenty-years-of-amazon-s3-and-building-whats-next/)
  (March 2026) says S3 stores more than 500 trillion objects and serves
  more than 200 million requests per second across hundreds of exabytes
  on tens of millions of hard drives, and that the maximum object size
  has grown from 5 GB at launch to 50 TB. Object storage is the default
  home for files at any scale.
- **Mountpoint for Amazon S3.** AWS's own
  [semantics document](https://github.com/awslabs/mountpoint-s3/blob/main/doc/SEMANTICS.md)
  says Mountpoint "does not implement all the features of a POSIX file
  system": it is optimized for reading large files and writing new
  files sequentially, and it does not emulate `rename` on general
  purpose buckets because that "would require many API calls to S3".
- **Amazon S3 Files (April 2026).** AWS
  [launched S3 Files](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-s3-files),
  a shared file system built on Amazon EFS that presents a bucket over
  NFS, caches actively used data, and keeps the bucket as the
  authoritative copy. The two models are converging, but the trade-offs
  underneath remain.
- **GitLab.** The
  [GitLab NFS documentation](https://docs.gitlab.com/administration/nfs/)
  recommends object storage over NFS for LFS objects, uploads, and
  artifacts "due to better performance", and states that NFS cannot be
  used for repository storage.

**Popular tools and providers:** Amazon EBS, EFS, FSx, and S3; Azure
Managed Disks, Azure Files, and Blob Storage; Google Persistent Disk,
Hyperdisk, Filestore, and Cloud Storage; the Linux kernel NFS server and
client, Samba, Ceph, Mountpoint for Amazon S3, Cloud Storage FUSE,
BlobFuse2, and rclone.

## How it works

### Three models, three access paths

![Diagram: three columns. Block storage: the application calls write on an open file, the VFS and page cache hold the data in RAM until fsync forces it to disk, the file system (ext4, XFS) maps names to inodes, extents, and a journal, the block layer and driver send sectors by logical block address, and the disk is local NVMe or a network volume; the unit is a fixed-size block, one server uses it, and latency is about 0.05 to 2 ms. File storage: the same write call goes to the NFS or SMB client with its caches, travels as an RPC over TCP 2049 or 445 to a file server that owns the file system and locks, and lands on block storage behind the server; the unit is files and byte ranges, many servers share it, and latency is about 1 to 3 ms per operation. Object storage: the application calls PutObject or GetObject, an HTTPS request carries PUT /bucket/key, a front end authenticates and routes it, an index maps the key to its version and shards, and storage nodes hold erasure-coded shards across zones; the unit is a whole object, any authorized client can use it, and latency is tens of milliseconds per request.](storage-access-paths.svg)

| | Block | File | Object |
|---|---|---|---|
| Interface | Device: read or write block N | POSIX calls: `open`, `read`, `write`, `rename`, `flock` | HTTP API: `PUT`, `GET`, `HEAD`, `DELETE`, `LIST` |
| Namespace | None (the file system adds it) | Directory tree | Flat: bucket plus key; `/` is just a character |
| Partial update | Any block, in place | Any byte range | No: replace the whole object |
| Who can use it | One server (Multi-Attach is a rare exception) | Many servers | Any client with a credential or signed URL |
| Consistency | Whatever the local file system gives | Close-to-open (NFS), leases (SMB) | Strong read-after-write per key (S3, GCS, Blob) |
| Typical latency | 50 to 100 microseconds local NVMe, 0.5 to 2 ms network volume | About 1 to 3 ms per operation | Tens of ms; S3 documents roughly 100 to 200 ms to first byte |
| Scales by | Bigger or faster volume, RAID | Bigger share or provisioned throughput | Automatically, per key prefix |
| Pricing model | Provisioned size (and IOPS) per month, used or not | Stored or provisioned GB plus throughput | Stored GB, requests, egress, retrieval |

### Block storage underneath

A block device is an array of fixed-size blocks addressed by number (the
**logical block address**, LBA). Modern drives use 4 KiB physical
sectors, often exposed as 512-byte logical sectors for compatibility
(512e). The device knows nothing about files; it only promises that a
write to LBA 81,920 is there on the next read.

The **file system** turns that array into names. ext4 and XFS keep an
**inode** per file (owner, mode, size, timestamps, and a map of extents:
runs of blocks holding the data) and a **journal** that records
metadata changes before applying them, so a crash leaves the structure
consistent. Two details shape application code:

- **Writes land in the page cache first.** `write()` returns when the
  data is in RAM; the kernel flushes dirty pages seconds later. Only
  `fsync()` (or `fdatasync()`) waits until the device confirms the data
  is durable, which on a drive with a volatile write cache includes a
  cache flush. Databases call `fsync` on every commit for this reason.
- **`rename()` is atomic within one file system.** Writing a temporary
  file, `fsync`ing it, renaming it over the old name, and `fsync`ing the
  directory gives readers either the old or the new file, never half of
  each (the code is in the practical examples).

**Local versus network-attached disks.** A local NVMe SSD sits on the
server's PCIe bus: tens of microseconds per I/O and huge IOPS, but its
data lives and dies with that machine. On EC2 such **instance store**
volumes keep data across a reboot but are cryptographically erased when
the instance stops, hibernates, or terminates
([data persistence](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-store-lifetime.html)).
A **network volume** (Amazon EBS, Google Persistent Disk and Hyperdisk,
Azure Managed Disks) looks like a local NVMe or SCSI device to the guest
but every I/O crosses the data center network to a storage fleet that
replicates it within the zone. You gain persistence independent of the
server, detach and reattach, online resizing, and snapshots; you pay
with latency: AWS documents single-digit milliseconds for `gp3` and an
average under 500 microseconds for `io2` Block Express, and Discord
measured network disks at "a couple milliseconds" against half a
millisecond for directly attached disks
([Discord engineering](https://discord.com/blog/how-discord-supercharges-network-disks-for-extreme-low-latency)).
A network volume also lives in one availability zone: a server in
another zone can reach it only through a snapshot or a replica.

Sharing a block device between servers is possible (EBS Multi-Attach
attaches an `io1` or `io2` volume to up to 16 Nitro instances in one
zone, and Azure has shared disks), but AWS warns that "standard file
systems, such as XFS and EXT4, are not designed to be accessed
simultaneously by multiple servers"
([Multi-Attach](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volumes-multi.html)).
Two kernels caching the same blocks corrupt each other; you need a
cluster file system or an application that coordinates writes itself.

### Object storage underneath

An object store is a distributed key-value store for blobs. A **bucket**
is a namespace with its own policy and settings; an **object** is bytes
plus metadata (system metadata such as `Content-Type`, and user metadata
sent as `x-amz-meta-*` headers, limited to 2 KB on S3); a **key** such as
`tasks/42/report.pdf` is a flat string. Underneath, a front-end fleet
authenticates each HTTPS request, an index maps the key to its current
version and to the locations of its pieces, and storage nodes hold those
pieces, usually erasure-coded across several zones (see
[snapshots, replication, and durability](snapshots-replication-and-durability.md)).

What that design gives and takes away:

- **Whole-object writes.** A `PUT` replaces the object atomically:
  readers see the old or the new version. S3 accepts up to 5 GB in a
  single `PUT` and up to 50 TB through **multipart upload** (parts of
  5 MiB to 5 GiB, at most 10,000 parts), which also lets parts upload in
  parallel and be retried individually.
- **Strong consistency per key.** Since December 2020 a successful S3
  write is immediately visible to every read and list; Cloud Storage and
  Blob Storage behave the same way.
- **No locks, but conditional writes.** `If-None-Match: *` creates an
  object only if the key is free, and `If-Match: "<etag>"` replaces it
  only if nobody changed it since you read it; the loser gets `412
  Precondition Failed`
  ([S3 conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)).
  That is compare-and-swap, enough for leader election, write-once
  outputs, and optimistic updates of small manifests.
- **Throughput from parallelism, not from one stream.** S3 supports at
  least 3,500 writes and 11,000 reads per second per **partitioned
  prefix** and scales further by splitting busy prefixes, answering `503
  Slow Down` while it scales
  ([performance guidelines](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)).
  A single request takes roughly 100 to 200 ms to first byte, so large
  downloads use many parallel ranged `GET`s and bulk jobs use many
  connections.

**Worked example.** A nightly job re-reads 100,000 thumbnails of 40 KB
each. Fetched one at a time at 30 ms per request, that is 3,000 s (50
minutes), and almost all of it is waiting. With 64 concurrent requests
it is about 47 s, and the request rate (about 2,100 per second) is well
inside one prefix's 11,000 reads per second. The bytes (4 GB) were
never the problem; the round trips were.

### Shared file systems: NFS and SMB

A file share keeps the file system on a server and ships each file
operation to it over the network. The client kernel mounts the share
like a disk, so applications use ordinary system calls, but each
`open`, `stat`, `readdir`, `rename`, and lock becomes a remote procedure
call (RPC): `LOOKUP`, `GETATTR`, `READ`, `WRITE`, `COMMIT` in NFS
terms, identified by opaque **file handles** the server hands out.

**NFS versions.** Linux clients try NFSv4.2 first and negotiate down
([nfs(5)](https://man7.org/linux/man-pages/man5/nfs.5.html)):

| | NFSv3 | NFSv4.0 | NFSv4.1 and 4.2 |
|---|---|---|---|
| State | Stateless server | Stateful: opens, locks, leases | Adds sessions (exactly-once semantics) |
| Ports | 2049 plus rpcbind, mountd, lockd, statd | 2049 only | 2049 only |
| Locking | Separate NLM protocol with statd recovery | Built in, lease-based | Built in |
| Security | Usually `AUTH_SYS` (trusts client UIDs) | Kerberos through `sec=krb5`, `krb5i`, `krb5p` | Same |
| Extras | | Delegations, compound requests, ACLs | 4.1: parallel NFS (pNFS); 4.2: server-side copy, sparse files |

With `sec=sys` the server trusts whatever user ID the client sends, so
an NFS export is only as safe as the network that can reach port 2049;
restrict it to private subnets, and use Kerberos or the provider's
TLS mount helper where data must be protected in transit.

**Caching and close-to-open consistency.** Network round trips are
expensive, so NFS clients cache file attributes and data. The contract
is **close-to-open**: when a file is closed, the client flushes its
pending writes; when a file is opened, the client checks attributes with
the server and drops stale cached data. Between those points a reader
can see old data:

![Diagram: a sequence between client A, the NFS server, and client B. Client B opens report.csv, gets change attribute 7, and caches the version 7 data. Client A opens the file and writes; the new bytes wait in A's page cache. Client A closes the file, which sends WRITE and COMMIT, and the server now holds version 8. Client B reads again while it still has the file open and gets version 7 from its cache, which is stale. When B's attribute cache expires after 3 to 60 seconds, or B reopens the file, it sends GETATTR, sees change 8, drops its cache, and reads the new data.](nfs-close-to-open.svg)

Attribute caching defaults are 3 to 60 seconds for files and 30 to 60
seconds for directories (`acregmin`, `acregmax`, `acdirmin`,
`acdirmax`). `actimeo=N` sets all four, `noac` disables attribute
caching (and makes writes synchronous, which is slow), and
`lookupcache=none` stops the client from trusting cached directory
entries. A worker that polls a shared directory for new files can
therefore miss a file for up to a minute unless it lowers these values.

**Locking.** NFS locks are **advisory**: they stop only other programs
that also ask for the lock. NFSv3 uses the separate Network Lock Manager
protocol; NFSv4 builds locks into the protocol with **leases** that the
client must renew, so a crashed client's locks expire. On Linux,
`flock()` on NFS is emulated with byte-range (POSIX) locks. Locks over
a network are fragile in practice: SQLite's documentation warns that
locking bugs are "especially true of network filesystems and NFS in
particular" and can corrupt a database
([How to corrupt SQLite](https://www.sqlite.org/howtocorrupt.html)), and
Amazon EFS allows at most 512 locks on a single file across all clients
([EFS quotas](https://docs.aws.amazon.com/efs/latest/ug/limits.html)).

**Hard and soft mounts.** By default (`hard`) the client retries a
request forever when the server stops answering: processes block in
uninterruptible sleep (state `D`), the load average climbs, and
everything resumes when the server returns. `soft` gives up after
`retrans` retries (2 for TCP) of `timeo` (600 deciseconds, 60 s, for
TCP) and returns an I/O error, which the manual warns "can cause silent
data corruption in certain cases". Keep `hard` for anything that writes.

**Where the performance goes.** Throughput for large sequential files is
good: the Linux client moves up to 1 MiB per `READ` or `WRITE`
(`rsize`/`wsize`), and `nconnect=N` (up to 16) spreads traffic over
several TCP connections. Metadata is the trap. Each `open`, `stat`, and
`readdir` costs about one round trip (around 1 ms in the cloud), so
workloads with many small files suffer:

```text
npm ci in a project with 40,000 files, about 4 metadata operations per file
  local NVMe:    160,000 ops x ~0.02 ms  =   ~3 s of metadata time
  NFS share:     160,000 ops x ~1 ms     = ~160 s of metadata time (50x slower)
```

The same arithmetic explains slow `git status`, slow `ls -l` on a
directory with 100,000 entries, and PHP or Python apps that stat many
files per request. Keep dependencies, build output, and caches on local
disk.

**SMB.** Server Message Block is the Windows file-sharing protocol, on
TCP 445. Opportunistic locks and, from SMB 2.1, **leases** let a client
cache a file safely until the server breaks the lease; SMB 3 adds
encryption, multichannel (several connections and NICs per session), and
on Windows Server 2025 SMB over QUIC on UDP 443. Linux mounts SMB shares
with the kernel CIFS client (`mount -t cifs`), and Samba is the usual
Linux SMB server. Choose SMB for Windows clients, Active Directory
permissions, and lift-and-shift Windows apps; choose NFS for Linux
servers.

### Managed file services

| Service | Protocols | What it is | Notes |
|---|---|---|---|
| [Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/performance.html) | NFSv4.0, 4.1 | Elastic NFS for Linux, Regional or One Zone | About 1 ms reads and 2.7 ms writes; Elastic throughput recommended; no Windows, no `nconnect`, no Kerberos |
| Amazon FSx for Windows File Server | SMB | Managed Windows file server joined to Active Directory | For Windows apps and user shares |
| Amazon FSx for NetApp ONTAP | NFS, SMB, iSCSI, NVMe/TCP | Managed NetApp arrays | Multi-protocol, snapshots, clones, tiering |
| Amazon FSx for OpenZFS | NFS | Managed ZFS | Low latency, snapshots and clones |
| Amazon FSx for Lustre | Lustre client | Parallel file system for HPC and ML | Can link to an S3 bucket |
| Amazon S3 Files | NFSv4.1, 4.2 | File system view of an S3 bucket | Bucket stays authoritative; pick one primary writer path |
| [Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-planning) | SMB 3.1.1, 3.0, 2.1; NFSv4.1 | Managed shares in a storage account | A share is SMB or NFS, not both; SSD or HDD media |
| Azure NetApp Files | NFS, SMB | NetApp as a first-party Azure service | Enterprise and SAP workloads |
| [Google Filestore](https://docs.cloud.google.com/filestore/docs/service-tiers) | NFSv3, v4.1 | Managed NFS: Zonal, Regional, Multishares for GKE | Basic HDD and SSD tiers are legacy and NFSv3 only |
| Google Cloud NetApp Volumes, Google Cloud Managed Lustre, Azure Managed Lustre | NFS, SMB / Lustre | NetApp and Lustre as managed services | Enterprise and HPC |
| DigitalOcean Network File Storage | NFS | Shared storage for Droplets and DOKS | Generally available in a few regions |
| Hetzner Storage Box | SFTP, SMB, WebDAV, rsync | One storage host with RAID | Up to 10 connections; for backups and bulk files, not live app data |

In Kubernetes, a volume that several pods on different nodes must write
needs the `ReadWriteMany` access mode, which block volumes cannot
provide; the EFS, Azure Files, and Filestore CSI drivers supply it (see
[stateful workloads](../../08-devops-and-deployment/kubernetes/stateful-workloads-and-jobs.md)
for persistent volumes).

**When not to use a shared file system for application data:**

| Data | Why not on a share | Better home |
|---|---|---|
| User uploads, exports, media | Scales worse and costs more per GB than object storage | Object storage with presigned URLs |
| Sessions, rate-limit counters | Polling files is slow and racy | Redis or the database |
| SQLite or any database's files | Network locking and `fsync` semantics risk corruption | A database server on block storage, or a managed database |
| Job queues and locks built on files | Advisory locks, lease expiry, attribute caching | A queue (SQS, a Redis stream) or database row locks |
| `node_modules`, build output, caches | Thousands of metadata round trips | Local disk, rebuilt per server |
| Configuration | Changes are invisible until caches expire | Configuration management or environment variables |

A share remains the right tool when software you cannot change insists
on a POSIX directory (a CMS's uploads folder, a legacy reporting tool),
for Windows home directories, for ML training data read by many nodes,
and for HPC scratch space.

### The hybrids: buckets that look like file systems

FUSE clients (Mountpoint for Amazon S3, Cloud Storage FUSE, BlobFuse2,
s3fs-fuse, `rclone mount`) translate file calls into object requests;
Azure Blob Storage can also be mounted over NFS 3.0, and S3 Files adds a
real file system layer in front of a bucket. Cloud Storage's
[hierarchical namespace](https://docs.cloud.google.com/storage/docs/hns-overview)
adds real folders with atomic renames (enabled only at bucket creation)
for analytics and ML workloads. The translation is what decides whether
a workload fits:

![Diagram: file operations on the left and the object requests they become on the right. Map well: open and sequential read becomes many parallel ranged GETs, fast for large files; listing a directory becomes ListObjectsV2 with a prefix and delimiter, 1,000 keys per page. Work with limits: a random read after a seek becomes one ranged GET per read, so every read pays a request's latency; create, write, and close becomes a multipart upload with sequential writes only, and the object appears on close; appending means re-uploading, except on S3 Express One Zone, which supports appends. Map badly: rewriting bytes in the middle of a file means uploading the whole object again, which Mountpoint refuses; renaming a file or directory becomes CopyObject plus DeleteObject for every key, slow and not atomic; locks, chmod, and hard links have no object equivalent.](file-ops-on-object-storage.svg)

Mounted buckets suit read-heavy work on large files (ML training data,
media processing, log analysis) and jobs that write each output once.
They do not suit databases, editors that save by rename, or anything
that needs locks.

### Provider names at a glance

| Model | AWS | Azure | Google Cloud | Budget and developer clouds |
|---|---|---|---|---|
| Block | EBS (`gp3`, `io2`, `st1`, `sc1`), instance store | Managed Disks (Premium SSD v2, Ultra Disk), Elastic SAN | Hyperdisk, Persistent Disk, Local SSD | DigitalOcean Volumes, Hetzner Volumes, Akamai Block Storage |
| File | EFS, FSx family, S3 Files | Azure Files, Azure NetApp Files | Filestore, NetApp Volumes | DigitalOcean Network File Storage, Hetzner Storage Box |
| Object | S3 | Blob Storage | Cloud Storage | R2, B2, Wasabi, Spaces, Hetzner Object Storage |

The full comparison, with use cases and pricing models, is in
[storage options across providers](storage-options-across-providers.md).

## When to use and when not to use

| Need | Use | Avoid |
|---|---|---|
| A self-managed database, broker, or search index | Block storage (SSD volume or local NVMe with replication) | Network file shares, mounted buckets |
| User files, media, backups, logs, artifacts | Object storage | Instance disks, file shares |
| Many Linux servers need one POSIX directory | Managed NFS (EFS, Filestore, Azure Files NFS) | Sharing one block volume without a cluster file system |
| Windows clients and AD permissions | SMB (FSx for Windows, Azure Files) | NFS with Windows clients |
| Huge read-only datasets read as files by many nodes | Mounted bucket or Lustre | A single NFS server |
| Scratch space and caches that can be rebuilt | Local NVMe (instance store, Local SSD) | Paying for durable network volumes |

## Practical examples

### Format and mount a new data volume

```bash
# mount-data-volume.sh: format a new network volume with XFS and mount it at boot by UUID
lsblk -o NAME,SIZE,TYPE,MODEL,MOUNTPOINTS      # find the new, empty device, e.g. nvme1n1
sudo wipefs -n /dev/nvme1n1                    # -n: only report signatures; empty output = blank disk
sudo mkfs.xfs -L tf-data /dev/nvme1n1           # XFS labels are at most 12 characters
sudo mkdir -p /var/lib/mongodb
UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1)
echo "UUID=$UUID /var/lib/mongodb xfs defaults,noatime,nofail 0 2" | sudo tee -a /etc/fstab
sudo mount -a && findmnt /var/lib/mongodb      # test fstab now, not at the next reboot
```

NVMe device names can change between boots, so `/etc/fstab` uses the
file system UUID; `nofail` lets the server boot even if the volume is
missing, and `noatime` saves a metadata write on every read.

### Durable file replacement in Node.js

```js
// src/lib/durable-write.mjs: replace a file so readers see the old or the new version, never half of one
import { open, rename, unlink } from "node:fs/promises";
import { dirname, basename, join } from "node:path";
import { randomUUID } from "node:crypto";

export async function writeFileDurably(path, data) {
  const dir = dirname(path);
  const tmp = join(dir, `.${basename(path)}.${randomUUID()}.tmp`);

  const file = await open(tmp, "wx", 0o640); // same directory = same file system, so rename is atomic
  try {
    await file.writeFile(data);
    await file.sync(); // fsync: data and metadata of the temp file reach the device
  } catch (err) {
    await file.close();
    await unlink(tmp).catch(() => {});
    throw err;
  }
  await file.close();

  await rename(tmp, path); // atomic replace of the directory entry on POSIX file systems

  // fsync the directory so the rename itself survives a power cut (Linux; not possible on Windows)
  if (process.platform !== "win32") {
    const d = await open(dir, "r");
    try {
      await d.sync();
    } finally {
      await d.close();
    }
  }
}
```

Without the first `sync()` a crash can leave the new name pointing at an
empty or partial file; without the directory `sync()` the rename itself
can be lost.

### Write-once objects and compare-and-swap on S3

```js
// src/storage/conditional.mjs: write-once objects and optimistic updates on S3 (AWS SDK v3)
import { S3Client, PutObjectCommand, GetObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: process.env.AWS_REGION });
const BUCKET = process.env.UPLOADS_BUCKET; // example-taskflow-uploads

const isStatus = (err, code) => err?.$metadata?.httpStatusCode === code;

// 1. Create only if absent: the first of several workers wins, the others get 412
export async function claimExport(exportId, workerId) {
  try {
    await s3.send(new PutObjectCommand({
      Bucket: BUCKET,
      Key: `exports/${exportId}/claim.json`,
      Body: JSON.stringify({ workerId, at: new Date().toISOString() }),
      ContentType: "application/json",
      IfNoneMatch: "*",
    }));
    return true;
  } catch (err) {
    if (isStatus(err, 412) || isStatus(err, 409)) return false; // another worker claimed it
    throw err;
  }
}

// 2. Read-modify-write with the ETag as a version check (compare-and-swap)
export async function addToManifest(taskId, entry, attempts = 5) {
  const Key = `tasks/${taskId}/manifest.json`;
  for (let i = 0; i < attempts; i++) {
    const res = await s3.send(new GetObjectCommand({ Bucket: BUCKET, Key }));
    const manifest = JSON.parse(await res.Body.transformToString());
    manifest.files.push(entry);
    try {
      await s3.send(new PutObjectCommand({
        Bucket: BUCKET,
        Key,
        Body: JSON.stringify(manifest),
        ContentType: "application/json",
        IfMatch: res.ETag, // 412 if anyone replaced the object after our GET
      }));
      return manifest;
    } catch (err) {
      if (!isStatus(err, 412) && !isStatus(err, 409)) throw err;
      // lost the race: read the newer version and try again
    }
  }
  throw new Error(`${Key} is too contended`);
}
```

S3 can also return `409 Conflict` when a concurrent delete wins, so both
codes mean "someone else got there first". This pattern suits small,
rarely contended objects; a hot counter belongs in a database.

### An NFS export and a client mount

```bash
# On the NFS server (Ubuntu): export /srv/shared to the private subnet only
sudo apt-get install -y nfs-kernel-server
echo "/srv/shared 10.0.1.0/24(rw,sync,no_subtree_check,root_squash)" | sudo tee -a /etc/exports
sudo exportfs -ra && sudo exportfs -v
```

```bash
# /etc/fstab line on each client: NFS 4.2, hard mount, 1 MiB transfers, mount on first access
10.0.1.20:/srv/shared  /mnt/shared  nfs4  nfsvers=4.2,hard,timeo=600,retrans=2,rsize=1048576,wsize=1048576,noatime,_netdev,nofail,x-systemd.automount  0 0
```

`sync` makes the server commit writes before replying, `root_squash`
maps a client's root to an unprivileged user, and the firewall should
allow TCP 2049 from `10.0.1.0/24` only. On a client, `nfsstat -m` shows
the options actually negotiated, and `mountstats` shows per-operation
round-trip times.

### A shared ReadWriteMany volume on EFS for Kubernetes

```yaml
# k8s/efs-shared.yaml: dynamic EFS access points through the EFS CSI driver
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: efs-shared
provisioner: efs.csi.aws.com
parameters:
  provisioningMode: efs-ap
  fileSystemId: fs-0123456789abcdef0
  directoryPerms: "700"
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: report-templates
spec:
  accessModes: ["ReadWriteMany"]
  storageClassName: efs-shared
  resources:
    requests:
      storage: 5Gi   # required by Kubernetes; EFS itself is elastic
```

Each claim gets its own EFS access point and directory, and pods on any
node can mount it read-write at once.

## Best practices

- Choose the model per kind of data: object storage for files, block
  storage for databases, a file share only when software requires one.
- Keep servers disposable: nothing on an instance disk that cannot be
  rebuilt from an image, a bucket, or a database.
- Call `fsync` (or use a database) for anything that must survive a
  crash, and replace files by write, `fsync`, and rename.
- Mount network volumes by UUID with `nofail`, and test `/etc/fstab`
  with `mount -a` before rebooting.
- Use conditional writes instead of home-made locks on object storage,
  and spread hot keys across prefixes.
- Mount NFS `hard`, restrict exports to private networks, and tune
  attribute caching only where freshness matters.
- Keep dependencies, build output, and caches off network file systems,
  and check a bucket mounter's documented semantics before relying on
  renames, appends, or locks.

## In production

- **Uploaded files return 404 after a deploy.**
  *Detect:* database rows point at paths under `/srv/app/uploads` that
  no longer exist on the new instances. *Cause:* uploads were written to
  the local disk of instances that were replaced. *Fix:* store uploads
  in object storage and keep only the key in the database.
- **A database on a new volume is slow for the first hours.**
  *Detect:* high read latency right after a restore, then normal.
  *Cause:* a volume created from a snapshot loads blocks lazily on
  first access. *Fix:* initialize it (see
  [snapshots, replication, and durability](snapshots-replication-and-durability.md))
  or use a provisioned initialization rate.
- **Every server hangs and the load average reaches 200.**
  *Detect:* processes in state `D`, `dmesg` shows `nfs: server ... not
  responding, still trying`. *Cause:* the NFS server or its network
  path is down and clients use `hard` mounts. *Fix:* restore the server;
  long term, remove the share from the request path so one file server
  cannot stall every web server.
- **Workers miss new files in a shared directory for up to a minute.**
  *Detect:* a file is visible on the writer but not on another client.
  *Cause:* directory attribute caching (`acdirmin` 30 s, `acdirmax`
  60 s). *Fix:* signal new work through a queue, not by polling a
  directory.
- **A batch job against S3 fails with `503 Slow Down`.**
  *Detect:* error rate climbs with concurrency, on one key prefix.
  *Cause:* the prefix is above its current request-rate partition.
  *Fix:* retry with exponential backoff (the SDKs do this), ramp up
  gradually, and spread keys across more prefixes.

## Important terminology

- **Block device:** a device addressed by block number, such as a disk
  or volume.
- **Inode:** a file system record of one file's metadata and extents.
- **Page cache:** RAM the kernel uses to cache file data and buffer
  writes.
- **fsync:** the system call that waits until a file's data is durable.
- **Instance store / Local SSD:** disks physically attached to the host,
  erased when the instance stops.
- **Network volume:** a block device served over the data center
  network and replicated within a zone.
- **Bucket, key, object:** a namespace, a flat name, and the bytes plus
  metadata stored under it.
- **ETag:** an identifier of an object version's content, used for
  caching and conditional requests.
- **Partitioned prefix:** a key prefix that S3 has given its own request
  capacity.
- **Close-to-open consistency:** NFS's guarantee that a reader sees
  data written before the writer closed, once the reader opens.
- **Lease:** a time-limited right (a lock, a cached view) that the holder
  must renew.
- **Advisory lock:** a lock honored only by programs that also ask for
  it.
- **FUSE:** a Linux interface that lets a user-space program implement a
  file system, used by bucket mounters.

## Common mistakes and misconceptions

- Treating a bucket as a folder: "renaming a directory" copies every
  object, and nothing can be edited in place.
- Assuming `write()` means the data is on disk; only `fsync` does.
- Attaching one block volume to two servers with ext4 or XFS.
- Putting SQLite, a queue, or session files on an NFS share.
- Expecting another NFS client to see a change immediately.
- Using `soft` NFS mounts to avoid hangs, and getting silent corruption
  instead.
- Believing object storage is slow: it is high-latency per request but
  scales to enormous aggregate throughput with parallelism.

## Revision questions

1. Describe the path of a `write()` call to a block device, to an NFS
   share, and to an object store. Where is the data when the call
   returns in each case?
2. Why does replacing a file by write, `fsync`, and `rename` protect
   readers and crash recovery, and why is the directory `fsync` needed?
3. What does close-to-open consistency guarantee, and what does it not
   guarantee? How do `actimeo` and `noac` change it?
4. Why can two servers not share one EBS volume formatted with XFS, and
   what would make shared access safe?
5. How do `If-None-Match: *` and `If-Match` turn S3 into a
   compare-and-swap store? Give one use for each.
6. A job downloads 200,000 objects of 50 KB at 40 ms per request. How
   long does it take with 1, 50, and 200 concurrent requests, and is any
   of them near one prefix's 11,000 reads per second? (Answer: 8,000 s,
   160 s at 1,250 requests per second, and 40 s at 5,000 per second;
   all are below the limit.)
7. List four kinds of application data that should not live on a shared
   file system, and the better home for each.
8. When is a mounted bucket a good fit, and which file operations break
   on it?

## Further learning

- [Linux nfs(5) manual page](https://man7.org/linux/man-pages/man5/nfs.5.html)
- [Amazon S3: Best practices design patterns for performance](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [Amazon S3: Conditional writes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
- [Amazon EFS performance specifications](https://docs.aws.amazon.com/efs/latest/ug/performance.html)
- [Azure Files: plan a deployment](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-planning)
- [Mountpoint for Amazon S3 file system behavior](https://github.com/awslabs/mountpoint-s3/blob/main/doc/SEMANTICS.md)
- Next: [disks, raid, and iops](disks-raid-and-iops.md). Back to the [storage overview](../storage.md).
