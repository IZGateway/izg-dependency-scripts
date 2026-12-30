# Proposal: cached, checksum-verified Maven distribution in `setup-izg-maven`

## Jira

- [IGDD-4053](https://izgateway.atlassian.net/browse/IGDD-4053): Address 429 errors in CI with Maven
- Follow-up to [IGDD-4050](https://izgateway.atlassian.net/browse/IGDD-4050), filed automatically in izgw-core when the failure occurred.

## Why

CI jobs in the five IZ Gateway Java repositories fail intermittently with `Unexpected HTTP response: 429` in the `stCarolas/setup-maven@v5.1` step. That action downloads `apache-maven-<version>-bin.tar.gz` from Maven Central (`repo.maven.apache.org`) on every job, does not retry and does not keep the file between jobs. Maven Central now rate limits high-volume traffic ([Sonatype FAQ](https://central.sonatype.org/faq/429-error/)) and GitHub-hosted runners share outbound IP addresses, so one 429 fails the job before Maven starts.

Seven occurrences were found since 2026-11-18, across all five repositories. Two were on a re-run, so a re-run is not a reliable workaround. Six used Maven 3.9.0 and one used 3.9.14, so the version is not the cause. No 429 was found during dependency resolution; only the distribution download is affected.

The step exists in the shared `setup-izg-maven` action in this repository and as inline copies in each Java repository's workflows. Fixing it once in the shared action, then moving the workflows onto that action, removes the failure everywhere.

On 2026-12-18 izgw-bom needed a release before this change was merged. Its three Maven workflows therefore got an inline copy of the new steps (izgw-bom PR #247), marked as interim. izgw-bom is the first repository moved onto the shared action: the swap is like for like, and it removes that copy.

## What Changes

- **`setup-izg-maven` no longer uses `stCarolas/setup-maven`.** A few steps in the action replace it:
  - Restore Maven from the GitHub Actions cache. A job with a cache hit makes no request for the Maven distribution.
  - On a cache miss, save the distribution to the cache as soon as its checksum has passed. A job that fails later (for example on the CVE gate) still fills the cache. The izgw-bom interim copy already works this way.
  - On a cache miss, download the distribution from Apache's archive (not Maven Central) with retries, and verify it against the SHA-512 checksum that Apache publishes for that release.
  - Put Maven on `PATH`, as the old step did.
- **Default Maven version becomes 3.9.14**, the version izgw-bom already uses.
- **The Maven version comes from an organization variable, `MAVEN_VERSION`.** A new Maven release is adopted by changing that variable in the IZGateway organization settings; no file is edited.
  - The reusable workflow `maven-security-updates.yml` no longer has its own default (`3.9.0` today). It uses its caller's `maven-version` input if set, else the variable.
  - Workflows that call the action directly pass `maven-version: ${{ vars.MAVEN_VERSION }}`.
  - The action keeps 3.9.14 as a built-in fallback for a job that has no variable (for example a repository outside the organization).
  - The action gains an output, `maven-version`, with the version it installed.
  - The README documents the variable and does not repeat the number.
- **A smoke-test job** in this repository's PR validation runs the action and checks the Maven version.
- **No new inputs.**
- **Bump label:** `bump:patch`. This is a bug fix; no input is added, removed or changes meaning.

## Relationship to `maven-security-updates`

The unarchived `maven-security-updates` change introduced `setup-izg-maven`, and its `bot-pr-actions` delta has the requirement that the action "set up the requested JDK and Maven versions". That change is not archived, so `openspec/specs/` has no `bot-pr-actions` spec to modify. This change therefore adds a separate capability that covers only how the Maven distribution is obtained. It does not contradict that requirement. The only edit to that change's artifacts is a note on its task 4.5 (below).

Task 4.5 of `maven-security-updates` ("replace the hand-written `settings.xml` step in each Java repository's `maven.yml` and `release.yml` with `setup-izg-maven`") overlaps the izgw-bom and izgw-core migrations below. Those two parts of it are done here, and a note on that task records it.

## Capabilities

### New Capabilities

- `maven-distribution-setup`: how `setup-izg-maven` obtains the Maven distribution for a job. Covers how the version is chosen, the cache, the download source and retry on a cache miss, and checksum verification.

### Modified Capabilities

_(none)_

## Impact

- **izg-dependency-scripts:** `setup-izg-maven/action.yml`, `maven-security-updates.yml` (default removed), `validate.yml` (smoke-test job), `README.md`. The `stCarolas/setup-maven` dependency is removed. The npm scripts and the other actions do not change.
- **Consumers pinned to `@v1`:** the reusable workflow calls `setup-izg-maven@v1`, and the release moves the `v1` tag. Every `@v1` consumer therefore gets the new install steps and the version in `MAVEN_VERSION` (3.9.14) at merge, with no change on their side. Today that is the Security Updates workflow in izgw-core, izgw-hub, izgw-transform and v2tofhir. A consumer that needs 3.9.0 can still set `maven-version`.
- **Testing before the release:** a consumer branch can reference the action at the commit of this PR in place of `@v1`, so izgw-bom and izgw-core are tested before `v1` moves. See `design.md` decision 8.
- **izgw-bom** (in scope, first, separate PR in that repository): `publish.yml`, `dependency-updates.yml` and `_release_common.yml` each have an inline `actions/setup-java` step and the interim inline Maven steps at 3.9.14. `publish.yml` and `dependency-updates.yml` also write `settings.xml` by hand. The shared action replaces all of these.
- **izgw-core** (in scope, second, separate PR in that repository): `maven.yml` and `_release_common.yml` each have an inline `actions/setup-java` step, an inline `stCarolas/setup-maven` step at 3.9.0, and a "Set up Toolchain" step that writes both `toolchains.xml` and `settings.xml`. The shared action replaces the JDK step, the Maven step and the `settings.xml` half of the Toolchain step. The `toolchains.xml` half stays inline, because the shared action does not write that file.
- **IZGateway organization settings:** a new Actions variable `MAVEN_VERSION` with the value `3.9.14`, visible to the Java repositories and to izg-dependency-scripts. An organization owner creates it; it is not part of any PR.
- **izgw-hub, izgw-transform, v2tofhir:** not changed here. One follow-up ticket for each moves its inline `stCarolas/setup-maven` steps to the shared action. Until then their build and release workflows can still fail with a 429.
- **Cache behaviour:** Actions caches are per repository, scoped by branch and evicted when idle. The first job in a repository, and the first job after eviction, still downloads once. That download retries and does not use Maven Central.
- **Public repository:** the change contains no internal hostnames, credentials or logs.

## Success criteria

- A job with a cache hit shows no download of the Maven distribution in its log.
- The scheduled builds and the Security Updates workflow in izgw-core run for one week after the migration with no 429 failure in the Maven setup step.
- izgw-bom has no inline Maven download steps; its workflows call the shared action.
- Follow-up tickets exist for izgw-hub, izgw-transform and v2tofhir.

## Non-goals

- Rate limits during dependency resolution. No such failure was found, and `actions/setup-java` already caches `~/.m2/repository`.
- Writing `toolchains.xml` in the shared action.
- Migrating izgw-hub, izgw-transform and v2tofhir.
- Using the Maven Wrapper (`mvnw`) in the Java repositories in place of a CI-installed Maven.
- A checksum pinned in this repository. The checksum comes from Apache at download time, so a version change needs no file edit.
