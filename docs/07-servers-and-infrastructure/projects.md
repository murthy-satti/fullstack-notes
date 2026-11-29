# Servers and Infrastructure Projects

One hands-on project per subject, in the same order as the learning path.
Each one uses the TaskFlow application (the Express and MongoDB API and the
React web app) and produces something you can measure, so you finish with
numbers and a short write-up, not just a running service. Run anything
that sends load against your own machines or `localhost` only, use the
free tiers or the smallest instances, and delete cloud resources when you
are done.

Each entry says what to build, what it teaches, and when it is done. The
linked subject has the lessons you need.

## 1. Capacity lab, from home to cloud

**Subject:** [Servers](servers.md)

- **Build:** run TaskFlow staging on a home mini PC or a small VPS behind
  Cloudflare Tunnel and Access, with a small middleware that records CPU
  time per request. Load-test it on `localhost`, turn the numbers into a
  cloud fleet size, and deploy one instance with Terraform.
- **Teaches:** measuring before sizing, utilization headroom, kernel and
  Nginx limits, exposing a server safely, and choosing a provider.
- **Done when:** a short report gives the measured CPU time per request,
  the first limit you hit (and at how many connections) with its fix, the
  fleet size that survives losing a zone at 1,200 requests per second, and
  a working staging URL with no open ports at home.

## 2. DNS guardian

**Subject:** [Domains and DNS Configuration](domains-and-dns-configuration.md)

- **Build:** a scheduled CI job and small dashboard that checks every
  domain you own through RDAP (expiry, locks, nameservers, DNSSEC),
  compares records across two DNS providers, scans your zone-as-code files
  for dangling CNAME, NS, and A records, and alerts on new certificates in
  Certificate Transparency logs.
- **Teaches:** the registry and registrar model, delegation, multi-provider
  DNS, DNSSEC state, subdomain takeover, and least-privilege DNS
  credentials.
- **Done when:** a seeded broken setup (a domain about to expire, wrong
  nameservers, a dangling CNAME, mismatched provider records) produces
  exactly four useful alerts, and a clean zone produces none.

## 3. Harden TaskFlow's Nginx edge

**Subject:** [Nginx](nginx.md)

- **Build:** one Nginx configuration in front of two Node.js instances:
  the React build with long caching for hashed files and precompressed
  assets, the API behind an `upstream` with keep-alive, a one-second
  microcache on a public endpoint, `limit_req` with JSON 429 responses on
  login, `auth_request` for `/admin/`, security headers from one snippet, a
  catch-all default server, and JSON access logs.
- **Teaches:** server and location selection, inheritance, buffering and
  timeouts, cache stampede control, leaky-bucket math, and debugging from
  logs.
- **Done when:** `nginx -t` runs in CI, a burst script shows the expected
  split of 200 and 429 responses, 100 simultaneous cache misses reach the
  app once, security headers appear on 404 pages too, and `jq` over the
  logs shows upstream timings.

## 4. Proxy chain lab

**Subject:** [Reverse Proxy](reverse-proxy.md)

- **Build:** a local stack of Caddy (playing the CDN), Nginx (the gateway),
  and two Node.js instances, with Redis for WebSocket and SSE fan-out. Then
  break it on purpose: a keep-alive timeout that is too short, missing
  upgrade headers, gzip on an SSE stream, and a forged `X-Forwarded-For`,
  and fix each one from the logs and request IDs.
- **Teaches:** forwarding headers and real client IPs, timeout ordering,
  proxying real-time protocols, and debugging hop by hop.
- **Done when:** a script reproduces and then fixes every failure, and a
  10,000-request chaos run shows zero 502 errors.

## 5. Load balancer lab

**Subject:** [Load Balancing](load-balancing.md)

- **Build:** extend the small Node.js load balancer from the lessons with
  switchable algorithms (round robin, least outstanding requests, power of
  two choices, Peak EWMA, consistent hashing), active and passive health
  checks, and one retry. Run it against five local backends with injected
  latency and failures, and chart p50 and p99 latency.
- **Teaches:** queueing effects, herd behaviour on stale load data,
  ejection and fail-open, and how much a hash ring moves when it grows.
- **Done when:** switching algorithms changes the measured p99 the way the
  simulation predicts, a killed backend is ejected within three failures,
  and going from five to six backends keeps at least 80% of keys in place.

## 6. Mini-CDN lab

**Subject:** [CDN](cdn.md)

- **Build:** two caching "edge" processes and a shared "shield" in Node.js
  in front of a deliberately slow origin, driven by a load generator where
  a few URLs get most requests. Then put the real app behind a free CDN
  plan with an edge function that checks a JWT and an allowlist of image
  widths.
- **Teaches:** cache keys, request collapsing, tiered caching, hit-ratio
  math, the purge race, and authentication at the edge.
- **Done when:** the measured hit ratio of each tier lands within 10% of
  the predicted value, a purge right after a database write is shown not
  to re-cache stale data, and the edge rejects bad tokens with 401.

## 7. Storage benchmark and durability lab

**Subject:** [Storage](storage.md)

- **Build:** a script that creates a block volume, a shared file system,
  and an object storage bucket, runs `fio` and a small-files test (create,
  stat, and read 10,000 files) on each, and prints IOPS, throughput, and
  p99 latency. Then snapshot the volume, restore it with and without a
  provisioned initialization rate, and time the first full read.
- **Teaches:** the real speed differences between block, file, and object
  storage, Little's law, snapshot lazy loading, and the cost of metadata
  round trips.
- **Done when:** a results table and a short README explain every number
  against the provider's documented limits.

## 8. VPC planner and audit

**Subject:** [Cloud Networking](cloud-networking.md)

- **Build:** a Node.js command-line tool that reads an address plan and
  Terraform state for AWS, Azure, and Google Cloud, and flags overlapping
  CIDR ranges, nearly full subnets, subnets that fall back to the main
  route table, rules that open admin ports to `0.0.0.0/0`, and stateless
  ACLs without return rules.
- **Teaches:** CIDR math, how routes and firewall rules are evaluated, and
  how to read VPC flow logs.
- **Done when:** it reports every seeded mistake in the lessons' Terraform
  with a fix, and a CI check fails a pull request that adds an overlap or
  an open SSH rule.

## 9. One image, three homes

**Subject:** [Cloud Providers](cloud-providers.md)

- **Build:** deploy the same TaskFlow API image to Azure Container Apps
  (with Bicep), Google Cloud Run (with Terraform), and a budget VPS running
  a self-hosted platform such as Coolify (with cloud-init). Each one serves
  uploads through signed URLs from its own object storage and has a budget
  alert.
- **Teaches:** each provider's account structure, identity without stored
  keys, mapping services between providers, billing, and what a
  self-hosted platform still leaves to you.
- **Done when:** `/healthz` answers on all three, browsers upload directly
  to each provider's object storage, no secret or key is in any
  repository, the budgets send their alerts, and a written scorecard picks
  one home and says why.

## 10. TaskFlow on AWS in a weekend

**Subject:** [AWS](aws.md)

- **Build:** the TaskFlow web app in a private S3 bucket behind CloudFront,
  the API on ECS with two tasks behind a load balancer, presigned uploads
  with an S3 event that triggers a Lambda function to quarantine bad files,
  an SQS worker for exports, an organization with a policy that blocks
  unused Regions, and a forecast budget.
- **Teaches:** account safety, the main compute choices, S3 security and
  events, and what drives the bill.
- **Done when:** the app works end to end over HTTPS, an oversized upload
  is quarantined, stopping one task causes no errors, and you can explain
  the four largest lines in Cost Explorer.

## Using the problems guide with these projects

Every project will break at some point. When it does, start from the
symptom in [Infrastructure Problems and Solutions](infrastructure-problems-and-solutions.md),
confirm the cause the way the scenario describes, and write down which
option you chose and why. That record is worth as much in an interview as
the project itself.
