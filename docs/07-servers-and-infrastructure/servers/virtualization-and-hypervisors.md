# Virtualization and Hypervisors

A cloud "server" is almost never a whole machine. A **hypervisor** splits
one physical host into many isolated virtual machines, each with its own
kernel, vCPUs, memory, disks, and network interfaces, and the same idea
continues downward into lighter boundaries: microVMs that boot in a
fraction of a second, sandboxes that intercept system calls, containers
that share one kernel, and V8 isolates that share one process. This
lesson explains how hypervisors work (CPU, memory, and I/O
virtualization), the type 1 and type 2 designs, KVM, Xen, Hyper-V, and
VMware, how AWS Nitro and its Azure and Google equivalents offload work
to dedicated hardware, Firecracker and other microVMs, noisy neighbors
and steal time, and burstable CPU credits.

Containers themselves (namespaces, cgroups, images) are covered in
[container fundamentals](../../08-devops-and-deployment/docker/container-fundamentals.md);
this lesson covers what sits underneath and beside them.

## Why it matters

The virtualization layer explains behavior you will otherwise blame on
your code. A burstable instance that ran fine for a week suddenly runs at
a fifth of its speed because its CPU credits ran out. A VM shows 30%
"steal" time because the host is oversubscribed. A function's first
request takes 300 ms longer than the rest because a microVM had to boot.
A workload that runs fine in containers fails a security review because
untrusted customer code would share the host kernel.

It also drives real choices: whether to run customer-supplied code in
containers or microVMs, whether a cheap shared-vCPU plan is good enough,
whether you need bare metal for your own hypervisor or for licensing,
and why a provider can patch hosts without rebooting your VM.

## Real-world usage

- **AWS Nitro.** The whitepaper
  [The Nitro System journey](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-nitro-system-journey.html)
  explains that EC2 started on Xen with a privileged Dom0, and that
  "starting with the C5 instance type introduced in 2017, the Nitro System
  has entirely eliminated the need for Dom0": "a custom-developed,
  minimized hypervisor based on KVM" handles CPU and memory, while
  networking, storage, and management moved onto Nitro Cards. The
  [Nitro page](https://aws.amazon.com/ec2/nitro/) adds that its security
  model "prohibits all administrative access, including those of Amazon
  employees".
- **AWS Lambda and Firecracker.** The
  [Firecracker project](https://firecracker-microvm.github.io/) states
  that its microVMs boot in under 125 ms with under 5 MiB of overhead,
  that a host can create up to 150 per second, and that it powers "15
  trillion+ monthly Lambda function invocations".
- **Cloudflare Workers.** Cloudflare's
  [How Workers works](https://developers.cloudflare.com/workers/reference/how-workers-works/)
  explains that one runtime process "can run hundreds or thousands of
  isolates", each starting "around a hundred times faster than a Node
  process on a container or virtual machine".
- **Google Cloud Run.** Its
  [execution environments](https://docs.cloud.google.com/run/docs/about-execution-environments)
  show the trade-off in one product: the first generation runs on gVisor,
  with fast cold starts but emulation of "most, but not all" system
  calls; the second generation is a microVM with full Linux compatibility.

**Popular tools and providers:** KVM with QEMU and libvirt, Xen, Microsoft
Hyper-V, VMware ESXi and Workstation, Proxmox VE, VirtualBox, AWS Nitro,
Azure Boost, Google Titanium, Firecracker, Cloud Hypervisor, Kata
Containers, gVisor, and V8 isolates (Cloudflare Workers).

## How it works

### What a hypervisor virtualizes

A hypervisor must give each guest the illusion of owning a machine while
keeping it from touching anything it does not own:

- **CPU.** Modern CPUs have hardware virtualization extensions (Intel
  VT-x, AMD-V, and the Arm virtualization extensions). Guest code runs
  directly on the physical core at full speed; only privileged
  operations (touching page tables, devices, certain registers) trap to
  the hypervisor in a **VM exit**, which costs microseconds. Fewer exits
  means less overhead.
- **Memory.** The guest manages its own page tables, and a second level
  of tables in hardware (Intel EPT, AMD NPT) maps guest-physical to
  host-physical memory, so the guest cannot address another VM's RAM.
- **I/O.** Emulating real hardware in software is slow, so guests use
  **paravirtual** drivers that know they are virtual (virtio on KVM,
  VMBus on Hyper-V), or the host hands the VM a slice of a physical
  device through **SR-IOV**, which is how AWS's ENA and Azure's MANA
  network adapters reach high packet rates.
- **Time and interrupts.** Virtual timers and interrupt controllers keep
  guests' clocks and devices working while they share physical cores.

The result: CPU-bound code inside a modern VM runs within a few percent
of bare metal, and most remaining overhead is I/O, which is exactly what
the cloud providers moved onto dedicated hardware.

### Type 1 and type 2

![Diagram: three stacks. Type 2 (hosted): hardware, a host OS such as Windows, macOS or Linux, a hypervisor application such as VirtualBox or VMware Workstation, and guest VMs inside it; used on laptops. Type 1 with a management OS: hardware, a hypervisor such as Xen, Hyper-V or Linux with KVM, a privileged management partition (dom0 or root) with drivers, device emulation and management tools, and guest VMs whose I/O passes through it; with KVM the Linux kernel is the hypervisor, each VM is a process, and QEMU emulates devices. Type 1 with offload hardware: host CPUs and memory plus offload cards for network, storage, management and security, a thin KVM-based hypervisor for CPU and memory only, and guests sending I/O straight to the cards: AWS Nitro, Azure Boost, Google Titanium; bare metal instances skip the hypervisor.](hypervisor-architectures.svg)

- **Type 2 (hosted)** hypervisors run as applications on a desktop OS:
  VirtualBox, VMware Workstation and Fusion (free for all users since
  November 2024), Parallels, and UTM. They suit development and testing,
  not production hosting.
- **Type 1 (bare-metal)** hypervisors run directly on the hardware:
  - **KVM** is a Linux kernel module that turns Linux itself into the
    hypervisor; each VM is a Linux process, and a user-space program
    (QEMU, Firecracker, or Cloud Hypervisor) provides its virtual
    devices. libvirt and Proxmox VE manage it on premises; Google
    Compute Engine, AWS Nitro, and most budget clouds build on it.
  - **Xen** runs a privileged domain (dom0) that owns the drivers and
    device models for unprivileged guests (domU). EC2's older families
    that are not built on Nitro, such as T2, M4, and C4, run on Xen.
  - **Hyper-V** runs Windows in a privileged root partition, with guests
    in child partitions talking to it over VMBus. Azure runs a version of
    Hyper-V.
  - **VMware ESXi** dominates enterprise data centers; after Broadcom's
    acquisition its products moved to subscription licensing, which sent
    many on-premises teams to compare Proxmox VE, Hyper-V, and cloud
    migrations.

### Cloud hypervisors: offloading to hardware

In the classic type 1 design, the management partition runs on the same
CPUs as customers, so networking, storage encryption, and monitoring eat
host cores, and a large privileged OS is attack surface. The hyperscalers
moved that work to dedicated hardware:

| Provider | System | What is offloaded |
|---|---|---|
| AWS | Nitro (since C5 in 2017) | VPC networking, EBS, instance storage, and management run on Nitro Cards; a Nitro Security Chip protects firmware; the KVM-based hypervisor only allocates CPU and memory |
| Azure | Azure Boost | Networking (the MANA adapter, up to 200 Gbps) and storage processing on dedicated hardware and an FPGA, with a Cerberus hardware root of trust |
| Google Cloud | Titanium | Networking and storage offload for third-generation and newer machine series (C3, C4, N4A, and others) and Hyperdisk |

Two consequences for users: nearly all of a host's cores are sold to
customers, and **bare metal instances** (`.metal` on AWS, C3 bare metal
on Google) can be offered with the same networking and storage, for
workloads that need their own hypervisor, hardware performance
counters, or licensing tied to physical cores (an EC2 bare metal
instance can take up to 20 minutes to become reachable, because the
whole server boots and verifies its hardware and firmware). **Nested
virtualization** (a hypervisor inside a VM) is supported on Google
Cloud and Azure, and on EC2 since February 2026, starting with C8i, M8i,
and R8i instances and later extended to more Intel-based families. On
EC2 it is off by default and enabled per instance
(`--cpu-options NestedVirtualization=enabled`).

### MicroVMs, sandboxes, containers, and isolates

A full VM boots a general-purpose kernel with dozens of emulated
devices, which takes seconds. Serverless platforms need thousands of
short-lived, mutually untrusted tenants per host, so lighter boundaries
appeared:

- **MicroVMs.** Firecracker, written in Rust, is a KVM-based virtual
  machine monitor with "only 5 emulated devices" (virtio network, block,
  and vsock, a serial console, and a minimal keyboard controller used to
  stop the VM). Each microVM still has its own kernel and the hardware
  isolation of a VM, but boots fast enough to create per tenant. Kata
  Containers runs ordinary container images inside microVMs; Cloud
  Hypervisor is a similar Rust VMM.
- **gVisor.** A user-space kernel written in Go that intercepts the
  application's system calls and implements them itself, so only a
  small, filtered set reaches the host kernel. It powers Cloud Run's
  first generation and GKE Sandbox.
- **Containers.** Namespaces and cgroups on a shared host kernel: very
  light, but a kernel vulnerability is shared by every container on the
  host (details in
  [container fundamentals](../../08-devops-and-deployment/docker/container-fundamentals.md)).
- **V8 isolates.** Separate JavaScript heaps inside one process, with no
  process or kernel per tenant at all; the trade-off is that only code
  for that runtime (JavaScript, or WebAssembly) can run.

![Diagram: five isolation boundaries from strongest to lightest. Virtual machine: CPU virtualization plus emulated devices, its own full guest kernel, starts in tens of seconds to minutes, used by EC2, Azure VMs and Compute Engine. MicroVM: CPU virtualization with only five devices, its own minimal kernel, under 125 ms with Firecracker, used by AWS Lambda, Fly.io and Kata. gVisor sandbox: a user-space kernel that intercepts syscalls so few reach the host, fast cold starts, used by Cloud Run first generation and GKE Sandbox. Container: namespaces and cgroups sharing the host kernel, milliseconds to seconds, used by Docker, ECS and Kubernetes. V8 isolate: separate heaps in one process sharing the runtime, milliseconds with no process start, used by Cloudflare Workers.](isolation-spectrum.svg)

The rule of thumb: code you did not write (customer plugins, user
scripts, CI jobs from forks) needs a VM-class boundary; your own services
can share a kernel.

### Noisy neighbors and steal time

Virtual machines on one host share more than the hypervisor divides
neatly: last-level CPU cache, memory bandwidth, the NIC, and local disks.
A neighbor that thrashes the cache or saturates memory bandwidth slows
you down even with "your" cores to yourself. When vCPUs are
**oversubscribed** (more vCPUs sold than physical threads, common on
shared-vCPU plans), your vCPU is sometimes ready to run but the
hypervisor is running someone else. Linux reports that time as **steal**
(`st` in `vmstat` and `top`, `%steal` in `mpstat`).

How providers and buyers deal with it:

- On a hyperscaler's fixed-performance instance, steal should sit near
  zero; sustained steal there is worth a support case or a stop and
  start onto another host.
- Budget providers sell **shared vCPU** plans (Hetzner's Cost-Optimized
  and Regular Performance lines, DigitalOcean's Basic Droplets) next to
  **dedicated vCPU** plans (Hetzner's General Purpose line,
  DigitalOcean's General Purpose and CPU-Optimized Droplets). Shared
  plans are cheaper and fine for light or bursty loads; pick dedicated
  for steady CPU-bound work.
- **Dedicated instances and dedicated hosts** keep other customers off
  your hardware entirely, for compliance or per-socket licensing, at a
  premium.

### Burstable instances and CPU credits

Burstable families sell a fraction of a CPU with the right to burst:
AWS T instances (T3, T3a, T4g, and the newer T8i and T9g), Azure's
B-series (such as Bsv2 and Bpsv2), and Google's E2 shared-core types.
AWS's [credit model](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-credits-baseline-concepts.html):

- **One CPU credit = one vCPU at 100% for one minute.** An instance earns
  credits continuously at a rate set by its size and spends them by
  using CPU; the baseline is the utilization at which the two balance.
- It can accrue at most 24 hours of earnings, and on T3, T3a, T4g, T8i,
  and T9g the balance survives for seven days after a stop.
- **Standard mode:** when credits run out, the instance comes down to
  its baseline. **Unlimited mode** (the default for those families):
  it keeps bursting on surplus credits, which later earnings pay back;
  if the 24-hour average stays above the baseline, the extra is billed
  per vCPU-hour.

| Type | vCPUs | Credits earned per hour | Maximum balance | Baseline per vCPU |
|---|---|---|---|---|
| `t4g.micro` | 2 | 12 | 288 | 10% |
| `t4g.small` | 2 | 24 | 576 | 20% |
| `t4g.medium` | 2 | 24 | 576 | 20% |
| `t4g.large` | 2 | 36 | 864 | 30% |
| `t4g.xlarge` | 4 | 96 | 2,304 | 40% |

Google's E2 shared-core types use a token bucket instead: `e2-micro`
exposes 2 vCPUs with a 0.25 fractional vCPU (12.5% per vCPU sustained)
and can burst to 100% for about 30 seconds, `e2-small` 0.5 and 60
seconds, `e2-medium` 1 and 120 seconds, with no charge for bursting.

![Diagram: a t3.small earns 24 credits per hour, has a 20% baseline per vCPU and holds at most 576 credits. Its balance starts at 300, rises by 18 per hour to 408 while idling at 5% CPU for 6 hours, then falls by 96 per hour during a batch job at 100% on both vCPUs and reaches zero at hour 10.25. In standard mode the balance stays at zero and CPU is throttled to the 20% baseline; in unlimited mode the instance keeps running at 100% on surplus credits, reaching minus 168 by hour 12.](cpu-credit-balance-timeline.svg)

**Worked example: is a `t4g.small` right?** It earns 24 credits per
hour, 576 per day.

```text
Admin dashboard: 8% average on 2 vCPUs, plus a 45-minute nightly report at 100%
  idle:   23.25 h x (2 x 0.08 x 60) = 23.25 x 9.6 = 223 credits
  report:  0.75 h x (2 x 1.00 x 60) = 0.75 x 120 =  90 credits
  total spend 313 per day  <  576 earned        -> burstable fits, with room

Small API: 35% steady on 2 vCPUs
  spend 2 x 0.35 x 60 = 42 per hour  >  24 earned per hour
  deficit 18 credits per hour = 432 per day = 7.2 vCPU-hours per day
  standard mode: throttled to 20% within hours of the balance running out
  unlimited mode: 7.2 vCPU-hours of surplus billed every day
  -> steady load above the baseline belongs on a fixed-performance type (m8g, c8g)
```

### Maintenance and live migration

Hosts need firmware updates and occasionally fail. Compute Engine can
**live migrate** a running VM to another host with a blackout "typically
much less than 1 second", for VMs whose host maintenance policy is
`MIGRATE`; VMs with GPUs, bare metal, and some other types are stopped
instead, with notice. Azure applies most host updates with
memory-preserving maintenance that pauses VMs briefly. AWS updates Nitro
hosts in place where it can and otherwise publishes **scheduled events**
(such as `instance-retirement`, `system-reboot`, and `instance-stop`) that
you can see and act on before the deadline. Either way, design for a VM
disappearing: run more than one and keep state off the instance.

## When to use and when not to use

| Need | Use | Avoid |
|---|---|---|
| A normal API or website you control | VMs or containers on VMs (fixed-performance instances) | Burstable instances for steady load |
| Light, spiky internal tools | Burstable instances or shared-vCPU plans | Paying for dedicated cores that idle |
| Running code your customers or strangers wrote | MicroVMs (Firecracker, Kata) or gVisor, or one VM per tenant | Plain containers on a shared kernel |
| Thousands of short functions per host | MicroVMs or V8 isolates (via a platform such as Lambda or Workers) | Full VMs per function |
| Your own hypervisor, hardware counters, or per-socket licensing | Bare metal instances or dedicated hosts | Nested virtualization for performance-sensitive work |
| On-premises virtualization | Proxmox VE, Hyper-V, or VMware ESXi on your own hardware | Desktop (type 2) hypervisors for servers |
| Compliance that forbids shared hardware | Dedicated instances or hosts | Assuming VM isolation alone satisfies the auditor |

## Practical examples

### Find out what you are running on

```bash
# virt-inspect.sh: hypervisor, platform, and nested-virtualization support (read-only)
systemd-detect-virt                              # amazon, kvm, microsoft, xen, none
lscpu | grep -iE 'hypervisor|virtualization'     # "Hypervisor vendor: KVM" inside a VM
cat /sys/devices/virtual/dmi/id/sys_vendor       # "Amazon EC2", "Google", "Microsoft Corporation"
grep -cE 'vmx|svm' /proc/cpuinfo                 # >0: this VM can run its own hypervisor
ls -l /dev/kvm 2>/dev/null || echo "no /dev/kvm: KVM not available here"
```

### Measure steal time

```bash
# Five one-second samples; the last column (st) is time stolen by the hypervisor
vmstat 1 5

# Per vCPU: is one vCPU starved, or all of them?
mpstat -P ALL 1 3
```

Example output of `vmstat` on an oversubscribed shared-vCPU VM:

```text
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 3  0      0 412308  60212 980112    0    0     0    12  912 1420 41  6 18  0 35  0
 4  0      0 411980  60212 980120    0    0     0     8  950 1502 38  7 21  0 34  0
```

`st` around 35 means a third of the time your vCPUs wanted to run, the
hypervisor ran someone else. On a fixed-performance cloud instance it
should be close to 0; on a burstable instance that has run out of
credits, the throttling also shows up here.

### Watch and change CPU credits

```bash
# Credit balance over the last six hours (lowest value in each 5-minute period)
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 --metric-name CPUCreditBalance \
  --dimensions Name=InstanceId,Value=i-0123456789abcdef0 \
  --start-time "$(date -u -d '-6 hours' +%FT%TZ)" --end-time "$(date -u +%FT%TZ)" \
  --period 300 --statistics Minimum --output table

# Which mode is it in?
aws ec2 describe-instance-credit-specifications --instance-ids i-0123456789abcdef0

# Switch to standard: throttle at baseline instead of paying for surplus credits
aws ec2 modify-instance-credit-specification \
  --instance-credit-specifications 'InstanceId=i-0123456789abcdef0,CpuCredits=standard'
```

The related metrics are `CPUCreditUsage`, `CPUSurplusCreditBalance`
(surplus spent in unlimited mode), and `CPUSurplusCreditsCharged` (the
surplus you will be billed for).

### A burstable admin instance with an early warning

```hcl
# infra/admin-instance.tf: a burstable admin box in standard credit mode, with an alarm before credits run out
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

# Latest Amazon Linux 2023 AMI for Arm, published by AWS as a public SSM parameter
data "aws_ssm_parameter" "al2023_arm64" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64"
}

resource "aws_instance" "admin" {
  ami           = data.aws_ssm_parameter.al2023_arm64.value
  instance_type = "t4g.small"

  # standard: throttle to the 20% baseline when credits run out instead of billing surplus credits
  credit_specification {
    cpu_credits = "standard"
  }

  tags = {
    Name = "taskflow-admin"
  }
}

resource "aws_cloudwatch_metric_alarm" "cpu_credits_low" {
  alarm_name          = "taskflow-admin-cpu-credits-low"
  alarm_description   = "CPU credits nearly spent: the instance will soon be held at its baseline"
  namespace           = "AWS/EC2"
  metric_name         = "CPUCreditBalance"
  dimensions          = { InstanceId = aws_instance.admin.id }
  statistic           = "Minimum"
  period              = 300
  evaluation_periods  = 3
  comparison_operator = "LessThanThreshold"
  threshold           = 60 # 2.5 hours of earnings at 24 credits per hour
}
```

`terraform validate` passes with AWS provider 6.x. Add `alarm_actions`
with an SNS topic ARN to page someone; the alarm alone only changes state.

### Check for scheduled maintenance

```bash
# Instances with upcoming scheduled events (reboots, retirements, stops)
aws ec2 describe-instance-status --include-all-instances \
  --query "InstanceStatuses[?Events].[InstanceId, Events[0].Code, Events[0].NotBefore]" \
  --output table
```

An `instance-retirement` or `instance-stop` event on an EBS-backed
instance is handled by stopping and starting it yourself before the
deadline, which moves it to healthy hardware; instance store data is
lost when it stops.

## Best practices

- Use fixed-performance instances for steady production load; keep
  burstable types for spiky, mostly idle work, and alarm on the credit
  balance.
- Prefer standard credit mode where a slowdown is acceptable and an
  unexpected bill is not; prefer unlimited where latency matters more,
  and watch `CPUSurplusCreditsCharged`.
- Monitor steal time and treat sustained steal on a fixed-performance
  instance as a hardware or placement problem.
- Isolate untrusted code with microVMs, gVisor, or separate VMs, never
  with plain containers alone.
- Use bare metal only for a concrete need: your own hypervisor,
  performance counters, or licensing.
- Run at least two instances in different zones, so a maintenance event
  or a failed host never takes the service down.
- Keep instances replaceable (images or cloud-init), so a retirement
  notice is a routine replacement.

## In production

- **The API slows to a crawl every afternoon on a small instance.**
  *Detect:* `CPUCreditBalance` reaches zero shortly before; CPU flattens
  at the baseline percentage. *Cause:* a burstable instance in standard
  mode carrying steady load above its baseline. *Fix:* move to a
  fixed-performance type, or switch to unlimited as a stopgap and watch
  the surplus charges.
- **The bill shows unexpected T-instance CPU credit charges.**
  *Detect:* `CPUSurplusCreditsCharged` is non-zero; the cost explorer
  line "CPU Credits" grows. *Cause:* unlimited mode (the default) with a
  24-hour average above baseline. *Fix:* rightsize to a fixed-performance
  type or set standard mode where throttling is acceptable.
- **Latency is noisy on a budget VPS.**
  *Detect:* `vmstat` shows `st` regularly above 10%. *Cause:* an
  oversubscribed shared-vCPU host. *Fix:* move to a dedicated-vCPU plan
  or another provider's fixed-performance instance.
- **A VM restarted overnight without a deploy.**
  *Detect:* the provider's event history shows a scheduled event or a
  host failure; on AWS, `describe-instance-status` listed one.
  *Cause:* host maintenance or retirement. *Fix:* subscribe to
  maintenance notifications, run at least two instances, and make the
  service start cleanly on boot.
- **A security review blocks a feature that runs customer scripts.**
  *Detect:* customer code would run in containers on shared nodes.
  *Cause:* containers share the host kernel, so one kernel exploit
  reaches every tenant. *Fix:* run that code in Firecracker or Kata
  microVMs, gVisor, or a managed sandbox.
- **A nested VM or emulator is extremely slow in CI.**
  *Detect:* `grep -c vmx /proc/cpuinfo` returns 0 in the CI VM.
  *Cause:* no hardware virtualization exposed, so the emulator runs in
  pure software. *Fix:* an instance type that supports nested
  virtualization, or a bare metal runner.

## Important terminology

- **Hypervisor / VMM:** software that creates and runs virtual machines
  and isolates them from each other.
- **Type 1 / type 2:** a hypervisor on the hardware itself, or one
  running as an application on a host OS.
- **VM exit:** a trap from guest code to the hypervisor for a privileged
  operation.
- **EPT / NPT:** hardware second-level page tables that map guest memory
  to host memory.
- **Paravirtualization / virtio:** guest drivers that cooperate with the
  hypervisor instead of driving emulated hardware.
- **SR-IOV:** a physical device presenting slices of itself directly to
  VMs.
- **Dom0 / root partition:** the privileged management VM in Xen and
  Hyper-V.
- **Nitro Cards:** AWS hardware that handles networking, storage, and
  management outside the host CPU.
- **MicroVM:** a minimal VM with few devices that boots in milliseconds.
- **Steal time:** time a vCPU was ready to run but the hypervisor ran
  something else.
- **CPU credit:** one vCPU at 100% for one minute on a burstable instance.
- **Live migration:** moving a running VM to another host with a brief
  pause.

## Common mistakes and misconceptions

- Believing VMs are slow: CPU-bound code runs close to bare-metal speed;
  I/O paths are where overhead lived, and modern clouds offloaded them.
- Treating containers as a security boundary equal to VMs.
- Running a production API on a burstable instance and load testing it
  only while it still had credits.
- Assuming unlimited mode is free bursting; sustained use above the
  baseline is billed.
- Ignoring steal time when comparing budget providers.
- Thinking bare metal is always faster: on modern offloaded platforms the
  difference for most applications is small, and you lose some
  conveniences.
- Assuming a VM never moves or restarts.

## Revision questions

1. What do VT-x or AMD-V and EPT or NPT each solve, and why do VM exits
   matter for performance?
2. How does KVM differ from Xen in where device emulation runs?
3. What did AWS move out of Dom0 with Nitro, and what are two benefits?
4. Why does Firecracker boot so much faster than a normal VM, and why is
   it still stronger isolation than a container?
5. Calculate: a `t4g.medium` (24 credits per hour, 2 vCPUs) runs at 30%
   on both vCPUs all day. How many credits does it lose per hour, and
   what happens in standard mode? (Spends 2 x 0.30 x 60 = 36; deficit
   12 per hour; once the balance is gone it is held at its 20% baseline.)
6. What does `st` in `vmstat` measure, and what values should worry you?
7. Which isolation boundary would you choose for running user-submitted
   code, and why?
8. When is a bare metal instance worth it?

## Further learning

- [The Security Design of the AWS Nitro System](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-nitro-system-journey.html)
- [Firecracker](https://firecracker-microvm.github.io/)
- [Key concepts for burstable performance instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-credits-baseline-concepts.html)
- [Azure Boost overview](https://learn.microsoft.com/en-us/azure/azure-boost/overview)
- [Compute Engine live migration](https://docs.cloud.google.com/compute/docs/instances/live-migration-process)
- [gVisor documentation](https://gvisor.dev/docs/)
- [KVM](https://www.linux-kvm.org/page/Main_Page)
- Next: [web servers, application servers, and tuning](web-servers-and-application-servers.md). Back to the [servers overview](../servers.md).
