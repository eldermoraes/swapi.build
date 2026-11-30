# CLAUDE.md

swapi.build — Star Wars API (Quarkus 3 / Java 25, native image) with a Quinoa/Vite
frontend, served as a native executable on a self-hosted Oracle Cloud server (systemd
behind Caddy), with DNS-only records on Cloudflare. Also serves an MCP server
(Streamable HTTP) at `/mcp`.

## Development cycle (in this order — do not skip steps)

1. **Brainstorm / spec** — explore, verify assumptions in code, write spec to
   `docs/superpowers/specs/`. **This directory is local-only and gitignored on
   purpose** (decided 2026-08-04): specs and plans are process artifacts that rot
   once the code moves on — the code and git history are the record of what
   shipped. Never remove `docs/superpowers/` from `.gitignore` or commit files
   from it.
2. **User approval** of the spec. No implementation before this.
3. **Implementation plan** — `docs/superpowers/plans/` (local-only, same rule as
   the specs), then user approval.
4. **Branch** — never implement directly on `main`.
5. **TDD** — failing test first, then implementation. Run the full suite before
   every commit.
6. **Merge** — ask the user (PR / keep branch). `main` only takes a pull
   request whose `build` check passed (ruleset below), so a local merge cannot
   be pushed. Run the suite again on the merged result.
7. **Release** — only if the change carries a version bump: changelog entry →
   annotated tag → GitHub Release, per `docs/RELEASE.md`.
8. **Push** — `git push` publishes commits (and tags) only. **It does not deploy.**
   Publishing the **GitHub Release** is what deploys: it triggers
   `.github/workflows/native-binary.yml`.
9. **Deploy** — that workflow runs `docs/DEPLOY.md` for you: suite → native
   binary attached to the Release → manual approval (environment `production`)
   → `swapi-update` on the host over SSH → probes on `swapi.build` and
   `www.swapi.build`. Manual fallback: `docs/DEPLOY.md`, "Updating the version
   on the host".
10. **Post-deploy verification** — step 9 of `docs/RELEASE.md`.
11. **Delete the branch** — as soon as the post-deploy verification passes,
    delete the head branch of every pull request that release shipped, on
    GitHub and locally (`docs/RELEASE.md`, step 9). A pull request merged
    without a version bump is not in production yet: its branch goes when
    the release that ships it is verified. A closed, unmerged pull request's
    branch is deleted when it is closed. Never delete a branch whose tip is not
    the head its pull request merged.

## Non-negotiable facts

- **Nothing of this project runs on Vercel** (decided 2026-10-19). Production
  moved to the self-hosted origin that day, and the Vercel deploy pipeline and
  `Dockerfile.vercel` were removed. Do not reintroduce them. The one exception
  is the root `vercel.json` (`git.deploymentEnabled: false`): the repository is
  still connected to the old Vercel project through the Vercel GitHub app, and
  without that file every push starts a Vercel deployment (seen on PR #25).
  It stays until the repository is disconnected on the Vercel side;
  `scripts/vercel-git-off.test.sh` guards it in CI.
- **There is no commit-push auto-deploy.** Only a published Release deploys,
  through `native-binary.yml`, and its `deploy` job waits for manual approval
  (environment `production`). The job reaches the host as the `deploy` user,
  whose key can only run the forced command `swapi-deploy-gate`
  (`scripts/swapi-deploy-gate.sh`, tested by `scripts/swapi-deploy-gate.test.sh`
  in CI): it accepts exactly `update vX.Y.Z <sha256>` and calls
  `sudo swapi-update`. Never loosen that pattern or give the key a shell.
- **`main` is protected by the GitHub ruleset `main`** (2026-11-12, Settings →
  Rules → Rulesets): no deletion, no force push, every change through a pull
  request (no approval required), and the `build` check (`ci.yml`, backend
  suite + Vitest) green before the merge. Nobody bypasses it, admins included:
  never push to `main` directly, never add a bypass actor or drop the CI
  check. Tags are not covered, so tagging `main` after the merge
  (`docs/RELEASE.md`) is unchanged. Renaming the `build` job of `ci.yml`
  blocks every merge until the ruleset names the new check.
- **One measurement script, no trackers.** The only third-party script is the
  Cloudflare Web Analytics beacon (no cookie, no local storage), injected by the
  server (`WebAnalytics.java`, through `SeoRoutes`) only when
  `CF_WEB_ANALYTICS_TOKEN` is set on the host; the frontend itself loads none.
  Vercel Web Analytics and Speed Insights were removed (2026-10-19) and must not
  come back. `no-tracking.test.ts` fails on a `@vercel/` package, a `/_vercel/`
  script, a known tracker, `document.cookie` or a third-party script in
  `index.html`. Server-side usage counting (`com.eldermoraes.stats`) keeps only
  route templates, counts and server times (count, sum, sum of squares, min,
  max and a fixed-bucket histogram, never a single request's time) per UTC hour
  (14 days) and per UTC day (60 days), never anything about the client; the
  timing filter is the counting filter (`RouteCountingFilter`), so a route is
  timed exactly when it is counted. It is public at `/api/stats` and on the
  `/stats` page. The counters are snapshotted to the systemd state directory
  (`STATE_DIRECTORY`, `/var/lib/swapi`) when the host provides one, and stay in
  memory only otherwise; the snapshot reader accepts only templates
  `RouteNormalizer` produces. The privacy page describes both. `/api/stats`
  serves the view of each window again for up to 60 s (`StatsViewMemo`,
  `swapi.stats.view-lifetime`; zero in the tests except
  `StatsViewLifetimeTest`), with `max-age` reduced by the view's age.
- **Self-hosted origin.** `native-binary.yml` attaches the linux/amd64 native
  binary to each published Release (UBI9 builder, glibc ≤ 2.35 checked); the
  host runbook, the deploy user and the rollback live in `docs/DEPLOY.md`,
  "Self-hosted origin on Oracle Cloud". Probes use
  `scripts/verify-deploy.sh origin <host>`.
- **Tests:** `cd swapi-app && ./mvnw test` (backend) and
  `cd swapi-app/src/main/webui && npm test` (Vitest, frontend). **CI runs both.**
  Quinoa's `vite build` bundles the frontend during `./mvnw package` but never
  tests it, so the separate Vitest step in `.github/workflows/ci.yml` is the only
  thing making the frontend guards a gate — without it they pass locally and
  block nothing. That step reads the Node version from `application.properties`;
  never pin a second copy in the workflow. Never run `mvn clean` while dev mode
  is running. Test HTTP port is 8081.
- **A version bump is a release.** Bump → `CHANGELOG.md` entry → annotated tag →
  GitHub Release → deploy, per `docs/RELEASE.md`. `ChangelogVersionTest` fails the
  suite if the pom version has no changelog section, and `OpenApiVersionTest` fails
  if `/openapi.json` stops advertising the pom version. Tags point at the **last**
  commit of a version line, never at the bump commit.
- **Successful GETs return HTTP 200; nonexistent ids return 404.** This holds for
  the site pages too: an unknown page or entity answers 404 (`SeoRoutes`), and
  Quinoa's SPA routing stays off. A conditional request is the exception: a
  page, a Markdown copy and `/llms-full.txt` carry a strong `ETag` (a digest of
  the bytes sent, `TaggedBody`), and a GET or HEAD whose `If-None-Match` names
  it answers 304 with no body (2.16.0+). A 404, a 503 or a redirect never carries
  an `ETag`, and `/api` has no validators.
- **Page metadata has one source**: `swapi-app/src/main/resources/seo/site.json`,
  read by `SeoMetadataRegistry` and by `seo.ts`/`routes.ts`; the client never
  rewrites the head on the first load. Record addresses become indexable one type
  per release (`indexable` in that file), each gated on Search Console coverage;
  `/api/*` answers `X-Robots-Tag: noindex`, never the HTML (and the non-indexable
  Markdown copies and `/llms-full.txt`).
- **Server-rendered pages have one source**: the Qute templates in
  `swapi-app/src/main/resources/templates/ssr/` draw the `<main>` of every page
  marked `ssr` in `seo/site.json`; the client adopts it on the first load (never
  redraws it when the `data-ssr-*` marker matches the route) and fetches the
  document on later navigations (a first load without the marker never fetches
  or reloads). Templates never use `raw` or `safe`, and Java never builds a
  `RawString`. Code that renders an entity sets `RequestBaseUrl` and restores the
  previous value. `swapi.public-base-url` is the **API** base
  (`https://host/api`); the site root is derived from it.
- **The Markdown copies come from the drawn `<main>`** (2.14.0,
  `seo/md/MarkdownCopies` and `MarkdownFromHtml`), never from a template of their
  own: only a page whose `<main>` the server draws has one (its address plus
  `.md`, the home's is `/index.html.md`), with the same indexing as its HTML (the
  `noindex` and the canonical of its `SeoMetadata`). A copy is never chosen by the
  `Accept` header. Decoration that is not content is marked `data-md="skip"`.
  A paragraph shown with `white-space: pre-line` is marked `data-md="lines"`
  (2.16.0, `MarkdownFromHtml`) so its copy keeps the lines and paragraphs.
- **The FAQ text lives in `seo/faq.json`** (2.15.0, `FaqFile`), never in the
  template: no HTML in the file, and counts of the data are markers
  (`{count:people}`). Every fact about another API is a comparison cell with a
  value, an https source and the day it was checked; a value without a source
  is "not published" or "none found", never an estimate. `FaqFile` refuses at
  load (2.16.0) an answer that names the API of another comparison column, a
  question or answer that writes a count of records as a literal, and a top
  `checkedOn` that is not the oldest cell date. Availability is not
  compared: the table has a "Public status page" row, and swapi.build's own
  monitor count is prose in one answer, recalculated when the FAQ changes. Never
  repeat what one third party says about another, and never say or suggest that
  another API is not working (`ForbiddenClaims` in the tests).
  `FaqFileTest.shippedFactsAreAtMost180DaysOld` stops a release when a fact is
  older than 180 days, on purpose: the fix is to check the facts again and update
  their dates (`docs/RELEASE.md`).
- **Container tooling is `podman`** (`/opt/podman/bin`), not `docker`. The podman
  machine needs 8 GB for local native builds.
- **MCP serves stateful and stateless clients on the same `/mcp` endpoint.**
  Streamable HTTP only. `quarkus.mcp.server.http.streamable.auto-init=true`
  serves an unknown or missing `Mcp-Session-Id` with a throwaway session
  instead of 404ing. It was introduced because Vercel had no session affinity;
  on the single self-hosted instance it still keeps a client working after a
  restart drops its session. A genuine `initialize` still creates a
  real session that lives in one instance's heap until idle:
  `quarkus.mcp.server.connection-idle-timeout=2m` (the extension's default is
  30 min), swept every minute, so two to three minutes after its last use. A
  dropped id is served like one from before a restart
  (`McpSessionIdleTimeoutTest`).
  `GET /mcp` answers 405 (no server→client stream) and `DELETE` answers 204,
  always, and frees the session it names when the process holds it
  (`McpDeleteSessionTest`).
  The legacy HTTP+SSE transport (`/mcp/sse`) is rejected on purpose. Never
  reintroduce session-affine state, and never depend on the legacy transport.
  The server sends no notifications (the data never changes), so
  `McpTransportFilter` (2.12.1+) reads the POST body before the extension and
  answers `subscriptions/listen` itself, at once, with `-32601` (the extension
  would keep an SSE stream open with no limit) under HTTP 200 in both eras
  (2.17.0). 2.16.1 alone answered 404 when stateless, as the 2026-07-28 spec
  and extension 2.1.0 answer a method the server does not implement; the 200
  departs from the spec on purpose, because Claude Code 2.1.331 reads a 404 on
  its listen as a dropped connection and closes "with errors"
  (`statelessListenIsRefusedWith200UnlikeAnUnknownStatelessMethod`). Claude
  Code and the Inspector sent that listen on connect because the server
  advertised `resources.listChanged`; since 2.17.2 it advertises
  `resources: {subscribe: true}`, `tools: {}`, `prompts: {}` (plus `logging`
  and the skills extension) in every revision, and they no longer send it
  (`McpCapabilitiesTest`, and the `listChanged` probes of `native-smoke.sh`
  and `verify-deploy.sh`). The extension adds `listChanged` at build time
  when any bean has an injection point of one of its managers
  (`ResourceManager`, `ToolManager`, `PromptManager`,
  `ResourceTemplateManager`), `Instance<>` and `Provider<>` of them included:
  never inject one, in `src/main` or in a test of the default profile; look
  it up with `Arc.container().instance(...)` (`SwapiResources`,
  `SwapiSkills`, `McpTransportFilter`). `subscribe` stays advertised (the
  extension adds it whenever a resource exists, with no switch). The listen
  and the session subscribe keep their answers, for a client that sends them
  anyway and for a rollback. It also
  answers `resources/subscribe` / `unsubscribe` of the session era, with or
  without `Mcp-Session-Id` (auto-init gives one), without recording anything
  (extension 2.1.0 would keep one subscriber per session and URI until the
  session closes, for notifications that never come). Stateless subscribe,
  and a subscribe with an unsupported protocol version or `Accept`, go on to
  the extension (`-32601` with HTTP 404 / `400`, nothing kept). A stateless
  request must carry the `MCP-Protocol-Version` header: extension 2.1.0
  refuses one without it (400, `-32020`), and the filter answers a listen
  with wrong version headers (missing, different from `_meta`, unsupported)
  with the extension's own 400, compared byte for byte in
  `listenWithWrongVersionHeadersIsRefusedLikeAnyOtherMethod`. The body `method` wins over the
  `Mcp-Method` header. Every JSON-RPC batch (a JSON array), whatever it
  carries, gets one answer from the filter, without looking inside it: HTTP
  400, `-32600`, `id` null, counted once. The extension refuses arrays only as
  a side effect of a cast (200 with `-32700`, or a bare 400 without the
  transport's `Accept`), not by contract: never let an array reach it
  (`theExtensionItselfStillRefusesABatch` fails the day its POST handler stops
  answering one with `-32700`).
  `quarkus.http.limits.max-body-size=256K` bounds the
  double decode on the event loop. `McpListenLimitTest` guards it; never let a
  POST to `/mcp` open a stream that waits for notifications.
- **No POST to `/mcp` goes unanswered or leaves state in the extension
  (2.17.1).** Extension 2.1.0 reads request fields with unchecked casts: some
  malformed requests got HTTP 500 with a stack trace, and a few never got an
  answer and left state in its heap (its set of requests in progress, the
  auto-init session, a request context) until a restart. `McpTransportFilter`
  refuses those shapes itself (`McpRequestShape`): `-32602` naming the field
  (`-32600`, id null, for a JSON `null` body and for an `id` that is neither
  a string nor a number), and `202` without a session for
  a body shaped like a response (this server never sends a request to a
  client). Status as the extension's nearest answer: 200 in the session era;
  stateless, 400 for `params`/`_meta` and 200 for a method's own fields. A
  request the extension refuses first and cleanly (Accept, version headers,
  stateless headers and `_meta` members, `jsonrpc`, method) keeps the
  extension's answer; the shape checks run after the version logic. Where
  the extension would log that refusal at every request, the client's text
  unescaped in some (2.17.2: a body that is not a JSON object, an Accept
  without both types, a cursor that does not decode), the filter writes the
  same answer itself, status and body, compared with the extension's in a
  test (`McpExtensionLogGuardTest`, which also fails the day the extension
  stops logging one), and logs it once per kind per minute. A
  `notifications/cancelled` that the extension would reach is answered by
  the filter (202, or 200 with no body when it carries an `id`, as the
  extension answers) and never reaches the extension: no answer here lasts
  long enough to cancel, and nothing here reads a cancellation. A cancel the
  extension refuses first keeps that refusal; a future long-running
  operation needs an explicit exception here, as for the deadline. A POST
  whose body never arrives whole (connection closed mid-body, malformed
  chunk) is logged the same way by the filter's failure handler, not by
  Quarkus's error handler, and gets no answer, as before
  (`McpIncompleteBodyTest`). A form body (`application/x-www-form-urlencoded`
  or `multipart/form-data`) that the body handler's form decoder refuses as
  it reads it (a bad escape, too many fields, a field or attribute over
  `quarkus.http.limits`, a part it cannot read) is answered there too, with
  the body handler's 400 and no body (Quarkus's error page carried only a
  random error id), logged the same way. No malformed request to `/mcp` makes
  the server log a line per request; only a defect of the server does (an
  `ERROR`, on purpose, like the `VertxCoreRecorder` line). `McpRequestMutationTest`
  fails on any `WARN` that is not the filter's, and the native smoke on any
  `WARN` or `ERROR` outside its short list. Checks are on types, on
  fields every supported revision requires and the extension fails without,
  and on one value (an icon `theme`); never on extra members, and never on
  what the extension already serves (an `initialize` without `capabilities`
  is answered). The list is derived from the extension's source, not from
  trying requests: **at every extension upgrade, read its source again** (the
  paths are in `McpRequestShape`); `McpExtensionShapeGuardTest` fails when the
  extension starts to handle a shape itself, and `McpMalformedRequestTest`
  checks every shape in three eras, including that the extension's
  `ongoingRequests` and `ConnectionManager` are unchanged.
  `McpRequestMutationTest` does not trust that list: it takes a full valid
  request of every method served, in the three eras, mutates every member at
  every depth (removed, null, each JSON type) and requires an answer within a
  second, no 5xx, no exception in the router, no `WARN` or above in the log
  but the filter's (2.17.2; a seed logs nothing above `INFO`), no
  deadline answer and no state left; a shape it finds becomes an explicit case
  of the matrix. The net under it:
  every POST passed on to the extension gets a deadline,
  `swapi.mcp.response-deadline=10s` (`-32603` with the id, or a reset if the
  head was written; one timer, cancelled when the response ends), and a
  failure handler on `/mcp` answers an exception (status 500) as `-32603`
  instead of Quarkus's error page, leaving the extension's `ctx.fail` 400/404,
  the 413 and security failures alone (`McpResponseDeadlineTest`). The
  deadline frees the connection, not the extension's state. The same test
  has the real extension answer late (a tool registered through `ToolManager`
  for one test, never in production code), in a session and stateless: the
  client gets the deadline's `-32603`, the late write is dropped without a log
  line, the extension's state is released when the tool returns and the
  server goes on serving. No answer here
  takes more than milliseconds: a future long-running operation (Tasks, a slow
  tool) needs an explicit exception in the filter, never a larger deadline.
  Refusals, deadlines and failures log one `WARN` per kind per minute, no
  stack (`OncePerMinute`); `VertxCoreRecorder` is not silenced.
- **MCP surface (2.13.0+).** Four tools; `sw_get` takes an optional `expand`
  (relation names or `*` alone, at most 8, one level deep) and `sw_list` /
  `sw_search` an optional `fields` (at most 24, `url` always kept), both in
  `RecordExpansion`, over the JSON-B text. Without them the text is the 2.12.1
  one byte for byte: `McpGoldenTest` (goldens in `golden-2.12.1/`) guards it;
  never change the text of a call without the new arguments. Resources
  (`SwapiResources`): six indexes `swapi://<type>` and one concrete resource
  per record `swapi://<type>/<id>`, registered at startup so `resources/list`
  (one page, `quarkus.mcp.server.resources.page-size=300`) feeds the `@`
  picker of Claude Code, plus six templates that take only the canonical id.
  One prompt, `character_profile` (`SwapiPrompts`). Every tool and record
  resource read sets and restores `RequestBaseUrl` through
  `SwapiTools.withBaseUrl`. One skill (2.17.0+), `star-wars-research`, through
  the extension `io.modelcontextprotocol/skills` (`SwapiSkillsExtension`, no
  `directoryRead`): `skills/list` (one page, a `cursor` is `-32602`) and
  `skills/get` (only `skill://star-wars-research/SKILL.md`; any other URI is
  `-32602`), `ttlMs` 300000 and `cacheScope` `public`. Its two files
  (`mcp/skills/star-wars-research/`, `SKILL.md` and `references/relations.md`)
  are concrete `text/markdown` resources in `resources/list` (268 entries),
  read by `SwapiSkills` at startup from a fixed list of paths
  (`mcp/skills/**` in `quarkus.native.resources.includes`); the manifest's
  size and digest come from the same bytes `resources/read` serves, and the
  boot fails on a frontmatter other than a plain `name` and `description`.
  The server instructions point at the skill URI. `SwapiSkillsTest` checks
  what a client checks (size, SHA-256 and frontmatter of every file);
  `SwapiSkillsContentTest` fails when `references/relations.md` drifts from
  `RecordFields.relations` and the fields `fields` accepts. The skill files
  carry no URL or domain and no count of records, and speak only of this
  server's four tools. Changing one byte of a skill file asks every user who
  approved the skill to approve it again: say so in the changelog.
  Structured output (`outputSchema` / `structuredContent`) is postponed on
  purpose: after a rollback, a TypeScript SDK session that kept the schema
  rejects every answer until it reconnects.
- **Public base URL is discovered per request** (REST via `UriInfo`, MCP via
  `HttpServerRequest`, honoring `X-Forwarded-*`). `swapi.public-base-url` is an
  optional override only — never reintroduce a hardcoded domain default. When
  set, it is the **API** base (`https://host/api`): MCP and the pages derive the
  site root from it by dropping the final `/api`; REST ignores it.
- **Frontend design system:** tokens, components and the new-page checklist live
  in `swapi-app/src/main/webui/DESIGN.md`. New pages/features must follow it —
  tokens only, gold means action and cyan means data, and every action is a
  `.sw-pill`. "Tokens only" is enforced, not trusted: `tokens.test.ts` fails on
  any hex, `rgb()` or `hsl()` literal in a stylesheet other than `tokens.css`
  (the starfield's white alphas are the one documented exception), and it globs
  the stylesheets so a new file is policed the day it lands.

## Ports

- Dev: `5432` (`quarkus.http.port=${PORT:5432}`); Vite dev server: `5173` (proxied).
- Tests: `8081`.

## Agent skills

### Issue tracker

Issues live in this repo's GitHub Issues (`gh` CLI). See `docs/agents/issue-tracker.md`.

### Triage labels

Default vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` at the repo root and ADRs in `docs/adr/`. See `docs/agents/domain.md`.
