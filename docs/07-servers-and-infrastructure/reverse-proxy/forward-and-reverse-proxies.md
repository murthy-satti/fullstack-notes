# Forward and Reverse Proxies

A proxy is a program that sits between two parties in an HTTP exchange
and forwards messages over its own connections. Which party chose it
decides what kind of proxy it is: a **forward proxy** is chosen by the
client (a laptop or server configured to send its outbound traffic
through it), a **reverse proxy** is chosen by the site owner (it *is*
`api.example.com` as far as clients know), and a **transparent** or
interception proxy is chosen by the network operator and configured on
nobody's machine. Nginx, HAProxy, Envoy, and Caddy can play all of these
roles; the configuration and the trust relationships are what differ.

This lesson explains what a reverse proxy does to a request on the way
through, why buffering slow clients matters, exactly which headers a
proxy adds, removes, and rewrites, how to recover the real client IP
address without letting clients forge it (`X-Forwarded-For`, the
standard `Forwarded` header, Express `trust proxy`, the Nginx realip
module, and the PROXY protocol), and how routing by host name and path
works. Load-balancing algorithms and health checks are covered in
[load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md);
`proxy_pass` URI rules, upstream keep-alive, and caching in
[proxying, upstreams, and caching](../nginx/proxying-upstreams-and-caching.md).

## Why it matters

Every production request to TaskFlow passes at least one reverse proxy,
and each proxy changes the request. If you do not know what changed, you
get bugs that look like application bugs: every user shares one rate
limit because `req.ip` is the proxy's address; an attacker bypasses an IP
allow-list by sending `X-Forwarded-For: 10.0.0.1`; the app builds
`http://` links and insecure cookies because TLS ended at the proxy; a
backend that serves several host names returns the wrong site because
Nginx sent `Host: taskflow_api`, the name of the upstream group.

Proxies also decide how the system behaves under stress. A buffering
proxy lets eight synchronous Python workers serve hundreds of slow
mobile clients; without one, the same eight workers are tied up by the
eight slowest phones. Knowing which job each hop does is what lets you
put each job in exactly one place.

## Real-world usage

- **The HTTP specification.** [RFC 9110, section 3.7](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.7)
  defines the three intermediaries: a proxy is "chosen by the client",
  a "gateway (a.k.a. 'reverse proxy')" acts "as an origin server for the
  outbound connection but translates received requests and forwards them
  inbound", and an "interception proxy" (also known as a "transparent
  proxy") "is not chosen by the client". Section 7.6.1 requires every
  intermediary to remove the `Connection` header and the fields it names
  before forwarding.
- **Express.** The [behind proxies guide](https://expressjs.com/en/guide/behind-proxies.html)
  warns that with `trust proxy` set to `true`, "the last reverse proxy
  trusted" must remove or overwrite `X-Forwarded-For`, `X-Forwarded-Host`,
  and `X-Forwarded-Proto`, "otherwise it may be possible for the client
  to provide any value".
- **AWS Application Load Balancer.** The
  [X-Forwarded headers page](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/x-forwarded-headers.html)
  documents `append` (the default), `preserve`, and `remove` modes for
  `X-Forwarded-For` and cautions that the entries "can only be considered
  trustworthy if added by systems that are properly secured within the
  network". ALB rejects a request whose `X-Forwarded-For` holds more than
  30 addresses with its own status code 463.
- **Google Cloud load balancing.** The
  [Application Load Balancer overview](https://docs.cloud.google.com/load-balancing/docs/https)
  builds `X-Forwarded-For: [SUPPLIED_VALUE,]CLIENT_IP,LOAD_BALANCER_IP`,
  adds `Via: 1.1 google`, and warns that it "does not verify any IP
  addresses that precede CLIENT_IP,LOAD_BALANCER_IP".
- **Gunicorn.** The [deployment guide](https://gunicorn.org/deploy/)
  says that with the default synchronous workers "you must ensure the
  proxy buffers slow clients; otherwise Gunicorn becomes vulnerable to
  denial-of-service attacks".
- **Cloudflare.** The guide to
  [restoring original visitor IPs](https://developers.cloudflare.com/support/troubleshooting/restoring-visitor-ips/restoring-original-visitor-ips/)
  passes the client address in `CF-Connecting-IP`, publishes its edge
  ranges at [cloudflare.com/ips](https://www.cloudflare.com/ips/), and
  configures Nginx with `set_real_ip_from` and
  `real_ip_header CF-Connecting-IP`.

**Popular tools and providers:** Nginx, HAProxy, Caddy, Traefik, Envoy,
and Apache httpd (`mod_proxy`) as reverse proxies; Squid and Nginx's
`tunnel` module as forward proxies; AWS Application Load Balancer, Google
Cloud Application Load Balancers, Azure Application Gateway and Front
Door; and CDNs such as Cloudflare, Amazon CloudFront, Fastly, and Akamai,
which are reverse proxies at the edge.

## How it works

### Three kinds of proxy

![Diagram: three rows. A forward proxy is chosen by the client: a client with HTTPS_PROXY set sends CONNECT host:443 to a forward proxy with an egress allow-list, which opens a blind TCP tunnel to any internet origin; the origin sees the proxy's address and the proxy controls and protects the clients. A reverse proxy is chosen by the site owner: any browser sends HTTPS to the site, which is the reverse proxy, and the proxy sends HTTP to backends on 127.0.0.1 ports 3001 and 3002; the client sees only the proxy and the proxy hides the servers. A transparent or interception proxy is chosen by the network: an unaware client sends packets to the origin's IP, a router redirects port 80 to the proxy, and the proxy opens a new connection; nobody configures it on the client, and inspecting HTTPS needs a trusted interception CA on every device.](proxy-types-compared.svg)

| | Forward proxy | Reverse proxy | Transparent (interception) proxy |
|---|---|---|---|
| Chosen by | The client (settings, `HTTPS_PROXY`, a PAC file) | The site owner (DNS points at it) | The network operator (routing or firewall rules) |
| Works for | The clients behind it | The servers behind it | The network owner |
| Hides | The client's address from origins | The servers' addresses from clients | Itself |
| HTTPS | `CONNECT host:443` opens a blind tunnel; it cannot read the traffic | Terminates TLS with the site's certificate | Can only inspect HTTPS with its own CA installed on every device |
| Typical software | Squid, Nginx `tunnel` (1.31+), cloud egress filters, corporate secure web gateways | Nginx, HAProxy, Caddy, Traefik, Envoy, cloud load balancers, CDNs | Captive portals, ISP caches, corporate filters |
| Typical use | Egress allow-lists for private servers, web filtering, a fixed outbound IP for partner allow-lists, package caches | Everything on this page | Wi-Fi sign-in pages, content filtering |

How a forward proxy carries each kind of request:

- **Plain HTTP:** the client sends the full URL in the request line
  (`GET http://example.net/status HTTP/1.1`), and the proxy fetches it.
- **HTTPS:** the client sends `CONNECT example.net:443 HTTP/1.1`; on a
  `200` the proxy relays bytes in both directions and sees only the TLS
  handshake's SNI host name, never paths, headers, or bodies. It can
  allow or deny by host name and port, which is enough for egress
  control.

"Transparent" has a second meaning to watch for: a reverse proxy that
connects to the backend *from the client's IP address* (Linux TPROXY;
Nginx `proxy_bind $remote_addr transparent`) so the backend sees the
real source address without any header. It needs root privileges,
special routing, and the backend's replies must flow back through the
proxy, so headers or the PROXY protocol are far more common.

### What a reverse proxy does

| Job | What happens | Where to go deeper |
|---|---|---|
| TLS termination | Holds certificates, negotiates HTTP/2 and HTTP/3 with clients, speaks plain HTTP (or re-encrypts) inward | [TLS termination](../../08-devops-and-deployment/ssl-certificates/tls-termination-and-troubleshooting.md) |
| Routing | Picks a backend by host name, path, header, or cookie | This page |
| Load balancing and failover | Spreads requests, retries connection failures on another instance | [Load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md) |
| Buffering | Absorbs slow uploads and downloads so the app is not held hostage | This page |
| Limits | Body size (`413`), header size (`400`/`431`), timeouts (`408`), rate limits (`429`) | [Nginx proxying and limits](../nginx/proxying-upstreams-and-caching.md) |
| Compression and caching | gzip or Brotli, cached responses, microcaching | [HTTP and CDN caching](../../05-application-architecture/caching/http-and-cdn-caching.md) |
| Header handling | Removes hop-by-hop headers, adds forwarding headers and a request ID | This page |
| Connection management | Many client connections become a few pooled keep-alive upstream connections | [Debugging proxy chains](debugging-proxy-chains.md) |
| Static files | Serves the Vite build directly, without the app | [Nginx](../nginx.md) |

The cost of the extra hop is small: in a loopback test with Nginx 1.31
and an Express 5 app on a laptop, 3,000 sequential keep-alive requests
averaged 0.29 ms direct and 0.73 ms through Nginx, so the proxy added
about 0.44 ms per request. A cross-zone hop to a cloud load balancer
adds roughly a network round trip instead.

### Buffering slow clients

A reverse proxy keeps two connections per request: a client connection
that may be slow (a phone on a weak mobile link) and an upstream
connection over a fast private network. By default Nginx buffers both
directions:

- **Request bodies** (`proxy_request_buffering on`): Nginx reads the whole
  upload, in memory up to `client_body_buffer_size` (8 or 16 KB) and then
  in a temporary file, before it sends anything upstream. The app
  receives the body at network speed, and oversized bodies are rejected
  with `413` against `client_max_body_size` (default `1m`) before the app
  sees them.
- **Responses** (`proxy_buffering on`): Nginx reads the backend's answer
  as fast as the backend sends it, into `proxy_buffers` (8 buffers of one
  memory page, 4 or 8 KB) and then into a temporary file of up to
  `proxy_max_temp_file_size` (default `1024m`), and frees the upstream
  connection while it writes to the client at the client's pace.

![Diagram: a 1 MB response to a client on a 50 KB per second mobile link, over 20 seconds. Without a buffering proxy the app worker is busy for all 20 seconds because it can only send at the client's pace, and the client receives the megabyte over 20 seconds. With a buffering proxy the app worker finishes after about 50 milliseconds and is free for the next request, while the proxy holds the response in buffers and writes it at the client's pace for 20 seconds; the client still receives it over 20 seconds. With 8 synchronous workers, throughput is 0.4 requests per second without buffering and 160 requests per second with it.](slow-client-buffering.svg)

The worked numbers: a 1 MB response at 50 KB/s takes 20 seconds to
deliver. A server with 8 synchronous workers (Gunicorn's default `sync`
worker class, or a PHP-FPM pool of 8 children) can then finish at most
8 / 20 s = 0.4 requests per second while slow clients are downloading.
With a buffering proxy, each worker spends about 50 ms per request, so
the same 8 workers handle 8 / 0.05 s = 160 requests per second, and the
proxy, which handles tens of thousands of idle connections in one event
loop, does the waiting.

Node.js is not blocked the same way, because one event loop serves many
sockets, but each slow client still pins response buffers in the
process's memory, and a slow upload keeps a request handler waiting for
its body. Buffering is wrong only for responses that must arrive as they
are produced (server-sent events, streaming downloads, long polling),
which are covered in
[proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md).

### What a proxy changes on the way through

On the request side:

1. **The request line.** A forward proxy turns `GET http://example.net/x`
   into `GET /x`. A reverse proxy may rewrite the path, for example
   strip `/api` (see routing below).
2. **`Host`.** Proxies disagree here. Nginx sends `Host: $proxy_host` by
   default, which is the name in `proxy_pass` (`taskflow_api` for an
   upstream group), so you almost always set
   `proxy_set_header Host $host`. Caddy and Traefik (`passHostHeader`
   defaults to true) pass the client's `Host` unchanged. AWS ALB passes
   it but appends the listener port when it is not 80 or 443 unless
   `routing.http.preserve_host_header.enabled` is true.
3. **Hop-by-hop headers are removed.** `Connection` and every header it
   names, plus `Keep-Alive`, `Proxy-Connection`, `TE`,
   `Transfer-Encoding`, and `Upgrade`, describe one connection and must
   not travel further (RFC 9110, section 7.6.1). That is why WebSockets
   need explicit configuration, and why Nginx 1.31 rejects HTTP/2 and
   HTTP/3 requests that carry these headers at all.
4. **Forwarding headers are added.** The proxy records what it saw on the
   client connection, because the backend's TCP peer is now the proxy.
5. **A request ID** (`X-Request-Id`, or a W3C `traceparent`) is added so
   every hop's log line can be joined.

On the response side, Nginx does not pass the backend's `Date`,
`Server`, `X-Pad`, and `X-Accel-*` headers (it sends its own `Date` and
`Server`), rewrites `Location` and `Refresh` headers that point at the
upstream address (`proxy_redirect default`), and can rewrite cookie
attributes (`proxy_cookie_domain`, `proxy_cookie_path`,
`proxy_cookie_flags`). It may also compress the body, turning a
`Content-Length` response into a chunked one.

The forwarding headers in practice:

| Header | Set by | Example | Meaning | Trust it when |
|---|---|---|---|---|
| `X-Forwarded-For` | Each proxy appends its peer's address | `203.0.113.66, 198.51.100.7` | Client and proxy addresses, oldest first | You count entries from the right, up to your own proxies |
| `X-Forwarded-Proto` | The proxy that terminated TLS | `https` | Scheme the client used | The last hop you trust overwrites it |
| `X-Forwarded-Host` | Proxies that rewrite `Host` | `app.example.com` | Host the client asked for | The last hop you trust overwrites it |
| `X-Forwarded-Port` | Some load balancers (ALB) | `443` | Port the client connected to | As above |
| `X-Real-IP` | Nginx configurations, by convention | `203.0.113.66` | One address: the proxy's view of the client | Only your proxy sets it |
| `Forwarded` | RFC 7239 proxies | `for=203.0.113.66;proto=https;host=app.example.com` | All of the above in one standard header | As for `X-Forwarded-For`; few frameworks read it |
| `Via` | Proxies that follow RFC 9110 | `1.1 google` | Protocol and name of each hop | Debugging only; Nginx does not add it by default |
| `CF-Connecting-IP`, `CloudFront-Viewer-Address` | One CDN | `203.0.113.66`, `203.0.113.66:46532` | The CDN's view of the client | The connection really came from that CDN |

`X-Forwarded-*` headers were never standardized, so details vary: ALB
can append the client port (`routing.http.xff_client_port.enabled`) and
brackets IPv6 addresses when it does, and Google Cloud appends two
addresses (the client and the load balancer itself) in one step.

### The standard Forwarded header

[RFC 7239](https://www.rfc-editor.org/rfc/rfc7239.html) puts the same
information in one header with named parameters `for`, `by`, `proto`,
and `host`. Each proxy appends one comma-separated element:

```text
Forwarded: for=192.0.2.60;proto=http;by=203.0.113.43
Forwarded: for=192.0.2.43, for=198.51.100.17
Forwarded: for="[2001:db8:cafe::17]:4711"
Forwarded: for=_hidden, for=unknown
```

IPv6 addresses and anything with a port must be quoted and bracketed,
`unknown` means the proxy does not know, and identifiers that start with
an underscore are deliberately obfuscated. The header is cleaner, but
support is thin: Express's `trust proxy` reads only `X-Forwarded-For`,
and Nginx has no built-in variable for it, so most stacks send both and
rely on the `X-Forwarded-*` family. If you add `Forwarded` at the edge,
overwrite it rather than append to whatever the client sent.

### Getting the real client IP safely

The backend's TCP peer is the nearest proxy, so the client's address
must come from a header, and headers can be forged. The rule that makes
it safe:

1. Start from the TCP peer (`req.socket.remoteAddress`). If it is not
   one of your proxies, it is the client; ignore every header.
2. Otherwise read `X-Forwarded-For` from the **right**. Each entry was
   appended by the hop to its right, so an entry is only as trustworthy
   as the proxy that wrote it.
3. Skip entries that are your own proxies' addresses. The first address
   that is not one of your proxies is the client.
4. Everything to the left of it was supplied by the client and is
   ignored.

![Diagram: a client at 203.0.113.66 sends a request through a CDN edge at 198.51.100.7, a load balancer at 10.0.1.5, and nginx at 127.0.0.1 to Express. The client sends a forged X-Forwarded-For of 192.0.2.99; the CDN forwards 192.0.2.99, 203.0.113.66; the load balancer forwards 192.0.2.99, 203.0.113.66, 198.51.100.7; nginx forwards 192.0.2.99, 203.0.113.66, 198.51.100.7, 10.0.1.5. Express with trust proxy 3 walks from the right: 10.0.1.5 is the load balancer and is skipped, 198.51.100.7 is the CDN edge and is skipped, 203.0.113.66 is the first untrusted address and becomes req.ip, and 192.0.2.99 was typed by the client and is ignored.](forwarded-headers-chain.svg)

If you take the leftmost entry instead, a client can bypass per-IP rate
limits with a new value per request, pass an "office IPs only" check
with `X-Forwarded-For: 10.0.0.5`, poison audit logs, or dodge geo rules.
The other half of the attack is reaching your origin without going
through the CDN; lock the origin to the CDN's ranges or its
authenticated origin connection so the chain you trust is the only path
in.

#### Express: `trust proxy`

Express decides `req.ip`, `req.ips`, `req.protocol`, and `req.hostname`
from the `trust proxy` setting (implemented by the `proxy-addr` package).
The same request, sent from `127.0.0.1` with
`X-Forwarded-For: 203.0.113.66, 198.51.100.7`, `X-Forwarded-Proto: https`,
and `X-Forwarded-Host: evil.example.net`, through Express 5.3:

| `trust proxy` | `req.ip` | `req.protocol` | `req.hostname` | Meaning |
|---|---|---|---|---|
| `false` (default) | `127.0.0.1` | `http` | `127.0.0.1` | No proxy is trusted; headers ignored |
| `1` | `198.51.100.7` | `https` | `evil.example.net` | Trust the TCP peer only, take the rightmost entry |
| `2` | `203.0.113.66` | `https` | `evil.example.net` | Trust the peer and one more hop |
| `"loopback"` | `198.51.100.7` | `https` | `evil.example.net` | Trust 127.0.0.0/8 and ::1 |
| `"loopback, 198.51.100.0/24"` | `203.0.113.66` | `https` | `evil.example.net` | Trust loopback and a CDN range |
| `true` | `203.0.113.66` | `https` | `evil.example.net` | Trust everything: the leftmost entry, which any client can set |

The table shows three rules. `true` is never right for a public
service. `X-Forwarded-Host` and `X-Forwarded-Proto` are believed as soon
as the peer is trusted, so your last proxy must overwrite them
(`req.hostname` became `evil.example.net` in every trusted row). And a
hop count is only safe when every path to the app has the same number of
hops; a client that can reach the app directly is "one hop closer", so
its forged entry is trusted.

Name ranges rather than counting when you can. Express understands
`loopback` (`127.0.0.1/8`, `::1/128`), `linklocal` (`169.254.0.0/16`,
`fe80::/10`), `uniquelocal` (`10.0.0.0/8`, `172.16.0.0/12`,
`192.168.0.0/16`, `fc00::/7`), explicit addresses and CIDR blocks, and a
function. One trap from the same test: with `"loopback"` trusted, a
client that itself connects from loopback (a script on the server)
could set any `req.ip` it liked, because its real address was trusted
as a proxy. Trusted ranges must never contain real clients, which is
why `"uniquelocal"` is risky when other services in the VPC also call
the API.

#### Nginx: the realip module

When Nginx sits behind a load balancer or CDN, make Nginx itself see
the client, so its access log, `limit_req`, `allow`/`deny`, and the
`X-Forwarded-For` it builds are all correct:

- `set_real_ip_from` lists trusted proxy addresses or CIDR blocks.
- `real_ip_header` names the header to read (`X-Real-IP` by default;
  `X-Forwarded-For`, `CF-Connecting-IP`, or `proxy_protocol`).
- `real_ip_recursive` (default `off`) decides how far to walk. With it
  off, Nginx takes the last address in the header. With it on, Nginx
  skips trusted addresses from the right and takes the first untrusted
  one.

Tested on Nginx 1.31.10 with `set_real_ip_from 127.0.0.1` and
`set_real_ip_from 198.51.100.0/24`, and the header
`X-Forwarded-For: 203.0.113.66, 198.51.100.7`: with
`real_ip_recursive off`, `$remote_addr` became `198.51.100.7` (the CDN
edge, wrong); with it `on`, `$remote_addr` became `203.0.113.66` (the
client). `$realip_remote_addr` keeps the original peer, which is worth
logging. Put these directives at `http` or `server` level: the module
runs before location matching, and in the same test a
`real_ip_recursive on` inside a `location` had no effect.

The realip module is not built by default from source
(`--with-http_realip_module`), but nginx.org's packages, including the
Windows build used for these tests, are built with it; confirm on your
server with `nginx -V 2>&1 | grep -o with-http_realip_module`.

### The PROXY protocol

A layer 4 proxy forwards bytes, not HTTP messages, so it cannot add a
header, and with TLS passthrough nobody in the middle can. The PROXY
protocol, published by HAProxy, solves this by sending a small header at
the very start of each TCP connection, before any application data:

```text
PROXY TCP4 203.0.113.66 10.0.1.20 51234 443\r\n
```

Version 1 is that one text line (at most 107 bytes). Version 2 is
binary: a fixed 12-byte signature
(`\x0D\x0A\x0D\x0A\x00\x0D\x0A\x51\x55\x49\x54\x0A`), a version and
command byte, the addresses, and optional type-length-value fields such
as TLS details. Three rules from the specification decide whether it is
safe:

- The receiver **must not guess** whether a header is present. A port
  either always expects it or never does, so a public port cannot also
  accept direct connections.
- Only trusted proxies may send it; firewall the port so nothing else
  can connect, or anyone can claim any address.
- It must not be used on connections that carry several clients'
  requests (an HTTP/2 or keep-alive connection pool from an L7 proxy),
  because the receiver would attribute every request to one address.

Support: Nginx accepts it with `listen ... proxy_protocol` and exposes
`$proxy_protocol_addr` (or replaces `$remote_addr` with
`real_ip_header proxy_protocol`), and its `stream` module sends version
1 with `proxy_protocol on` and version 2 with `proxy_protocol v2` (since
1.31.4). HAProxy sends with `send-proxy` or `send-proxy-v2` and accepts
with `accept-proxy`; AWS Network Load Balancer sends version 2 when the
target group attribute `proxy_protocol_v2.enabled` is true; Traefik
accepts it from `entryPoints.<name>.proxyProtocol.trustedIPs`; Envoy has
a `proxy_protocol` listener filter. A layer 4 tier example with SNI
routing is in
[load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md#a-layer-4-tier-with-the-proxy-protocol).

### Routing by host and path

**Host-based routing** uses the TLS SNI name to pick a certificate and
the `Host` header to pick a site: `server_name` in Nginx,
`Host(...)` rules in Traefik, site blocks in Caddy, host conditions in
ALB listener rules. Requests for names you do not serve land in the
default server, so make it refuse them (`return 444`, or
`ssl_reject_handshake on` to fail the TLS handshake) instead of serving
your main site under someone else's domain.

**Path-based routing** sends `/api/` to the API and everything else to
the web build. The decision that causes most bugs is whether the prefix
is kept:

| Approach | The app receives | The app must | Example |
|---|---|---|---|
| Keep the prefix | `/api/tasks` | Mount its router at `/api` | Nginx `proxy_pass http://taskflow_api;` (no URI part) |
| Strip the prefix | `/tasks` | Build public links with `/api` itself, or read `X-Forwarded-Prefix` | Nginx `proxy_pass http://taskflow_api/;`, Caddy `handle_path /api/*`, Traefik `stripPrefix` (which sets `X-Forwarded-Prefix`) |

Keeping the prefix is easier to reason about: the same path appears in
browser dev tools, proxy logs, and app logs. Serving the API on the same
origin as the SPA (`app.example.com/api/`) also removes CORS preflights
and lets the session cookie stay `SameSite=Strict`; a separate
`api.example.com` is cleaner for third-party clients and independent
caching. Many teams run both, as TaskFlow does.

Beyond host and path, proxies route on headers and cookies (a canary
release that sends `Cookie: canary=1` to the new version), on the
method, and on weights. Keep routing rules in one tier: rules split
between a CDN, a load balancer, and Nginx are where "it works on
staging" bugs hide.

### Reverse proxy software at a glance

| Option | What it is | Strengths | Watch out for |
|---|---|---|---|
| Nginx | Event-driven web server and proxy, C, BSD license | Fast static files, huge install base, mature modules | Reload to change upstreams; several former NGINX Plus features only in recent versions |
| HAProxy | Dedicated L4 and L7 proxy and load balancer | Very fast, rich health checks and runtime API, detailed logs | Not a web server; configuration language takes practice |
| Caddy | Go web server with automatic HTTPS | Certificates and HTTP/3 by default, short config, sane proxy defaults | Smaller ecosystem; WebSockets close on config reload unless delayed |
| Traefik | Go edge router configured from Docker, Kubernetes, or files | Discovers backends automatically, built-in Let's Encrypt | Labels sprawl; many features in its commercial Hub product |
| Envoy | C++ proxy configured through APIs (xDS) | Dynamic config, gRPC, observability, service meshes | Verbose configuration; usually driven by a control plane |
| Cloud L7 load balancers | Managed reverse proxies (ALB, Google Cloud Application LB, Azure Application Gateway) | No servers to run, managed certificates, multi-zone | Fixed limits and timeouts, per-hour plus per-capacity pricing |
| CDNs | Global reverse proxies with caches | Cache and TLS near users, DDoS absorption | Another hop with its own timeouts and headers |

Nginx itself is covered in depth in [Nginx](../nginx.md), and managed
and software balancers are compared in
[load balancer options compared](../load-balancing/load-balancer-options-compared.md).

## When to use and when not to use

| Situation | Use | Avoid |
|---|---|---|
| Any public web app or API | A reverse proxy or managed load balancer in front of the app | Exposing the app's port directly |
| Several apps on one server or IP | Host- and path-based routing on one proxy | One public IP and certificate per app |
| Synchronous workers (Gunicorn, PHP-FPM, Puma) | Request and response buffering | Disabling buffering globally |
| SSE, streaming downloads, long polling | Buffering off for those routes only | Turning buffering off everywhere |
| You need the client IP | Trust exactly your proxies (`trust proxy` ranges, realip) | `trust proxy: true`, the leftmost `X-Forwarded-For` entry |
| An L4 load balancer or TLS passthrough in front | The PROXY protocol, or the balancer's client-IP preservation | Guessing per connection whether a PROXY header is present |
| Servers in a private subnet need outbound access to a few APIs | A forward proxy or egress filter with a domain allow-list | Giving every server a public IP |

## Practical examples

### An edge Nginx for TaskFlow behind a CDN

```nginx
# /etc/nginx/conf.d/taskflow-edge.conf: real client IPs, forwarding headers, host routing
# CDN edge ranges: generate this list from the CDN's published ranges and refresh it regularly
set_real_ip_from 198.51.100.0/24;
set_real_ip_from 2001:db8:100::/48;
real_ip_header   X-Forwarded-For;
real_ip_recursive on;

# RFC 7239 needs IPv6 addresses quoted and bracketed
map $remote_addr $forwarded_for {
    ~:      "\"[$remote_addr]\"";
    default $remote_addr;
}

log_format edge '$remote_addr peer=$realip_remote_addr "$request" $status '
                'rt=$request_time uct=$upstream_connect_time urt=$upstream_response_time '
                'rid=$request_id host=$host';

upstream taskflow_api {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

# Unknown host names: refuse the TLS handshake instead of serving a real site
server {
    listen 443 ssl default_server;
    ssl_reject_handshake on;
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;
    access_log /var/log/nginx/api.access.log edge;

    location / {
        proxy_pass http://taskflow_api;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $remote_addr;   # overwrite: one trusted value
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header Forwarded         "for=$forwarded_for;proto=$scheme;host=$host";
        proxy_set_header X-Request-Id      $request_id;
    }
}
```

- After the realip module has done its work, `$remote_addr` is the
  client, so this Nginx **overwrites** `X-Forwarded-For` with that one
  address instead of appending to the client-controlled chain. The app
  then needs to trust exactly one hop (`"loopback"`), and the forged
  entries never reach it.
- The `edge` log format records both the client and the real TCP peer,
  plus upstream timings and the request ID, which is what
  [debugging proxy chains](debugging-proxy-chains.md) relies on.
- The default server with `ssl_reject_handshake on` needs no certificate
  and stops scanners that connect by IP address from receiving your
  site.

### Express: trust exactly the proxies you run

```js
// src/app.js (excerpt): Express behind the edge Nginx above
import express from "express";

export const app = express();

// Nginx runs on the same host and is the only peer that may set forwarding headers
app.set("trust proxy", "loopback");

app.get("/whoami", (req, res) => {
  res.json({
    ip: req.ip,                 // the client, as Nginx determined it
    protocol: req.protocol,     // "https" from X-Forwarded-Proto
    hostname: req.hostname,     // from X-Forwarded-Host, which Nginx overwrites
    requestId: req.get("x-request-id"),
  });
});
```

For a setup where Nginx appends instead (`$proxy_add_x_forwarded_for`)
behind an ALB in `10.0.0.0/16`, use
`app.set("trust proxy", ["loopback", "10.0.0.0/16"])`, and make sure
nothing else in that VPC range calls the API directly.

### See exactly what the proxy sends

A header echo endpoint answers "what did my app actually receive?"
faster than any amount of reading configuration:

```js
// src/debug-echo.js: mount only in non-production, or behind an admin check
import express from "express";

export const debugEcho = express.Router();

debugEcho.get("/debug/echo", (req, res) => {
  res.json({
    url: req.originalUrl,
    peer: req.socket.remoteAddress,
    ip: req.ip,
    ips: req.ips,
    protocol: req.protocol,
    httpVersion: req.httpVersion,
    headers: req.headers,
  });
});
```

```bash
# Through the proxy, with a forged header, to see what survives
curl -s -H 'X-Forwarded-For: 192.0.2.99' https://api.example.com/debug/echo | jq '{ip, ips, peer, headers}'
```

Example output from a local run of the same setup: Nginx 1.31 appending
with `$proxy_add_x_forwarded_for`, `trust proxy` set to `"loopback"`,
and curl on the same machine sending `X-Forwarded-For: 203.0.113.66`
over plain HTTP (trimmed):

```text
{
  "ip": "203.0.113.66",
  "ips": ["203.0.113.66", "127.0.0.1"],
  "peer": "127.0.0.1",
  "headers": {
    "host": "127.0.0.1",
    "x-forwarded-for": "203.0.113.66, 127.0.0.1",
    "x-forwarded-proto": "http",
    "x-request-id": "272735392ad0fa0b98a15d762920974d"
  }
}
```

`req.ip` came out as the forged value, because the real client
(`127.0.0.1`, the curl process) was itself in the trusted `loopback`
range, so Express skipped it as if it were a proxy. The run also shows
that Nginx 1.31 sends no `Connection: close` upstream, part of the
keep-alive defaults introduced in 1.29.7.

### The same front door in Caddy and Traefik

```text
# /etc/caddy/Caddyfile: automatic HTTPS, CDN ranges trusted for X-Forwarded-*
{
    servers {
        trusted_proxies static 198.51.100.0/24 2001:db8:100::/48
        client_ip_headers X-Forwarded-For
    }
}

app.example.com {
    root * /srv/taskflow-web/current
    handle /api/* {
        reverse_proxy 127.0.0.1:3001 127.0.0.1:3002   # keeps the /api prefix
    }
    handle {
        try_files {path} /index.html
        file_server
    }
}
```

Caddy sets or extends `X-Forwarded-For` and sets `X-Forwarded-Proto` and
`X-Forwarded-Host` itself, passes `Host` unchanged, and by default
ignores incoming `X-Forwarded-*` values unless the peer is in
`trusted_proxies`.

```yaml
# /etc/traefik/traefik.yml (excerpt): trust X-Forwarded-* only from the CDN's ranges
entryPoints:
  websecure:
    address: ":443"
    forwardedHeaders:
      trustedIPs: ["198.51.100.0/24", "2001:db8:100::/48"]
```

In Traefik's dynamic configuration the same route is a router with
``rule: "Host(`app.example.com`) && PathPrefix(`/api`)"`` pointing at a
service whose `loadBalancer.servers` list holds the two instance URLs;
`passHostHeader` defaults to true.

### A forward proxy for egress from private servers

Servers in a private subnet often need to reach only a handful of
outside hosts (a payment API, a package registry). A forward proxy with
an allow-list gives them that, logs every destination, and presents one
outbound IP that partners can allow-list. Nginx gained a `CONNECT`
handler, the `tunnel` module, in mainline 1.31.0:

```nginx
# /etc/nginx/conf.d/egress-proxy.conf: CONNECT-only forward proxy for the private subnet (nginx 1.31.0+)
map_hash_bucket_size 64;                # the default follows the CPU cache line; long host names need 64

map $request_port $egress_port_ok {
    443     1;
    default 0;
}

map $host $egress_host_ok {
    hostnames;
    api.payments.example.net  1;
    registry.npmjs.org        1;
    *.example.com             1;
    default                   0;
}

server {
    listen 10.0.2.10:3128;              # private address only; the security group allows the app subnet
    resolver 10.0.0.2 valid=30s;        # the VPC resolver

    if ($egress_port_ok = 0) {
        return 403;
    }
    if ($egress_host_ok = 0) {
        return 403;
    }
    tunnel_pass;
}
```

```bash
# On an app server: one-off test, then make Node 24 use the proxy for fetch and http
curl -sS -x http://10.0.2.10:3128 https://api.payments.example.net/health
export HTTPS_PROXY=http://10.0.2.10:3128 NO_PROXY=localhost,127.0.0.1,.internal.example.com
NODE_USE_ENV_PROXY=1 node src/server.js
```

In a local test of this pattern, a `CONNECT` to an allowed port
succeeded and one to a disallowed port failed with
`CONNECT tunnel failed, response 403`, and the origin saw the proxy's
address with no `X-Forwarded-For`: a forward proxy hides its clients.
`NODE_USE_ENV_PROXY=1` (added in Node.js 24.0 and still marked as in
active development) makes Node.js read `HTTP_PROXY`, `HTTPS_PROXY`, and
`NO_PROXY` at startup and route its outgoing requests through the proxy. On distributions whose Nginx is older than 1.31, use Squid
or a managed egress filter instead.

### Accepting the PROXY protocol from a TCP load balancer

```nginx
# /etc/nginx/conf.d/taskflow-behind-l4.conf: the L4 balancer sends PROXY protocol v2
server {
    listen 443 ssl proxy_protocol;      # every connection on this port must start with a PROXY header
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    set_real_ip_from 10.0.0.0/16;       # the balancer's subnet; nothing else can reach this port
    real_ip_header   proxy_protocol;

    location / {
        proxy_pass http://127.0.0.1:3001;
        proxy_set_header Host            $host;
        proxy_set_header X-Forwarded-For $remote_addr;   # the client from the PROXY header
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

```text
# /etc/haproxy/haproxy.cfg (excerpt): an HAProxy TCP tier sending PROXY v2 to the nginx above
frontend tls_in
    mode tcp
    bind :443
    default_backend nginx_nodes

backend nginx_nodes
    mode tcp
    server n1 10.0.1.21:443 send-proxy-v2 check
    server n2 10.0.2.21:443 send-proxy-v2 check
```

Enable both sides in the same change. Nginx with `proxy_protocol` on
the listener rejects connections without the header (health checks
included), and a backend without it sees the binary signature as a
broken TLS handshake.

## Best practices

- Put one reverse proxy (or managed load balancer) in front of every
  app; bind app processes to loopback or a private address.
- Decide, per header, which hop is authoritative: the outermost proxy
  you control overwrites `X-Forwarded-Proto`, `X-Forwarded-Host`, and
  `X-Request-Id` (if absent) rather than passing client values through.
- Configure the client address in one place (realip at the first Nginx,
  or the app's `trust proxy`) with named ranges, never `true`, and
  never a range that contains real clients.
- Lock the origin so only your CDN or load balancer can reach it; trust
  CDN-specific headers only from the CDN's published ranges and refresh
  that list automatically.
- Set `proxy_set_header Host $host` in Nginx unless the backend needs
  the upstream name.
- Keep buffering on by default and disable it per route for streams.
- Keep the path prefix unless you have a reason to strip it; if you
  strip, give the app the prefix explicitly.
- Refuse unknown host names at the default server.
- Use the PROXY protocol only on ports that accept nothing else, and
  firewall them to the balancer.

## In production

- **Every user shares one rate limit.**
  *Detect:* rate-limit keys or logs show the same private address (the
  load balancer or `127.0.0.1`) for all requests. *Cause:* `trust proxy`
  unset, or Nginx behind a load balancer without the realip module.
  *Fix:* trust exactly the proxy ranges in Express or configure
  `set_real_ip_from` with `real_ip_recursive on`.
- **Rate limits are trivially bypassed.**
  *Detect:* one attacker appears as thousands of different IPs, each
  sent in `X-Forwarded-For`. *Cause:* the app takes the leftmost entry
  (`trust proxy: true` or a hand-written `split(",")[0]`). *Fix:* walk
  from the right up to your own proxies, or have the edge overwrite the
  header with one trusted value.
- **The backend serves the wrong site or returns 404 for every
  request.** *Detect:* the app's logs show `Host: taskflow_api` or an
  internal name. *Cause:* Nginx's default `Host $proxy_host`.
  *Fix:* `proxy_set_header Host $host`, or `$proxy_host` deliberately
  for backends that need it (S3 website endpoints, other virtual hosts).
- **Redirects point at `http://127.0.0.1:3001/...`.**
  *Detect:* `curl -sI` shows a `Location` header with the internal
  address. *Cause:* the app builds absolute URLs from its own socket
  and the proxy's `proxy_redirect` does not match (for example after
  `proxy_pass` changed to a variable). *Fix:* send `Host` and
  `X-Forwarded-Proto`, trust the proxy in the app, and use relative
  redirects where possible.
- **Real IPs vanish after moving to a TCP load balancer.**
  *Detect:* logs show the balancer's private addresses; connections
  fail with handshake errors if only one side changed. *Cause:* L4
  balancers cannot add headers. *Fix:* enable PROXY protocol v2 on the
  balancer and `listen ... proxy_protocol` with `real_ip_header
  proxy_protocol` on Nginx in one deployment, or use the balancer's
  client-IP preservation.
- **Scanners hitting the server's IP get the main site.**
  *Detect:* access log entries with `Host` set to a raw IP or unknown
  names, served with your certificate. *Cause:* the first `server`
  block is the default. *Fix:* an explicit `default_server` with
  `ssl_reject_handshake on` (HTTPS) and `return 444` (HTTP).

## Important terminology

- **Forward proxy:** A proxy the client is configured to use for
  outbound requests.
- **Reverse proxy (gateway):** A proxy that acts as the origin server for
  clients and forwards requests to backends.
- **Transparent (interception) proxy:** A proxy inserted by the network
  without client configuration.
- **CONNECT:** The HTTP method that asks a proxy to open a TCP tunnel to
  a host and port.
- **Hop-by-hop header:** A header about one connection (`Connection`,
  `Upgrade`, `Keep-Alive`, `TE`, `Transfer-Encoding`) that proxies do not
  forward.
- **`X-Forwarded-For`:** A de facto header listing the client and proxy
  addresses a request passed, appended at each hop.
- **`Forwarded`:** The RFC 7239 standard header for the same data.
- **Trusted proxy:** A hop whose added headers you believe.
- **realip module:** The Nginx module that replaces `$remote_addr` with
  an address from a trusted header or the PROXY protocol.
- **PROXY protocol:** A header at the start of a TCP connection carrying
  the original client and destination addresses.
- **Response buffering:** Reading the upstream response quickly into
  memory or disk and sending it to the client at the client's pace.
- **Default server:** The virtual server that receives requests for
  unknown host names.

## Common mistakes and misconceptions

- Taking the leftmost `X-Forwarded-For` entry as the client.
- Setting `trust proxy` to `true`, or to a count when the app is also
  reachable on a shorter path.
- Forgetting that `X-Forwarded-Host` and `X-Forwarded-Proto` are trusted
  along with `X-Forwarded-For`, so an unfiltered client value changes
  `req.hostname` and `req.protocol`.
- Putting `real_ip_recursive` inside a `location` and wondering why it
  does nothing.
- Leaving Nginx's default `Host` header in place.
- Enabling the PROXY protocol on the balancer and not the backend, or on
  a port that also takes direct traffic.
- Believing a reverse proxy makes the app secure; it only changes which
  traffic reaches it.
- Disabling buffering globally to fix one streaming endpoint.

## Revision questions

1. Who chooses a forward proxy, a reverse proxy, and an interception
   proxy, and what does each one hide?
2. Which headers must a proxy never forward, and why does that matter
   for WebSockets?
3. A request arrives at Express from Nginx with
   `X-Forwarded-For: 192.0.2.99, 203.0.113.66, 198.51.100.7, 10.0.1.5`.
   Nginx is on loopback, the ALB is `10.0.1.5`, and the CDN uses
   `198.51.100.0/24`. What should `req.ip` be, and which `trust proxy`
   values give it? (`203.0.113.66`; `3`, or
   `["loopback", "10.0.1.0/24", "198.51.100.0/24"]`.)
4. Why is `trust proxy: "uniquelocal"` risky for an API that other
   services in the same VPC call directly?
5. A synchronous app server has 12 workers and each request spends
   40 ms in the app. Clients download a 600 KB response at 30 KB/s.
   What throughput can it sustain without and with a buffering proxy?
   (Without: each worker is held 20 s, so 12 / 20 = 0.6 requests per
   second. With: 12 / 0.04 = 300 requests per second.)
6. What do `real_ip_recursive off` and `on` return for
   `X-Forwarded-For: 203.0.113.66, 198.51.100.7` when both
   `198.51.100.0/24` and the peer are trusted?
7. When would you use the PROXY protocol instead of `X-Forwarded-For`,
   and what three rules make it safe?
8. Compare keeping and stripping the `/api` prefix at the proxy.

## Further learning

- [RFC 9110: HTTP Semantics, Intermediaries and Connection](https://www.rfc-editor.org/rfc/rfc9110.html#section-3.7)
- [RFC 7239: Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239.html)
- [The PROXY protocol specification](https://www.haproxy.org/download/3.4/doc/proxy-protocol.txt)
- [nginx: ngx_http_realip_module](https://nginx.org/en/docs/http/ngx_http_realip_module.html)
- [nginx: ngx_http_tunnel_module](https://nginx.org/en/docs/http/ngx_http_tunnel_module.html)
- [Express: Behind proxies](https://expressjs.com/en/guide/behind-proxies.html)
- [Caddy: reverse_proxy directive](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
- [Request object in Express](../../03-backend-development/express/request-object.md)
- Next: [proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md). Back to the [reverse proxy overview](../reverse-proxy.md).
