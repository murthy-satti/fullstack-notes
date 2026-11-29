# Storage Cheat Sheet

Quick revision of the storage lessons, for the day before an interview
or a task that touches disks, shares, or buckets.

## Key commands

| Command | What it does |
|---|---|
| `lsblk -o NAME,SIZE,TYPE,ROTA,MODEL,MOUNTPOINTS` | Lists disks and partitions; `ROTA=1` is a spinning disk |
| `findmnt -t ext4,xfs,nfs4,cifs` | Shows local and network file systems in use |
| `iostat -xz 1` | Per-device IOPS, throughput, `r_await`, `w_await`, `aqu-sz` |
| `sudo mkfs.xfs -L tf-data /dev/nvme1n1` | Formats a new volume (labels: at most 12 characters) |
| `sudo xfs_growfs /var/lib/mongodb` | Grows XFS after enlarging the volume (`growpart` first if partitioned) |
| `sudo fio job.fio` | Benchmarks with `direct=1`, realistic block size and queue depth |
| `cat /proc/mdstat`, `sudo mdadm --detail /dev/md0` | RAID resync progress and array health |
| `nfsstat -m`, `mountstats` | NFS options actually negotiated, per-operation round trips |
| `sudo fsfreeze --freeze /mnt/data` | Pauses writes for an application-consistent snapshot |
| `aws ec2 modify-volume --volume-type gp3 --iops 3000 --throughput 125` | Migrates a volume online (up to 4 changes per 24 hours) |
| `aws ec2 create-snapshots --instance-specification InstanceId=<id>,ExcludeBootVolume=true` | Crash-consistent snapshot of all data volumes at once |
| `aws ec2 create-volume --snapshot-id <snap> --volume-initialization-rate 300` | Restore that loads blocks at a fixed rate |
| `rclone copy src:bucket dst:bucket --checksum` | Copies objects between S3-compatible providers |

## Key configuration

```bash
# /etc/fstab: a data volume by UUID, and an NFS 4.2 share mounted hard with 1 MiB transfers
UUID=<uuid>  /var/lib/mongodb  xfs  defaults,noatime,nofail  0 2
10.0.1.20:/srv/shared  /mnt/shared  nfs4  nfsvers=4.2,hard,timeo=600,retrans=2,rsize=1048576,wsize=1048576,noatime,_netdev,nofail,x-systemd.automount  0 0
```

```js
// Durable replace: write temp, fsync, rename, fsync the directory
await file.writeFile(data); await file.sync(); await file.close();
await rename(tmp, path); // then open(dir) and sync() on Linux
```

```js
// S3 compare-and-swap: create only if absent, or replace only if unchanged
new PutObjectCommand({ Bucket, Key, Body, IfNoneMatch: "*" });     // 412 if the key exists
new PutObjectCommand({ Bucket, Key, Body, IfMatch: res.ETag });    // 412 if someone wrote since your GET
```

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| A database or broker you run yourself | SSD block volume (`gp3`, Premium SSD v2, Hyperdisk Balanced) | In-place updates, low latency |
| Consistent sub-millisecond latency | `io2` Block Express, Ultra Disk, Hyperdisk Extreme | Better tail latency |
| User files, media, backups, logs | Object storage (+ CDN for public files) | Scales without limits, any client can read |
| A shared POSIX directory for Linux | EFS, Filestore, Azure Files NFS | Managed NFS |
| Windows shares with AD permissions | FSx for Windows, Azure Files SMB | SMB 3 with ACLs |
| Caches and scratch | Local NVMe | Fastest, erased on stop |
| Beyond one volume's maximum | RAID 0 across cloud volumes | Adds IOPS and throughput |
| Owned servers with several disks | RAID 10 (databases), RAID 6 or RAIDZ2 (bulk) | No RAID 5 on large disks |
| Heavy public downloads | R2, B2 with a partner CDN, a flat-rate CDN plan | Egress is the bill |
| Data kept for years | Archive tiers | Cheapest storage, slow and costly reads |

## Numbers and defaults to remember

- Throughput = IOPS x I/O size; queue depth = IOPS x latency.
- 7,200 rpm HDD: about 79 random IOPS (8.5 ms seek + 4.17 ms half
  rotation). SATA: one queue of 32; NVMe: up to 65,535 queues.
- RAID write penalty: 1 (0), 2 (1, 10), 4 (5), 6 (6).
- `gp3`: 3,000 IOPS and 125 MiB/s included; up to 80,000 IOPS and
  2,000 MiB/s; 1 GiB to 64 TiB. `gp2`: 3 IOPS per GiB, burst to 3,000
  on 5.4 million credits. `io2` Block Express: 256,000 IOPS, 4,000 MiB/s,
  99.999% durability.
- Azure Premium SSD v2: 3,000 IOPS and 125 MB/s included, up to 80,000
  and 2,000 MB/s. Hyperdisk Balanced: 3,000 IOPS and 140 MiB/s included,
  up to 160,000 and 2,400 MiB/s.
- EBS counts SSD I/O up to 256 KiB as one operation, HDD up to 1 MiB.
- Instance store survives a reboot, not a stop.
- S3: 3,500 writes and 11,000 reads per second per partitioned prefix;
  about 100 to 200 ms to first byte; 5 GB per `PUT`, 50 TB per object,
  parts of 5 MiB to 5 GiB, 10,000 parts; 2 KB of user metadata.
- NFS defaults: `hard`, `timeo=600` (60 s), `retrans=2`, attribute cache
  3 to 60 s (files) and 30 to 60 s (directories), `nconnect` up to 16.
  EFS: NFS 4.0 and 4.1 only, no `nconnect`, 512 locks per file.
- Durability: S3 and Cloud Storage 11 nines; Azure LRS 11, ZRS 12, GRS
  and GZRS 16; `gp3` AFR up to 0.2%. 11 nines = one object per 10,000
  years among 10 million.
- Replication: S3 RTC 99.9% within 15 minutes; Cloud Storage turbo
  15 minutes; light in fiber about 200 km per ms.
- Erasure coding overhead (k + m) / k: 6 + 3 = 1.5x, 17 + 3 = 1.18x,
  against 3x for three replicas.

## Top mistakes

- **Uploads on instance disks.** Lost with the server; use object
  storage.
- **Two servers on one ext4 or XFS volume.** Corruption; use a cluster
  file system or a file share.
- **SQLite, queues, or `node_modules` on NFS.** Broken locks and slow
  metadata; use a database, a queue, and local disk.
- **Buying IOPS a single thread cannot use.** Raise concurrency or buy
  less.
- **Staying on `gp2`.** Burst credits run out; migrate to `gp3`.
- **RAID 5 on large disks, or RAID 1/5 on cloud volumes.** Rebuild risk,
  wasted IOPS.
- **Snapshotting data and journal volumes separately.** Use
  multi-volume snapshots or freeze.
- **Calling replication a backup.** It copies deletions instantly.
- **Choosing a provider on storage price alone.** Egress decides most
  bills.

## Where to go deeper

- [Block, file, and object storage](block-file-and-object-storage.md)
- [Disks, RAID, and IOPS](disks-raid-and-iops.md)
- [Snapshots, replication, and durability](snapshots-replication-and-durability.md)
- [Storage options across providers](storage-options-across-providers.md)
- [Storage interview questions and answers](interview-questions-and-answers.md)

Back to the [storage overview](../storage.md).
