# Web Servers, Application Servers, and Tuning

A **web server** (nginx, Apache httpd, Caddy, IIS) accepts connections,
terminates TLS, serves static files, and forwards dynamic requests. An
**application server** runs your code: a Node.js process, Gunicorn or
Uvicorn for Python, Puma for Ruby, Tomcat for Java, Kestrel for .NET, or
PHP-FPM for PHP. This lesson explains how application servers handle
concurrency (prefork processes, thread pools, event loops, and hybrids),
how they sit behind nginx over TCP ports, Unix sockets, or FastCGI, how
they restart without dropping requests, how to calculate worker counts,
and the kernel and runtime limits (file descriptors, listen backlog,
ephemeral ports, connection tracking, memory) that cap a busy server,
with a worked example of TaskFlow at 10,000 concurrent connections.

nginx itself is covered in the [Nginx subject](../nginx.md), proxy
headers and timeouts in the [Reverse Proxy subject](../reverse-proxy.md),
and running Node.js under systemd in
[running apps with systemd and nginx](../../08-devops-and-deployment/linux-server-operations/running-apps-with-systemd-and-nginx.md).

## Why it matters

The process model decides what one slow request blocks. Five Gunicorn
sync workers serve exactly five requests at a time, so a sixth waits even
when the CPU is idle; one Node.js process serves thousands of waiting
requests but stalls all of them during 200 ms of CPU work. Getting worker
counts wrong either wastes memory or queues requests, and getting them
right without counting database connections exhausts the database.

The kernel adds ceilings of its own. A default of 1,024 open files, 512
nginx connections per worker, 28,232 ephemeral ports per destination, or
a full connection-tracking table each produce errors that look like
application bugs: `EMFILE`, `EADDRNOTAVAIL`, dropped SYNs, or random 502s.
Knowing each limit and its symptom turns a long incident into a quick
fix.

## Real-world usage

- **Cloudflare: how nginx workers share a port.**
  [The sad state of Linux socket balancing](https://blog.cloudflare.com/the-sad-state-of-linux-socket-balancing/)
  (2017) shows that with a shared accept queue Linux hands most new
  connections to the busiest nginx worker, while `SO_REUSEPORT` gives each
  worker its own queue: balanced load, but "the latency distribution
  might degrade" when one worker blocks.
- **Gunicorn's design guide.** The
  [design page](https://gunicorn.org/design/) recommends starting at
  `(2 x CPU cores) + 1` workers and states that sync workers require "a
  buffering proxy (nginx, HAProxy) for production", because a slow
  client would otherwise hold a worker for the whole upload.
- **Node.js keep-alive defaults.** The
  [HTTP documentation](https://nodejs.org/api/http.html#serverkeepalivetimeout)
  shows `server.keepAliveTimeout` defaulting to 5 seconds in every
  released line through Node.js 26; the change to 65 seconds lands in
  Node.js 27, which is in alpha pre-releases as of November 2026. Node.js
  24.6 (and 22.19) added `keepAliveTimeoutBuffer`, which "helps reduce
  connection reset (`ECONNRESET`) errors": idle timeouts that disagree
  between a proxy and an app are a classic source of intermittent 502s.
- **Linux raised the listen queue.** The
  [kernel's sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html)
  notes that `net.core.somaxconn` "defaults to 4096. (Was 128 before
  linux-5.4)", which made a decade of "raise somaxconn" advice obsolete
  on current kernels, though applications still pass their own backlog.

**Popular tools and providers:** nginx, Apache httpd, Caddy, Microsoft
IIS; Node.js with systemd or PM2, Gunicorn, Uvicorn, Puma, Apache Tomcat,
Kestrel, PHP-FPM; `ss`, `nstat`, `ulimit`, `sysctl`, `conntrack`, and
`ethtool` for limits.

## How it works

### Web server, application server, and the interface between them

| | Web server | Application server |
|---|---|---|
| Examples | nginx, Apache httpd, Caddy, IIS | Node.js, Gunicorn, Uvicorn, Puma, Tomcat, Kestrel, PHP-FPM |
| Strengths | Many connections, TLS, static files, buffering, compression, caching | Running your language's code with its libraries |
| Speaks to the app with | HTTP, FastCGI, or a language interface | WSGI (Python sync), ASGI (Python async), Rack (Ruby), Servlet API (Java), FastCGI (PHP) |

Some application servers are also good web servers (Node.js and Kestrel
can face the internet), but a reverse proxy in front still buys TLS
handling, slow-client buffering, static files, and one place for limits.

### Process models

![Diagram: four process models. Prefork processes: a master forks workers that each serve one request, so concurrency equals workers; Gunicorn sync, PHP-FPM, Apache prefork; watch memory per worker and slow clients. Thread pool: one process with many threads, one request per thread; Tomcat, Puma, gthread, Apache worker and event; watch locks and the GIL in Python and Ruby. Event loop: one thread multiplexes many sockets; Node.js, nginx, Uvicorn; CPU-heavy work blocks every request. Processes times threads or loops: uses every core; Puma cluster, gthread with several workers, one Node process per vCPU; watch total database connections.](process-models-compared.svg)

- **Prefork processes** isolate requests completely (a crash or leak
  affects one worker) but each worker costs its full memory, and a worker
  waiting on a slow client or a slow query is idle capacity.
- **Thread pools** share memory and serve more requests per GB, but need
  thread-safe code. CPython and Ruby's MRI let only one thread run
  interpreter code at a time, so threads help with I/O waits, not CPU.
  Java 21 virtual threads (Tomcat's `useVirtualThreads`) make
  thread-per-request cheap enough for very high counts.
- **Event loops** keep thousands of sockets open on one thread with
  non-blocking I/O. Throughput is limited by CPU work per request, and
  any synchronous CPU work stalls every connection.
- **Hybrids** run several processes, each with threads or a loop, to use
  every core: nginx (one worker per core), Puma cluster mode, Gunicorn
  `gthread` with several workers, and one Node.js process per vCPU.

### The common application servers

| Server | Model | Defaults worth knowing | Graceful reload |
|---|---|---|---|
| Node.js | Event loop per process; libuv pool of 4 threads for file, DNS, crypto work | `keepAliveTimeout` 5 s (65 s from Node 27, in alpha as of November 2026), `requestTimeout` 300 s, `headersTimeout` min(requestTimeout, 60 s), listen backlog 511 | Restart processes one at a time (or PM2 `reload`) |
| Gunicorn (WSGI, and a native `asgi` worker) | Prefork; `sync`, `gthread`, `gevent`, `tornado`, `asgi` workers | 1 worker, `sync`, bind `127.0.0.1:8000`, timeout 30 s, keepalive 2 s, backlog 2048 | `HUP`: new workers, old ones finish |
| Uvicorn (ASGI) | Event loop per process; `--workers` adds processes | keep-alive 5 s, backlog 2048, proxy headers trusted only from `127.0.0.1` and `::1` | Restart behind a process manager, or run under Gunicorn |
| Puma (Rack) | Threads, plus forked workers in cluster mode | Threads `0:5` on MRI; workers 0 (single mode) unless set or `:auto` | `SIGUSR1`: phased restart, worker by worker |
| Tomcat (Servlet) | NIO connector plus a thread pool | `maxThreads` 200, `acceptCount` 100, `maxConnections` 8192, `connectionTimeout` 20 s in the shipped `server.xml` | Parallel deployment of a new WAR version |
| Kestrel (ASP.NET Core) | Async I/O on the .NET thread pool | No connection limit, 30,000,000-byte body limit, 30 s to receive headers | Rolling restart of instances |
| PHP-FPM (FastCGI) | Prefork pool: `pm = static`, `dynamic`, or `ondemand` | `pm.max_children` required, `pm.max_requests` 0, listen backlog 511 on Linux | `SIGUSR2`: reload workers and configuration |

Two notes from recent releases: Gunicorn's native `asgi` worker became
stable in 25.1 and the `eventlet` worker was removed in 26.0; Uvicorn's
own `uvicorn.workers` module is deprecated in favor of the separate
`uvicorn-worker` package for running it under Gunicorn.

### Behind nginx: TCP ports, Unix sockets, and FastCGI

![Diagram: clients send HTTPS to nginx on port 443, which terminates TLS, buffers slow clients and large bodies, serves static files and routes by path or host name. nginx speaks HTTP over TCP loopback with upstream keep-alive to four TaskFlow API Node.js processes on ports 3001 to 3004; HTTP over the Unix socket /run/gunicorn/reports.sock to a Gunicorn master with five workers for a Python reports service; and FastCGI over the Unix socket /run/php/php-fpm.sock to a PHP-FPM master with up to pm.max_children workers for a legacy admin.](app-servers-behind-nginx.svg)

- **TCP on loopback** (`127.0.0.1:3001`) is simple and works everywhere,
  including across containers; each upstream connection uses an
  ephemeral port, so keep connections alive.
- **Unix domain sockets** (`/run/gunicorn/reports.sock`) skip the TCP
  stack, use no ports, and are protected by file permissions: only users
  in the socket's group can connect.
- **FastCGI** is a binary protocol, not HTTP: nginx's `fastcgi_pass`
  sends the request with parameters such as `SCRIPT_FILENAME` to PHP-FPM.

Bind application servers to loopback or a socket, never `0.0.0.0`, so a
firewall mistake cannot expose them. Ports below 1024 need root or the
`CAP_NET_BIND_SERVICE` capability (the boundary is
`net.ipv4.ip_unprivileged_port_start`, 1024 by default), which is one
more reason apps listen on high ports behind nginx.

### Graceful restarts

A graceful restart replaces processes while every accepted request
finishes. The pattern is the same everywhere: the master stops handing
new connections to an old worker, the worker drains its in-flight
requests within a deadline, and a new worker takes over. Gunicorn does it
on `HUP`, Puma on `SIGUSR1` (phased restart), PHP-FPM on `SIGUSR2`, nginx
on `HUP`; Node.js services do it by restarting one process at a time
behind nginx, each process handling `SIGTERM` by closing its listener and
idle connections. The deploy side is in
[deploying backend services](../../08-devops-and-deployment/deployment-strategies/deploying-backend-services.md).

### Worker-count math

Four constraints decide the count; take the smallest:

1. **CPU.** CPU-bound work needs about one worker per core. For blocking
   I/O, the classic thread formula is
   `threads = cores x (1 + wait time / compute time)`: with 2 cores and
   requests that compute 50 ms and wait 150 ms on the database,
   `2 x (1 + 150 / 50) = 8` threads keep both cores busy.
2. **Throughput (Little's law).** Concurrency needed = requests per
   second x seconds per request. Five Gunicorn sync workers at 200 ms per
   request serve at most `5 / 0.2 = 25` requests per second; a sixth
   concurrent request waits.
3. **Memory.** Workers = memory for the app / RSS per worker. PHP-FPM with
   1,500 MB available and 75 MB per process: `pm.max_children = 20`.
4. **Database connections.** Instances x processes x pool size must stay
   under the database limit: 9 instances x 5 workers x 2 threads, each
   holding a connection, is 90.

Node.js simplifies this: one process per vCPU, because concurrency comes
from the event loop, not from more processes. Puma: workers = cores,
threads 3 to 5, database pool at least the thread count.

### Tuning for high traffic: the limits along the path

![Diagram: six limits in request order. 1, cloud network: per-instance tracked-connections, packets-per-second and bandwidth allowances; when hit, drops and ENA allowance counters. 2, kernel queues and tables: SYN queue tcp_max_syn_backlog, accept queue min(backlog, somaxconn 4096), conntrack nf_conntrack_max; when hit, ListenOverflows rise or "nf_conntrack: table full". 3, nginx: worker_connections 512 by default, open files from worker_rlimit_nofile and LimitNOFILE, two connections per proxied request; when hit, "worker_connections are not enough" or EMFILE. 4, ports to the upstream: 28,232 ephemeral ports per source and destination pair, 60 s in TIME_WAIT; when hit, EADDRNOTAVAIL. 5, Node.js process: open files, one core for the event loop, heap limit, libuv pool of 4; when hit, EMFILE, event-loop lag, heap out-of-memory crash. 6, memory: cgroup limits, swap with swappiness 60, the OOM killer; when hit, "Out of memory: Killed process".](limits-along-the-request-path.svg)

**File descriptors.** Every socket, file, and pipe is a file descriptor.
systemd services get `LimitNOFILE=1024:524288` (soft:hard) by default;
the kernel's per-process ceiling `fs.nr_open` is 1,048,576. Node.js raises
its own soft limit to the hard limit at startup; nginx raises it only if
`worker_rlimit_nofile` is set. A proxied request costs nginx two
descriptors (client and upstream). Out of descriptors, `accept()` and
`open()` fail with `EMFILE` ("Too many open files").

**Listen queues.** A connecting client first sits in the SYN queue
(`net.ipv4.tcp_max_syn_backlog`) until the handshake completes, then in
the accept queue until the application calls `accept()`. The accept
queue holds `min(backlog, net.core.somaxconn)`: nginx, Node.js, and
PHP-FPM ask for 511 on Linux, Gunicorn and Uvicorn for 2048, and
`somaxconn` defaults to 4096. When it overflows, the kernel drops the
connection attempt and counts `TcpExtListenOverflows`; clients see
connect timeouts and retries, typically during a reconnect storm.

**Ephemeral ports and TIME_WAIT.** An outbound connection takes a source
port from `net.ipv4.ip_local_port_range` (32768-60999 by default: 28,232
ports), unique per source IP, destination IP, and destination port. The
side that closes first keeps the connection in TIME_WAIT for 60 seconds,
so a proxy opening a fresh connection per request to one upstream can
sustain about `28,232 / 60 = 470` new connections per second before
`connect()` fails with `EADDRNOTAVAIL`. Fixes, best first: upstream
keep-alive (one connection carries thousands of requests), Unix sockets
(no ports), several upstream addresses, then a wider port range.
`net.ipv4.tcp_tw_reuse` defaults to 2 (reuse TIME_WAIT sockets for
loopback only, after `tcp_tw_reuse_delay`, 1,000 ms); leave it unless an
expert asks.

**Keep-alive alignment.** Along a chain (client, load balancer, nginx,
app), each hop's idle timeout should be longer than the hop in front of
it, so the side that opened the connection closes it first. Node's 5 s
default under an nginx `keepalive_timeout` of 60 s means Node closes
idle upstream connections that nginx is about to reuse, producing
occasional 502s; set Node's `keepAliveTimeout` above nginx's. The full
timeout chain is in
[debugging proxy chains](../reverse-proxy/debugging-proxy-chains.md).

**Connection tracking.** When netfilter conntrack is loaded (by iptables
or nftables rules that use state, Docker, or Kubernetes), every flow,
including loopback, is an entry. `nf_conntrack_max` defaults to the
number of hash buckets, which is memory / 16,384 capped at 262,144, and
an established TCP entry lives 432,000 seconds (5 days) unless closed.
When full, the kernel logs `nf_conntrack: table full, dropping packet`.
Cloud networks track flows too: AWS security groups count against an
instance's tracked-connections allowance (`conntrack_allowance_exceeded`
in `ethtool -S`), and on Nitro v6 instances idle tracked TCP connections
time out after 350 seconds by default.

**Memory, swap, and the OOM killer.** When memory runs out, Linux
reclaims page cache, then swaps (if swap exists, weighted by
`vm.swappiness`, default 60), then the OOM killer ends the process with
the highest badness score, adjustable with `oom_score_adj`. A cgroup
limit (`MemoryMax=` in systemd, a container's memory limit) triggers the
OOM killer inside that group only. Keep V8's heap below the cgroup limit
with `--max-old-space-size=<MiB>`, or, from Node.js 24.6, with
`--max-old-space-size-percentage`; buffers and native memory live outside
the heap.

### Worked example: TaskFlow at 10,000 concurrent connections

TaskFlow adds live task updates over WebSockets, and one server (4 vCPUs,
8 GiB, Ubuntu 26.04) must hold 10,000 connected clients behind nginx with
four Node.js processes.

```text
nginx
  connections   10,000 client + 10,000 upstream = 20,000
  workers       worker_processes auto = 4, so 5,000 per worker
  default       worker_connections 512        -> "worker_connections are not enough"
  set           worker_connections 16384; worker_rlimit_nofile 65536
Node.js
  sockets       10,000 / 4 processes = 2,500 per process
  open files    soft limit raised by Node to the hard limit (524,288): fine
  memory        measure per connection: if 40 KB, 2,500 x 40 KB = 100 MB per process
ports (nginx -> 127.0.0.1:3001..3004)
  WebSockets are long-lived, one upstream connection each: 2,500 per destination port
  limit         28,232 per destination port: fine; at 30,000 per process use Unix sockets
listen queue (after a deploy, all clients reconnect within about 10 s)
  arrival       about 1,000 connections per second, bursty
  default       nginx backlog 511: overflows during the storm
  set           listen 443 ssl backlog=4096; clients reconnect with jittered backoff
conntrack (Docker on the host loads it)
  entries       10,000 client + 10,000 loopback = 20,000
  default max   8 GiB / 16,384 = 524,288 buckets, capped at 262,144: fine
```

The lesson of the arithmetic: the first wall is nginx's default
`worker_connections`, not the CPU, and the second is the backlog during
reconnect storms.

## When to use and when not to use

| Situation | Choose | Avoid |
|---|---|---|
| Node.js API | One process per vCPU (systemd template, PM2 cluster, or containers) behind nginx or a load balancer | One process on a multi-core server; CPU-heavy work on the event loop |
| Python sync framework (Django, Flask) | Gunicorn `gthread` (or `sync` behind nginx) | Gunicorn `sync` facing the internet without a buffering proxy |
| Python async framework (FastAPI, Starlette) | Uvicorn with `--workers`, or Gunicorn's `asgi` worker | Blocking calls inside async handlers |
| Ruby on Rails | Puma cluster mode: workers = cores, a few threads each | Very high thread counts under the GVL |
| Java services | Tomcat or the framework's embedded server; virtual threads for blocking I/O | Raising `maxThreads` into the thousands with platform threads |
| PHP | PHP-FPM with `pm.max_children` from the memory math | Apache `mod_php` with prefork for new deployments |
| Many long-lived connections (WebSockets, SSE) | Event-loop servers, tuned descriptors and backlog | Thread-per-connection servers with platform threads |

## Practical examples

### A Node.js process with explicit timeouts

```js
// src/server.js: one TaskFlow API process; systemd runs one per vCPU
import http from "node:http";
import { app } from "./app.js";

const server = http.createServer(
  {
    keepAliveTimeout: 65_000, // idle keep-alive: longer than nginx's upstream keepalive_timeout (60 s)
    headersTimeout: 20_000,   // time allowed to receive the request headers
    requestTimeout: 30_000,   // time allowed to receive the whole request
  },
  app,
);

server.listen({
  port: Number(process.env.PORT ?? 3001),
  host: "127.0.0.1",
  backlog: 4096,                             // the kernel caps it at net.core.somaxconn
  reusePort: process.env.REUSE_PORT === "1", // Linux: several processes share one port
});

// Graceful stop: systemd sends SIGTERM; stop accepting, finish in-flight requests, then exit
process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
  server.closeIdleConnections();
  setTimeout(() => process.exit(1), 25_000).unref();
});
```

A response from this server carries `Keep-Alive: timeout=65`. With
`REUSE_PORT=1` (Node.js 22.12 and later, on Linux), four processes can
all listen on port 3001 and the kernel spreads connections among them;
the trade-off is the one Cloudflare describes, so the separate-ports
layout behind nginx remains a good default.

### Gunicorn for a Python service

```python
# /etc/reports/gunicorn.conf.py: the Python reports service behind nginx
import multiprocessing

bind = "unix:/run/gunicorn/reports.sock"   # nginx connects here; no TCP port to expose
umask = 0o007                              # socket usable by the owner and the nginx group only
workers = multiprocessing.cpu_count() * 2 + 1   # the documented starting point: (2 x cores) + 1
worker_class = "gthread"                   # threads absorb waits on the database
threads = 2                                # concurrency = workers x threads
timeout = 30                               # a worker silent this long is killed and replaced
graceful_timeout = 25                      # on HUP or TERM, time to finish in-flight requests
keepalive = 5                              # seconds an idle upstream connection from nginx stays open
max_requests = 2000                        # recycle workers to contain slow memory leaks...
max_requests_jitter = 200                  # ...but not all at the same moment
accesslog = "-"                            # stdout, collected by journald
```

On 2 vCPUs this gives 5 workers x 2 threads = 10 concurrent requests.
Run it with `gunicorn -c /etc/reports/gunicorn.conf.py reports.wsgi:application`
under systemd, and reload with `systemctl reload` mapped to `kill -HUP
$MAINPID`.

### A PHP-FPM pool sized by memory

```ini
; /etc/php/8.5/fpm/pool.d/admin.conf: the legacy admin, sized for 1.5 GB of RAM
[admin]
user = www-data
group = www-data
listen = /run/php/php8.5-fpm-admin.sock
listen.owner = www-data
listen.group = www-data
listen.mode = 0660
pm = dynamic
; 1,500 MB for PHP / 75 MB average RSS per process = 20
pm.max_children = 20
pm.start_servers = 5
pm.min_spare_servers = 3
pm.max_spare_servers = 8
; recycle each process after 1,000 requests to contain leaks
pm.max_requests = 1000
request_terminate_timeout = 60s
```

Measure the average RSS with
`ps -o rss= -C php-fpm8.5 | awk '{s+=$1; n++} END {print s/n/1024 " MB"}'`
under real traffic before trusting the 75 MB.

### nginx in front of all three

```nginx
# /etc/nginx/nginx.conf (excerpt): main and events contexts sized for 10,000 WebSocket clients
user www-data;
worker_processes auto;            # one worker per vCPU
worker_rlimit_nofile 65536;       # raises each worker's open-file limit (2 per proxied connection)

events {
    worker_connections 16384;     # default 512; counts client AND upstream connections
}

http {
    include taskflow.conf;
}
```

```nginx
# /etc/nginx/sites-available/taskflow.conf (excerpt): three kinds of app server behind one nginx
upstream taskflow_api {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003;
    server 127.0.0.1:3004;
    keepalive 32;                 # idle upstream connections kept per worker
    keepalive_timeout 60s;        # below Node's keepAliveTimeout (65 s)
}

upstream reports_app {
    server unix:/run/gunicorn/reports.sock;
    keepalive 8;
}

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      '';
}

server {
    listen 443 ssl backlog=4096;  # default backlog is 511 on Linux
    http2 on;
    server_name api.example.com;
    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    location / {
        proxy_http_version 1.1;
        proxy_set_header Connection $connection_upgrade;  # keep-alive, or upgrade for WebSockets
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 1h;                            # quiet WebSockets stay open
        proxy_pass http://taskflow_api;
    }

    location /reports/ {
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://reports_app;
    }

    location /admin/ {
        root /srv/admin/public;
        try_files $uri /admin/index.php$is_args$args;

        location ~ \.php$ {
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
            fastcgi_pass unix:/run/php/php8.5-fpm-admin.sock;
        }
    }
}
```

Both files pass `nginx -t` (checked with nginx 1.30, with the Unix
sockets swapped for TCP addresses because the Windows build used for the
check has no Unix sockets). The `map` sends an empty `Connection` header
for ordinary requests, which keeps upstream connections alive, and
`upgrade` for WebSocket handshakes.

### Kernel and service limits

```ini
# /etc/sysctl.d/60-taskflow.conf: kernel limits for a busy API host (apply: sudo sysctl --system)
# Longest accept queue an application may request (default 4096 since Linux 5.4)
net.core.somaxconn = 8192
# Half-open connections remembered per listener during the handshake
net.ipv4.tcp_max_syn_backlog = 8192
# More source ports for outbound connections (default 32768 60999); reserve local listeners
net.ipv4.ip_local_port_range = 15000 64999
net.ipv4.ip_local_reserved_ports = 27017
# Leading "-": ignore the error if the conntrack module is not loaded
-net.netfilter.nf_conntrack_max = 262144
# Prefer dropping page cache over swapping application memory out
vm.swappiness = 10
```

```ini
# /etc/systemd/system/nginx.service.d/limits.conf: open-file limit for nginx (then daemon-reload, restart)
[Service]
LimitNOFILE=65536
```

### Which limit did we hit?

```bash
#!/usr/bin/env bash
# limits-check.sh: read-only checks for the usual ceilings on a busy server
pid=$(systemctl show -p MainPID --value taskflow-api@3001)
echo "node fds: $(sudo ls /proc/"$pid"/fd | wc -l) of $(awk '/Max open files/ {print $4}' /proc/"$pid"/limits)"
ss -ltn 'sport = :443'                       # Recv-Q: waiting to be accepted; Send-Q: queue size
nstat -az TcpExtListenOverflows TcpExtListenDrops
echo "TIME_WAIT sockets: $(ss -tan state time-wait | tail -n +2 | wc -l)"
cat /proc/sys/net/ipv4/ip_local_port_range
if [ -r /proc/sys/net/netfilter/nf_conntrack_count ]; then
  echo "conntrack: $(cat /proc/sys/net/netfilter/nf_conntrack_count) of $(cat /proc/sys/net/netfilter/nf_conntrack_max)"
fi
sudo journalctl -k --since "1 hour ago" --no-pager |
  grep -E 'nf_conntrack: table full|Out of memory|Possible SYN flooding' || true
sudo grep -c 'worker_connections are not enough' /var/log/nginx/error.log || true
ethtool -S eth0 2>/dev/null | grep allowance_exceeded
```

| Symptom or message | Limit | Fix |
|---|---|---|
| `EMFILE`, "Too many open files" | File descriptors | `LimitNOFILE=`, `worker_rlimit_nofile`; look for descriptor leaks |
| "worker_connections are not enough" | nginx per-worker connections | Raise `worker_connections` (counts upstream connections too) |
| Connect timeouts, `TcpExtListenOverflows` rising, Recv-Q at Send-Q | Accept queue | Larger `backlog` plus `somaxconn`; more workers; jittered client reconnects |
| `EADDRNOTAVAIL`, thousands of TIME_WAIT sockets | Ephemeral ports | Upstream keep-alive, Unix sockets, more upstream addresses, wider range |
| `nf_conntrack: table full, dropping packet` | Conntrack table | Raise `nf_conntrack_max`, shorten timeouts, or skip tracking for loopback |
| "Out of memory: Killed process" | Memory | Fix the leak or the limit; keep the heap below the cgroup limit |
| `conntrack_allowance_exceeded` or `pps_allowance_exceeded` | Cloud instance allowance | Larger instance, fewer tracked flows, more instances |

## Best practices

- Put a buffering reverse proxy in front of prefork and threaded app
  servers; bind app servers to loopback or a Unix socket.
- Size workers from the four constraints (CPU, Little's law, memory,
  database connections), then confirm with a load test.
- Run one Node.js process per vCPU and keep CPU-heavy work off the event
  loop (worker threads or a queue).
- Make every hop's idle timeout longer than the hop in front of it, and
  use upstream keep-alive.
- Recycle leaky prefork workers (`max_requests` with jitter,
  `pm.max_requests`) while you find the leak.
- Set file descriptor limits, `worker_connections`, and backlogs
  deliberately for the connection count you expect, and alarm on the
  overflow counters.
- Keep heap limits below cgroup limits, and prefer little or no swap on
  latency-sensitive API servers.
- Test graceful reloads under load before relying on them in deploys.

## In production

- **Random 502s on idle-then-busy traffic.**
  *Detect:* nginx logs "upstream prematurely closed connection" a few
  seconds after quiet periods. *Cause:* the app's keep-alive timeout
  (Node's 5 s default) is shorter than nginx's upstream
  `keepalive_timeout`. *Fix:* set Node's `keepAliveTimeout` above
  nginx's, or lower nginx's.
- **Requests queue while CPU is idle on a Python service.**
  *Detect:* p99 latency rises with concurrency, CPU stays low, all
  Gunicorn workers busy. *Cause:* `sync` workers blocked on slow I/O.
  *Fix:* `gthread` or `asgi` workers, more workers within memory, or
  faster queries.
- **New connections time out during a reconnect storm after a deploy.**
  *Detect:* `TcpExtListenOverflows` jumps; `ss -ltn` shows Recv-Q equal
  to Send-Q on port 443. *Cause:* a 511-entry accept queue.
  *Fix:* `listen ... backlog=4096` with `somaxconn` to match, and
  jittered reconnect delays in clients.
- **Outbound calls fail with `EADDRNOTAVAIL` under load.**
  *Detect:* tens of thousands of TIME_WAIT sockets to one destination.
  *Cause:* a new connection per request to the same upstream or API.
  *Fix:* connection pooling and keep-alive (nginx `keepalive`, Node
  `http.Agent({ keepAlive: true })`), or Unix sockets locally.
- **Packets dropped on a Docker host at peak.**
  *Detect:* `nf_conntrack: table full, dropping packet` in
  `journalctl -k`. *Cause:* the conntrack table fills with long-lived
  and loopback flows. *Fix:* raise `nf_conntrack_max`, lower the
  established timeout for your traffic, or exempt loopback from
  tracking.
- **A Node.js process dies with "JavaScript heap out of memory" in a
  container.** *Detect:* the crash message in the logs, the container
  well below its memory limit. *Cause:* V8's heap limit, not the
  container's, was reached. *Fix:* set `--max-old-space-size` (or the
  percentage flag) to fit the container, and find the growth.

## Important terminology

- **Web server / application server:** the connection and static-file
  front end, and the process that runs application code.
- **WSGI, ASGI, Rack, Servlet, FastCGI:** interfaces between a server and
  Python sync, Python async, Ruby, Java, and PHP code.
- **Prefork:** a master process that forks workers which each serve one
  request at a time.
- **Event loop:** one thread multiplexing many non-blocking sockets.
- **GIL / GVL:** a lock that lets only one thread run interpreter code at
  a time in CPython and Ruby's MRI.
- **Unix domain socket:** a local socket addressed by a file path.
- **Graceful reload:** replacing workers while in-flight requests finish.
- **Accept queue / backlog:** completed connections waiting for
  `accept()`, capped by `somaxconn`.
- **Ephemeral port:** the source port picked for an outbound connection.
- **TIME_WAIT:** the 60-second state that the side closing first keeps.
- **Conntrack:** netfilter's table of tracked flows.
- **OOM killer:** the kernel mechanism that kills a process when memory
  is exhausted.

## Common mistakes and misconceptions

- Exposing Gunicorn `sync` or PHP-FPM directly to the internet.
- Adding threads to a CPU-bound Python or Ruby app and expecting more
  throughput.
- Setting worker counts without counting database connections across
  every instance.
- Treating `tcp_fin_timeout` as the TIME_WAIT length (it governs
  FIN_WAIT_2) or turning on `tcp_tw_reuse` globally to fix a missing
  keep-alive.
- Raising `somaxconn` while the application still passes a backlog of
  511.
- Assuming the container's memory limit is the Node.js heap limit.
- Leaving nginx at `worker_connections 512` and blaming the app for
  dropped WebSockets.

## Revision questions

1. What is the difference between a web server and an application
   server, and why put nginx in front of Gunicorn `sync` workers?
2. Compare prefork, thread pool, and event loop: what does one slow
   request block in each?
3. Calculate: a Puma app on 4 cores with 5 threads per worker runs on 6
   instances. How many database connections can it open? (4 workers x 5
   threads x 6 instances = 120.)
4. With 2 cores, 40 ms of CPU and 120 ms of waiting per request, how
   many threads keep the cores busy? (2 x (1 + 120 / 40) = 8.)
5. Why does a proxy that opens a new connection per request fail at
   about 470 new connections per second to one upstream, and what fixes
   it?
6. Which two numbers cap the accept queue, and how do you see overflows?
7. Why must Node's `keepAliveTimeout` be longer than nginx's upstream
   `keepalive_timeout`?
8. TaskFlow must hold 20,000 WebSockets on one server with 4 nginx
   workers. What `worker_connections` value is the minimum, and why?
   (40,000 connections / 4 = 10,000 per worker, plus headroom.)

## Further learning

- [Gunicorn design](https://gunicorn.org/design/) and [settings](https://gunicorn.org/reference/settings/)
- [Uvicorn deployment](https://uvicorn.dev/deployment/)
- [Puma restarts](https://github.com/puma/puma/blob/master/docs/restart.md)
- [Apache Tomcat 11 HTTP connector](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html)
- [Kestrel options](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/kestrel/options)
- [PHP-FPM configuration](https://www.php.net/manual/en/install.fpm.configuration.php)
- [Linux IP sysctl documentation](https://docs.kernel.org/networking/ip-sysctl.html)
- [Netfilter conntrack sysctl documentation](https://docs.kernel.org/networking/nf_conntrack-sysctl.html)
- Next: [where to get a server](where-to-get-a-server.md). Back to the [servers overview](../servers.md).
