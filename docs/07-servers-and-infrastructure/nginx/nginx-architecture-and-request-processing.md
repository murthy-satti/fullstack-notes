# Nginx Architecture and Configuration

This lesson explains what happens inside Nginx between a TCP connection
arriving and a log line being written: the master and worker processes,
the event loop and the connection arithmetic that sizes them, how a
`server` block and then a `location` are chosen, the request phases, and
how configuration is inherited (and silently lost) between blocks. The
second half is the configuration language itself: variables, `map`,
`try_files`, `return` and `rewrite`, why `if` is dangerous, file layout,
reloads, testing, and JSON access logs.

Installing Nginx and running it under systemd in front of Node.js is
covered in
[running apps with systemd and nginx](../../08-devops-and-deployment/linux-server-operations/running-apps-with-systemd-and-nginx.md);
this lesson goes underneath that setup. Every configuration and every
"verified" table here was tested with nginx 1.31.10 (and `nginx -t` on
1.30.8).

## Why it matters

Most Nginx incidents are not bugs in Nginx but in a mental model. A new
domain shows another customer's site because no `server_name` matched
and the default server answered. A security header disappears from one
path because a `location` added a header of its own. A rate limit
"does nothing" because the location answers with `return`, which runs
before the limiter. A busy server logs `worker_connections are not
enough` because each proxied request uses two connections, not one.
Each of these follows from a rule you can learn in an afternoon, and
interviewers ask about exactly these rules.

## Real-world usage

- **nginx.org** states that "10,000 inactive HTTP keep-alive connections
  take about 2.5M memory" and describes the architecture as "one master
  and several worker processes; worker processes run under an
  unprivileged user" ([nginx.org](https://nginx.org/en/)).
- **Netcraft's November 2026 survey** found Nginx on 43.70% of
  web-facing computers, more than Apache (16.77%) and Microsoft (5.23%)
  combined
  ([Netcraft](https://www.netcraft.com/blog/november-2026-web-server-survey)).
- **Cloudflare** explained in
  [How we built Pingora](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)
  (September 2022) why it replaced Nginx in its CDN: "in NGINX each
  request can only be served by a single worker" and "the NGINX
  connection pool is per worker", so connection reuse to origins fell
  as workers were added. Pingora's shared pool raised one customer's
  reuse ratio from 87.1% to 99.92%. This is the per-worker design
  described below, seen at very large scale.
- **Ubuntu** ships Nginx 1.28.3 in 26.04 LTS and 1.30.4 in 26.10
  ([packages.ubuntu.com](https://packages.ubuntu.com/search?keywords=nginx&searchon=names&exact=1&suite=all&section=all)),
  so a server's behaviour depends on which defaults its version has.

**Popular tools and providers:** nginx.org packages, distribution
packages, the official `nginx` Docker image, NGINX Plus, freenginx,
Angie, OpenResty (Nginx with LuaJIT), njs for scripting, and the gixy
configuration analyser (a maintained fork; the original stopped in
2024).

## How it works

### Master, workers, and helpers

![Diagram: nginx.conf is read by the master process, which runs as root, checks and applies the configuration, opens listening sockets on ports 80 and 443, starts, replaces, and stops workers, and handles signals: HUP reload, USR1 reopen logs, USR2 binary upgrade, QUIT graceful stop; it starts four single-threaded worker processes running as www-data, one per core, each with up to worker_connections connections, plus a cache manager that trims the cache to max_size and a cache loader that indexes cache files at start; inside worker 2 the event loop calls epoll_wait to sleep until sockets are ready, gets the ready events, runs each handler briefly without waiting, and loops; connection 17 is reading request headers from a phone, connection 42 is waiting for TaskFlow API, and connection 99 is sending a 2 MB bundle with sendfile; one blocking call such as a disk read or a slow regex stalls every connection on that worker.](nginx-master-workers-event-loop.svg)

| Process | Runs as | Job |
|---|---|---|
| Master | root | Reads and validates configuration, binds ports 80 and 443, opens log files, starts and replaces workers, handles signals |
| Workers (default 1; `worker_processes auto` = one per core) | unprivileged (`user` directive) | Accept connections and do all request work |
| Cache manager | unprivileged | Removes cache files above `max_size` or older than `inactive` |
| Cache loader | unprivileged | Indexes existing cache files into shared memory after a start, then exits |

Workers share nothing except shared memory zones (`limit_req_zone`,
`proxy_cache_path keys_zone`, `upstream ... zone`). Anything kept in a
worker's own memory, such as the cache of idle upstream connections, is
per worker: that is the limitation Cloudflare described.

### The event loop

A worker is a single thread. It puts every socket in non-blocking mode
and asks the kernel which ones are ready (`epoll` on Linux, `kqueue` on
BSD and macOS). For each ready socket it runs a short handler: read
what has arrived, parse it, start the next step, write what fits into
the socket buffer, and return. A slow phone uploading a body, a
WebSocket idling, and a 2 MB file being sent are just three entries in
the loop's list; none of them holds the thread.

That design has one rule: **never block**. A blocking call stalls every
connection on that worker. The usual culprits are reading files that
are not in the page cache from a slow disk (the fix is `aio threads`,
which hands disk reads to a thread pool), heavy regular expressions on
every request, embedded Perl, and DNS lookups at startup (`proxy_pass`
to a hostname resolves it once when the configuration loads; use the
`resolver` directive with the `resolve` server parameter for names that
change).

Until 1.11.3 workers took turns accepting connections through
`accept_mutex`; it is now `off` by default because Linux's
`EPOLLEXCLUSIVE` flag, or `listen ... reuseport` (one listening socket
per worker, spread by the kernel), avoids waking every worker for each
new connection.

### Connection math

`worker_connections` (default 512) is the maximum number of
simultaneous connections **per worker, counting upstream connections
too**. Each connection is also a file descriptor, so the worker's
open-file limit must be at least that high, plus room for open files.

```text
Server: 4 vCPU, worker_processes auto (4), worker_connections 4096
Total connection slots:           4 x 4,096 = 16,384

TaskFlow at peak, measured:
  3,000 requests/s, average 80 ms from request to last byte
  Requests in flight (Little's law): 3,000 x 0.08 = 240
  Each proxied request holds 2 connections (client + upstream): 480
  Idle keep-alive browsers (keepalive_timeout 65s):            6,000
  Idle upstream keep-alive connections (32 per worker x 4):      128
  Total:                                                     ~6,610 of 16,384 (40%)

File descriptors per worker: 6,610 / 4 = ~1,650 now, 4,096 at the limit
  plus open files for static content -> worker_rlimit_nofile 8192
Memory for 6,000 idle plain-HTTP connections at nginx.org's figure
  (10,000 = ~2.5 MB): ~1.5 MB; TLS state and buffers add more
```

Three corrections to the naive "workers x connections = clients":
proxied requests count twice; HTTP/2 multiplexes up to
`http2_max_concurrent_streams` (default 128) requests on one connection,
so connections are fewer than requests; and idle keep-alive connections
occupy slots while doing nothing. When a worker runs out of slots it
logs `worker_connections are not enough` and drops new connections.
Raise `worker_connections`, and raise `worker_rlimit_nofile` with it,
because systemd's default soft limit of 1,024 open files applies to
Nginx and Nginx does not raise it by itself.

### How a server block is chosen

![Diagram: step 1 picks the server block: keep servers whose listen matches the address and port of this connection, then compare Host or SNI with server_name in this order: a, the exact name app.example.com; b, the longest leading wildcard *.example.com; c, the longest trailing wildcard www.example.*; d, the first regex match such as ~^api-.+\.example\.net$; with no match, the default_server for that port, or the first server listed for it. Step 2 picks the location: if an exact = location matches, use it and stop; otherwise find the longest matching prefix and remember it; if that prefix has the ^~ modifier, use it; otherwise try regex locations in file order and use the first match; if none matches, use the remembered prefix. Internal redirects from try_files, index, error_page, rewrite with last, and X-Accel-Redirect start step 2 again, at most 10 times, then 500.](nginx-server-and-location-selection.svg)

Nginx first keeps the server blocks whose `listen` matches the address
and port the connection arrived on, then compares the `Host` header with
`server_name`. Verified with six server blocks on one port:

```nginx
# /etc/nginx/conf.d/server-selection-demo.conf: six servers on one port
server { listen 80; server_name first.example.com; return 200 "S1\n"; }
server { listen 80 default_server; server_name _; return 200 "S0 default\n"; }
server { listen 80; server_name app.example.com; return 200 "S2 exact\n"; }
server { listen 80; server_name *.example.com; return 200 "S3 leading wildcard\n"; }
server { listen 80; server_name www.example.*; return 200 "S4 trailing wildcard\n"; }
server { listen 80; server_name ~^api-(?<region>[a-z]+)\.example\.net$; return 200 "S5 region=$region\n"; }
```

| `Host` sent | Answered by | Why |
|---|---|---|
| `app.example.com` | S2 | Exact names win first |
| `APP.Example.com` | S2 | Host names are compared case-insensitively |
| `x.example.com` | S3 | Leading wildcard |
| `www.example.com` | S3, not S4 | A leading wildcard beats a trailing one |
| `www.example.org` | S4 | Only the trailing wildcard matches |
| `api-eu.example.net` | S5, `region=eu` | Regex with a named capture |
| `unknown.test` | S0 | No match: the `default_server` |
| none (HTTP/1.1) | `400 Bad Request` | HTTP/1.1 requires `Host` |

`server_name _` is not special; `_` is simply a name nobody sends. What
makes S0 the fallback is `default_server`; without it, the first server
listed for that address and port is the default, which is how an
unrelated site ends up answering for a new domain. With TLS, the
certificate is chosen earlier, during the handshake, from the SNI name;
a client without SNI, or with an unknown name, gets the default
server's certificate. `ssl_reject_handshake on` in a catch-all server
refuses such handshakes instead of presenting a wrong certificate.

### How a location is chosen

Inside the server, Nginx normalizes the URI (decodes `%XX`, resolves
`.` and `..`, merges repeated slashes) and then applies the algorithm in
the right half of the diagram. Verified with this set of locations:

```nginx
# /etc/nginx/snippets/location-demo.conf: which location wins?
location = / { return 200 "A exact =/\n"; }
location / { return 200 "B prefix /\n"; }
location /api/ { return 200 "C prefix /api/\n"; }
location /api/v2/ { return 200 "D prefix /api/v2/\n"; }
location ^~ /assets/ { return 200 "E ^~ /assets/\n"; }
location ~* \.(png|jpg|css|js)$ { return 200 "F regex extension\n"; }
location ~ ^/api/v[0-9]+/admin { return 200 "G regex admin\n"; }
location /user/ { proxy_pass http://127.0.0.1:3001; }
```

| Request URI | Location | Why |
|---|---|---|
| `/` | A | Exact match stops the search |
| `/index.html` | B | Only `/` is a matching prefix; no regex matches |
| `/api/tasks` | C | Longest prefix, no regex matches |
| `/api/v2/tasks` | D | `/api/v2/` is longer than `/api/` |
| `/api/v2/admin/users` | G | Longest prefix D is remembered, but a regex matches, and regexes win |
| `/assets/app.js` | E | `^~` on the longest prefix skips the regexes, so F never sees it |
| `/img/logo.png` | F | `~*` is case-insensitive |
| `/API/x.JS` | F | Prefix `/api/` does not match uppercase; the regex does |
| `/api/../assets/x.png` | E | Normalized to `/assets/x.png` first |
| `/api//v2/a` | D | Slashes merged (`merge_slashes on`) |
| `/user` | `301` to `/user/` | A prefix ending in `/` with `proxy_pass` redirects the bare path |

Two consequences matter in practice. Order of prefix locations is
irrelevant, but order of regex locations is everything. And a regex
such as F can steal requests from a prefix location, so give static
trees like `/assets/` the `^~` modifier. Named locations (`location
@fallback`) are reachable only by internal redirect, and mainline
1.31.5 added predicate locations (`location $variable`), checked after
regexes and matched when the variable is non-empty and not `0`.

### Request phases

After the location is chosen, the request passes through fixed phases.
Which phase a directive belongs to decides what runs first, regardless
of the order you write directives in.

| Phase | Typical directives and modules |
|---|---|
| POST_READ | `real_ip_header` (realip): replace the client address first |
| SERVER_REWRITE | `rewrite`, `return`, `set`, `if` at server level |
| FIND_CONFIG | Location selection (no handlers) |
| REWRITE | `rewrite`, `return`, `set`, `if` inside the location |
| POST_REWRITE | Restart the location search if the URI changed |
| PREACCESS | `limit_req`, `limit_conn` |
| ACCESS | `allow`/`deny`, `auth_basic`, `auth_request` (combined with `satisfy`) |
| POST_ACCESS | Applies `satisfy any` |
| PRECONTENT | `try_files`, `mirror` |
| CONTENT | `proxy_pass`, `fastcgi_pass`, static files, `index`, `autoindex` |
| LOG | `access_log` |

A verified surprise follows from the table: `return` runs in the
REWRITE phase, before PREACCESS, so `limit_req` in a location that only
does `return 200` never limits anything. Thirty simultaneous requests
to `location /x/ { limit_req zone=rl; return 200; }` all got 200; the
same limit in front of a file returned one 200 and twenty-nine 503s.
`allow` and `deny` are likewise skipped by a `return` in the same
location.

### Contexts and inheritance

Configuration is a tree of contexts: main, `events`, `http`, `server`,
`location` (which can nest), plus `upstream`, `if`, and `limit_except`,
and separate `stream` and `mail` trees. A directive set at an outer
level is inherited by inner levels unless an inner level sets it
again.

Directives that may appear several times (`add_header`,
`proxy_set_header`, `limit_req`, `access_log`, `error_page`) follow a
sharper rule: an inner level that sets **any** of them replaces the
whole inherited list.

![Diagram: a server block sets add_header Strict-Transport-Security and add_header X-Frame-Options DENY; location /api/ sets no add_header, so its responses carry both; location /assets/ sets add_header Cache-Control public, max-age=31536000, so its responses carry only Cache-Control and lose HSTS and X-Frame-Options because that level replaced the inherited list; location / sets add_header_inherit merge, available since 1.29.3, and add_header Cache-Control no-cache, so its responses carry all three; the same rule applies to proxy_set_header, limit_req, access_log, error_page, and other repeatable directives.](nginx-add-header-inheritance.svg)

Verified on 1.31.10: a location with its own `add_header Cache-Control`
lost the server's `X-Frame-Options`; adding `add_header_inherit merge;`
(new in 1.29.3, so available in the 1.30 stable branch) kept both. On
older versions, put shared headers in a snippet and `include` it in
every location that adds headers. `proxy_set_header` has no merge
switch, so the snippet is the only fix there. Remember also that
`add_header` applies only to 200, 201, 204, 206, 301, 302, 303, 304,
307, and 308 responses unless you add `always`.

### Variables and map

Variables are computed lazily, per request, when something reads them.
The ones people confuse:

| Variable | Value |
|---|---|
| `$host` | Host name from the request line, else the `Host` header without its port, else the matching server's name |
| `$http_host` | The raw `Host` header, including any port; empty if absent |
| `$server_name` | The primary `server_name` of the block that matched |
| `$request_uri` | The original URI with arguments, never changed by rewrites |
| `$uri` | The current normalized URI without arguments; changes with rewrites and `try_files` |
| `$args`, `$arg_page` | The query string, and one argument |
| `$remote_addr`, `$binary_remote_addr` | Client address as text, and as 4 or 16 bytes (for limit keys) |
| `$request_id` | A unique ID per request: 16 random bytes as 32 hex characters |

`map` (http context) turns one value into another through a lookup
table, evaluated only when the result is used. It supports exact
values, `~` and `~*` regular expressions, a `default`, the `hostnames`
parameter for wildcard host keys, and `volatile` to disable caching of
the result within a request. `geo` does the same for client IP ranges.
Prefer `map` over `if`: it is declarative, testable, and cannot create
hidden locations.

### try_files, return, and rewrite

- **`try_files $uri $uri/ /index.html;`** checks the files in order
  (relative to `root` or `alias`; a trailing `/` checks a directory) and
  serves the first that exists in the current location. The last
  parameter is a fallback URI (an internal redirect, which restarts
  location selection) or a status such as `=404`.
- **`return`** stops processing and sends a status, a body, or a
  redirect: `return 301 https://$host$request_uri;`. The non-standard
  `return 444` closes the connection without a response, useful for
  scanners hitting the default server.
- **`rewrite regex replacement flag`** changes the URI. `last` restarts
  location selection with the new URI, `break` stays in the current
  location, `redirect` (302) and `permanent` (301) answer the client. A
  rewrite loop stops after 10 cycles with a 500 error.

For a plain redirect, `return` is clearer and faster than `rewrite`,
because it needs no regular expression.

### Why "if is evil"

`if` belongs to the rewrite module. Inside a `location` it creates a
nested, anonymous location, and when the condition is true the request
is handled with that nested configuration, which inherits from the
parent but takes only rewrite-module directives at face value. Content
and header directives inside it, or `try_files` next to it, behave in
ways that surprise everyone, and the result changes with the order of
unrelated directives. Two uses are always safe: `return ...;` and
`rewrite ... last;` inside the `if`. Everything else belongs in `map`
(compute a value, then use it), in separate locations, or at server
level with `set`.

### File layout and includes

| Packaging | Layout |
|---|---|
| Debian and Ubuntu | `nginx.conf` includes `modules-enabled/*.conf`, `conf.d/*.conf`, and `sites-enabled/*` (symlinks to `sites-available/`); reusable fragments in `snippets/` |
| nginx.org packages | `nginx.conf` includes `conf.d/*.conf`; one `default.conf` |
| Official Docker image | Files in `/etc/nginx/templates/*.template` are passed through `envsubst` into `/etc/nginx/conf.d/` at start, so `${NGINX_PORT}` can come from the environment |

`include` accepts globs and expands them in alphabetical order, which
matters for the default server: name the catch-all `00-default.conf` or
mark it `default_server`.

### Reload, restart, and upgrades

| Signal (`nginx -s`) | Effect |
|---|---|
| `HUP` (`reload`) | Master re-reads the configuration; if it is valid and logs and sockets open, new workers start and old ones finish their requests; otherwise the old configuration keeps running |
| `QUIT` (`quit`) | Graceful shutdown |
| `TERM`, `INT` (`stop`) | Fast shutdown, connections dropped |
| `USR1` (`reopen`) | Reopen log files after rotation |
| `USR2` | Start a new binary next to the old one (live upgrade); `WINCH` then retires the old workers |

During a reload the old workers ("worker process is shutting down" in
`ps`) live until their last connection ends. WebSockets and long
downloads can keep them for hours, doubling memory after several
reloads; `worker_shutdown_timeout 30s` caps that wait. Mainline 1.31.5
also added a control REST API (`nginx -l unix:/run/nginx-control.sock`,
in builds with `--with-control-api`) that lists processes, dumps the
loaded configuration, and triggers reloads; keep it on a Unix socket,
never on a public port.

### Testing, debugging, and logs

- `nginx -t` parses everything and opens the files it references
  (certificates, logs); `nginx -T` also prints the full effective
  configuration with every include, the fastest way to answer "what is
  actually loaded?"; `nginx -V` lists the compiled modules.
- `error_log ... debug` needs a debug build (nginx.org packages include
  an `nginx-debug` binary); `debug_connection 203.0.113.7;` in `events`
  limits debug logging to one client.
- `log_format name escape=json` makes variable values safe inside JSON.
  The timing variables tell where time went: `$request_time` (first
  byte read to last byte sent), `$upstream_connect_time`,
  `$upstream_header_time`, and `$upstream_response_time` (comma-separated
  when retries happened). Structured error logs (`error_log ... json`,
  1.29.8) are an NGINX Plus feature.

## When to use and when not to use

| You need | Use | Avoid |
|---|---|---|
| One exact path, hit often | `location = /healthz` | A regex |
| A static tree that regexes must not touch | `location ^~ /assets/` | A plain prefix next to extension regexes |
| Routing by file extension or pattern | Regex locations, most specific first | Many overlapping regexes |
| Different sites or apps | Separate `server` blocks by name | `if ($host = ...)` |
| A value that depends on a header, cookie, or IP | `map` or `geo` | Chains of `if` |
| A redirect | `return 301 ...` | `rewrite ... permanent` without a pattern |
| Logic beyond lookups (signatures, JSON bodies) | njs, or the app | Huge `if` and `map` stacks |
| Backends that change many times a day | `resolve` on upstream servers, or Traefik, Envoy, NGINX Plus | A reload per change at high frequency |

## Practical examples

### A production main configuration

```nginx
# /etc/nginx/nginx.conf: processes, connection limits, JSON access logs, includes
user www-data;
worker_processes auto;
worker_rlimit_nofile 16384;            # at least 2 x worker_connections
worker_shutdown_timeout 30s;           # old workers may not outlive a reload by more
pid /run/nginx.pid;
error_log /var/log/nginx/error.log warn;
include /etc/nginx/modules-enabled/*.conf;

events {
    worker_connections 4096;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;
    server_tokens off;
    keepalive_timeout 65s;

    log_format json_combined escape=json
        '{"time":"$time_iso8601","request_id":"$request_id",'
        '"remote_addr":"$remote_addr","host":"$host",'
        '"method":"$request_method","uri":"$request_uri","status":$status,'
        '"bytes":$body_bytes_sent,"request_time":$request_time,'
        '"upstream":"$upstream_addr","upstream_status":"$upstream_status",'
        '"upstream_time":"$upstream_response_time",'
        '"cache":"$upstream_cache_status","ua":"$http_user_agent"}';

    # Do not log load balancer health checks
    map $request_uri $loggable {
        /healthz 0;
        default  1;
    }
    access_log /var/log/nginx/access.json json_combined buffer=64k flush=5s if=$loggable;

    include /etc/nginx/conf.d/*.conf;
    include /etc/nginx/sites-enabled/*;
}
```

- Numbers (`$status`, `$request_time`) are unquoted, so JSON tools see
  numbers; `$upstream_response_time` is quoted because it can be
  `0.012, 0.004` after a retry, or `-`.
- `buffer=64k flush=5s` batches log writes; `if=$loggable` skips lines
  whose value is `0` or empty.

### Catch-all default servers

```nginx
# /etc/nginx/conf.d/00-default.conf: unknown host names get nothing useful
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    server_name _;
    return 444;                      # close the connection, send no response
}

server {
    listen 443 ssl default_server;
    listen [::]:443 ssl default_server;
    server_name _;
    ssl_reject_handshake on;         # unknown SNI names fail the TLS handshake
}
```

Scanners that connect by IP address or with random names no longer see
TaskFlow's certificate or pages, and a forgotten `server_name` on a new
site fails loudly instead of serving the wrong site.

### Decisions with map and geo instead of if

```nginx
# /etc/nginx/conf.d/taskflow-api.conf: CORS allow list and an office-only maintenance bypass
map $http_origin $cors_origin {
    default "";
    "https://app.example.com" $http_origin;
    "~^https://[a-z0-9-]+\.preview\.example\.com$" $http_origin;
}

geo $from_office {
    default 0;
    198.51.100.0/24 1;
}

upstream taskflow_api {
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}

server {
    listen 80;
    server_name api.example.com;

    # Maintenance switch: touch /srv/taskflow/maintenance.on; the office still gets through
    set $maintenance 0;
    if (-f /srv/taskflow/maintenance.on) { set $maintenance 1; }
    if ($from_office) { set $maintenance 0; }
    if ($maintenance) { return 503; }

    # An empty value means the header is not sent at all
    add_header Access-Control-Allow-Origin $cors_origin always;
    add_header Vary Origin always;

    location / {
        if ($request_method = OPTIONS) { return 204; }
        proxy_pass http://taskflow_api;
        proxy_set_header Host $host;
        proxy_set_header X-Request-Id $request_id;
    }
}
```

The server-level `if` blocks use only `set` and `return`, the safe
subset; the CORS decision is a lookup, so only listed origins (including
preview deploys) are echoed back. Real CORS preflights also need
`Access-Control-Allow-Methods` and `-Headers`; whether the app or Nginx
sends them is a design choice, but not both.

### Inspect and debug a running configuration

```bash
# Test, then see exactly what is loaded (every include expanded)
sudo nginx -t
sudo nginx -T 2>/dev/null | grep -nE '^\s*(listen|server_name|location)\b'

# Which modules were compiled in?
nginx -V 2>&1 | tr ' ' '\n' | grep -E '^--with'

# Ask for one site by name without touching DNS
curl -s -o /dev/null -w '%{http_code}\n' -H 'Host: app.example.com' http://127.0.0.1/
curl -sv --resolve api.example.com:443:127.0.0.1 https://api.example.com/healthz -o /dev/null

# Server errors from the JSON access log, newest last
jq -r 'select(.status >= 500) | [.time, .status, .uri, .upstream, .upstream_time] | @tsv' \
    /var/log/nginx/access.json | tail -n 20

# Old workers still alive after a reload?
ps -o pid,etime,cmd -C nginx
```

## Best practices

- Set `worker_processes auto`, size `worker_connections` with the
  connection math above, and set `worker_rlimit_nofile` to at least
  twice that.
- Give every listening port an explicit `default_server` that returns
  `444` or rejects the TLS handshake.
- Use `=` for hot exact paths, `^~` for static trees, and keep regex
  locations few and ordered from most to least specific.
- Put repeated headers in snippets, or use `add_header_inherit merge` on
  1.29.3 and later; always add `always` to security headers.
- Replace `if` with `map`, `geo`, separate locations, or server-level
  `set` and `return`.
- Run `nginx -t` before every reload and in CI; use `nginx -T` when
  debugging.
- Log JSON with `$request_id` and the upstream timing variables, and
  pass the same ID to the app with `proxy_set_header X-Request-Id`.
- Pin and record the Nginx version; read the CHANGES file before
  upgrades, because defaults do change.

## In production

- **A new domain shows another site.**
  *Detect:* `curl -H 'Host: new.example.com'` returns the wrong page;
  `nginx -T` shows no `server_name` for it. *Cause:* the request fell to
  the default server, which was simply the first block loaded. *Fix:*
  add the server block, and make the default an explicit catch-all.
- **"worker_connections are not enough" in the error log.**
  *Detect:* the alert appears with 5xx errors or resets at peak.
  *Cause:* slots counted for clients only, but every proxied request
  also holds an upstream connection, and idle keep-alives use slots.
  *Fix:* raise `worker_connections` and `worker_rlimit_nofile` together;
  shorten `keepalive_timeout` if idle connections dominate.
- **"Too many open files" (error 24).**
  *Detect:* `accept4() failed (24: Too many open files)` in the error
  log. *Cause:* the soft open-file limit (1,024 under systemd) is below
  `worker_connections`. *Fix:* `worker_rlimit_nofile`, or
  `LimitNOFILE=` in a systemd drop-in.
- **A security header is missing on some paths.**
  *Detect:* `curl -sI` shows HSTS on `/` but not on `/assets/`.
  *Cause:* that location defines its own `add_header`. *Fix:* include
  a shared header snippet, or `add_header_inherit merge;`.
- **Memory grows after every deploy.**
  *Detect:* `ps` lists several "worker process is shutting down" lines
  hours after reloads. *Cause:* WebSockets or long downloads keep old
  workers alive. *Fix:* set `worker_shutdown_timeout`, and have clients
  reconnect cleanly.
- **500 with "rewrite or internal redirection cycle".**
  *Detect:* the error log names the URI. *Cause:* a `try_files` fallback
  or `rewrite ... last` leads back to the same location, 10 times.
  *Fix:* make the fallback a file that exists, a named location, or
  `=404`.

## Important terminology

- **Master process:** The root-owned supervisor that reads configuration
  and manages workers.
- **Worker process:** A single-threaded event loop that handles
  connections.
- **Event loop:** Waiting for ready sockets (`epoll`) and running short,
  non-blocking handlers.
- **worker_connections:** Per-worker limit on all simultaneous
  connections, upstream ones included.
- **Virtual server:** A `server` block, chosen by listen address and
  `server_name`.
- **Default server:** The block that answers when no name matches.
- **Location:** A block chosen by URI: exact, prefix, `^~` prefix,
  regex, named, or predicate.
- **Internal redirect:** A URI change inside Nginx that restarts location
  selection.
- **Phase:** A fixed stage of request processing to which module
  handlers attach.
- **Context:** A level of the configuration tree (main, http, server,
  location, and others).
- **Graceful reload:** New workers with new configuration while old
  workers finish their requests.

## Common mistakes and misconceptions

- Believing prefix locations match in file order.
- Forgetting that a regex location can override a longer prefix without
  `^~`.
- Adding one `add_header` or `proxy_set_header` to a location and
  assuming the parent's values still apply.
- Expecting `limit_req` or `deny` to act on a location that only does
  `return`.
- Using `if` inside a location for anything but `return` and
  `rewrite ... last` (at server level, `set` is fine too).
- Treating `server_name _` as a wildcard.
- Sizing `worker_connections` as if each request used one connection.
- Restarting Nginx where a reload would keep connections alive.
- Reading `nginx -t` success as proof that the routing is right; it
  checks syntax and files, not logic.

## Revision questions

1. Describe what the master process and the workers each do, and why
   one blocking call hurts a whole worker.
2. A server has 8 workers and `worker_connections 2048`, proxies every
   request, and handles 4,000 requests per second at 50 ms each, with
   10,000 idle keep-alive clients. Is it big enough? (In flight:
   4,000 x 0.05 = 200 requests, 400 connections; plus 10,000 idle; about
   10,400 of 16,384 slots, so yes, with roughly 35% headroom, and each
   worker needs about 2,048 file descriptors at its limit.)
3. Which server block answers `www.example.com` if both
   `*.example.com` and `www.example.*` exist, and why?
4. In what order are `=`, `^~`, regex, and plain prefix locations
   considered? Which wins for `/api/v2/admin` in the example above?
5. Why does `limit_req` not limit a location that only uses `return`?
6. A location adds `add_header Cache-Control`. Which other headers
   disappear, and what are two ways to keep them?
7. What happens during `nginx -s reload` if the new configuration
   references a missing certificate file?
8. Why is `map` preferred over `if`, and which uses of `if` are safe?

## Further learning

- [nginx: How nginx processes a request](https://nginx.org/en/docs/http/request_processing.html)
- [nginx: Server names](https://nginx.org/en/docs/http/server_names.html)
- [nginx: ngx_http_core_module (location, listen, try_files)](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [nginx: Controlling nginx (signals, reload, upgrade)](https://nginx.org/en/docs/control.html)
- [nginx development guide: phases](https://nginx.org/en/docs/dev/development_guide.html)
- [nginx: ngx_http_log_module](https://nginx.org/en/docs/http/ngx_http_log_module.html)
- [The Architecture of Open Source Applications: nginx](http://www.aosabook.org/en/nginx.html)
- Next: [static files, compression, http/2 and http/3](static-files-compression-and-http2-http3.md). Back to the [Nginx overview](../nginx.md).
