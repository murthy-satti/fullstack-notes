# Edge Compute

Edge compute means running your code inside the CDN, in or near the PoP
that received the request, instead of only in your own region. It ranges
from a ten-kilobyte CloudFront Function that rewrites a URL in under a
millisecond to a full application on Cloudflare Workers with its own
database. This lesson explains where edge code runs in the request
lifecycle, how providers isolate thousands of customers on one server
(V8 isolates, WebAssembly sandboxes, microVMs), what each product allows
in late 2026, where state can live at the edge, and the trap that makes
many edge functions slower than the server they replaced: distance to
the data.

The practical examples are complete and tested: JWT verification and A/B
testing on Workers, data-driven redirects on CloudFront Functions, webhook
signature checks on Lambda@Edge, country routing on Fastly Compute, and a
redirect on Akamai EdgeWorkers. Image resizing at the edge is in
[delivering images, video, and large files](delivering-images-video-and-large-files.md).

## Why it matters

Some decisions are better made before a request travels to your region:
rejecting a request without a valid token, redirecting a retired URL,
assigning an experiment variant, choosing a language, normalising a cache
key, or answering from data already replicated to the edge. Doing them at
the edge saves a long round trip for every user and keeps junk traffic
away from your servers.

The opposite is just as important. Code that needs your database on every
request gets slower when it moves away from the database, and every edge
runtime is a restricted environment with its own APIs, limits, and
pricing. Knowing which work belongs at the edge, and in which product,
avoids both rewriting your API for the wrong runtime and paying for
compute that adds latency.

## Real-world usage

- **Vercel moved back towards the data.** Vercel's
  [Edge runtime page](https://vercel.com/docs/functions/runtimes/edge)
  now recommends "migrating from edge to Node.js for improved performance
  and reliability", notes that Next.js 16.3 no longer supports
  `runtime = 'edge'`, and its
  [Routing Middleware](https://vercel.com/docs/routing-middleware) runs on
  Node.js by default. For most application code, running in a region next
  to the database beat running in every PoP.
- **CloudFront Functions gained a network call.** AWS's
  [network call helpers](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/helper-functions-network-calls.html)
  let a CloudFront Function make one `cf.fetch()` or `cf.beacon()` call
  per invocation, to an origin on the same distribution, with a 1-second
  limit: enough for an authorisation check, deliberately not enough for
  application logic.
- **Cloudflare bills CPU, not waiting.** The
  [Workers pricing page](https://developers.cloudflare.com/workers/platform/pricing/)
  bills requests and CPU time, not wall-clock time, and states "There are
  no additional charges for data transfer (egress) or throughput
  (bandwidth)", so a Worker waiting on a slow upstream costs little.
- **Fastly runs WebAssembly per request.** Fastly's
  [Compute guide](https://www.fastly.com/documentation/guides/compute/getting-started-with-compute/)
  says code is compiled to WebAssembly and run with Wasmtime, and that by
  default "each request starts a new sandbox".
- **Akamai split light and heavy compute.** Akamai's
  [comparison](https://techdocs.akamai.com/edgeworkers/docs/akamai-functions-edgeworkers-comparison)
  keeps EdgeWorkers (JavaScript on V8, inside the delivery pipeline, tight
  limits) for traffic manipulation and offers Akamai Functions
  (WebAssembly on Spin, in Akamai Cloud regions, 30 seconds by default)
  for application logic.

**Popular tools and providers:** Cloudflare Workers, Amazon CloudFront
Functions and Lambda@Edge, Fastly Compute, Akamai EdgeWorkers and Akamai
Functions, Netlify Edge Functions, Vercel Routing Middleware, Bunny Edge
Scripting, Gcore FastEdge; Wrangler, the Fastly CLI with Viceroy, and the
Akamai CLI for local development.

## How it works

### Where edge code runs in a request

![Diagram: the request flows from the viewer through a viewer request hook into the edge cache and, on a miss, through an origin request hook to the origin; the response returns through an origin response hook into the cache and through a viewer response hook to the viewer; a hit skips the origin hooks. Viewer hooks run on every request (CloudFront Functions, Lambda@Edge viewer events, Akamai onClientRequest and onClientResponse); origin hooks run only on misses (Lambda@Edge origin events, Akamai onOriginRequest and onOriginResponse); whole-request programs (Cloudflare Workers, Fastly Compute, Akamai responseProvider) receive the request first and their fetch calls go through the cache.](edge-compute-event-points.svg)

Two models exist:

- **Hooks around the cache.** CloudFront and Akamai EdgeWorkers call your
  code at fixed points. Viewer-side hooks run on every request, hits
  included; origin-side hooks run only on misses, so they are cheaper and
  their results are cached with the response. A CloudFront origin request
  function that picks an origin by country, for example, runs once per
  cached object per PoP, not once per user.
- **Code in front of everything.** A Cloudflare Worker or a Fastly Compute
  program receives every request and decides what to do; its outbound
  `fetch()` passes through the CDN cache, so caching becomes something the
  code controls (`cf.cacheTtl`, the Cache API, Fastly's `CacheOverride`).

### How providers isolate customer code

![Diagram: three columns. V8 isolates (Workers, EdgeWorkers, Netlify, Bunny): one runtime process holds isolates for customers A to D; they start in milliseconds, often hidden behind the TLS handshake, and run JavaScript, TypeScript, and Wasm with fetch, Request, Web Crypto, and partial Node.js compatibility. WebAssembly sandboxes (Fastly Compute, Akamai Functions, Gcore): one Wasm runtime with a fresh sandbox per request; fast for precompiled modules; Rust, Go, C++, or JavaScript through an embedded engine, with host APIs for HTTP and stores. MicroVMs or containers (Lambda@Edge, container platforms): a hypervisor runs microVMs each with a guest kernel, a Node or Python runtime, and your function; cold starts of hundreds of milliseconds or more, then warm reuse; full runtimes, npm and pip libraries, the AWS SDK, a file system, and more memory.](edge-runtime-isolation-models.svg)

A PoP server may run code for thousands of customers, so the isolation
model decides what you can do:

- **V8 isolates** are separate JavaScript heaps inside one process, a V8
  feature that Chrome also uses internally. Creating one costs
  milliseconds and a few megabytes, so a server can keep thousands warm
  and start new ones on demand. The price is a restricted environment: Web
  APIs (`fetch`, `Request`, `Response`, `crypto.subtle`, streams), no raw
  sockets unless the platform adds them, a subset of Node.js, and no
  `eval`.
- **WebAssembly sandboxes** run compiled modules with memory that cannot
  reach outside the sandbox. Fastly creates one per request by default,
  so no state leaks between requests. You write Rust, Go, or C++, or
  JavaScript that runs on an engine compiled to Wasm.
- **MicroVMs and containers** give each environment its own kernel, as
  AWS Lambda does with Firecracker. Lambda@Edge therefore runs ordinary
  Node.js or Python with libraries and the AWS SDK, at the cost of cold
  starts and a per-Region concurrency quota. Its replicas run in AWS
  locations near viewers, not in every CloudFront PoP; CloudFront
  Functions run in the PoPs themselves.

### Products and limits (November 2026)

| Product | Runtime | Runs | Time and CPU | Memory and size | Network and body | Pricing model |
|---|---|---|---|---|---|---|
| CloudFront Functions | JavaScript (ES 5.1 plus parts of ES 6 to 12), runtime 2.0 | Viewer request and response, every PoP | Sub-millisecond, measured as compute utilisation | 2 MB memory, 10 KB code | One `cf.fetch` to an origin on the distribution (1 s, 10 KB bodies), not on the Free plan; no body access | Per invocation; cheapest |
| Lambda@Edge | Node.js, Python | All four hooks, AWS locations near viewers | Up to 30 s | 128 MB (viewer) or up to 10,240 MB (origin); 50 MB package | Any network call; body up to 40 KB (viewer) or 1 MB (origin) | Per request plus duration |
| Cloudflare Workers | JavaScript, TypeScript, Wasm in V8 isolates | Every request, every PoP (or Smart Placement) | Free 10 ms CPU; paid 30 s default, up to 5 min CPU; no wall-clock limit for HTTP | 128 MB, 64 MiB code | 50 (Free) or 10,000 (paid) subrequests | Requests plus CPU ms; no egress fees |
| Fastly Compute | Wasm: Rust, JavaScript, Go, C++ | Every request | 50 ms CPU, 2 min wall clock | 128 MB heap, 100 MB package | 32 backend requests | Requests plus compute time |
| Akamai EdgeWorkers | JavaScript (V8) | Five events in the delivery pipeline | Dynamic tier: 20 ms CPU per handler, 200 ms for `responseProvider` | 2.5 MB per handler, 4 MB for `responseProvider` | Sub-requests to Akamai hostnames, EdgeKV | Per event by resource tier; contract |
| Akamai Functions | Wasm (Spin): Rust, Go, Python, JavaScript | Akamai Cloud regions | 30 s default | Larger than EdgeWorkers | Any host, databases, Redis | Contract |
| Netlify Edge Functions | Deno (TypeScript, JavaScript) | Every matching request | 50 ms CPU; first byte within 40 s | 512 MB, 20 MB code | `fetch` | Included invocations per plan |
| Vercel Routing Middleware | Node.js (default) or Bun, Python | Before the cache, globally | Fluid compute limits | Platform limits | `fetch` | Active CPU pricing |
| Bunny Edge Scripting | Deno (JavaScript, TypeScript) | Standalone or middleware on Bunny CDN | Platform limits | Platform limits | `fetch` | Usage-based |

The limits explain the product split inside AWS: CloudFront Functions for
logic that looks only at the request (rewrite, redirect, header, key
normalisation, token check), Lambda@Edge for anything that needs the
body, libraries, or several network calls.

### State at the edge

Edge code is only fast when the data it needs is also at the edge:

| Store | Consistency | Good for |
|---|---|---|
| Workers KV | Eventually consistent: a write can take 60 seconds or more to appear in other locations; reads are cached per location | Configuration, redirects, feature flags, allow and deny lists |
| Durable Objects | Strongly consistent; one object lives in one location and serialises its requests | Counters, rate limits, collaboration rooms, coordination |
| D1, R2, Hyperdrive | A SQLite database, object storage, and pooled connections to an existing regional Postgres or MySQL | Application data, files, and reaching your current database efficiently |
| CloudFront KeyValueStore | Replicated read-only store, up to 5 MB, read from CloudFront Functions | Redirect maps, flags, small lookup tables |
| Fastly KV Store and Config Store | Global key-value stores read from Compute | Configuration and lookup data |
| Akamai EdgeKV | Distributed key-value store for EdgeWorkers | Personalisation data, flags |

### The data locality trap

![Diagram: a user in Sydney and a database in Virginia, with assumed round trips of 10 ms to the PoP, 200 ms from the PoP to the database region, and 1 ms within the region. Edge code making three sequential queries to the distant database takes 10 plus three 200 ms round trips, 610 ms. Forwarding to code that runs next to the database takes 10 plus 200 plus 3, 213 ms. Edge code reading data replicated to the edge takes about 12 ms.](edge-data-locality.svg)

Every sequential call from edge code to a distant service costs a full
long round trip. Three queries from Sydney to a database in Virginia add
600 ms, which is three times worse than forwarding the request once to a
server that sits next to the database. The fixes, from simplest:

- Keep data-heavy logic in the origin region and use the edge only for
  decisions that need no backend call.
- Replicate what the edge reads (KV stores, KeyValueStore, cached API
  responses) and accept its staleness.
- Run the code near the data automatically: Cloudflare's
  [Smart Placement](https://developers.cloudflare.com/workers/configuration/placement/)
  measures request duration in different locations and forwards to a
  location near the back end when that is "significantly faster";
  placement hints such as `region = "aws:us-east-1"` pin a Worker next to
  a single-homed database.
- Batch queries so one round trip does the work of three.

### Pricing models, cheaper to more expensive

For the same small request-only task: CloudFront Functions (per
invocation, the cheapest unit on AWS) and Workers (per request plus CPU
milliseconds) come first; Fastly Compute
follows; Lambda@Edge (per request plus duration and memory)
costs more than CloudFront Functions for the same logic; Akamai prices
EdgeWorkers by resource tier inside contracts. Platform middleware on
Vercel and Netlify is billed through the hosting plan. Because Workers and
Netlify bill CPU rather than wall-clock time, waiting on `fetch()` is
nearly free there, while Lambda@Edge bills the whole duration.

## When to use and when not to use

| Task | Best fit | Why |
|---|---|---|
| Redirects, rewrites, header rules, cache key normalisation | CloudFront Functions, Workers, Akamai `onClientRequest`, CDN rules engines | Request-only logic; rules engines need no code at all |
| Verify a signed token (JWT, HMAC URL) | Workers, CloudFront Functions (HMAC via `crypto`, or a `cf.fetch` call), Fastly Compute | Cryptography is cheap; rejects bad traffic early |
| A/B tests and feature flags | Workers with KV, CloudFront Functions with KeyValueStore | Sticky assignment and cacheable variants |
| Geolocation routing or blocking | Any; WAF geo rules first | Country data is in the request already |
| Read the request body (webhooks, form checks) | Lambda@Edge (origin request), Workers, Fastly Compute | CloudFront Functions cannot see the body |
| Image resizing | The CDN's image service (Cloudflare Images, Fastly Image Optimizer, Bunny Optimizer) | Purpose-built, cached per variant |
| Full API or SSR next to users | Workers with D1, R2, Durable Objects, or Smart Placement | Only when data is at the edge or placement solves locality |
| Business logic that queries a regional database | Your origin or a regional function | Distance to data dominates |

Do not move code to the edge because it is fashionable. Do not put long,
CPU-heavy, or library-heavy work in a viewer-side hook, which runs on
every hit. And do not trust request headers that edge code adds unless
the origin accepts traffic only from the CDN.

## Practical examples

### JWT verification on Cloudflare Workers

The Worker verifies an ES256 token with Web Crypto before the request
reaches TaskFlow API, rejects invalid ones with `401`, and passes the user
ID to the origin in a header that clients cannot forge (the Worker
overwrites it, and the origin accepts only CDN traffic).

```ts
// src/auth-worker.ts: verify ES256 JWTs at the edge before requests reach api.example.com
interface Env {
  JWT_PUBLIC_JWK: string; // public key of the auth server as a JWK (secret binding)
  JWT_ISSUER: string;     // for example https://auth.example.com/
  JWT_AUDIENCE: string;   // for example taskflow-api
}

const fromB64Url = (s: string): Uint8Array =>
  Uint8Array.from(atob(s.replace(/-/g, "+").replace(/_/g, "/")), (c) => c.charCodeAt(0));
const decodeJson = (s: string) => JSON.parse(new TextDecoder().decode(fromB64Url(s)));

let publicKey: Promise<CryptoKey> | undefined; // imported once per isolate, reused while warm

async function verifyJwt(token: string, env: Env): Promise<Record<string, unknown> | null> {
  const parts = token.split(".");
  if (parts.length !== 3) return null;
  const [header, payload, signature] = parts;
  if (decodeJson(header).alg !== "ES256") return null; // never let the token pick the algorithm

  publicKey ??= crypto.subtle.importKey("jwk", JSON.parse(env.JWT_PUBLIC_JWK),
    { name: "ECDSA", namedCurve: "P-256" }, false, ["verify"]);
  const valid = await crypto.subtle.verify({ name: "ECDSA", hash: "SHA-256" }, await publicKey,
    fromB64Url(signature), new TextEncoder().encode(`${header}.${payload}`));
  if (!valid) return null;

  const claims = decodeJson(payload);
  const now = Math.floor(Date.now() / 1000);
  const audiences = Array.isArray(claims.aud) ? claims.aud : [claims.aud];
  if (typeof claims.exp !== "number" || claims.exp <= now) return null;
  if (typeof claims.nbf === "number" && claims.nbf > now + 30) return null;
  if (claims.iss !== env.JWT_ISSUER || !audiences.includes(env.JWT_AUDIENCE)) return null;
  return claims;
}

export default {
  async fetch(request, env): Promise<Response> {
    const url = new URL(request.url);
    if (!url.pathname.startsWith("/api/private/")) return fetch(request);

    const auth = request.headers.get("authorization") ?? "";
    const claims = auth.startsWith("Bearer ")
      ? await verifyJwt(auth.slice(7), env).catch(() => null)
      : null;
    if (!claims) {
      return Response.json({ error: "unauthorized" }, { status: 401, headers: { "www-authenticate": "Bearer" } });
    }
    // Overwrite, never append: a client must not be able to send its own x-user-id
    const upstream = new Request(request);
    upstream.headers.set("x-user-id", String(claims.sub));
    return fetch(upstream);
  },
} satisfies ExportedHandler<Env>;
```

```json
// wrangler.jsonc: route the Worker in front of the private API paths only
{
  "name": "taskflow-edge-auth",
  "main": "src/auth-worker.ts",
  "compatibility_date": "2026-11-01",
  "routes": [{ "pattern": "api.example.com/api/private/*", "zone_name": "example.com" }],
  "vars": { "JWT_ISSUER": "https://auth.example.com/", "JWT_AUDIENCE": "taskflow-api" },
  "observability": { "enabled": true }
}
```

```bash
# Store the public key as a secret, generate types for the bindings, then deploy
npx wrangler secret put JWT_PUBLIC_JWK < jwt-public.jwk.json
npx wrangler types
npx wrangler deploy
```

The code type-checks against `@cloudflare/workers-types` and was run
under Node.js 22 (which has the same `fetch`, `Request`, and Web Crypto
APIs) with a mocked `fetch` and freshly generated keys. The valid token
included a forged `x-user-id: admin` header, which the Worker replaced:

```text
$ node --experimental-strip-types test-auth.mjs
valid           200 origin saw x-user-id=user_42
expired         401 {"error":"unauthorized"}
wrong audience  401 {"error":"unauthorized"}
tampered        401 {"error":"unauthorized"}
none            401 {"error":"unauthorized"}
```

### A/B testing with cacheable variants on Workers

The trap with edge A/B tests is caching: if variant A and B live at the
same URL, the cache serves whichever was stored first. This Worker maps
each variant to its own URL, so both are cached and shared by everyone in
the same bucket, while the assignment stays in a cookie.

```ts
// src/ab-worker.ts: sticky A/B test on the home page; each variant is a separate, cacheable URL
const COOKIE = "tf_exp_home";

export default {
  async fetch(request): Promise<Response> {
    const url = new URL(request.url);
    if (url.pathname !== "/") return fetch(request);

    const cookies = request.headers.get("cookie") ?? "";
    const assigned = /(?:^|;\s*)tf_exp_home=(a|b)(?:;|$)/.exec(cookies)?.[1];
    const variant = assigned ?? (crypto.getRandomValues(new Uint8Array(1))[0] < 128 ? "a" : "b");

    // Different URL per variant: the edge cache keeps one copy of each, shared by all users
    url.pathname = `/experiments/home-${variant}.html`;
    const page = await fetch(new Request(url.toString(), request), { cf: { cacheTtl: 300 } });

    const response = new Response(page.body, page);
    response.headers.set("cache-control", "private, no-cache"); // browsers may keep it, shared caches may not
    if (!assigned) {
      response.headers.append("set-cookie", `${COOKIE}=${variant}; Path=/; Max-Age=2592000; Secure; SameSite=Lax`);
    }
    return response;
  },
} satisfies ExportedHandler;
```

```text
$ node --experimental-strip-types test-ab.mjs
new visitors split: { a: 508, b: 492 }
returning b: page /experiments/home-b.html cacheTtl=300 | set-cookie: null | cache-control: private, no-cache
```

`cf.cacheTtl` makes Cloudflare cache the variant page for five minutes at
the edge even though it is HTML, which Cloudflare does not cache by
default.

### Data-driven redirects and flags with CloudFront Functions

A viewer request function that reads a maintenance switch and a redirect
map from CloudFront KeyValueStore and sends visitors from Germany to a
German landing page. It uses JavaScript runtime 2.0, which supports
`async`/`await`, `const`, and template literals but not `for...of`,
optional chaining, or `??`.

```js
// cloudfront/edge-router.js: CloudFront Functions, JavaScript runtime 2.0, viewer request event
// Uses only syntax the runtime supports: no for...of, optional chaining, or ?? operators.
import cf from "cloudfront";

const kvs = cf.kvs(); // the key value store associated with this function

async function readKey(key) {
  try {
    return await kvs.get(key); // throws when the key does not exist
  } catch (e) {
    return null;
  }
}

async function handler(event) {
  const request = event.request;

  // 1. Maintenance switch, flipped by writing "on" to the store; no deploy needed
  if ((await readKey("maintenance")) === "on" && request.uri.indexOf("/api/") !== 0) {
    return {
      statusCode: 503,
      statusDescription: "Service Unavailable",
      headers: { "retry-after": { value: "300" }, "content-type": { value: "text/plain" } },
      body: "TaskFlow is being updated. Please try again in a few minutes.",
    };
  }

  // 2. Redirects kept as data: key "/old/path" -> value "/new/path"
  const target = await readKey("redirect:" + request.uri);
  if (target) {
    return {
      statusCode: 301,
      statusDescription: "Moved Permanently",
      headers: { location: { value: target }, "cache-control": { value: "max-age=3600" } },
    };
  }

  // 3. Country landing page; cloudfront-viewer-country must be allowed in the
  //    behavior's origin request policy or cache policy to appear here
  const country = request.headers["cloudfront-viewer-country"];
  if (request.uri === "/" && country && country.value === "DE") {
    return { statusCode: 302, statusDescription: "Found", headers: { location: { value: "/de/" } } };
  }
  return request;
}
```

```bash
# Flip the maintenance switch without deploying code (KeyValueStore writes need the current ETag)
KVS_ARN="arn:aws:cloudfront::111122223333:key-value-store/<kvs-id>"
ETAG=$(aws cloudfront-keyvaluestore describe-key-value-store --kvs-arn "$KVS_ARN" --query ETag --output text)
aws cloudfront-keyvaluestore put-key --kvs-arn "$KVS_ARN" --if-match "$ETAG" --key maintenance --value on
```

Run against a mocked `cloudfront` module with sample events:

```text
$ node test-edge-router.mjs
301 -> /pricing
302 -> /de/
pass /
503 -> TaskFlow is being updated. Please try again in a few minutes.
pass /api/tasks
```

Each `kvs.get` is a local read in the PoP, so even two lookups stay well
inside the function's sub-millisecond budget.

### Verifying webhook signatures with Lambda@Edge

Only Lambda@Edge, among CloudFront's options, can read the request body.
With "Include body" enabled on an origin request trigger, this function
checks an HMAC-SHA256 signature over the raw body and stops forged
webhooks at the edge:

```js
// lambda-edge/verify-webhook.mjs: Lambda@Edge origin request with "Include body" enabled
// Rejects webhook POSTs whose HMAC-SHA256 signature is wrong before they reach the origin.
import { createHmac, timingSafeEqual } from "node:crypto";
import { SecretsManagerClient, GetSecretValueCommand } from "@aws-sdk/client-secrets-manager";

// Lambda@Edge has no environment variables; the secret lives in Secrets Manager in us-east-1
// and is fetched once per execution environment, then reused while it stays warm.
const secrets = new SecretsManagerClient({ region: "us-east-1" });
/** @type {Promise<string> | undefined} */
let secret;
const getSecret = () =>
  (secret ??= secrets
    .send(new GetSecretValueCommand({ SecretId: "taskflow/webhook-signing-secret" }))
    .then((r) => r.SecretString ?? ""));

/** @type {import("aws-lambda").CloudFrontRequestHandler} */
export const handler = async (event) => {
  const request = event.Records[0].cf.request;
  if (request.method !== "POST" || !request.uri.startsWith("/webhooks/")) return request;

  const signature = request.headers["x-signature-sha256"]?.[0]?.value ?? "";
  const body = request.body;
  if (!/^[0-9a-f]{64}$/.test(signature) || !body || body.inputTruncated) {
    // inputTruncated: the body exceeded the 1 MB that an origin request event can see
    return { status: "400", statusDescription: "Bad Request", body: "missing signature or body too large" };
  }
  const raw = Buffer.from(body.data, body.encoding === "base64" ? "base64" : "utf8");
  const expected = createHmac("sha256", await getSecret()).update(raw).digest();
  if (!timingSafeEqual(Buffer.from(signature, "hex"), expected)) {
    return { status: "401", statusDescription: "Unauthorized", body: "invalid signature" };
  }
  return request; // CloudFront forwards the original body to the origin
};
```

```text
$ node test-webhook.mjs
good       forwarded /webhooks/billing
bad        401 invalid signature
missing    400 missing signature or body too large
truncated  400 missing signature or body too large
```

Publish a numbered version in `us-east-1` and associate it with the
`/webhooks/*` behaviour's origin request event; Lambda@Edge rejects
`$LATEST` and aliases. The execution role must trust both
`lambda.amazonaws.com` and `edgelambda.amazonaws.com`, and may read only
that one secret.

### Country routing and edge caching on Fastly Compute

```js
// src/index.js: Fastly Compute (JavaScript SDK): route by country, cache public API reads at the edge
/// <reference types="@fastly/js-compute" />
import { CacheOverride } from "fastly:cache-override";

const EU = new Set(["AT", "BE", "DE", "DK", "ES", "FI", "FR", "IE", "IT", "NL", "PL", "PT", "SE"]);

addEventListener("fetch", (event) => event.respondWith(handle(event)));

/** @param {FetchEvent} event */
async function handle(event) {
  const request = event.request;
  const url = new URL(request.url);
  // Backends "api_eu" and "api_us" are defined on the service (and in fastly.toml for local testing)
  const country = event.client.geo?.country_code ?? "US";
  const backend = EU.has(country) ? "api_eu" : "api_us";

  if (request.method === "GET" && url.pathname.startsWith("/api/public/")) {
    // 60 s fresh, then up to 5 min stale while refreshing; tagged for one-call purges
    return fetch(request, {
      backend,
      cacheOverride: new CacheOverride("override", { ttl: 60, swr: 300, surrogateKey: "public-api" }),
    });
  }
  return fetch(request, { backend, cacheOverride: new CacheOverride("pass") });
}
```

Build and run it locally with `fastly compute serve` (the Viceroy local
runtime), then `fastly compute publish`. The code type-checks against
`@fastly/js-compute` 4.4.

### A redirect on Akamai EdgeWorkers

```js
// main.js: Akamai EdgeWorkers, redirect retired paths and pass the viewer's country to the origin
/// <reference types="akamai-edgeworkers" />

/** @param {EW.IngressClientRequest} request */
export function onClientRequest(request) {
  if (request.path.startsWith("/old-blog/")) {
    const target = request.path.replace("/old-blog/", "/blog/");
    request.respondWith(301, { Location: [target], "Cache-Control": ["max-age=3600"] }, "");
    return;
  }
  request.setHeader("X-Viewer-Country", request.userLocation?.country ?? "unknown");
}
```

```json
{
  "edgeworker-version": "1.0",
  "description": "TaskFlow redirects and country header"
}
```

`main.js` and this `bundle.json` are packed into a `.tgz` bundle, uploaded
with the Akamai CLI, activated on staging and then production, and
attached to a property with the EdgeWorkers behaviour.

## Best practices

- Start with the CDN's rules engine; write code only when rules cannot
  express the logic.
- Put request-only logic in the cheapest hook that sees the request
  (viewer request), and expensive logic in origin hooks that run on misses.
- Keep edge code free of per-request calls to distant services; replicate
  the data or move the code to the data.
- Import keys and create clients once per isolate or environment, at
  module scope or lazily, not per request.
- Fail closed for security checks and fail open for optional features,
  and decide this explicitly for every network call.
- Keep A/B variants and other personalisation cacheable by mapping them to
  distinct cache keys, not by disabling the cache.
- Test locally with the provider's tools (Wrangler, Viceroy, the
  CloudFront `TestFunction` API, sam local for Lambda) and in CI with
  mocked events.
- Keep secrets out of code: Worker secrets, Secrets Manager for
  Lambda@Edge, Fastly Secret Store, Akamai EdgeKV with access tokens.

## In production

- **Origin requests suddenly carry a user ID header from strangers.**
  *Detect:* origin logs show `x-user-id` on requests that did not pass
  through the edge. *Cause:* the origin is reachable directly and trusts a
  header that edge code normally sets. *Fix:* lock the origin to the CDN
  and overwrite, never append, identity headers at the edge.
- **The edge function made the API slower.**
  *Detect:* p50 latency rose after moving logic to the edge; traces show
  several long upstream calls per request. *Cause:* sequential calls from
  a PoP to a database in one region. *Fix:* move the logic back, replicate
  the data, or enable Smart Placement or a region hint.
- **CloudFront returns 503 for every request after a function deploy.**
  *Detect:* CloudFront logs show function errors; compute utilisation
  near 100. *Cause:* an exception, use of unsupported syntax, or too much
  work for CloudFront Functions. *Fix:* test with the `TestFunction` API
  before publishing, keep functions small, and move heavy logic to
  Lambda@Edge.
- **Lambda@Edge errors with 502 or `LambdaLimitExceeded` at peaks.**
  *Detect:* `LambdaExecutionError` or `LambdaLimitExceeded` in the
  detailed result type of CloudFront logs. *Cause:* a timeout, an
  oversized generated response (over 40 KB in viewer events), or the
  per-Region concurrency quota. *Fix:* shrink the response, move logic to
  an origin event, and request higher concurrency in the Regions that
  serve your viewers.
- **A Worker hits its CPU limit only for some users.**
  *Detect:* `exceededCpu` outcomes in Workers logs for large requests.
  *Cause:* parsing large bodies or HTML on the Free plan's 10 ms, or heavy
  crypto per request. *Fix:* stream instead of buffering, cache derived
  results, raise the CPU limit on the paid plan.
- **A/B test results look wrong.**
  *Detect:* both variants report the same conversion and the cache shows
  hits for one URL only. *Cause:* both variants were served from one
  cache key. *Fix:* separate cache keys per variant, and exclude bots from
  assignment.

## Important terminology

- **Edge function:** Code that runs in or near a CDN PoP during request
  processing.
- **Viewer request / viewer response:** Hooks that run on every request
  between the client and the cache.
- **Origin request / origin response:** Hooks that run only on cache
  misses, between the cache and the origin.
- **V8 isolate:** A separate JavaScript heap inside a shared runtime
  process.
- **WebAssembly (Wasm) sandbox:** A memory-isolated instance of a
  compiled module.
- **MicroVM:** A lightweight virtual machine with its own kernel, such as
  Firecracker.
- **Compatibility date:** The Workers setting that pins runtime behaviour
  to a date.
- **KeyValueStore / KV / EdgeKV:** Key-value data replicated to the edge
  for fast reads.
- **Smart Placement:** Running a Worker near its back end instead of near
  the user when that is faster.

## Common mistakes and misconceptions

- Moving database-bound business logic to the edge and expecting it to be
  faster.
- Assuming edge runtimes are Node.js; most are Web API runtimes with
  partial Node.js compatibility.
- Running heavy code in viewer hooks that execute on every cache hit.
- Treating eventually consistent KV stores as a database for counters or
  rate limits (use Durable Objects or a real database).
- Forgetting that CloudFront Functions cannot read bodies and Lambda@Edge
  has no environment variables.
- Personalising at the edge by disabling caching rather than by keying
  variants.
- Trusting headers that clients can also send.

## Revision questions

1. Explain the difference between viewer and origin hooks, and why an
   origin request function costs less than a viewer request function.
2. Compare V8 isolates, WebAssembly sandboxes, and microVMs on start time,
   languages, and what they can access.
3. Which CloudFront option would you use to verify a webhook signature,
   and why not the other?
4. An edge function in Singapore makes four sequential queries to a
   database in Frankfurt (round trip 160 ms); the user is 8 ms from the
   PoP. Estimate the time to first byte, and compare it with forwarding to
   an origin in Frankfurt that runs the queries locally at 1 ms each.
   (Edge: 8 + 4 x 160 = 648 ms. Origin: 8 + 160 + 4 = 172 ms.)
5. How do you keep A/B variants cacheable at the edge?
6. Why is Workers KV a poor place for a rate-limit counter, and what would
   you use instead?
7. What does Smart Placement measure, and when would you prefer a
   placement hint?
8. Why does Vercel now recommend Node.js over its edge runtime for most
   functions?

## Further learning

- [Amazon CloudFront: Differences between CloudFront Functions and Lambda@Edge](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/edge-functions-choosing.html)
- [Amazon CloudFront: JavaScript runtime 2.0 features](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/functions-javascript-runtime-20.html)
- [Cloudflare Workers: Limits](https://developers.cloudflare.com/workers/platform/limits/)
- [Cloudflare KV: How KV works](https://developers.cloudflare.com/kv/concepts/how-kv-works/)
- [Fastly: Compute resource limits](https://docs.fastly.com/products/compute-resource-limits)
- [Akamai EdgeWorkers: Event handler functions](https://techdocs.akamai.com/edgeworkers/docs/event-handler-functions)
- [Netlify Edge Functions: Limits](https://docs.netlify.com/build/edge-functions/limits/)
- Next: [delivering images, video, and large files](delivering-images-video-and-large-files.md). Back to the [CDN overview](../cdn.md).
