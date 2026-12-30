# @izgateway/dependency-scripts

> Shared dependency management and security update scripts for IZGateway projects

[![npm version](https://img.shields.io/github/package-json/v/IZGateway/izg-dependency-scripts)](https://github.com/IZGateway/izg-dependency-scripts/packages)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🎯 What is this?

A collection of automated scripts for managing npm dependencies and fixing security vulnerabilities in IZGateway projects. These scripts are used in CI/CD pipelines to keep dependencies up-to-date and secure.

## 📦 Installation

### GitHub Packages (Private)

**Configure npm registry:**
```bash
echo "@izgateway:registry=https://npm.pkg.github.com" >> .npmrc
```

**Install package:**
```bash
npm install --save-dev @izgateway/dependency-scripts
```

**For CI/CD, add to workflow:**
```yaml
- name: Setup npm authentication
  run: echo "//npm.pkg.github.com/:_authToken=${{ secrets.NPM_TOKEN }}" > .npmrc
```

## 🚀 Usage

### As npm scripts (Recommended)

Add to your `package.json`:
```json
{
  "scripts": {
    "fix-vulnerabilities": "fix-vulnerabilities && npm install && npm audit",
    "test-overrides": "test-overrides",
    "update-overrides": "update-overrides"
  }
}
```

Then run:
```bash
npm run fix-vulnerabilities
```

### As CLI commands

After installation, commands are available globally in your project:
```bash
fix-vulnerabilities    # Fix all security vulnerabilities
test-overrides         # Remove unnecessary overrides
update-overrides       # Update existing overrides to latest
```

### In GitHub Actions

**Note:** In CI/CD environments, call scripts using `node` explicitly to avoid execution issues.

```yaml
- name: Install dependencies
  run: npm ci

- name: Fix vulnerabilities
  run: node node_modules/@izgateway/dependency-scripts/fix-all-vulnerabilities.js
  
- name: Update overrides
  run: node node_modules/@izgateway/dependency-scripts/update-overrides.js
  
- name: Test overrides
  run: node node_modules/@izgateway/dependency-scripts/test-overrides.js
  
- name: Update package-lock
  run: npm install
```

## 🛡️ Shared GitHub Actions

This repository also hosts reusable composite GitHub Actions for IZGateway CI/CD pipelines.
Because they are composite actions (not reusable workflows), they run inside the **calling job's
workspace** — no artifact upload/download is needed to access built JARs.

---

### `cve-scan` — OWASP Dependency Check

**Path:** `.github/actions/cve-scan/action.yml`

Runs OWASP Dependency Check against a JAR or directory using NVD + OSS Index as vulnerability
sources. The Central Analyzer is disabled because OSS Index matches by GAV coordinates natively
and NVD matching is accurate from POM metadata alone in a clean Maven build.

#### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `project-name` | ✅ | — | Display name in the dependency-check report |
| `scan-path` | ✅ | — | Path to the JAR or directory to scan |
| `oss-index-username` | ✅ | — | Sonatype OSS Index username |
| `oss-index-password` | ✅ | — | Sonatype OSS Index API token |
| `nvd-api-key` | ✅ | — | NVD API key |
| `suppression-file` | ❌ | `./dependency-suppression.xml` | Path to OWASP suppression XML |
| `report-output-dir` | ❌ | `target/site` | Directory for HTML/JSON report output |
| `fail-on-cvss` | ❌ | `7` | Minimum CVSS score that fails the build (0–10) |
| `continue-on-error` | ❌ | `false` | Set to `true` to report vulnerabilities without failing the build |
| `artifact-name` | ❌ | `DependencyCheck` | Name of the uploaded report artifact; set to `''` to skip upload |

#### Usage

Replace the inline `Cache Dependency-Check NVD data` + `Dependency Check` steps in your
`maven.yml` with:

```yaml
    - name: CVE Scan
      uses: IZGateway/izg-dependency-scripts/.github/actions/cve-scan@main
      with:
        project-name: My Project Name
        scan-path: target/${{ env.IMAGE_TAG }}.jar
        oss-index-username: ${{ secrets.OSS_INDEX_USERNAME }}
        oss-index-password: ${{ secrets.OSS_INDEX_PASSWORD }}
        nvd-api-key: ${{ secrets.NVDAPIKEY }}
        artifact-name: DependencyCheck    # omit or set to '' to skip upload
```

> **Note:** The report upload is handled inside the action (always runs, even on scan failure).
> You no longer need a separate `upload-artifact` step in your calling workflow.

#### Pinning to a release

`@main` always tracks the latest action. For stability in production workflows, pin to a tag:

```yaml
      uses: IZGateway/izg-dependency-scripts/.github/actions/cve-scan@v1.1.0
```

#### Why `--disableCentral`?

The Central Analyzer queries Maven Central's REST API to enrich CPE identifiers for NVD lookups.
In a clean-build CI pipeline:
- **OSS Index** matches by `group:artifact:version` natively — it doesn't use CPE at all.
- **NVD** matching is accurate from the POM's GAV metadata alone for standard artifacts.
- Central makes additional outbound HTTP calls, adding latency and a rate-limit failure mode.

`--disableCentral` is therefore the correct setting for all IZGateway Maven projects.

---

### `ecr-scan-report` — ECR / Inspector2 Scan Report

**Path:** `.github/workflows/ecr-scan-report.yml`

Reusable workflow (`on: workflow_call`) that retrieves AWS Inspector2 findings for a specific
ECR image tag, filters them to vulnerabilities known at release time (`vendorCreatedAt ≤ release-date`),
and uploads JSON, CSV, and HTML scan report files as a GitHub Actions artifact using the CDC
naming convention (`YYYYMMDD_{pkg}_vX.Y.Z_InspectorScan.{ext}`).

The job runs with `continue-on-error: true` — a scan failure will never block a release.

#### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `ecr-repository` | ✅ | — | ECR repository name (e.g. `izgateway-dev-phiz-web-ws`) |
| `image-tag` | ✅ | — | Image tag pushed to ECR — `{version}-RELEASE-{run}` format |
| `gh-pkg-name` | ✅ | — | GitHub package name used in CDC file naming (e.g. `izgw-hub`) |
| `release-date` | ✅ | — | ISO date (`YYYY-MM-DD`) — filters findings to `vendorCreatedAt ≤ this date` |
| `aws-region` | ❌ | `us-east-1` | AWS region where Inspector2 is enabled |
| `artifact-retention-days` | ❌ | `90` | Days to retain the uploaded scan artifact |

The workflow uses `secrets: inherit` — no explicit secret mapping is required in the caller.

#### Usage

Add an `ecr-scan-report` job to your release/publish workflow after the job that pushes to ECR.
That job must expose `image_tag` and `release_date` as named outputs.

```yaml
jobs:
  push-to-aphl:
    outputs:
      image_tag:    ${{ steps.push.outputs.image_tag }}
      release_date: ${{ steps.push.outputs.release_date }}
    steps:
      # ... build and push steps ...
      - name: Set outputs
        id: push
        run: |
          echo "image_tag=${VERSION}-RELEASE-${{ github.run_number }}" >> "$GITHUB_OUTPUT"
          echo "release_date=$(date -u +%Y-%m-%d)" >> "$GITHUB_OUTPUT"

  ecr-scan-report:
    uses: IZGateway/izg-dependency-scripts/.github/workflows/ecr-scan-report.yml@v1
    needs: [push-to-aphl]
    if: always() && needs.push-to-aphl.result == 'success'
    permissions:
      id-token: write   # required for OIDC token exchange (AWS credential configuration)
      contents: read    # required for actions/checkout inside the called workflow
    with:
      ecr-repository: <your-ecr-repo-name>
      image-tag:      ${{ needs.push-to-aphl.outputs.image_tag }}
      gh-pkg-name:    <your-github-package-name>
      release-date:   ${{ needs.push-to-aphl.outputs.release_date }}
    secrets: inherit
```

#### IAM requirement

The calling repository must have `AWS_ROLE_ARN` set as a repository or environment variable
(**Settings → Secrets and variables → Variables**). This is the ARN of the OIDC role assumed
during the workflow run.

The OIDC role must include `inspector2:ListFindings`.
Adding this permission to all service OIDC roles is tracked in
[IGDD-2151](https://izgateway.atlassian.net/browse/IGDD-2151).

---

### `report-ci-failure` — File a Jira ticket when a CI job fails

**Path:** `.github/actions/report-ci-failure/action.yml`

Composite action that reports a failed job as a Jira ticket through the Jira REST API
(version 2). Add it as the **last step** of the job you want reported. It reports every time it
runs, so the step's `if:` decides when to report.

#### How repeats work

The ticket summary is:

```
IZG CI failure: <component> - <workflow> - <failure description>
```

The failure description is the `reason` input if given. Otherwise it is the name of the
**last** failed step in the calling job, so an earlier `continue-on-error` step that failed is
not picked. If the lookup fails, it is `unknown step`. The summary has no date, run ID or SHA,
and is cut to one line of 255 characters.

The action adds a hidden label `ci-failure-<first 12 hex of sha1(summary)>` to the ticket,
then on every report searches the project for an **open** ticket (status category not Done)
with that label:

- **Found:** it adds a comment to that ticket and changes nothing else.
- **Not found:** it creates a new ticket. So a failure after the ticket is Done opens a new one.

A different failed step gives a different summary, and so its own ticket. **Step names
matter:** renaming a step changes the key.

The description and comments contain run metadata and a link to the run only: repository,
workflow, event, ref, commit, run URL, failure, PR URL (if given) and UTC time. They never
include logs, because the calling repositories are public.

#### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `component` | ✅ | — | Used in the summary, and the default Jira component, e.g. `BOM`, `Configuration Console`, `Transformation Console` |
| `jira-api-url` | ✅ | — | Pass `secrets.JIRA_API_URL`. Any trailing `/rest/api/<n>` is removed; version 2 is always used. |
| `jira-auth` | ✅ | — | Pass `secrets.JIRA_API_AUTH_BASE64` (Base64 of `user-email:api-token`) |
| `reason` | ❌ | `''` | Failure description to use instead of the detected step (for warning-only failures) |
| `pr-url` | ❌ | `''` | PR the run was trying to merge |
| `github-token` | ❌ | `github.token` | Used only for the failed-step lookup |
| `project-key` | ❌ | `IGDD` | Jira project |
| `issue-type` | ❌ | `Bug` | Issue type for new tickets |
| `components` | ❌ | the `component` input | Comma-separated component names for new tickets |
| `labels` | ❌ | `ci-failure` | Comma-separated labels for new tickets; the repeat-detection label is always added |
| `priority` | ❌ | `''` | Priority name; empty uses Jira's default |
| `assignee-account-id` | ❌ | `''` | Atlassian account ID; empty uses Jira's default |
| `epic-key` | ❌ | `''` | Parent epic, e.g. `IGDD-1234` |
| `sprint` | ❌ | `active` | `active` = the active sprint on `board-id` (backlog if there is none); `none` = backlog |
| `board-id` | ❌ | `27` | Board for the active-sprint lookup (27 is "IGDD Scrum") |
| `ai-use` | ❌ | `NA` | IGDD "AI Use" dropdown. A Bug can't be closed until it is set; empty leaves it unset |

Fields only apply when a ticket is **created**. A repeat comment never changes them, so
anything someone has edited on the ticket is kept.

#### Outputs

| Output | Description |
|---|---|
| `issue-key` | Ticket created or commented on, e.g. `IGDD-1234` |
| `issue-url` | Its browse URL |
| `result` | `created` or `commented` |

The run's step summary also links to the ticket.

#### Errors

- A failed create or comment fails the step, showing the HTTP status and Jira's error
  message (for example an unknown component). The credential is never printed.
- A failed search logs a warning and creates a ticket anyway, so a report is never lost.
- A failed active-sprint lookup logs a warning and creates the ticket in the backlog.
- Each Jira call gives up after 10 seconds to connect or 30 seconds in total, and the
  failed-step lookup after 60 seconds (it then reports `unknown step`), so an unresponsive
  Jira or GitHub API can't hold the failed job for hours.

#### Caller requirements

- Grant `actions: read` in the workflow's `permissions:` so the failed step can be looked up.
  Without it, the report is still made, as `unknown step`.
- Make it the last step of the job.
- Gate it with `if: failure() && github.event_name == 'schedule'`, so manual runs don't file
  tickets.
- The org secrets `JIRA_API_URL` and `JIRA_API_AUTH_BASE64` must be shared with the calling
  repository. Credentials are passed as inputs because composite actions cannot read
  `secrets.*` (same as `cve-scan`). **Never hardcode a credential** in a workflow.
  A repo-level secret with the same name overrides the org secret: `izg-configuration-console`
  has its own `JIRA_API_URL` / `JIRA_API_AUTH_BASE64`, so it reports with those.

#### Usage

```yaml
permissions:
  contents: read
  actions: read

jobs:
  update:
    steps:
      # ... the job's own steps ...

      - name: Report failure to Jira
        if: failure() && github.event_name == 'schedule'
        uses: IZGateway/izg-dependency-scripts/.github/actions/report-ci-failure@v1
        with:
          component: Configuration Console
          jira-api-url: ${{ secrets.JIRA_API_URL }}
          jira-auth: ${{ secrets.JIRA_API_AUTH_BASE64 }}
          pr-url: ${{ env.PR_URL }}
          # optional, for example:
          # components: Configuration Console, Build / Deploy
          # sprint: none    # backlog instead of the active sprint
```

#### Self-test

`.github/workflows/test-report-ci-failure.yml` (manual run only) fails a step on purpose and
reports it, so it is red by design and creates a real IGDD test ticket that the person running
it closes. Run it twice with the same input, at least a minute apart (Jira's search index can
lag a new ticket), to check that the second run becomes a comment on the first ticket.

---

### `maven-security-updates` — Nightly patch updates for Maven projects

**Path:** `.github/workflows/maven-security-updates.yml` (reusable workflow)

Applies **patch** releases to the dependency and plugin versions a Maven project sets itself,
then opens a PR as `izg-dependency-bot`. Versions managed upstream (by `izgw-bom`) and anything
in the caller's exclusions file are never changed. The bot's commit is created through the
GitHub API, so GitHub signs it and it shows as **Verified**.

- `auto-merge: true` names the branch `security-updates/nightly-*`. The
  `auto-merge-security-update` workflow below merges it once CI passes. An older open nightly
  PR is closed as superseded.
- `auto-merge: false` names it `security-updates/manual-*`; it waits for a human review.
- A second job watches the PR's CI run and re-runs it (up to `max-build-reruns` times) if it is
  cancelled while queued, which happens when the CI workflow has a `concurrency:` group.

#### Inputs

| Input | Default | Description |
|---|---|---|
| `base-branch` | `develop` | Branch to update and open the PR against |
| `auto-merge` | `false` | `true` for nightly runs that may be merged automatically |
| `maven-servers` | `github-bom` | Space-separated server ids from the pom's `<repositories>` that resolve from GitHub Packages |
| `java-version` | `21` | |
| `maven-version` | the `MAVEN_VERSION` variable | Overrides the Maven version. Leave unset to use the `MAVEN_VERSION` organization variable (see [Maven version](#maven-version)) |
| `exclusions-file` | `automation-exclusions.txt` | `groupId:artifactId` patterns that are never updated |
| `verify-command` | `mvn -B -ntp test-compile -DskipDependencyCheck=true` | Quick check before the PR is opened |
| `ci-workflow` | `maven.yml` | CI workflow file that builds PRs (watched for cancellation) |
| `ci-description` | `the CI build` | What CI checks, shown in the PR description |
| `branch-prefix` | `security-updates` | |
| `pr-labels` | `dependencies` | Comma-separated; each label must exist |
| `max-build-reruns` | `3` | |

Secrets `dependency-bot-app-id` and `dependency-bot-app-key` are required (org secrets
`DEPENDENCY_BOT_APP_ID` / `DEPENDENCY_BOT_APP_KEY`). Outputs: `pr-url`, `branch`.

#### What the calling repository needs

- The `izg-dependency-bot` GitHub App installed on the repository.
- `automation-exclusions.txt` listing what must never be bumped, for example `gov.cdc.izgw:*`
  and the BouncyCastle FIPS jars.
- In `pom.xml`, versions it owns held in properties (`versions:update-properties` only changes
  properties), and a `versions-maven-plugin` override setting `allowMinorUpdates=false`.
  `izgw-bom` sets `allowMinorUpdates=true`, and POM configuration beats `-D` flags, so without
  the override minor releases are applied too. `izgw-bom` also points `rulesUri` at
  `versions-rules.xml` in the project root, so that file must exist.

#### Usage

```yaml
# .github/workflows/security-updates.yml
name: Security Updates
on:
  schedule:
    - cron: "0 8 * * 1-5"
  workflow_dispatch:
    inputs:
      auto_merge:
        description: "Auto-merge the PR like a nightly run"
        type: boolean
        default: false
permissions:
  contents: read
  packages: read
  actions: write        # re-run a cancelled PR build
  pull-requests: read
concurrency:
  group: security-updates
jobs:
  security-updates:
    uses: IZGateway/izg-dependency-scripts/.github/workflows/maven-security-updates.yml@v1
    with:
      auto-merge: ${{ github.event_name == 'schedule' || inputs.auto_merge == true }}
      maven-servers: github-bom github-core
    secrets:
      dependency-bot-app-id: ${{ secrets.DEPENDENCY_BOT_APP_ID }}
      dependency-bot-app-key: ${{ secrets.DEPENDENCY_BOT_APP_KEY }}
```

---

### `auto-merge-security-update` — Approve and merge the bot's update PR after CI passes

**Path:** `.github/workflows/auto-merge-security-update.yml` (reusable workflow)

Call it from the CI workflow as a job that `needs:` the build, so it only starts after the
build, tests and deploy pass. It works for any ecosystem; set `allowed-files` to the files an
update may change. Before it approves and merges, it checks:

1. The PR is into `base-branch`, from this repository, opened by `bot-login`, on a
   `branch-prefix*` branch. Any other PR is skipped.
2. **Provenance:** the repository activity log shows that only `bot-login` ever wrote to the
   branch, it was never force-pushed, and its last write is the tested head commit.
3. **Content:** every changed file matches `allowed-files`, and every commit is authored by
   `bot-login` and committed and signed by GitHub (`web-flow`), with a verified signature.

Any check it cannot confirm refuses the merge. `github-actions[bot]` approves (repository
setting "Allow GitHub Actions to create and approve pull requests" must be on), and the bot
merges with `--match-head-commit`, so only the tested commit lands and the merge starts CI on
`base-branch`.

| Input | Default | Description |
|---|---|---|
| `base-branch` | `develop` | |
| `bot-login` | `izg-dependency-bot[bot]` | |
| `branch-prefix` | `security-updates/nightly-` | |
| `allowed-files` | `(^\|/)pom\.xml$` | Extended regex every changed path must match (npm: `^package(-lock)?\.json$`) |
| `merge-method` | `merge` | `merge`, `squash` or `rebase` |

```yaml
# In the CI workflow (for example maven.yml), after the build job:
  auto-merge-security-update:
    needs: build
    if: github.event_name == 'pull_request'
    permissions:
      contents: read
      pull-requests: write
    uses: IZGateway/izg-dependency-scripts/.github/workflows/auto-merge-security-update.yml@v1
    secrets:
      dependency-bot-app-id: ${{ secrets.DEPENDENCY_BOT_APP_ID }}
      dependency-bot-app-key: ${{ secrets.DEPENDENCY_BOT_APP_KEY }}
```

---

### Building-block actions for bot PRs

The two workflows above are short recipes built from these composite actions. Use the
workflows when they fit; use the actions directly to build a different flow (for example an
npm security-update workflow). Composite actions cannot read `secrets.*`, so tokens and keys
are inputs.

Inside a reusable workflow, `uses: ./.github/actions/...` points at the **caller's**
repository, so the workflows reference these actions as
`IZGateway/izg-dependency-scripts/.github/actions/<name>@v1`. To test a branch of this
repository end to end, point those refs at the branch temporarily.

| Action | Ecosystem | What it does | Key inputs |
|---|---|---|---|
| `setup-izg-maven` | Maven | JDK + Maven + `~/.m2/settings.xml` with GitHub Packages credentials. Maven comes from the Actions cache; on a cache miss it is downloaded from `archive.apache.org` with retries and checked against Apache's SHA-512 checksum. Can replace the hand-written JDK, Maven and `settings.xml` steps in any IZ Gateway Maven workflow. Run after checkout. Output `maven-version`. | `github-token`, `maven-servers`, `java-version`, `maven-version` |
| `maven-patch-updates` | Maven | Applies patch updates (skipping the exclusions file), runs a quick verify, writes the PR description. Changes files only; does not commit. Output `has-changes`. | `exclusions-file`, `verify-command`, `auto-merge`, `ci-description` |
| `open-signed-pr` | Any | Commits every modified tracked file as a **GitHub-signed** commit through the Git Data API, opens the PR from `<prefix>/nightly-*` or `<prefix>/manual-*`, and closes older nightly PRs. Outputs `pr-url`, `branch`, `head-sha`. | `token` (App token), `base-branch`, `auto-merge`, `branch-prefix`, `body-file`, `labels` |
| `rerun-cancelled-build` | Any | Waits for the PR's CI run and re-runs it if it was cancelled while queued (concurrency groups keep one pending run). Set `timeout-minutes` on the job. | `github-token`, `ci-workflow`, `branch`, `head-sha`, `max-reruns` |
| `auto-merge-bot-pr` | Any | Eligibility, provenance and content checks (fail closed), then approves as `github-actions[bot]` and merges as the bot with `--match-head-commit`. Run in a job that `needs:` the build. | `github-token`, `app-id`, `app-private-key`, `bot-login`, `base-branch`, `branch-prefix`, `allowed-files`, `merge-method` |

Example, replacing a hand-written `settings.xml` step in a Maven workflow:

```yaml
    - uses: actions/checkout@v7
    - uses: IZGateway/izg-dependency-scripts/.github/actions/setup-izg-maven@v1
      with:
        github-token: ${{ secrets.GITHUB_TOKEN }}
        maven-servers: github-bom github-core
        maven-version: ${{ vars.MAVEN_VERSION }}
```

#### Maven version

The Maven version is the Actions variable `MAVEN_VERSION` of the IZGateway organization. To
move every workflow to a new Maven release, change that variable (organization settings,
Secrets and variables, Actions, Variables). No file changes, and the next run of each
workflow uses the new version.

- The reusable workflow `maven-security-updates.yml` reads the variable itself. Its
  `maven-version` input is only an override.
- A workflow that calls `setup-izg-maven` directly must pass
  `maven-version: ${{ vars.MAVEN_VERSION }}`. Composite actions are given the version as an
  input.
- When the value is empty (a fork, or a repository that cannot see the variable), the action
  installs its built-in fallback version and says so in the log.
- To try a version before you change the variable, run one workflow with an explicit
  `maven-version`.

`setup-izg-maven` does not download Maven from Maven Central, which rate limits the shared
addresses of GitHub-hosted runners (HTTP 429). The first job in a repository, and the first
job after the cache entry is evicted, downloads Maven once from `archive.apache.org`.

---

## 🔧 Commands

### `fix-vulnerabilities`

**Comprehensive automated vulnerability fixer**

- ✅ Updates direct dependencies to latest compatible versions
- ✅ Adds overrides for transitive dependencies
- ✅ Handles parent package update scenarios intelligently
- ✅ Queries npm registry for latest versions
- ✅ Processes all severity levels (critical, high, moderate, low)

**Example:**
```bash
$ fix-vulnerabilities

🔍 Comprehensive Vulnerability Fixer - Analyzing and fixing vulnerabilities...

Found 13 vulnerable packages

⬆ jest-environment-jsdom: Updating direct dependency (29.7.0 → 30.2.0)
➕ jsdom: Adding override 28.1.0 (low, currently: 20.0.3)
➕ dompurify: Adding override 3.3.2 (moderate)

=== Applying Fixes ===
✅ Updated package.json
```

### `test-overrides`

**Analyzes and removes unnecessary overrides — without weakening security posture.**

For each entry in `package.json` `overrides`, the script trial-removes the override in
a scratch copy of your tree (under `os.tmpdir()`), runs `npm install --package-lock-only`,
and inspects the regenerated lockfile. If the natural resolution (what npm would pick
*without* the override) is at or above the override floor, the override is removed.
If the natural resolution would drop below the floor, the override is kept. The
consumer's working tree is not modified except for `package.json` (and only when
overrides were removed).

Each override receives one of three outcomes:

| Outcome   | Meaning                                                                |
| --------- | ---------------------------------------------------------------------- |
| `kept`    | Removing the override would cause at least one resolved instance to fall below the override floor. Override stays. |
| `removed` | Natural resolution already meets the floor everywhere (or the package is no longer in the graph). |
| `skipped` | The trial could not be completed (npm error, registry failure, non-string override, etc.). Override stays by default. |

**Exit codes:**

| Code | Meaning                                                                                          |
| ---- | ------------------------------------------------------------------------------------------------ |
| `0`  | Evaluation completed. Overrides may have been removed, kept, or skipped — all are normal outcomes. |
| `1`  | Genuine failure before/while evaluating: missing or unparseable `package.json` / `package-lock.json`, scratch setup failure, or an uncaught exception. |

A `skipped` outcome (e.g. an aliased `npm:<pkg>@<range>` override that isn't valid
semver, or a nested override object) is **not** an error and does not affect the exit
code. Callers detect whether `package.json` changed via `git diff`, the same contract
used by `update-overrides` and `fix-vulnerabilities` — they should invoke this script
without an error guard and expect `0` on any successful run.

**Example:**
```bash
$ test-overrides

Analyzing overrides via trial removal in a scratch tree...

Checking override: postcss@8.5.15
  ✓ Kept: natural resolution would drop to 8.4.31

Checking override: prismjs@1.30.0
  ✗ Removed: natural resolution: 1.30.0

Updated package.json — removed 1 override(s)

=== Override evaluation summary ===
  postcss@8.5.15  kept      (natural resolution would drop to 8.4.31)
  prismjs@1.30.0  removed   (natural resolution: 1.30.0)
```

### `update-overrides`

**Updates existing overrides to latest minor versions**

- Queries npm registry for each override
- Finds latest compatible version (same major)
- Updates package.json with newer versions

**Example:**
```bash
$ update-overrides

Updating packages in overrides section...

⬆ prismjs: 1.29.0 → 1.30.0
✓ dompurify: Already at latest (3.2.5)

=== Updated Overrides ===
  prismjs: 1.29.0 → 1.30.0

✓ Updated package.json with latest override versions
```

## 🔄 Typical Workflow

### Automated (CI/CD)

Our recommended workflow in `security-updates.yml`:
```yaml
1. ncu --target minor          # Update direct deps to latest minor
2. update-overrides            # Update existing overrides
3. fix-vulnerabilities         # Fix all vulnerabilities
4. test-overrides              # Remove obsolete overrides
5. npm install                 # Update lock file
6. Run tests                   # Verify everything works
7. Create PR                   # Submit for review
```

### Manual (Developer)

```bash
# Fix security issues
npm run fix-vulnerabilities
npm install
npm audit

# Run tests
npm test

# Commit changes
git add package.json package-lock.json
git commit -m "chore(deps): fix security vulnerabilities"
```

## 📋 Requirements

- **Node.js:** >= 18.0.0
- **npm:** >= 9.0.0
- **Dependencies:** semver (peer dependency)

## 🔒 Security

These scripts are designed with security in mind:

- ✅ Never installs packages without user awareness
- ✅ Only updates to non-breaking versions (same major)
- ✅ Logs all changes for review
- ✅ Works with `package-lock.json` for reproducibility
- ✅ Respects blocklist for known breaking changes
- ✅ Handles meta-packages to avoid peer dependency conflicts

**Blocklist:** Packages that require manual review:
- `immutable` - v3 → v5 breaks swagger-ui-react

**Meta-packages:** Packages that bundle multiple sub-packages:
- `typescript-eslint` - Bundles @typescript-eslint/eslint-plugin, @typescript-eslint/parser, etc.
  - When multiple sub-packages are direct dependencies, the script updates them **all together** to maintain version consistency
  - When only one sub-package is direct AND the meta-package is installed transitively, the script uses **overrides** to avoid peer dependency conflicts

## 📚 Documentation

- **Quick Start:** See [Installation](#installation) above
- **Detailed Guide:** See [SHARED_SCRIPTS_GUIDE.md](./SHARED_SCRIPTS_GUIDE.md) in this repo
- **API Reference:** Run commands with `--help` flag
- **Contributing:** See [CONTRIBUTING.md](./CONTRIBUTING.md)

## 🤝 Contributing

We welcome contributions! Please:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📊 Version History

See [CHANGELOG.md](./CHANGELOG.md) for detailed version history.

### Latest Releases

- **1.0.0** (2026-03-06) - Initial release with fix-vulnerabilities, test-overrides, update-overrides

## 🐛 Issues

Found a bug or have a feature request?

1. Check [existing issues](https://github.com/IZGateway/izg-dependency-scripts/issues)
2. Create a new issue with:
   - Description of the problem
   - Steps to reproduce
   - Expected vs actual behavior
   - Your environment (Node version, npm version, OS)

## 📄 License

MIT © IZGateway Team

See [LICENSE](./LICENSE) file for details.

## 🙋 Support

- **Documentation:** This README and [SHARED_SCRIPTS_GUIDE.md](./SHARED_SCRIPTS_GUIDE.md)
- **Issues:** [GitHub Issues](https://github.com/IZGateway/izg-dependency-scripts/issues)
- **Team:** Contact IZGateway development team

## 🔗 Related Projects

- [izg-configuration-console](https://github.com/IZGateway/izg-configuration-console)
- [izg-transformation-ui](https://github.com/IZGateway/izg-transformation-ui)
- [izgw-hub](https://github.com/IZGateway/izgw-hub)

---

**Made with ❤️ by the IZGateway Team**
