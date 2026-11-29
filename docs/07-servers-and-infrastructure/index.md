# Servers and Infrastructure

Infrastructure is everything between a user's request and your code: the
name that finds your service, the edge that caches it, the load balancer
and proxy that route it, the servers that run it, the disks and buckets
that store its data, and the private network and cloud account that hold
it all together. A full-stack developer does not have to build every piece,
but has to know what each piece does, how it works underneath, which
options exist, and which one to choose, because every one of them shows up
in production incidents, cloud bills, and system design interviews.

This section teaches the infrastructure layer from the mechanism up. Each
subject explains how the thing works (with numbers), compares the real
options, from AWS, Azure, and Google Cloud to budget providers and
self-hosted software, says which to pick for which situation and why, and
lists what each service is actually used for. Costs are compared as
cheaper or more expensive and what drives them, not as price lists.

![Diagram: a request travels through the infrastructure in six steps. First the user's browser asks DNS for the address of app.example.com and gets back the address of a CDN edge. Second, the request goes over HTTPS to the nearest CDN edge, which answers cached files itself. Third, cache misses continue into a cloud network at a cloud provider such as AWS, Azure, Google Cloud, or a budget cloud, and reach a load balancer. Fourth, Nginx as a reverse proxy routes and protects the request. Fifth, one of several application servers running the TaskFlow API does the work. Sixth, data is read from and written to storage: disks, object storage such as S3, and the database. The cloud network uses private subnets, firewalls, and NAT. Each box is one subject of this section.](infrastructure-overview.svg)

## What this section teaches

You will learn how to:

- Explain what a server really is (CPU, memory, disks, network), size one
  from measured numbers, and understand virtualization, hypervisors, and
  how web servers and application servers handle many connections.
- Choose where to get a server, from shared hosting and a VPS to cloud
  instances, bare metal, and a machine at home, and pick an operating
  system for it.
- Run your own domains and DNS: registrars and DNS providers, DNS as code,
  DNSSEC and CAA, private DNS inside a cloud network, and the services that
  send your email.
- Configure Nginx with confidence: how it matches requests, serves static
  files fast, proxies and caches upstreams, limits abusive clients, and how
  it compares with Apache, Caddy, HAProxy, Envoy, and Traefik.
- Use reverse proxies and API gateways correctly, including real client IP
  addresses, WebSockets, SSE, and gRPC, and debug 502 and 504 errors across
  a chain of proxies.
- Understand load balancing from the algorithms and their math to how
  packets move at layer 4 and layer 7, and choose between software, cloud,
  and hardware load balancers.
- Explain how a CDN works inside, compare CDN providers, run code at the
  edge, and deliver images, video, and large files.
- Pick the right storage: block, file, and object storage, disks, RAID and
  IOPS, snapshots, replication and durability, and the storage options
  across providers.
- Design cloud networks: VPCs and CIDR planning, firewalls and security
  groups, NAT, private endpoints, peering and VPNs, and secure access to
  private servers.
- Compare cloud providers: the landscape, the most-used services of
  Microsoft Azure and Google Cloud, developer and budget clouds, Backend as
  a Service, where to run databases, caches, queues, and search, how to
  organize accounts and environments, and how to build multi-tenant SaaS
  infrastructure.
- Use AWS well: its global infrastructure and a catalogue of its core
  services, compute options, Amazon S3 and every common use for it, and a
  full reference architecture for a real application.
- Go from a problem to the right fix: more than fifty production
  scenarios, from a traffic spike to a surprise bill, each with options and
  a recommended answer.

## How the layers appear in one request

Follow one request to the TaskFlow API, the Express and MongoDB task
service from the Backend section, after the TaskFlow web app is open in a
browser:

1. The browser needs `api.example.com`. A resolver asks the
   **authoritative DNS** servers for the zone, which return the address of
   the nearest **CDN** edge.
2. The request reaches the edge over HTTPS. Static files from the React
   build are served from the edge cache; the API request is not cacheable,
   so it continues to the origin.
3. A **load balancer** in the cloud provider's network picks a healthy
   target using its algorithm and forwards the request, keeping a pool of
   connections to the targets.
4. **Nginx**, acting as a **reverse proxy**, checks rate limits, sets the
   forwarding headers so the app sees the real client IP, and passes the
   request to a local Node.js process.
5. The **application server** handles it on a virtual machine whose size
   was chosen from measured CPU time per request.
6. The app reads tasks from the database and writes an uploaded file to
   **object storage** through a presigned URL. All of this happens inside a
   **cloud network** with private subnets, so the database has no public
   address at all.

Each hop adds a little latency and a timeout, and each one can be the
cause when something fails; the subjects below explain every hop in depth.

## Learning path

The navigation follows the path of a request, from the server itself out
to the cloud that hosts it:

1. **[Servers](servers.md)**: hardware and sizing, virtualization, web and
   application servers, where to get a server, and hosting at home.
2. **[Domains and DNS Configuration](domains-and-dns-configuration.md)**:
   registrars, DNS hosting and DNS as code, DNSSEC and security, private
   DNS, and email sending services.
3. **[Nginx](nginx.md)**: architecture and configuration, static files and
   HTTP/2 and HTTP/3, proxying, caching, and protecting upstreams.
4. **[Reverse Proxy](reverse-proxy.md)**: what proxies change, real-time
   protocols, API gateways, and debugging proxy chains.
5. **[Load Balancing](load-balancing.md)**: algorithms, layer 4 and layer 7
   internals, and the options compared.
6. **[CDN](cdn.md)**: how a CDN works, providers, edge compute, and media
   delivery.
7. **[Storage](storage.md)**: storage models, disks and IOPS, durability,
   and options across providers.
8. **[Cloud Networking](cloud-networking.md)**: VPCs, firewalls, private
   connectivity, and secure access.
9. **[Cloud Providers](cloud-providers.md)**: the landscape, Azure, Google
   Cloud, budget clouds, Backend as a Service, managed backing services,
   organizing accounts, and multi-tenant SaaS.
10. **[AWS](aws.md)**: core services, compute, Amazon S3, and a reference
    architecture.
11. **[Infrastructure Problems and Solutions](infrastructure-problems-and-solutions.md)**:
    the problem-first guide that ties every subject together.

If you are new to the area, read Servers, Domains and DNS Configuration,
and Nginx first; with them you can run a real application on one server
under your own domain. Add Reverse Proxy, Load Balancing, and CDN when you
need more than one server or users far away, Storage and Cloud Networking
before you design anything in the cloud, and Cloud Providers and AWS when
you choose a platform. Use Infrastructure Problems and Solutions whenever
something is slow, down, or expensive.

Every subject has the same shape: a short introduction, deep lessons (how
it works, real-world usage, practical examples, best practices, production
failure modes, terminology, common mistakes, and revision questions), a
cheat sheet for quick review, and an interview page with questions and
production scenarios. The [Projects](projects.md) page has one hands-on
project per subject.

## Related sections

- [Networking and Protocols](../01-networking-and-protocols/index.md) for
  how DNS, TCP, TLS, HTTP, and QUIC work underneath every hop here.
- [Backend Development](../03-backend-development/index.md) for the
  TaskFlow API, Node.js internals, and file uploads.
- [Application Architecture](../05-application-architecture/index.md) for
  caching, Redis, message queues, scalability, and system design.
- [AI and Machine Learning](../06-ai-and-machine-learning/index.md) for
  GPU capacity and serving models.
- [DevOps and Deployment](../08-devops-and-deployment/index.md) for Linux
  server operations, Docker and Kubernetes, CI/CD, infrastructure as code,
  monitoring, SSL certificates, and backups.
- [Operating Systems and Linux](../09-operating-systems-and-linux/index.md)
  for processes, memory, and file systems.
- [Security and Testing](../10-security-and-testing/index.md) for the
  security practices behind firewalls, WAFs, and access control.

## A first practical exercise

Take the TaskFlow API and give it a small but real infrastructure:

1. Rent the smallest VPS from a budget provider, or use a spare machine at
   home behind a tunnel, and measure how many requests per second one
   Node.js process handles before p99 latency climbs.
2. Point a domain you own at it with DNS records managed as code, and add a
   CAA record for your certificate authority.
3. Put Nginx in front of the app: serve the React build with long cache
   headers for hashed files, proxy `/api` with keep-alive to the app, and
   rate-limit the login route.
4. Move user uploads to object storage with presigned URLs, so the server's
   disk only holds the operating system and logs.
5. Put a free CDN plan in front of the static files, then explain from your
   access logs which requests still reach the server and why.

## Before moving on

- What happens, hop by hop, between typing a URL and the first byte of the
  response, and where can each hop add latency?
- Why does a server at 90% CPU respond much more slowly than one at 60%?
- When would you choose a VPS from a budget provider over a cloud instance,
  and when the other way round?
- Why must an app behind a proxy be told which proxies to trust before it
  reads `X-Forwarded-For`?
- How does consistent hashing keep most keys in place when a server is
  added?
- What decides whether a CDN can serve a request without calling the
  origin?
- When is block storage the right choice, and when is object storage?
- Why does a database belong in a private subnet, and how do you still
  reach it for maintenance?
- Which AWS services would you use for user uploads, and how do you keep
  the bucket private?
- What would you check first if the cloud bill doubled this month?
