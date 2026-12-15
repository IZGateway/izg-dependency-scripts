# Design

## Context

See `proposal.md` (Why) for the failure and `specs/maven-distribution-setup/spec.md` for the required behaviour. Facts that shape the approach:

- `setup-izg-maven` is a composite action with three steps: `actions/setup-java@v6`, `stCarolas/setup-maven@v5.1`, and a bash step that writes `~/.m2/settings.xml`. Only the second step changes.
- The reusable workflow `maven-security-updates.yml` calls the action as `...setup-izg-maven@v1`. A PR to this repository does not exercise the changed action through that workflow until the release moves `v1`.
- `archive.apache.org/dist/maven/maven-3/<version>/binaries/` holds every Maven release and a `.sha512` file for each. Apache's CDN (`dlcdn.apache.org`) holds current releases only; on 2026-12-15 it returned 404 for 3.9.14.
- All callers run on `ubuntu-latest`. The runner image has its own Maven on `PATH`, at a version the image controls.

## Goals / Non-Goals

**Goals:**

- The whole change to the action is a few steps in `action.yml`. No script file, no new input, no new third-party action.
- A Maven version change is a change to one organization variable, with no file edit.

**Non-Goals:**

- Windows runners.
- A second download host, a checksum pinned in this repository, or verification of the PGP signature.

## Decisions

### 1. Four steps in `action.yml` replace the `stCarolas/setup-maven` step

1. **Resolve the version.** Output `inputs.maven-version`, or `3.9.14` when it is empty, and log the version and whether it came from the input or the fallback. This is also the action's `maven-version` output.
2. **Restore the cache.** `actions/cache@v4` on the directory `~/.izg-maven/apache-maven-<version>`, key `izg-maven-<runner.os>-<version>`, no `restore-keys`.
3. **Download (only on a cache miss).** `curl` the archive and its `.sha512` from `archive.apache.org` with retries, verify with `sha512sum`, extract into `~/.izg-maven`.
4. **Add to `PATH`.** Append `~/.izg-maven/apache-maven-<version>/bin` to `$GITHUB_PATH`. This puts it ahead of the runner image's Maven.

- **Alternative: keep `stCarolas/setup-maven` with a cache step in front of it.** Smaller, but a cache miss still requests Maven Central with no retry, and nothing is verified.
- **Alternative: use the runner image's Maven.** No download at all, but the version changes when GitHub updates the image.
- **Alternative: a script file with its own tests.** Rejected as more than this needs; the smoke test (decision 5) covers the real path.

### 2. The version comes from the organization variable `MAVEN_VERSION`

The order of precedence is: an explicit `maven-version` from the caller, then the variable, then the fallback `3.9.14` inside the action.

- **Organization variable, not a repository variable.** A job reads variables only from its own repository and its organization. A variable on izg-dependency-scripts would not be visible to a job in izgw-core.
- **Reusable workflow:** `maven-security-updates.yml` passes `maven-version: ${{ inputs.maven-version || vars.MAVEN_VERSION }}` to the action, and its `maven-version` input has no default. Its callers need no change. This relies on `vars` in a called workflow resolving to the caller's repository and organization; migration step 3 confirms it. If it does not hold, callers pass the variable as the input.
- **Direct callers of the action** pass `maven-version: ${{ vars.MAVEN_VERSION }}`. The design does not rely on a composite action reading `vars` itself.
- **Fallback inside the action:** the `maven-version` input has no `default:`; step 1 supplies `3.9.14` when the value is empty. An explicitly passed empty value is not replaced by an input's `default:`, so the fallback must be in a step. It covers a job with no variable: a fork, a repository outside the organization, or the variable deleted by mistake. It is a safety net and can lag behind the variable.
- **Alternative: the version only in `action.yml`.** One-line PR per version, with review, history and the smoke test before it takes effect. Not chosen; the preference is to change the version without a file edit.

### 3. Cache the extracted directory with the combined `actions/cache` action

- **Why the extracted directory:** a cache hit then needs no further step except `PATH`.
- **Why the combined action:** one step in place of separate restore and save steps. It saves at the end of the job, and only when the job succeeds. That is also what keeps an unverified distribution out of the cache: a checksum failure fails the job.
- **Trade-off:** a job that downloads Maven and then fails for another reason (for example a test failure) saves nothing, so the next job downloads again. Accepted; the download retries and does not use Maven Central.
- `actions/cache@v4` is the version `cve-scan` already uses in this repository.

### 4. Download and checksum both come from `archive.apache.org`

- `curl --fail --location --retry 5 --retry-all-errors`, with a time limit. `curl` waits between attempts and honours `Retry-After` on a 429. If it still fails, the step emits an `::error::` line that names the URL and exits non-zero.
- The published `.sha512` file is fetched the same way. It holds the bare hash with no file name, so the step compares it with the `sha512sum` of the archive.
- The `maven-3` path segment is taken from the first number of the version.
- **What the checksum proves:** that the archive is complete and is the file Apache serves. It does not protect against a change on Apache's own server; a checksum pinned in this repository would, at the cost of a second edit on every version change. Not worth it here.
- **Why only the archive host:** it is the only Apache host that keeps a release after a newer one is published, and 3.9.14 is already absent from the CDN. Apache asks that the archive not be used for high-volume traffic; with the cache this is about one download per repository per cache eviction.

### 5. One smoke test, in `validate.yml`

A job on PRs checks out the repository, writes a minimal stub `pom.xml` (this repository has none, and `actions/setup-java` with `cache: maven` needs one for its cache key), calls the action by local path (`uses: ./.github/actions/setup-izg-maven`) with `maven-version: ${{ vars.MAVEN_VERSION }}`, and fails unless `mvn --version` reports the action's `maven-version` output. On its first run it exercises the real download and checksum; on later runs, the cache hit. This is the only check before the release moves `v1` for every consumer.

### 6. izgw-core migration

In `maven.yml` and `_release_common.yml`, the "Set up JDK 21" and "Set up Maven" steps are replaced with one call:

```yaml
- uses: IZGateway/izg-dependency-scripts/.github/actions/setup-izg-maven@v1
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}
    maven-servers: github github-bom github-core
    maven-version: ${{ vars.MAVEN_VERSION }}
```

- Both workflows write the same three server ids (`github`, `github-bom`, `github-core`) and nothing else to `settings.xml`, so the `settings.xml` heredoc is removed from the "Set up Toolchain" step. The `toolchains.xml` heredoc and the `BASE_TAG` / `COMPUTERNAME` lines in that step stay.
- `_release_common.yml` passes `server-id: github` to `actions/setup-java`. That only wrote a `settings.xml` which the heredoc then replaced, so it is dropped.
- izgw-core moves from 3.9.0 to the version in the variable (3.9.14).

## Risks / Trade-offs

- [The first job in each repository, and each job after a cache eviction (7 days idle), still downloads] → It retries and does not use Maven Central. Scheduled builds on the default branch keep the entry in use.
- [A pull request cannot read a cache that another pull request saved] → A cache saved on the default branch is readable by all branches. The scheduled builds on `develop` seed it.
- [`archive.apache.org` is down or rate limits a runner on a cache miss] → The job fails after the retries, and a re-run is needed. There is no second host. If this is seen in practice, add the CDN as a fallback and move the default to a current release.
- [A change to `MAVEN_VERSION` takes effect in every repository's builds and releases at once, with no PR, no review and no smoke test] → Step 1 logs the version in every job. To try a version first, run one workflow with an explicit `maven-version`. Changing the variable back is the rollback.
- [A wrong value in the variable (a typo, or a version that does not exist)] → Every job that takes its version from the variable fails in the download step, with an error that names the URL. Nothing is cached. Correcting the variable fixes the next run.
- [No git history of version changes, and the workflow files do not show which Maven a build used] → The job log shows it. The organization audit log records the change.
- [A job without access to the variable uses the fallback, which can differ from the variable] → Update the fallback in `action.yml` when convenient; it is not required for a version change.
- [3.9.14 in place of 3.9.0 changes build behaviour for `@v1` consumers] → izgw-bom already builds with 3.9.14. A consumer can set `maven-version: 3.9.0`.
- [A mistake in the new steps breaks every `@v1` consumer at release] → The smoke test runs the real steps on the PR, before merge.

## Migration Plan

0. An organization owner creates the Actions variable `MAVEN_VERSION` = `3.9.14`, visible to the five Java repositories and izg-dependency-scripts.
1. PR to izg-dependency-scripts with label `bump:patch`. The smoke test passes on the PR.
2. Merge. CI releases the next patch version and moves `v1`.
3. Run Security Updates in izgw-core by `workflow_dispatch`; confirm Maven 3.9.14 and, on a second run, a cache hit with no download in the log.
4. PR to izgw-core (`develop`) with the changes in decision 6. Confirm the PR build, then the scheduled builds.
5. Watch izgw-core for one week: no 429 in the Maven setup step.
6. Create the four follow-up tickets (izgw-hub, izgw-transform, izgw-bom, v2tofhir).

**Rollback:** revert the PR in izg-dependency-scripts and merge; the release moves `v1` back to the old behaviour. A consumer that cannot wait can pin the action to the previous release tag. The izgw-core PR is reverted independently.
