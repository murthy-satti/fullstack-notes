# Static Files, Compression, HTTP/2 and HTTP/3

Serving files is the job Nginx was built for, and it is still where it
beats an application server by the widest margin. This lesson follows a
request for TaskFlow Web's JavaScript bundle from disk to the browser:
how `root`, `alias`, and `try_files` turn a URI into a path, how
`sendfile` moves the file without copying it through Nginx, which cache
headers each file type needs, how gzip, Brotli, and zstd compare (with
measured numbers), and what HTTP/2 and HTTP/3 change on the wire.

The deployment side of static sites (content hashes, upload order, CDN
invalidation, preview deploys) is covered in
[deploying frontends and static sites](../../08-devops-and-deployment/deployment-strategies/deploying-frontends-and-static-sites.md),
and the caching rules themselves in
[HTTP and CDN caching](../../05-application-architecture/caching/http-and-cdn-caching.md).
This lesson is about what Nginx does with those files.

## Why it matters

A Vite build of TaskFlow Web is one HTML file and a few hundred
kilobytes of JavaScript and CSS. Served badly, every page view
downloads it all again, uncompressed, over a fresh connection.
Served well, the bundle travels once per release at a third of its size
and is then read from the browser cache for a year, while `index.html`
costs a tiny revalidation. The difference shows up in Core Web Vitals,
in egress bills, and in how many requests one small server can handle.
The settings are few, but several defaults work against you:
`sendfile` and `gzip` are off, `gzip_types` covers only HTML, and
HTTP/2 is off until you set `http2 on` (in `http` or per `server`).

## Real-world usage

- **Vite** writes hashed files to `dist/assets/` and its
  [static deploy guide](https://vite.dev/guide/static-deploy) assumes a
  server or CDN that serves them, which is the setup below.
- **Brotli support in Nginx is a third-party module.** Google's
  [ngx_brotli](https://github.com/google/ngx_brotli) provides
  `brotli` and `brotli_static`; Ubuntu 26.04 packages it as
  `libnginx-mod-http-brotli-filter` and `-static` in universe
  ([packages.ubuntu.com](https://packages.ubuntu.com/search?keywords=libnginx-mod-http-brotli&searchon=names&suite=all&section=all)),
  while nginx.org's own module packages do not include it.
- **Browsers:** Brotli is supported by Chrome 50+, Firefox 44+, and
  Safari 11+; zstd content encoding by Chrome 123+, Firefox 126+, and
  Safari on macOS and iOS 26.3+
  ([caniuse: zstd](https://caniuse.com/zstd)).
- **HTTP/3 in Nginx** has existed since 1.25.0 and is still described
  as "experimental support" in the
  [ngx_http_v3_module](https://nginx.org/en/docs/http/ngx_http_v3_module.html)
  documentation, which also notes that "the module cannot be built on
  the Win32 platform"; nginx.org's Linux packages include it. Several
  2026 security releases fixed HTTP/3 bugs, so keep it patched if you
  enable it.

**Popular tools and providers:** Nginx (`gzip`, `gzip_static`,
`http2`, `http3`), ngx_brotli, Caddy, CDNs that compress and speak
HTTP/3 at the edge (Cloudflare, CloudFront, Fastly, Bunny), object
storage behind a CDN (S3, Cloudflare R2), and static hosts such as
Netlify, Vercel, and Cloudflare Pages.

## How it works

### From URI to file path: root, alias, and try_files

| Directive | Path for `/assets/app.js` in `location /assets/` | Rule |
|---|---|---|
| `root /srv/taskflow-web/current;` | `/srv/taskflow-web/current/assets/app.js` | Appends the **whole** URI to the root |
| `alias /srv/taskflow-web/current/assets/;` | `/srv/taskflow-web/current/assets/app.js` | Replaces the **matched location prefix** |

Use `root` whenever the URI maps directly onto the directory tree, and
`alias` only when it does not. `alias` has a classic trap, verified on
1.31.10:

```nginx
# /etc/nginx/snippets/alias-trap.conf: an off-by-slash path traversal
location /files {                 # no trailing slash on the location...
    alias /srv/data/files/;       # ...but one on the alias
}
```

A request for `/files../secret.txt` matches the prefix `/files`, the
prefix is replaced, and Nginx opens `/srv/data/files/../secret.txt`,
which is `/srv/data/secret.txt`: it returned the secret with status 200.
With `location /files/` (matching slashes on both) the same request
returned 404. Keep the trailing slashes consistent, or use `root`.

`try_files $uri $uri/ /index.html;` is the single-page-app fallback:
serve the file if it exists, then a directory index, otherwise hand the
route to React. For `/assets/`, use `try_files $uri =404;` so a missing
chunk is a real 404 and not HTML with a 200, which the browser would
try to execute.

### Cache headers per file type

| Files | Header Nginx should send | Why |
|---|---|---|
| `/assets/*-<hash>.js`, `.css`, fonts | `Cache-Control: public, max-age=31536000, immutable` | The name changes with the content |
| `index.html` and SPA routes | `Cache-Control: no-cache` | Revalidate every time; a `304` is tiny |
| `favicon.ico`, `robots.txt`, `manifest.webmanifest` | `Cache-Control: public, max-age=3600` | Unhashed, may change |
| `sw.js` | `Cache-Control: no-cache` | Service worker updates must be seen |

Nginx adds an `ETag` (from the file's modification time and size) and
`Last-Modified` to every static response (`etag on` by default), and
answers `If-None-Match` or `If-Modified-Since` with `304 Not Modified`.
When Nginx compresses a response on the fly, it weakens the ETag to
`W/"..."`, because the bytes on the wire differ from the file.

Atomic deploys with a symlink (`/srv/taskflow-web/current` pointing at
`releases/<id>`) work with `root`, because Nginx resolves the path on
each request. Two caveats: `open_file_cache` can keep serving files
from the old release until `open_file_cache_valid` (60 seconds by
default) expires, and FastCGI apps need `$realpath_root` instead of
`$document_root` to see the new target.

### From disk to socket: sendfile, tcp_nopush, open_file_cache

![Diagram: with sendfile off, data goes from disk to the kernel page cache, is copied by read into an nginx buffer of output_buffers 2 32k in user space, and copied by write back into the kernel socket buffer before the network card sends it: 2 system calls and 2 CPU copies per 32 KB chunk; with sendfile on, data goes from disk to the page cache and the kernel moves it with sendfile straight to the socket buffer and the network card: one call per chunk of up to 2 MB and no user-space copy; on-the-fly gzip and TLS without kernel TLS force the first path because nginx must read the bytes to change them, while gzip_static, brotli_static, and kernel TLS with OpenSSL 3 SSL_sendfile keep the second.](nginx-sendfile-zero-copy.svg)

- **`sendfile on`** (default off) lets the kernel move pages from the
  page cache to the socket. Each call is capped by `sendfile_max_chunk`
  (2 MB by default since 1.21.4) so one fast client cannot monopolize a
  worker. With HTTPS, sendfile needs kernel TLS: OpenSSL 3.0 or later
  built with kTLS support, a Linux kernel with the `tls` module, and
  `ssl_conf_command Options KTLS;`; otherwise Nginx reads the file to
  encrypt it.
- **`tcp_nopush on`** (`TCP_CORK` on Linux, only with sendfile) holds
  back partial packets so the response header and the start of the
  file leave in full packets. **`tcp_nodelay on`** (the default) then
  sends the final small packet without delay on keep-alive connections.
- **`open_file_cache max=10000 inactive=30s;`** caches open file
  descriptors, sizes, modification times, and "file not found" results
  (with `open_file_cache_errors on`), saving `open()` and `stat()` calls
  on hot files. It does not cache file contents; the kernel's page
  cache does that.
- **Large files on slow disks**: a read that misses the page cache
  blocks the worker. `aio threads;` moves such reads to a thread pool;
  `directio 4m;` bypasses the page cache for files above 4 MB, such as
  video, that would otherwise evict hot assets.

### Compression: what it costs and saves

Compression trades CPU per response for bytes on the wire. Measured with
Node.js zlib on one core of a developer laptop, on two real-world-shaped
files: a 116,062-byte JSON response with 500 tasks (repetitive, like
most API JSON) and a 114,081-byte minified, content-hashed JavaScript
bundle (an MkDocs Material theme bundle):

| Encoder and level | JSON size | JSON speed | Bundle size | Bundle speed |
|---|---|---|---|---|
| gzip 1 (Nginx default level) | 10,731 B (9.2%) | 413 MB/s | 39,784 B (34.9%) | 109 MB/s |
| gzip 5 | 9,476 B (8.2%) | 255 MB/s | 35,199 B (30.9%) | 60 MB/s |
| gzip 6 | 8,825 B (7.6%) | 216 MB/s | 34,994 B (30.7%) | 47 MB/s |
| gzip 9 | 7,730 B (6.7%) | 110 MB/s | 34,906 B (30.6%) | 30 MB/s |
| Brotli 4 | 8,399 B (7.2%) | 175 MB/s | 35,959 B (31.5%) | 36 MB/s |
| Brotli 6 (ngx_brotli default) | 6,194 B (5.3%) | 75 MB/s | 33,650 B (29.5%) | 16 MB/s |
| Brotli 11 | 5,036 B (4.3%) | about 1 MB/s | 31,339 B (27.5%) | about 1 MB/s |

What the numbers say:

- Going from gzip 5 to 9 on the minified bundle saves 0.3% of its size
  and costs half the speed; for on-the-fly compression, levels 4 to 6
  are the sweet spot.
- Brotli 11 is the smallest by far but about 100 times slower than
  gzip 6: use it only at build time, never per request.
- **Worked example.** TaskFlow API returns the 116 KB task list 500
  times a second. At gzip 6 that is 116 KB / 216 MB/s = 0.54 ms of CPU
  per response, or 0.27 CPU-seconds per second: about a quarter of one
  core. It saves (116,062 - 8,825) x 500 = 53.6 MB/s, about 430 Mbit/s
  of egress. At gzip 1 the CPU cost halves and the response grows by
  1.9 KB. Measure on your own hardware before choosing.

The Nginx side:

- **`gzip on`** compresses on the fly. Defaults to know:
  `gzip_comp_level 1`, `gzip_types text/html` only (JSON, JS, and CSS
  stay uncompressed until you list `application/json`,
  `application/javascript`, and `text/css`), `gzip_min_length 20`
  (raise it to about 1,000 bytes), `gzip_proxied off` (no compression
  for requests that arrived through another proxy with a `Via` header,
  as some CDNs send), and `gzip_vary off` (turn it on so caches store
  separate copies per `Accept-Encoding`).
- **`gzip_static on`** serves `app.js.gz` when it exists and the client
  accepts gzip, with `sendfile` and a real `Content-Length`. Verified:
  the bundle went out as 34,906 bytes with `Content-Encoding: gzip`
  and its own ETag, while the same JSON compressed on the fly at level
  5 went out chunked, 9,506 bytes, with a weak ETag.
- **Brotli** needs ngx_brotli: `brotli`, `brotli_comp_level` (default
  6), `brotli_types`, and `brotli_static` for `.br` files. A dynamic
  module must be built from the same Nginx version as the binary that
  loads it. If that binary was built with `--with-compat` (`nginx -V`
  shows it), `./configure --with-compat --add-dynamic-module=...` is
  enough; otherwise the `./configure` arguments must match exactly, or
  Nginx refuses to load the module.
- **zstd** has only third-party modules for Nginx (the best-known one
  last tagged a release in 2023); most teams get zstd from their CDN
  instead.
- **BREACH:** compressing HTTPS responses that contain both a secret
  (such as a CSRF token) and attacker-controlled input can leak the
  secret through response sizes. Static files are safe; for such pages,
  mask tokens per response or do not compress them.

### HTTP/2

`http2 on;` (1.25.1 and later; the old `listen ... http2` parameter is
deprecated) enables HTTP/2, negotiated through TLS ALPN. One connection
carries many concurrent streams (`http2_max_concurrent_streams`, default
128), headers are compressed with HPACK, and responses are interleaved
in frames, so the six-connections-per-host workaround of HTTP/1.1 and
domain sharding become unnecessary. Things that changed:

- **Server push was removed in 1.25.1.** Use `103 Early Hints` instead:
  since 1.29.0, `early_hints` passes 103 responses from the backend to
  clients, so the browser can start fetching CSS while the app is still
  rendering.
- **Rapid reset (CVE-2023-44487).** Clients opening and cancelling
  streams in a loop could exhaust servers; 1.25.3 improved detection of
  misbehaving clients, and `keepalive_requests` (default 1,000) caps
  requests per connection.
- **Prioritization** follows RFC 9218 since mainline 1.31.7.
- **To backends**, `proxy_http_version 2` (1.29.4) speaks HTTP/2 to an
  upstream; see [proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md).

### HTTP/3 and QUIC

![Diagram: a timeline in round trips of 60 ms each; HTTP/1.1 or HTTP/2 over TCP and TLS 1.3 spends one round trip on the TCP handshake, one on the TLS 1.3 handshake, and one on the request and response, so the response arrives at 3 RTT, 180 ms; HTTP/3 over QUIC on a first visit spends one round trip on the combined QUIC and TLS handshake and one on the request, so the response arrives at 2 RTT; with 0-RTT resumption the request travels with the handshake and the response arrives at 1 RTT, but such data is replayable, so only GET-style requests should use it; below, HTTP/1.1 sends one request at a time per connection and browsers open about 6 per host, HTTP/2 multiplexes many streams over one TCP connection so one lost packet stalls every stream, and HTTP/3 runs independent streams over QUIC on UDP so a lost packet stalls only its own stream.](nginx-http-versions-handshakes.svg)

HTTP/3 runs HTTP over QUIC, a transport on UDP with TLS 1.3 built in.
It saves a round trip on every new connection (more on high-latency
mobile networks), avoids TCP head-of-line blocking, and lets a phone
switch from Wi-Fi to mobile data without reconnecting (connection
migration, which needs `quic_bpf on` on Linux 5.7+ when there are
several workers). Browsers learn that a site speaks HTTP/3 from the
`Alt-Svc` header on an HTTPS response and switch on a later request.

What Nginx needs:

- A build with `--with-http_v3_module` (nginx.org Linux packages have
  it) and OpenSSL 3.5.1 or later for full support including 0-RTT; with
  older OpenSSL a compatibility layer works without early data.
- `listen 443 quic reuseport;` next to `listen 443 ssl;` on the same
  port (`reuseport` only once per address and port across all servers),
  `http3 on` (the default once a `quic` listener exists), and
  `add_header Alt-Svc 'h3=":443"; ma=86400';`.
- **UDP 443 open** in the cloud firewall and on the host. A TCP-only
  rule is the most common reason HTTP/3 "does nothing".
- Optional: `quic_retry on` (address validation against spoofed
  sources), `quic_gso on` (batched sending on Linux), `quic_bpf on`
  (main context, Linux 5.7+; since 1.31.7 it also keeps QUIC connections
  alive across reloads), and `ssl_early_data on` for 0-RTT, which is
  replayable: pass `$ssl_early_data` to the app and reject unsafe
  methods with `425 Too Early`.

TLS itself (protocols, ciphers, OCSP, certificates, HSTS) is covered in
[TLS termination and troubleshooting](../../08-devops-and-deployment/ssl-certificates/tls-termination-and-troubleshooting.md).
For certificates, Nginx now has an official ACME module
(`ngx_http_acme_module`, package `nginx-module-acme`): an `acme_issuer`
block names the CA directory, contact, and state path, and
`acme_certificate` in a server issues and renews its certificate
without certbot. Angie and Caddy have the same feature built in.

## When to use and when not to use

| Situation | Serve static files from | Why |
|---|---|---|
| One VM that already runs Nginx for the API | Nginx, with long cache headers | No extra moving parts; `sendfile` and caching make it cheap |
| A global audience | A CDN in front of Nginx or object storage | Distance dominates latency; edges cache the hashed assets |
| A frontend with no backend on the same host | Netlify, Vercel, Cloudflare Pages, or S3 + CloudFront | Atomic deploys and previews built in |
| Large downloads or video | Object storage + CDN, or Nginx with `aio threads` and `directio` | Keeps big files from evicting hot ones |

| Decision | Choose | Avoid |
|---|---|---|
| Compressing hashed assets | Precompress at build (`gzip_static`, `brotli_static`) | Brotli 11 per request |
| Compressing API JSON | `gzip` level 4 to 6, `gzip_min_length 1000` | Compressing images, video, or `.woff2` (already compressed) |
| Protocol for browsers | HTTP/2 always; HTTP/3 when UDP 443 is open and you patch promptly | HTTP/1.1 only |
| HTTP/3 on a CDN-fronted site | Let the CDN speak HTTP/3 to users | Doubling the work at the origin |

## Practical examples

### TaskFlow Web on Nginx

```nginx
# /etc/nginx/conf.d/taskflow-web.conf: hashed assets, SPA fallback, precompressed files, HTTP/2 and HTTP/3
server {
    listen 80;
    listen [::]:80;
    server_name app.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    listen 443 quic reuseport;          # HTTP/3 (needs ngx_http_v3_module and UDP 443 open)
    listen [::]:443 quic reuseport;
    http2 on;
    server_name app.example.com;

    ssl_certificate     /etc/letsencrypt/live/app.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/app.example.com/privkey.pem;

    root /srv/taskflow-web/current;    # symlink to the active release

    sendfile on;
    tcp_nopush on;
    open_file_cache max=5000 inactive=30s;
    open_file_cache_valid 30s;

    # On-the-fly compression for anything not precompressed
    gzip on;
    gzip_comp_level 5;
    gzip_min_length 1000;
    gzip_types text/css application/javascript application/json image/svg+xml text/plain;
    gzip_vary on;
    # Precompressed .gz and .br files written by the build
    gzip_static on;
    brotli_static on;                  # ngx_brotli module
    brotli on;
    brotli_comp_level 5;
    brotli_types text/css application/javascript application/json image/svg+xml text/plain;

    add_header Alt-Svc 'h3=":443"; ma=86400' always;

    location ^~ /assets/ {
        add_header Cache-Control "public, max-age=31536000, immutable" always;
        add_header Alt-Svc 'h3=":443"; ma=86400' always;
        try_files $uri =404;
    }

    location = /sw.js {
        add_header Cache-Control "no-cache" always;
        add_header Alt-Svc 'h3=":443"; ma=86400' always;
    }

    location / {
        add_header Cache-Control "no-cache" always;
        add_header Alt-Svc 'h3=":443"; ma=86400' always;
        try_files $uri $uri/ /index.html;
    }
}
```

- Every location repeats `Alt-Svc`, because a location that sets its
  own `add_header` loses the server-level one (on 1.29.3 and later,
  `add_header_inherit merge;` at server level avoids the repetition).
- `^~` keeps a regex location elsewhere from stealing `/assets/`
  requests, and `=404` keeps missing chunks honest.
- The configuration passes `nginx -t` on 1.31.10 with the `quic` and
  `brotli` lines removed (the Windows build has neither module); those
  lines follow the module documentation.

### Precompress at build time

```js
// scripts/precompress.mjs: write .gz and .br next to every compressible file in dist/
import { readdir, readFile, writeFile, stat, utimes } from "node:fs/promises";
import { join, extname } from "node:path";
import { promisify } from "node:util";
import zlib from "node:zlib";

const gzip = promisify(zlib.gzip);
const brotli = promisify(zlib.brotliCompress);
const root = process.argv[2] ?? "dist";
const types = new Set([".html", ".js", ".css", ".json", ".svg", ".txt", ".xml", ".wasm"]);
const minBytes = 1024; // tiny files gain nothing

async function* walk(dir) {
  for (const entry of await readdir(dir, { withFileTypes: true })) {
    const path = join(dir, entry.name);
    if (entry.isDirectory()) yield* walk(path);
    else if (types.has(extname(entry.name))) yield path;
  }
}

let before = 0, afterGz = 0, afterBr = 0;
for await (const file of walk(root)) {
  const data = await readFile(file);
  if (data.length < minBytes) continue;
  const { atime, mtime } = await stat(file);
  const gz = await gzip(data, { level: 9 });
  const br = await brotli(data, {
    params: {
      [zlib.constants.BROTLI_PARAM_QUALITY]: 11,
      [zlib.constants.BROTLI_PARAM_SIZE_HINT]: data.length,
    },
  });
  for (const [suffix, out] of [[".gz", gz], [".br", br]]) {
    await writeFile(file + suffix, out);
    await utimes(file + suffix, atime, mtime); // same mtime as the original, as gzip_static recommends
  }
  before += data.length; afterGz += gz.length; afterBr += br.length;
}
const pct = (n) => ((n / before) * 100).toFixed(1);
console.log(`${before} bytes -> gzip ${afterGz} (${pct(afterGz)}%), brotli ${afterBr} (${pct(afterBr)}%)`);
```

Run it after `vite build` (`node scripts/precompress.mjs dist`). On the
JSON file, the bundle, and a 137 KB stylesheet it printed:

```text
367715 bytes -> gzip 65356 (17.8%), brotli 55316 (15.0%)
```

### Check what the server sends

```bash
# Compression and cache headers for a hashed asset
curl -sI -H 'Accept-Encoding: br, gzip' https://app.example.com/assets/index-D4kPz8wa.js \
  | grep -iE '^(content-encoding|content-length|cache-control|etag|vary)'

# Bytes on the wire with and without compression
curl -s -o /dev/null -w '%{size_download}\n' https://app.example.com/assets/index-D4kPz8wa.js
curl -s -o /dev/null -w '%{size_download}\n' --compressed https://app.example.com/assets/index-D4kPz8wa.js

# Protocol actually negotiated, and whether HTTP/3 is advertised
curl -s -o /dev/null -w '%{http_version}\n' https://app.example.com/
curl -sI https://app.example.com/ | grep -i alt-svc
curl --http3-only -sI https://app.example.com/ | head -n 1    # needs curl built with HTTP/3

# A missing chunk must be a 404, not index.html
curl -s -o /dev/null -w '%{http_code} %{content_type}\n' https://app.example.com/assets/nope.js
```

## Best practices

- Turn on `sendfile`, `tcp_nopush`, and `open_file_cache` for static
  trees; add `aio threads` only when files exceed the page cache.
- Use `root` by default; with `alias`, match trailing slashes exactly.
- Give hashed assets a one-year `immutable` cache, HTML `no-cache`, and
  serve them from `location ^~ /assets/` with `try_files $uri =404`.
- Precompress at build time with gzip 9 and Brotli 11; compress dynamic
  JSON on the fly at gzip 4 to 6 with `gzip_vary on`.
- List the MIME types you want compressed; never compress already
  compressed formats.
- Enable HTTP/2 everywhere; enable HTTP/3 only with UDP 443 open,
  OpenSSL 3.5.1 or later, and a habit of applying security releases.
- Use `always` on headers that must appear on error responses too.

## In production

- **API responses are not compressed.**
  *Detect:* no `Content-Encoding` on `application/json` responses.
  *Cause:* `gzip_types` defaults to `text/html`, or `gzip_proxied off`
  ignores requests that came through a CDN with a `Via` header.
  *Fix:* add the types and `gzip_proxied any`.
- **Users see an old frontend after a deploy.**
  *Detect:* `index.html` responses carry a long `max-age`, or new files
  appear only after a minute. *Cause:* wrong cache header on HTML, or
  `open_file_cache` holding the previous release's files. *Fix:*
  `no-cache` on HTML; a short `open_file_cache_valid` or a reload after
  switching the symlink.
- **A JavaScript chunk fails with a MIME type error.**
  *Detect:* the console reports that `text/html` was refused as a
  script. *Cause:* the SPA fallback served `index.html` for a missing
  asset. *Fix:* `location ^~ /assets/ { try_files $uri =404; }`.
- **HTTP/3 is configured but every request uses HTTP/2.**
  *Detect:* `%{http_version}` stays 2; no UDP traffic on 443. *Cause:*
  UDP 443 blocked, `Alt-Svc` missing on the location that served the
  page, or a build without the v3 module. *Fix:* open UDP 443, add the
  header with `always`, and check `nginx -V`.
- **Downloads stall other users on the same server.**
  *Detect:* latency spikes while large files are fetched; high I/O
  wait. *Cause:* blocking disk reads in the event loop. *Fix:*
  `aio threads`, `directio` for very large files, or serve them from
  object storage and a CDN.
- **CPU climbs after enabling Brotli.**
  *Detect:* worker CPU rises with traffic. *Cause:* a high
  `brotli_comp_level` applied on the fly. *Fix:* level 4 to 5 on the
  fly; level 11 only for precompressed files.

## Important terminology

- **root / alias:** Two ways to map a URI to a path: append the URI, or
  replace the location prefix.
- **sendfile:** A system call that sends file data from the page cache
  to a socket without copying it into the process.
- **Page cache:** Kernel memory holding recently read file data.
- **Kernel TLS (kTLS):** Encryption in the kernel, which lets
  `sendfile` work for HTTPS.
- **gzip_static / brotli_static:** Serving precompressed `.gz` or `.br`
  files instead of compressing per request.
- **Content negotiation:** Choosing an encoding from the client's
  `Accept-Encoding`; `Vary: Accept-Encoding` tells caches about it.
- **ALPN:** The TLS extension that negotiates `h2` or `http/1.1`.
- **QUIC:** A UDP transport with built-in TLS 1.3 that carries HTTP/3.
- **Alt-Svc:** A response header that advertises HTTP/3 on a port.
- **0-RTT:** Sending data in the first flight of a resumed connection;
  fast but replayable.
- **Head-of-line blocking:** One lost or slow item delaying everything
  queued behind it.

## Common mistakes and misconceptions

- Expecting `gzip on` alone to compress JavaScript, CSS, and JSON.
- Running Brotli 11 or gzip 9 on every dynamic response.
- Compressing images, video, and fonts that are already compressed.
- Mixing trailing slashes between `location` and `alias`.
- Letting the SPA fallback answer for `/assets/` paths.
- Believing `open_file_cache` caches file contents.
- Opening TCP 443 but not UDP 443 for HTTP/3.
- Assuming HTTP/2 server push still exists; use 103 Early Hints.
- Thinking HTTP/3 is always faster; on a fast wired network the gain is
  small, and the module is still marked experimental.

## Revision questions

1. For `location /static/ { alias /var/www/app/; }`, which file does
   `/static/css/a.css` open, and what would `root /var/www/app;` open?
2. Why is `location /files { alias /data/files/; }` dangerous? Show the
   request that exploits it.
3. Explain what `sendfile` saves and why on-the-fly gzip or TLS without
   kTLS cancels it.
4. An API returns 200 KB JSON 1,000 times a second. Using 216 MB/s for
   gzip 6, how much CPU does compression take, and how much bandwidth
   does an 8% ratio save? (200 KB / 216 MB/s = about 0.93 ms per
   response, so 0.93 CPU-seconds per second, nearly a whole core; it
   saves 184 KB x 1,000 = 184 MB/s, about 1.5 Gbit/s.)
5. Which defaults of the gzip module must you change for a typical
   JSON API behind a CDN?
6. What do HTTP/2 multiplexing and HTTP/3 each fix, and which
   head-of-line blocking remains with HTTP/2?
7. List everything needed for a browser to start using HTTP/3 with an
   Nginx server.
8. Why does an on-the-fly compressed response carry a weak ETag?

## Further learning

- [nginx: ngx_http_core_module (sendfile, aio, try_files, alias)](https://nginx.org/en/docs/http/ngx_http_core_module.html)
- [nginx: ngx_http_gzip_module](https://nginx.org/en/docs/http/ngx_http_gzip_module.html) and [gzip_static](https://nginx.org/en/docs/http/ngx_http_gzip_static_module.html)
- [nginx: ngx_http_v2_module](https://nginx.org/en/docs/http/ngx_http_v2_module.html)
- [nginx: Support for QUIC and HTTP/3](https://nginx.org/en/docs/quic.html)
- [ngx_brotli](https://github.com/google/ngx_brotli)
- [nginx: ngx_http_acme_module](https://nginx.org/en/docs/http/ngx_http_acme_module.html)
- [RFC 9114: HTTP/3](https://www.rfc-editor.org/rfc/rfc9114.html)
- Next: [proxying, caching and protecting upstreams](proxying-upstreams-and-caching.md). Back to the [Nginx overview](../nginx.md).
