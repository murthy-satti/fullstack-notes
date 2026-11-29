# Load Balancing Cheat Sheet

Quick revision of load balancing algorithms, layer 4 and layer 7
internals, and load balancer options, for the day before an interview or
a design review.

## Key commands

| Command | What it does |
|---|---|
| `sudo ipvsadm -A -t 192.0.2.10:443 -s mh` | Creates an IPVS virtual service with Maglev hashing |
| `sudo ipvsadm -a -t 192.0.2.10:443 -r 10.0.1.11:443 -g -w 1` | Adds a real server with direct routing (`-g`) |
| `sudo ipvsadm -L -n --stats` | Connections and bytes per real server |
| `ping -M do -s 1472 -c 3 10.0.1.11` | Tests whether a full 1,500-byte packet passes unfragmented |
| `tracepath -n 10.0.1.11` | Shows the path MTU hop by hop |
| `sudo nginx -t` | Validates an Nginx configuration before reload |
| `aws elbv2 modify-target-group-attributes --target-group-arn <arn> --attributes Key=load_balancing.algorithm.type,Value=least_outstanding_requests` | Switches an ALB target group to least outstanding requests |
| `hcloud load-balancer add-target taskflow-lb --label-selector app=taskflow-api --use-private-ip` | Adds every labeled Hetzner server as a private target |
| `node lb-lab/compare-hashing.mjs` | Measures balance and disruption of hashing schemes |

## Key configuration

```ini
# /etc/haproxy/haproxy.cfg (excerpt)
backend taskflow_api
    balance random(2)                      # power of two choices; default since 3.3
    default-server check inter 2s fall 3 rise 2 slowstart 30s
    server api1 10.0.1.11:3000 weight 100
    server api3 10.0.3.11:3000 weight 200

backend thumbnail_cache
    balance uri
    hash-type consistent sdbm avalanche
    hash-balance-factor 150                # bounded loads: max 1.5 x average
    server cache1 10.0.5.11:8080 check id 1
```

```nginx
# /etc/nginx/conf.d/taskflow-reencrypt.conf (excerpt)
upstream taskflow_api_tls {
    least_conn;
    server 10.0.1.11:3443;
    keepalive 32;                          # idle connections per worker process
}
location / {
    proxy_pass https://taskflow_api_tls;
    proxy_ssl_server_name on;
    proxy_ssl_verify on;
    proxy_ssl_trusted_certificate /etc/nginx/tls/internal-ca.pem;
}
```

```bash
# LVS direct routing: on each real server
sudo sysctl -w net.ipv4.conf.all.arp_ignore=1
sudo sysctl -w net.ipv4.conf.all.arp_announce=2
sudo ip addr add 192.0.2.10/32 dev lo
```

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| An HTTP API behind one balancer | Least outstanding requests | Approximates one shared queue |
| Many independent balancers or sidecars | Power of two choices or Peak EWMA | Avoids herding on stale data |
| A cache or sharded tier | Ring with virtual nodes or Maglev, plus bounded loads | Moves about 1/N of keys; caps hot servers |
| Numbered storage shards | Jump hash | No memory; add or remove only at the end |
| Huge client and backend counts | Deterministic subsetting | Equal clients per backend, fewer connections |
| Large responses on your own network | L4 with DSR or tunnels | Responses skip the balancer |
| Per-request HTTP/2 or gRPC balancing | An L7 proxy | L4 pins a connection to one backend |
| Key must stay on the backend | TLS passthrough with SNI routing | Balancer never decrypts |
| HTTP on AWS / non-HTTP on AWS | ALB / NLB | L7 rules and WAF / any TCP, UDP, QUIC |
| Your own Envoy config, managed | ELB for Envoy | Envoy filters without running proxies |
| Global users | Google global ALB, Front Door, or Cloudflare | One anycast entry, per-request failover |
| Small budget on one provider | Its managed LB (Hetzner, DigitalOcean) | Flat price, traffic often included |
| Bare metal Kubernetes | MetalLB, Cilium | No cloud controller to provision LBs |

## Numbers and defaults to remember

| Item | Value |
|---|---|
| M/M/1 latency | `1 / (mu - lambda)`: 100 req/s capacity at 80 req/s gives 50 ms |
| Simulation, 10 backends at 80% | Random 49.7 ms, round robin 29.5, two choices 21.0, least outstanding 13.6 |
| Smooth WRR, weights 5:1:1 | `a a b a c a a` |
| Modulo hashing, N to N + 1 | Moves `N / (N + 1)` of keys: 91% from 10 to 11 |
| Ring spread | About `1 / sqrt(v)`; nginx uses 160 points per weight |
| Maglev table | Prime size; Envoy 65,537, Cilium 16,381 |
| Bounded loads | HAProxy `hash-balance-factor` 125 to 200 |
| Peak EWMA | Cost `ewma x (in flight + 1)`; decay 10 s |
| HAProxy defaults | `random` with 2 draws since 3.3; `roundrobin` max 4,095 servers |
| IPVS | `wlc` default scheduler; `-g` default forwarding |
| Packet rate | 10 Gbit/s at 64-byte frames = 14.88 Mpps, 67 ns per packet |
| Encapsulation | IPIP 20, GRE 24, GUE 32+, GENEVE 36+, VXLAN 50 bytes |
| MSS behind IPIP | 1,500 - 20 - 20 - 20 = 1,440 |
| NLB source NAT | About 55,000 connections per target address and port |
| PROXY v2 | 12-byte signature, `0x21`, `0x11` for TCP over IPv4, AWS TLV `0xEA` |
| Kubernetes IPVS mode | Deprecated 1.35, off by default 1.40, removal planned 1.43 |
| Retirements | Azure Basic LB 2025-09-30, App Gateway v1 2026-04-28, Front Door classic 2027-03-31, Ingress NGINX March 2026 |
| New | ELB for Envoy, generally available 2026-11-25 |

## Top mistakes

- **Round robin for uneven requests.** Use least outstanding requests.
- **Least-loaded on stale data across many balancers.** Sample two.
- **Modulo hashing for caches.** Use consistent hashing.
- **One ring point per server.** Use 100 to 200 points or Maglev.
- **No outlier detection.** A fast-failing backend becomes a sinkhole.
- **Ignoring MTU in tunnels.** Clamp the MSS or use jumbo frames.
- **PROXY protocol on one side only.** Change both ends together.
- **Per-node TLS ticket keys.** Share one rotated key.
- **An L4 balancer in front of gRPC.** Balance per request at L7.
- **One managed balancer per microservice.** Share one with rules.
- **New work on retired products.** Check lifecycles first.

## Where to go deeper

- [Load balancing algorithms](load-balancing-algorithms.md)
- [Layer 4 and layer 7 internals](layer-4-and-layer-7-internals.md)
- [Load balancer options compared](load-balancer-options-compared.md)
- [Load balancing interview questions and answers](interview-questions-and-answers.md)
- [Load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md)
  in the DevOps section

Back to the [load balancing overview](../load-balancing.md).
