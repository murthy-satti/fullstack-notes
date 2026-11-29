# Reverse Proxy Cheat Sheet

Quick revision of the reverse proxy lessons, for the day before an
interview or an incident.

## Key commands

| Command | What it does |
|---|---|
| `curl -sv https://api.example.com/v1/health` | Shows which hop answered (`Server`, `Via`, vendor IDs) |
| `curl -sS -o /dev/null -w '%{http_code} %{time_connect} %{time_appconnect} %{time_starttransfer}\n' URL` | Splits time into connect, TLS, and time to first byte |
| `curl --resolve api.example.com:443:10.0.1.21 https://api.example.com/` | Tests one instance by IP with the right SNI and `Host` |
| `curl --connect-to api.example.com:443:lb.example.net:443 https://api.example.com/` | Tests a load balancer directly, skipping the CDN |
| `curl -i --http1.1 -H 'Connection: Upgrade' -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: <key>' URL` | Expects `101` if the upgrade reaches the backend |
| `curl -sN URL` | Streams SSE without curl buffering; watch when lines arrive |
| `curl -x http://10.0.2.10:3128 https://api.payments.example.net/` | Tests a `CONNECT` forward proxy (curl tunnels HTTPS URLs) |
| `nginx -t && systemctl reload nginx` | Checks, then applies configuration |
| `nginx -V 2>&1 \| grep -o with-http_realip_module` | Confirms the realip module is built in |

```bash
# Bisect a chain from the outside in: the first hop where the symptom disappears is just outside the culprit
curl -sS -o /dev/null -w '%{http_code} %{time_total}\n' https://api.example.com/v1/health      # CDN
curl -sS -o /dev/null -w '%{http_code} %{time_total}\n' --connect-to api.example.com:443:lb.example.net:443 https://api.example.com/v1/health
curl -sS -o /dev/null -w '%{http_code} %{time_total}\n' --resolve api.example.com:443:10.0.1.21 https://api.example.com/v1/health
curl -sS -o /dev/null -w '%{http_code} %{time_total}\n' -H 'Host: api.example.com' http://127.0.0.1:3001/v1/health
```

## Key configuration

```nginx
# Real client IP behind a CDN, forwarding headers, WebSockets, SSE (excerpts)
set_real_ip_from  198.51.100.0/24;          # set once, at http or server level
real_ip_header    X-Forwarded-For;
real_ip_recursive on;

map $http_upgrade $connection_upgrade { default upgrade; '' ''; }

location / {
    proxy_pass http://taskflow_api;
    proxy_set_header Host              $host;
    proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host  $host;   # overwrite the client's value
    proxy_set_header X-Request-Id      $request_id;
}
location /ws/ {
    proxy_pass http://taskflow_realtime;
    proxy_http_version 1.1;                  # default since 1.29.7; required before it
    proxy_set_header Upgrade    $http_upgrade;
    proxy_set_header Connection $connection_upgrade;
    proxy_read_timeout 90s;                  # heartbeat every 25 s
}
location = /api/events {
    proxy_pass http://taskflow_api;
    proxy_buffering off;  gzip off;  proxy_cache off;
}
location /taskflow.v1.Tasks/ {
    grpc_pass grpc://taskflow_grpc;          # h2c to the backend
    grpc_read_timeout 1h;
}
```

```js
// Express and Node.js behind the proxy
app.set("trust proxy", "loopback");          // exactly the proxies you run; never true
server.keepAliveTimeout = 65_000;            // longer than the proxy's idle timeout (60 s)
res.set("X-Accel-Buffering", "no");          // on SSE responses
```

## Decision guide

| If you need | Choose | Why |
|---|---|---|
| Client IP behind proxies | Walk `X-Forwarded-For` from the right; trust named ranges | The leftmost entry is client-controlled |
| Client IP behind an L4 balancer | PROXY protocol on both sides, on a dedicated port | L4 cannot add headers |
| Outbound access from private servers | A `CONNECT` forward proxy with an allow-list (Nginx `tunnel` 1.31+, Squid) | One audited egress point and IP |
| One-way live updates | SSE, buffering off for that route | Plain HTTP, built-in reconnect |
| Two-way realtime | WebSockets with heartbeats and jittered reconnects | Low latency both ways |
| Cross-instance realtime delivery | A pub/sub backplane (Socket.IO Redis adapter) | Stickiness does not deliver messages |
| Auth and limits for one app | The reverse proxy you have, or the app | No extra hop or bill |
| Keys, plans, portal for outside developers | API management (Azure APIM, Apigee, Kong Konnect, AWS REST APIs) | Consumer model and analytics |
| Serverless backends on one cloud | That cloud's gateway (AWS HTTP API, Google API Gateway, APIM) | Per-request, nothing to run |
| Kubernetes ingress today | A Gateway API implementation (Envoy Gateway and others) | ingress-nginx retired after March 2026 |
| Aggregating several services per call | KrakenD or a small BFF | Parallel calls, merged JSON |

## Numbers and defaults to remember

- Nginx: `proxy_read_timeout`, `proxy_send_timeout`, `proxy_connect_timeout`
  60 s; client `keepalive_timeout` 75 s; upstream `keepalive` 32 per
  worker and `keepalive_timeout` 60 s, HTTP/1.1 upstream by default since
  1.29.7; `client_max_body_size` 1 MB; headers 1 KB plus 4 x 8 KB buffers
  (`400` per header, `414` request line); `proxy_buffer_size` 4 or 8 KB
  (`502` "too big header"); `limit_req_status` 503; `worker_connections`
  512; `http2_max_concurrent_streams` 128.
- Node.js 24: `keepAliveTimeout` 5 s plus 1 s buffer, `headersTimeout`
  60 s, `requestTimeout` 300 s, headers 16 KB (`431`); Express JSON body
  100 KB (`413`).
- AWS ALB: idle 60 s (1 to 4,000); 504 if no connection in 10 s; headers
  16 KB per line or header, 64 KB total; response headers 32 KB;
  `X-Forwarded-For` over 30 addresses gives `463`; deregistration delay
  300 s; HTTP/2 PING does not reset idle.
- AWS NLB: TCP idle 350 s (60 to 6,000). API Gateway: REST 29 s, HTTP API
  30 s, 10 MB payload; WebSocket APIs 10 min idle, 2 h maximum.
- CloudFront: connect 10 s x 3 attempts, response 30 s (GETs retried),
  origin keep-alive 5 s.
- Cloudflare: connect 19 s (`522`), proxy read 125 s (`524`), origin
  idle reuse 900 s, 128 KB request headers.
- Google Cloud ALB: backend service timeout 30 s (whole response for
  streams), backend keep-alive 600 s fixed, so backends need more than
  600 s.
- Azure: Load Balancer idle 4 min; Application Gateway request timeout
  20 s.
- Envoy: route timeout 15 s (whole response), `stream_idle_timeout` 5 min,
  connection `idle_timeout` 1 h. Socket.IO: ping every 25 s, timeout 20 s.
- PROXY protocol v1 at most 107 bytes; Linux ephemeral ports 32768 to
  60999 (about 28,232 per backend address and port).

## Top mistakes

- **Trusting the leftmost `X-Forwarded-For`, or `trust proxy: true`.**
  Walk from the right to your own proxies.
- **Leaving Nginx's default `Host $proxy_host`.** Set `Host $host`.
- **`real_ip_recursive` inside a location.** The realip module runs
  before location matching.
- **No `Upgrade` and `Connection` in a WebSocket location.** The backend
  sees a plain `GET`.
- **Compressing or caching SSE.** Events arrive in one burst.
- **Node's 5-second keep-alive behind a 60-second load balancer.**
  Intermittent `502`s on reused connections.
- **Outer timeouts shorter than inner ones.** Duplicate work, `499`s, and
  vague errors.
- **Local rate-limit counters for paid plans.** Limits multiply by the
  node count.
- **Gateway-set identity headers that clients can also send.** Strip
  them and block paths around the gateway.
- **Retries at every layer.** Outages turn into overloads.

## Where to go deeper

- [Forward and reverse proxies](forward-and-reverse-proxies.md)
- [Proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md)
- [API gateways and edge proxies](api-gateways-and-edge-proxies.md)
- [Debugging proxy chains](debugging-proxy-chains.md)
- [Reverse proxy interview questions and answers](interview-questions-and-answers.md)

Back to the [reverse proxy overview](../reverse-proxy.md).
