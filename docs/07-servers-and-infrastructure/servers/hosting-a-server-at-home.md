# Hosting a Server at Home

A server at home (a "homelab") is any machine on your own internet
connection that runs services: a Raspberry Pi, a mini PC, an old laptop,
or a second-hand rack server. It is the cheapest way to get lots of CPU,
memory, and disk for learning, development, staging, and personal tools,
and the hardest place to run anything other people depend on. This
lesson covers choosing hardware and its power, noise, and heat; the
limits of a home connection (upload speed, ISP terms, blocked ports);
dynamic IPs and dynamic DNS; port forwarding, NAT, and why carrier-grade
NAT blocks inbound traffic; IPv6 as a way round; exposing services
safely through Cloudflare Tunnel, Tailscale, or a cheap VPS with a
WireGuard tunnel; security, updates, and backups; and a TaskFlow staging
environment running at home.

NAT, IP addressing, and VPN mechanics are covered in
[IP addressing](../../01-networking-and-protocols/ip-addressing.md) and
[VPN and tunneling](../../01-networking-and-protocols/vpn-and-tunneling.md);
hardening a Linux server in
[setting up a production server](../../08-devops-and-deployment/linux-server-operations/setting-up-a-production-server.md).

## Why it matters

A home machine with 8 cores, 32 GB of memory, and a terabyte of NVMe
costs a one-off purchase plus electricity, while renting the same
resources around the clock in the cloud is a monthly bill that never
ends. For workloads that can be slow or down sometimes, such as a
staging copy of TaskFlow, a CI runner, a media server, or a Kubernetes
lab, that trade is excellent.

The traps are not obvious until you hit them: an ISP that puts you behind
carrier-grade NAT so nothing can connect in, an upload speed a tenth of
the download, a residential IP address that changes overnight, terms of
service that forbid servers, a router whose port forward exposes an
unpatched admin panel to the whole internet, and a single disk holding
the only copy of everything. Knowing them lets you use a home server for
what it is good at and keep it away from what it is not.

## Real-world usage

- **Cloudflare Tunnel.** Cloudflare's
  [Tunnel documentation](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)
  explains that `cloudflared` "initiates an outbound connection through
  your firewall from the origin to the Cloudflare global network", so a
  server needs no "publicly routable IP address" and "does not use an
  inbound listener"; you can block all inbound traffic at home.
- **Tailscale Funnel.** Tailscale's
  [Funnel](https://tailscale.com/kb/1223/funnel) routes "traffic from the
  broader internet to a local service" on your tailnet, listening only on
  ports 443, 8443, and 10000, with "non-configurable bandwidth limits";
  it is "currently in beta".
- **Carrier-grade NAT is standardized.**
  [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598) reserves
  100.64.0.0/10 as "Shared Address Space" for service providers running
  carrier-grade NAT: if your router's WAN address is in that range, the
  public address belongs to the ISP and is shared with other customers.
- **Certificates need port 80, or DNS.** Let's Encrypt's
  [challenge types](https://letsencrypt.org/docs/challenge-types/)
  page says the HTTP-01 challenge "can only be done on port 80"; when an
  ISP blocks port 80, use the DNS-01 challenge or let a tunnel provider
  terminate TLS.

**Popular tools and providers:** Raspberry Pi, mini PCs, Proxmox VE,
Ubuntu Server, Docker Compose, k3s, Cloudflare Tunnel and Access,
Tailscale, WireGuard, ddclient, Network UPS Tools (NUT), restic, and
self-hosted apps such as Home Assistant, Jellyfin, Nextcloud, Forgejo,
and Vaultwarden.

## How it works

### Home or cloud?

| | Home server | Cloud or VPS |
|---|---|---|
| Up-front cost | Hardware purchase (or free, if reused) | None |
| Running cost | Electricity and your time | A monthly bill per resource, plus egress |
| Resources per unit of spend | Much more CPU, RAM, and disk | Less, but elastic |
| Upload bandwidth | Usually a fraction of download | Symmetric, high |
| Inbound reachability | Depends on the ISP (public IP, CGNAT, blocked ports) | Public IPs by design |
| Reliability | One power feed, one ISP line, no SLA | Redundant power and network, SLAs, zones |
| Physical security | Your home | Data center controls and audits |
| Compliance | None you can prove | Certifications and contracts (BAAs) |

The usual pattern is both: heavy, private, or experimental work at home;
anything users depend on in the cloud.

### Hardware, power, noise, and heat

| Hardware | Strengths | Weaknesses | Typical idle draw (measure yours) |
|---|---|---|---|
| Raspberry Pi 5 | Tiny, silent, cheap, Arm (up to 16 GB) | Limited RAM and I/O; microSD cards wear out (use NVMe or USB SSD) | A few watts |
| Mini PC (Intel N-series, Ryzen) | Quiet, x86, NVMe, up to 64 GB or more | Few drive bays, consumer NICs | Roughly 6 to 15 W |
| Old desktop or laptop | Free; a laptop has a built-in battery | Aging disks and fans; more power | Roughly 30 to 60 W (desktop) |
| Used rack or tower server | Many cores and lots of ECC RAM for little money; remote management (iDRAC, iLO, IPMI) | Loud, hot, power-hungry, heavy | Often 100 to 200 W |
| NAS (Synology, TrueNAS) | Many disks, RAID, snapshots, app containers | Weak CPUs on cheaper models | Depends on disk count |

Power adds up because a server never sleeps. Annual energy is watts x
8.76 (hours in a year / 1,000): a 10 W mini PC uses about 88 kWh a year,
a 150 W used server about 1,314 kWh, fifteen times as much. Multiply by
your electricity tariff before buying "cheap" enterprise hardware.

Add a **UPS** (uninterruptible power supply) so short outages do not
corrupt disks, and Network UPS Tools (NUT) so the server shuts down
cleanly before the battery runs out. Plan for **heat and noise**: a rack
server in a cupboard overheats, and in a bedroom it is unbearable.

### What a home connection allows

- **Upload speed.** Cable and many DSL plans are asymmetric: 500 Mbit/s
  down, 20 Mbit/s up is common. 20 Mbit/s is 2.5 MB/s, so a page with
  1.5 MB of assets serves fewer than two visitors a second, and four
  1080p streams at about 5 Mbit/s each fill the link. Fiber plans are
  often symmetric.
- **Terms of service.** Many residential plans prohibit running servers
  or reserve the right to block them; business plans allow it and often
  include static IPs. Read yours.
- **Blocked ports.** ISPs commonly block outbound port 25 (to stop spam
  from infected PCs, which also makes home mail servers impractical)
  and some block inbound 80 or 443. Inbound port 80 matters for
  Let's Encrypt HTTP-01; DNS-01 or a tunnel avoids it.
- **No SLA.** One power cut, one router reboot, and one ISP outage a
  year already approach the 8.76 hours that 99.9% availability allows.

### Dynamic IPs, dynamic DNS, and port forwarding

Most homes get one public IPv4 address that the ISP can change at any
time (on reconnect, or after a lease ends). **Dynamic DNS** keeps a name
such as `home.example.com` pointing at the current address: a client on
the server or router (ddclient, the router's built-in DDNS, or a small
script calling your DNS provider's API) checks the public address every
few minutes and updates the record, with a short TTL so the change
spreads quickly.

**Port forwarding** tells the router's NAT to send inbound connections
on a public port (443) to one inside machine (`192.168.1.20:443`). It is
the classic way in, and the classic risk: every forwarded port is open to
the whole internet and scanned within minutes. Disable UPnP on the
router so applications cannot open ports on their own, never forward
SSH, databases, or admin panels, and put the exposed machine on a
separate network (a guest network or VLAN) so a compromise does not
reach your laptops.

### CGNAT: why some homes cannot accept connections

![Diagram: three lanes. 1, public IPv4 and port forwarding: a visitor reaches the home router at 203.0.113.25 on port 443, which forwards to the home server at 192.168.1.20; this works only with a public IPv4, exposes the router and server, and needs dynamic DNS when the address changes. 2, behind carrier-grade NAT: the visitor reaches the ISP's carrier-grade NAT, which shares one public IP among many homes; the router's WAN address is 100.64.12.7, in 100.64.0.0/10, so there is no port to forward and inbound connections stop at the ISP. 3, an outbound tunnel: the home server dials out through the router and ISP to an edge (Cloudflare, Tailscale Funnel, or your own VPS) that terminates TLS and can add a login; the visitor connects to the edge and requests ride the tunnel back to the server, with no open ports and CGNAT no obstacle.](home-inbound-paths.svg)

IPv4 addresses ran out, so many ISPs (especially mobile, fixed-wireless,
satellite, and newer fiber providers) put customers behind
**carrier-grade NAT**: the ISP's NAT shares one public address among many
homes, and your router gets an address from 100.64.0.0/10. Outbound
connections work normally; inbound connections have nowhere to go,
because the public address and its ports belong to the ISP. No router
setting fixes it. The options are to ask the ISP for a public IPv4 (some
offer it on request or for a fee), use IPv6, or use an outbound tunnel.

### IPv6 as a way round

With IPv6 the ISP usually delegates a whole prefix (often a /56 or /64)
and every device gets a globally routable address, so there is no NAT
and no CGNAT. Inbound access still needs a rule in the router's IPv6
firewall, which (correctly) blocks unsolicited inbound traffic by
default. Two catches: visitors on IPv4-only networks cannot reach an
IPv6-only server directly, and prefixes can change too. A proxying CDN in
front (which accepts IPv4 and IPv6 from visitors and connects to your
IPv6 origin) solves the first; dynamic DNS for the AAAA record solves the
second.

### Exposing services safely

| Option | How it works | Works behind CGNAT | Open ports at home | TLS and auth | Cost model | Limits and lock-in |
|---|---|---|---|---|---|---|
| Private mesh VPN (Tailscale, WireGuard) | Devices join a private network; nothing is public | Yes | None (Tailscale), one UDP port (plain WireGuard server) | Encrypted tunnel; identity per device | Free tiers, then per user | Only devices you enroll |
| Cloudflare Tunnel (with Access) | `cloudflared` dials out; Cloudflare's edge serves your hostname | Yes | None | Edge certificates; Access adds login (email codes, SSO) | Free tier for tunnels and small teams | HTTP-centric; DNS on Cloudflare; traffic passes through Cloudflare |
| Tailscale Funnel | Tailscale's servers relay public HTTPS to a tailnet device | Yes | None | Automatic certificates on your `ts.net` name | Included in plans | Beta; ports 443, 8443, 10000; bandwidth limits; `ts.net` names |
| VPS plus WireGuard relay | Home dials a WireGuard tunnel to a VPS; the VPS's reverse proxy forwards to home | Yes | None | Your proxy, your certificates, your rules | A small VPS monthly fee | Any protocol; you run and patch the VPS |
| Port forwarding plus dynamic DNS | Router forwards a public port to the server | No | Yes | Your reverse proxy and certificates | Free | Needs a public IPv4; your home IP is public |

![Diagram: a decision tree. 1, do only you or your team need access? Yes: a private mesh VPN such as Tailscale or WireGuard, publishing nothing. No: 2, is it HTTP or HTTPS only? No: a VPS as a WireGuard relay for any TCP or UDP, or port forwarding with a public IP. Yes: 3, are you behind CGNAT or do you want no open ports? Yes: Cloudflare Tunnel with Access for login, or Tailscale Funnel for a quick demo. No: a tunnel is still the safer default, though port forwarding with dynamic DNS and a TLS proxy also works. Cheapest first: port forwarding, then the free tiers of Cloudflare Tunnel and Tailscale, then a VPS relay.](home-exposure-decision-tree.svg)

Which to choose:

- **Admin access for you (SSH, dashboards):** Tailscale (runner-up:
  WireGuard to your router). Nothing is public, so there is nothing to
  scan.
- **A staging site for a small team:** Cloudflare Tunnel with Access
  (runner-up: VPS relay with an IP allow-list). No open ports, and a
  login in front of the app.
- **A quick demo link for a client:** Tailscale Funnel (runner-up: a
  temporary Cloudflare Tunnel). Turn it off afterwards.
- **Game servers, other UDP or TCP protocols, or full control:** a VPS
  with a WireGuard relay (runner-up: port forwarding, if you have a
  public IPv4).

### Firewall, updates, and backups

- **Firewall:** default-deny inbound on the server (`ufw`), and nothing
  forwarded on the router. With Docker, publish ports on `127.0.0.1`
  only, because Docker's rules bypass `ufw` (see
  [setting up a production server](../../08-devops-and-deployment/linux-server-operations/setting-up-a-production-server.md)).
- **Updates:** unattended security upgrades, a reboot window, and an
  update plan for the router's firmware too.
- **Backups:** 3-2-1 (three copies, two media, one off site). A RAID
  mirror is not a backup; a fire, theft, or ransomware takes the whole
  house. Push encrypted backups to object storage with restic or
  similar (see [backups](../../08-devops-and-deployment/backups.md)).

## When to use and when not to use

| Good uses | Bad uses |
|---|---|
| Development and staging environments | Production for paying users |
| Self-hosted CI runners and build caches | Anything that needs an SLA or high upload bandwidth |
| Learning Linux, Kubernetes (k3s), networking | Email servers (port 25 blocked, residential IP reputation) |
| Personal tools: Git (Forgejo), passwords (Vaultwarden), files (Nextcloud) | Regulated data (health, payment card data) |
| Media for the household (Jellyfin) and home automation (Home Assistant) | Services whose outage costs money or trust |
| Local AI experiments on your own GPU (see [local models](../../06-ai-and-machine-learning/local-models.md)) | Anything your ISP's terms prohibit |

## Practical examples

### Are you behind CGNAT?

```bash
# cgnat-check.sh: what address does the internet see, and is the ISP in the way? (read-only)
curl -4 -s https://cloudflare.com/cdn-cgi/trace | grep '^ip='   # public IPv4 the internet sees
traceroute -n -m 4 1.1.1.1      # a hop in 100.64.0.0/10 right after your router means CGNAT
ip -6 addr show scope global    # a global address starting with 2 or 3 means IPv6 works
```

Compare the `ip=` value with the WAN address on the router's status
page: if they differ, or the WAN address starts with 100.64 to 100.127,
inbound port forwarding cannot work.

### A dynamic DNS updater

```bash
#!/usr/bin/env bash
# /usr/local/bin/ddns-update: keep home.example.com pointing at this network's public IPv4 (Cloudflare DNS API)
# run from cron every 5 minutes: */5 * * * * /usr/local/bin/ddns-update
set -euo pipefail
ZONE_ID="<zone-id>"
RECORD_ID="<record-id>"
NAME="home.example.com"
TOKEN="$(cat /etc/ddns/cloudflare-token)"   # an API token allowed to edit DNS in one zone only

ip=$(curl -4 -fsS https://cloudflare.com/cdn-cgi/trace | awk -F= '/^ip=/{print $2}')
current=$(dig +short A "$NAME" @1.1.1.1 | tail -n 1)
[ "$ip" = "$current" ] && exit 0

curl -fsS -X PATCH "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records/$RECORD_ID" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  --data "{\"type\":\"A\",\"name\":\"$NAME\",\"content\":\"$ip\",\"ttl\":60,\"proxied\":false}" > /dev/null
echo "updated $NAME to $ip"
```

ddclient does the same for many DNS providers; most routers have a
built-in client for a few of them.

### TaskFlow staging at home through Cloudflare Tunnel

The staging stack runs on a mini PC with Ubuntu 26.04: the API and
MongoDB in Docker Compose, the API bound to loopback, and `cloudflared`
publishing only `staging.example.com`.

```yaml
# compose.yaml: TaskFlow staging on the home server; the API listens on loopback only
services:
  api:
    image: ghcr.io/example/taskflow-api:1.9.0
    restart: unless-stopped
    environment:
      NODE_ENV: staging
      MONGODB_URI: mongodb://mongo:27017/taskflow
    ports:
      - "127.0.0.1:3000:3000"
    depends_on:
      - mongo
  mongo:
    image: mongo:8.0
    restart: unless-stopped
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

```yaml
# /etc/cloudflared/config.yml: publish the staging API and nothing else
tunnel: <tunnel-uuid>
credentials-file: /etc/cloudflared/<tunnel-uuid>.json

ingress:
  - hostname: staging.example.com
    service: http://localhost:3000
  - service: http_status:404
```

```bash
# One-time setup on the home server (cloudflared installed from Cloudflare's package repository)
cloudflared tunnel login                                  # authorize the example.com zone in a browser
cloudflared tunnel create taskflow-staging                # prints the UUID, writes its credentials file
sudo install -d /etc/cloudflared
sudo cp ~/.cloudflared/<tunnel-uuid>.json /etc/cloudflared/
cloudflared tunnel route dns taskflow-staging staging.example.com   # CNAME to the tunnel
cloudflared tunnel --config /etc/cloudflared/config.yml ingress validate
sudo cloudflared service install                          # systemd unit that keeps the tunnel up
sudo ufw default deny incoming && sudo ufw enable         # nothing needs to come in
```

Then add a Cloudflare Access application for `staging.example.com` that
allows only the team's email addresses, so the staging API is never
anonymous. The last ingress rule is required: any other hostname gets a
404 instead of reaching the server.

### Admin access and a quick demo with Tailscale

```bash
# Join the tailnet with Tailscale SSH, so admins never need an open SSH port
curl -fsSL https://tailscale.com/install.sh -o install-tailscale.sh   # read it, then run it
sudo sh install-tailscale.sh
sudo tailscale up --ssh

# A temporary public HTTPS URL for a demo (needs Funnel enabled in the tailnet policy); Ctrl+C ends it
tailscale funnel 3000
```

### A VPS relay with WireGuard

The home server dials out to a small VPS; the VPS's nginx serves the
public hostname and forwards over the tunnel. Generate a key pair on each
side with `wg genkey | tee wg.key | wg pubkey > wg.pub`.

```ini
# /etc/wireguard/wg0.conf on the VPS (203.0.113.10): the public end of the tunnel
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <vps-private-key>

[Peer]
# the home server
PublicKey = <home-public-key>
AllowedIPs = 10.8.0.2/32
```

```ini
# /etc/wireguard/wg0.conf at home: dials out, so no inbound port is needed at home
[Interface]
Address = 10.8.0.2/24
PrivateKey = <home-private-key>

[Peer]
PublicKey = <vps-public-key>
Endpoint = 203.0.113.10:51820
AllowedIPs = 10.8.0.1/32
# Keep the NAT and CGNAT mapping open so the VPS can always reach home
PersistentKeepalive = 25
```

```nginx
# /etc/nginx/sites-available/staging-relay.conf on the VPS: public HTTPS in, WireGuard tunnel to home
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
    server_name staging.example.com;
    ssl_certificate     /etc/letsencrypt/live/staging.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/staging.example.com/privkey.pem;

    # Only the team's office and VPN ranges; everyone else gets 403
    allow 198.51.100.0/24;
    deny all;

    location / {
        proxy_pass http://10.8.0.2:3000;      # the home server's WireGuard address
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;             # fail fast if the tunnel is down
    }
}
```

Start both ends with `sudo systemctl enable --now wg-quick@wg0`, open UDP
51820 on the VPS only, and check the handshake with `sudo wg show`. On
the home server the API must listen on the WireGuard address (or on all
interfaces with `ufw` allowing only `10.8.0.1`). The nginx file passes
`nginx -t` (checked with nginx 1.30).

## Best practices

- Publish as little as possible: private access (Tailscale, WireGuard)
  for admin, a tunnel with a login for anything shared, open ports last.
- Never forward SSH, databases, or admin panels; turn off UPnP.
- Put exposed machines on their own network segment.
- Keep the server patched automatically, and the router's firmware too.
- Back up off site and test restores; RAID is not a backup.
- Use a UPS with automatic shutdown, and measure real power draw.
- Keep production in the cloud; use home for staging, CI, and tools.
- Write the setup down as code (cloud-init, Compose, Ansible), so a dead
  disk or a move is a rebuild, not a disaster.

## In production

- **The site works on the home Wi-Fi but not from a phone on mobile
  data.** *Detect:* external checks time out; the router's WAN address
  is in 100.64.0.0/10. *Cause:* carrier-grade NAT, so the port forward
  never receives traffic. *Fix:* a tunnel (Cloudflare Tunnel, Tailscale
  Funnel, VPS relay), IPv6, or a public IPv4 from the ISP.
- **The domain stops resolving to the house every few days.**
  *Detect:* `dig home.example.com` returns an old address after the
  router reconnects. *Cause:* the ISP changed the dynamic IP and nothing
  updated DNS. *Fix:* a dynamic DNS client with a short TTL, or a tunnel,
  which does not care about the home address.
- **Certificate renewal fails at home.**
  *Detect:* certbot reports an HTTP-01 challenge timeout. *Cause:* the
  ISP blocks inbound port 80, or there is no port forward for it.
  *Fix:* the DNS-01 challenge, or let the tunnel provider handle TLS.
- **Staging is painfully slow for the team.**
  *Detect:* responses are fast on the LAN but slow outside; the upload
  link is saturated in the router's graphs. *Cause:* asymmetric upload
  bandwidth. *Fix:* serve static assets from a CDN or object storage,
  compress responses, or move the shared parts to a small cloud server.
- **The server corrupted its database after a power cut.**
  *Detect:* MongoDB refuses to start or reports an unclean shutdown.
  *Cause:* sudden power loss. *Fix:* restore from the off-site backup;
  add a UPS with NUT so the next outage ends in a clean shutdown.

## Important terminology

- **Homelab:** servers and network gear run at home for learning and
  personal use.
- **Dynamic IP / dynamic DNS:** an address the ISP can change, and a
  client that keeps a DNS name pointed at it.
- **Port forwarding:** a router rule sending a public port to one
  internal machine.
- **CGNAT:** carrier-grade NAT, where the ISP shares public addresses
  among customers (100.64.0.0/10 on the customer side).
- **Outbound tunnel:** a connection the home server opens to an edge,
  through which inbound requests are delivered.
- **Cloudflare Tunnel / Access:** Cloudflare's outbound connector, and
  its login layer in front of published apps.
- **Tailscale / Funnel:** a WireGuard-based mesh VPN, and its feature
  for publishing a local service to the internet.
- **WireGuard:** a fast, simple VPN protocol built into Linux.
- **UPS / NUT:** a battery backup, and software that shuts servers down
  cleanly when the battery runs low.
- **3-2-1 backups:** three copies, on two kinds of media, one off site.

## Common mistakes and misconceptions

- Forwarding SSH or a database port "just for a while".
- Assuming port forwarding is broken when the ISP uses CGNAT.
- Running production for paying users on a home connection.
- Buying a loud, 150 W rack server for a workload a 10 W mini PC handles.
- Treating a RAID mirror or a second disk in the same box as a backup.
- Leaving UPnP on, so any device can open ports.
- Ignoring upload speed when sizing what home can serve.
- Running a mail server from a residential connection.

## Revision questions

1. Why can a home behind CGNAT make outbound connections but not accept
   inbound ones, and how do you detect it?
2. How do Cloudflare Tunnel, Tailscale Funnel, and a VPS with WireGuard
   each get traffic to a home server, and when would you pick each?
3. What does `PersistentKeepalive = 25` do in the home server's
   WireGuard configuration, and why does it matter behind NAT?
4. Calculate: a home connection uploads at 40 Mbit/s. How many
   simultaneous 8 Mbit/s video streams can it serve? (40 / 8 = 5, before
   any other traffic.)
5. A used server idles at 160 W and a mini PC at 10 W. How much energy
   does each use per year? (160 x 8.76 = about 1,402 kWh; 10 x 8.76 =
   about 88 kWh.)
6. Why does Let's Encrypt HTTP-01 fail when an ISP blocks port 80, and
   what are the alternatives?
7. Which services are good candidates for a home server, and which
   should stay in the cloud?
8. Design TaskFlow staging at home: what runs where, how the team
   reaches it, and how it is backed up.

## Further learning

- [Cloudflare Tunnel](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/)
- [Cloudflare Tunnel configuration file](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/local-management/configuration-file/)
- [Tailscale Funnel](https://tailscale.com/kb/1223/funnel)
- [WireGuard quick start](https://www.wireguard.com/quickstart/)
- [RFC 6598: Shared Address Space for CGN](https://www.rfc-editor.org/rfc/rfc6598)
- [Let's Encrypt challenge types](https://letsencrypt.org/docs/challenge-types/)
- [Network UPS Tools](https://networkupstools.org/)
- Next: [servers interview questions and answers](interview-questions-and-answers.md). Back to the [servers overview](../servers.md).
