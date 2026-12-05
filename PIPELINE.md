# GitHub Actions — Pipeline Design: Online Booking Platform

Workflow file: `.github/workflows/ci-cd.yml`

## 0. Assumptions

- **Monorepo with npm workspaces**: `frontend/` (React + TS) and `backend/` (Node.js + TS), one root `package-lock.json`.
- The root `package.json` provides the scripts `lint`, `format:check`, `typecheck` and `build`, and each workspace has a `test` script (Jest).
- A `Dockerfile` at the repo root builds one image containing the API and the built frontend.
- Hosting: any cloud container platform. **The deployment is simulated** (echo steps), as the assignment allows.
- Production approval comes from a GitHub **Environment** called `production` with required reviewers, configured in *Settings → Environments*.

## 1. Pipeline architecture

```mermaid
flowchart LR
    T(["Trigger<br/>PR to main · push to main"]) --> L["lint<br/>ESLint · Prettier · tsc"]
    T --> TB["test-backend<br/>Jest + PostgreSQL service"]
    T --> TF["test-frontend<br/>Jest"]

    L --> B["build<br/>npm run build + Docker image"]
    TB --> B
    TF --> B

    B -->|"only on push to main"| A{{"Manual approval<br/>(production environment)"}}
    A --> D["deploy-production<br/>(simulated) + smoke test"]

    subgraph "Stage 1 — parallel"
        L
        TB
        TF
    end
```

| Event | lint / tests | build | deploy |
|---|---|---|---|
| Pull request → main | ✅ | ✅ (checks it builds) | ❌ never |
| Push (merge) → main | ✅ | ✅ | ✅ after approval |

## 2. Key decisions

### Triggers
- **`pull_request` to main**: every feature or fix branch is checked *before* it can be merged. I don't also trigger on `push` to feature branches, because a branch with an open PR would then run everything twice.
- **`push` to main**: the merge result is checked again. The code on main can differ from the PR branch if main moved in between, so this is the run that is allowed to deploy.
- PRs and main run **the same checks**. The only difference is that **deployment runs only on main**.

### Parallelism vs. sequencing
- `lint`, `test-backend` and `test-frontend` **don't depend on each other**, so they run in parallel. Total time ≈ the slowest one, not the sum.
- `build` uses `needs: [lint, test-backend, test-frontend]`. There's no point building an image from code that fails its checks.
- `deploy-production` uses `needs: build`. It deploys exactly what was built and tested.
- Trade-off: building in parallel with the tests would be faster, but it would waste runner minutes on broken commits. I chose fast feedback on the cheap checks plus no wasted builds.

### Caching
- `actions/setup-node` with `cache: npm` caches the **npm download cache (`~/.npm`)**.
- **Cache key = hash of `package-lock.json`**. When a dependency changes, the lockfile changes, the key changes, and a fresh cache is created. That's automatic invalidation.
- Why `~/.npm` and not `node_modules`? `npm ci` deletes `node_modules` anyway, and the npm cache is safe across OS and Node versions. It cuts install time from about a minute to a few seconds without risking stale or broken modules.
- Docker layer caching (`docker/build-push-action` with `cache-from: type=gha`) would be the next improvement for the build job.

### Dependencies between jobs
- Each job runs on a **fresh VM**, so each one runs `npm ci`. Thanks to the cache, that's fast.
- Build outputs are shared with **artifacts**: `build` uploads the Docker image (`image.tar`), and `deploy` downloads that exact file. **Build once, deploy the same thing.** Nothing is rebuilt at deploy time.

### Failure handling
- If **any** of lint, the tests or the build fails, the following jobs are **skipped** (that's how `needs` works). Nothing broken reaches production.
- **Branch protection** on main requires the CI checks to pass before a PR can be merged, so failures block merging.
- Coverage reports are uploaded with `if: always()`, so they're available **even when tests fail**, which helps debugging.
- `timeout-minutes` on every job stops a hung test or build from blocking the pipeline (and burning minutes) for 6 hours.

### Deployment and security
- **Same workflow**, but the deploy job only runs on `push` to `main`. One file shows the whole flow, and the deploy can reuse the build artifact directly.
- **Protected `production` environment** with required reviewers: someone has to click *Approve* before the deploy job starts.
- **Secrets** (`DEPLOY_TOKEN`) are stored as *environment secrets*. They're only available to jobs that use the `production` environment, never to PR runs, and GitHub masks them in logs.
- `permissions: contents: read` gives least privilege.
- A deploy-level `concurrency` group allows **only one deployment at a time**, and it's never cancelled midway.
- Images are tagged with the **commit SHA**, so every deployed version is traceable and easy to roll back to.

## 3. Scenario answers

**1. Tests now take 15 minutes. How do you reduce pipeline time?**
- **Shard** the tests across a matrix of parallel jobs, e.g. `strategy.matrix.shard: [1, 2, 3, 4]` with `jest --shard=${{ matrix.shard }}/4`. That gives roughly 4× less wall time.
- On PRs, run only the tests related to changed files (`jest --changedSince=origin/main`), and run the full suite on main.
- Use `paths` filters so a frontend-only change doesn't run the backend tests.
- Keep the cheap checks (lint) separate so developers get fast feedback.

**2. The team adds a staging environment. How does the deployment flow change?**
`build → deploy-staging (automatic, on every merge to main) → smoke tests on staging → deploy-production (manual approval)`.
Staging gets its own GitHub Environment with its own secrets and database. Production `needs: deploy-staging`, so code only reaches production after it has been proven on staging, and it's the **same image** in both places.

**3. A developer pushes several commits quickly. Should every run execute?**
No. For PRs, `concurrency` with `cancel-in-progress: true` cancels the older runs, because only the latest commit matters. That saves minutes and gives faster feedback. On main, runs are **not** cancelled: every merged commit should be checked, and a deployment must never be killed halfway.

**4. Dependency installation repeats in several jobs. Is there a better approach?**
Each job is a separate machine, so some installation is unavoidable. The options are:
- **What I used:** the npm cache keyed on `package-lock.json`, so `npm ci` takes seconds. It's simple and safe.
- Cache the whole `node_modules` folder keyed on the lockfile hash. It's even faster, but riskier (OS/Node version mismatches).
- Install once in a setup job and pass `node_modules` as an artifact. Uploading and downloading a large folder is often slower than a cached `npm ci`, so it's usually not worth it.
- Use a prebuilt CI Docker image with the dependencies baked in, for very large projects.

**5. A deployment fails halfway through. How do you reduce the risk of a broken environment?**
- **Immutable images tagged by SHA**: rolling back means redeploying the previous tag.
- **Zero-downtime strategies** (rolling or blue-green): the new version only receives traffic after its health check passes. If it fails, the old version keeps serving.
- A **smoke test after deploy**. If it fails, trigger an automatic rollback (a step with `if: failure()`).
- **Backward-compatible database migrations** (expand then contract), so old and new code both work with the schema during the rollout.
- **Deploy concurrency** so two deployments never overlap.
- Staging first, so most problems are caught before production.
