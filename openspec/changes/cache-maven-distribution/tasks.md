# Tasks

## 1. Organization variable

- [x] 1.1 An organization owner creates the Actions variable `MAVEN_VERSION` = `3.9.14` in the IZGateway organization, visible to izgw-bom, izgw-core, izgw-hub, izgw-transform, v2tofhir and izg-dependency-scripts. Verify: `gh variable list --org IZGateway` shows `MAVEN_VERSION` with value `3.9.14`.

## 2. `setup-izg-maven` action (izg-dependency-scripts)

- [x] 2.1 In `.github/actions/setup-izg-maven/action.yml`, remove `default:` from the `maven-version` input and state in its description that an empty value installs 3.9.14. Add a first Maven step that resolves the version (input, or `3.9.14` when empty), logs the version and its source ("from the `maven-version` input" or "input empty, using the built-in fallback"), and sets a step output. Add the action output `maven-version` from that step. Verify: `actionlint` passes.
- [x] 2.2 Replace the `stCarolas/setup-maven@v5.1` step with an `actions/cache@v4` step on `~/.izg-maven/apache-maven-<version>`, key `izg-maven-<runner.os>-<version>`, no `restore-keys`. Verify: `grep -r stCarolas .github` returns nothing.
- [x] 2.3 Add the download step, run only on a cache miss: `curl` with `--fail --location --retry 5 --retry-all-errors` and a time limit for the archive and its `.sha512` from `archive.apache.org/dist/maven/maven-<major>/<version>/binaries/`, an `::error::` line that names the URL on failure, a check that the SHA-512 of the archive equals the published value (Apache's `.sha512` file holds the bare hash with no file name, so compare the hash values; `sha512sum -c` on that file does not work), then extract into `~/.izg-maven`. Verify: `actionlint` (with shellcheck) passes, and task 3.2 passes.
- [x] 2.4 Add the step that appends `~/.izg-maven/apache-maven-<version>/bin` to `$GITHUB_PATH`. Verify: task 3.2 passes.
- [x] 2.5 Update the action's `description:` block to say that Maven comes from the Actions cache or from Apache's archive with a checksum check, and that callers pass `maven-version: ${{ vars.MAVEN_VERSION }}`. Verify: read the block; it names no third-party Maven action.
- [x] 2.6 Replace the combined `actions/cache@v4` step from 2.2 with `actions/cache/restore@v6` (same path and key, no `restore-keys`) and add an `actions/cache/save@v6` step directly after the download step, run only on a cache miss, with `key: ${{ steps.maven-cache.outputs.cache-primary-key }}`. Update the comment above the restore step: the save follows the checksum, so a job that fails later still fills the cache. Supersedes the cache action in 2.2 (see `design.md` decision 3). Verify: `actionlint` passes, and `grep -n 'actions/cache' .github/actions/setup-izg-maven/action.yml` shows only `restore@v6` and `save@v6`.

## 3. Smoke test (izg-dependency-scripts)

- [x] 3.1 Add a job to `.github/workflows/validate.yml` that checks out the repository, writes a minimal stub `pom.xml` (this repository has none, and `actions/setup-java` with `cache: maven` needs one to build its cache key), calls `./.github/actions/setup-izg-maven` with `github-token: ${{ secrets.GITHUB_TOKEN }}` and `maven-version: ${{ vars.MAVEN_VERSION }}`, and fails unless `mvn --version` reports the action's `maven-version` output. Verify: `actionlint` passes.
- [x] 3.2 Open the PR and confirm the smoke-test job passes, and that its log shows the version "from the `maven-version` input" (this proves the `MAVEN_VERSION` variable is visible to this public repository), the download from `archive.apache.org` and the checksum check. Verify: link to the green job in the PR.
- [x] 3.3 Re-run the smoke-test job on the PR after the first run has saved the cache, and confirm a cache hit with no download step in the log. Verify: the download step shows as skipped in the re-run.
- [ ] 3.4 After 2.6 is pushed, delete the `izg-maven-*` cache entries of the PR (`gh cache list --ref refs/pull/15/merge`, then `gh cache delete <id>`), so the next run cannot hit the cache. Confirm the smoke-test job passes with the download step and the save step both run. Then re-run it and confirm a cache hit with the download and save steps skipped. Verify: links to both runs in the PR.

## 4. Reusable workflow and README (izg-dependency-scripts)

- [x] 4.1 In `.github/workflows/maven-security-updates.yml`, remove `default: "3.9.0"` from the `maven-version` input, describe the input as an override of the `MAVEN_VERSION` variable, and pass `maven-version: ${{ inputs.maven-version || vars.MAVEN_VERSION }}` to `setup-izg-maven`. Verify: `actionlint` passes and `grep -rn '3\.9\.0' .github` returns nothing.
- [x] 4.2 Update `README.md`: the `maven-version` row of the reusable workflow's inputs table (default is the `MAVEN_VERSION` variable), the `setup-izg-maven` row of the actions table (cache, Apache archive, checksum, `maven-version` output), the example (add `maven-version: ${{ vars.MAVEN_VERSION }}`), and a short note on the `MAVEN_VERSION` organization variable and how to change the Maven version. Verify: `grep -n '3\.9\.0\|stCarolas' README.md` returns nothing.
- [x] 4.3 Check `.github/copilot-instructions.md` and `CLAUDE.md` for statements about the Maven setup that are now wrong, and correct them. Verify: `grep -rn 'stCarolas\|3\.9\.0' CLAUDE.md .github/copilot-instructions.md` returns nothing.
- [x] 4.4 After 2.6, check `README.md` (the `setup-izg-maven` row and the Maven version section) for a statement that the cache is saved only when the job succeeds, and correct it. Verify: read both places.

## 5. izgw-bom test branch (izgw-bom, before the release)

- [ ] 5.1 On a branch off `develop` in izgw-bom, in `publish.yml`, `dependency-updates.yml` and `_release_common.yml`, replace the "Set up JDK 21" step and the four interim Maven steps (restore, download, save, `PATH`) and their comment block with one `setup-izg-maven` step: `github-token: ${{ secrets.GITHUB_TOKEN }}`, `maven-servers: github github-bom`, `maven-version: ${{ vars.MAVEN_VERSION }}`. Reference the action at the full commit SHA of PR #15 after task 2.6, not `@v1`. In `publish.yml` and `dependency-updates.yml`, also remove the "Configure Maven authentication" step. Verify: `actionlint` passes on the three files, and `grep -rn 'izg-maven\|archive.apache.org\|settings.xml' .github/workflows` in izgw-bom shows only the `setup-izg-maven` references.
- [ ] 5.2 Push the branch and run `gh workflow run publish.yml --ref <branch>` in izgw-bom. This run executes `mvn deploy` and publishes the current SNAPSHOT. Verify: the run passes, the resolve step logs 3.9.14 "from the `maven-version` input", and "Build & Publish" deploys to GitHub Packages (this proves the `github` server id has credentials).
- [ ] 5.3 Delete the `izg-maven-Linux-3.9.14` cache entries that the test branch can read (`gh cache list` in izgw-bom) and run the workflow again. This removes the entry that `develop` saved; the cost is one download, which this run makes. Verify: the log shows the download from `archive.apache.org`, the checksum check and the cache save. A third run shows a cache hit with the download and save steps skipped.

## 6. izgw-core test branch (izgw-core, before the release)

- [ ] 6.1 On a branch off `develop` in izgw-core, in `.github/workflows/maven.yml`, replace the "Set up JDK 21" and "Set up Maven" steps with `setup-izg-maven` at the full commit SHA of PR #15 (`github-token`, `maven-servers: github github-bom github-core`, `maven-version: ${{ vars.MAVEN_VERSION }}`), and remove the `settings.xml` heredoc from "Set up Toolchain". Keep the `toolchains.xml` heredoc and the `BASE_TAG` / `COMPUTERNAME` lines. Verify: the PR build passes and its log shows Maven 3.9.14.
- [ ] 6.2 Make the same change in `.github/workflows/_release_common.yml`, and drop the `server-id` / `server-username` / `server-password` inputs that went to `actions/setup-java`. Verify: `grep -rn 'stCarolas' .github` in izgw-core returns nothing, and `actionlint` passes on the file.
- [ ] 6.3 Optional: test the reusable workflow before the release, as in `design.md` decision 8 (a throwaway branch off PR #15 with the internal `@v1` references repointed, called from the izgw-core test branch). Verify: the resolve step logs 3.9.14 "from the `maven-version` input". Delete the throwaway branch afterwards. If skipped, 7.2 is the first check of the reusable workflow.

## 7. Release (izg-dependency-scripts)

- [ ] 7.1 Label the PR `bump:patch`, get it reviewed and merge it. Verify: CI publishes the new patch version and the `v1` tag points at the release commit (`git ls-remote --tags origin v1`).
- [ ] 7.2 Run the Security Updates workflow in izgw-core by `workflow_dispatch`. Verify: the resolve step logs 3.9.14 "from the `maven-version` input", and the log has no request to `repo.maven.apache.org` for the distribution. The source line is the check, because the variable and the fallback are both 3.9.14. It confirms that `vars` in the reusable workflow resolves to the caller's organization; if the log says "using the built-in fallback", add `maven-version: ${{ vars.MAVEN_VERSION }}` to the callers and record that in `design.md` decision 2.
- [ ] 7.3 Run it a second time. Verify: cache hit, and the download and save steps are skipped.

## 8. Merge the consumer branches

- [ ] 8.1 In the izgw-bom and izgw-core branches, change the action reference from the commit SHA to `@v1`. Verify: `grep -rnE 'izg-dependency-scripts/[^@]+@[0-9a-f]{40}' .github` returns nothing in each repository.
- [ ] 8.2 Open the izgw-bom PR to `develop`, then start `publish.yml` on the branch by `workflow_dispatch` (a workflow-only PR does not start it). Merge. Verify: the next scheduled `dependency-updates.yml` run passes the Maven setup step.
- [ ] 8.3 Open the izgw-core PR to `develop` and merge it. Verify: the PR build passes, and the next scheduled build on `develop` passes with a Maven setup step that shows a cache hit or a download from `archive.apache.org`.
- [ ] 8.4 Confirm `_release_common.yml` in izgw-bom and in izgw-core on its next use (the next release of each). Verify: the release job passes the Maven setup, resolves GitHub Packages dependencies and deploys.

## 9. Follow-up and close-out

- [ ] 9.1 Create three Jira tickets in IGDD, linked to IGDD-4053, to move izgw-hub, izgw-transform and v2tofhir from the inline `stCarolas/setup-maven` step to `setup-izg-maven`. Verify: the three ticket keys are recorded in IGDD-4053.
- [ ] 9.2 One week after 8.3, check the izgw-bom and izgw-core scheduled builds and Security Updates runs. Verify: no run failed in the Maven setup step with a 429; record the date range checked in IGDD-4053.
- [ ] 9.3 In `openspec/changes/maven-security-updates/tasks.md`, note on task 4.5 that the izgw-bom and izgw-core parts were done under IGDD-4053. Verify: the note is present.

## Workflow follow-up

- Archive this change after 9.2 passes.
