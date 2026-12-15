# Tasks

## 1. Organization variable

- [x] 1.1 An organization owner creates the Actions variable `MAVEN_VERSION` = `3.9.14` in the IZGateway organization, visible to izgw-bom, izgw-core, izgw-hub, izgw-transform, v2tofhir and izg-dependency-scripts. Verify: `gh variable list --org IZGateway` shows `MAVEN_VERSION` with value `3.9.14`.

## 2. `setup-izg-maven` action (izg-dependency-scripts)

- [x] 2.1 In `.github/actions/setup-izg-maven/action.yml`, remove `default:` from the `maven-version` input and state in its description that an empty value installs 3.9.14. Add a first Maven step that resolves the version (input, or `3.9.14` when empty), logs the version and its source ("from the `maven-version` input" or "input empty, using the built-in fallback"), and sets a step output. Add the action output `maven-version` from that step. Verify: `actionlint` passes.
- [x] 2.2 Replace the `stCarolas/setup-maven@v5.1` step with an `actions/cache@v4` step on `~/.izg-maven/apache-maven-<version>`, key `izg-maven-<runner.os>-<version>`, no `restore-keys`. Verify: `grep -r stCarolas .github` returns nothing.
- [x] 2.3 Add the download step, run only on a cache miss: `curl` with `--fail --location --retry 5 --retry-all-errors` and a time limit for the archive and its `.sha512` from `archive.apache.org/dist/maven/maven-<major>/<version>/binaries/`, an `::error::` line that names the URL on failure, a check that the SHA-512 of the archive equals the published value (Apache's `.sha512` file holds the bare hash with no file name, so compare the hash values; `sha512sum -c` on that file does not work), then extract into `~/.izg-maven`. Verify: `actionlint` (with shellcheck) passes, and task 3.2 passes.
- [x] 2.4 Add the step that appends `~/.izg-maven/apache-maven-<version>/bin` to `$GITHUB_PATH`. Verify: task 3.2 passes.
- [x] 2.5 Update the action's `description:` block to say that Maven comes from the Actions cache or from Apache's archive with a checksum check, and that callers pass `maven-version: ${{ vars.MAVEN_VERSION }}`. Verify: read the block; it names no third-party Maven action.

## 3. Smoke test (izg-dependency-scripts)

- [x] 3.1 Add a job to `.github/workflows/validate.yml` that checks out the repository, writes a minimal stub `pom.xml` (this repository has none, and `actions/setup-java` with `cache: maven` needs one to build its cache key), calls `./.github/actions/setup-izg-maven` with `github-token: ${{ secrets.GITHUB_TOKEN }}` and `maven-version: ${{ vars.MAVEN_VERSION }}`, and fails unless `mvn --version` reports the action's `maven-version` output. Verify: `actionlint` passes.
- [ ] 3.2 Open the PR and confirm the smoke-test job passes, and that its log shows the version "from the `maven-version` input" (this proves the `MAVEN_VERSION` variable is visible to this public repository), the download from `archive.apache.org` and the checksum check. Verify: link to the green job in the PR.
- [ ] 3.3 Re-run the smoke-test job on the PR after the first run has saved the cache, and confirm a cache hit with no download step in the log. Verify: the download step shows as skipped in the re-run.

## 4. Reusable workflow and README (izg-dependency-scripts)

- [x] 4.1 In `.github/workflows/maven-security-updates.yml`, remove `default: "3.9.0"` from the `maven-version` input, describe the input as an override of the `MAVEN_VERSION` variable, and pass `maven-version: ${{ inputs.maven-version || vars.MAVEN_VERSION }}` to `setup-izg-maven`. Verify: `actionlint` passes and `grep -rn '3\.9\.0' .github` returns nothing.
- [x] 4.2 Update `README.md`: the `maven-version` row of the reusable workflow's inputs table (default is the `MAVEN_VERSION` variable), the `setup-izg-maven` row of the actions table (cache, Apache archive, checksum, `maven-version` output), the example (add `maven-version: ${{ vars.MAVEN_VERSION }}`), and a short note on the `MAVEN_VERSION` organization variable and how to change the Maven version. Verify: `grep -n '3\.9\.0\|stCarolas' README.md` returns nothing.
- [x] 4.3 Check `.github/copilot-instructions.md` and `CLAUDE.md` for statements about the Maven setup that are now wrong, and correct them. Verify: `grep -rn 'stCarolas\|3\.9\.0' CLAUDE.md .github/copilot-instructions.md` returns nothing.

## 5. Release (izg-dependency-scripts)

- [ ] 5.1 Label the PR `bump:patch`, get it reviewed and merge it. Verify: CI publishes the new patch version and the `v1` tag points at the release commit (`git ls-remote --tags origin v1`).
- [ ] 5.2 Run the Security Updates workflow in izgw-core by `workflow_dispatch`. Verify: the resolve step logs 3.9.14 "from the `maven-version` input", and the log has no request to `repo.maven.apache.org` for the distribution. The source line is the check, because the variable and the fallback are both 3.9.14. It confirms that `vars` in the reusable workflow resolves to the caller's organization; if the log says "using the built-in fallback", add `maven-version: ${{ vars.MAVEN_VERSION }}` to the callers and record that in `design.md` decision 2.
- [ ] 5.3 Run it a second time. Verify: cache hit, and the download step is skipped.

## 6. izgw-core migration (separate PR in izgw-core, to `develop`)

- [ ] 6.1 In `.github/workflows/maven.yml`, replace the "Set up JDK 21" and "Set up Maven" steps with `setup-izg-maven@v1` (`github-token`, `maven-servers: github github-bom github-core`, `maven-version: ${{ vars.MAVEN_VERSION }}`), and remove the `settings.xml` heredoc from "Set up Toolchain". Keep the `toolchains.xml` heredoc and the `BASE_TAG` / `COMPUTERNAME` lines. Verify: the PR build passes and its log shows Maven 3.9.14.
- [ ] 6.2 Make the same change in `.github/workflows/_release_common.yml`, and drop the `server-id` / `server-username` / `server-password` inputs that went to `actions/setup-java`. Verify: `grep -rn 'stCarolas' .github` in izgw-core returns nothing, and `actionlint` passes on the file.
- [ ] 6.3 Merge the izgw-core PR. Verify: the next scheduled build on `develop` passes with a Maven setup step that shows a cache hit or a download from `archive.apache.org`.
- [ ] 6.4 Confirm `_release_common.yml` on its next use (the next izgw-core release, or a dry run if the workflow has one). Verify: the release job passes the Maven setup and resolves GitHub Packages dependencies.

## 7. Follow-up and close-out

- [ ] 7.1 Create four Jira tickets in IGDD, linked to IGDD-4053, to move izgw-hub, izgw-transform, izgw-bom and v2tofhir from the inline `stCarolas/setup-maven` step to `setup-izg-maven`. Verify: the four ticket keys are recorded in IGDD-4053.
- [ ] 7.2 One week after 6.3, check the izgw-core scheduled builds and Security Updates runs. Verify: no run failed in the Maven setup step with a 429; record the date range checked in IGDD-4053.
- [ ] 7.3 In `openspec/changes/maven-security-updates/tasks.md`, note on task 4.5 that the izgw-core part was done under IGDD-4053. Verify: the note is present.

## Workflow follow-up

- Archive this change after 7.2 passes.
