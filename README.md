# ITSD 85 Lab 6: Automated CI/CD Pipeline

**Student(s):** Kian Mark D. Gonzales  
**Section:** BSIT 4C  
**Instructor:** Rinante Buntod

## What this project does

This project implements a zero-cost, end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline for a containerized Node.js web API (`itsd85-cicd-lab`). Every push or pull request targeting `main` is automatically linted with ESLint and validated with Node.js's built-in test runner (`node:test`) on a GitHub-hosted runner. Protected by a `Protect main` branch ruleset, only verified pull requests can merge into `main`, triggering a self-hosted runner on an isolated Ubuntu Server virtual machine (`itsd85-server`) to rebuild the Docker image tagged with the exact Git commit SHA, redeploy via Docker Compose, and verify live service health at `/health`.

## Pipeline diagram

![CI/CD Pipeline Diagram](docs/pipeline.png)

## How to run locally

Clone the repository, install dependencies, and run linting, automated tests, and the local development server:

```bash
git clone git@github.com:NinongMark/itsd85-lab6-bsit4c-gonzales.git
cd itsd85-lab6-bsit4c-gonzales
npm install
npm run lint
npm test
npm run dev
```

Once running, verify the endpoints in your browser or via `curl`:

* Web UI: `http://localhost:3000/` (displays `Deployed version: dev`)
* Health endpoint: `http://localhost:3000/health` (returns `{"status":"ok","version":"dev"}`)
* Addition API: `http://localhost:3000/api/add?a=2&b=3` (returns `{"result":5}`)

## How the deployment works

The pipeline is defined in `.github/workflows/ci-cd.yml` and executes across two sequential jobs:

1. **Continuous Integration (`test` job on `ubuntu-latest`):**
   * Triggered on every `push` to `main`, `pull_request` targeting `main`, and manual `workflow_dispatch`.
   * Checks out the repository (`actions/checkout@v7`), sets up Node.js 24 (`actions/setup-node@v7`), installs exact locked dependencies (`npm ci`), runs static analysis (`npm run lint`), and executes unit/integration tests (`npm test`).
   * Enforced as a required status check by the active `Protect main` branch ruleset, blocking direct pushes (`GH013`) and preventing pull requests with failing tests from merging.

2. **Continuous Deployment (`deploy` job on `[self-hosted, linux, deploy]`):**
   * Gated by `needs: test` and `if: github.event_name == 'push' && github.ref == 'refs/heads/main'`, ensuring pull requests never trigger deployments and broken builds never reach production.
   * The `itsd85-server` systemd runner service polls GitHub over outbound HTTPS behind VirtualBox NAT (requiring no public IP or open inbound firewall ports).
   * Sets `APP_VERSION=${{ github.sha }}`, rebuilds and restarts the container (`docker compose -p itsd85 up -d --build --remove-orphans`), polls `http://localhost:8080/health` up to 15 times to confirm the live container serves the exact commit SHA, and prunes dangling image layers (`docker image prune -f`) while preserving commit-tagged images for instant rollback.

## Results

| Test | Expected Result | Actual Result | Push-to-Live Time (min:sec) | Screenshot |
| :--- | :--- | :--- | :--- | :--- |
| **Test A — Direct Push / Good Change** | Direct push blocked by ruleset; valid PR passes `test`, merges, and deploys new commit SHA | Direct push rejected (`GH013`); PR #1 merge (`40851dc`) passed `test` (7s) and `deploy` (54s), updating `localhost:8080` | `1:08` | [`docs/screenshots/cp6-deploy-green.png`](docs/screenshots/cp6-deploy-green.png) |
| **Test B — Broken Change Blocked** | `test` fails (`✗`), PR merge blocked by required check, live server unchanged | Commit `7dd96a6` failed `test` (16s); merge button blocked with *Some checks were not successful*; server stayed on previous commit | `n/a` | [`docs/screenshots/part7-test-b-blocked.png`](docs/screenshots/part7-test-b-blocked.png) |
| **Test C — Rollback (Method 1: Git Revert)** | Revert commit passes PR checks, merges to `main`, and redeploys previous code under a new commit SHA | Revert commit merged via PR, passing CI and redeploying original app under new SHA | `1:12` | [`docs/screenshots/part7-test-c-pr-passed.png`](docs/screenshots/part7-test-c-pr-passed.png) |
| **Test C — Rollback (Method 2: Image Switch)** | Server switches back to a previously built `itsd85-app:<sha>` image without rebuilding within seconds | Switched container to cached `itsd85-app:<sha>` via `--no-build`; `/health` confirmed prior SHA | `0:06` | [`docs/screenshots/cp6-localhost-initial.png`](docs/screenshots/cp6-localhost-initial.png) |

## Screenshots

* [Checkpoint 2 — Local Dev App on `localhost:3000`](docs/screenshots/cp2-local-dev.png)
* [Checkpoint 6a — Self-Hosted Runner (`itsd85-server`) in `Idle` Status](docs/screenshots/cp6-runner-idle.png)
* [Checkpoint 6b — Initial Automated Deployment (`51463ad`) on `localhost:8080`](docs/screenshots/cp6-localhost-initial.png)
* [Checkpoint 6c — Green CI/CD Workflow Execution (`40851dc`)](docs/screenshots/cp6-deploy-green.png)
* [Part 7 — Active `Protect main` Ruleset Required Status Checks](docs/screenshots/part7-ruleset-checks.png)
* [Part 7 Test A — Direct Push Blocked by Ruleset (`GH013`)](docs/screenshots/part7-ruleset-test-a.png)
* [Part 7 Test B — Failing `test` Check Blocks Pull Request Merge](docs/screenshots/part7-test-b-blocked.png)
* [Part 7 Test C — Passing `test` Check Unlocks Pull Request Merge](docs/screenshots/part7-test-c-pr-passed.png)
* [Part 7 Test C — Merged Commit Live on `localhost:8080` (`40851dc`)](docs/screenshots/part7-test-c-localhost-merged.png)

## Paper

* [ITSD 85 Lab 6 IEEE Research Paper (PDF)](docs/paper.pdf)