# Debugging Proxy Chains

A request to `https://api.example.com/v1/tasks` in production rarely goes
straight to Node.js. It crosses a CDN edge, a cloud load balancer, an
Nginx or ingress proxy, sometimes a gateway or a sidecar, and only then
reaches the app. Every hop has its own connections, timeouts, size
limits, buffers, retry rules, and logs, and any of them can produce the
`502`, `503`, or `504` the user sees. Debugging a proxy chain means
answering three questions in order: which hop generated the response,
what that hop saw from the next hop inward, and which configuration
contract between the two was broken.

This lesson gives you the fingerprints that identify each hop, the two
timeout-ordering rules with a worked example, the keep-alive race that
causes intermittent 502s (reproduced locally), header and body limits
along the chain, buffering and redirect-loop problems, stale DNS for
upstream names, retry amplification, and a toolkit: `curl` against each
hop in turn, logs that carry a request ID and upstream timings, and load
balancer access logs. TLS-specific failures are covered in
[TLS termination and troubleshooting](../../08-devops-and-deployment/ssl-certificates/tls-termination-and-troubleshooting.md),
and general server triage in
[troubleshooting CPU, memory, disk, and network](../../08-devops-and-deployment/linux-server-operations/troubleshooting-cpu-memory-disk-and-network.md).

## Why it matters

Proxy-chain failures are expensive because they mislead. A `502` sends
engineers into application logs that show nothing, because the app
never saw the request. Intermittent errors that appear only on `POST`
requests, only after quiet periods, or only for some users look like
flaky code. A slow export that "sometimes runs three times" looks like a
bug in the job queue. Each of these is a mismatch between two hops'
settings, and each has a precise signature once you know where to look.

The same knowledge prevents incidents: when you set a timeout or a
keep-alive value on one hop, you know which neighbouring values it must
be shorter or longer than, and you write that down where the next person
will see it.

## Real-world usage

- **AWS Application Load Balancer.** The
  [troubleshooting guide](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
  lists, among the causes of a `502`, that "the target closed the
  connection with a TCP RST or a TCP FIN while the load balancer had an
  outstanding request to the target. Check whether the keep-alive
  duration of the target is shorter than the idle timeout value of the
  load balancer." The attributes page recommends that you "configure the
  idle timeout of your application to be larger than the idle timeout
  configured for the load balancer".
- **Google Cloud.** The
  [request distribution page](https://docs.cloud.google.com/load-balancing/docs/https/request-distribution)
  fixes the load balancer's backend keep-alive at 600 seconds and says
  "you must configure your backend software so that its HTTP keepalive
  (TCP idle) timeout value is greater than 600 seconds".
- **Cloudflare.** The [error 524 page](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-524/)
  explains that the origin did not respond "before the default 125
  seconds Proxy Read Timeout", and suggests moving long-running requests
  to a hostname that is not proxied; the
  [connection limits page](https://developers.cloudflare.com/fundamentals/reference/connection-limits/)
  maps 522 to the 19-second origin connect limit.
- **Amazon CloudFront.** The
  [origin settings guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/DownloadDistValuesOrigin.html)
  says that for `GET` and `HEAD` requests, if the origin does not respond
  within the response timeout (30 seconds by default), "CloudFront drops
  the connection. CloudFront tries again to connect according to the
  value of Connection attempts" (3 by default), while `POST` and other
  methods are not retried.
- **Node.js.** The [HTTP documentation](https://nodejs.org/api/http.html)
  shows `server.keepAliveTimeout` defaulting to 5 seconds, and
  `server.keepAliveTimeoutBuffer` (added in 24.6) that extends the socket
  timeout by one more second to "reduce connection reset (ECONNRESET)
  errors".

**Popular tools and providers:** `curl` (with `-v`, `-w`, `--resolve`,
and `--connect-to`), `openssl s_client`, `dig`, Nginx and HAProxy logs
with upstream timing variables, Envoy access logs with response flags,
AWS ALB access logs queried with Athena, Google Cloud load balancer logs,
Cloudflare and CloudFront logs, OpenTelemetry tracing, `tcpdump`, and
Wireshark.

## How it works

### A chain is several separate connections

| Hop | Owns these settings | Writes these logs | Adds |
|---|---|---|---|
| CDN (Cloudflare, CloudFront) | Origin connect and read timeouts, header limits, cache rules | Edge logs with a ray or request ID | `cf-ray`, `x-amz-cf-id`, `Via`, client IP headers |
| Cloud load balancer (ALB, Google Cloud) | Idle or backend timeout, header limits, deregistration delay | Access logs (off by default on ALB) | `X-Forwarded-*`, `X-Amzn-Trace-Id` or `X-Cloud-Trace-Context` |
| Nginx or ingress | `proxy_*_timeout`, buffers, `client_max_body_size`, retries | `access.log`, `error.log` | `X-Request-Id` (if configured), `X-Forwarded-For` |
| Gateway or sidecar | Route timeouts, retries, rate limits | Access logs with response flags | Identity headers, trace context |
| App (Node.js) | `keepAliveTimeout`, `headersTimeout`, `requestTimeout`, body limits | Application logs | The response |

Every arrow between two rows is its own TCP (and maybe TLS) connection,
with its own idle timer on each end. The response the client gets was
produced by exactly one of these hops; the others only relayed it.

### Which hop answered?

![Diagram: a flow for finding the hop that generated a 5xx. Read the status, the Server and Via headers, vendor IDs such as cf-ray, x-amz-cf-id, and X-Cache, and the body format. Server: cloudflare with 52x means Cloudflare could not get a usable answer from the origin: 520 unknown or empty, 521 refused, 522 connect timeout after 19 seconds, 524 no answer within 125 seconds, 525 and 526 TLS. Server: CloudFront with X-Cache: Error from cloudfront means 502 TLS or DNS problems toward the origin or 504 no answer within 30 seconds. Server: awselb/2.0 means the ALB generated it: 502 target reset, closed, or malformed response, 503 no targets, 504 target silent past the idle timeout. Server: nginx with an HTML error page means nginx generated it, and error.log says connection refused, upstream timed out, prematurely closed, or too big header. A JSON error with your request ID means the app generated it. Then follow the request ID inward; the innermost hop that logged an error, or a 499 or 460 for a client that left, is the one to look at first.](which-hop-answered.svg)

The same status code means different things at different hops:

| Status | Generated by | Usual meaning | Where to look |
|---|---|---|---|
| `502` | Nginx | Upstream refused (`connect() failed (111: Connection refused)`), reset or closed the connection (`upstream prematurely closed connection`), sent an invalid or too-large header (`upstream sent too big header`), or no server was available (`no live upstreams`) | Nginx `error.log` |
| `502` | ALB | Target sent RST or FIN with a request outstanding, malformed response, response headers over 32 KB, TLS error to the target, deregistration delay elapsed mid-request | ALB access log: `target_status_code` is `-` |
| `502`, `520` to `526` | CDN | Cannot reach, connect to, or verify the origin | CDN logs; test the origin directly |
| `503` | Nginx | `limit_req` or `limit_conn` rejection (their default status is `503`), or your own `return 503` | Access log with the location; set `limit_req_status 429` |
| `503` | ALB | No registered or healthy targets in the target group | Target health |
| `503` | App or gateway | Overloaded, draining, or a circuit breaker open | App logs, gateway flags |
| `504` | Nginx | `upstream timed out (110: Connection timed out) while reading response header from upstream` | `proxy_read_timeout` versus app duration |
| `504` | ALB | Could not connect within 10 s, or the target sent nothing before the idle timeout | `target_processing_time` of `-1` |
| `504`, `524` | CDN | Origin silent past the response timeout (CloudFront 30 s, Cloudflare 125 s) | Origin latency |
| `499` | Nginx (log only) | The client (or the proxy in front) closed the connection before Nginx answered | The hop in front timed out first |
| `460` | ALB (log only) | The client closed the connection before the idle timeout | Client timeout shorter than the server's work |
| `408` | Nginx, Node, ALB | The client was too slow sending headers or body | Slow uploads; `client_body_timeout`, `requestTimeout` |

Envoy reports the same distinctions as **response flags** in its access
log: `UF` (upstream connection failure), `UH` (no healthy upstream),
`UT` (upstream request timeout), `UC` (upstream connection termination),
`URX` (retry limit exceeded), `NR` (no route), and `DC` (downstream
connection termination). Google Cloud's load balancer logs carry a
`statusDetails` field such as `failed_to_connect_to_backend`,
`backend_timeout`, or `backend_connection_closed_before_data_sent_to_client`.

A `499` or `460` is the most underrated clue: it means the hop in
front of this one gave up first, so the real limit is a timeout further
out, not here.

### Rule 1: request timeouts grow outward

![Diagram: two rules as bar charts. Rule 1, request timeouts grow outward: MongoDB maxTimeMS 5 seconds, app request deadline 25 seconds, nginx proxy_read_timeout 30 seconds, and ALB idle timeout 60 seconds each exceed the hop inside them, but CloudFront's default response timeout of 30 seconds is not longer than nginx's, so GET requests may be retried up to three times; the fix is CloudFront at 45 seconds, or a 202 response with background work. Rule 2, keep-alive idle timeouts grow inward: CloudFront's 5-second origin keep-alive is shorter than the ALB's 60 seconds, and the ALB's 60 seconds is shorter than nginx's 75-second client keepalive_timeout, which is correct, but nginx's 60-second upstream keep-alive exceeds Node's default 5 seconds, which causes 502s; set Node to 65 seconds.](timeout-ordering.svg)

Each hop should wait a little longer than the hop inside it, so that the
**innermost** hop fails first, returns a meaningful error, and logs why.
When an outer hop gives up first, the inner hops keep working on a
request nobody will receive, the outer hop logs a vague timeout, and the
hop just inside it logs a client that left (`499` in Nginx, `460` on an
ALB).

A worked example. TaskFlow's `GET /v1/exports/2026-11.csv` takes 45
seconds. The chain uses defaults:

```text
Client (browser fetch, no timeout)
  -> CloudFront: response timeout 30 s, 3 connection attempts
     -> ALB: idle timeout 60 s
        -> Nginx: proxy_read_timeout 60 s
           -> Node.js: the export query runs for 45 s

t = 0 s    CloudFront sends attempt 1; Node starts export #1
t = 30 s   CloudFront hears nothing, drops the connection, and (because it is a GET) retries
           the ALB logs 460 (client closed) for attempt 1; Node keeps running export #1
t = 30 s   attempt 2 starts export #2
t = 45 s   export #1 finishes; its response goes nowhere
t = 60 s   CloudFront gives up on attempt 2 and starts attempt 3 (export #3)
t = 75 s   export #2 finishes, also unread
t = 90 s   CloudFront returns 504 to the browser; export #3 finishes 15 s later

Result: the user waits 90 s for an error, and the database ran the export three times.
```

Fixes, in order of preference: make the export asynchronous (return
`202 Accepted` with a job URL and let a worker produce the file), or
order the timeouts so the innermost limit fires first (a 25-second app
deadline, Nginx `proxy_read_timeout 30s`, CloudFront 45 seconds), and
make the app stop work when its client disconnects (listen for the
request's `close` event and abort the database query).

### Rule 2: keep-alive idle timeouts grow inward

Pooled keep-alive connections have the opposite rule. On every pooled
connection there is a **client side** (the proxy that reuses idle
connections) and a **server side** (the next hop that eventually closes
them). The server must keep idle connections open **longer** than the
client does, so the client always closes first and never sends a request
on a connection the server is closing.

| Client hop (reuses idle connections) | Its idle timeout | Server hop | Must be longer than |
|---|---|---|---|
| AWS ALB | 60 s (configurable) | Your app or Nginx | 60 s: Node `keepAliveTimeout` 65 s, Nginx `keepalive_timeout` 75 s (its default) |
| Google Cloud Application LB | 600 s (fixed) | Your backend | 600 s: Node `keepAliveTimeout` 620 s |
| Nginx upstream pool | `keepalive_timeout` 60 s | Node.js | 60 s: Node `keepAliveTimeout` 65 s |
| CloudFront | 5 s origin keep-alive (configurable) | Your origin | 5 s: Node's default 5 s plus its 1 s buffer works, but leaves little margin |
| Cloudflare | Up to 900 s idle reuse | Your origin | Origin keep-alive shorter than this can race; the symptom is a `520` |

### The keep-alive race

![Diagram: three lifelines, the client, an ALB with a 60-second idle timeout, and Node.js with a 5-second keepAliveTimeout. Request 1 flows through and 200 OK returns; the connection sits idle in the ALB's pool for 5 seconds. At 5.000 seconds Node's timer fires and it sends FIN, while at the same moment the ALB sends request 2, a POST, on that connection. Node's operating system answers with a TCP reset because the socket is closed, and the ALB returns 502 Bad Gateway because it cannot safely retry; its log shows no target status. The fix is server.keepAliveTimeout of 65 seconds, longer than the ALB's 60, so the ALB always closes idle connections first.](keep-alive-race.svg)

The race happens only when a request is sent on a pooled connection at
almost exactly the moment the server's idle timer closes it, which is
why the errors are intermittent and appear after quiet periods (when
connections sit idle long enough to hit the timer). On Node.js 24.6 and
later, `keepAliveTimeoutBuffer` (1 s by default) delays the actual close,
so with the 5 s default the socket closes at about 6 s; the race is the
same, only later.

Reproduced locally with Nginx 1.31 in front of a Node.js 24 server whose
`keepAliveTimeout` was cut to 200 ms (to make the race frequent), with
requests spaced 185 to 215 ms apart, 300 of each method:

- `POST`: 299 responses with `200` and one `502`. The Nginx error log
  showed the connection reset while "reading response header from
  upstream" (on Linux this appears as `recv() failed (104: Connection
  reset by peer)`).
- `GET`: all 300 returned `200`, yet the error log showed three resets.
  Nginx silently retried those idempotent requests on a fresh connection
  (`proxy_next_upstream error` is on by default) but will not resend a
  `POST` that already reached the upstream. Behind Nginx the race
  therefore looks like "only writes fail, rarely"; behind an ALB, which
  does not retry, any method can fail.

The fix is configuration, not code: set the server's keep-alive timeout
above the client's idle timeout. One more Node.js detail: older advice
says to set `headersTimeout` above `keepAliveTimeout`. That was needed
for old Node.js versions; in a Node.js 24 test with `keepAliveTimeout`
65 s and the default `headersTimeout` of 60 s, an idle connection stayed
open for 62 seconds and served a second request normally.

### Header and body size limits along the chain

Limits differ per hop and per direction, and the hop that rejects the
request is not always the one you expect:

| Hop | Request limit | Status when exceeded | Response limit |
|---|---|---|---|
| Cloudflare | 128 KB of request headers, 16 KB URL | Error from Cloudflare | 128 KB of response headers |
| AWS ALB | 16 KB request line, 16 KB per header, 64 KB total | `400` (or `413`) | 32 KB of response headers, else `502` |
| AWS API Gateway (REST) | 20,480 bytes of headers, 10 MB payload | `4xx` from API Gateway | 10 MB |
| Nginx | `client_header_buffer_size` 1 KB, then `large_client_header_buffers` 4 x 8 KB: one header over 8 KB gives `400` "Request Header Or Cookie Too Large", a request line over 8 KB gives `414`; `max_headers` 1,000 (1.29.8+); `client_max_body_size` 1 MB gives `413` | `400`, `414`, `413` | `proxy_buffer_size` (one page, 4 or 8 KB) for response headers, else `502` "upstream sent too big header" |
| Node.js | 16 KB total headers (`maxHeaderSize`) | `431` | 16 KB for responses it reads as a client |
| Express | `express.json()` default limit 100 KB | `413` | None |

Tested locally with Nginx 1.31 and Node.js 24: a single 9 KB header was
rejected by Nginx with `400` "Request Header Or Cookie Too Large"; three
7 KB headers (21 KB in total, each under Nginx's 8 KB buffer) passed
Nginx and were rejected by Node.js with `431`, so the `431` came from the
app *through* the proxy; and a 10 KB response header from the app made
Nginx return `502` with "upstream sent too big header while reading
response header from upstream".

The usual culprits are cookies (many analytics cookies, or a session
stored in a cookie), large JWTs with many claims, and debug headers.
Fix the source before raising limits, and if you must raise them, raise
them consistently from the outside in.

### Buffering and streaming surprises

- **Events arrive in bursts** or streams time out: buffering plus
  compression, or a whole-response timeout, as measured in
  [proxying WebSockets, SSE, and gRPC](proxying-websockets-sse-and-grpc.md).
- **Large downloads slow the disk.** When a response does not fit
  Nginx's memory buffers, Nginx writes it to a temporary file (up to
  `proxy_max_temp_file_size`, 1 GB by default) and logs a warning that
  "an upstream response is buffered to a temporary file". Stream large
  files from object storage or a CDN instead.
- **Upload progress stops at 100% and then waits.** With request
  buffering on, Nginx accepts the whole upload before the app sees a
  byte, so the client's progress bar finishes long before the app
  responds. Use direct-to-storage uploads with presigned URLs, or
  `proxy_request_buffering off` for that route.

### Redirect loops and wrong URLs behind TLS termination

Four patterns cause most `ERR_TOO_MANY_REDIRECTS` reports and broken
`Location` headers:

1. **The app redirects HTTP to HTTPS but cannot see HTTPS.** TLS ends at
   the load balancer, the app sees plain HTTP, `req.secure` is false, and
   every request is redirected to the same HTTPS URL. Fix: trust the
   proxy (`app.set("trust proxy", ...)`) so `X-Forwarded-Proto` is read,
   or redirect only at the edge.
2. **The CDN talks HTTP to the origin while the origin forces HTTPS.**
   Cloudflare's "Flexible" mode sends plain HTTP to the origin; an origin
   that redirects HTTP to HTTPS sends the browser back to Cloudflare,
   which again uses HTTP. Fix: "Full (strict)" mode with a valid origin
   certificate.
3. **Nginx's own redirects use the wrong scheme or port.** A request for
   `/api` on a `location /api/` with `proxy_pass` gets Nginx's automatic
   `301` to `/api/`. With `absolute_redirect on` (the default), Nginx
   builds `http://` from its own listener when TLS ended at a load
   balancer in front of it, and may include an internal port. Fix:
   `absolute_redirect off;` to send relative redirects, or
   `port_in_redirect off;`.
4. **The app builds absolute URLs from its socket.** Links and
   `Location` headers point at `http://127.0.0.1:3001`. Fix: pass `Host`
   and `X-Forwarded-Proto`, trust them in the app, and prefer relative
   redirects.

### Stale DNS for upstream host names

Nginx resolves host names in `proxy_pass` and `upstream` blocks once,
when it loads the configuration. Cloud load balancers and managed
services change their IP addresses, so an Nginx that proxies to an
internal ALB or an Amazon RDS endpoint by name eventually sends traffic
to an address that no longer belongs to it: timeouts and `502`s that a
reload "fixes". Two fixes: the `resolve` parameter on an upstream
`server` (open-source Nginx since 1.27.3, with a `resolver` and a shared
memory `zone`), or a variable in `proxy_pass` with a `resolver`, which
makes Nginx resolve at request time and honour the record's TTL.

### Retries that multiply

Every layer that retries multiplies the work of a failing request:

```text
Mobile client: 3 attempts
  x CloudFront: up to 3 connection attempts for a GET
  x Nginx: proxy_next_upstream_tries 2 (the original plus one retry)
= up to 18 requests reaching the backends for one tap, during an outage
```

Retry at one layer only (usually the client, with backoff and jitter),
keep proxy retries for connection failures that never reached a
backend, and never retry non-idempotent requests without idempotency
keys. Budgets and backoff are covered in
[resilience patterns across servers](../../08-devops-and-deployment/load-balancing-and-multi-server/resilience-patterns-across-servers.md).

## When to use and when not to use

| Symptom | First tool | What it tells you |
|---|---|---|
| Any error page | `curl -sv` and the response headers | Which hop answered (`Server`, `Via`, vendor IDs) |
| Slow responses | `curl -w` with timing variables at each hop | Whether time goes to DNS, connect, TLS, or the server |
| Works from inside, fails from outside | `curl --resolve` or `--connect-to` to each hop's address | The first hop where behavior changes |
| Intermittent 502s | Proxy error logs and load balancer logs with timestamps | Resets on reused connections, upstream closes |
| 504s or 499s | Access logs with `$request_time` and `$upstream_response_time` at two adjacent hops | Which timeout fired first |
| Errors on some requests only | Logs filtered by method, size, and route | Retries on `GET` only, header limits, body limits |
| Nothing makes sense | `tcpdump` on the proxy host, read in Wireshark | Who sent the FIN or RST, and when |

Avoid debugging by changing settings in production until you know which
hop produced the error, and avoid `curl -k` or disabled certificate
checks as a "fix": they hide the TLS hop's problems.

## Practical examples

### Bisecting the chain with curl

```bash
# bisect.sh: test each hop of api.example.com from the outside in
FMT='status=%{http_code} dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} ttfb=%{time_starttransfer} total=%{time_total}\n'

# 1. Through the CDN, as users see it (note the Server and Via headers)
curl -sS -o /dev/null -D - -w "$FMT" https://api.example.com/v1/health

# 2. Skip the CDN: connect to the load balancer directly, keeping the Host and SNI name
curl -sS -o /dev/null -w "$FMT" \
  --connect-to api.example.com:443:taskflow-alb.example.net:443 \
  https://api.example.com/v1/health

# 3. Skip the load balancer: one Nginx instance by IP, from a host in the VPC
curl -sS -o /dev/null -w "$FMT" --resolve api.example.com:443:10.0.1.21 https://api.example.com/v1/health

# 4. Skip Nginx: the app on the instance itself, with the headers Nginx would add
curl -sS -o /dev/null -w "$FMT" -H 'Host: api.example.com' -H 'X-Forwarded-Proto: https' \
  http://127.0.0.1:3001/v1/health
```

The first hop at which the symptom disappears is just outside the
culprit. `--resolve` pins a host name to an address while keeping SNI and
the `Host` header correct; `--connect-to` does the same with another
host name, which suits load balancers whose addresses change.

Example output when the app itself is slow (every hop shows the same
`ttfb` minus a little network time):

```text
status=200 dns=0.004 connect=0.021 tls=0.049 ttfb=2.871 total=2.874
status=200 dns=0.002 connect=0.002 tls=0.011 ttfb=2.830 total=2.832
status=200 dns=0.000 connect=0.001 tls=0.006 ttfb=2.826 total=2.827
status=200 dns=0.000 connect=0.000 tls=0.000 ttfb=2.819 total=2.819
```

### Logs that join up across hops

```nginx
# /etc/nginx/conf.d/00-log-format.conf: JSON access log with upstream timings and a request ID
map $http_x_request_id $req_id {
    default $http_x_request_id;     # keep an ID set by the hop in front
    ''      $request_id;            # or create one here
}

log_format chain escape=json '{'
    '"time":"$time_iso8601","req_id":"$req_id","status":$status,'
    '"method":"$request_method","uri":"$request_uri","bytes":$body_bytes_sent,'
    '"client":"$remote_addr","peer":"$realip_remote_addr",'
    '"request_time":$request_time,'
    '"upstream":"$upstream_addr","upstream_status":"$upstream_status",'
    '"upstream_connect":"$upstream_connect_time","upstream_header":"$upstream_header_time",'
    '"upstream_response":"$upstream_response_time"}';

access_log /var/log/nginx/chain.log chain;
```

Pass the same ID inward with `proxy_set_header X-Request-Id $req_id;`
and return it to the client (`add_header X-Request-Id $req_id always;`)
so users can quote it. How to read typical lines:

```text
{"status":499,"request_time":30.001,"upstream_status":"-",...}
  the client or the hop in front gave up after 30 s; look one hop out (CloudFront 30 s?)
{"status":504,"request_time":60.002,"upstream_status":"504","upstream_header":"60.001",...}
  Nginx waited proxy_read_timeout for response headers; the app is slow or stuck
{"status":502,"request_time":0.003,"upstream_status":"502","upstream_connect":"-",...}
  no connection at all: the app is down or listening elsewhere
{"status":502,"upstream":"127.0.0.1:3001, 127.0.0.1:3002","upstream_status":"502, 200",...}
  the first instance failed and Nginx retried on the second (two values, comma separated)
```

Several upstream addresses and statuses in one entry mean Nginx tried
more than one server, which is how silent retries show up.

### Express: a request ID, a deadline, and keep-alive above the proxy's

```js
// src/server.js (excerpt): cooperate with the proxies in front of the app
import { randomUUID } from "node:crypto";
import express from "express";

const app = express();
app.set("trust proxy", "loopback");

// Reuse the proxy's request ID, or create one; echo it back for support tickets
app.use((req, res, next) => {
  req.id = req.get("x-request-id") ?? randomUUID();
  res.set("X-Request-Id", req.id);
  next();
});

// Node.js 24.16+ gives each request req.signal, aborted if the client or proxy disconnects early.
// Combine it with a deadline shorter than the proxy's read timeout (30 s).
app.use((req, res, next) => {
  res.locals.signal = AbortSignal.any([req.signal, AbortSignal.timeout(25_000)]);
  next();
});

app.get("/v1/health", (req, res) => res.json({ ok: true, id: req.id }));

const server = app.listen(3001, "127.0.0.1");
server.keepAliveTimeout = 65_000; // longer than Nginx's upstream keepalive_timeout and the ALB's 60 s
```

Pass `res.locals.signal` to anything that accepts an `AbortSignal`
(`fetch`, many database drivers' query options), and set the database's
own limit (MongoDB `maxTimeMS`) below the request deadline. On Node.js
versions before 24.16, build the same signal from the response's `close`
event instead.

### Finding the failing hop in ALB access logs

```sql
-- alb_5xx_by_cause.sql: Athena query over ALB access logs (table created as in the Athena guide)
SELECT
  elb_status_code,
  target_status_code,
  CASE
    WHEN target_status_code = '-' AND target_processing_time = -1 THEN 'no response from target'
    WHEN target_status_code LIKE '5%' THEN 'target returned the error'
    ELSE 'load balancer generated it'
  END AS cause,
  count(*) AS requests
FROM alb_logs
WHERE day = '2026/11/27'
  AND elb_status_code >= 500
GROUP BY 1, 2, 3
ORDER BY requests DESC;
```

`elb_status_code` is what the client got; `target_status_code` is what
the target said (`-` if it said nothing). A `502` with target status `-`
and processing times of `-1` is the keep-alive race or a crashed target;
a `502` with target status `502` came from Nginx or the app behind the
balancer.

### Fixing upstream DNS and redirects in Nginx

```nginx
# /etc/nginx/conf.d/taskflow-reports.conf: re-resolve a load balancer name, send relative redirects
resolver 10.0.0.2 valid=30s;          # the VPC resolver; honour short TTLs

upstream reports_alb {
    zone reports_alb 64k;
    server internal-reports.example.net:80 resolve;   # open-source nginx 1.27.3+
    keepalive 16;
}

server {
    listen 80;                         # TLS ends at the load balancer in front
    server_name reports.example.com;
    absolute_redirect off;             # "Location: /reports/" instead of http://...:80/reports/

    location /reports/ {
        proxy_pass http://reports_alb;
        proxy_set_header Host              $host;
        proxy_set_header X-Forwarded-Proto https;
    }
}
```

## Best practices

- Write down the timeout chain for every route class (normal API,
  uploads, exports, streams) with each hop's value, and keep request
  timeouts growing outward and keep-alive timeouts growing inward.
- Set Node.js `keepAliveTimeout` above every idle timeout in front of
  it (65 s behind 60 s; 620 s behind Google Cloud's 600 s).
- Generate or accept one request ID at the edge, pass it to every hop,
  log it everywhere, and return it to the client.
- Log upstream address, status, and connect, header, and response times
  at every proxy; enable load balancer access logs before you need them.
- Retry at one layer, for idempotent requests or connection failures
  only, with a budget.
- Make slow work asynchronous instead of raising timeouts across the
  chain.
- Keep headers small; raise header limits consistently from the outside
  in when you must.
- Use relative redirects, trust `X-Forwarded-Proto` from your own proxy,
  and run CDNs in strict TLS mode.
- Re-resolve upstream host names that belong to cloud services.
- Bisect with `curl --resolve` and `--connect-to` before changing any
  setting.

## In production

- **A burst of 502s after quiet periods, mostly on POST.**
  *Detect:* ALB logs show `502` with target status `-` and `-1` processing
  times; Nginx logs connection resets "while reading response header".
  *Cause:* the app's keep-alive timeout (Node's default 5 s) is shorter
  than the proxy's idle timeout. *Fix:* `server.keepAliveTimeout = 65_000`
  behind a 60 s idle timeout.
- **A slow export runs several times and the user still gets 504.**
  *Detect:* app logs show the same export starting every 30 s; the ALB
  logs `460` for the abandoned attempts. *Cause:* CloudFront's 30 s
  response timeout and GET retries.
  *Fix:* asynchronous export with `202`, or timeouts ordered inside out.
- **Users with many cookies get 400 errors.**
  *Detect:* Nginx's "Request Header Or Cookie Too Large" page or `431`
  from the app; only some users affected. *Cause:* cookie bloat beyond a
  hop's header limit. *Fix:* remove or shrink cookies; raise limits from
  the outside in.
- **Infinite redirects after moving TLS to the load balancer.**
  *Detect:* the browser reports too many redirects; every response is a
  `301` to the same HTTPS URL. *Cause:* the app or Nginx cannot see that
  the original request was HTTPS. *Fix:* trust `X-Forwarded-Proto` from
  the balancer, or redirect only at the edge.
- **Nginx fails a few hours after the internal ALB changed addresses.**
  *Detect:* `upstream timed out` or `connect() failed` to an IP that no
  longer belongs to the ALB; a reload fixes it. *Cause:* names resolved
  once at startup. *Fix:* `resolve` on the upstream server or a variable
  with a `resolver`.
- **Rate-limited clients see 503 instead of 429.**
  *Detect:* `503` from Nginx with no upstream status, matching a
  `limit_req` location. *Cause:* the default `limit_req_status 503`.
  *Fix:* `limit_req_status 429;` so clients back off correctly and
  dashboards do not count it as an outage.
- **An outage turns into an overload when it recovers.**
  *Detect:* backend request rate several times the client rate during
  errors. *Cause:* retries at the client, the CDN, and the proxy
  multiplying. *Fix:* retry at one layer with a budget and jitter.

## Important terminology

- **Proxy chain:** The sequence of proxies a request crosses, each with
  its own connections and settings.
- **Hop:** One proxy or server in the chain.
- **Upstream / downstream:** Toward the backend / toward the client.
- **Idle timeout:** The time an open connection may carry no data.
- **Response (read) timeout:** The time a proxy waits for the next hop's
  answer.
- **Keep-alive race:** A request sent on a pooled connection at the
  moment the server closes it, answered with a TCP reset.
- **`499`:** Nginx's log code for a client that closed the connection
  before the response.
- **Response flags:** Envoy's short codes for why a request failed.
- **Request ID / correlation ID:** An identifier passed to and logged by
  every hop for one request.
- **Bisecting:** Testing hop by hop, from the outside in, to find where
  behavior changes.
- **Retry amplification:** The multiplication of backend requests when
  several layers retry.

## Common mistakes and misconceptions

- Reading app logs first for a `502` the app never saw.
- Assuming the same status code means the same thing at every hop.
- Raising every timeout to fix one slow endpoint.
- Setting the app's keep-alive timeout shorter than the proxy's idle
  timeout, or leaving Node's 5-second default behind a load balancer.
- Believing an intermittent 502 that only hits `POST` is an application
  bug; proxies silently retry `GET`.
- Treating `499` as an Nginx error rather than as a sign that an outer
  hop timed out.
- Fixing a redirect loop by disabling HTTPS redirects instead of trusting
  `X-Forwarded-Proto`.
- Raising Nginx header limits while a load balancer in front keeps a
  smaller one.
- Proxying to cloud host names that Nginx resolved once and cached
  forever.

## Revision questions

1. A user gets `502` with `Server: awselb/2.0`, and the ALB log shows
   target status `-` and target processing time `-1`. What are the likely
   causes, and which app setting do you check first?
2. State the two timeout-ordering rules and explain why they point in
   opposite directions.
3. A chain has CloudFront (30 s response timeout, 3 attempts), an ALB
   (60 s), Nginx (`proxy_read_timeout 60s`), and an export that takes
   50 s. How long does the user wait, how many times does the export run,
   and what does the ALB log? (About 90 s and a `504`; three runs; `460`
   for each attempt that CloudFront abandoned.)
4. Why did the local keep-alive race produce a `502` for `POST` but
   none for `GET`, even though the error log showed resets for both?
5. Three 7 KB headers pass Nginx but fail with `431`. Which hop rejected
   them, and how do you prove it?
6. List four causes of redirect loops behind TLS termination and the fix
   for each.
7. Why does Nginx keep sending traffic to an old address of an internal
   load balancer, and what are two fixes?
8. A mobile client retries 3 times, the CDN makes up to 3 attempts, and
   Nginx tries 2 upstreams. How many backend requests can one tap cause
   during an outage, and how do you bring it to at most 3? (Up to 18;
   retry only at the client, with backoff and jitter.)

## Further learning

- [AWS: Troubleshoot your Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-troubleshooting.html)
- [AWS: Access logs for your Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-access-logs.html)
- [Google Cloud: Logging and monitoring for external Application Load Balancers](https://docs.cloud.google.com/load-balancing/docs/https/https-logging-monitoring)
- [Cloudflare: Connection limits](https://developers.cloudflare.com/fundamentals/reference/connection-limits/)
- [nginx: ngx_http_upstream_module (variables and resolve)](https://nginx.org/en/docs/http/ngx_http_upstream_module.html)
- [Envoy: Access logging and response flags](https://www.envoyproxy.io/docs/envoy/latest/configuration/observability/access_log/usage)
- [curl: Everything curl](https://everything.curl.dev/)
- Next: [reverse proxy interview questions and answers](interview-questions-and-answers.md). Back to the [reverse proxy overview](../reverse-proxy.md).
