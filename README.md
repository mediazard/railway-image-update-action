# Railway Image Update Action

Deploy one Docker image to several Railway services from GitHub Actions. You can deploy one service first, and deploy the others only after it succeeds.

- [Do you need this?](#do-you-need-this)
- [How it works](#how-it-works)
- [Before you start](#before-you-start)
- [Quick start](#quick-start)
- [Common recipes](#common-recipes)
- [How the first-service wait works](#how-the-first-service-wait-works)
- [Troubleshooting](#troubleshooting)
- [Inputs](#inputs) · [Outputs](#outputs)
- [Reference](#reference)
- [Security](#security) · [Versioning](#versioning)

## Do you need this?

**Use this action when all of these are true:**

- You build a Docker image yourself, for example in GitHub Actions, and push it to a registry such as GHCR.
- Two or more Railway services run the **same image**, for example `web` and `worker`.
- One service must deploy **first**, for example the service that runs your database migrations. The others must wait until it is healthy.
- You want to deploy at a time you choose (on push, on release), with the **exact** image you built.

**Railway's built-in options may be enough:**

| Your situation | Use | Why |
| --- | --- | --- |
| Railway can build your app from your GitHub repo | Railway's [GitHub autodeploys](https://docs.railway.com/deployments/github-autodeploys) (it has a "Wait for CI" option) | No image registry and no workflow needed |
| You run a third-party image (for example a database or a tool) and want new versions automatically | Railway's [Image Auto Updates](https://docs.railway.com/deployments/image-auto-updates) | Railway checks the registry and updates during a maintenance window. It supports a fixed list of registries, for example Docker Hub and GHCR |
| You need several services on one image, in a fixed order, right after your build | **This action** | Railway's docs do not describe a way to order services or wait for one service before another |

**What the action does:**

- Works with any framework and any number of services. Every service gets the same image.
- Deploys in order: it deploys one service first, waits for Railway to report `SUCCESS`, then deploys the rest.
- Works with account, workspace and project Railway tokens.
- Works with private registries (AWS ECR, Azure ACR, GHCR, Docker Hub, self-hosted).
- **Pins the image to its digest by default.** Railway then pulls exactly the image you built. See [Digests and mutable tags](#digests-and-mutable-tags).
- Has a `dry-run` mode that shows the API calls without sending them.
- Runs on `node24`. The bundle is committed, so nothing is installed at run time.

## How it works

```mermaid
flowchart TD
    A["Your workflow builds the image"] --> B["Push the image to a registry, for example GHCR"]
    B --> C["This action: check inputs"]
    C --> D["Pin the image tag to a digest"]
    D --> E{"first-service set?"}
    E -- "No" --> F["Set the new image on all services"]
    F --> G["Redeploy all services"]
    E -- "Yes" --> H["Set the new image on first-service and redeploy it"]
    H --> I{"Railway status of first-service"}
    I -- "SUCCESS" --> J["Set the new image on the other services"]
    J --> K["Redeploy the other services"]
    I -- "FAILED, CRASHED, timeout" --> L["Stop. Other services are not changed"]
```

The action talks to Railway through the [Railway public API](https://docs.railway.com/integrations/api) (GraphQL, at `https://backboard.railway.com/graphql/v2`).

## Before you start

You need these things in Railway before the first run. The action changes existing services. It does not create them.

1. **A Railway project and environment.** For example, the `production` environment.
2. **One Railway service per process.** For example `web` and `worker`. You can create a service from a Docker image, or as an empty service. See [Railway services](https://docs.railway.com/services).
3. **A start command for each service.** All services run the same image, so each service needs its own start command. Set it in the service's settings (Custom Start Command). See [Service settings](https://docs.railway.com/platform/the-basics#service-settings).
4. **Migrations in a pre-deploy command.** Put the migration command on the service that you deploy first. Railway runs it after the build and before the app starts. If it fails, the deployment fails. See [Pre-deploy command](https://docs.railway.com/deployments/pre-deploy-command).
5. **An image in a registry.** The Quick start below builds and pushes one to GHCR.

**Words used on this page:**

| Word | Meaning |
| --- | --- |
| Environment ID | A UUID that names one Railway environment, for example `production` |
| Service ID | A UUID that names one Railway service |
| Label | A short name you choose for a service, for example `web`. It is used in logs and outputs |
| Tag | A movable name for an image, for example `myapp:latest` or `myapp:sha-abc123` |
| Digest | A fixed ID for one exact image, for example `myapp@sha256:...`. It never changes |
| First service | The service that deploys first. The others wait for its `SUCCESS` |

## Quick start

This example builds an image, pushes it to GHCR, and deploys it to `web` and `worker`. `web` runs migrations in its pre-deploy command, so it deploys first.

### Step 1: Create a Railway project token

1. Open your project in Railway.
2. Open the **tokens page in your project settings** ([Railway docs](https://docs.railway.com/integrations/api#project-token)).
3. Create a token for the environment you deploy to, for example `production`.
4. Copy the token. You need it in step 3.

A project token works for **one environment only**. It is the smallest access that works. For other token types, see [Railway tokens](#railway-tokens).

### Step 2: Copy the environment ID and the service IDs

1. Open your project in the Railway dashboard.
2. Press `Cmd + K` (macOS) or `Ctrl + K` (Windows/Linux). The command palette opens.
3. Search for **Copy Environment ID**. Copy it for the environment of your token.
4. Open each service. Use **Copy Service ID** in the command palette for each one.

Source: [Railway API cookbook, Finding IDs](https://docs.railway.com/integrations/api/api-cookbook#finding-ids). All IDs are UUIDs, for example `1234abcd-12ab-34cd-56ef-1234567890ab`.

### Step 3: Store the token and IDs in GitHub

The token is a secret. The IDs are not secrets.

| Name | Type | Value |
| --- | --- | --- |
| `RAILWAY_TOKEN` | Secret | The project token from step 1 |
| `RAILWAY_ENVIRONMENT_ID` | Variable | The environment ID |
| `RAILWAY_WEB_SERVICE_ID` | Variable | The service ID of `web` |
| `RAILWAY_WORKER_SERVICE_ID` | Variable | The service ID of `worker` |

Add them in the repository settings ([GitHub docs: secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions), [GitHub docs: variables](https://docs.github.com/en/actions/writing-workflows/choosing-what-your-workflow-does/store-information-in-variables)). Or use the [GitHub CLI](https://cli.github.com/) in your repository folder:

```sh
gh secret set RAILWAY_TOKEN
gh variable set RAILWAY_ENVIRONMENT_ID --body "<environment-id>"
gh variable set RAILWAY_WEB_SERVICE_ID --body "<web-service-id>"
gh variable set RAILWAY_WORKER_SERVICE_ID --body "<worker-service-id>"
```

`gh secret set` asks for the value, so the token does not go into your shell history.

> [!IMPORTANT]
> Store the token in `secrets`, never in `vars` or in the workflow file. GitHub hides `secrets` in logs. It does not hide `vars`.

### Step 4: Let Railway pull a private GHCR image (skip if the image is public)

Railway must download (pull) the image. If your GHCR package is private, Railway needs credentials.

1. Railway needs the **Pro plan** for private registry credentials ([Railway docs](https://docs.railway.com/builds/private-registries#requirements)).
2. Create a GitHub personal access token with the `read:packages` scope ([Railway docs: GHCR](https://docs.railway.com/builds/private-registries#github-container-registry-ghcr)).
3. Store it as two secrets: `GHCR_USERNAME` (your GitHub username) and `GHCR_PULL_TOKEN` (the token).

Do **not** use `secrets.GITHUB_TOKEN` here. The action sends these credentials to Railway, and Railway uses them later to pull the image. `GITHUB_TOKEN` expires when the job ends.

Other choice: make the GHCR package public ([GitHub docs](https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility)). Then remove `registry-username` and `registry-password` from the workflow.

### Step 5: Add the workflow

Create `.github/workflows/deploy.yml`. Change `ghcr.io/myorg/myapp` to your image name. **The image name must be all lowercase.** `ghcr.io/${{ github.repository }}` fails if your owner or repository name has uppercase letters.

```yaml
name: Build and deploy

on:
  push:
    branches: [main]

# Do not run two deploys at the same time.
concurrency:
  group: deploy-production
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    outputs:
      digest: ${{ steps.push.outputs.digest }}
    steps:
      - uses: actions/checkout@v7

      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - uses: docker/setup-buildx-action@v4

      - name: Build and push the image
        id: push
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: ghcr.io/myorg/myapp:sha-${{ github.sha }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    permissions: {}
    steps:
      - name: Deploy to Railway
        id: deploy
        uses: mediazard/railway-image-update-action@v2
        with:
          api-token: ${{ secrets.RAILWAY_TOKEN }}
          token-type: project
          environment-id: ${{ vars.RAILWAY_ENVIRONMENT_ID }}
          # The digest from the build job: Railway gets exactly this image.
          image: ghcr.io/myorg/myapp@${{ needs.build.outputs.digest }}
          services: |
            web:${{ vars.RAILWAY_WEB_SERVICE_ID }}
            worker:${{ vars.RAILWAY_WORKER_SERVICE_ID }}
          first-service: web
          # Only for a private GHCR package (step 4). Remove both lines if the package is public.
          registry-username: ${{ secrets.GHCR_USERNAME }}
          registry-password: ${{ secrets.GHCR_PULL_TOKEN }}

      - run: echo "Deployed ${{ steps.deploy.outputs.image-tag }}"
```

What this workflow does:

- The `build` job pushes the image with the tag `sha-<commit>` and passes the image digest to the `deploy` job.
- The `deploy` job sends `image@sha256:...` to Railway. The image is already pinned, so the action does not need `docker` here.
- `web` deploys first. When Railway reports `SUCCESS`, `worker` deploys. If `web` fails (for example its migration fails), `worker` is not changed.
- `permissions: {}` is enough for the deploy job. The action makes no GitHub API calls and needs no `GITHUB_TOKEN` scopes. Use `contents: read` if the same job checks out the repository.
- `@v2` follows every stable v2 release. For production, pin a full commit SHA. See [Versioning](#versioning).

### Step 6: Test, then deploy

1. For a safe first run, add `dry-run: true` under `with:`. The action checks your inputs and logs the Railway API calls. It changes nothing on Railway.
2. Push to `main`. Read the deploy job log.
3. Remove `dry-run: true` and push again. This deploys for real.
4. If a step fails, see [Troubleshooting](#troubleshooting).

The `image-tag` output holds the image reference sent to Railway, for example `ghcr.io/myorg/myapp@sha256:...`. It is a record of exactly what was deployed.

## Common recipes

All recipes show only the action step. Put it in a job like the Quick start `deploy` job.

### One service

```yaml
- name: Deploy to Railway
  id: deploy
  uses: mediazard/railway-image-update-action@v2
  with:
    api-token: ${{ secrets.RAILWAY_TOKEN }}
    token-type: project
    environment-id: ${{ vars.RAILWAY_ENVIRONMENT_ID }}
    image: ghcr.io/myorg/myapp:sha-${{ github.sha }}
    services: |
      api:${{ vars.RAILWAY_API_SERVICE_ID }}
```

This uses a tag, not a digest. The action pins the tag to a digest before it calls Railway. For this, the runner needs `docker buildx` and read access to the image (see [Private registries](#private-registries)).

### Ordered deployment: three services

```yaml
- name: Deploy to Railway
  uses: mediazard/railway-image-update-action@v2
  with:
    api-token: ${{ secrets.RAILWAY_TOKEN }}
    token-type: project
    environment-id: ${{ vars.RAILWAY_PROD_ENV_ID }}
    image: ghcr.io/myorg/myapp:sha-${{ github.sha }}
    services: |
      web:${{ vars.RAILWAY_WEB_SERVICE_ID }}
      worker:${{ vars.RAILWAY_WORKER_SERVICE_ID }}
      clock:${{ vars.RAILWAY_CLOCK_SERVICE_ID }}
    first-service: web
```

1. `web` is updated and redeployed first.
2. `worker` and `clock` are updated and redeployed only after Railway reports `web` as `SUCCESS`.

Put the service that runs your migrations (for example in a pre-deploy command) first. If it fails, nothing else is changed.

### Account or workspace token

```yaml
- uses: mediazard/railway-image-update-action@v2
  with:
    api-token: ${{ secrets.RAILWAY_API_TOKEN }}
    environment-id: ${{ vars.RAILWAY_ENV_ID }}
    image: ghcr.io/myorg/myapp:sha-${{ github.sha }}
    services: |
      api:${{ vars.RAILWAY_API_SERVICE_ID }}
```

`token-type` defaults to `bearer`. This is correct for account and workspace tokens. Create these tokens on the tokens page in your Railway account settings ([Railway docs](https://docs.railway.com/integrations/api#account-tokens-and-workspace-tokens)).

### Private registry (not GHCR)

```yaml
- name: Deploy from a private registry
  uses: mediazard/railway-image-update-action@v2
  with:
    api-token: ${{ secrets.RAILWAY_TOKEN }}
    token-type: project
    environment-id: ${{ vars.RAILWAY_ENV_ID }}
    image: registry.example.com/myorg/myapp:sha-${{ github.sha }}
    services: |
      api:${{ vars.RAILWAY_API_SERVICE_ID }}
    registry-username: ${{ secrets.REGISTRY_USERNAME }}
    registry-password: ${{ secrets.REGISTRY_PASSWORD }}
```

Set both `registry-username` and `registry-password`, or neither. See [Private registries](#private-registries) for where the credentials go.

### You already use immutable tags

```yaml
- uses: mediazard/railway-image-update-action@v2
  with:
    api-token: ${{ secrets.RAILWAY_TOKEN }}
    token-type: project
    environment-id: ${{ vars.RAILWAY_ENV_ID }}
    image: ghcr.io/myorg/myapp:sha-${{ github.sha }}
    services: |
      api:${{ vars.RAILWAY_API_SERVICE_ID }}
    resolve-to-digest: false
```

With `resolve-to-digest: false`, the action does not call `docker`. It sends the tag to Railway. You must make sure that the tag never moves. See [Digests and mutable tags](#digests-and-mutable-tags).

### Use the outputs in a later step

```yaml
- name: Report
  if: always()
  run: |
    echo "Deployed: ${{ steps.deploy.outputs.deployed-services }}"
    echo "Failed:   ${{ steps.deploy.outputs.failed-services }}"
    echo "Image:    ${{ steps.deploy.outputs.image-tag }}"
    echo "IDs:"
    echo "${{ steps.deploy.outputs.deployment-ids }}"
```

Read [What the outputs mean](#what-the-outputs-mean) before you act on them.

## How the first-service wait works

### Without `first-service` (2 steps)

1. **Step 1/2:** set the new image on all services.
2. **Step 2/2:** redeploy all services.

### With `first-service` (3 steps)

1. **Step 1/3:** set the new image on `first-service` and redeploy it.
2. **Wait** for `first-service` to reach `SUCCESS`. This is Railway's own verdict.
3. **Step 2/3:** set the new image on the other services.
4. **Step 3/3:** redeploy the other services.

During the wait:

| Railway status | What the action does |
| --- | --- |
| `SUCCESS` | Continues to step 2/3 |
| `FAILED` or `CRASHED` (this includes a failed pre-deploy migration) | Stops. The other services are not deployed |
| `SLEEPING`, `REMOVED` or `SKIPPED` | Stops at once |
| `NEEDS_APPROVAL` (the deployment needs approval in the Railway dashboard) | Stops at once |
| Any other status, including unknown ones | Keeps waiting. An unknown status is never treated as healthy (fail-closed) |

### Wait limits

The wait has fixed limits. You cannot change them.

| Limit | Value |
| --- | --- |
| No status change | 360 seconds (about 6 minutes) |
| Total wait | 600 seconds (10 minutes) |
| Worst case | About 12 minutes. The 10-minute limit is checked between status reads. A slow last status read, then the build-log fetch for the error, can add time |

Both limits are above Railway's default 300-second healthcheck window. So in the normal case, Railway decides.

### Railway timeouts

Railway has its own timeouts:

- **Pre-deploy command:** no time limit by default. Since 2026-08-28 you can set a per-service Pre-deploy Timeout (1 to 3600 seconds).
- **Healthcheck:** 300 seconds by default. Change it with the `RAILWAY_HEALTHCHECK_TIMEOUT_SEC` service variable.

If pre-deploy, build and healthcheck on `first-service` take longer than the wait limits, the wait fails (fail-closed). The other services are not deployed, even if Railway later finishes the first deploy. Keep pre-deploy plus healthcheck on `first-service` under the wait limits. For example, set Railway's Pre-deploy Timeout.

### Order and retries

- Services are processed one at a time, in input order (after `first-service`, when set).
- A redeploy request is never sent again after a failure that may have reached Railway. The action stops and asks you to check the dashboard.
- A request is retried only when the failure shows that Railway never got it (for example a rate limit or a refused connection).

## Troubleshooting

The step log and the job summary show the error, its details and a hint. For more detail, re-run with [debug logging](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/troubleshooting-workflows/enabling-debug-logging) enabled.

### Input errors (nothing was changed on Railway)

| Error | Likely cause | Fix |
| --- | --- | --- |
| `api-token is required` | The `api-token` input is empty. Often the secret is missing, misnamed, or not available to the workflow (secrets are not passed to workflows triggered from forks) | Set `api-token: ${{ secrets.YOUR_SECRET }}` and check the secret exists for this repository or environment |
| `api-token contains forbidden characters` | The token contains a line break or `%`. Often an extra newline was pasted into the secret | Save the secret again, without a trailing newline |
| `token-type must be 'bearer' or 'project'` | `token-type` has another value | Use `bearer` (account or workspace token) or `project` (project token) |
| `environment-id must be a UUID` | `environment-id` is empty or not a UUID. Often the variable is missing or misnamed | Copy the environment ID from the Railway dashboard (see [Step 2](#step-2-copy-the-environment-id-and-the-service-ids)) |
| `services is required` | The `services` input is empty | Add at least one `label:service_id` line |
| `services line has an empty label` | A `services` line has nothing before the `:` | Write each line as `label:service_id` |
| `services: service ID for '…' is not a valid UUID` | A `services` line has a bad or missing service ID. Often the `vars.*` variable is missing or misnamed | Use `label:service_id`, with the service ID copied from Railway |
| `services: label contains forbidden characters` | A label breaks the [label rules](#service-labels) | Rename the label |
| `services: label '…' appears more than once` | Two `services` lines use the same label | Give each service a unique label |
| `services: service ID '…' appears more than once` | Two `services` lines point at the same Railway service | List each service once, under one label |
| `first-service contains forbidden characters` | `first-service` breaks the [label rules](#service-labels), or contains `:` or `%` | Use the bare label, exactly as written in `services` |
| `first-service '…' not found in services list` | `first-service` does not match any label in `services` | Fix the spelling (labels are case-sensitive), or remove `first-service` |
| `image is not a valid Docker image reference` | `image` has uppercase letters in the name, a registry port (`host:5000/...`), a leading `-`, or other unsupported characters | Use a lowercase `registry/name:tag` or `registry/name@sha256:<digest>` reference |
| `registry-username provided without registry-password` (or the reverse) | Only one registry credential is set | Set both, or neither |
| `registry-username contains forbidden characters` | `registry-username` contains a line break, `%`, `[` or `]` | Fix the username secret |
| `Refusing to deploy mutable tag` | `resolve-to-digest: false` with a tag that looks mutable, and `allow-mutable-tag: false` | Use an immutable tag (e.g. `sha-${{ github.sha }}`), turn `resolve-to-digest` back on, or set `allow-mutable-tag: true` |
| `DRY_RUN environment variable is no longer supported` | A truthy `DRY_RUN` env var is set but the `dry-run` input is not | Set `dry-run: true` for a dry run, or unset `DRY_RUN` for this step to deploy |

If the inputs fail validation, both `deployed-services` and `failed-services` are written empty. An empty `failed-services` alone does not mean success. Check the step's outcome.

### Image and registry errors

| Error | Likely cause | Fix |
| --- | --- | --- |
| `Registry login failed during digest resolution` | Wrong registry credentials, or credentials for a different registry than the one `image` names | Check `registry-username`/`registry-password` and the [registry host](#private-registries) |
| `Registry login timed out after 60s` | The registry did not answer `docker login` | Check the image host and the runner's network access to it |
| `Failed to resolve manifest digest for image` | The image or tag does not exist, the registry is unreachable, credentials are missing, or `docker buildx` is not installed | Check that the image exists and is accessible. The error details include docker's output |
| `Resolving the image digest timed out after 120s` | The registry did not answer the manifest lookup | Check the image host and the runner's network access to it |
| `spawn docker ENOENT` (a system error, not an action message) | `docker` is not installed on the runner, and digest resolution needs it | Install docker and buildx, or set `resolve-to-digest: false` and use an immutable tag or `@sha256:` ref (or set `allow-mutable-tag: true`). Or pass a digest-pinned `image`, as in the [Quick start](#step-5-add-the-workflow) |

### Railway API errors

| Error | Likely cause | Fix |
| --- | --- | --- |
| `Railway API authentication failed` | The token is invalid or expired, or `token-type` does not match the token (a mismatch can also show up as a `Railway GraphQL error during: …` whose details say not authorized) | Create a new token, and use `token-type: project` for project tokens |
| `Railway API rejected the request (forbidden)` | The token has no access to this project or environment. With a project token: the token is for a different environment | Use a token for the environment in `environment-id` |
| `Railway API resource not found` or `Railway GraphQL error during: …` | A wrong environment or service ID, or a token that cannot see them | Check the IDs and the token's scope. The error details show Railway's message |
| `Railway API rate limit reached` / `Railway API is currently unavailable` | Railway kept returning 429 or 5xx after automatic retries. A redeploy is not retried on 5xx (see the next row) | Wait, check Railway's status page, then re-run |
| A failed redeploy whose hint says "The redeploy request may have reached Railway before the request failed" | The redeploy request failed in a way that might have happened after Railway accepted it, so it was not resent | Check the service's deployments in the Railway dashboard before re-running, to avoid a duplicate deployment |

### First-service wait errors (the other services were not deployed)

| Error | Likely cause | Fix |
| --- | --- | --- |
| `Deployment … ended in FAILED` (or `CRASHED`, etc.) | `first-service` failed to build, start, run its pre-deploy command, or pass its healthcheck | Read the build logs in the error details and in the Railway dashboard, fix, and re-run |
| `Deployment … is waiting for approval` | `first-service`'s deployment needs approval in the Railway dashboard (`NEEDS_APPROVAL`) | Approve the deployment in the Railway dashboard, then re-run |
| `Deployment … stalled in …` / `Deployment … did not reach SUCCESS within …` | `first-service` made no progress for about 6 minutes, or took over 10 minutes | Check the deployment in the Railway dashboard. If its healthcheck legitimately takes over ~5 minutes, don't gate on that service, and please open an issue. See [Wait limits](#wait-limits) |
| `Cannot confirm […] deploy — Railway returned no deployment id` | Railway accepted the redeploy but did not say which deployment it started, so the wait cannot judge it | Check the Railway dashboard, then re-run |

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `api-token` | Yes | — | Railway API token (account, workspace or project). See [Railway tokens](#railway-tokens) |
| `token-type` | No | `bearer` | `bearer` for account and workspace tokens. `project` for project tokens |
| `environment-id` | Yes | — | Railway environment ID (UUID) |
| `image` | Yes | — | Full Docker image reference with a tag or digest. Registry credentials are sent to this image's registry, so never build it from untrusted input |
| `services` | Yes | — | One `label:service_id` pair per line. Labels must be unique. They appear in logs and outputs. All services get the same image. See [Service labels](#service-labels) |
| `first-service` | No | `""` | Label of the service to deploy first. The others deploy only after it reaches `SUCCESS` |
| `registry-username` | No | `""` | Username for a private registry. Needs `registry-password` |
| `registry-password` | No | `""` | Password or token for a private registry. Needs `registry-username` |
| `resolve-to-digest` | No | `true` | Pin the image tag to its digest before deploying. See [Digests and mutable tags](#digests-and-mutable-tags) |
| `allow-mutable-tag` | No | `false` | With `resolve-to-digest: false`, allow a tag that looks mutable |
| `dry-run` | No | `false` | Log the Railway API calls without sending them. Nothing changes on Railway. See [Dry run](#dry-run) |

## Outputs

| Output | Description |
| --- | --- |
| `deployed-services` | Comma-separated labels whose redeploy Railway accepted (see [What the outputs mean](#what-the-outputs-mean)). Always written. Empty in dry run |
| `failed-services` | Comma-separated labels that were not deployed, including any never attempted after an earlier failure. A listed service may already have the new image source. Empty on full success and in dry run |
| `image-tag` | The resolved image reference sent to Railway. Written whenever resolution succeeded, even if a later step failed. With `resolve-to-digest: true` (the default) this is a digest-pinned reference. Not written in dry run |
| `deployment-ids` | Newline-separated `label=deployment-id` pairs, for each redeploy that returned an id. May include `first-service` even if its wait then failed. Not written in dry run |

### What the outputs mean

"Deployed" means different things for the first service and the others:

| Service | Listed in `deployed-services` when |
| --- | --- |
| `first-service` (ordered mode) | Railway reported its deployment as `SUCCESS` |
| Every other service, and all services without `first-service` | Railway **accepted the redeploy request**. The deployment may still be building, and may later fail |

So `deployed-services` does not prove that the other services are healthy. Check them in the Railway dashboard, or use their ids from `deployment-ids`.

**Partial failure:**

- Services are processed one at a time, in input order (after `first-service`, when set).
- Each step sets the new image source on all of its services before it redeploys any of them.
- So if a later step fails, a service in `failed-services` may already have the new image source. Its old deployment keeps running. Railway's next deployment of that service will ship the new image.
- Only a failure of `first-service` (its update, redeploy or wait) leaves the other services unchanged.
- `failed-services` also lists services that were never attempted.

**Other cases:**

- **Input errors:** nothing is attempted. Both `deployed-services` and `failed-services` are written empty. An empty `failed-services` alone does not mean success. Check the step's outcome.
- **`deployment-ids`:** the first service normally has an entry once it was redeployed, because the wait needs its id. So the entry can be there even when the wait then failed. Another service can be missing when Railway returns no id for it. The log then shows a `deployment-id: (unavailable` warning.
- **Dry run:** `deployed-services` and `failed-services` are written empty. `image-tag` and `deployment-ids` are not written.

## Reference

### Railway tokens

| Token | Scope | Header the action sends | `token-type` |
| --- | --- | --- | --- |
| Account | Every resource your Railway account can see | `Authorization: Bearer` | `bearer` (default) |
| Workspace | One workspace | `Authorization: Bearer` | `bearer` (default) |
| Project | One environment of one project | `Project-Access-Token` | `project` |

- **Recommended: a project token for the target environment.** It is the least privilege that works. Create it on the tokens page in your project settings ([Railway docs](https://docs.railway.com/integrations/api#project-token)).
- Create account and workspace tokens on the tokens page in your account settings ([Railway docs](https://docs.railway.com/integrations/api#account-tokens-and-workspace-tokens)).
- A project token only works for its own environment. Its environment must be the one in `environment-id`. Otherwise Railway answers with "forbidden" or "not found" errors.
- The wrong `token-type` for a token fails (for example a project token with the default `bearer`). The error is `Railway API authentication failed`, or a `Railway GraphQL error during: …` whose details say the request is not authorized.
- Store the token in `secrets`, never in `vars` or in the workflow file.

### Environment and service IDs

In the Railway dashboard, open the project and press `Cmd + K` (macOS) or `Ctrl + K` (Windows/Linux). The command palette has "Copy Environment ID" and "Copy Service ID" entries. Both are UUIDs.

The IDs are not secrets. Store them as repository or environment variables (`vars`), as in the examples.

### Service labels

Each `services` line is `label:service_id`. The line is split at the first `:`, so a label can never contain `:`. Blank lines are ignored.

A label:

- must not be empty, and must be unique within `services`;
- must point at a service ID not used on another line (each Railway service is listed once);
- must not contain control characters, the line separators U+2028 and U+2029, commas, `[` or `]`.

Spaces, `/`, other punctuation and non-ASCII letters are fine.

Other inputs:

- `first-service` follows the same rules. It also must not contain `:` or `%`.
- `registry-username` must not contain line breaks, `%`, `[` or `]`.
- `api-token` must not contain line breaks or `%`.

### Private registries

The registry host is taken from `image`, with Docker's own rule:

| `image` | Registry host |
| --- | --- |
| `myorg/app:1.2.3`, `nginx:1.27` | Docker Hub (`https://index.docker.io/v1/`) |
| `docker.io/myorg/app:1.2.3` | Docker Hub (`https://index.docker.io/v1/`) |
| `ghcr.io/myorg/app:1.2.3` | `ghcr.io` |
| `registry.example.com/team/app:1.2.3` | `registry.example.com` |

The first path segment is a host only when it contains a `.` or is `localhost`. Otherwise the image is on Docker Hub.

When `registry-username` and `registry-password` are set, they can go to **two** places:

1. **The image's registry**, through `docker login` on the runner, so the digest can be resolved. This happens only when `resolve-to-digest` is `true` and `image` is not already pinned with `@sha256:`.
2. **Railway**, with the image update, so Railway can pull the image. Railway needs the Pro plan for private registry credentials ([Railway docs](https://docs.railway.com/builds/private-registries#requirements)).

> [!WARNING]
> **`image` must be trusted.** The registry credentials go to whatever host `image` names. Never build `image`, `registry-username` or `registry-password` from untrusted input, such as a pull request title, branch name or issue text.

Other details:

- The post step runs `docker logout` for that host, even after a failed login. On a persistent self-hosted runner this also removes any login to the same host that existed before the job.
- `docker login` gets about 1 minute and the digest lookup about 2 minutes. Then they are stopped, so an unresponsive registry fails the step instead of hanging the job.
- `resolve-to-digest: true` needs `docker buildx` on the runner (see [Runner requirements](#runner-requirements)).

### Digests and mutable tags

A **tag** (`myapp:latest`) can move to a new image at any time. A **digest** (`myapp@sha256:...`) names one exact image and never changes.

By default, the action resolves your image tag to its digest (`sha256:...`) before it calls Railway's API. This prevents a race:

> You push `myapp:latest` and trigger a deploy. Meanwhile a different build also pushes `myapp:latest`. Railway resolves the tag when it pulls, so it may pull the _other_ build's image into _your_ deployment.

With the digest, Railway gets `ghcr.io/myorg/myapp@sha256:<exact-digest>`, which cannot change. The image that reaches your container is exactly the one you tested.

If you make sure your tags never move (for example `sha-${{ github.sha }}` tags), you can set `resolve-to-digest: false`. The action then refuses a reference that looks mutable, unless you also set `allow-mutable-tag: true`.

The mutable-tag check is a **heuristic** (a simple guess). It only recognises `latest`, `main`, `master`, `develop`, `stable` and a missing tag. Other moving tags such as `prod`, `edge` or `v1` are not detected. Digest resolution is the real protection.

### Dry run

Set `dry-run: true` to see what the action would do:

- Inputs are validated, and the mutable-tag check runs as usual.
- Each Railway API request is logged instead of sent. Credentials in the logged request are redacted.
- Digest resolution is skipped (no `docker` call). A stub digest is used in the logged requests.
- Nothing changes on Railway. `deployed-services` and `failed-services` are written empty. `image-tag` and `deployment-ids` are not written.

The old `DRY_RUN` environment variable is no longer read. If a truthy `DRY_RUN` is set and the `dry-run` input is not, the step fails with `DRY_RUN environment variable is no longer supported`. It does not deploy for real.

### Runner requirements

- **Node 24**, provided by the runner (`using: node24`). GitHub-hosted runners are fine. Self-hosted runners need **actions/runner v2.328.0 or newer**. macOS 13.4 or earlier and ARM32 can't run node24 actions.
- **`docker buildx`**, required when `resolve-to-digest: true` (the default) and `image` is not already pinned with `@sha256:`. It is pre-installed on `ubuntu-latest`. On a runner without docker, either install docker and buildx, or set `resolve-to-digest: false` and use an immutable tag or `@sha256:` reference (or set `allow-mutable-tag: true`).
- **Linux runners** are the supported configuration. `windows-latest` and `macos-latest` may work without docker, but are not tested.

### Railway security updates

Railway's automatic security updates (changelog, 2026-10-30) may redeploy affected services with an updated image. Railway does not say which images are in scope. If this applies to your services, the running image can differ from the `image-tag` output.

## Security

- Store the Railway token and registry password in `secrets`, never in `vars` or the workflow file.
- Never build `image`, `registry-username` or `registry-password` from untrusted input. See [Private registries](#private-registries).
- The action needs no `GITHUB_TOKEN` scopes. `permissions: {}` is enough.
- The token is sent only to `https://backboard.railway.com/graphql/v2`. If you use an egress allowlist, allow this host.

See [SECURITY.md](SECURITY.md) for what the action does with your secrets and how to report a vulnerability.

## Versioning

| Pin style | Example | Trade-off |
| --- | --- | --- |
| Full commit SHA (recommended for production) | `@<full-commit-sha> # vX.Y.Z` | Cannot be changed under you |
| Specific version tag | `@vX.Y.Z` | A tag, so it can be moved. It becomes immutable only once immutable releases are enabled for this repository |
| Rolling major tag (used in the examples) | `@v2` | Moves to every stable v2 release |

To pin a SHA: replace `@v2` with the 40-character commit SHA of the release you want. Keep the version in a comment, so Dependabot can update it:

```yaml
uses: mediazard/railway-image-update-action@<full-commit-sha> # vX.Y.Z
```

To keep SHA pins current, enable Dependabot for GitHub Actions:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

See [SECURITY.md](SECURITY.md) for the full policy, and [CHANGELOG.md](CHANGELOG.md) for changes between versions.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The action is TypeScript under `src/`, bundled with `@vercel/ncc` into the committed `dist/index.js`. Runtime dependencies are listed in `package.json`.

## License

[MIT](LICENSE)
