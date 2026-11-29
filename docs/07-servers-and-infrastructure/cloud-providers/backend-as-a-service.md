# Backend as a Service vs Your Own Servers

A **backend as a service (BaaS)** sells the parts most apps rebuild from
scratch (user sign-up and login, a database with an API generated for
it, file storage, realtime updates, and serverless functions) as one
product with one SDK. Instead of writing and running an Express API in
front of MongoDB, the browser or mobile app talks to the BaaS directly,
and access rules written as database or storage **policies** decide what
each user may read and write.

This lesson explains how that works underneath, compares the main
options (Firebase, Supabase, Appwrite, PocketBase, Convex, AWS Amplify,
and Nhost), and shows where a BaaS beats a custom API and where it hurts,
ending with TaskFlow's "members see their project's tasks" rule written
both ways. Managed databases, caches, and queues used *behind* your own
API are compared in
[where to run databases, caches, queues and search](managed-backing-services.md).

## Why it matters

The first months of most products go into the same plumbing: auth flows,
password resets, OAuth, file uploads, a CRUD API, and a WebSocket server.
A BaaS turns that into configuration, so a small team can ship in days
what would take weeks, and the provider runs, patches, and scales it.

The trade is control. Authorization moves out of code you can unit-test
into policies that must be exactly right, the data model and query
language often belong to one vendor, and pricing per read or per active
user can grow faster than a server would. Knowing both sides lets you
use a BaaS where it saves the most (often auth and storage) without
building a product you cannot move.

## Real-world usage

- **Keys and plans change under you.** Supabase is replacing its
  long-lived `anon` and `service_role` keys with
  [publishable and secret keys](https://supabase.com/docs/guides/api/api-keys),
  deprecating the old ones in early 2027; the publishable key is safe in
  a browser because it "only reaches what Row Level Security allows",
  while the secret key bypasses every policy.
- **Free tiers shrink.** Cloud Storage for Firebase
  [requires the pay-as-you-go Blaze plan](https://firebase.google.com/docs/storage/faqs-storage-changes-announced-sept-2024)
  since 3 February 2026; projects left on the free Spark plan lost access
  to their buckets.
- **Open source as an exit path.** Convex publishes its backend so you can
  [run it on your own servers](https://docs.convex.dev/self-hosting)
  under a fair-source licence that converts to Apache-2.0 two years after
  each release, and Nhost's whole stack is MIT-licensed and
  self-hostable with Docker Compose.
- **Pre-1.0 means breaking changes.** [PocketBase](https://pocketbase.io/)
  ships as one file with SQLite, auth, files, realtime, and an admin UI,
  but warns that backward compatibility is not guaranteed before 1.0;
  in late 2026 its source moved from GitHub to the author's own Git
  host.
- **BaaS inside your own cloud account.** AWS Amplify Gen 2
  [is layered on the AWS CDK](https://docs.amplify.aws/react/how-amplify-works/concepts/)
  and creates Amazon Cognito and AWS AppSync with DynamoDB tables in your
  account, so the resources remain yours if you outgrow the framework.

**Popular tools and providers:** Firebase, Supabase, Appwrite,
PocketBase, Convex, AWS Amplify, Nhost, and auth-only services such as
Auth0, Clerk, and Amazon Cognito.

## How it works

### What a BaaS bundles

![Diagram: on the left, your own API. The browser calls an Express API you run, with JWT auth middleware, membership checks and validation, routes, rate limits, a WebSocket server, and deploys and scaling, in front of MongoDB, S3 uploads, and a queue with a worker; authorization lives in your code, and you write and operate routes, auth, upload glue, the realtime server, and scaling. On the right, a backend as a service. The browser uses the provider's SDK with the user's JWT against a platform the provider runs: Auth for sign-up, OAuth, and JWTs; a database API guarded by row-level security; Storage with policies; Realtime change subscriptions; and Functions for privileged logic that holds the secret key. Authorization lives in database and storage policies, and you write only the schema, the policies, and a few functions.](baas-vs-own-api.svg)

| Building block | What the BaaS gives you | What you would build otherwise |
|---|---|---|
| Auth | Sign-up, email links, OAuth providers, MFA, issued JWTs | Passport or a hosted IdP, token handling |
| Database API | REST or GraphQL generated from the schema, or typed functions | Express routes and validation per resource |
| Authorization | Row-level security, security rules, or permission rules | Middleware and query filters in every route |
| Storage | Buckets with per-object policies, signed URLs, image transforms | S3 plus presigned-URL endpoints |
| Realtime | Subscriptions to data changes, presence, broadcast | A WebSocket server and a pub/sub backplane |
| Functions | Serverless code for privileged or third-party work | Workers and API routes |
| Dashboard | Data browser, user admin, logs | Admin tools you write |

### Authorization moves into policies

With your own API, every request passes your code, which checks the
user's rights before touching data. With a BaaS the client reaches the
data service directly, so the **database or storage layer itself** must
refuse what the user may not do. Supabase does this with PostgreSQL
**row-level security (RLS)**:

![Diagram: the browser using supabase-js sends GET /rest/v1/tasks?project_id=eq.p1 with the user's JWT and the publishable key; the API gateway checks the key and the JWT signature; PostgREST turns the URL into SQL and runs it as the authenticated role with the JWT claims available; in PostgreSQL the RLS policy adds a condition that a membership exists for auth.uid() to every query on tasks; the response contains only tasks from projects the user belongs to, with other rows absent rather than refused with 403. A red box warns that the secret key maps to the service role and bypasses every policy, so it is used only in functions and servers. The same policies guard Realtime subscriptions, and Storage has its own policies on storage.objects.](rls-request-flow.svg)

Each option has its own version of the same idea:

| Option | Where the rules live |
|---|---|
| Supabase, Nhost | PostgreSQL RLS policies (Nhost through Hasura permission rules) |
| Firebase | Firebase Security Rules for Firestore, Realtime Database, and Storage |
| Appwrite | Permissions on databases, collections, documents, and buckets |
| PocketBase | API rules (filter expressions) per collection and action |
| Convex | Your TypeScript query and mutation functions: clients never query tables directly |
| AWS Amplify | Authorization rules on the data schema, enforced by AppSync |

Two consequences matter. A table without a policy is either wide open or
fully closed, depending on the product's default, so new tables need
review. And anything that needs a secret (charging a card, calling an
AI API, sending an email) must run in a function or server, never in
the client.

### The options

**Firebase** (Google) is the original BaaS: Firestore (a document
database with realtime listeners and offline sync; its Enterprise edition
adds MongoDB compatibility), the older Realtime Database, Authentication,
Cloud Storage for Firebase, Cloud Functions for Firebase, Hosting and App
Hosting, Cloud Messaging for push, and Firebase SQL Connect (formerly Data
Connect) for PostgreSQL on Cloud SQL. You manage data models and Security
Rules; Google manages everything else. Not self-hostable (local emulators
only). Typical use: mobile apps that need offline sync and push.

**Supabase** wraps a full PostgreSQL database with Auth, an
auto-generated REST API (PostgREST) and GraphQL, Storage, Realtime, and
Edge Functions (Deno). Because the core is plain Postgres, SQL, indexes,
extensions such as pgvector, and `pg_dump` all work, which gives the
clearest exit path of any BaaS. Self-hostable with Docker. Typical use:
web apps that want SQL and relational data without running a server.

**Appwrite** is an open-source (BSD-3-Clause) BaaS with Auth, Databases,
Storage, Functions, Messaging (email, SMS, push), Realtime, and Sites
for hosting, available as Appwrite Cloud or self-hosted with the same
features. Typical use: teams that want a Firebase-like product they can
run on their own servers.

**PocketBase** is a single Go binary with an embedded SQLite database,
auth, file storage, realtime subscriptions, and an admin UI, extendable
with Go or JavaScript hooks. You run it yourself on one server, so
scaling is vertical. Typical use: prototypes, internal tools, and small
apps on a VPS.

**Convex** is a reactive backend written in TypeScript: a
document-relational database with serializable transactions, **queries**
that re-run and push new results to subscribed clients over WebSockets,
**mutations** that are transactions retried automatically on conflict,
**actions** for network calls, and a scheduler. Hosted, or self-hosted
under the FSL licence. Typical use: collaborative, realtime TypeScript
apps.

**AWS Amplify Gen 2** is a TypeScript, code-first framework: you describe
auth, data, storage, and functions in `amplify/backend.ts`, and it
deploys Cognito, an AppSync GraphQL API with DynamoDB tables, S3, and
Lambda into your AWS account via the CDK. Gen 1 is labelled legacy.
Typical use: teams already on AWS that want BaaS speed with AWS
resources they own.

**Nhost** combines PostgreSQL, a Hasura GraphQL API, Auth, Storage, and
Node.js functions; it is MIT-licensed and self-hostable. Typical use:
GraphQL-first apps that want Postgres underneath.

### Options compared

| Option | What it is | You manage | Scaling | Pricing model | Free tier | Strengths | Weaknesses | Lock-in |
|---|---|---|---|---|---|---|---|---|
| Firebase | Google's BaaS on Firestore | Data model, Security Rules, functions | Automatic | Per operation (reads, writes), storage, egress, invocations | Spark plan (Storage and Functions need Blaze) | Offline sync, push, mobile SDKs | Per-read costs, NoSQL query limits | High |
| Supabase | Postgres plus Auth, Storage, Realtime, functions | Schema, RLS, compute size | Instance size per project, read replicas | Plan fee plus per-project compute and usage | 2 active projects, paused after a week idle | SQL, open source, Postgres exit | Single primary, RLS mistakes are costly | Low to medium |
| Appwrite | Open-source BaaS | Collections, permissions (and servers if self-hosted) | Managed, or your own | Cloud plans, or your servers | Yes on Cloud | Self-hostable, broad features | Own API and data model | Medium |
| PocketBase | One binary with SQLite | The server, backups, upgrades | Vertical only | Your VPS | Free software | Simplest possible stack | Pre-1.0, one node | Low |
| Convex | Reactive TypeScript backend | Functions and schema | Automatic | Usage: function calls, storage, bandwidth | Yes | Realtime by default, transactions | Its own query model and runtime | Medium to high |
| AWS Amplify Gen 2 | CDK-based framework on AWS | Backend definition in TypeScript | AWS services scale | The underlying AWS services | AWS Free Tier | Resources in your account | GraphQL and DynamoDB modelling, AWS-only | Medium |
| Nhost | Postgres plus Hasura GraphQL | Schema, permissions | Managed, or your own | Plans, or your servers | Yes | GraphQL with Postgres, MIT | Smaller community | Low to medium |
| Your own API | Express on containers or VMs | Everything above the platform | You design it | Compute, database, egress | Platform-dependent | Full control, any logic | You build and run it all | Lowest |

**Cheaper to more expensive** at small scale: PocketBase on one small
VPS < free tiers (Supabase pauses idle projects; Firebase's Spark lacks
Storage and Functions) < entry paid plans of Supabase, Appwrite, Nhost,
or Convex < a custom API with a managed database (more parts to pay
for). At large scale the order often flips: per-operation and per-user
pricing grows linearly with usage, while a tuned API on committed
compute grows in steps, so price your expected reads, writes, active
users, and egress before committing.

## When to use and when not to use

A BaaS beats a custom Express API when the app is mostly data plus
auth: CRUD screens, dashboards, mobile apps, internal tools, MVPs, and
realtime collaboration, especially with a small team. It hurts when the
logic is the product (multi-step workflows across services, complex
pricing, heavy validation), when compliance requires contracts, audit
controls, or data locations the provider cannot offer, when access
patterns are chatty enough that per-operation pricing explodes, and for
long-running jobs or heavy reporting.

A common middle path: use the BaaS for auth and storage, and keep a
small API (or BaaS functions) for business rules, so each rule lives in
exactly one place.

### Which to choose

| Situation | Pick | Runner-up | Why |
|---|---|---|---|
| Side project | Supabase free plan or PocketBase on a small VPS | Firebase Spark | Auth, data, and files in an afternoon; little or no bill |
| Early startup | Supabase | Firebase for mobile-first products | SQL and an exit to plain Postgres keep options open |
| Steady high traffic | Your own API on a managed database | Supabase on larger compute with read replicas | Per-operation pricing at scale; logic in testable code |
| Spiky traffic | Firebase or Convex | Supabase with connection pooling | Fully managed scaling without capacity planning |
| Global audience | Firebase (multi-region Firestore) or a CDN in front of any BaaS | Your own API in several regions | Single-region databases add latency far away |
| Compliance-heavy | Your own API on a hyperscaler under its contracts | A self-hosted BaaS (Supabase, Appwrite) in your own account | You control data location, audit, and contracts |
| Heavy egress, large files | Your own object storage behind a CDN, BaaS for auth only | Supabase Storage behind a CDN | BaaS egress quotas are small |
| Team with no ops people | Supabase or Firebase | Convex | Nothing to patch, scale, or back up yourself |

![Diagram: decision tree for choosing a backend. If there is complex business logic, heavy integrations, or long jobs, write your own API such as Express in containers, using a BaaS only for auth or files. Otherwise, if it is a mobile app needing offline sync and push, choose Firebase. Otherwise, if you are already all-in on AWS, choose AWS Amplify Gen 2, which creates Cognito, AppSync, and DynamoDB in your account. Otherwise, if it is a reactive TypeScript app with live data everywhere, choose Convex. Otherwise, if it must be self-hosted, choose Appwrite or self-hosted Supabase, or PocketBase for a small single-server app. Otherwise the default is Supabase, with SQL and a plain Postgres exit, or Nhost for GraphQL. On every branch, model the cost at the expected scale and keep each business rule in one place.](baas-decision-tree.svg)

## Practical examples

### TaskFlow on Supabase: schema and policies

The rule "members can read and add tasks in their projects" becomes RLS
policies. `(select auth.uid())` is wrapped in a subquery so Postgres
evaluates it once per statement instead of once per row:

```sql
-- supabase/migrations/20261128120000_taskflow.sql: projects, members, and tasks with row-level security
create table public.projects (
  id uuid primary key default gen_random_uuid(),
  name text not null,
  created_at timestamptz not null default now()
);

create table public.project_members (
  project_id uuid not null references public.projects (id) on delete cascade,
  user_id uuid not null references auth.users (id) on delete cascade,
  role text not null default 'member' check (role in ('owner', 'member')),
  primary key (project_id, user_id)
);

create table public.tasks (
  id uuid primary key default gen_random_uuid(),
  project_id uuid not null references public.projects (id) on delete cascade,
  title text not null check (char_length(title) between 1 and 200),
  done boolean not null default false,
  created_by uuid not null default auth.uid() references auth.users (id),
  created_at timestamptz not null default now()
);
create index tasks_project_created_idx on public.tasks (project_id, created_at desc);

alter table public.projects enable row level security;
alter table public.project_members enable row level security;
alter table public.tasks enable row level security;

-- A user sees only their own memberships
create policy "own memberships" on public.project_members
  for select to authenticated
  using (user_id = (select auth.uid()));

-- Members read their projects
create policy "members read projects" on public.projects
  for select to authenticated
  using (exists (select 1 from public.project_members m
                 where m.project_id = projects.id and m.user_id = (select auth.uid())));

-- Members read, add, and update tasks in their projects
create policy "members read tasks" on public.tasks
  for select to authenticated
  using (exists (select 1 from public.project_members m
                 where m.project_id = tasks.project_id and m.user_id = (select auth.uid())));

create policy "members add tasks" on public.tasks
  for insert to authenticated
  with check (created_by = (select auth.uid())
              and exists (select 1 from public.project_members m
                          where m.project_id = tasks.project_id and m.user_id = (select auth.uid())));

create policy "members update tasks" on public.tasks
  for update to authenticated
  using (exists (select 1 from public.project_members m
                 where m.project_id = tasks.project_id and m.user_id = (select auth.uid())))
  with check (exists (select 1 from public.project_members m
                      where m.project_id = tasks.project_id and m.user_id = (select auth.uid())));

-- Policies cannot compare old and new rows, so limit which columns members
-- may change: never created_by, project_id, or created_at
revoke update on public.tasks from authenticated;
grant update (title, done) on public.tasks to authenticated;

-- Stream changes to subscribed clients (Realtime still applies the policies above)
alter publication supabase_realtime add table public.tasks;
```

All 13 statements parse with PostgreSQL's own parser (checked with
pglast 8.9). Deletes have no policy, so with RLS enabled nobody can
delete tasks through the API until you add one.

### The browser side

```js
// src/data/tasks.js: TaskFlow Web talks to Supabase directly; row-level security decides what it sees
import { createClient } from "@supabase/supabase-js";

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_PUBLISHABLE_KEY, // safe in the browser; never the secret key
);

export async function listTasks(projectId) {
  const { data, error } = await supabase
    .from("tasks")
    .select("id, title, done, created_at")
    .eq("project_id", projectId)
    .order("created_at", { ascending: false })
    .limit(100);
  if (error) throw error;
  return data; // rows of projects the user is not a member of are simply absent
}

export async function addTask(projectId, title) {
  const { data, error } = await supabase
    .from("tasks")
    .insert({ project_id: projectId, title })
    .select()
    .single();
  if (error) throw error; // a non-member gets a row-level security violation
  return data;
}

export function watchTasks(projectId, onChange) {
  return supabase
    .channel(`tasks:${projectId}`)
    .on(
      "postgres_changes",
      { event: "*", schema: "public", table: "tasks", filter: `project_id=eq.${projectId}` },
      (payload) => onChange(payload),
    )
    .subscribe();
}
```

Checked against `@supabase/supabase-js` 2.119: `listTasks` becomes
`GET /rest/v1/tasks?select=id,title,done,created_at&project_id=eq.<id>&order=created_at.desc&limit=100`.

### The same rule in TaskFlow's own API

```js
// src/routes/tasks.js: the same rule in TaskFlow's own API (Express 5, MongoDB driver)
import { Router } from "express";
import { ObjectId } from "mongodb";
import { db } from "../db.js";
import { requireUser } from "../auth.js"; // verifies the session JWT and sets req.user

export const tasks = Router();

async function isMember(projectId, userId) {
  return Boolean(await db.collection("project_members").findOne({ projectId, userId }));
}

// A malformed ID is "not found", not a 500 from the ObjectId constructor
function parseId(value) {
  return /^[0-9a-f]{24}$/i.test(value) ? new ObjectId(value) : null;
}

tasks.get("/projects/:projectId/tasks", requireUser, async (req, res) => {
  const projectId = parseId(req.params.projectId);
  if (!projectId || !(await isMember(projectId, req.user.id))) return res.status(404).json({ error: "not found" });
  const rows = await db.collection("tasks")
    .find({ projectId }, { projection: { title: 1, done: 1, createdAt: 1 } })
    .sort({ createdAt: -1 }).limit(100).toArray();
  res.json(rows);
});

tasks.post("/projects/:projectId/tasks", requireUser, async (req, res) => {
  const projectId = parseId(req.params.projectId);
  const title = String(req.body?.title ?? "").trim();
  if (title.length < 1 || title.length > 200) return res.status(400).json({ error: "title must be 1-200 characters" });
  if (!projectId || !(await isMember(projectId, req.user.id))) return res.status(404).json({ error: "not found" });
  const task = { projectId, title, done: false, createdBy: req.user.id, createdAt: new Date() };
  const { insertedId } = await db.collection("tasks").insertOne(task);
  res.status(201).json({ _id: insertedId, ...task });
});
```

| | Supabase | Own API |
|---|---|---|
| Where the rule lives | Three SQL policies | `isMember` in every route |
| What you run | Nothing (or self-hosted Supabase) | API servers, auth, WebSocket server for live updates |
| Live updates | One `channel()` call | A WebSocket server and a backplane |
| Testing the rule | SQL tests with different `auth.uid()` values (for example pgTAP) | Unit and integration tests in Node |
| Moving away | `pg_dump` to any Postgres, then rewrite client calls into an API | Already portable |

## Best practices

- Enable RLS (or the equivalent rules) on every table and bucket, and add
  a CI check that fails when a table has none.
- Ship only the publishable or client key to browsers; keep secret and
  service keys in functions or servers, and rotate them if they leak.
- Test policies as code: log in as two different users and assert what
  each can and cannot see.
- Put business rules that need secrets, payments, or multiple steps in
  functions, and call them from the client.
- Index the columns that policies filter on; a policy runs on every
  query.
- Model costs from expected reads, writes, active users, and egress
  before launch, and set spend caps and budget alerts.
- Keep an exit plan: regular exports, and data in portable formats.

## In production

- **Users see other people's data.** *Detect:* a support report or an
  audit query as a second user. *Cause:* a table without RLS, a policy
  that uses `true`, or a secret key in the client bundle. *Fix:* enable
  RLS, write membership-based policies, rotate the leaked key, and add
  policy tests.
- **Legitimate inserts fail with a row-level security violation.**
  *Detect:* `new row violates row-level security policy` errors.
  *Cause:* the `with check` clause rejects the row (for example
  `created_by` not set to the caller). *Fix:* align defaults and policy,
  and test with real user tokens.
- **The bill jumps with flat traffic.** *Detect:* reads per day climbing
  in usage reports. *Cause:* listeners or queries re-reading whole
  collections, polling, or a render loop. *Fix:* narrow queries and
  listeners, paginate, cache, and set budgets.
- **A free project stops answering.** *Detect:* the dashboard shows the
  project paused. *Cause:* Supabase pauses free projects after a week
  of inactivity. *Fix:* move anything real to a paid plan.
- **Queries slow down as tables grow.** *Detect:* slow-query logs show
  sequential scans inside policy subqueries. *Cause:* missing indexes on
  membership columns. *Fix:* index `(project_id, user_id)` and the
  filtered columns; wrap `auth.uid()` in a subquery.
- **An upgrade breaks the app.** *Detect:* errors after a client or
  server version bump. *Cause:* breaking changes, common in pre-1.0
  products such as PocketBase, or deprecated keys. *Fix:* pin versions,
  read release notes, and test upgrades in staging.

## Important terminology

- **BaaS:** a hosted bundle of auth, database API, storage, realtime, and
  functions used directly from clients.
- **Row-level security (RLS):** PostgreSQL policies that filter or reject
  rows per user on every query.
- **Security Rules:** Firebase's rule language for Firestore, Realtime
  Database, and Storage.
- **Publishable and secret keys:** Supabase's client-safe key and its
  server-only key that bypasses RLS.
- **PostgREST:** the server that turns Postgres tables into a REST API.
- **Reactive query:** a query whose results are pushed again whenever its
  data changes (Convex, Firestore listeners).
- **Spark and Blaze:** Firebase's free plan and its pay-as-you-go plan.
- **Exit path:** how you would move data and logic off the product.

## Common mistakes and misconceptions

- Treating the client as trusted because it uses an official SDK; with a
  BaaS, policies are the only guard.
- Putting the secret or service key in a frontend environment variable.
- Splitting one business rule between client code, policies, and
  functions, so no one place is correct.
- Assuming "serverless" means unlimited and free; quotas, pauses, and
  per-operation pricing apply.
- Choosing a BaaS for a workflow-heavy product and fighting it for
  every feature.

## Revision questions

1. What does a BaaS replace in a typical Express and MongoDB stack, and
   what does it not replace?
2. Why must authorization move into the database or storage layer when
   clients talk to a BaaS directly?
3. Explain how a Supabase request with a user JWT ends up returning only
   that user's rows. What happens with the secret key instead?
4. Compare Firebase, Supabase, and Convex on data model, self-hosting,
   and exit path.
5. A project list page shows 50 tasks through a live listener. 2,000
   users open it 10 times a day. How many document reads is that per
   day, and how does it compare with Firestore's free 50,000 reads a
   day? (Answer: 50 x 10 x 2,000 = 1,000,000 reads a day, twenty times
   the free quota, before counting updates.)
6. When would you keep your own API and use a BaaS only for auth and
   files?
7. Why do Supabase docs recommend `(select auth.uid())` in policies, and
   which indexes do membership policies need?
8. Which BaaS options can you self-host, and what does each cost you to
   run?

## Further learning

- [Supabase: Row Level Security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [Firebase: Security Rules](https://firebase.google.com/docs/rules)
- [Convex: How Convex works](https://docs.convex.dev/understanding/)
- [Appwrite documentation](https://appwrite.io/docs)
- [PocketBase documentation](https://pocketbase.io/docs/)
- [AWS Amplify Gen 2 documentation](https://docs.amplify.aws/)
- [Nhost on GitHub](https://github.com/nhost/nhost)
- Next: [where to run databases, caches, queues and search](managed-backing-services.md). Back to the [cloud providers overview](../cloud-providers.md).
