# Snapshots, Replication, and Durability

Three mechanisms keep stored data from disappearing. A **snapshot** is a
point-in-time image of a volume or file system, cheap to take because it
shares unchanged blocks. **Replication** keeps more copies up to date,
synchronously or asynchronously, so a failed disk, server, zone, or
region does not lose data. **Erasure coding** splits data into pieces
plus parity, so a storage service can lose several disks and still
rebuild everything at a fraction of the cost of full copies. Together
they produce the durability numbers that providers publish, such as
"eleven nines".

This lesson explains how each mechanism works, what makes a snapshot
consistent enough to restore, what synchronous replication costs in
latency, how erasure coding and repair speed drive durability, and how
to read durability and availability figures. Backup strategy (3-2-1,
retention, immutability), RPO and RTO, and restore testing are covered
in the DevOps section's
[backups subject](../../08-devops-and-deployment/backups/backup-fundamentals-and-strategies.md);
this page explains the storage mechanisms those strategies are built
from.

## Why it matters

Each mechanism protects against some failures and is useless against
others. Replication survives a dead disk or a lost zone, and copies a
`DROP TABLE` to every replica within milliseconds. A snapshot rolls a
volume back in minutes, but if it is taken while a database is halfway
through a write, or of only one of two volumes, it may not restore at
all. A provider's eleven nines describe hardware failures inside its
storage system, not a deleted bucket or a ransomware attack.

Developers meet these mechanisms in everyday decisions: whether a
self-managed MongoDB needs snapshots if it already has a replica set,
why a database restored from a snapshot is slow for an hour, why
cross-region replication has a recovery point of minutes rather than
zero, and why "three copies" is not automatically safer than an erasure
code. Getting them wrong shows up only on the worst day.

## Real-world usage

- **Backblaze Vaults.** Backblaze's
  [Vault architecture](https://www.backblaze.com/blog/vault-cloud-storage-architecture/)
  stores each file as 20 shards, "17 data shards and three parity
  shards", across 20 storage pods using Reed-Solomon coding, so a file
  survives the loss of any three pods at an overhead of 20/17 = 1.18x.
- **Hadoop HDFS.** The
  [HDFS erasure coding guide](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html)
  notes that the default 3x replication "has 200% overhead in storage
  space", while typical erasure coding setups keep overhead "no more than
  50%"; its default policy is `RS-6-3-1024k` (6 data and 3 parity
  blocks).
- **Microsoft Azure Storage.** The USENIX ATC 2012 paper
  [Erasure Coding in Windows Azure Storage](https://www.usenix.org/conference/atc12/technical-sessions/presentation/huang)
  introduced Local Reconstruction Codes, which reduce "the number of
  erasure coding fragments that need to be read" during repair while
  keeping storage overhead low: repair cost, not only overhead, shapes
  real designs.
- **Cloudflare R2.** The
  [R2 durability page](https://developers.cloudflare.com/r2/reference/durability/)
  says R2 confirms a write only after the data has been persisted to
  disk, without relying on asynchronous replication for durability, and
  explains eleven nines as losing about one object every 10,000 years
  among 10 million.
- **MongoDB.** MongoDB's
  [file system snapshot guide](https://www.mongodb.com/docs/manual/tutorial/backup-with-filesystem-snapshots/)
  requires the database to be locked during the snapshot when its data
  files and journal sit on separate volumes, because a crash-consistent
  image is valid only if both are captured at the same instant.

**Popular tools and providers:** Amazon EBS snapshots, Amazon Data
Lifecycle Manager, AWS Backup, Azure disk snapshots and Azure Backup,
Google Cloud standard, archive, and instant snapshots, LVM, ZFS, Btrfs,
Kubernetes CSI volume snapshots, S3 Replication, Azure geo-redundant
storage, and Cloud Storage dual-region buckets.

## How it works

### Snapshot mechanics: copy-on-write and redirect-on-write

A snapshot freezes the block map of a volume at one instant and then
shares every unchanged block between the live volume and the snapshot.
Two designs handle the next write:

- **Copy-on-write (CoW):** before a block is overwritten for the first
  time after the snapshot, the old contents are copied to a snapshot
  area, then the new data replaces them in place. Classic LVM snapshots
  work this way: every first write costs an extra read and write, and
  if the snapshot area fills up, the snapshot becomes invalid.
- **Redirect-on-write (RoW):** new data goes to a fresh location and
  the live volume's map points there; the snapshot simply keeps the old
  pointers. ZFS, Btrfs, thin-provisioned LVM, and most storage arrays
  work this way, so snapshots are nearly free to take and keep, and
  space grows only with change.

Either way, a snapshot on the same disks as the data shares their fate:
a failed array or a deleted pool takes the snapshots with it. A snapshot
protects against change, not against the loss of the storage system.

### Cloud snapshots: incremental copies in object storage

Cloud block snapshots go one step further and copy blocks off the
volume into the provider's regional object storage. On EBS the first
snapshot copies every written block, and each later snapshot copies only
blocks changed since the previous one
([how EBS snapshots work](https://docs.aws.amazon.com/ebs/latest/userguide/how_snapshots_work.html)):

![Diagram: a volume of eight blocks at three points in time. In state 1, blocks a1 to a5 are written; snapshot A, the first, is a full copy storing those five blocks. In state 2, blocks 2 and 3 are overwritten with b2 and b3; snapshot B stores only b2 and b3 and references a1, a4, and a5 in A. In state 3, block 6 is written as c6; snapshot C stores only c6 and references everything else, so the three snapshots store 8 blocks instead of 16. Deleting snapshot A frees only a2 and a3, because B and C still reference a1, a4, and a5. Restoring snapshot C makes a usable volume in seconds, but each block is fetched from object storage on first read, so the volume should be initialized before production traffic.](incremental-snapshots.svg)

Consequences worth knowing:

- **Size follows written data and change rate, not volume size.** AWS's
  own example: a 200 GiB volume holding 50 GiB gives a 50 GiB first
  snapshot; changing 20 GiB and adding 10 GiB makes the next one 30 GiB.
- **Deleting a snapshot never breaks the others.** Blocks still
  referenced by a later snapshot are kept, so you can delete any
  snapshot in the chain; only the blocks unique to it are freed.
- **Snapshots are regional.** They outlive the volume, its zone's
  failure, and the instance, and you restore them into any zone of the
  region, or copy them to another region or account (which is what turns
  them into backups).
- **Restores load lazily.** A volume created from a snapshot is usable
  at once, but each block is pulled from object storage on first access,
  so a database's first queries can be many times slower. Options: read
  every block once (`fio` or `dd`), enable fast snapshot restore on the
  snapshot, or request a **provisioned initialization rate** between 100
  and 300 MiB/s
  ([initialize volumes](https://docs.aws.amazon.com/ebs/latest/userguide/initalize-volume.html)).
  At 300 MiB/s, a snapshot holding 500 GiB of data initializes in
  500 x 1,024 / 300 = 1,707 s, about 28 minutes.

Azure managed disks offer full and incremental snapshots billed by the
data they hold, and Google Cloud offers standard snapshots (incremental,
stored regionally or multi-regionally), archive snapshots for long
retention, and instant snapshots that stay with the disk for restores in
minutes. Kubernetes exposes all of them through CSI `VolumeSnapshot`
objects.

### Consistency: crash-consistent and application-consistent

A snapshot of a running system captures whatever was on the volume at
that instant: pages still in the page cache, or in the database's own
buffers, are missing.

- **Crash-consistent** means the image looks like the server lost power
  at that moment. Journaling file systems and databases with a write-ahead
  log (WAL) are designed to recover from exactly that, so a single
  volume holding both data files and the WAL can be restored safely. The
  [PostgreSQL manual](https://www.postgresql.org/docs/current/backup-file.html)
  says a "frozen snapshot" of the data directory works while the server
  runs, because on start it "will replay the WAL log", and warns that
  data spread across several file systems may not be snapshotted at
  exactly the same instant.
- **Several volumes** (data and journal on different disks, or a RAID 0
  stripe) must be captured at the same instant. EBS multi-volume
  snapshots do this for all volumes of an instance with one call.
- **Application-consistent** means the application flushed and paused
  writes first: `fsfreeze` on Linux, `db.fsyncLock()` in MongoDB, Volume
  Shadow Copy Service (VSS) on Windows, or the provider's agent doing the
  same. It costs a few seconds of blocked writes and gives an image that
  starts without recovery.

Cloud volume snapshots are crash-consistent unless you add one of these
steps. For databases, logical dumps and point-in-time recovery from a
WAL or oplog are covered in
[database backups and point-in-time recovery](../../08-devops-and-deployment/backups/database-backups-and-point-in-time-recovery.md).

### Replication: synchronous and asynchronous

Replication keeps another copy current. The difference that matters is
**when the write is acknowledged**:

![Diagram: two sequences. Synchronous replication across zones: the client writes to the primary in zone A, the primary replicates to the replica in zone B, the replica confirms it stored the write, and only then does the primary acknowledge the client; every commit waits one zone round trip of about 1 to 2 ms, and if the primary is lost the replica holds every acknowledged write, so the RPO is zero. Asynchronous replication across regions: the client writes to the primary in region 1, which acknowledges at once and ships the write to the replica in region 2 later; writes are as fast as a single copy but the replica trails by seconds to minutes, and if region 1 is lost before shipping, those acknowledged writes are gone, so the RPO equals the replication lag. Light in fiber covers about 200 km per millisecond, so 1,000 km adds at least 10 ms to every synchronous round trip.](sync-vs-async-replication.svg)

Synchronous replication is the norm over short distances and
asynchronous over long ones, because every synchronous write pays the
round trip:

| Scope | Typical mode | Examples |
|---|---|---|
| Within a zone | Synchronous | EBS, Persistent Disk, Managed Disks (copies on several servers); Azure LRS (three copies) |
| Across zones | Synchronous | S3 Standard; Azure ZRS ("returns successfully only after the data is written to all replicas"); Regional Persistent Disk and Hyperdisk Balanced High Availability (two zones) |
| Across regions | Asynchronous | S3 Cross-Region Replication (with Replication Time Control, 99.9% of objects within 15 minutes); Azure GRS and GZRS (Geo priority replication targets an RPO of 15 minutes or less for block blobs); Cloud Storage dual-region (default: 99.9% of new objects within an hour, 100% within 12 hours; turbo replication: 15 minutes) |
| Databases | Configurable | MongoDB write concern `majority`; PostgreSQL `synchronous_commit` with synchronous standbys |

Sources: [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy),
[S3 Replication Time Control](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication-time-control.html),
[Cloud Storage availability and durability](https://docs.cloud.google.com/storage/docs/availability-durability).

Many systems use **quorums**: a write succeeds when a majority of copies
confirm it, so a minority can be slow or lost without blocking writes or
losing acknowledged data. MongoDB's `w: "majority"` with three members
is a quorum of two (see
[MongoDB replication](../../04-databases/mongodb/replication.md)).

Replication's limit is the same everywhere: it faithfully copies
deletions, corrupting writes, and ransomware. Versioning, soft delete,
Object Lock, and backups in another account cover that, as described in
[backup and archive storage](../../08-devops-and-deployment/hosting-and-platforms/backup-and-archive-storage.md).

### Erasure coding

Keeping three full copies costs 3x the storage. An **erasure code**
splits data into *k* data shards, computes *m* parity shards, and can
rebuild the original from **any** *k* of the *k + m* shards:

![Diagram: a 4 MB object goes through an encoder that produces four 1 MB data shards, D1 to D4, and two 1 MB parity shards, P1 and P2. The six shards sit on six nodes in three zones: D1 and D2 in zone A, D3 and P1 in zone B, D4 and P2 in zone C. Zone C is lost, taking D4 and P2, and the remaining D1, D2, D3, and P1 rebuild the object. A comparison shows three full replicas storing 12 MB, three times the object, surviving two lost copies and repaired by copying one replica, while the 4 plus 2 code stores 6 MB, 1.5 times, survives any two lost shards, and needs four shards read and computed for a repair.](erasure-coding-shards.svg)

| Scheme | Storage overhead | Pieces that can be lost | Repair reads |
|---|---|---|---|
| 3 replicas | 3.00x | 2 | 1 copy |
| Reed-Solomon 4 + 2 | 1.50x | 2 | 4 shards |
| Reed-Solomon 6 + 3 (HDFS default) | 1.50x | 3 | 6 shards |
| Reed-Solomon 10 + 4 | 1.40x | 4 | 10 shards |
| Reed-Solomon 17 + 3 (Backblaze Vault) | 1.18x | 3 | 17 shards |

The price is repair work (reading *k* shards and computing) and more
nodes touched per read, which is why object stores use erasure coding
while latency-sensitive block storage mostly uses replication. Placement
matters as much as the code: 4 + 2 spread over three zones with two
shards each survives the loss of a whole zone.

### Durability and availability

- **Durability** is the probability that stored data is not lost over a
  year: Amazon S3 and Cloud Storage are designed for 99.999999999%
  (eleven nines); Azure states at least eleven nines for LRS, twelve for
  ZRS, and sixteen for GRS and GZRS.
- **Availability** is the share of time requests succeed. Azure lists at
  least 99.9% for reads on LRS, and 99.99% for read-access geo-redundant
  storage. Availability SLAs are contracts with service credits;
  durability figures are design targets.

Block volumes publish durability as an **annual failure rate**: AWS
designs `gp3` for 99.8 to 99.9% durability, "a maximum of two volume
failures per 1,000 running volumes" a year, and `io2` Block Express for
99.999%. A fleet of 500 `gp3` volumes should therefore expect to lose
about one volume a year: the reason volumes need snapshots even though
they are replicated.

**Where the nines come from.** Data is lost only if enough pieces fail
before the first failure is repaired. The calculator in the practical
examples models independent disk failures at Backblaze's 2025 rate of
1.36% a year:

```text
scheme                     overhead   repair 24 h  nines   repair 2 h  nines
2 replicas                    2.00x       1.0e-06    6.0      8.6e-08    7.1
3 replicas                    3.00x       5.8e-11   10.2      4.0e-13   12.4
RS 6+3 (HDFS default)         1.50x       3.6e-13   12.4      2.1e-16   15.7
RS 17+3 (Backblaze Vault)     1.18x       1.4e-11   10.9      8.1e-15   14.1
```

Three lessons: **repair speed** is worth several nines (detect failures
fast and rebuild in parallel from many disks); an erasure code can beat
three replicas at half the storage; and the model's assumption of
independent failures is the weak point. Real losses come from
correlated events (a batch of bad drives, a power or cooling failure, a
software bug that corrupts every copy), which is why providers spread
pieces across zones and why their published nines include large safety
margins.

**Silent corruption.** Disks, memory, and networks occasionally flip
bits without reporting an error. Storage systems detect it with
**checksums** on every block and repair it from redundancy: Azure
Storage verifies stored data with CRCs, ZFS checksums every block and
fixes errors during scrubs, and since January 2025 the AWS SDKs
(JavaScript from version 3.729.0) send a CRC checksum with every S3
upload by default, so corruption in transit is caught before it is
stored.

## When to use and when not to use

| Threat | Protected by | Not protected by |
|---|---|---|
| One disk or server fails | Replication within a zone, RAID, erasure coding | Nothing extra needed on cloud volumes and buckets |
| A zone is lost | Zone-redundant storage, cross-zone database replicas, snapshots (regional) | Single-zone volumes, One Zone storage classes |
| A region is lost | Cross-region replication, snapshot and backup copies in another region | Anything stored in one region only |
| `DELETE` or a bad migration | Snapshots, versioning, point-in-time recovery, backups | Replication (copies the mistake) |
| Ransomware or a stolen admin credential | Immutable backups in another account (Object Lock, vault lock) | Snapshots the attacker can delete |
| Silent corruption | Checksums, scrubbing, verified restores | Replicas that copy corrupt data |
| A quick rollback before a risky change | A snapshot right before it | Waiting for the nightly backup |

## Practical examples

### An application-consistent snapshot of a self-managed database volume

```bash
#!/usr/bin/env bash
# /usr/local/sbin/snapshot-mongodb-volume: freeze the data file system, snapshot it, thaw it
# Data files and journal are on one volume mounted at /var/lib/mongodb.
set -euo pipefail

VOLUME_ID="vol-0123456789abcdef0"
MOUNT=/var/lib/mongodb

sync
fsfreeze --freeze "$MOUNT"                    # block new writes and flush the file system
trap 'fsfreeze --unfreeze "$MOUNT"' EXIT      # always thaw, even if the AWS call fails

# The snapshot's point in time is fixed when the API call returns; the copy continues in the background
SNAP_ID=$(aws ec2 create-snapshot --volume-id "$VOLUME_ID" \
  --description "taskflow mongodb $(date -u +%FT%TZ)" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=app,Value=taskflow},{Key=role,Value=mongodb}]' \
  --query SnapshotId --output text)

fsfreeze --unfreeze "$MOUNT"
trap - EXIT
echo "started $SNAP_ID"
aws ec2 wait snapshot-completed --snapshot-ids "$SNAP_ID"
echo "completed $SNAP_ID"
```

Writes are blocked only for the second or two that `create-snapshot`
takes; the data copy runs afterwards. Run it on a secondary member of
the replica set so the primary is never frozen. For an instance with
several data volumes, replace the single call with a multi-volume,
crash-consistent snapshot:

```bash
# All data volumes of one instance captured at the same instant (boot volume excluded)
aws ec2 create-snapshots \
  --instance-specification InstanceId=i-0123456789abcdef0,ExcludeBootVolume=true \
  --description "taskflow db $(date -u +%F)" --copy-tags-from-source volume
```

### Scheduled snapshots with cross-region copies (Terraform)

```hcl
# snapshots.tf: daily snapshots of volumes tagged Snapshot=daily, kept 14 days, copied to another region for 30 days
resource "aws_iam_role" "dlm" {
  name = "taskflow-dlm"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "dlm.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy_attachment" "dlm" {
  role       = aws_iam_role.dlm.name
  policy_arn = "arn:aws:iam::aws:policy/service-role/AWSDataLifecycleManagerServiceRole"
}

resource "aws_dlm_lifecycle_policy" "daily" {
  description        = "taskflow daily volume snapshots"
  execution_role_arn = aws_iam_role.dlm.arn
  state              = "ENABLED"

  policy_details {
    resource_types = ["VOLUME"]
    target_tags    = { Snapshot = "daily" }

    schedule {
      name      = "daily-14d"
      copy_tags = true

      create_rule {
        interval      = 24
        interval_unit = "HOURS"
        times         = ["03:00"]
      }

      retain_rule {
        count = 14
      }

      cross_region_copy_rule {
        target    = "us-west-2"
        encrypted = true
        copy_tags = true
        retain_rule {
          interval      = 30
          interval_unit = "DAYS"
        }
      }
    }
  }
}
```

Copies in another region survive a regional outage; copies into a
separate backup account (AWS Backup with a vault lock) also survive a
compromised production account.

### Restore drill: a new volume from a snapshot, initialized at a fixed rate

```bash
# Create a gp3 volume from the latest snapshot; blocks load at 300 MiB/s instead of on first read
aws ec2 create-volume --availability-zone us-east-1b --volume-type gp3 \
  --snapshot-id snap-0123456789abcdef0 --volume-initialization-rate 300
aws ec2 attach-volume --volume-id vol-0fedcba9876543210 \
  --instance-id i-0abcdef1234567890 --device /dev/sdf

# On the restore host: mount read-only and check the data before trusting it
sudo mkdir -p /mnt/restore
sudo mount -o ro,nouuid /dev/nvme1n1 /mnt/restore      # nouuid: XFS refuses a duplicate UUID otherwise
ls -la /mnt/restore && df -h /mnt/restore
```

### LVM and ZFS snapshots on your own servers

```bash
# LVM: a classic copy-on-write snapshot with 20 GiB for changed blocks, backed up, then removed
sudo lvcreate --snapshot --size 20G --name data-snap /dev/vg0/data
sudo mount -o ro,nouuid /dev/vg0/data-snap /mnt/snap
sudo restic -r sftp:backup@backup.example.com:/srv/restic backup /mnt/snap
sudo umount /mnt/snap && sudo lvremove -y /dev/vg0/data-snap
sudo lvs                                   # Data% of a snapshot near 100% means it is about to become invalid

# ZFS: an instant snapshot, then an incremental send to another server
sudo zfs snapshot tank/db@2026-11-28
sudo zfs send -i tank/db@2026-11-27 tank/db@2026-11-28 | ssh backup.example.com sudo zfs receive -F backup/db
```

### The durability calculator

```python
# durability.py: why repair speed and spreading data matter more than the number of copies
import math

HOURS_PER_YEAR = 8760


def annual_loss(total_pieces, tolerated, afr, repair_hours):
    """Approximate yearly chance of losing a group of pieces (replicas or erasure-coded shards).

    Model: disks fail independently at a constant rate. Data is lost when, after one failure,
    `tolerated` more of the remaining pieces fail before the first one has been repaired.
    """
    rate = -math.log(1 - afr) / HOURS_PER_YEAR           # failures per disk-hour
    first_failures_per_year = total_pieces * rate * HOURS_PER_YEAR
    p_one = 1 - math.exp(-rate * repair_hours)            # one given disk fails within the window
    others = total_pieces - 1
    p_enough = sum(math.comb(others, k) * p_one**k * (1 - p_one)**(others - k)
                   for k in range(tolerated, others + 1))
    return first_failures_per_year * p_enough


def nines(p):
    return -math.log10(p)


if __name__ == "__main__":
    afr = 0.0136  # Backblaze's 2025 fleet-wide annualized failure rate
    schemes = [  # name, pieces, failures tolerated, storage overhead
        ("2 replicas", 2, 1, 2.0),
        ("3 replicas", 3, 2, 3.0),
        ("RS 6+3 (HDFS default)", 9, 3, 9 / 6),
        ("RS 17+3 (Backblaze Vault)", 20, 3, 20 / 17),
    ]
    print(f"Disk AFR {afr:.2%}; independent failures only\n")
    print(f"{'scheme':<26}{'overhead':>9}{'repair 24 h':>14}{'nines':>7}{'repair 2 h':>13}{'nines':>7}")
    for name, pieces, tol, overhead in schemes:
        slow = annual_loss(pieces, tol, afr, 24)
        fast = annual_loss(pieces, tol, afr, 2)
        print(f"{name:<26}{overhead:>8.2f}x{slow:>14.1e}{nines(slow):>7.1f}{fast:>13.1e}{nines(fast):>7.1f}")

    print("\nExpected objects lost per year at 11 nines (annual loss 1e-11 per object):")
    for objects in (10_000, 10_000_000, 1_000_000_000):
        lost = objects * 1e-11
        print(f"  {objects:>13,} objects: {lost:.0e} per year = one every {1/lost:,.0f} years")

    print("\nAvailability as downtime:")
    for a in (0.999, 0.9999, 0.99999):
        minutes = (1 - a) * HOURS_PER_YEAR * 60
        print(f"  {a:.3%}: {minutes:7.1f} minutes a year, {minutes/12:5.1f} a month")
```

The rest of its output:

```text
Expected objects lost per year at 11 nines (annual loss 1e-11 per object):
         10,000 objects: 1e-07 per year = one every 10,000,000 years
     10,000,000 objects: 1e-04 per year = one every 10,000 years
  1,000,000,000 objects: 1e-02 per year = one every 100 years

Availability as downtime:
  99.900%:   525.6 minutes a year,  43.8 a month
  99.990%:    52.6 minutes a year,   4.4 a month
  99.999%:     5.3 minutes a year,   0.4 a month
```

## Best practices

- Decide per threat (disk, zone, region, mistake, attacker) which
  mechanism covers it, and write the answer down.
- Snapshot volumes on a schedule with retention (Data Lifecycle Manager,
  AWS Backup, Azure Backup, Google snapshot schedules), and copy them to
  another region and account.
- Keep a database's data and journal on one volume, or use multi-volume
  snapshots; freeze or lock for application consistency when in doubt.
- Snapshot a replica or secondary, not the primary.
- Initialize restored volumes (or use fast restore or a provisioned
  initialization rate) before sending production traffic.
- Choose synchronous replication within a region and asynchronous
  across regions, and measure the lag you would lose.
- Treat providers' nines as protection from hardware failure only; add
  versioning, immutability, and tested restores for everything else.
- Alert on snapshot failures, replication lag, and scrub errors.

## In production

- **A restored database is slow for the first hour.**
  *Detect:* high read latency and low throughput right after a restore,
  improving gradually. *Cause:* lazy loading of snapshot blocks.
  *Fix:* initialize the volume, enable fast snapshot restore, or set a
  provisioned initialization rate in the runbook.
- **A restored database refuses to start or reports corruption.**
  *Detect:* recovery errors on startup after restoring two volumes.
  *Cause:* data and journal volumes were snapshotted separately, at
  different instants. *Fix:* use multi-volume snapshots or
  `fsfreeze`/`db.fsyncLock()`, and test restores regularly.
- **Snapshot storage keeps growing.**
  *Detect:* snapshot bytes rise much faster than data. *Cause:* a high
  change rate (database compaction, rewriting large files) or a policy
  without retention. *Fix:* set retention counts, exclude scratch and
  swap volumes, and check what rewrites blocks.
- **An LVM snapshot became invalid during the backup.**
  *Detect:* `lvs` shows the snapshot at 100% `Data%` and it is marked
  invalid. *Cause:* more blocks changed than the snapshot area holds.
  *Fix:* size the area for the change rate during the backup, or use
  thin snapshots, ZFS, or Btrfs.
- **The DR region is missing the last 20 minutes of uploads.**
  *Detect:* objects present in the primary bucket are absent in the
  replica after failover. *Cause:* asynchronous replication lag.
  *Fix:* monitor replication metrics, enable Replication Time Control
  where the RPO matters, and document the expected loss window.
- **A deleted table is gone on every replica.**
  *Detect:* the mistake appears on all members within seconds.
  *Cause:* replication copies changes, including destructive ones.
  *Fix:* restore from a snapshot or point-in-time backup; keep a delayed
  or backup copy for exactly this case.

## Important terminology

- **Snapshot:** a point-in-time image that shares unchanged blocks
  with its source.
- **Copy-on-write / redirect-on-write:** copying old blocks aside before
  overwriting them, or writing new data elsewhere and keeping old
  pointers.
- **Incremental snapshot:** a snapshot that stores only blocks changed
  since the previous one.
- **Lazy loading (hydration):** fetching a restored volume's blocks on
  first access.
- **Crash-consistent / application-consistent:** an image equivalent to
  a power cut, or one taken after the application flushed and paused.
- **Synchronous / asynchronous replication:** acknowledging a write
  after, or before, the copy is stored.
- **Replication lag:** how far an asynchronous replica trails.
- **Quorum:** the number of copies (usually a majority) that must
  confirm a write.
- **Erasure coding:** storing *k* data and *m* parity shards, any *k*
  of which rebuild the data.
- **Durability:** the probability of not losing stored data in a year.
- **Availability:** the share of time requests succeed.
- **AFR:** annualized failure rate of disks or volumes.
- **Scrub:** reading all data to find and repair errors while redundancy
  remains.

## Common mistakes and misconceptions

- Treating replication as a backup.
- Keeping snapshots only in the same account and region as the data.
- Snapshotting two volumes of one database separately.
- Assuming a snapshot restore is instantly as fast as the original.
- Believing eleven nines protects against deletion or ransomware.
- Assuming three replicas are always safer than an erasure code.
- Expecting zero data loss from cross-region replication.
- Forgetting that a snapshot on the same array as the data dies with it.

## Revision questions

1. Explain copy-on-write and redirect-on-write snapshots, and why a
   classic LVM snapshot can become invalid.
2. Snapshots A, B, and C of a volume store 10, 4, and 2 GiB. What is
   freed when A is deleted, and why do B and C still restore completely?
3. What is the difference between crash-consistent and
   application-consistent snapshots, and when is crash-consistent
   enough for a database?
4. Why is replication between zones usually synchronous and between
   regions asynchronous? Calculate the minimum added round-trip time for
   regions 1,500 km apart. (Answer: 1,500 km / 200 km per ms = 7.5 ms
   each way, so at least 15 ms per round trip.)
5. Compare 3 replicas with a 6 + 3 erasure code: overhead, failures
   tolerated, repair cost.
6. With eleven nines, how many objects would you expect to lose per year
   among 5 billion? (Answer: 5e9 x 1e-11 = 0.05, one every 20 years.)
7. A fleet runs 2,000 `gp3` volumes. How many volume failures a year
   does AWS's design figure allow, and what follows for your design?
   (Answer: up to 0.2% x 2,000 = 4 a year; every volume needs
   snapshots or a replica.)
8. Which mechanisms protect against ransomware, and which do not?

## Further learning

- [How Amazon EBS snapshots work](https://docs.aws.amazon.com/ebs/latest/userguide/how_snapshots_work.html)
- [Initialize Amazon EBS volumes](https://docs.aws.amazon.com/ebs/latest/userguide/initalize-volume.html)
- [Azure Storage redundancy](https://learn.microsoft.com/en-us/azure/storage/common/storage-redundancy)
- [Cloud Storage availability and durability](https://docs.cloud.google.com/storage/docs/availability-durability)
- [HDFS erasure coding](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HDFSErasureCoding.html)
- [PostgreSQL: file system level backup](https://www.postgresql.org/docs/current/backup-file.html)
- Next: [storage options across providers](storage-options-across-providers.md). Back to the [storage overview](../storage.md).
