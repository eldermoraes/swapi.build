# Release runbook

Canonical release procedure. A release is a version number, a changelog entry, a
tag, a GitHub Release and a deploy — in that order. Deploying without the first
four is how a version reaches production undocumented.

Release bookkeeping is deliberately manual — no Release Please, no version-bump
automation: the only failure mode that actually happens (bumping the version and
forgetting the changelog) is caught by `ChangelogVersionTest` in the normal test
run. The **deploy pipeline**, however, is automated: publishing the GitHub
Release (step 7) triggers `.github/workflows/native-binary.yml` (suite → native
binary attached to the Release → manual approval → install on the self-hosted
origin → production probes). See `docs/DEPLOY.md`, "Automated deploy".

## 1. Pick the version

Semantic Versioning. A change to the **public contract is major**: the precedent
is 2.0.0, where successful `GET`s went from `202` to `200`, ids became record ids
and unknown ids started returning `404`. New endpoints or capabilities are minor.
Fixes and dependency patches are patch.

## 2. Bump the version

`swapi-app/pom.xml` → `<version>` of `swapi-app`. If the frontend
`src/main/webui/package.json` carries a version, align it (that is all 2.0.1 was).

## 3. Write the changelog entry

Promote `## [Unreleased]` content into a new `## [x.y.z] - YYYY-MM-DD` section in
`CHANGELOG.md`, keep an empty `Unreleased` above it, and add the compare link at
the bottom of the file:

```
[x.y.z]: https://github.com/eldermoraes/swapi.build/compare/v<previous>...vx.y.z
```

Categories: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security` only.
Infrastructure goes under `Changed`; development-dependency patches under
`Security`. Mark contract breaks as **Breaking** in the text.

## 4. Run the suite

```bash
cd swapi-app && ./mvnw test
cd src/main/webui && npm test
```

Maven never runs the frontend suite (Vitest); CI runs both. `ChangelogVersionTest` fails if steps 2 and 3 disagree. `OpenApiVersionTest` fails
if the published `info.version` stops matching the pom.
`FaqFileTest.shippedFactsAreAtMost180DaysOld` fails when a fact of the FAQ
comparison (`seo/faq.json`) was checked more than 180 days ago, even in a release
that does not touch the FAQ: check each cell again (content type and body, not
just the status), update the values and dates, and only then release. The top
`checkedOn` is the oldest cell date (the file does not load otherwise): set it
to that date, which moves only when every cell has been checked again. The
cells and that date are all there is to edit: no answer names another API (the
loader refuses it), so there is no prose to update. A release
that touches the FAQ also recalculates the monitor count of the answer "How do I
know it is up?" from the scheduled runs of the `Uptime` workflow:
`scripts/uptime-run-count.sh` (from a checkout, with `gh` logged in; about a
minute). The total and the successes go into the answer, the first and last day
into its "between ... and ..." (in UTC). A run listed as "not successful" with
`queued` or `in_progress` has not finished: it is neither a check that passed
nor one that failed, so leave it out of the total you publish (the newest run
finishes within minutes, but one has stayed `queued` since
`2026-11-11T20:36:53Z`). Never count with `gh run list --limit N`: GitHub cuts a list of
runs at 1000 results whatever the limit, and since early November 2026 that
command returns only the newest 1000 (1978 scheduled runs on 12 November 2026).
The script reads the history in windows of `created` date instead, and prints a
count only when the earliest run is `2026-10-19T22:39:05Z`, the first scheduled
run, and the runs add up to the total GitHub reports; if it exits with an
error, the count is wrong: do not publish one.

### Optional: MCP load rehearsal

Not a gate, and not part of the pipeline: it needs a running instance, takes
minutes and gives numbers to read, not a pass or a fail. Worth running only for
a release that changes how `/mcp` handles a request: `McpTransportFilter`, the
version of the MCP server extension, or `quarkus.http.limits.max-body-size`.

`scripts/mcp-listen-load.sh` measures what the suite cannot: the cost of many
concurrent `subscriptions/listen` requests and of many concurrent malformed
requests (2.17.1+), and the memory over many tool calls. **Never run it against production**: it opens hundreds of connections on
purpose. The target is a local instance of the release candidate (its pid), or
the native binary in a container (`podman:<container>`, read as the `VmRSS` of
its PID 1):

```bash
# mcp-listen-load.sh listens   <base-url> <target> [count=500] [hold=60]
# mcp-listen-load.sh malformed <base-url> <target> [count=300] [hold=60]
# mcp-listen-load.sh calls     <base-url> <target> [count=10000]
scripts/mcp-listen-load.sh listens   http://localhost:5432 <pid>
scripts/mcp-listen-load.sh malformed http://localhost:5432 <pid>
scripts/mcp-listen-load.sh calls     http://localhost:5432 <pid>
scripts/mcp-listen-load.sh listens   http://localhost:<port> podman:<container>
```

What to expect, with the 2.12.1 measurements as the baseline (native binary in
a container; `CHANGELOG.md`, 2.12.1, `Security` for the listens and `Changed`
for the calls). The script prints the memory in kB (`rss_kb`); the changelog
quotes it in MB.

- `listens`: all 500 answered within 2 s with `-32601`, and none still open at
  30 s. The first burst of connections costs memory once (142.2 to 170.9 MB);
  a second run leaves it flat (169.3 MB). A listen that stays open is the
  2.12.0 defect back.
- `calls`: every call answers `200`, and the memory does not grow over the
  10 000 calls (170.9 to 169.3 MB). The request context leak fixed in
  `quarkus-mcp-server` 2.0.3 did not show as memory even on 2.12.0 (175.5 to
  173.2 MB), so a flat figure does not prove that fix: `McpRequestContextTest`
  does, in the suite. A figure that grows with the number of calls is
  something new, to investigate before releasing.
- `malformed` (2.17.1+): all answered within 2 s with `-32602`, none still
  open at 30 s, and the memory back where it was 5 s after closing. A request
  still open at 30 s means the filter no longer refuses that shape: the
  connection then ends only at `swapi.mcp.response-deadline`, and the
  extension keeps state for it.

**Upgrading the MCP server extension** (any version, also a patch): besides
this rehearsal, read the new version's source again for the request fields
it reads without checking them, as `McpRequestShape` describes (its class
comment lists the paths), and compare with the shapes the filter refuses.
`McpExtensionShapeGuardTest` fails when the extension starts to handle a shape
itself (the filter may then leave it to the extension), but only the reading
finds a shape that is new. Read again, too, the four refusals the filter writes
in the extension's place because the extension logs them at every request
(2.17.2: the `Accept` and the parse in `StreamableHttpMcpMessageHandler.handle`,
`Messages.getCursor` with `Cursor.decode`, `McpMessageHandler.cancelRequest`;
`McpExtensionLogGuardTest` fails when one changes), and how the extension
decides `listChanged` (`McpServerProcessor.analyzeManagerUsage`, with ArC's
`InjectionPointInfo.getRequiredType`; `McpCapabilitiesTest` fails when it
starts to see the `Arc.container()` lookups).

## 5. Commit and merge to `main`

Never release from a feature branch: the tag must point at `main`.

The merge is a pull request: the `main` ruleset refuses a direct push and
any merge before the `build` check of `ci.yml` passes. Then
`git switch main && git pull` before tagging, so the tag names the commit the
pull request left on `main`.

## 6. Tag

Annotated, on `main`, after the merge:

```bash
git tag -a vx.y.z -m "x.y.z — <one-line summary from the changelog>"
git push origin vx.y.z
```

## 7. GitHub Release

Notes are the changelog section, verbatim — never rewritten by hand:

```bash
awk '/^## \[x.y.z\] - /{f=1; next} /^## /{f=0} f' CHANGELOG.md \
  | gh release create vx.y.z --title "vx.y.z" --notes-file -
```

## 8. Deploy

A version bump changes `info.version` in the public spec, so it must reach
production. Publishing the Release (step 7) triggers **Native binary and
deploy** (`native-binary.yml`). Pushing the tag alone deploys nothing.

1. `test` runs the backend suite on the tag (Vitest ran in `ci.yml` on the
   merged commit); `build` builds the native binary,
   attaches `application` and `application.sha256` to the Release and prints
   the hash in the run summary.
2. `deploy` waits for **manual approval** (environment `production`). Approve
   in the Actions UI, or through the API:

   ```bash
   run=<run id of the Native binary and deploy run>
   env_id=$(gh api repos/eldermoraes/swapi.build/actions/runs/$run/pending_deployments --jq '.[0].environment.id')
   gh api -X POST repos/eldermoraes/swapi.build/actions/runs/$run/pending_deployments \
     -F "environment_ids[]=$env_id" -f state=approved -f comment="release vx.y.z"
   ```

3. After approval, the job connects to the host as `deploy`, runs
   `swapi-update <tag> <sha256>` through the gate and then
   `scripts/verify-deploy.sh origin swapi.build` and
   `scripts/verify-deploy.sh redirect www.swapi.build swapi.build` (`www`
   answers a 308 to the apex; `docs/DEPLOY.md`, "The www redirect").
   Every probe line must read PASS.

If the deploy job fails after the binary is attached (SSH, a probe), fix the
cause and use **Re-run failed jobs** on the same run: it reuses the hash from
`build`. Manual fallback: `docs/DEPLOY.md`, "Updating the version on the host".

## 9. Verify

```bash
curl -s https://swapi.build/openapi.json \
  | grep -o '"version"[[:space:]]*:[[:space:]]*"[^"]*"' | head -1
```

Expect the version just released. The whitespace in the pattern is not optional:
the spec is served pretty-printed (`"version" : "2.1.0"`), so a `"version":"`
pattern matches nothing and reads as a failed check when nothing is wrong.

Then the post-deploy checks in `docs/DEPLOY.md`.

Once they pass, delete the head branch of every pull request this release
shipped, right away, on GitHub and locally. A branch of a pull request merged
without a version bump goes here too, with the release that ships it:

```bash
git fetch --prune
gh pr view <number> --json state,headRefName,headRefOid   # MERGED
git rev-parse origin/<branch>        # must equal headRefOid
git push origin --delete <branch>
git branch -D <branch>               # if it exists locally
git fetch --prune
git branch -r                        # only origin/main (and HEAD)
```

Pull requests are squash-merged, so `git log origin/main..<branch>` lists
commits even when everything is on `main`: the check is that the branch tip is
the head the pull request merged. A tip that differs holds commits pushed after
the merge: stop and ask, never delete it.

## 10. MCP Registry (registry.modelcontextprotocol.io)

The server is listed as `build.swapi/star-wars`, published from the repo-root
`server.json`. The manifest names the server and its remote only: tools,
resources and prompts (2.13.0+) and the skill (2.17.0+) are not in
`server.json`; clients read them from the server itself. Republishing is part of every release:

1. Bump `version` in `server.json` together with the pom
   (`ServerJsonVersionTest` fails the suite if they drift).
2. Only after the `deploy` job read `PASS` on **every** probe line, including
   `favicon.svg` and `icon-512.png` (the two `icons` of `server.json`, 2.9.0+),
   publish. Publishing earlier points the registry at a path that may still
   answer the SPA shell (`text/html`):

   ```bash
   # login proves control of swapi.build via the apex DNS TXT record
   # (key: ~/.config/swapi.build/mcp-registry-ed25519.pem — local only, never in the repo)
   PRIVATE_KEY="$(scripts/registry-key.sh ~/.config/swapi.build/mcp-registry-ed25519.pem)"
   mcp-publisher login dns --domain swapi.build --private-key "${PRIVATE_KEY}"
   mcp-publisher publish   # run from the repo root, next to server.json
   ```

   `scripts/registry-key.sh` prints the raw key in hex (64 characters) only for
   the shell variable, and exits with an error on anything else. Do not inline an
   `openssl ... | grep` recipe instead: the old one kept the `pub:` label, gave 67
   characters and broke the login (2026-10-19). `scripts/registry-key.test.sh`
   covers it in CI.

3. Verify the new version is live — query the server's **versions** endpoint, not
   the search index:

   ```bash
   curl -s 'https://registry.modelcontextprotocol.io/v0/servers/build.swapi%2Fstar-wars/versions'
   ```

   Expect the version just published with `"isLatest": true`, and the previous one
   flipped to `false`. The `%2F` is required — the unescaped name 404s.

   Do **not** verify with `?search=`: its index lags a few minutes behind a publish,
   so it keeps returning the *previous* version and reads as a failed publish when
   nothing is wrong. Seen on 2026-08-10 with 2.2.1 (see Troubleshooting).

Key rotation: generate a new key, replace (never add alongside) the apex TXT
record `v=MCPv1; k=ed25519; p=...` on Cloudflare — a stale record is tried
first and breaks login.

## 11. Search engines

Only for a release that changes the set of indexable URLs (a new type of record
address marked `indexable` in `seo/site.json`, a new page, a URL that now
redirects) or what a crawler without JavaScript reads on an indexable URL
(2.11.0 drew the four fixed pages on the server; 2.12.0 does the same for the
record addresses), and only after every probe line read `PASS`:

1. IndexNow (Bing and the other participants; Google does not take part), with
   the new or changed URLs and the sitemap. The key is the one
   `swapi-app/src/main/webui/public/*.txt`, whose body is the key itself.
   Example from 2.10.0 (the six films):

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' -X POST https://api.indexnow.org/indexnow \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d '{"host":"swapi.build","key":"a5b77f3621994d6d59f6e5f3d85055a5","keyLocation":"https://swapi.build/a5b77f3621994d6d59f6e5f3d85055a5.txt","urlList":["https://swapi.build/resource/films/1","https://swapi.build/resource/films/2","https://swapi.build/resource/films/3","https://swapi.build/resource/films/4","https://swapi.build/resource/films/5","https://swapi.build/resource/films/6","https://swapi.build/sitemap.xml"]}'
   ```

   Example from 2.11.0 (the four pages whose content is now in the HTML):

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' -X POST https://api.indexnow.org/indexnow \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d '{"host":"swapi.build","key":"a5b77f3621994d6d59f6e5f3d85055a5","keyLocation":"https://swapi.build/a5b77f3621994d6d59f6e5f3d85055a5.txt","urlList":["https://swapi.build/","https://swapi.build/docs","https://swapi.build/docs/mcp","https://swapi.build/about","https://swapi.build/sitemap.xml"]}'
   ```

   Example from 2.12.0 (the record addresses now drawn on the server; only the
   six films are indexable, so only they go, with the sitemap):

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' -X POST https://api.indexnow.org/indexnow \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d '{"host":"swapi.build","key":"a5b77f3621994d6d59f6e5f3d85055a5","keyLocation":"https://swapi.build/a5b77f3621994d6d59f6e5f3d85055a5.txt","urlList":["https://swapi.build/resource/films/1","https://swapi.build/resource/films/2","https://swapi.build/resource/films/3","https://swapi.build/resource/films/4","https://swapi.build/resource/films/5","https://swapi.build/resource/films/6","https://swapi.build/sitemap.xml"]}'
   ```

   Example from 2.15.0 (the new `/faq` page):

   ```bash
   curl -s -o /dev/null -w '%{http_code}\n' -X POST https://api.indexnow.org/indexnow \
     -H 'Content-Type: application/json; charset=utf-8' \
     -d '{"host":"swapi.build","key":"a5b77f3621994d6d59f6e5f3d85055a5","keyLocation":"https://swapi.build/a5b77f3621994d6d59f6e5f3d85055a5.txt","urlList":["https://swapi.build/faq","https://swapi.build/sitemap.xml"]}'
   ```

   Expect `200` or `202`.
2. Search Console (maintainer): resubmit `sitemap.xml` and inspect one of the
   new URLs as the baseline for the coverage reading that gates the next batch.
   For a release that changed what a crawler reads, use "Test live URL" on one
   changed page (for 2.11.0, `/docs/mcp`; for 2.12.0, `/resource/films/1`) and check the text of `<main>` in the
   rendered HTML before requesting indexing.

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `ChangelogVersionTest` fails with "no '## [x.y.z] - YYYY-MM-DD' section" | The pom was bumped without a changelog entry, or the date format is wrong (must be `YYYY-MM-DD`). |
| `ChangelogVersionTest` fails with "section is empty" | The section exists but has no category heading or no bullets. An intentionally empty release still needs a `### Changed` line saying so — see 2.0.1. |
| `ChangelogVersionTest` fails with "repo root with CHANGELOG.md not found" | The suite was run from outside the checkout. Run it from `swapi-app/`. The lookup stops at the checkout root on purpose, so a worktree never reads the parent repo's changelog. |
| `OpenApiVersionTest` fails | Someone set `quarkus.smallrye-openapi.info-version` in `application.properties`. Remove it: the version must be inherited from the pom. |
| `gh release create` fails with "release already exists" | The release was created earlier. Use `gh release edit vx.y.z --notes-file -` instead. |
| Released version not visible at `/openapi.json` | The Release was not published (a tag alone deploys nothing), or the **Native binary and deploy** run is still waiting for the approval gate, or its `deploy` job failed. Check the run in the Actions tab. See `docs/DEPLOY.md`. |
| The GitHub Release date is wrong on the retroactive releases | Expected. `gh release create` cannot backdate, so the twelve releases created on 2026-08-03 all carry that date; only the tags are dated correctly. |
| `mcp-publisher publish` says "Successfully published", but the registry still shows the previous version | Almost certainly the `?search=` index, which lags a few minutes — it is not authoritative and the publish did work. Confirm with the `/versions` endpoint in step 10.3, which shows every version with its `isLatest`. Hit on 2026-08-10 publishing 2.2.1: `?search=` said 2.2.0 while `/versions` already had 2.2.1 as latest. |
| `mcp-publisher login dns` fails right after deriving the key | Check the key length: `echo "${#PRIVATE_KEY}"` must print 64. Derive it with `scripts/registry-key.sh`, which refuses anything else; the old `grep -A3 'priv:'` recipe produced 67 characters. |
| `/v0/servers/build.swapi/star-wars/versions` returns 404 | The server name must be URL-encoded in the path: `build.swapi%2Fstar-wars`. |

## How the retroactive history was built

Versions 1.1 through 2.1.0 were tagged and released retroactively on 2026-08-03,
reconstructed from git history. Two properties of that history are worth knowing
before reading old entries:

- **Tags point at the last commit of each version line**, not at the version-bump
  commit, so `git checkout v2.0.0` gives the complete 2.0.0.
- **Bumps in this repo opened each line of work instead of closing it.** A change
  therefore belongs to the version whose commit range contains it, which is why
  the 200/404 contract change sits under 1.9.1 with 2.0.0 recording the formal
  declaration, and why the OpenAPI single-source work sits under 2.0.2.

Tag names are literal to the pom of their day, so five of them (`v1.1`, `v1.2`,
`v1.3`, `v1.7`, `v1.8`) are two-digit and not strict SemVer. There is no tag for
`1.0.0-SNAPSHOT`.
