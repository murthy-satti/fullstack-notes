# Developer and Budget Clouds

Outside the three hyperscalers there is a large market of simpler,
cheaper providers. **Developer clouds** (DigitalOcean, Akamai Cloud,
Vultr) sell a short, clear product list: VMs, managed Kubernetes,
managed databases, and object storage, with bandwidth included.
**Budget and bare-metal hosts** (Hetzner, OVHcloud, Scaleway) sell raw
compute and dedicated servers at the lowest prices per core, mostly from
European data centres. **Oracle Cloud** gives away the most generous
always-free capacity, and **Cloudflare** has grown from a CDN into a
platform for running code, storing objects, and hosting SQLite databases
at the edge.

This lesson explains why these providers are cheaper, what each one
sells and what each product is used for, where git-push platforms and
self-hosted PaaS tools fit, which other clouds are worth knowing, and
which provider to pick for which situation. Platforms such as Render,
Fly.io, and Railway are compared in depth in
[running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md);
the VM options across every provider are in
[where to get a server](../servers/where-to-get-a-server.md).

## Why it matters

For a side project, a startup's first year, or a steady workload with
heavy traffic, a hyperscaler is often the most expensive and most
complicated option. A single VM on AWS also pulls in a VPC, a public
IPv4 charge, EBS, and per-GB egress, while a developer cloud bundles a
VM, disk, IPv4, and terabytes of transfer into one flat monthly line.
Choosing the right tier of provider can cut a small bill by a large
factor and remove a lot of configuration.

The trade-offs are real, though: fewer regions and managed services,
weaker support at the low end, thinner compliance programmes, and, in
2026, sharp price rises at some budget hosts. Knowing exactly what each
provider offers lets you take the savings without discovering a missing
piece in production.

## Real-world usage

- **Budget prices moved in 2026.** Hetzner announced on 23 February 2026
  that
  [prices would rise from 1 April for existing and new products](https://www.hetzner.com/pressroom/statement-price-adjustment),
  citing hardware and operating costs, and heise reported a
  [second, larger increase for new orders on 15 June 2026](https://heise.de/-11333037)
  (on average roughly 99% in Germany and 158% in the US). OVHcloud first
  said it would limit increases for 2026-2028 deployments to 9-11% on
  average, then revised prices again, citing memory that costs six times
  more than a year earlier: its newest Public Cloud instances now
  [bill local storage and the public IPv4 address separately](https://us.ovhcloud.com/resources/blog/public-cloud-the-end-of-all-inclusive-pricing/)
  (1.4% to 21.9% more), and
  [recent dedicated server generations](https://us.ovhcloud.com/resources/blog/dedicated-servers-price-change-for-the-second-half-of-2026/)
  rose for new orders from August 2026 and for existing subscriptions
  renewing from 1 October 2026.
- **The edge became a full platform.** Cloudflare made
  [Containers and Sandboxes generally available](https://developers.cloudflare.com/changelog/post/2026-04-13-containers-sandbox-ga/)
  on 13 April 2026, so workloads that need a full Linux container can now
  run next to Workers, R2, and D1.
- **Always free, with conditions.** Oracle's
  [Always Free resources](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
  include Arm capacity equal to 2 OCPUs and 12 GB of memory and 10 TB of
  outbound data a month, but Oracle may reclaim instances that stay idle
  for seven days.
- **Self-hosted PaaS matured.** Coolify shipped its first stable v4
  release in April 2026 and released
  [v4.7.9 on 26 November 2026](https://github.com/coollabsio/coolify/releases);
  Dokku and CapRover also shipped releases in October and November 2026.

**Popular tools and providers:** DigitalOcean, Akamai Cloud (Linode),
Vultr, Hetzner, OVHcloud, Scaleway, Oracle Cloud, Cloudflare, Render,
Fly.io, Railway, Vercel, Netlify, Coolify, Dokku, CapRover, and the CLIs
`doctl`, `hcloud`, `linode-cli`, `vultr-cli`, and `wrangler`.

## How it works

### Why they cost less

Budget providers are not cheaper by magic; they make different
trade-offs:

- **Fewer, simpler products.** A dozen services instead of hundreds
  means less engineering and less to support.
- **Bundled bandwidth.** Many own their networks and peer heavily, so
  they include terabytes of transfer per server instead of metering
  every GB; hyperscaler egress is often the largest saving.
- **Less built-in redundancy.** A VM usually lives in one data centre
  with local NVMe; multi-zone failover, if offered, is your job.
- **Cheaper locations and owned hardware.** Hetzner, for example, runs
  its own data centres in Germany and Finland.
- **Lean support.** Ticket-based support with community docs, rather
  than 24/7 phone lines and account managers.
- **Flat monthly pricing with an hourly cap.** Easy to predict, but you
  pay for the size you picked, not for actual use.

The 2026 memory shortage showed the flip side: providers that buy
hardware closer to the open market passed component price rises on
quickly, while hyperscaler list prices barely moved.

### Developer clouds

**DigitalOcean** is the classic developer cloud, known for simple
pricing, clear documentation, and a generous transfer allowance.

- Droplets: VMs (basic, general purpose, CPU- and memory-optimised),
  used for web servers, APIs, and small databases.
- GPU Droplets and an AI platform: inference and agent workloads.
- App Platform: a PaaS for code or containers, used for apps without
  server management.
- DigitalOcean Kubernetes (DOKS): managed Kubernetes for container
  fleets.
- Functions: serverless functions for webhooks and small jobs.
- Spaces: S3-compatible object storage with a built-in CDN, used for
  uploads, assets, and backups; Volumes for block storage and Network
  File Storage for NFS.
- Managed Databases: PostgreSQL, MySQL, MongoDB, Valkey, Kafka, and
  OpenSearch.
- Load Balancers, VPC, Cloud Firewalls, Container Registry, Monitoring,
  and Uptime checks.

**Akamai Cloud (formerly Linode)** combines Linode's developer cloud with
Akamai's CDN and security edge.

- Linodes: shared CPU, dedicated CPU, high-memory, and GPU instances.
- Linode Kubernetes Engine (LKE): managed Kubernetes.
- Object Storage, Block Storage, and Backups.
- NodeBalancers (load balancers), Cloud Firewall, VPC, and DNS Manager.
- Akamai Functions: WebAssembly functions at the edge, from the Fermyon
  acquisition.
- GPU instances for AI inference, a newer and smaller part of the
  product line.
- Typical use: apps that want cheap compute plus a strong CDN and DDoS
  protection from the same vendor.

**Vultr** emphasises many locations and a wide range of hardware.

- Cloud Compute: shared and optimised (CPU, memory, storage) VMs.
- Bare Metal: dedicated servers billed hourly or monthly.
- Cloud GPU: NVIDIA and AMD GPUs for AI and rendering.
- Vultr Kubernetes Engine, S3-compatible Object Storage, Block Storage,
  Load Balancers, and VPC.
- Managed Databases: PostgreSQL, MySQL, Kafka, and an in-memory cache.
- Typical use: latency-sensitive apps near users in many cities, and
  GPU workloads without hyperscaler contracts.

### Budget and bare-metal hosts

**Hetzner** (Germany) is known for the lowest prices per core and very
large traffic allowances, from its own data centres in Falkenstein,
Nuremberg, and Helsinki, plus locations in Ashburn, Hillsboro, and
Singapore.

- Cloud servers: shared vCPU on x86 and Arm (Ampere), and dedicated
  vCPU; used for web servers, APIs, CI runners, self-hosted tools.
- Dedicated root servers (and a server auction of used machines): whole
  machines for databases, game servers, and heavy steady workloads.
- Storage Box: cheap SFTP, SMB, and BorgBackup-compatible storage for
  backups.
- Object Storage: S3-compatible buckets in Falkenstein, Nuremberg, and
  Helsinki.
- Volumes, Load Balancers, Firewalls, private Networks, and Primary IPs.
- Caveats: 2026 price rises and periods of limited availability for new
  cloud servers; no managed databases; few regions; support by ticket;
  no snapshots or backups for Volumes (see
  [storage options across providers](../storage/storage-options-across-providers.md)).

**OVHcloud** (France) is one of Europe's largest cloud providers, with its own
servers, water-cooled data centres, and network.

- VPS: low-cost virtual servers.
- Public Cloud: instances, Managed Kubernetes, S3-compatible Object
  Storage, Block Storage, managed databases, and AI endpoints.
- Bare Metal: dedicated servers, including the budget Kimsufi and So
  You Start lines.
- Hosted Private Cloud: dedicated virtualisation environments for
  enterprises.
- Anti-DDoS protection and traffic included on most servers.
- Typical use: European data residency, steady workloads on dedicated
  hardware, and SecNumCloud-qualified offers for French public-sector
  rules.

**Scaleway** (France) is a European cloud with a modern serverless
range.

- Instances (including cost-optimised types) and Elastic Metal bare
  metal.
- Apple silicon: Mac mini machines by the hour, used for iOS builds and
  CI.
- Kubernetes Kapsule, Serverless Containers, Functions, and Jobs.
- Object Storage (with a cold-storage class), Block Storage, managed
  PostgreSQL and MySQL.
- Generative APIs: hosted open-weight models.
- Regions in Paris, Amsterdam, and Warsaw.

### Oracle Cloud's Always Free tier

Oracle Cloud Infrastructure is an enterprise cloud, but its
[Always Free](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
resources make it popular with learners and hobbyists: two AMD micro VMs,
Ampere A1 Arm capacity of 2 OCPUs and 12 GB of memory, 200 GB of block
storage, 20 GB of object storage, two Autonomous AI Databases, one
flexible load balancer, and 10 TB of outbound data a month. Use it for a
personal API, a Minecraft-style game server, or a learning Kubernetes
cluster. The catches: free compute must live in your home region,
capacity there can run out ("out of host capacity"), and instances idle
for seven days (95th-percentile CPU under 20%, network under 20%, and on
A1 shapes memory under 20%) may be reclaimed.

### Cloudflare as a platform

Cloudflare runs one network in hundreds of cities and lets you run code
and store data on it:

- Workers: JavaScript, TypeScript, Python, or WebAssembly in V8
  isolates at every location; used for APIs, redirects, auth checks,
  and full-stack apps (see [edge compute](../cdn/edge-compute.md)).
- Workers static assets (and Pages): static and SPA hosting.
- R2: S3-compatible object storage with no egress fees; used for
  uploads, media, and backups served to the internet.
- D1: serverless SQLite databases; used for app data that fits a
  single-writer relational model.
- KV and Durable Objects: a global key-value cache, and strongly
  consistent per-object state for chat rooms, counters, and
  coordination.
- Queues, Hyperdrive (pooling and caching connections to an existing
  PostgreSQL or MySQL), Workers AI, Images, and Stream.
- Containers: full Linux containers controlled from a Worker (GA in
  April 2026).

Its limits are the runtime model: Workers are not a full Node.js server
(drivers that need raw TCP must be adapted), and D1 is SQLite, not a
replacement for a large PostgreSQL cluster.

### Git-push platforms, briefly

Render, Fly.io, Railway, Heroku, Vercel, and Netlify run your code with
almost no operations; they differ in pricing model (per instance,
per-second usage, or per request), sleep behaviour, regions, and limits.
Heroku moved to a sustaining-engineering model in February 2026. All of
them are compared with numbers in
[running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md)
and
[hosting websites and frontends](../../08-devops-and-deployment/hosting-and-platforms/hosting-websites-and-frontends.md).

### Self-hosted PaaS on your own server

![Diagram: a self-hosted PaaS on one VPS. A developer git pushes directly to the server for Dokku, or to a Git host whose webhook triggers Coolify or CapRover. Inside the VPS, the PaaS tool builds an image from a Dockerfile or buildpacks, deploys it, and can roll back, and configures a reverse proxy (Traefik, Caddy, or nginx) that routes by host name and obtains Let's Encrypt certificates. Users send HTTPS on port 443 to the proxy, which forwards to the taskflow-api container and the taskflow-web static build; a MongoDB container holds the data. Everything runs on Docker Engine on an Ubuntu LTS host you patch, and the database is backed up to S3-compatible storage such as R2, B2, or Hetzner Object Storage. OS patches, backups and restore tests, and monitoring stay yours, and one VM is a single point of failure.](self-hosted-paas-on-a-vps.svg)

A self-hosted PaaS gives you git-push deploys, automatic TLS, and
one-click databases on a VPS you rent anywhere:

| Tool | What it is | Best for |
|---|---|---|
| [Coolify](https://coolify.io/docs/) | Web dashboard that builds from Git (webhooks), deploys Docker or Compose apps behind Traefik or Caddy, manages databases and backups, and can drive several servers | Teams that want a Heroku- or Vercel-like UI on their own servers |
| [Dokku](https://dokku.com/docs/) | A command-line "mini Heroku" on one host: `git push dokku main` builds with buildpacks or a Dockerfile behind nginx, with plugins for databases and Let's Encrypt | Developers comfortable with SSH who want minimal moving parts |
| [CapRover](https://caprover.com/docs/) | Web UI and CLI on Docker Swarm with nginx, one-click apps, and multi-node clusters | Small clusters of a few servers |

All three were actively released in late 2026. They remove the platform
markup, not the operations: the server, its patches, its disk, and its
backups are still yours.

### Other clouds worth knowing

- **IBM Cloud:** known for regulated industries (a financial-services
  framework), Red Hat OpenShift, IBM Z and Power systems, and watsonx AI.
- **Alibaba Cloud:** China's largest cloud and fourth worldwide in
  Gartner's 2024 IaaS ranking (7.2%); the usual choice for serving users
  inside mainland China, alongside Huawei Cloud and Tencent Cloud.
- **GPU neoclouds** (CoreWeave, Nebius, Lambda, Crusoe): large GPU
  clusters for AI training and inference, growing faster than the rest
  of the market.

### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| DigitalOcean | Developer cloud | VMs, or apps on App Platform | Manual, autoscaling node pools, App Platform | Flat monthly with an hourly cap, transfer included | Credits for new users | Simplicity, docs, managed DBs | Fewer regions and services | Low |
| Akamai Cloud | Developer cloud plus CDN | VMs, LKE | Manual, LKE autoscaler | Flat monthly, transfer included | Credits for new users | CDN and security from one vendor | Smaller managed-service list | Low |
| Vultr | Developer cloud, many locations | VMs, bare metal | Manual, VKE | Hourly with monthly cap | Promotional credits | Locations, GPUs, bare metal | Lean support | Low |
| Hetzner | Budget and dedicated host | Everything above the hardware | Manual | Monthly with hourly cap; large transfer allowance | No | Lowest cost per core (still, after 2026 rises) | Few regions, no managed DBs, availability limits | Low |
| OVHcloud | European cloud and bare metal | VPS, servers, or Public Cloud services | Manual, Managed Kubernetes | Monthly; traffic included on most servers | Varies by product | EU residency, SecNumCloud offers, anti-DDoS | Console complexity, support varies | Low |
| Scaleway | European cloud with serverless | Instances or serverless | Serverless autoscaling, Kapsule | Per second or per hour | Varies by product | Serverless range, Mac minis | Three regions | Low to medium |
| Oracle Cloud | Enterprise cloud with Always Free | VMs, networks | Instance pools | Hourly; 10 TB monthly egress allowance | Always Free + $300 trial | Free Arm capacity, low egress | Capacity limits, idle reclamation | Low to medium |
| Cloudflare | Edge platform | Code and bindings | Automatic, global | Requests and CPU time; R2 storage with no egress fee | Generous free plans | Global edge, no egress fees | Runtime limits, SQLite-scale database | Medium |
| Self-hosted PaaS | Coolify, Dokku, CapRover on a VPS | The server and the tool | Manual, add servers | VPS price only | Open source | Git-push deploys at VPS cost | You run and back up everything | Low |

## When to use and when not to use

Use these providers when the stack is simple (a container, a database,
object storage), the team is small or cost-driven, traffic is steady or
bandwidth-heavy, or you want predictable flat bills. Use Cloudflare
when the work is close to the user or egress dominates.

Avoid them when you need a broad set of managed services, many regions
with zone-level redundancy, enterprise support contracts, or compliance
programmes and contracts that only the hyperscalers offer (for example a
HIPAA BAA, unless the provider's own documentation says it signs one).
Avoid building a production business on a free tier.

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | Cloudflare free plan for the frontend and API, or Oracle Always Free | A small Hetzner or DigitalOcean VM with Coolify | Zero or near-zero bill; the VM teaches operations |
| Early startup | DigitalOcean (App Platform, managed PostgreSQL or MongoDB, Spaces) | Render or Railway | Managed basics, predictable bills, easy to leave later |
| Steady high traffic | Hetzner or OVHcloud dedicated servers behind a load balancer | DigitalOcean or Vultr with reserved capacity | Lowest cost per core and bundled transfer, if you can operate it |
| Spiky traffic | Cloudflare Workers, or Scaleway Serverless Containers | DigitalOcean Functions | Scale with requests; no idle servers |
| Global audience | Cloudflare in front, origin on Vultr or Akamai near users | DigitalOcean in two regions | Edge caching and many locations |
| Compliance-heavy | Stay on a hyperscaler under its BAA and certifications; for EU sovereignty, OVHcloud's SecNumCloud offers or Scaleway | A sovereign cloud | Budget hosts rarely offer the contracts auditors ask for |
| Heavy egress, large files | Cloudflare R2 behind the CDN, or Hetzner with its traffic allowance | Oracle Cloud with 10 TB free egress | Egress fees dominate large-file workloads |
| Team with no ops people | DigitalOcean App Platform, Render, or Railway | Cloudflare Workers | Nobody patches servers; avoid self-hosted PaaS without an owner |

![Diagram: decision tree for a developer or budget cloud. If only static files or light edge logic are needed, use Cloudflare Workers and R2, or Vercel or Netlify for frontends. Otherwise, if you want git-push deploys and no servers to run, use a PaaS such as Render, Fly.io, or Railway, or a self-hosted PaaS such as Coolify or Dokku on a VPS. Otherwise, if you need an always-free VM for learning or a hobby, use Oracle Cloud Always Free with Arm A1 capacity, knowing idle instances may be reclaimed. Otherwise, if the load is steady with heavy traffic and you can run Linux, use Hetzner or OVHcloud cloud or dedicated servers. Otherwise, if you need an EU-only provider or Apple silicon Macs, use Scaleway or OVHcloud. Otherwise the default is DigitalOcean, Akamai Cloud, or Vultr for managed basics and many regions. On every branch, check regions, support hours, compliance needs, and 2026 price changes.](budget-cloud-decision-tree.svg)

**Cheaper to more expensive for an always-on small API** (relative,
late 2026): Oracle Always Free < a Hetzner or OVHcloud VPS with
self-hosted PaaS < DigitalOcean, Vultr, or Akamai VMs < the same
providers' managed app platforms and databases < git-push PaaS
(Render, Railway, Fly.io) < hyperscaler VMs with their metered extras.
Cloudflare Workers sit at the bottom for low traffic and grow with
requests. Re-check budget hosts' prices before committing: several
changed more than once in 2026.

## Practical examples

### One cloud-init file for any provider

Every provider here accepts **cloud-init** user data, so one file
provisions a hardened Docker host on any of them. cloud-init requires
`#cloud-config` as the very first line:

```yaml
#cloud-config
# cloud-init.yaml: first boot of a TaskFlow API server on any provider that supports cloud-init
users:
  - name: ops
    groups: [sudo]
    shell: /bin/bash
    sudo: "ALL=(ALL) NOPASSWD:ALL"
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAI<public-key> ops@example.com
ssh_pwauth: false
disable_root: true
package_update: true
package_upgrade: true
packages: [docker.io, ufw, unattended-upgrades]
write_files:
  - path: /etc/taskflow/api.env
    permissions: "0600"
    content: |
      NODE_ENV=production
      PORT=3000
runcmd:
  - ufw default deny incoming
  - ufw allow OpenSSH
  - ufw allow 80/tcp
  - ufw allow 443/tcp
  - ufw --force enable
  - systemctl enable --now docker
  - docker run -d --name taskflow-api --restart=unless-stopped -p 127.0.0.1:3000:3000 --env-file /etc/taskflow/api.env ghcr.io/example/taskflow-api:1.4.0
```

```bash
# create-server.sh: the same server on two providers (list sizes with
# `hcloud server-type list` and `doctl compute size list`)
hcloud server create --name taskflow-api-1 --type <server-type> --image ubuntu-24.04 \
  --location fsn1 --ssh-key ops --user-data-from-file cloud-init.yaml

doctl compute droplet create taskflow-api-1 --region fra1 --size s-1vcpu-2gb \
  --image ubuntu-24-04-x64 --ssh-keys <key-fingerprint> --user-data-file cloud-init.yaml --wait
```

The container listens only on `127.0.0.1`; put Caddy or nginx in front
for TLS (see [Nginx](../nginx.md)). Docker publishes ports through its
own firewall rules, which is why the port is bound to loopback rather
than trusting ufw. Add the provider's cloud firewall as a second layer.

### TaskFlow attachments on Cloudflare R2 and D1

A Worker that stores attachments in R2 and their metadata in D1, with no
servers and no egress fees:

```json
// wrangler.jsonc: bindings for the attachments Worker
{
  "name": "taskflow-attachments",
  "main": "src/index.js",
  "compatibility_date": "2026-11-01",
  "r2_buckets": [{ "binding": "UPLOADS", "bucket_name": "example-taskflow-uploads" }],
  "d1_databases": [{ "binding": "DB", "database_name": "taskflow", "database_id": "<database-id>" }]
}
```

```sql
-- migrations/0001_attachments.sql: attachment metadata for TaskFlow
CREATE TABLE attachments (
  id INTEGER PRIMARY KEY,
  task_id TEXT NOT NULL,
  r2_key TEXT NOT NULL UNIQUE,
  size INTEGER NOT NULL,
  created_at TEXT NOT NULL DEFAULT (datetime('now'))
);
CREATE INDEX idx_attachments_task ON attachments (task_id, created_at);
```

```js
// src/index.js: a Cloudflare Worker that stores TaskFlow attachments in R2 and metadata in D1
export default {
  async fetch(request, env) {
    const match = new URL(request.url).pathname.match(/^\/attachments\/([a-f0-9]{24})$/);
    if (!match) return new Response("not found", { status: 404 });
    const taskId = match[1];

    // A shared secret keeps the example short; verify TaskFlow's JWT in real code
    if (request.headers.get("authorization") !== `Bearer ${env.UPLOAD_TOKEN}`) {
      return new Response("unauthorized", { status: 401 });
    }

    if (request.method === "PUT") {
      const key = `tasks/${taskId}/${crypto.randomUUID()}`;
      const object = await env.UPLOADS.put(key, request.body, {
        httpMetadata: { contentType: request.headers.get("content-type") ?? "application/octet-stream" },
      });
      await env.DB.prepare("INSERT INTO attachments (task_id, r2_key, size) VALUES (?1, ?2, ?3)")
        .bind(taskId, key, object.size)
        .run();
      return Response.json({ key, size: object.size }, { status: 201 });
    }

    if (request.method === "GET") {
      const { results } = await env.DB.prepare(
        "SELECT r2_key, size, created_at FROM attachments WHERE task_id = ?1 ORDER BY created_at DESC",
      )
        .bind(taskId)
        .all();
      return Response.json(results);
    }

    return new Response("method not allowed", { status: 405, headers: { allow: "GET, PUT" } });
  },
};
```

```bash
# deploy-attachments.sh: create the bucket and database, migrate, deploy
npx wrangler r2 bucket create example-taskflow-uploads
npx wrangler d1 create taskflow                      # prints the database_id for wrangler.jsonc
npx wrangler d1 migrations apply taskflow --remote
npx wrangler secret put UPLOAD_TOKEN
npx wrangler deploy
```

The SQL was checked against SQLite (the engine behind D1). Uploads larger
than the Worker's request body limit for your plan should go directly to
R2 with presigned URLs from R2's S3-compatible API instead.

### Git-push deploys with Dokku

```bash
# on the server, after installing Dokku from dokku.com/docs
dokku apps:create taskflow-api
dokku config:set taskflow-api NODE_ENV=production MONGODB_URI='<connection-string>'
dokku domains:set taskflow-api api.example.com
dokku ports:set taskflow-api http:80:3000
sudo dokku plugin:install https://github.com/dokku/dokku-letsencrypt.git
dokku letsencrypt:set taskflow-api email ops@example.com
dokku letsencrypt:enable taskflow-api

# on your laptop
git remote add dokku dokku@203.0.113.10:taskflow-api
git push dokku main
```

Each push builds a new image, starts it, waits for it to answer, and
switches traffic; a failed start leaves the old release running.

## Best practices

- Pick the provider by the work you are willing to own: managed
  databases and support cost money; running them yourself costs time.
- Keep the app portable (a container image, standard databases,
  cloud-init or Terraform), so moving between budget providers is easy.
- Back up off the provider: a database dump to another company's object
  storage protects you from account suspension and data-centre loss.
- Use the provider's cloud firewall plus a host firewall, and never
  publish database ports.
- Spread at least two servers across locations for anything that must
  stay up.
- Read the acceptable-use policy and verification steps; budget hosts
  are strict about abuse, and a sudden suspension is an outage.
- Re-check prices and availability before buying; 2026 showed they can
  change quickly.

## In production

- **The provider cannot create new servers of your type.**
  *Detect:* "unavailable" or "out of capacity" errors. *Cause:* limited
  stock (seen at Hetzner in 2026 and in Oracle Always Free home
  regions). *Fix:* keep alternative sizes and locations in your scripts,
  or keep warm capacity.
- **A free Oracle VM disappears.** *Detect:* the instance is stopped or
  reclaimed. *Cause:* seven days of low CPU, network, and memory use.
  *Fix:* run real work on it, or move to a paid shape.
- **The account is suspended after a traffic spike.** *Detect:* email
  from the abuse team, servers unreachable. *Cause:* outbound traffic
  that looks like abuse (a compromised container sending spam or
  attacks). *Fix:* respond quickly, patch, restrict egress, and keep
  off-provider backups.
- **The single VM's disk fills up.** *Detect:* deploys fail, database
  writes error. *Cause:* Docker images and logs accumulate. *Fix:*
  `docker system prune` on a schedule, log rotation, and disk alerts.
- **A Worker hits a CPU or memory limit.** *Detect:* exceeded-resources
  errors in Workers logs. *Cause:* heavy computation or buffering large
  bodies. *Fix:* stream bodies, raise the CPU limit on paid plans, or
  move the job to a Container or a queue consumer.
- **The bill jumps after a price change.** *Detect:* the next invoice.
  *Cause:* a provider-wide price adjustment. *Fix:* compare with
  alternatives using your own scorecard, and move if it no longer fits.

## Important terminology

- **Developer cloud:** a provider with a short, simple product list
  aimed at developers and small teams.
- **Bare metal / dedicated server:** a whole physical machine rented to
  one customer.
- **VPS:** a virtual private server, a small VM sold at a flat price.
- **Included transfer:** outbound traffic bundled into a server's price.
- **cloud-init:** the standard first-boot configuration system for Linux
  cloud images.
- **Self-hosted PaaS:** software such as Coolify or Dokku that gives a
  VPS git-push deployments.
- **V8 isolate:** the lightweight sandbox that runs Cloudflare Workers.
- **Always Free:** Oracle's permanent free allowance, separate from the
  time-limited trial credit.

## Common mistakes and misconceptions

- Comparing only the VM price and forgetting managed databases, backups,
  and your own time.
- Running production on one VM with no off-site backups.
- Assuming a budget host has the same compliance contracts as a
  hyperscaler.
- Treating Cloudflare Workers as a drop-in Node.js server.
- Believing a self-hosted PaaS removes operations; it removes the
  markup, not the patching.

## Revision questions

1. Give four reasons budget providers can charge less than hyperscalers,
   and the trade-off each one brings.
2. What does each of DigitalOcean, Hetzner, and Cloudflare sell, and
   which TaskFlow component would you put on each?
3. What are the conditions attached to Oracle Cloud's Always Free
   compute?
4. Compare Coolify, Dokku, and CapRover. Which would you hand to a team
   that dislikes the command line?
5. Why is a Docker port bound to `127.0.0.1` safer than relying on ufw?
6. A video site serves 50 TB a month. Hosting A includes 20 TB per server
   and charges per extra TB; hosting B charges every GB of egress at a
   hyperscaler rate; hosting C (R2 behind a CDN) charges no egress. Rank
   them for egress cost and say what else you must check. (Answer: C <
   A < B; also check request, storage, and CDN costs, and the support you
   get.)
7. When would you leave a budget host for a hyperscaler?

## Further learning

- [DigitalOcean documentation](https://docs.digitalocean.com/)
- [Hetzner Docs](https://docs.hetzner.com/)
- [Cloudflare Developer Platform docs](https://developers.cloudflare.com/)
- [Oracle Cloud Free Tier](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier.htm)
- [cloud-init documentation](https://cloudinit.readthedocs.io/)
- [Coolify documentation](https://coolify.io/docs/)
- Next: [backend as a service vs your own servers](backend-as-a-service.md). Back to the [cloud providers overview](../cloud-providers.md).
