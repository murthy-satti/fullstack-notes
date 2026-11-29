# Servers

A server is a program that listens on a network address and answers
requests, and, by extension, the machine that program runs on. The word
covers several layers at once: the TaskFlow API process on
`127.0.0.1:3001`, the nginx web server in front of it, the OS and its
kernel limits, the virtual machine, the physical host and hypervisor it
shares with other customers, and the data center, zone, and region
around that host. Knowing which layer you are talking about turns vague
questions ("is the server slow?") into answerable ones ("is the event
loop saturated, or is the instance out of CPU credits?").

## What servers provide

- **A long-running process with an address:** an application server
  (Node.js, Gunicorn, Puma, Tomcat, Kestrel, PHP-FPM) that accepts
  connections on a port and keeps state such as connection pools warm
  between requests.
- **Dedicated, sized resources:** a known number of vCPUs, GiB of memory,
  disk throughput, and network bandwidth that you choose, measure, and
  pay for, instead of per-request limits set by a platform.
- **Control over the whole stack:** the operating system, kernel
  settings, web server, runtime version, and process model are yours to
  pick and tune.
- **A location:** a region and zone that decide latency to users,
  which laws apply to the data, and which failures take you down.
- **Many ways to buy it:** shared hosting, a VPS, a cloud instance,
  dedicated or bare-metal machines, or your own hardware in colocation,
  each with a different split of work between you and the provider.

## How a typical server works

1. A client resolves `api.example.com` and opens an HTTPS connection to
   the server's public address on port 443.
2. The kernel accepts the TCP connection into the listen queue of the
   socket that nginx owns; nginx terminates TLS and applies limits.
3. nginx proxies the request over loopback to one of two TaskFlow API
   processes, each a Node.js event loop supervised by systemd.
4. The process runs Express handlers, waits on MongoDB, and writes a JSON
   response. Every step consumes kernel resources: file descriptors,
   socket buffers, memory, and CPU time.
5. Those resources come from a virtual machine (for example a
   `c8g.large`: 2 vCPUs, 4 GiB) that a hypervisor carves out of a much
   larger physical host.
6. The host lives in a rack in a data center with redundant power,
   cooling, and network links, inside one Availability Zone of a region.

![Diagram: a client's HTTPS request passes down seven layers: nginx on port 443 terminating TLS and proxying over loopback; the TaskFlow API as two Node.js processes on ports 3001 and 3002 under systemd; kernel limits such as sockets, file descriptors, conntrack and memory; Ubuntu 26.04 LTS; a c8g.large VM with 2 vCPUs, 4 GiB, a network disk and a virtual NIC; the hypervisor and shared physical host; and the data center in an Availability Zone in a region. Dashed lines map each layer to the lesson that covers it.](servers-overview.svg)

## Practical example

The first questions on any unfamiliar machine are: what hardware do I
really have, is it virtual, and what is listening? These commands only
read state, so they are safe on production:

```bash
# whoami-server.sh: hardware, virtualization, OS, and listeners at a glance
nproc                                          # vCPUs this OS can use
lscpu | grep -E 'Model name|Thread\(s\) per core|Core\(s\) per socket|Socket|NUMA node\(s\)'
free -h                                        # read the "available" column
lsblk -d -o NAME,SIZE,ROTA,MODEL               # ROTA=0 means SSD/NVMe
systemd-detect-virt                            # kvm, amazon, microsoft, none, ...
. /etc/os-release && echo "$PRETTY_NAME"
sudo ss -tlnp                                  # listening TCP sockets and their processes

# On EC2: ask the instance metadata service (IMDSv2 needs a session token)
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
for p in instance-type placement/availability-zone placement/availability-zone-id; do
  printf '%s: ' "$p"
  curl -s -H "X-aws-ec2-metadata-token: $TOKEN" "http://169.254.169.254/latest/meta-data/$p"
  echo
done
```

Example output on a Graviton instance (trimmed):

```text
2
Model name:            Neoverse-V2
Thread(s) per core:    1
Core(s) per socket:    2
Socket(s):             1
NUMA node(s):          1
amazon
Ubuntu 26.04 LTS
instance-type: c8g.large
placement/availability-zone: us-east-1a
placement/availability-zone-id: use1-az4
```

`Thread(s) per core: 1` tells you each vCPU is a whole core here; on an
Intel `m7i.large` the same command shows 2, because two vCPUs share one
core. The zone ID (`use1-az4`) names the same physical zone in every AWS
account; in a few older regions such as `us-east-1`, accounts created
before November 2025 map names like `us-east-1a` to zones independently,
so compare IDs, not names, across accounts.

## Servers topic map

**The machine and where it lives**

- [Server hardware and sizing](servers/server-hardware-and-sizing.md):
  cores, threads, caches, memory, NICs, reading an instance name, sizing
  TaskFlow from measured numbers, and data centers, regions, zones, and
  latency by distance.
- [Virtualization and hypervisors](servers/virtualization-and-hypervisors.md):
  KVM, Xen, Nitro, Hyper-V, Firecracker, noisy neighbors, burstable CPU
  credits, and VMs vs containers vs isolates.

**The software on it**

- [Web servers, application servers, and tuning](servers/web-servers-and-application-servers.md):
  process models, Node.js, Gunicorn, Uvicorn, Puma, Tomcat, Kestrel,
  PHP-FPM, worker-count math, and the kernel limits that cap a busy
  server (file descriptors, backlog, ephemeral ports, conntrack, OOM).

**Buying one**

- [Where to get a server](servers/where-to-get-a-server.md): shared
  hosting to bare metal, hyperscalers to budget clouds, instance
  families, Arm vs x86, purchase models, and choosing the operating
  system.
- [Hosting a server at home](servers/hosting-a-server-at-home.md):
  homelab hardware and power, CGNAT and dynamic DNS, and exposing
  services safely with Cloudflare Tunnel, Tailscale, or a VPS relay.

**Review:** [interview questions and answers](servers/interview-questions-and-answers.md) · [cheat sheet](servers/cheat-sheet.md)

## Developer perspective and common misconceptions

You rarely touch physical hardware, but its shape leaks into your code:
a single-threaded Node.js process uses one core no matter how many the
VM has, a burstable instance slows down when its credits run out, and a
region on another continent adds a fixed 100 ms or more to every round
trip. Operating a server day to day (SSH, systemd, firewalls,
troubleshooting) is covered in
[Linux server operations](../08-devops-and-deployment/linux-server-operations.md);
choosing between VMs, containers, and functions in
[hosting and cloud platforms](../08-devops-and-deployment/hosting-and-platforms.md).

- "A vCPU is a core." On most Intel and AMD instances it is one hardware
  thread, half a core; on Graviton, Cobalt, and Axion it is a full core.
- "Bigger instances scale linearly." Shared caches, memory bandwidth,
  locks, and a single-threaded runtime often stop that well before the
  vCPU count suggests.
- "The cloud has no servers." Serverless platforms still run on servers;
  you just do not size, patch, or pay for them while idle.
- "A web server and an application server are the same thing." nginx
  handles connections, TLS, and static files; the app server runs your
  code. They fail and scale differently.

## Further learning

- [Amazon EC2 instance type naming conventions](https://docs.aws.amazon.com/ec2/latest/instancetypes/instance-type-names.html)
- [Instance metadata service (IMDSv2)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)
- [Linux kernel documentation: sysctl for /proc/sys/net](https://docs.kernel.org/admin-guide/sysctl/net.html)
- [Ubuntu Server documentation](https://ubuntu.com/server/docs)
- Start with [server hardware and sizing](servers/server-hardware-and-sizing.md)
