# Streakly

A habit tracker. You create goals ("run", "read"), check in on the days
you do them, and the app counts your streak — how many scheduled days in
a row you kept it up. Each cadence (daily, specific weekdays, or a weekly
quota) is counted in its own unit, and "today" is always the signed-in
user's own day, computed from their time zone.

This document describes how the codebase is put together: the three
pieces, how a request flows through them, the data model, the security
model, how to run it locally, and how the tests work. For the product
rules (what a streak means, what rest days do) see `PRODUCT.md`. For the
history of technical decisions and why each one was made, see
`DEV_NOTES.md`.

## The three pieces

Streakly is a TypeScript monorepo with three workspaces:

- **`apps/web`** — the website (Next.js + React). It holds no data of
  its own. Every data request it makes goes out as `/api/...` and is
  proxied straight through to the api (see `next.config.ts`).
- **`apps/api`** — the server (Hono, running on Bun). It is the only
  thing that touches the database (Postgres, via Prisma) and the only
  thing that knows how login works (Better Auth).
- **`packages/shared`** — plain logic and types both sides import:
  streak math, schedule rules, date/time-zone helpers, and the zod
  schemas used for form and request validation. Its one rule: it may
  only depend on `date-fns` and `zod` — no Prisma, no React, no
  Next.js. That restriction is what lets both the browser and the
  server use the exact same code for anything that isn't UI or
  storage.

![Streakly architecture: Browser calls apps/web, which proxies to apps/api, which reads/writes Postgres via Prisma; packages/shared is imported by both apps/web and apps/api](docs/architecture.png)

(Editable source: `docs/architecture.excalidraw`, open at
[excalidraw.com](https://excalidraw.com).)

The browser never talks to `apps/api` directly. It calls same-origin
paths on the website; Next's `rewrites()` forwards anything under
`/api/*` to the api's origin (`API_PROXY_URL`, default
`http://localhost:4000` in dev, the `api` container's address in
Docker). That keeps cookies same-site and means the web app never
needs CORS configuration.

Why split the server out of Next.js at all, instead of using Next's
own API routes? Because Streakly is meant to grow into a native app
(Expo) later, which needs an API that doesn't assume a Next.js
request/response cycle. A standalone Hono server is the thing that
API can call on day one.

## Request flow: checking in on a goal

1. The browser sends `POST /api/goals/:id/checkins` to check in, or
   `DELETE /api/goals/:id/checkins?date=...` to undo it, through
   `apiFetch` (`apps/web/src/lib/api-fetch.ts`). That helper also treats
   a 401 as "session expired" and redirects to `/sign-in` instead of
   surfacing an error. Each request says the state the user wants, so
   sending it twice changes nothing.
2. Next's rewrite forwards the request, cookies and all, to
   `apps/api`.
3. `apps/api/src/app.ts` gives the request an id for the access log
   (`lib/observability.ts`) and refuses bodies over 64 KiB, then routes it
   to `apps/api/src/routes/goals.ts`. Before any handler runs,
   `authenticateSession` (`lib/auth.ts`) resolves the session cookie via
   Better Auth and puts `userId` and the user's stored `timeZone` on the
   request context, and `goalRateLimit` (`lib/rate-limit.ts`) counts the
   request against that user's per-minute budget. No session means a 401
   before the request body is even looked at.
4. The handler accepts only `application/json` bodies and validates them
   against a zod schema from `packages/shared`, then calls into
   `lib/goals.ts`, which is the only code that talks to Prisma. Every
   query there is scoped by `userId`; there is no code path that can read
   another user's goals.
5. `computeStreaks` (`packages/shared/src/streaks.ts`) turns raw
   check-in rows into the streak numbers the card displays. This math
   runs **only** on the server; the browser receives finished numbers
   and only renders them, so the two sides can never disagree about
   what a streak is.
6. The response is plain JSON, with errors in one shape: `handleError`
   (`lib/observability.ts`) turns a thrown `HttpError` into
   `{ error }` with its status. Anything unexpected becomes a generic 500
   that carries the request id, so a user's screenshot matches one log
   line.

## Data model

Six tables, defined in `prisma/schema.prisma` (Postgres):

- **`Goal`** — one habit. Belongs to a `User` via `userId`. Carries its
  display info (name, color, icon, sort order) and its `schedule` —
  a single JSON column holding `null` (daily) or `{ type: "weekdays" |
  "weekly", ... }`, validated by a zod schema rather than split across
  columns.
- **`CheckIn`** — one day a goal was completed. No `userId` of its
  own: ownership flows through the goal it belongs to. Stored as a
  plain SQL date; the api converts to and from a `YYYY-MM-DD` string
  at the boundary so streak math never has to reason about time zones
  itself.
- **`User`, `Session`, `Account`, `Verification`** — owned by Better
  Auth, not hand-rolled. `Account` is one login *method* for a user
  (e.g. the `credential` row holding a password hash), not a billable
  entity — relevant if Streakly ever adds OAuth providers, since each
  one is just another `Account` row, no schema change. `User` also
  carries the browser-reported IANA `timezone`, which is what makes
  "today" mean the user's day rather than the server's.

IDs are server-generated Postgres UUIDs (`gen_random_uuid()`), not
auto-increment integers, so a goal or check-in's ID can't be guessed
or enumerated by incrementing it.

## Security

Streakly holds one kind of private data: each user's goals and check-ins.
Every path to that data goes through the api, one session check, and one
ownership rule. This section explains those controls and where each one
lives, so you can keep them intact when you add code.

### Trust boundaries

- **Browser to website.** Nothing from the browser is trusted. The website
  serves pages and proxies `/api/*`. It holds no data and no secrets, so its
  container needs no secret environment variables.
- **Website to api.** The proxy forwards the browser's request unchanged.
  The api reads the session cookie itself and trusts no header the proxy
  could have passed through. In production the api is reachable only on
  the private network (`DEPLOY.md`, step 4).
- **Api to Postgres.** Only `apps/api` has the database URL. An eslint rule
  (`no-restricted-imports` in `eslint.config.mjs`) fails lint if code in
  `apps/web` imports `@prisma/client`.

### Authentication and sessions

Better Auth (`apps/api/src/lib/auth.ts`) owns sign-up, sign-in, sessions
and password reset. App code never handles a password or a session token.
It reads only `session.user.id` and `session.user.timezone`.

- **Passwords.** Email and password only. Better Auth hashes passwords with
  scrypt. The minimum length is 10 characters (`MIN_PASSWORD_LENGTH` in
  `packages/shared/src/auth.ts`).
- **Session cookie.** `better-auth.session_token`, `HttpOnly` and
  `SameSite=Lax`. It gets `Secure` and the `__Secure-` prefix when
  `BETTER_AUTH_URL` starts with `https://`. `NODE_ENV` does not decide this.
- **Session check.** `authenticateSession` runs before every goal handler.
  It resolves the cookie through Better Auth and puts `userId` and
  `timeZone` on the request context. A request with no session gets 401
  before the api reads its body.
- **Password reset.** The emailed link works once and expires after one
  hour. A reset signs out every session (`revokeSessionsOnPasswordReset`).
  The reset link may only send the browser back to a trusted origin.
- **Password change.** The web app sends `revokeOtherSessions: true`, so
  other devices are signed out and this one stays signed in.
- **Disabled endpoints.** `/verify-password` and `/update-session` are
  turned off (`disabledPaths`). The web app never calls them, and no rate
  limit covered `/verify-password`.
- **Adding sign-in providers.** Google or GitHub sign-in is one more
  `Account` row per user, not a schema change.

### Authorization

There are no roles and no admin endpoints. One rule covers every goal
route: each query in `apps/api/src/lib/goals.ts` puts the session user's
id in its `where` clause.

- Reads use `where: { id, userId }`. Updates and deletes use
  `updateMany` and `deleteMany` with the same `where`, so the ownership
  check and the write are one query.
- `CheckIn` has no `userId` column. `requireOwnedGoal` checks the goal
  before any check-in is read or written.
- Another user's goal and a missing goal both answer 404, never 403, so a
  caller can't learn which ids exist. Ids are random UUIDs.
- `userId` comes from the typed context (`AuthEnv`). A misspelled key fails
  to compile. Without the type it would read `undefined`, and Prisma treats
  an `undefined` filter as "no filter", which would return every user's
  rows.

### Cross-site requests (CSRF and CORS)

The browser only ever calls its own origin, and the api sends no CORS
headers. A page on another site therefore can't read any response.

- **`/api/auth/*`.** Better Auth compares the `Origin` header with
  `BETTER_AUTH_URL` and `BETTER_AUTH_TRUSTED_ORIGINS`. A sign-in with no
  `Origin` gets 403. Better Auth skips this check under `NODE_ENV=test` by
  default. `disableOriginCheck: false` keeps it on, so the tests exercise
  it.
- **Goal routes.** `parseBody` (`apps/api/src/lib/http.ts`) reads only
  `application/json` bodies and answers 415 to anything else. A browser
  sends a form or `text/plain` body to another site without asking first,
  but it sends a JSON body, a `PATCH`, or a `DELETE` only after a CORS
  preflight. The api never grants one. The `SameSite=Lax` cookie is a
  second layer: browsers leave it off cross-site `fetch` requests.

### Input limits

The api validates goal request bodies with zod schemas from
`packages/shared`. The goal form validates with the same `CreateGoalSchema`,
and the auth forms read the same length constants, so the website and the
api can't disagree about what is valid.

| Input | Limit | Where |
| --- | --- | --- |
| Request body | 64 KiB, else 413 before any route runs | `MAX_BODY_BYTES`, `apps/api/src/app.ts` |
| Body type | `application/json` only, else 415 | `parseBody`, `apps/api/src/lib/http.ts` |
| Goal name | 1 to 80 characters | `CreateGoalSchema`, `packages/shared/src/goal-schemas.ts` |
| Goal description | up to 280 characters | same |
| Goals per user | 100 | `MAX_GOALS_PER_USER`, `apps/api/src/lib/goals.ts` |
| Ids in one reorder | 1 to 500 UUIDs | `MAX_REORDER_IDS`, `apps/api/src/routes/goals.ts` |
| Check-in date | a real day from 2000-01-01 to 2099-12-31, at most 2 days after the user's today | `DateKeySchema`; `MAX_DAYS_AHEAD` in the goals routes |
| User name | 80 characters | `MAX_NAME_LENGTH`, enforced by `limitProfileFields` in `lib/auth.ts` |
| Profile image URL | 2048 characters | `MAX_IMAGE_URL_LENGTH`, `lib/auth.ts` |
| Time zone | a valid IANA name, at most 64 characters | `TimeZoneSchema`, `packages/shared/src/timezone.ts` |

### Rate limits

| Requests | Limit per minute | Counted per | Where |
| --- | --- | --- | --- |
| `/sign-in/email`, `/sign-up/email`, `/change-password` | 5 | client IP | `customRules` in `lib/auth.ts` |
| `/request-password-reset` | 3 | client IP | same |
| Any other `/api/auth/*` | 100 | client IP | same |
| Goal reads (`GET`, `HEAD`) | 120 | user | `lib/rate-limit.ts`, `GOALS_READS_PER_MINUTE` |
| Goal writes | 60 | user | same, `GOALS_WRITES_PER_MINUTE` |

- **Client IP.** The client IP comes only from the header named in
  `CLIENT_IP_HEADER`, which the host's edge proxy overwrites. The api never
  reads `X-Forwarded-For`, because any client can set it. With the variable
  set to `none` or unset, every visitor shares one bucket. Production
  refuses to boot without it.
- **Separate buckets.** Reads and writes have separate buckets, so a burst
  of writes can't lock a user out of their own list.
- **Storage.** Both limiters keep their buckets in memory, per api
  instance. That is fine for one instance. Read `DEPLOY.md`, section 8,
  before you run two.
- **Tests.** The auth limiter is off under `NODE_ENV=test`. The goal
  limiter stays on, and its tests clear it with `resetGoalRateLimits()`.

### Secrets and configuration

- `.env` is gitignored, and `.env.example` is the committed template.
  `apps/api/test/env-example.test.ts` fails when the boot guard requires a
  variable that the template doesn't document. It also fails when the
  template contains something that looks like a real key.
- Outside `development` and `test`, the api refuses to boot unless all of
  these are set: `BETTER_AUTH_SECRET` (32+ characters), `BETTER_AUTH_URL`,
  `RESEND_API_KEY`, `EMAIL_FROM` and `CLIENT_IP_HEADER`
  (`lib/env-guard.ts`). An unset or unknown `NODE_ENV` counts as
  production. Without this guard Better Auth would sign sessions with a
  well-known dev secret.
- The compose database binds to `127.0.0.1` only, because its dev
  password is in the repo. Use those credentials nowhere else.
- `prisma/seed.ts` refuses to run with `NODE_ENV=production`.

### Browser security headers

`headers()` in `apps/web/next.config.ts` sends six headers on every
response:

- `Content-Security-Policy`
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy`
- `Permissions-Policy`
- `Strict-Transport-Security`

The CSP allows only same-origin scripts, styles, fonts, images and
`fetch` calls, and it blocks framing (`frame-ancestors 'none'`). It allows
`'unsafe-inline'` for scripts and styles, because Next injects inline
scripts and styles. Development builds also allow `'unsafe-eval'` for
`next dev`. `apps/web/src/lib/security-headers.test.ts` checks all of
this, including that a production policy never contains `'unsafe-eval'`.

The UI renders user text (goal names, descriptions) only through JSX, which
escapes it. Nothing in `apps/web/src` uses `dangerouslySetInnerHTML`.

### Errors and logs

- Every error answers in one JSON shape, `{ error }`. An unexpected error
  answers a generic 500 with a `requestId`. The message and stack stay in
  the server log.
- The access log writes one line per request: method, path, status,
  duration and request id. It never writes a body, a header, or a query
  string. Reset links carry their token in the query string.
- The api reuses a caller's `x-request-id` only when it matches
  `^[\w.-]{1,128}$`. Otherwise it generates a new UUID.
- The api sends the reset email without awaiting it. A reset request
  therefore takes the same time for a registered email and an unknown one.
  The email's HTML escapes the link.

### Containers

The api image runs as the `bun` user and the web image as `node`. Neither
runs as root. The api image applies migrations with `prisma migrate
deploy` before it starts serving.

### Known limits

These are accepted for now and documented in `DEPLOY.md`, section 8:

- Email verification is off.
- Sign-up reveals whether an email already has an account.
- Rate limits live in memory, per instance.
- The CSP allows `'unsafe-inline'`.

### Checklist for a new endpoint

1. Mount the route on `goalsCollection` or `goalResource` in
   `apps/api/src/routes/goals.ts`. That way `authenticateSession` and
   `goalRateLimit` already run. If you add a new router, mount those two
   middlewares once, on the outermost router only.
2. Read the body only through `parseBody(c, Schema)`. Give every string a
   `max()` in the schema in `packages/shared`.
3. Put `userId` in the `where` of every query in `apps/api/src/lib/goals.ts`.
   Throw `notFound()` for a missing or foreign record.
4. Throw an `HttpError` for an expected failure. Let anything else reach
   `handleError`.
5. Add api tests for the anonymous request (401), another user's id (404),
   and a bad body (400, 413 or 415).

## Running it locally

Requirements: Bun, Docker (for Postgres).

```
cp .env.example .env        # dev values for every variable
docker compose up -d        # starts Postgres only, on 127.0.0.1:5432
bun install
bun run db:migrate          # applies prisma/migrations
bun run dev                 # starts apps/web (which proxies to apps/api)
```

`apps/web`'s `dev` script only starts the website; run `apps/api`'s own
`dev` script (`bun run --cwd apps/api dev`) alongside it for the API to
have somewhere to proxy to. `.env` is never committed; `.env.example`
lists every variable with a dev value and says what production needs.

`docker compose --profile app up -d --build` additionally builds and
runs the production images (`apps/api/Dockerfile`, `apps/web/Dockerfile`)
against the same database, with the website on http://localhost:3100,
for testing the deployed shape locally.

## Testing

Four gates run locally and in CI (`.github/workflows/ci.yml`, one job each,
on every pull request and every push to `main`):

| Command | What it checks | Needs |
| --- | --- | --- |
| `bun run typecheck` | `tsc` over the repo root and `apps/web` | nothing |
| `bun run lint` | eslint, zero warnings allowed | nothing |
| `bun test packages apps/web` | unit tests: streak math, schedules, time zones, schemas, web helpers, security headers | nothing |
| `cd apps/api && bun run test` | api integration tests | Docker, with the `streakly-db-1` container running |

Unit tests sit next to the code they test, as `*.test.ts`. The api tests
are in `apps/api/test/`.

### How the api suite runs

- **No server.** Tests call `app.request()` on the real Hono app from
  `apps/api/src/app.ts`. A test request goes through the same middleware
  and error handler as a real one, but no port is opened.
- **Throwaway databases.** Each suite that needs Postgres creates its own
  database on the compose container with `docker exec streakly-db-1 psql`.
  It applies the schema and drops the database in `afterAll`. The suites
  use `streakly_test`, `streakly_auth_test`, `streakly_limits_test` and
  `streakly_ratelimit_test`. The dev database is never touched. Each suite
  reads an override URL from an environment variable at the top of its
  file.
- **`db push`, not migrations.** The throwaway databases get the schema
  through `prisma db push`, not the migration files. A broken migration
  won't fail the api suite. Run `bun run db:migrate` locally after you
  change `prisma/schema.prisma`.
- **`--isolate`.** Every test command runs with `--isolate`. Bun otherwise
  shares one module registry across test files, and the Prisma client stays
  bound to the database of whichever file imported it first. Without the
  flag, a suite could write into the dev database.
- **Time zone.** `goals.test.ts` runs with `TZ=America/Los_Angeles`.
  Date bugs that stay hidden on a UTC machine show up west of UTC. Set it
  in any new suite that tests dates.
- **`NODE_ENV=test`.** Under `NODE_ENV=test` the boot guard is skipped and
  the auth rate limiter is off. The origin check stays on.
- **Rate-limit keying.** `rate-limit.test.ts` needs the auth limiter on,
  which isn't possible inside the test process. It runs
  `test/support/rate-limit-probe.ts` as a child process with
  `NODE_ENV=development` and reads its results.
- **Typed test client.** `apps/api/test/test-api.ts` has one function per
  goal endpoint, typed with the `packages/shared` input types. A contract
  change then breaks compilation in the tests instead of failing at
  runtime. When you add an endpoint, add it there too.
- **Database-free suites.** These suites run without Postgres:
  `http-layer`, `env-guard`, `env-example`, `mailer` and `shutdown`.

The suite loads the root `.env`. `sendEmail` sends real email whenever
`RESEND_API_KEY` is set, so keep that variable out of your local `.env`.
If it is set, the password-reset tests send email. This command prints
`0` when the key is not set, and it never prints the value:

```
grep -cE '^RESEND_API_KEY=.+' .env
```

### CI

The `api` job starts Postgres with
`COMPOSE_PROJECT_NAME=streakly docker compose up -d db`. That project name
gives the container the name `streakly-db-1`, which the tests `docker exec`
into. The job writes a two-line `.env` (`DATABASE_URL`, `BETTER_AUTH_URL`)
and removes the database volume when it finishes.

## Further reading

- `PRODUCT.md` — what the app does and the rules a streak follows.
- `DEV_NOTES.md` — every architectural decision, in order, with the
  problem it solved and the PR it shipped in, plus the worst bugs so far.
- `DEPLOY.md` — the checklist for deploying: host requirements,
  environment variables, first-boot checks, known limits, rollback.
- `packages/shared/README.md` — the one-paragraph rule for that
  package.
