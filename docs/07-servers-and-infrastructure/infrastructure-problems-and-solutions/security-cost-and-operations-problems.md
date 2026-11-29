# Security, Cost and Operations Problems and Solutions

This page covers the problems that are not about speed or a single
outage: attacks and exposure (DDoS, brute-forced admin ports, leaked
keys, servers in public subnets), money (surprise bills and idle
capacity), and running the platform (choosing a first host, outgrowing a
single VPS, manual toil, and missing visibility). Each scenario follows
the same shape: symptom, proof, ranked causes, options with relative cost
and effort, a recommendation for a side project, a startup, and a large
company, the common mistake, and where to learn the tools.

![Diagram: a decision flow that starts with a security, cost, or operations worry; if you are under attack, absorb it at the edge with a CDN and WAF and close admin ports; if a secret or server is exposed, contain it by revoking leaked keys and moving servers into private subnets; if the bill surprised you, find the driver (egress, NAT, idle resources, logs, idle capacity) and cut it; if you are choosing or outgrowing a host, pick by team and traffic; if there is too much toil or no visibility, automate with infrastructure as code and managed services and add monitoring; otherwise review access, costs, alerts, and backups quarterly.](security-cost-and-operations-decision-flow.svg)

## A DDoS attack

**Symptom.** Traffic jumps tens of times above normal from many
addresses, bandwidth or connection tables saturate, the site returns
errors or times out, and the bill for data transfer or autoscaling
climbs.

**How to confirm.** Requests per second by client IP, network (ASN),
country, path, and user agent in CDN or load balancer logs; SYN and
connection counts on the edge; the provider's DDoS or WAF dashboard.

**Likely causes.** A volumetric (layer 3 and 4) flood; an HTTP flood
against expensive endpoints (search, login); a botnet scraping or
credential stuffing; less often, your own retry storm.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| CDN or edge proxy in front (Cloudflare, CloudFront, Front Door, Google Cloud CDN with Cloud Armor) | Absorbs floods on a large anycast network | Every public site | Traffic flows through a provider | Free to moderate | Low |
| WAF rate-based rules and bot controls | Blocks HTTP floods by IP, path, and pattern | Layer 7 attacks | Tuning against false positives | Cheap to moderate | Medium |
| Hide the origin (allow only the CDN's addresses, or a tunnel) | Stops attackers bypassing the edge | After adding an edge | Allow-lists to maintain | Free | Low |
| Premium protection (AWS Shield Advanced, Cloud Armor Enterprise, Azure DDoS Protection, Cloudflare enterprise plans) | Response teams, cost protection, adaptive rules | Large or frequently attacked services | Subscription cost | Expensive | Low |

**Recommended.** An edge in front of everything with rate limits, and an
origin that accepts traffic only from that edge; runner-up, a cloud WAF on
the load balancer. AWS Shield Standard protects every AWS customer at no
extra cost, and Cloudflare includes DDoS mitigation on its free plan. A
side project uses a free CDN plan; a startup adds WAF rules for login and
search; a large company buys premium protection with response support.

**Watch out.** An edge is useless if the origin's IP address is still
public and reachable; attackers simply go around it.

**Go deeper.** [Edge protection: WAF, DDoS, and bots](../../08-devops-and-deployment/devsecops-and-cloud-security/edge-protection-waf-ddos-and-bots.md),
[how a CDN works](../cdn/how-a-cdn-works.md),
[rate limiting and throttling](../../03-backend-development/backend-concepts/rate-limiting-and-throttling.md).

## SSH brute force on exposed admin ports

**Symptom.** The authentication log fills with thousands of failed logins
an hour; scanners list your server with ports 22, 3389, 27017, or 6379
open; CPU spent on handshakes.

**How to confirm.** `sudo journalctl -u ssh | grep -c "Failed password"`
(the unit is `ssh` on Ubuntu, `sshd` on many other systems),
`sudo ss -tlnp` to list listening ports, and a port scan of your own
address from outside.

**Likely causes.** SSH open to `0.0.0.0/0`; password authentication still
on; a database or Redis bound to all interfaces with a permissive
firewall; a forgotten admin panel.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Key-only SSH (`PasswordAuthentication no`, `PermitRootLogin no`) | Makes guessing useless | Every server, immediately | Key management | Free | Low |
| Firewall allow-list (security group, ufw) for admin ports | Hides the port from the internet | Fixed office or VPN addresses | Breaks when addresses change | Free | Low |
| No inbound SSH: Session Manager, EC2 Instance Connect Endpoint, IAP TCP forwarding, Azure Bastion | Identity-based access, audit logs | Cloud servers | Provider tooling | Free to moderate | Medium |
| Private network access (Tailscale, WireGuard, Cloudflare Tunnel) | Admin ports only on a private network | Mixed or budget hosts | Another service to run | Free to cheap | Medium |
| fail2ban | Bans repeat offenders | Ports that must stay public | Treats symptoms | Free | Low |

**Recommended.** Key-only SSH today, then close port 22 entirely in favour
of identity-based access; databases and caches never listen publicly.
Runner-up: an allow-list plus fail2ban where port 22 must stay open. A
side project uses keys plus a cloud firewall; a startup uses Session
Manager or Tailscale; a large company uses short-lived certificates and
audited access through an identity provider.

**Watch out.** Docker-published ports bypass ufw rules; protect them in the
cloud firewall too.

**Go deeper.** [SSH and remote access](../../08-devops-and-deployment/linux-server-operations/ssh-and-remote-access.md),
[secure access to private servers](../cloud-networking/secure-access-to-private-servers.md),
[firewalls, security groups, and network ACLs](../cloud-networking/firewalls-security-groups-and-network-acls.md).

## A key or secret leaked

**Symptom.** A secret scanning alert from GitHub or the cloud provider,
unknown instances (often crypto miners) in regions you never use, a sudden
bill, or a database password visible in a public repository or client
bundle.

**How to confirm.** Find every use of the credential:
`aws cloudtrail lookup-events --lookup-attributes AttributeKey=AccessKeyId,AttributeValue=<access-key-id>`
for AWS keys, provider audit logs for others, and `git log -S '<part-of-secret>'`
to see when it entered the repository.

**Likely causes.** A `.env` file committed; a key embedded in frontend
code; a long-lived access key on a laptop or CI system; logs that print
configuration.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Revoke and rotate now, then audit | Stops further use | Every leak, first | Short disruption | Free | Low |
| Secrets manager (AWS Secrets Manager, Azure Key Vault, Google Secret Manager, Vault) | Central storage and rotation | Production secrets | Integration work | Cheap | Medium |
| Short-lived credentials (IAM roles, OIDC from CI, workload identity) | Nothing long-lived to leak | CI and servers | Setup per platform | Free | Medium |
| Push protection and pre-commit scanning | Blocks secrets before they land | Every repository | Occasional false positives | Free to cheap | Low |

**Recommended.** Revoke and rotate first, audit what the key did, clean up
resources, and only then rewrite history (assume the secret is already
copied). Prevent repeats with short-lived credentials and push
protection; runner-up, a secrets manager with rotation. A side project
enables secret scanning and keeps secrets out of the frontend; a startup
moves CI to OIDC; a large company bans long-lived user keys.

**Watch out.** Deleting the commit does not un-leak the secret; forks,
clones, and caches keep it.

**Go deeper.** [Secrets management](../../08-devops-and-deployment/environment-variables/secrets-management.md),
[identity and access management](../../08-devops-and-deployment/devsecops-and-cloud-security/identity-and-access-management.md),
[security in the delivery pipeline](../../08-devops-and-deployment/devsecops-and-cloud-security/security-in-the-delivery-pipeline.md).

## Servers sit in public subnets

**Symptom.** Application servers and databases have public IP addresses;
a scan from the internet reaches the database port; every instance needs
its own patch-and-firewall discipline.

**How to confirm.** The subnet's route table sends `0.0.0.0/0` to an
internet gateway; instances show public IPs; security groups allow
`0.0.0.0/0` on application or database ports.

**Likely causes.** The default VPC or a quick-start template; "it was
easier to SSH in"; outbound internet access mistaken for a need to be
public.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Private subnets behind a public load balancer, with a NAT gateway for outbound | Only the balancer is public | The standard layout | NAT gateways bill per hour and per GB | Moderate | Medium |
| VPC endpoints and private links for cloud APIs | Outbound traffic without NAT | S3, DynamoDB, registries | Endpoints per service | Free to cheap | Low |
| IPv6 with egress-only gateways | Outbound without NAT | IPv6-ready stacks | Not every service supports it | Cheap | Medium |
| Keep public IPs with strict security groups | Small change | Temporary | One mistake exposes everything | Free | Low |

**Recommended.** Load balancer in public subnets, application and data in
private subnets, outbound through NAT plus gateway endpoints, and admin
access without inbound SSH; runner-up, strict security groups that
reference the balancer's group, as a stopgap. A side project on one VPS
uses a host firewall and binds databases to localhost; a startup builds
the private layout in code; a large company adds central egress and
inspection.

**Watch out.** A single NAT gateway in one zone becomes a single point of
failure and a cost driver.

**Go deeper.** [VPCs, subnets, and CIDR planning](../cloud-networking/vpcs-subnets-and-cidr-planning.md),
[NAT, private endpoints, and peering](../cloud-networking/nat-private-endpoints-and-peering.md),
[network security in the cloud](../../08-devops-and-deployment/devsecops-and-cloud-security/network-security-in-the-cloud.md).

## A surprise cloud bill

**Symptom.** The monthly bill is several times the forecast, or one
service line (data transfer, NAT gateway, logs) grew without anyone
deploying anything.

**How to confirm.** Group costs by service and usage type in Cost
Explorer, Azure Cost Management, or Google Cloud Billing reports; compare
with last month; filter by tags to find owners.

![Diagram: six cost drivers with their fixes: data transfer out (CDN caching, compression, low-egress storage), NAT gateway data processing (free gateway endpoints for object storage), cross-zone traffic (zone-aware routing), idle and forgotten resources such as unattached volumes, old snapshots, idle load balancers, and unused public IPv4 addresses (owner tags, schedules, deletion), log ingestion and retention (log less, sample, shorter retention), and runaway scaling or a leaked key (maximum sizes, quotas, fast revocation); budgets and anomaly alerts catch all six early.](surprise-bill-drivers.svg)

**Likely causes.** Data transfer out; NAT gateway processing; cross-zone
traffic; idle or forgotten resources (including public IPv4 addresses,
which AWS has charged for since February 2024); log ingestion; runaway
autoscaling; a leaked key.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Budgets and cost anomaly detection | Alerts within a day | Every account, first | Alerts only | Free to cheap | Low |
| Tags and owner reviews | Shows who pays for what | Teams | Discipline | Free | Medium |
| Architecture fixes (CDN, gateway endpoints, zone-aware routing, log retention) | Removes the driver | After finding it | Engineering time | Saves money | Medium |
| Delete idle resources on a schedule | Stops the slow leak | Non-production, experiments | Risk of deleting something used | Saves money | Low |

**Recommended.** Turn on budgets and anomaly alerts on day one, then cut
the biggest driver you find; runner-up, an owner tag on every resource
with a monthly review. A side project sets a small budget alert; a
startup reviews the bill monthly by tag; a large company runs FinOps with
showback per team.

**Watch out.** Optimizing the instance price while egress, NAT, and logs
make up most of the bill.

**Go deeper.** [Cost optimization and cloud bills](../../08-devops-and-deployment/hosting-and-platforms/cost-optimization-and-cloud-bills.md),
[NAT, private endpoints, and peering](../cloud-networking/nat-private-endpoints-and-peering.md),
[storage options across providers](../storage/storage-options-across-providers.md).

## Paying for idle capacity

**Symptom.** Servers average 5 to 15% CPU, staging runs all night and
weekend, and the fleet is sized for a peak that lasts two hours a day.

**How to confirm.** CPU and memory utilization per instance over a few
weeks; hours when non-production is used; the provider's rightsizing
recommendations (AWS Compute Optimizer, Azure Advisor, Google Cloud
Recommender).

**Likely causes.** Sizing for the launch-day guess; no scale-in policy;
always-on development and test environments; no commitment for a steady
baseline.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Rightsize (smaller or ARM instances) | Matches capacity to use | Steady low utilization | Retest performance | Saves money | Low |
| Autoscaling with scale-in, and schedules for non-production | Pays for peaks only when they happen | Daily cycles, office-hours staging | Scaling lag | Saves money | Medium |
| Scale to zero (Cloud Run, Lambda, Container Apps) | No idle cost | Spiky or quiet services | Cold starts | Cheapest when idle | Medium |
| Commitments (Savings Plans, reservations, committed use) for the baseline; Spot for interruptible work | Lower unit price | Steady base load, batch jobs | Lock-in, interruptions | Saves money | Low |

**Recommended.** Rightsize and schedule non-production first, autoscale
the rest, and commit only to the baseline you are sure of; runner-up,
scale to zero for quiet services. A side project uses a platform that
sleeps or scales to zero; a startup schedules staging and rightsizes
quarterly; a large company combines commitments, Spot, and autoscaling.

**Watch out.** Committing before rightsizing locks in the waste for one to
three years.

**Go deeper.** [Cost optimization and cloud bills](../../08-devops-and-deployment/hosting-and-platforms/cost-optimization-and-cloud-bills.md),
[autoscaling server fleets](../../08-devops-and-deployment/load-balancing-and-multi-server/autoscaling-server-fleets.md),
[where to get a server](../servers/where-to-get-a-server.md).

## Choosing a first host for a new project

**Symptom.** A new app is ready to deploy and the options are endless:
VPS, platform, serverless, Kubernetes, three hyperscalers.

**How to confirm.** Write down the constraints: long-lived connections or
jobs, expected traffic, compliance, the team's operations skills, and the
budget.

**Likely causes.** Choosing for an imagined future scale instead of the
current team and traffic.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Platform (Render, Railway, Fly.io) | Git push to a running app with TLS | Small teams, normal web apps | Platform limits, price per CPU | Cheap to moderate | Low |
| Serverless containers (Cloud Run, Azure Container Apps, ECS Express Mode) | Runs a container, scales to zero | Containerized APIs | Cold starts, request limits | Cheap | Low |
| A VPS (Hetzner, DigitalOcean, Akamai) with Caddy or Nginx | Full control at a low flat price | Learning, steady small load | You patch and back up | Cheapest | Medium |
| Static hosting plus functions (Vercel, Netlify, Cloudflare Pages and Workers) | Frontends and light APIs at the edge | Frontend-heavy apps | Runtime limits | Free to cheap | Low |

**Recommended.** A platform or serverless containers plus a managed
database; runner-up, a single VPS when learning operations or keeping
costs flat matters most. A side project uses a free or cheap platform
tier or one VPS; a startup uses a platform or Cloud Run with a managed
database; a large company follows its platform team's standard. Avoid
starting on products closed to new customers, such as AWS App Runner.

**Watch out.** Starting on Kubernetes for one service and no one to run it.

**Go deeper.** [Choosing where to run software](../../08-devops-and-deployment/hosting-and-platforms/choosing-where-to-run-software.md),
[developer and budget clouds](../cloud-providers/developer-and-budget-clouds.md),
[running backend servers and APIs](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md).

## Moving off a single VPS

**Symptom.** Every reboot or deploy is an outage, the database and the app
fight for memory, and the disk is close to full.

**How to confirm.** Uptime history shows downtime at every maintenance;
`htop` shows the database and the app competing; there is no second copy
of anything.

**Likely causes.** Growth past what one machine can do safely; state
(sessions, uploads, cron) living on the box.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Stepwise on the same provider: managed database, object storage, two app servers behind its load balancer | Removes the single machine | Steady growth, cost-sensitive | Some operations remain | Cheap to moderate | Medium |
| Move the app to a platform or serverless containers | Hands off servers entirely | Small team | Platform limits | Moderate | Medium |
| Move to a hyperscaler with infrastructure as code | Room to grow, managed everything | Compliance or scale ahead | Learning curve, cost | Moderate to expensive | High |

**Recommended.** Step by step: database first (managed), then uploads to
object storage and sessions to Redis, then two instances behind a load
balancer, then a CDN; runner-up, move the app to a platform. A side
project may stay on one VPS with good backups; a startup takes the
stepwise path; a large company never runs production on one machine.

**Watch out.** Adding a second server before moving state off the first
logs users out and loses uploads.

**Go deeper.** [From one server to many](../../08-devops-and-deployment/load-balancing-and-multi-server/from-one-server-to-many.md),
[load balancer options compared](../load-balancing/load-balancer-options-compared.md),
[managed databases](../../08-devops-and-deployment/hosting-and-platforms/managed-databases.md).

## Too much manual server work

**Symptom.** Servers are configured by hand over SSH, no two are the same,
rebuilding one takes a day, and patching is skipped.

**How to confirm.** Ask how long it takes to rebuild production from
scratch, and whether that process is written anywhere a computer can run
it.

**Likely causes.** Click-ops in consoles; snowflake servers; no pipeline;
self-running services that a managed offering would cover.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| Infrastructure as code (Terraform or OpenTofu, Pulumi, CloudFormation, Bicep) | Recreates infrastructure from reviewed code | Anything you would rebuild | Learning curve, state files | Free | Medium |
| Configuration management and images (Ansible, Packer, cloud-init) | Identical servers from a recipe | VM fleets | Images to maintain | Free | Medium |
| CI/CD pipelines | Builds, tests, and deploys automatically | Every project | Pipeline upkeep | Free to cheap | Medium |
| Managed services instead of self-run | Provider patches and operates | Databases, queues, caches | Cost, lock-in | Moderate | Low |

**Recommended.** Infrastructure as code plus a deploy pipeline, and managed
services for databases and queues; runner-up, golden images when VMs must
stay. A side project uses a platform or a short setup script; a startup
puts all infrastructure in code from the start; a large company adds
GitOps, policy checks, and drift detection.

**Watch out.** Mixing console changes with infrastructure as code; the next
apply undoes or fights the manual change.

**Go deeper.** [IaC fundamentals](../../08-devops-and-deployment/infrastructure-as-code/iac-fundamentals.md),
[Terraform in practice](../../08-devops-and-deployment/infrastructure-as-code/terraform-in-practice.md),
[immutable infrastructure and GitOps](../../08-devops-and-deployment/infrastructure-as-code/immutable-infrastructure-and-gitops.md).

## No visibility into what is happening

**Symptom.** Users report problems before you notice; nobody can say
whether the API is slower than last week; an incident starts with
"let's SSH in and look".

**How to confirm.** Check whether you have, for each service, an external
uptime check, request rate, error rate, and latency graphs, central logs,
error tracking, and an alert that pages someone.

**Likely causes.** Logs only on instances; no metrics or dashboards;
alerts on CPU instead of user-facing symptoms; no ownership of on-call.

**Options.**

| Option | What it does | Best when | Trade-offs | Relative cost | Effort |
|---|---|---|---|---|---|
| External uptime and certificate checks | Detects "down" from outside | Day one | Shallow | Free to cheap | Low |
| Error tracking (Sentry and similar) | Groups exceptions with context | Every app | Event volume pricing | Free to cheap | Low |
| Metrics and dashboards (Prometheus and Grafana, CloudWatch, Azure Monitor, Cloud Monitoring) | Rate, errors, latency, saturation | Production services | Setup, cardinality costs | Cheap to moderate | Medium |
| Central logs and tracing (OpenTelemetry, Loki, Elastic, Datadog) | Follow one request across services | Several services | Ingestion costs | Moderate to expensive | Medium |
| SLOs with alerts on error budgets | Pages only for user pain | Mature teams | Needs good metrics | Free | Medium |

**Recommended.** Start with uptime checks, error tracking, and a
dashboard of request rate, errors, and latency with symptom-based alerts;
then central logs and tracing; runner-up, an all-in-one observability
vendor when the team is small. A side project uses an uptime check and
error tracking; a startup adds metrics, logs, and on-call; a large company
runs SLOs, tracing, and postmortems.

**Watch out.** Alerting on everything: a pager that fires daily is ignored
on the day it matters.

**Go deeper.** [Observability fundamentals](../../08-devops-and-deployment/monitoring-and-logging/observability-fundamentals.md),
[metrics and dashboards](../../08-devops-and-deployment/monitoring-and-logging/metrics-and-dashboards.md),
[SLIs, SLOs, and error budgets](../../08-devops-and-deployment/monitoring-and-logging/slis-slos-and-error-budgets.md).

## Revision questions

1. Your site is behind a CDN, yet a flood still reaches the origin. What
   did you forget, and how do you fix it?
2. `journalctl -u ssh` shows 20,000 failed logins per hour. List the
   changes you make today and the change you make this month.
3. An AWS access key was pushed to a public repository ten minutes ago.
   Put these in order: rotate, rewrite history, audit CloudTrail, revoke.
4. Application servers in a private subnet pull container images and
   upload files to S3 through one NAT gateway, and the NAT line of the
   bill is large. What do you change? (Gateway endpoint for S3, a NAT
   gateway per zone, a registry pull-through cache or endpoint.)
5. The bill doubled, compute is flat, and data transfer out tripled.
   Where do you look and which fixes apply?
6. Staging runs 24 hours a day but is used 50 hours a week. What share of
   its compute could a schedule save? (About 70%: 168 minus 50 hours.)
7. A two-person team is choosing a first host for a Node.js API with a
   MongoDB database. What do you recommend, and what would change your
   answer?
8. You inherit 12 hand-built servers. What do you do in the first month,
   and in what order?

## Further learning

- [Edge protection: WAF, DDoS, and bots](../../08-devops-and-deployment/devsecops-and-cloud-security/edge-protection-waf-ddos-and-bots.md)
- [Cost optimization and cloud bills](../../08-devops-and-deployment/hosting-and-platforms/cost-optimization-and-cloud-bills.md)
- [Alerting and on-call](../../08-devops-and-deployment/monitoring-and-logging/alerting-and-on-call.md)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)
- [GitHub: About push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection)
- [Google SRE book: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- Next: [projects](../projects.md). Back to the [infrastructure problems and solutions overview](../infrastructure-problems-and-solutions.md).
