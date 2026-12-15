# Changelog

All notable changes follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- README rewritten for first-time Railway users: a "Do you need this?" section, a flow diagram, a step-by-step Quick start (token, IDs, GitHub secrets, private GHCR, a full build-and-deploy workflow) and grouped Troubleshooting. All reference content is kept.

## [2.0.1] — 2026-12-10

No change to the action's runtime behaviour or the bundled `dist/`. This release updates docs, build tooling and CI.

### Changed

- README documents the first-service deploy-gate limits (360 s without a status change, 600 s in total) against Railway's pre-deploy and healthcheck timeouts, and notes that Railway's automatic security updates may make the running image differ from the `image-tag` output.
- Release workflow uses `softprops/action-gh-release` v3.0.5 (was v3.0.2) and `actions/setup-node` v7.2.0 (was v7.1.0, also in CI) (#35, #41).
- Development dependencies updated (eslint 10.16, typescript-eslint 8.74, prettier 3.10, msw 3.0, @types/node 24.19). Runtime dependencies are unchanged (#37, #39, #42).

### Security

- `npm audit fix` updated dev-only transitive dependencies (cross-spawn, minimatch via eslint). They are not shipped in the bundle. `npm audit` reports 0 vulnerabilities.

## [2.0.0] — 2026-11-10

Upgrading from v1: the action now runs on `node24` (self-hosted runners need actions/runner v2.328.0+), the `DRY_RUN` environment variable fails the step (use the `dry-run` input), duplicate service labels or IDs are rejected, and the Railway API host is `backboard.railway.com`. Pin `@v2` or a v2 SHA to opt in.

### Added

- `dry-run` input (default `false`). Logs the Railway API calls that would be made without sending them; `deployed-services` and `failed-services` are written empty.
- `LICENSE` (MIT) and consumer documentation: tokens, IDs, output semantics, registry trust.

### Changed

- The action runs on `node24` (was `node20`). Self-hosted runners need actions/runner v2.328.0 or newer; macOS 13.4 or earlier and ARM32 runners are not supported.
- Setting a truthy `DRY_RUN` environment variable without the `dry-run` input now fails the step with a hint. Use the `dry-run` input instead.
- The post step runs `docker logout` even when `docker login` failed.
- Railway API requests go to `https://backboard.railway.com/graphql/v2`, the endpoint in Railway's API docs (was `backboard.railway.app`). Update any egress allowlist.

### Removed

- Internal planning docs and references to private deployments from the public tree.

### Fixed

- A redeploy is never resent after a failure that may have reached Railway. Such a failure fails with a "check the dashboard before re-running" hint instead of resending, and the first-service gate only judges the deployment this run started.
- Timed-out and dropped Railway status requests are retried instead of failing the run.
- Registry calls time out: `docker login` after 60s, `docker buildx imagetools inspect` after 120s and `docker logout` after 30s, instead of hanging the job.
- Private Docker Hub images referenced by short name now work with `registry-username`/`registry-password`. Previously the login targeted the first path segment (for example `myorg`) as a host and failed.
- `CODEOWNERS` now points at `@mediazard` (a user). The previous `@mediazard/engineering` team never resolved, so no owner was requested.
- An empty `services` input together with `first-service` now fails with "services is required" instead of a `TypeError`.
- A label repeated in `services` now fails with "services: label '…' appears more than once". Previously the later line silently replaced the earlier one, so a service could be dropped from the deploy.
- A service ID repeated in `services` (under two labels) now fails with "services: service ID '…' appears more than once" instead of updating and redeploying the same service twice.
- A redeploy that fails with HTTP 5xx now always gets the "may have reached Railway" hint, even when the response carries GraphQL errors. It is still never resent.
- A `first-service` deployment waiting for approval (`NEEDS_APPROVAL`) fails the gate at once with "Deployment … is waiting for approval", instead of waiting about 6 minutes for the stall timeout.
- When the gate fails, the build logs for the error are read in one attempt, so a failing Railway API adds at most 30 seconds instead of about 100. The README now states the gate's true worst case (about 12 minutes).
- A missing job summary file (`GITHUB_STEP_SUMMARY` unset) no longer turns the error report into an unhandled rejection; the step still fails with the original error.

### Security

- Retry and error logs no longer contain GraphQL request bodies. The registry password sent with the image update could previously appear in a failed request's error message.
- Workflow-command injection through logs is closed. Text echoed from Railway, `docker` and inputs is sanitized before it reaches the log, and Railway deployment ids, statuses and resolved digests are shape-checked.
- Private-registry login goes to the image's real registry host. Docker Hub images (short names such as `myorg/app` or `nginx`, and `docker.io/...`) log in to `https://index.docker.io/v1/`, so the post step's logout now erases the stored Docker Hub credentials.
- Patched vulnerable dependencies: `undici` (pinned to a fixed 6.x release) and `zod` (now zod 4).
- `docker` output quoted in an error is capped at 4096 characters, so a registry cannot flood the log and job summary.
- Redacted Railway API errors no longer keep the raw response body or headers, and each GraphQL error keeps only its scrubbed message (no `extensions`, `locations` or `path`). These could repeat an echoed secret when the error object was serialized.
- The job summary is HTML-escaped: the error heading and hint, and the details (inside `<pre>`), so text from Railway, `docker` or a service label cannot render as markdown or HTML.

## [1.1.0] — 2026-07-09

### Removed

- **`wait-seconds` input.** The first-service gate is no longer configurable. Remove `wait-seconds:` from your workflow — a leftover value is ignored with a harmless GitHub "unexpected input" warning. Shipped as a minor (1.1.0) by maintainer decision.

### Changed

- The first-service gate now uses two internal constants instead of `wait-seconds`: a transition-based stall detector (~360s of no status progress) and a total wall-clock cap (~600s), both set **above Railway's default 300s healthcheck window**. Railway's own `SUCCESS`/`FAILED` verdict decides the normal case; the constants only guard against a platform-level hang. A first-service `FAILED`/`CRASHED` (including a failed pre-deploy migration) still aborts and does not deploy the rest.
- Status polling reduces in-gate retries and clamps the inter-poll sleep so a single slow status request can't consume the budget. Non-`SUCCESS` terminal statuses (`SLEEPING`/`REMOVED`/`SKIPPED`) now fail fast; `INITIALIZING`/`REMOVING` are modeled explicitly.
- The gate tolerates a transient status-query failure: if a poll's single retry also fails with a retryable HTTP/network error, it re-polls within the budget instead of aborting the whole ordered deploy. A permanent error (auth / `4xx` / deployment-not-found) still aborts immediately.
- Constants assume Railway's default 300s healthcheck window — documented in `src/railway/operations.ts`.

## [1.0.0] — 2026-05-22

First release of the TypeScript implementation. The action is bundled to a single committed `dist/index.js` via `@vercel/ncc` and runs on `node20`.

### Inputs

- `api-token` (required) — Railway API token (account, workspace, or project).
- `token-type` — `bearer` (default) or `project`.
- `environment-id` (required) — Railway environment UUID.
- `image` (required) — Full Docker image URI with tag or digest.
- `services` (required) — Multiline `label:service_id` pairs.
- `first-service` — Label to deploy first (ordered flow). Default: `""`.
- `wait-seconds` — Timeout (in seconds) for the first-service deployment to reach Railway `SUCCESS` before the remaining services roll forward. Default `30`, capped at `900`.
- `registry-username` / `registry-password` — Private registry credentials. Either both set or both empty.
- `resolve-to-digest` — Resolve the image to `@sha256:...` before deploy via `docker buildx imagetools inspect`. Default `true`. Requires `docker buildx` on the runner.
- `allow-mutable-tag` — When `resolve-to-digest: false`, allow deploying `:latest` / `:main` / etc. Default `false`.

### Outputs

- `deployed-services` — Comma-separated labels that deployed (always written, even on partial failure).
- `failed-services` — Labels that did NOT deploy.
- `image-tag` — Resolved image ref (digest-pinned when `resolve-to-digest: true`).
- `deployment-ids` — Multiline `label=id` pairs.

### Runtime behavior

- Sequential service iteration (input order). Never `Promise.all` — enforced by a `FakeRailwayClient` fixture that throws on concurrent calls and by an `@typescript-eslint/no-floating-promises` lint rule.
- Automatic retry on transient HTTP failures (429, 500, 502, 503, 504, network codes ENOTFOUND/ECONNRESET/ETIMEDOUT/etc.). 3 attempts, exponential backoff with jitter (~1–8s).
- Per-attempt request timeout (30s via `AbortController`). Worst case ~95s per operation with retries.
- **Deployment-status polling (ordered flow):** when `first-service` is set, the action triggers `serviceInstanceDeployV2` and then polls `deployment(id).status` every 5s until the deployment reaches `SUCCESS`. `FAILED`/`CRASHED` throws with the build logs attached and the remaining services are NOT deployed (the previous v0 behavior of blindly sleeping then deploying the rest could land worker/clock against a half-migrated DB). Falls back to `serviceInstance(serviceId, environmentId).latestDeployment` when the mutation doesn't surface an id. The parallel flow (no `first-service`) is unchanged.
- Real `runs.post` cleanup: `docker logout` runs in the post step regardless of main outcome, via `core.saveState`.

### Hardening

- `core.setSecret` is called on `api-token` and `registry-password` BEFORE any other input read.
- `IMAGE_REF_PATTERN` rejects refs starting with `-`; every `docker` invocation uses `--` to terminate flags; stderr from `docker` is sanitized before being embedded in error details.
- `api-token`, `token-type`, `first-service`, `registry-username` reject control chars + `%` to defeat workflow-command injection through `core.info`.
- Railway build logs are sanitized (`::` → U+2236 ratio glyph, CRs stripped) and capped at 16 KB before being embedded in error details — a failing build that prints `::add-mask::SECRET` can't smuggle a runner directive through `core.info`. Same sanitizer is applied to raw Railway-response fragments embedded in deployment-status error details.
- `waitForDeployment` uses `performance.now()` (monotonic) for the timeout check, so NTP backward jumps can't extend the loop past the configured `timeoutMs` and forward jumps can't fire it early.
- `waitForDeployment` accepts an `AbortSignal`; the loop, the per-poll GraphQL request, and the inter-poll sleep all respect cancellation cleanly.
- `npm ci` runs with `ignore-scripts=true` so a fork-PR lockfile change cannot execute postinstall hooks on the CI runner.
- All third-party actions in CI workflows pinned by SHA. Node patch pinned via `.node-version`. Bundle size budget gate at 2.5 MB.

### Tooling

- Test framework: `vitest@^4` + `@vitest/coverage-v8@^4`. 218 unit tests, ~93% line coverage, ~400ms test runtime.
- Defensive response handling: `redeploy()` extracts the deployment-id string from any of the known Railway response shapes (`"id"`, `null`, `true`) and degrades to `null` on anything unexpected — the deploy already succeeded server-side, so a response-shape surprise becomes a warning, not a failed workflow.
- `client.roundtrip.test.ts` exercises real `graphql-request` against `msw`-intercepted Railway responses captured from production.
