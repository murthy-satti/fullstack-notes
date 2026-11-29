# Disks, RAID, and IOPS

Disk performance is described by three numbers: **IOPS** (I/O operations
per second), **throughput** (bytes per second), and **latency** (time per
operation). A database that waits on its disk is slow no matter how many
CPUs it has, and a cloud volume delivers exactly the performance you
provisioned, no more. This lesson explains how hard disks, SATA SSDs,
and NVMe drives differ, the arithmetic that connects IOPS, throughput,
latency, and queue depth, how RAID levels trade capacity for safety and
write speed, why rebuilds of large disks are risky, how cloud volume
types and burst credits work on AWS, Azure, and Google Cloud, and how
to measure a disk with `fio`.

Reading disk metrics on a live server (`iostat`, `vmstat`, I/O wait) is
covered in
[troubleshooting CPU, memory, disk, and network](../../08-devops-and-deployment/linux-server-operations/troubleshooting-cpu-memory-disk-and-network.md);
this page explains what is underneath those numbers.

## Why it matters

Storage is often the first bottleneck of a growing application, and the
symptoms rarely say "disk": queries that are fast in development take
seconds in production, p99 latency jumps every afternoon, a restored
database is slow for hours. Each has a numeric cause: an I/O size that
hits the throughput cap, a single-threaded workload that cannot fill a
deep queue, a burst bucket that ran dry, a volume restored from a
snapshot that is still loading blocks.

The choices are also expensive to get wrong. Paying for 64,000
provisioned IOPS that a workload cannot use wastes money every hour,
while RAID 5 on large disks can lose an array during a rebuild. Knowing
the math lets you size a volume, read a benchmark, and explain a slow
query with numbers instead of guesses.

## Real-world usage

- **MongoDB production notes.** MongoDB's
  [production notes](https://www.mongodb.com/docs/manual/administration/production-notes/)
  recommend "disks backed by RAID-10" and state that "RAID-5 and RAID-6
  do not typically provide sufficient performance to support a MongoDB
  deployment": parity RAID's write penalty is the reason.
- **AWS on RAID with EBS.** The
  [EBS RAID guide](https://docs.aws.amazon.com/ebs/latest/userguide/raid-config.html)
  recommends RAID 0 to exceed one volume's limits and advises against
  RAID 5 and 6, which provide "20-30% fewer usable IOPS than a RAID 0
  configuration" because parity writes consume IOPS, and against RAID 1,
  because EBS already replicates each volume inside its zone.
- **Discord's "super-disk".** Discord
  [combined local SSDs and network disks](https://discord.com/blog/how-discord-supercharges-network-disks-for-extreme-low-latency)
  with Linux `md`: a RAID 0 of local NVMe drives mirrored (RAID 1) with a
  persistent disk marked `write-mostly`, so reads come from the local
  SSDs and every write still reaches the durable, snapshottable network
  disk.
- **Backblaze Drive Stats.** Across 344,196 drives in its data centers,
  Backblaze measured an annualized failure rate of 1.36% in 2025
  ([Drive Stats for 2025](https://www.backblaze.com/blog/backblaze-drive-stats-for-2025/)):
  at scale, disks fail every day, and storage systems are designed
  around that.

**Popular tools and providers:** `fio`, `iostat` (sysstat), `nvme-cli`,
`smartctl`, `mdadm`, LVM, ZFS; Amazon EBS (`gp3`, `io2`), Azure Premium
SSD v2 and Ultra Disk, Google Hyperdisk, and the block volumes of Oracle
Cloud, DigitalOcean, Hetzner, and Akamai.

## How it works

### IOPS, throughput, and latency

**Throughput = IOPS x I/O size.** A volume has a limit for each, and the
workload's I/O size decides which one you hit first. An AWS `gp3`
volume at its baseline of 3,000 IOPS and 125 MiB/s:

```text
16 KiB random reads (a database page):  3,000 x 16 KiB  =  46.9 MiB/s  -> IOPS-bound
256 KiB sequential reads (a backup):    125 MiB/s / 256 KiB = 500 IOPS  -> throughput-bound
```

Clouds also define what one I/O is: EBS counts an SSD I/O of up to
256 KiB as one operation (larger ones are split) and merges small
sequential I/Os, while HDD volumes count up to 1 MiB
([EBS I/O characteristics](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-io-characteristics.html)).

**Little's law ties the three together: queue depth = IOPS x latency.**
Queue depth is the number of I/Os in flight at the same time. A volume
that answers each I/O in 0.5 ms can complete 2,000 I/Os per second for
each I/O kept in flight:

![Diagram: a chart for a volume with 0.5 ms latency per I/O and a 16,000 IOPS limit. With queue depth 1 it delivers 2,000 IOPS, with 2 it delivers 4,000, with 4 it delivers 8,000, and with 8 it reaches the 16,000 IOPS limit, all at 0.5 ms latency. Beyond that, IOPS stay at 16,000 while latency rises to 1 ms at queue depth 16, 2 ms at 32, and 4 ms at 64.](queue-depth-iops-latency.svg)

Two consequences matter every day:

- **A single-threaded workload cannot use a fast volume.** One thread
  doing synchronous reads at 0.6 ms each gets at most 1 / 0.0006 = 1,667
  IOPS, however many IOPS you provisioned. Parallelism (more
  connections, more threads, asynchronous I/O) is what turns provisioned
  IOPS into delivered IOPS. AWS suggests an average queue depth of one
  per 1,000 provisioned IOPS on SSD volumes.
- **Past the limit, extra concurrency only adds latency.** A volume at
  its IOPS cap with 64 I/Os queued answers each in 64 / 16,000 = 4 ms.
  When latency climbs while IOPS stay flat at the provisioned number,
  the volume is saturated.

Average latency hides the tail. A database's p99 query time follows the
disk's p99 latency, which is why AWS sells `io2` partly on "better
outlier latency" than general-purpose volumes.

### Hard disk drives

A hard disk reads and writes through heads that move across spinning
platters. Every random I/O pays a **seek** (moving the head to the
track) plus, on average, half a **rotation** (waiting for the sector to
pass under the head):

```text
7,200 rpm:  one rotation = 60,000 / 7,200 = 8.33 ms; half = 4.17 ms
            typical seek 8.5 ms -> 1,000 / (8.5 + 4.17) = 79 random IOPS
15,000 rpm: half rotation 2.0 ms, typical seek 3.5 ms -> 182 random IOPS
```

Sequential transfers avoid seeks and reach a few hundred MB/s on modern
high-capacity drives, so HDDs remain the cheapest bytes for backups,
archives, logs, and big-data scans, and a poor home for databases. In
the cloud the same physics appears as throughput-defined volumes: EBS
`st1` and `sc1`, Azure Standard HDD, and Google Hyperdisk Throughput.

### SSDs and NVMe

An SSD stores data in NAND flash. Flash is written in **pages** (a few
KiB) but erased only in much larger **blocks**, and a cell survives a
limited number of erase cycles. A controller's **flash translation
layer** (FTL) therefore writes new data to fresh pages, remaps logical
addresses, and garbage-collects old blocks in the background:

- **Write amplification:** garbage collection copies still-valid pages,
  so the drive writes more than the host sent. Free space helps; **TRIM**
  (`discard`) tells the drive which blocks the file system no longer
  uses. Ubuntu runs `fstrim` weekly through `fstrim.timer`.
- **Endurance:** rated as total terabytes written (TBW) or drive writes
  per day (DWPD). Write-heavy databases need data-center drives.
- **Power-loss protection:** data-center SSDs have capacitors that let
  them acknowledge `fsync` from their cache safely, which is a large
  part of why their commit latency is lower than consumer drives'.

The interface matters as much as the flash. **SATA** SSDs use the AHCI
command set designed for hard disks: one queue of 32 commands on a
6 Gb/s link, about 600 MB/s after encoding. **NVMe** talks to the drive
over PCIe with up to 65,535 I/O queues of up to 65,536 commands each,
so every CPU core can have its own queue; a PCIe 4.0 x4 drive has about
7.9 GB/s of link bandwidth and PCIe 5.0 x4 about 15.8 GB/s.

| | 7,200 rpm HDD | SATA SSD | NVMe SSD (local) | Network SSD volume |
|---|---|---|---|---|
| Random read latency | 5 to 15 ms | About 0.1 ms | About 0.02 to 0.1 ms | About 0.5 to 2 ms |
| Random 4 KiB IOPS | About 80 to 200 | Tens of thousands | Hundreds of thousands or more | As provisioned (3,000 to 80,000 typical) |
| Sequential throughput | A few hundred MB/s | About 550 MB/s | Several GB/s | As provisioned (125 MiB/s to a few GB/s) |
| Survives server loss | Only if moved | Only if moved | No (instance store) | Yes, re-attach elsewhere in the zone |
| Good for | Backups, archives, scans | Older servers | Caches, replicated databases, scratch | Databases, boot disks |

These are typical orders of magnitude; always measure your own drive or
volume type.

### The operating system's part

Linux sends I/O through the **page cache** unless an application opens
files with `O_DIRECT`; PostgreSQL leans heavily on the page cache,
while MongoDB's WiredTiger keeps its own cache and benefits from the
page cache as a second layer. Each device has a
multi-queue **I/O scheduler**: `none` for NVMe and network volumes, which
order I/O themselves, and `mq-deadline`, `bfq`, or `kyber` for others
(`cat /sys/block/nvme0n1/queue/scheduler`). In `iostat -xz 1`, compare
`r/s + w/s` and `rkB/s + wkB/s` with the provisioned limits, and watch
`r_await`, `w_await`, and `aqu-sz` (average queue size); `%util` only
means "busy at least one I/O" and says little about devices that serve
many I/Os in parallel.

### RAID levels

RAID (redundant array of independent disks) combines disks into one
block device, by striping, mirroring, or computing parity:

![Diagram: disks side by side with three stripes each. RAID 0 on three disks stripes A1, A2, A3 with no redundancy: all three disks usable, no failure survived, one I/O per write. RAID 1 on two disks stores every block twice: one disk of two usable, survives one failure, two I/Os per write. RAID 10 on four disks stripes across two mirrored pairs: two of four usable, survives one failure per pair, two I/Os per write. RAID 5 on four disks stores three data blocks and one parity block per stripe, rotating the parity disk: three of four usable, survives one failure, and a small write costs four I/Os. RAID 6 on five disks stores three data blocks and two parity blocks, P and Q: three of five usable, survives two failures, and a small write costs six I/Os.](raid-levels-layout.svg)

| Level | Minimum disks | Usable capacity | Survives | Write penalty | Typical use |
|---|---|---|---|---|---|
| RAID 0 | 2 | 100% | No failure | 1 | Scratch space; aggregating cloud volumes |
| RAID 1 | 2 | 50% | All but one disk | 2 | Boot disks, small servers |
| RAID 5 | 3 | (n - 1) / n | 1 disk | 4 | Read-mostly arrays of small disks |
| RAID 6 | 4 | (n - 2) / n | 2 disks | 6 | Large-disk archives and NAS |
| RAID 10 | 4 | 50% | 1 per mirror pair | 2 | Databases on owned servers |

The **write penalty** is the number of disk I/Os one small random write
costs. RAID 5 must read the old data and old parity, then write the new
data and new parity (4 I/Os); RAID 6 does the same for two parities (6).
For a read/write mix, effective IOPS = raw IOPS / (read fraction + write
fraction x penalty). Six 4 TB disks of 150 IOPS each (900 raw IOPS) at
70% reads, from the calculator in the practical examples:

```text
RAID  0: usable   24 TB, survives 0, write penalty 1, effective 900 IOPS
RAID  5: usable   20 TB, survives 1, write penalty 4, effective 474 IOPS
RAID  6: usable   16 TB, survives 2, write penalty 6, effective 360 IOPS
RAID 10: usable   12 TB, survives 1 per mirror pair, write penalty 2, effective 692 IOPS
```

Parity RAID also has a **write hole**: a crash between writing data and
writing parity leaves a stripe inconsistent. Hardware controllers cover
it with a battery- or flash-backed write cache, Linux `md` with a write
journal or partial parity log, and ZFS avoids it entirely because its
RAIDZ layouts write copy-on-write and checksum every block. The usual
implementations are Linux `mdadm`, hardware RAID controllers, LVM RAID,
and ZFS (mirrors and RAIDZ1, RAIDZ2, RAIDZ3).

### Rebuilds and unrecoverable read errors

When a disk fails, the array runs **degraded** until a replacement is
rebuilt from the survivors, which means reading every survivor
completely while still serving traffic. Two numbers make large parity
arrays risky:

```text
Rebuild a 20 TB disk at 150 MB/s:  20e12 / 150e6 = 133,333 s = 37 hours
Chance another of 5 survivors fails meanwhile (AFR 1.36%): about 0.03%

RAID 5 of 6 x 4 TB: a rebuild reads the 5 survivors = 20 TB = 1.6e14 bits
  URE spec 1 per 1e14 bits: P(no read error) = e^(-1.6)  = 20%
  URE spec 1 per 1e15 bits: P(no read error) = e^(-0.16) = 85%
```

An **unrecoverable read error** (URE) is a sector the drive cannot read.
Datasheets quote a maximum rate, typically one per 10^14 bits for desktop
drives and 10^15 or better for enterprise drives. The spec is a
worst-case bound and field rates are usually lower, but the direction is
real: with single parity, any URE on a survivor during the rebuild loses
that stripe. Independent second failures are rare; correlated ones (the
same batch, the same heat, the extra load of the rebuild) are not. That
is why large arrays use RAID 6 or RAID 10, why `mdadm` and ZFS schedule
regular **scrubs** that read everything and repair bad sectors while
redundancy is intact, and why distributed systems spread erasure-coded
pieces across servers instead (see
[snapshots, replication, and durability](snapshots-replication-and-durability.md)).
RAID keeps a server running through a disk failure; it is not a backup.

### Cloud volume types

Cloud volumes are already replicated inside their zone, so you choose a
**performance model** rather than a RAID level.

**AWS EBS** ([volume types](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)):

| Type | Media | Size | Performance model | Maximum per volume | Durability |
|---|---|---|---|---|---|
| `gp3` | SSD | 1 GiB to 64 TiB | 3,000 IOPS and 125 MiB/s included; provision more independently of size (500 IOPS per GiB, 0.25 MiB/s per IOPS) | 80,000 IOPS, 2,000 MiB/s | 99.8 to 99.9% |
| `gp2` | SSD | 1 GiB to 16 TiB | 3 IOPS per GiB (minimum 100); burst to 3,000 on credits | 16,000 IOPS, 250 MiB/s | 99.8 to 99.9% |
| `io2` Block Express | SSD | 4 GiB to 64 TiB | Provisioned IOPS up to 1,000 per GiB; average latency under 500 microseconds | 256,000 IOPS, 4,000 MiB/s | 99.999% |
| `io1` | SSD | 4 GiB to 16 TiB | Provisioned IOPS up to 50 per GiB | 64,000 IOPS, 1,000 MiB/s | 99.8 to 99.9% |
| `st1` | HDD | 125 GiB to 16 TiB | 40 MiB/s per TiB baseline, bursts to 250 MiB/s per TiB | 500 MiB/s | 99.8 to 99.9% |
| `sc1` | HDD | 125 GiB to 16 TiB | 12 MiB/s per TiB baseline, bursts to 80 MiB/s per TiB | 250 MiB/s | 99.8 to 99.9% |

**Azure Managed Disks** ([disk types](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types)):
**Ultra Disk** (up to 400,000 IOPS and 10,000 MB/s, data disks only),
**Premium SSD v2** (1 GiB to 64 TiB; 3,000 IOPS and 125 MB/s included,
up to 80,000 IOPS and 2,000 MB/s set independently of size; not an OS
disk, no host caching), **Premium SSD** (fixed sizes P1 to P80, up to
20,000 IOPS and 900 MB/s), **Standard SSD**, and **Standard HDD** (OS
disks on Standard HDD retire on September 8, 2028). Ultra Disk and
Premium SSD v2 performance can be changed four times in 24 hours.

**Google Cloud** ([Hyperdisk](https://docs.cloud.google.com/compute/docs/disks/hyperdisks)):
**Hyperdisk Balanced** (4 GiB to 64 TiB; 3,000 IOPS and 140 MiB/s
included; up to 160,000 IOPS and 2,400 MiB/s), **Hyperdisk Balanced High
Availability** (synchronously replicated across two zones), **Hyperdisk
Extreme** (up to 350,000 IOPS), **Hyperdisk Throughput**, and
**Hyperdisk ML** (read-mostly, attachable to many VMs). The older
Persistent Disk types (`pd-balanced`, `pd-ssd`, `pd-standard`,
`pd-extreme`) scale performance with size, and newer machine series such
as C4 and N4 support only Hyperdisk.

The pattern across providers is the same: current types (`gp3`, Premium
SSD v2, Hyperdisk Balanced) include a 3,000 IOPS baseline and let you buy
IOPS and throughput separately from capacity, while older types tie
performance to size. **The VM has limits too**: every instance size has
a maximum disk bandwidth and IOPS, and some smaller EC2 instances reach
their maximum EBS performance only for 30 minutes at least once every 24
hours ([EBS-optimized instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-optimized.html)).
A 40,000 IOPS volume on a small instance delivers the instance's number.

**Burst credits.** Older volume types bank credits while idle and spend
them under load. A `gp2` volume starts with 5.4 million I/O credits,
earns 3 per GiB per second, and can burst to 3,000 IOPS until the bucket
is empty: burst duration = credits / (burst IOPS - baseline IOPS).

![Diagram: delivered IOPS over 60 minutes for an application that needs 3,000 IOPS on a 100 GiB volume. A gp3 volume delivers its 3,000 IOPS baseline all hour. A gp2 volume of the same size, with a 300 IOPS baseline, bursts to 3,000 IOPS on 5.4 million credits, spending 2,700 per second, so the burst lasts 2,000 seconds, about 33 minutes, after which it drops to 300 IOPS.](gp2-burst-vs-gp3.svg)

The same idea appears as throughput credits on `st1` and `sc1`, credit
bursting on Azure Premium SSDs of P20 and smaller (to 3,500 IOPS and
170 MB/s for up to 30 minutes), and CPU credits on burstable instances.
Monitor the bucket (`BurstBalance` on EBS) or move to a type without
credits.

**Instance store versus network volumes.** Local NVMe (EC2 instance
store, Google Local SSD, Azure temporary and local NVMe disks) has the
lowest latency and is included in the instance price, but it is erased
when the instance stops. Use it for caches, scratch space, and databases
that replicate their data to other nodes (Cassandra, Kafka, a MongoDB
secondary), never as the only copy.

**Changing a volume.** EBS Elastic Volumes change size, type, IOPS, and
throughput online, up to four modifications per volume in a rolling 24
hours (since January 2026), but cannot shrink a volume. After growing
one, extend the partition and file system (`growpart`, then
`xfs_growfs` or `resize2fs`).

### Benchmarking with fio

`fio` generates a controlled I/O pattern and reports IOPS, bandwidth,
and latency percentiles. Rules for numbers you can trust:

- Use `direct=1` so the page cache does not answer instead of the disk.
- Test a file larger than RAM, or a raw device that holds **no data**
  (writing to a raw device destroys its contents).
- Match the workload: 4 to 16 KiB random I/O for databases, 1 MiB
  sequential for backups and scans, realistic `iodepth` and `numjobs`.
- Run long enough (`runtime=60`, `ramp_time=10`) and repeat; burst
  credits and caches make short tests optimistic.
- Initialize volumes restored from snapshots first, or you measure
  lazy loading.
- Compare results with the provisioned numbers and the instance limit.

## When to use and when not to use

| Workload | Choose | Avoid |
|---|---|---|
| Most databases and boot disks | `gp3`, Premium SSD v2, Hyperdisk Balanced | `gp2` or HDD types |
| Databases needing sub-millisecond, consistent latency | `io2` Block Express, Ultra Disk, Hyperdisk Extreme | Burst-credit types |
| Log processing, big sequential scans | `st1`, Hyperdisk Throughput | Paying for SSD IOPS you will not use |
| Cold, rarely read block data | `sc1`, Standard HDD | Leaving it on SSD volumes |
| Caches, scratch, replicated data stores | Local NVMe (instance store, Local SSD) | The only copy of anything |
| More than one volume's maximum | RAID 0 across volumes | RAID 5 or 6 on cloud volumes |
| Owned servers with several disks | RAID 10 for databases, RAID 6 or RAIDZ2 for bulk data | RAID 5 on large disks |

## Practical examples

### A fio job file for a database volume

```ini
; fio/taskflow-db.fio: random reads, random writes, then sequential reads, one after another
[global]
ioengine=libaio
direct=1
filename=/var/lib/fio-test/testfile
size=20G
time_based=1
runtime=60
ramp_time=10
group_reporting=1

[randread-4k]
rw=randread
bs=4k
iodepth=32
numjobs=4
stonewall

[randwrite-16k]
rw=randwrite
bs=16k
iodepth=16
numjobs=2
stonewall

[seqread-1m]
rw=read
bs=1M
iodepth=8
numjobs=1
stonewall
```

```bash
# Run the jobs against a gp3 volume provisioned with 6,000 IOPS and 250 MiB/s
sudo mkdir -p /var/lib/fio-test
sudo fio fio/taskflow-db.fio --output-format=normal
sudo rm -f /var/lib/fio-test/testfile
```

Example output (trimmed) for the first job:

```text
randread-4k: (groupid=0, jobs=4): err= 0: pid=2381: Sat Nov 28 10:14:03 2026
  read: IOPS=6002, BW=23.4MiB/s (24.6MB/s)(1407MiB/60010msec)
    clat (usec): min=402, max=61872, avg=21318.55, stdev=4120.37
```

The volume delivers exactly its 6,000 provisioned IOPS, and Little's law
explains the latency: 4 jobs x 32 = 128 I/Os in flight / 6,000 IOPS =
21.3 ms. The test is saturated; rerun with `iodepth=2` (8 in flight)
to see the volume's real per-I/O latency, and size the application's
concurrency between the two.

### The calculator behind the numbers on this page

```python
# storage_math.py: back-of-the-envelope disk, RAID, and rebuild calculations
import math


def hdd_iops(rpm, avg_seek_ms):
    """Random IOPS of one hard disk: one average seek plus half a rotation per I/O."""
    half_rotation_ms = 60_000 / rpm / 2
    return 1000 / (avg_seek_ms + half_rotation_ms), half_rotation_ms


def raid(level, disks, disk_tb, disk_iops, read_fraction):
    """Usable capacity, failures tolerated, and effective IOPS for a read/write mix."""
    write_penalty = {"0": 1, "1": 2, "10": 2, "5": 4, "6": 6}[level]
    usable = {
        "0": disks * disk_tb,
        "1": disk_tb,
        "10": disks * disk_tb / 2,
        "5": (disks - 1) * disk_tb,
        "6": (disks - 2) * disk_tb,
    }[level]
    tolerates = {"0": "0", "1": f"{disks - 1}", "10": "1 per mirror pair",
                 "5": "1", "6": "2"}[level]
    raw = disks * disk_iops
    effective = raw / (read_fraction + (1 - read_fraction) * write_penalty)
    return usable, tolerates, write_penalty, effective


def p_read_without_ure(terabytes, ure_per_bit):
    """Chance of reading this much data without one unrecoverable read error."""
    bits = terabytes * 1e12 * 8
    return math.exp(-bits * ure_per_bit)


def rebuild(disk_tb, mb_per_s, survivors, afr):
    """Rebuild hours and chance that another disk fails during the rebuild."""
    hours = disk_tb * 1e12 / (mb_per_s * 1e6) / 3600
    rate_per_hour = -math.log(1 - afr) / 8760
    p_second = 1 - math.exp(-survivors * rate_per_hour * hours)
    return hours, p_second


if __name__ == "__main__":
    for rpm, seek in [(7200, 8.5), (15000, 3.5)]:
        iops, half = hdd_iops(rpm, seek)
        print(f"HDD {rpm} rpm: half rotation {half:.2f} ms + seek {seek} ms -> {iops:.0f} IOPS")

    print("\nRAID with 6 disks of 4 TB, 150 IOPS each, 70% reads / 30% writes")
    for level in ["0", "5", "6", "10"]:
        usable, tol, pen, eff = raid(level, 6, 4, 150, 0.70)
        print(f"  RAID {level:>2}: usable {usable:>4.0f} TB, survives {tol}, "
              f"write penalty {pen}, effective {eff:.0f} IOPS")

    print("\nRebuilding RAID 5 of 6 x 4 TB reads the 5 survivors: 20 TB")
    for ure in (1e-14, 1e-15):
        print(f"  URE spec 1 per {1/ure:.0e} bits: P(no read error) = {p_read_without_ure(20, ure):.1%}")

    hours, p2 = rebuild(disk_tb=20, mb_per_s=150, survivors=5, afr=0.0136)
    print(f"\n20 TB disk rebuilt at 150 MB/s: {hours:.1f} h; "
          f"P(one of 5 survivors fails meanwhile, AFR 1.36%) = {p2:.3%}")
```

Its output (`python3 storage_math.py`):

```text
HDD 7200 rpm: half rotation 4.17 ms + seek 8.5 ms -> 79 IOPS
HDD 15000 rpm: half rotation 2.00 ms + seek 3.5 ms -> 182 IOPS

RAID with 6 disks of 4 TB, 150 IOPS each, 70% reads / 30% writes
  RAID  0: usable   24 TB, survives 0, write penalty 1, effective 900 IOPS
  RAID  5: usable   20 TB, survives 1, write penalty 4, effective 474 IOPS
  RAID  6: usable   16 TB, survives 2, write penalty 6, effective 360 IOPS
  RAID 10: usable   12 TB, survives 1 per mirror pair, write penalty 2, effective 692 IOPS

Rebuilding RAID 5 of 6 x 4 TB reads the 5 survivors: 20 TB
  URE spec 1 per 1e+14 bits: P(no read error) = 20.2%
  URE spec 1 per 1e+15 bits: P(no read error) = 85.2%

20 TB disk rebuilt at 150 MB/s: 37.0 h; P(one of 5 survivors fails meanwhile, AFR 1.36%) = 0.029%
```

### Create a volume with IOPS set independently of size

```bash
# AWS: a 200 GiB gp3 volume with 6,000 IOPS and 250 MiB/s, then migrate an old gp2 volume in place
aws ec2 create-volume --availability-zone us-east-1a --volume-type gp3 \
  --size 200 --iops 6000 --throughput 250 --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=taskflow-db-data}]'
aws ec2 modify-volume --volume-id vol-0123456789abcdef0 --volume-type gp3 --iops 3000 --throughput 125
aws ec2 describe-volumes-modifications --volume-ids vol-0123456789abcdef0

# Azure: a zonal Premium SSD v2 disk with the same performance
az disk create --resource-group rg-taskflow --name taskflow-db-data --zone 1 \
  --sku PremiumV2_LRS --size-gb 200 --disk-iops-read-write 6000 --disk-mbps-read-write 250

# Google Cloud: a Hyperdisk Balanced volume
gcloud compute disks create taskflow-db-data --zone=us-central1-a \
  --type=hyperdisk-balanced --size=200GB --provisioned-iops=6000 --provisioned-throughput=250
```

`gp2` to `gp3` keeps the data and happens online; AWS states that `gp3`
costs about 20% less per GiB than `gp2`, so this is often a free
performance and cost improvement.

### RAID 10 on a dedicated server with four NVMe drives

```bash
# Create the array, watch the initial sync, and make it assemble at boot (Ubuntu)
sudo mdadm --create /dev/md0 --level=10 --raid-devices=4 \
  /dev/nvme0n1 /dev/nvme1n1 /dev/nvme2n1 /dev/nvme3n1
cat /proc/mdstat                      # resync progress and estimated finish time
sudo mkfs.xfs -L dbdata /dev/md0      # XFS reads the stripe geometry from md
sudo mdadm --detail --scan | sudo tee -a /etc/mdadm/mdadm.conf
sudo update-initramfs -u

# Health: a failed member shows as (F) and the array as degraded
sudo mdadm --detail /dev/md0 | grep -E 'State|Failed|Active'
```

Make sure the `mdmonitor` service (or your monitoring) alerts on a
degraded array; an array that silently runs degraded for months is one
failure away from data loss.

### Grow a volume and its file system online

```bash
# After increasing the EBS volume size from 200 to 400 GiB
lsblk /dev/nvme1n1                    # the device shows 400G; the file system still 200G
sudo xfs_growfs /var/lib/mongodb      # XFS grows by mount point (no partition on this volume)
df -h /var/lib/mongodb

# For a root volume with a partition: grow the partition first, then the file system
sudo growpart /dev/nvme0n1 1 && sudo xfs_growfs -d /     # or resize2fs /dev/nvme0n1p1 for ext4
```

## Best practices

- Start new cloud volumes on `gp3`, Premium SSD v2, or Hyperdisk
  Balanced, and migrate `gp2` and size-coupled disks.
- Size from measurements: peak IOPS, I/O size, and queue depth from
  `iostat` or provider metrics, plus headroom.
- Check the instance's disk limits as well as the volume's.
- Alarm on volume latency, queue length, and burst balance, not only on
  free space.
- Use RAID 10 for databases on owned servers and RAID 6 or RAIDZ2 for
  large bulk arrays; never RAID 5 on large disks.
- In the cloud, use RAID 0 only to exceed a single volume's limits, and
  snapshot striped volumes together.
- Scrub arrays regularly and alert on degraded state.
- Benchmark with `fio` and `direct=1` before going live, and after
  every change of volume type.

## In production

- **Latency doubles every day after a nightly batch.**
  *Detect:* EBS `BurstBalance` falls to 0 and IOPS flatten at the
  baseline. *Cause:* a `gp2` volume ran out of credits. *Fix:* migrate
  to `gp3` with the IOPS the workload needs.
- **Provisioned 16,000 IOPS but the database gets 3,000.**
  *Detect:* volume IOPS well below provisioned while `aqu-sz` stays near
  1 to 2. *Cause:* not enough I/O in flight (single-threaded work, a
  small connection pool), or the instance's EBS limit. *Fix:* raise
  concurrency, check the instance type's limits, and reduce provisioned
  IOPS to what is used.
- **Throughput stuck at 125 MiB/s during backups.**
  *Detect:* `VolumeThroughputExceededCheck` is 1 and large I/Os queue.
  *Cause:* `gp3` baseline throughput. *Fix:* provision more throughput
  for the backup window, or read the backup from a snapshot instead.
- **A RAID 5 array fails during a rebuild.**
  *Detect:* a second member marked faulty, or read errors in `dmesg`
  during the resync. *Cause:* an unrecoverable read error or a
  correlated second failure on large disks. *Fix:* restore from backup;
  rebuild as RAID 6 or RAID 10 and schedule scrubs.
- **Writes slow down after the SSD has been full for months.**
  *Detect:* rising write latency with stable IOPS. *Cause:* little free
  space for the FTL and no TRIM. *Fix:* enable `fstrim.timer`, keep free
  space, and use data-center drives for write-heavy work.
- **A benchmark showed 200,000 IOPS, production gets 5,000.**
  *Detect:* the test used buffered I/O or a small file. *Cause:* the
  page cache answered. *Fix:* rerun with `direct=1` and a file larger
  than RAM.

## Important terminology

- **IOPS:** I/O operations completed per second.
- **Throughput:** bytes transferred per second (MB/s or MiB/s).
- **Latency:** time for one I/O, usually reported as an average and
  percentiles.
- **Queue depth:** the number of I/Os in flight at once.
- **Seek time / rotational latency:** a hard disk's head movement and
  wait for the platter.
- **FTL (flash translation layer):** the SSD firmware that maps logical
  blocks to flash pages.
- **Write amplification:** extra internal writes an SSD makes for each
  host write.
- **TRIM / discard:** telling an SSD which blocks are no longer in use.
- **Write penalty:** disk I/Os one logical write costs in a RAID level.
- **Degraded array / rebuild:** an array missing a member, and the copy
  that restores it.
- **URE:** an unrecoverable read error on one sector.
- **Burst credits:** banked performance a volume spends above its
  baseline.
- **Instance store:** local disks erased when the instance stops.

## Common mistakes and misconceptions

- Buying IOPS without checking I/O size, so throughput becomes the cap.
- Expecting one thread to use tens of thousands of IOPS.
- Reading `%util` at 100% as "the disk is full" on NVMe or network
  volumes.
- Using RAID 1 or RAID 5 on cloud volumes that are already replicated.
- Treating RAID as a backup; it copies deletions instantly.
- Benchmarking with buffered I/O or right after restoring from a
  snapshot.
- Keeping the only copy of data on instance store.
- Forgetting that a bigger instance may be needed to reach a volume's
  provisioned performance.

## Revision questions

1. Write the relationship between IOPS, I/O size, and throughput, and
   explain why a backup job on `gp3` at baseline reaches only 500 IOPS.
2. State Little's law for storage. A workload keeps 8 I/Os in flight on
   a volume with 1 ms latency: what IOPS can it reach?
   (Answer: 8 / 0.001 = 8,000 IOPS.)
3. Calculate the random IOPS of a 10,000 rpm disk with a 4.5 ms average
   seek. (Answer: half rotation = 3 ms, so 1,000 / 7.5 = 133 IOPS.)
4. Why does a small random write cost 4 I/Os on RAID 5 and 6 on RAID 6?
   Compute the effective IOPS of eight 200-IOPS disks in RAID 10 at 50%
   reads. (Answer: 1,600 / (0.5 + 0.5 x 2) = 1,067 IOPS.)
5. Why are large RAID 5 arrays risky during a rebuild, and what do
   RAID 6, scrubbing, and erasure coding change?
6. How long can a 100 GiB `gp2` volume burst at 3,000 IOPS from a full
   bucket, and why does `gp3` not have this problem?
7. When would you choose instance store over EBS, and what must be true
   of the data?
8. Name four rules for an `fio` benchmark whose results you can trust.

## Further learning

- [Amazon EBS I/O characteristics and monitoring](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-io-characteristics.html)
- [Amazon EBS General Purpose SSD volumes](https://docs.aws.amazon.com/ebs/latest/userguide/general-purpose.html)
- [Azure managed disk types](https://learn.microsoft.com/en-us/azure/virtual-machines/disks-types)
- [Google Cloud Hyperdisk](https://docs.cloud.google.com/compute/docs/disks/hyperdisks)
- [fio documentation](https://fio.readthedocs.io/en/latest/fio_doc.html)
- [Linux mdadm manual page](https://man7.org/linux/man-pages/man8/mdadm.8.html)
- Next: [snapshots, replication, and durability](snapshots-replication-and-durability.md). Back to the [storage overview](../storage.md).
