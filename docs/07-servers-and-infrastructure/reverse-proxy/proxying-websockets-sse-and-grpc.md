# Proxying WebSockets, SSE, and gRPC

Reverse proxies are built around short request-response exchanges: read
a request, pick a backend, wait a bounded time for the answer, buffer
it, and move on. WebSockets, server-sent events (SSE), and streaming
gRPC break every one of those assumptions. A WebSocket starts as an HTTP
request and then becomes a raw two-way tunnel for hours; an SSE response
never finishes on purpose; a gRPC call needs HTTP/2 on every hop and
reports its result in trailers after the body. Each proxy and cloud load
balancer on the path needs to know this, or connections close every 60
seconds, events arrive in bursts, and gRPC calls fail with
`UNAVAILABLE`.

This lesson covers what each protocol needs from a proxy, the exact
configuration for Nginx, Caddy, Traefik, HAProxy, and Envoy, the idle
and response timeouts of the cloud load balancers in front of them, and
how to scale real-time servers behind a load balancer: sticky sessions
versus a shared pub/sub backplane, draining on deploys, connection
limits, and reconnect storms. The application side (the `ws` library,
Socket.IO, `EventSource`, authentication) is covered in
[real-time communication](../../03-backend-development/backend-concepts/real-time-communication.md),
and the WebSocket protocol itself in
[WebSockets](../../01-networking-and-protocols/web-sockets.md).

## Why it matters

Long-lived connections fail in ways that look random. A chat that works
on a developer's laptop drops every user after exactly one minute of
silence in production, because a load balancer's 60-second idle timeout
sits between them. A progress bar powered by SSE jumps from 0 to 100%
because a proxy compressed and buffered the stream. A gRPC service
behind a proxy that only speaks HTTP/1.1 to backends returns protocol
errors. And when 50,000 WebSocket clients are disconnected by a deploy
and all reconnect in the same second, the new instances fall over and
the deploy becomes an outage.

None of these are application bugs, and none show up in unit tests.
They are configuration contracts between hops, and the numbers (idle
timeouts, heartbeat intervals, drain times, connection limits) have to
agree end to end.

## Real-world usage

- **Nginx.** The [WebSocket proxying guide](https://nginx.org/en/docs/http/websocket.html)
  explains that "since the 'Upgrade' is a hop-by-hop header, it is not
  passed from a client to proxied server", so the location must set
  `Upgrade` and `Connection` itself, and that by default "the connection
  will be closed if the proxied server does not transmit any data within
  60 seconds".
- **Slack.** In
  [Migrating Millions of Concurrent Websockets to Envoy](https://slack.engineering/migrating-millions-of-concurrent-websockets-to-envoy/)
  (2021), Slack describes reloading HAProxy for backend changes and
  having to "keep running the old process for many hours to allow
  long-lived websocket connections to drain", one reason it moved its
  WebSocket tier to Envoy, which changes endpoints without reloads and
  can "hot restart itself without dropping any connections". The
  migration shifted traffic with weighted DNS in steps of 10, 25, 50,
  75, and 100%.
- **Google Cloud.** The
  [request distribution page](https://docs.cloud.google.com/load-balancing/docs/https/request-distribution)
  states that for streaming responses "such as gRPC server streaming,
  server-sent events, long polling, and large downloads: the backend
  must finish sending the entire response within the backend service
  timeout, even if it sends data continuously" (30 seconds by default),
  and that the backend keep-alive timeout is fixed at 600 seconds.
- **AWS.** The
  [Application Load Balancer attributes page](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-load-balancer-attributes.html)
  notes that ALBs "do not support HTTP/2 PING frames" and that these do
  not reset the idle timeout, so gRPC keep-alive pings cannot keep a
  quiet stream open through an ALB.
- **Amazon CloudFront.** The
  [WebSockets guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/distribution-working-with.websockets.html)
  requires forwarding `Sec-WebSocket-Key` and `Sec-WebSocket-Version` to
  the origin and accepts WebSockets from viewers only over HTTP/1.1.
- **Cloudflare.** The [WebSockets page](https://developers.cloudflare.com/network/websockets/)
  says WebSockets work on all plans but that when Cloudflare releases new
  code it "may restart servers, which terminates WebSockets
  connections", so clients must reconnect.

**Popular tools and providers:** Nginx, HAProxy, Envoy, Caddy, Traefik,
AWS Application and Network Load Balancers and API Gateway WebSocket
APIs, Google Cloud Application Load Balancers, Azure Application Gateway
and Load Balancer, Cloudflare, CloudFront, Socket.IO with its Redis
adapter, and Redis or NATS as pub/sub backplanes.

## How it works

### What long-lived connections break

| Proxy assumption | Why it holds for normal requests | What breaks |
|---|---|---|
| Hop-by-hop headers are dropped | `Connection` and `Upgrade` describe one connection | The WebSocket upgrade never reaches the backend |
| Timeouts are short | A request that is silent for 60 s is stuck | A quiet WebSocket or SSE stream is cut |
| Responses are buffered | The backend is freed quickly | SSE events wait in a buffer or a compressor |
| Balancing is per request | Each request can go anywhere | A connection is balanced once, then pinned for hours |
| A reload waits for in-flight requests | They finish in seconds | Old workers wait for connections that never finish |
| HTTP/1.1 to backends is fine | Most apps speak it | gRPC needs HTTP/2 and trailers end to end |

### WebSockets through a proxy

![Diagram: three lifelines, the browser, nginx, and a Node.js ws server. The browser sends GET /ws/ with Upgrade: websocket; Upgrade and Connection are hop-by-hop, so the location sets them again; nginx sends GET /ws/ with Upgrade and Connection: upgrade to Node; Node answers 101 Switching Protocols and nginx relays it to the browser. Nginx then becomes a tunnel that copies WebSocket frames both ways without parsing HTTP. If no frame passes either way for proxy_read_timeout, 60 seconds by default, nginx closes and the browser sees close code 1006; pings every 25 seconds keep it open.](websocket-upgrade-through-proxy.svg)

1. The browser sends an ordinary `GET` with `Upgrade: websocket`,
   `Connection: Upgrade`, `Sec-WebSocket-Key`, and
   `Sec-WebSocket-Version: 13`.
2. A proxy that knows about upgrades passes the request on with the
   upgrade headers; one that does not strips them as hop-by-hop, and the
   backend sees a plain `GET`. In a local test against Express, that
   plain `GET` returned `404` (no HTTP route existed for `/ws/`) and the
   browser-side client reported only a generic connection error, which
   is why the symptom is so confusing.
3. The backend answers `101 Switching Protocols`. The proxy relays it and
   switches the connection to tunnel mode: it copies bytes in both
   directions and stops parsing HTTP.
4. The tunnel stays up until either side closes it or an **idle
   timeout** fires. In Nginx that is `proxy_read_timeout` (and
   `proxy_send_timeout`), measured between two successive reads or
   writes, not over the connection's whole life.

Nginx's standard configuration uses a `map` so the `Connection` header
depends on whether the client asked to upgrade. Since Nginx 1.29.7 keeps
upstream connections alive by default, map the non-upgrade case to an
empty string (the header is then not sent) rather than to `close`, or
every ordinary request through that location gives up upstream
keep-alive:

```nginx
# /etc/nginx/conf.d/taskflow-realtime.conf (excerpt; the full file is below): Connection value for upgrades
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      '';      # not an upgrade: send no Connection header, keep upstream keep-alive
}
```

Things the proxy cannot do for you:

- **Keep idle connections alive.** Something must send a frame more often
  than the shortest idle timeout on the path. Server-side WebSocket pings
  are the usual choice: browsers answer pings automatically but cannot
  send them. Socket.IO's server defaults are `pingInterval` 25,000 ms and
  `pingTimeout` 20,000 ms; with the plain `ws` library you write the
  heartbeat yourself.
- **Check the `Origin` header and authenticate.** The upgrade request is
  where cookies are checked and cross-site WebSocket hijacking is
  stopped; the proxy only forwards it.
- **Survive its own restarts.** A proxy that restarts closes every
  tunnel through it, so clients must reconnect.

**WebSockets over HTTP/2 and HTTP/3.** RFC 8441 (HTTP/2) and RFC 9220
(HTTP/3) carry a WebSocket on one stream using an extended `CONNECT`
with `:protocol: websocket`, answered with `200`, not `101`. Support is
uneven, so check each hop: Google Cloud's Application Load Balancers can
use it toward backends that advertise `SETTINGS_ENABLE_CONNECT_PROTOCOL`,
and CloudFront can use it toward the origin while still accepting only
HTTP/1.1 WebSockets from viewers. Nginx's changelog lists no RFC 8441
support, so through Nginx a browser opens a separate HTTP/1.1 connection
for each socket even when the page itself loaded over HTTP/2.

### Server-sent events through a proxy

SSE is a normal HTTP response with `Content-Type: text/event-stream`
that the server keeps writing to. The risks are buffering, compression,
caching, and timeouts that treat a slow response as a stuck one.

![Diagram: a local test with nginx 1.31.10 and a Node.js server writing four events one second apart. With proxy_buffering off and with X-Accel-Buffering: no, headers arrive at about 0.03 seconds and events at 1, 2, 3, and 4 seconds. With buffering on, the default, headers are held until the first event at 1.05 seconds and the events still arrive each second. With buffering on and gzip enabled for text/event-stream, nothing arrives until 4.08 seconds, when the headers and all four events arrive together. With buffering off and gzip on, events arrive each second.](sse-buffering-lab.svg)

The measurements in the diagram, from Nginx 1.31.10 on a laptop with a
Node.js app writing one event per second, separate the usual suspects:

- **Buffering alone** (`proxy_buffering on`, the default) delayed only
  the response headers, until the first event. Nginx still wrote each
  event to the client as it arrived, because its buffers are for reading
  the upstream quickly, not for holding data back.
- **Buffering plus gzip** was the real problem: with `text/event-stream`
  in `gzip_types`, the compressor kept everything until the stream
  ended, and the client received all four events after 4 seconds.
- **Buffering off** (`proxy_buffering off` in the location, or the app
  sending `X-Accel-Buffering: no`) made Nginx flush every write, even
  with gzip on.

The safe recipe therefore turns buffering off for the stream, keeps the
stream out of compression and caches, and sends a comment line (`: ping`)
every 15 to 30 seconds so idle timeouts never fire. In Express, the
`compression` middleware buffers too; skip it for event streams or call
`res.flush()` after each event.

Three more SSE facts that involve the proxy:

- **Reconnection is built in.** `EventSource` reconnects on its own and
  sends `Last-Event-ID`, so each event should carry an `id:` and the
  server should be able to resume from it, on whichever instance the
  reconnect lands.
- **HTTP/1.1 connection limits.** Browsers allow about six connections
  per host over HTTP/1.1, and each `EventSource` holds one; serve the
  stream over HTTP/2 at the proxy (Nginx allows 128 concurrent streams
  per connection by default) and tabs stop starving each other.
- **Whole-response timeouts.** Some proxies limit the total duration of
  a response, not the gap between writes: Envoy's route timeout (15
  seconds by default) and Google Cloud's backend service timeout (30
  seconds by default) both end an SSE stream no matter how much data it
  is sending. Set them for the stream's route (Envoy `timeout: 0s`), or
  design the client to reconnect at that interval.

### gRPC through a proxy

gRPC runs over HTTP/2: every call is a `POST` to `/package.Service/Method`
with `content-type: application/grpc`, a body of length-prefixed
Protocol Buffers messages, and a result in **trailers** (`grpc-status`,
`grpc-message`) sent after the body. A proxy in the path must:

- **Speak HTTP/2 on both sides.** Toward clients that means TLS with ALPN
  `h2`; toward backends it means TLS with `h2` or cleartext **h2c**. In
  Nginx, `grpc_pass grpc://host:port` uses h2c and `grpcs://` uses TLS
  (with `grpc_ssl_verify` off by default, the same trap as for HTTPS
  upstreams). Nginx's `http2 on` on a plain `listen` accepts both
  HTTP/1.1 and prior-knowledge h2c on the same port; a local test served
  both from one listener.
- **Pass trailers through.** Proxies that only understand HTTP/1.1
  responses lose them and the client sees an error even when the call
  succeeded.
- **Balance per call.** One gRPC channel multiplexes every call over one
  long-lived connection, so a layer 4 balancer pins all of a client's
  calls to one backend. Per-call balancing needs an HTTP/2-aware proxy
  or client-side balancing, as explained in
  [load balancers in depth](../../08-devops-and-deployment/load-balancing-and-multi-server/load-balancers-in-depth.md#http2-grpc-and-websockets).
- **Use stream-friendly timeouts.** `grpc_read_timeout` (60 seconds by
  default) cuts a server-streaming call that is quiet for a minute, and
  `client_max_body_size` (default `1m`) applies to gRPC requests too: in
  a local test an HTTP/2 `POST` to a `grpc_pass` location declaring
  2 MB was rejected with `413` before Nginx contacted the backend.

When the proxy itself fails a call, it answers with an HTTP status and
no `grpc-status`, and the client maps it using gRPC's published table:
`502`, `503`, `504`, and `429` become `UNAVAILABLE`, `401` becomes
`UNAUTHENTICATED`, `403` `PERMISSION_DENIED`, `404` `UNIMPLEMENTED`,
`400` `INTERNAL`, and anything else `UNKNOWN`. A gRPC client logging
`UNAVAILABLE` with an HTML body is talking to a proxy, not to your
service.

Two more details:

- **Keep-alive pings are hop-by-hop.** gRPC keep-alive uses HTTP/2
  `PING` frames, which the proxy answers itself; they never reach the
  backend, and an AWS ALB does not count them as activity. A stream
  that must stay quiet for long periods needs application-level
  messages, or a longer idle timeout.
- **Browsers cannot speak raw gRPC.** gRPC-Web is translated at a proxy:
  Envoy's `grpc_web` filter or Traefik's `GrpcWeb` middleware. AWS ALB
  routes gRPC to target groups whose protocol version is `GRPC`, with
  gRPC health checks that by default expect status code `12`
  (`UNIMPLEMENTED`) from `/AWS.ALB/healthcheck`.

### Timeouts that close long-lived connections

![Diagram: a bar chart of default timeouts in seconds. Envoy's route timeout of 15 seconds and the Google Cloud Application Load Balancer backend service timeout of 30 seconds limit a whole response, cutting SSE streams and streaming gRPC; nginx proxy_read_timeout of 60 seconds between two reads, the AWS ALB idle timeout of 60 seconds, the Azure Load Balancer idle timeout of 240 seconds, Envoy's stream idle timeout of 300 seconds, the AWS NLB TCP idle timeout of 350 seconds, and the API Gateway WebSocket idle timeout of 600 seconds are idle timeouts. A dashed line at 25 seconds marks a heartbeat that keeps every idle timeout from firing. Caddy sets no stream timeout by default and HAProxy uses whatever timeout tunnel you configure.](long-lived-connection-timeouts.svg)

| Hop | Setting and default | Applies to | Change it with |
|---|---|---|---|
| Nginx | `proxy_read_timeout` / `proxy_send_timeout` 60 s; `grpc_read_timeout` 60 s | Gap between two reads or writes | The directives, per location |
| HAProxy | `timeout tunnel` (unset by default, so `timeout client` and `timeout server` keep applying) | Idle time after an upgrade; supersedes client and server timeouts | `timeout tunnel 1h`, plus `timeout client-fin` |
| Envoy | Route `timeout` 15 s; `stream_idle_timeout` 5 min; connection `idle_timeout` 1 h | Whole response; idle stream; idle connection | Route `timeout: 0s` and `idle_timeout` for streams |
| Caddy | `stream_timeout` none; WebSockets closed on config reload | Upgraded connections | `stream_close_delay` to keep them through reloads |
| Traefik | Entry point `readTimeout` 60 s (reading the whole request), `idleTimeout` 180 s | Request reading; idle keep-alive | `transport.respondingTimeouts` |
| AWS ALB | Idle timeout 60 s (1 to 4,000) | Idle client or target connection; HTTP/2 `PING` does not count | `idle_timeout.timeout_seconds` |
| AWS NLB | TCP idle 350 s (60 to 6,000) | Idle TCP flow | Listener attribute `tcp.idle_timeout.seconds` |
| API Gateway WebSocket APIs | 10 min idle, 2 h maximum | Every connection | Not adjustable; reconnect |
| Google Cloud ALB | Backend service timeout 30 s; active WebSockets closed after 24 h on the global external ALB | Whole response for streams; idle WebSockets (classic ALB: all WebSockets) | `--timeout` on the backend service |
| Azure Load Balancer | 4 min idle (up to 100 min) | Idle TCP flow | Rule setting, optional TCP reset |
| Azure Application Gateway | Request timeout 20 s | Waiting for a backend response | Backend settings |
| Cloudflare | Proxy read timeout 125 s for HTTP responses; WebSockets closed after an idle period and on server restarts | Origin responses; WebSockets | Enterprise plans can change them |
| Cloud Run | Request timeout 5 min by default, up to 60 min, also for WebSockets | Whole connection | `--timeout`; see [running backend servers](../../08-devops-and-deployment/hosting-and-platforms/running-backend-servers-and-apis.md) |

The rules that follow from the table:

1. **Heartbeats beat the shortest idle timeout on the path.** With
   Nginx at 60 s and an ALB at 60 s, a 25-second ping leaves room for a
   lost packet or two; raising every timeout to an hour instead keeps
   dead connections (a phone that walked out of coverage) open for an
   hour.
2. **Whole-response limits need a different answer.** No heartbeat
   helps against Envoy's route timeout or Google Cloud's backend service
   timeout for SSE; raise or disable them for stream routes, or make
   reconnecting part of the design.
3. **Raise timeouts only on the stream locations.** A one-hour
   `proxy_read_timeout` on ordinary API routes hides stuck backends.

### Configuration in other proxies

```text
# /etc/caddy/Caddyfile: WebSockets and SSE need no extra settings; gRPC uses h2c to the backend
api.example.com {
    reverse_proxy /ws/* 127.0.0.1:3101 {
        stream_close_delay 5m        # keep WebSockets open for 5 minutes after a config reload
    }
    reverse_proxy /taskflow.v1.Tasks/* h2c://127.0.0.1:50051
    reverse_proxy 127.0.0.1:3001 127.0.0.1:3002
}
```

Caddy flushes `text/event-stream` responses immediately and proxies
WebSocket upgrades without extra configuration; `flush_interval -1`
forces low-latency flushing for other streaming content types.

```text
# /etc/haproxy/haproxy.cfg (excerpt): WebSockets, SSE, and gRPC (HAProxy 3.4)
defaults
    mode http
    timeout connect 3s
    timeout client  30s
    timeout server  30s
    timeout tunnel  1h           # after the 101 upgrade, replaces client and server timeouts
    timeout client-fin 30s       # clients that vanish without closing

frontend fe_https
    bind :443 ssl crt /etc/haproxy/certs/api.example.com.pem alpn h2,http/1.1
    use_backend be_grpc     if { req.hdr(content-type) -m beg application/grpc }
    use_backend be_realtime if { path_beg /ws/ }
    use_backend be_events   if { path /api/events }
    default_backend be_api

backend be_realtime
    balance leastconn
    server rt1 10.0.1.31:3101 check
    server rt2 10.0.2.31:3101 check

backend be_events
    timeout server 90s           # inactivity limit; the app sends a comment every 25 s
    server api1 10.0.1.11:3001 check

backend be_grpc
    server g1 10.0.1.41:50051 proto h2 check   # h2c to the backend
    server g2 10.0.2.41:50051 proto h2 check

backend be_api
    server api1 10.0.1.11:3001 check
    server api2 10.0.2.11:3001 check
```

HAProxy streams responses without buffering them, so SSE needs only an
inactivity timeout longer than the heartbeat.

```yaml
# envoy.yaml (excerpt): HttpConnectionManager settings and routes for long-lived traffic
stream_idle_timeout: 300s
upgrade_configs:
  - upgrade_type: websocket
route_config:
  virtual_hosts:
    - name: taskflow
      domains: ["api.example.com"]
      routes:
        - match: { prefix: "/ws/" }
          route: { cluster: taskflow_realtime, timeout: 0s, idle_timeout: 3600s }
        - match: { prefix: "/api/events" }
          route: { cluster: taskflow_api, timeout: 0s, idle_timeout: 90s }
        - match: { prefix: "/taskflow.v1.Tasks/", grpc: {} }
          route: { cluster: taskflow_grpc, timeout: 0s }
        - match: { prefix: "/" }
          route: { cluster: taskflow_api, timeout: 30s }
```

The `taskflow_grpc` cluster also needs HTTP/2 toward the backend
(`typed_extension_protocol_options` with
`envoy.extensions.upstreams.http.v3.HttpProtocolOptions` and
`explicit_http_config.http2_protocol_options`). Traefik proxies
WebSockets with no extra configuration and gRPC through a server URL
with the `h2c://` scheme.

### Scaling real-time servers behind a load balancer

![Diagram: a chart over 30 seconds after a deploy drops 50,000 WebSocket clients, against a server that accepts 5,000 reconnects per second. Without jitter, 50,000 clients retry at 1 second, then 45,000 at 2 seconds, 40,000 at 4 seconds, 35,000 at 8 seconds, and 30,000 at 16 seconds, every wave far above capacity. With full jitter over 0 to 30 seconds, about 1,670 attempts arrive per second, a third of capacity, and every client is back within 30 seconds.](reconnect-storm-vs-jitter.svg)

#### Sticky sessions or a shared backplane

A WebSocket is balanced once, when it connects, and then stays on that
instance. Two separate problems follow:

- **Affinity during the handshake.** Socket.IO's HTTP long-polling
  transport sends several requests that must reach the same process, so
  it needs sticky sessions (a balancer cookie, or `hash` on the client
  address). The Socket.IO documentation states that when the client is
  limited to the WebSocket transport, sticky sessions are no longer
  required. Plain WebSockets and SSE need no stickiness either.
- **Delivery across instances.** User A is connected to instance 1 and
  user B to instance 2; a message for B published on instance 1 must
  reach instance 2. Stickiness does not solve this. A **pub/sub
  backplane** does: every instance publishes events to Redis (or NATS,
  or a managed service) and subscribes to the channels its clients care
  about. Socket.IO's Redis adapter implements exactly this; the Redis
  side is covered in
  [pub/sub and streams](../../05-application-architecture/redis/pub-sub-and-streams.md).

Use stickiness only as a performance or protocol aid. If correctness
depends on a client returning to the same instance, a failed instance
loses its users' state.

#### Draining connections on deploys

Rolling deploys assume in-flight work finishes in seconds. A WebSocket
never finishes, so every layer must cut it deliberately:

- **The load balancer's deregistration delay** (300 s by default on AWS)
  ends when the timer ends, not when connections close; when it expires,
  the remaining WebSockets are cut.
- **Nginx reloads** start new workers and let old ones "shut down
  gracefully", which for WebSockets can mean hours, holding memory and
  connection slots (the problem Slack describes for HAProxy).
  `worker_shutdown_timeout 30s` makes old workers close remaining
  connections after 30 seconds.
- **The app** should handle `SIGTERM` by stopping new upgrades, sending a
  close frame with code `1001` ("going away") to each socket, spread over
  a few seconds, and ending SSE responses after a final `retry:` hint, so
  clients reconnect to the instances that are staying.

#### Connection limits per server

Count connections, not requests:

```text
Target: 60,000 concurrent WebSocket clients on 3 instances (20,000 each)

Nginx in front, 4 worker processes:
  each proxied socket uses 2 Nginx connections (client side + upstream side)
  20,000 x 2 = 40,000 connections, about 10,000 per worker
  worker_connections must exceed 10,000 (default 512)
  open files per worker must exceed that too (worker_rlimit_nofile, or LimitNOFILE in systemd)

Ephemeral ports from Nginx to ONE backend address and port:
  Linux default ip_local_port_range 32768-60999 = 28,232 ports
  so one Nginx can hold at most about 28,000 upstream connections to 127.0.0.1:3101
  (more backend addresses or ports, or more source addresses, raise the ceiling)

Memory in the Node.js process:
  measure per-connection memory under load (it depends on buffers, per-socket
  state, and compression); at 20 KB each, 20,000 sockets = about 400 MB
```

`permessage-deflate` compression in WebSocket libraries keeps a
compression context per connection and multiplies memory use, so
enable it only after measuring.

#### Reconnect storms and jittered backoff

When an instance, a proxy, or a whole region drops connections, every
client notices within seconds. If they all reconnect immediately, and
then retry on the same fixed schedule, the reconnects arrive in waves
far larger than the servers can authenticate and subscribe, as the
diagram shows. The fix is on the client: exponential backoff with
**full jitter**, where each attempt waits a random time between zero and
an exponentially growing cap:

```text
delay = random(0, min(cap, base x 2^attempt))
50,000 clients spread over 30 s = about 1,670 reconnects per second
```

Add server-side protection too: a connection rate limit at the proxy
(`limit_req` on the upgrade location), and admission that rejects new
connections with `503` and a `Retry-After` while the instance warms up.

## When to use and when not to use

| Need | Prefer | Proxy requirements | Avoid |
|---|---|---|---|
| Server-to-browser updates (notifications, progress, AI token streams) | SSE | Buffering off, no compression or caching on the stream, heartbeat comments, HTTP/2 to browsers | WebSockets just for one-way pushes |
| Two-way, low-latency messages (chat, collaboration, games) | WebSockets | Upgrade headers, idle timeouts above the heartbeat, draining plan | Platforms that cap connection time unless clients reconnect gracefully |
| Typed service-to-service calls and streams | gRPC | HTTP/2 end to end, trailers, per-call balancing | Layer 4 balancing for long-lived channels |
| gRPC from browsers | gRPC-Web via Envoy or Traefik, or a JSON API | Translation at the proxy | Exposing raw gRPC to browsers |
| Behind serverless platforms with request limits | SSE or WebSockets with reconnects, or a managed WebSocket service | Know the platform cap (Cloud Run 60 min, API Gateway 2 h) | Assuming connections last forever |

## Practical examples

### Nginx for TaskFlow: WebSocket, SSE, and gRPC locations

```nginx
# /etc/nginx/conf.d/taskflow-realtime.conf: long-lived routes next to the normal API
upstream taskflow_api      { server 127.0.0.1:3001; server 127.0.0.1:3002; }
upstream taskflow_realtime { least_conn; server 127.0.0.1:3101; server 127.0.0.1:3102; }
upstream taskflow_grpc     { server 127.0.0.1:50051; }

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      '';
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    # WebSockets: re-send the hop-by-hop headers, allow quiet periods up to the heartbeat
    location /ws/ {
        proxy_pass http://taskflow_realtime;
        proxy_http_version 1.1;           # the default since 1.29.7; required on older nginx
        proxy_set_header Upgrade           $http_upgrade;
        proxy_set_header Connection        $connection_upgrade;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;  # never pass the client's own value through
        proxy_read_timeout 90s;           # the server pings every 25 s
        proxy_send_timeout 90s;
    }

    # Server-sent events: no buffering, no compression, no caching
    location = /api/events {
        proxy_pass http://taskflow_api;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;  # never pass the client's own value through
        proxy_buffering off;
        proxy_cache off;
        gzip off;
        proxy_read_timeout 90s;           # comment line every 25 s
    }

    # gRPC: HTTP/2 to the backend over h2c, long reads for streaming calls
    location /taskflow.v1.Tasks/ {
        grpc_pass grpc://taskflow_grpc;
        grpc_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        grpc_read_timeout 1h;
        grpc_send_timeout 1h;
        client_max_body_size 8m;
        error_page 502 503 504 = @grpc_unavailable;
    }

    # Answer gRPC clients in gRPC terms when the backend is down
    location @grpc_unavailable {
        default_type application/grpc;
        add_header grpc-status 14 always;                        # UNAVAILABLE
        add_header grpc-message "backend unavailable" always;
        return 204;
    }

    location / {
        proxy_pass http://taskflow_api;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;  # never pass the client's own value through
    }
}
```

And in the main configuration, so reloads do not leave old workers
holding sockets for hours:

```nginx
# /etc/nginx/nginx.conf (excerpt): limits for many long-lived connections
worker_processes auto;
worker_rlimit_nofile 65535;
worker_shutdown_timeout 30s;

events {
    worker_connections 16384;
}

http {
    include /etc/nginx/conf.d/*.conf;
}
```

### A Node.js WebSocket and SSE server that cooperates with proxies

```js
// src/realtime.js: heartbeats shorter than every idle timeout, and a clean drain on SIGTERM
import express from "express";
import { WebSocketServer } from "ws";

const app = express();
app.set("trust proxy", "loopback");
const PORT = Number(process.env.PORT ?? 3101);
const HEARTBEAT_MS = 25_000;
let draining = false;
const streams = new Set();

// Server-sent events: tell any proxy not to buffer, send a comment as a heartbeat
app.get("/api/events", (req, res) => {
  res.set({
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache",
    "X-Accel-Buffering": "no",
  });
  res.flushHeaders();
  const lastId = Number(req.get("Last-Event-ID") ?? 0); // resume after a reconnect
  res.write(`retry: 3000\nid: ${lastId}\ndata: {"resumedFrom":${lastId}}\n\n`);
  const beat = setInterval(() => res.write(": ping\n\n"), HEARTBEAT_MS);
  streams.add(res);
  req.on("close", () => {
    clearInterval(beat);
    streams.delete(res);
  });
});

const server = app.listen(PORT, "127.0.0.1");
server.keepAliveTimeout = 65_000; // longer than the proxy's upstream idle timeout

// WebSockets: accept upgrades only on /ws/, ping every 25 s, drop peers that miss a pong
const wss = new WebSocketServer({ noServer: true });
server.on("upgrade", (req, socket, head) => {
  if (draining || !req.url.startsWith("/ws/")) {
    socket.end("HTTP/1.1 503 Service Unavailable\r\nRetry-After: 5\r\n\r\n");
    return;
  }
  wss.handleUpgrade(req, socket, head, (ws) => {
    ws.isAlive = true;
    ws.on("pong", () => (ws.isAlive = true));
    ws.on("message", (data) => ws.send(`echo: ${data}`));
  });
});
setInterval(() => {
  for (const ws of wss.clients) {
    if (!ws.isAlive) {
      ws.terminate();
      continue;
    }
    ws.isAlive = false;
    ws.ping();
  }
}, HEARTBEAT_MS);

// Drain: close sockets over 10 s so clients reconnect elsewhere at different moments
process.on("SIGTERM", () => {
  draining = true;
  const sockets = [...wss.clients];
  sockets.forEach((ws, i) => setTimeout(() => ws.close(1001, "server restarting"), (i % 100) * 100));
  for (const res of streams) res.end();
  setTimeout(() => server.close(() => process.exit(0)), 11_000);
});
```

- The SSE handler sets `X-Accel-Buffering: no`, so it streams correctly
  even through an Nginx location that someone forgot to configure.
- The upgrade handler answers `503` with `Retry-After` while draining,
  which is cheaper than accepting a socket and closing it.
- Spreading the `1001` close frames over 10 seconds smooths the
  reconnect wave for the remaining instances.

### Reconnecting with full jitter in the browser

```js
// src/realtime-client.js: reconnect with exponential backoff and full jitter
export function connect(url, onMessage, { base = 1000, cap = 30_000 } = {}) {
  let attempt = 0;
  let socket;

  function open() {
    socket = new WebSocket(url);
    socket.addEventListener("open", () => {
      attempt = 0;
    });
    socket.addEventListener("message", (event) => onMessage(event.data));
    socket.addEventListener("close", (event) => {
      if (event.code === 1000) return; // closed on purpose
      const ceiling = Math.min(cap, base * 2 ** attempt);
      const delay = Math.random() * ceiling; // full jitter: anywhere from 0 to the ceiling
      attempt += 1;
      setTimeout(open, delay);
    });
  }

  open();
  return () => socket.close(1000, "client closing");
}
```

### Checking each hop from the command line

```bash
# 1. Does the upgrade reach the backend? Expect "101 Switching Protocols" through the proxy.
#    --http1.1: the upgrade is HTTP/1.1 only, and curl drops Upgrade and Connection on HTTP/2.
curl -sS -i --http1.1 --max-time 3 https://api.example.com/ws/ \
  -H 'Connection: Upgrade' -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ=='

# 2. Do events arrive one by one? -N disables curl's own buffering; watch the timestamps.
curl -sN https://api.example.com/api/events | while IFS= read -r line; do printf '%s %s\n' "$(date +%T)" "$line"; done

# 3. Does gRPC pass through with trailers? grpcurl prints the status at the end
#    (it needs server reflection, or the .proto file passed with -proto).
grpcurl -d '{"id":"42"}' api.example.com:443 taskflow.v1.Tasks/GetTask
```

Example output of the first command, from the local test setup:

```text
HTTP/1.1 101 Switching Protocols
Server: nginx/1.31.10
Connection: upgrade
Upgrade: websocket
```

A `400`, `404`, or `426` instead of `101` means the upgrade headers were
lost on the way; a `101` that closes after exactly 60 seconds of silence
is an idle timeout.

## Best practices

- Give long-lived traffic its own locations or routes with their own
  timeouts; never raise timeouts globally.
- Send heartbeats (WebSocket pings, SSE comments, application messages
  for gRPC) more often than the shortest idle timeout on the path.
- Turn off buffering, compression, and caching for SSE, and send
  `X-Accel-Buffering: no` from the app as a safety net.
- Use HTTP/2 to browsers for SSE, and HTTP/2 end to end for gRPC.
- Map the non-upgrade `Connection` value to an empty string so upstream
  keep-alive keeps working on Nginx 1.29.7 and later.
- Disable whole-response timeouts (Envoy route `timeout: 0s`) on stream
  routes, and know which platforms cap connection lifetime.
- Use a pub/sub backplane for cross-instance delivery; use stickiness
  only for Socket.IO long-polling.
- Drain deliberately: `worker_shutdown_timeout`, a deregistration delay
  you chose, close code `1001` spread over seconds.
- Size `worker_connections`, file descriptor limits, and ephemeral ports
  for twice the number of proxied sockets.
- Reconnect with exponential backoff and full jitter, and resume with
  `Last-Event-ID` or an application cursor.

## In production

- **WebSocket users disconnect every 60 seconds.**
  *Detect:* close code `1006` in browser logs at regular intervals on
  idle sockets. *Cause:* an idle timeout (Nginx `proxy_read_timeout` or
  an ALB's 60 s) with no heartbeat. *Fix:* server pings every 25 s; raise
  the timeout on the WebSocket route only.
- **The WebSocket handshake fails with 400, 404, or 426.**
  *Detect:* the app logs a plain `GET /ws/`; `curl -i` with upgrade
  headers does not return `101`. *Cause:* `Upgrade` and `Connection` not
  set in the proxy location, often because a new `location` lost the
  shared settings. *Fix:* set both headers in every WebSocket location.
- **SSE events arrive in bursts or all at the end.**
  *Detect:* timestamps from `curl -N` show batches. *Cause:*
  compression or caching on the stream, buffering in another hop (a CDN
  or an Express compression middleware). *Fix:* exclude
  `text/event-stream` from compression, `proxy_buffering off`,
  `X-Accel-Buffering: no`, `res.flush()`.
- **SSE streams end after 15 or 30 seconds despite constant data.**
  *Detect:* streams close at the same duration regardless of activity.
  *Cause:* a whole-response timeout (Envoy route timeout, Google Cloud
  backend service timeout). *Fix:* disable or raise it for the stream
  route, and let clients reconnect with `Last-Event-ID`.
- **gRPC clients see `UNAVAILABLE` with an HTML body or `Unexpected
  content-type text/html`.** *Detect:* the proxy's access log shows
  `502` for gRPC paths. *Cause:* the backend is down or the proxy talks
  HTTP/1.1 to it. *Fix:* `grpc_pass` (Nginx), `proto h2` (HAProxy),
  `h2c://` (Caddy, Traefik); return `grpc-status` from an error handler.
- **Old Nginx workers pile up after reloads.**
  *Detect:* `ps` shows several generations of workers "shutting down";
  memory grows with each deploy. *Cause:* long-lived connections keep
  old workers alive. *Fix:* `worker_shutdown_timeout`, and clients that
  reconnect gracefully.
- **New instances fall over right after a deploy.**
  *Detect:* a spike in connection attempts and authentication calls,
  followed by errors and further spikes. *Cause:* a reconnect storm with
  no jitter. *Fix:* full-jitter backoff on clients, rate-limit upgrades
  at the proxy, stagger close frames during drains.

## Important terminology

- **Upgrade:** The HTTP/1.1 mechanism that switches a connection to
  another protocol, answered with `101 Switching Protocols`.
- **Tunnel mode:** A proxy copying bytes both ways without parsing HTTP
  after an upgrade.
- **Idle timeout:** A limit on how long a connection may carry no data.
- **Whole-response timeout:** A limit on a response's total duration,
  however much data flows.
- **Heartbeat:** A periodic message (ping frame, SSE comment) that keeps
  idle timeouts from firing and detects dead peers.
- **`X-Accel-Buffering`:** A response header with which an app tells
  Nginx to buffer (`yes`) or not (`no`).
- **h2c:** HTTP/2 over cleartext TCP, usually with prior knowledge.
- **Trailers:** Header fields sent after the body; gRPC puts its status
  there.
- **gRPC-Web:** A browser-compatible variant of gRPC translated by a
  proxy.
- **Backplane:** A pub/sub system that delivers events between instances
  of a real-time service.
- **Draining:** Stopping new connections to an instance and closing
  existing ones in a controlled way.
- **Full jitter:** Randomizing retry delays across the whole backoff
  window.

## Common mistakes and misconceptions

- Expecting a proxy to forward `Upgrade` because the client sent it.
- Mapping the non-upgrade `Connection` value to `close` on Nginx 1.29.7
  and later, losing upstream keep-alive for every normal request on that
  location.
- Blaming `proxy_buffering` alone for SSE batching when compression or
  another hop is doing it.
- Raising `proxy_read_timeout` to a day instead of adding a heartbeat.
- Relying on gRPC keep-alive pings to keep a stream open through a load
  balancer.
- Thinking sticky sessions make cross-instance messaging work.
- Letting every client reconnect immediately, or on the same backoff
  schedule.
- Forgetting that each proxied WebSocket costs two connections and two
  file descriptors at the proxy.

## Revision questions

1. Why does a WebSocket handshake through Nginx fail without
   `proxy_set_header Upgrade` and `Connection`, and what does the backend
   see instead?
2. In the local SSE test, what did `proxy_buffering on` delay, and what
   actually batched the events?
3. Why must a gRPC proxy speak HTTP/2 to the backend, and what does a
   client report when the proxy returns `502`?
4. A path has Cloudflare, an ALB with a 60 s idle timeout, and Nginx with
   `proxy_read_timeout 90s`. What heartbeat interval would you choose
   for WebSockets, and why not one hour of timeouts everywhere?
5. Envoy closes your SSE streams after 15 seconds even though events flow
   every second. Why, and what is the fix?
6. You need 45,000 WebSockets per Nginx host, proxied to a single
   backend `127.0.0.1:3101`, with 4 workers. What are
   `worker_connections` and the ephemeral port limit telling you?
   (90,000 Nginx connections, so more than 22,500 per worker; and only
   about 28,232 ports to one backend address and port, so use several
   backend ports or addresses.)
7. Explain sticky sessions versus a Redis backplane for Socket.IO, and
   when each is needed.
8. 80,000 clients reconnect after a deploy and the servers accept 4,000
   reconnects per second. What full-jitter window keeps the rate under
   half of capacity? (80,000 / 2,000 per second = 40 seconds or more.)

## Further learning

- [nginx: WebSocket proxying](https://nginx.org/en/docs/http/websocket.html)
- [nginx: ngx_http_grpc_module](https://nginx.org/en/docs/http/ngx_http_grpc_module.html)
- [HAProxy 3.4 configuration manual](https://docs.haproxy.org/3.4/configuration.html)
- [Envoy: How do I configure timeouts?](https://www.envoyproxy.io/docs/envoy/latest/faq/configuration/timeouts)
- [Google Cloud: request distribution and timeouts for Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/request-distribution)
- [gRPC: HTTP to gRPC status code mapping](https://github.com/grpc/grpc/blob/master/doc/http-grpc-status-mapping.md)
- [RFC 8441: Bootstrapping WebSockets with HTTP/2](https://www.rfc-editor.org/rfc/rfc8441.html)
- Next: [API gateways and edge proxies](api-gateways-and-edge-proxies.md). Back to the [reverse proxy overview](../reverse-proxy.md).
