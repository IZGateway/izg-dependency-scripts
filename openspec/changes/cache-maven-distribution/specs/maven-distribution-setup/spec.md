# Spec Delta

## Purpose

Defines how the `setup-izg-maven` action obtains the Apache Maven distribution for a CI job, so that jobs get a pinned, verified Maven without a request to Maven Central on every run.

## ADDED Requirements

### Requirement: Maven version selection

`setup-izg-maven` SHALL install the version in its `maven-version` input, and SHALL install Maven 3.9.14 when that input is empty or not set. The action SHALL report the installed version in the output `maven-version`.

#### Scenario: Caller sets a version
- **WHEN** a job calls `setup-izg-maven` with `maven-version: 3.9.0`
- **THEN** `mvn --version` in a later step of that job SHALL report Apache Maven 3.9.0, and the output `maven-version` SHALL be `3.9.0`

#### Scenario: Caller does not set a version
- **WHEN** a job calls `setup-izg-maven` without `maven-version`
- **THEN** `mvn --version` in a later step of that job SHALL report Apache Maven 3.9.14

#### Scenario: Caller passes an unset variable
- **GIVEN** the calling repository has no `MAVEN_VERSION` variable
- **WHEN** a job calls `setup-izg-maven` with `maven-version: ${{ vars.MAVEN_VERSION }}`
- **THEN** the action SHALL install Maven 3.9.14

### Requirement: Organization variable sets the version

The reusable workflow `maven-security-updates.yml` SHALL NOT define its own default Maven version. It SHALL use its `maven-version` input when the caller sets one, and otherwise the Actions variable `MAVEN_VERSION` of the calling repository or its organization. A change to that variable SHALL take effect on the next run, with no change to a file.

#### Scenario: Variable set, no input
- **GIVEN** the organization variable `MAVEN_VERSION` is `3.9.14`
- **WHEN** a repository calls `maven-security-updates.yml` without `maven-version`
- **THEN** the workflow SHALL run Maven 3.9.14

#### Scenario: Variable changed
- **GIVEN** the organization variable `MAVEN_VERSION` is changed to a newer release
- **WHEN** the next run of a workflow that takes its version from the variable starts
- **THEN** that run SHALL install the newer release, with no commit to any repository

#### Scenario: Input overrides the variable
- **GIVEN** the organization variable `MAVEN_VERSION` is `3.9.14`
- **WHEN** a repository calls `maven-security-updates.yml` with `maven-version: 3.9.0`
- **THEN** the workflow SHALL run Maven 3.9.0

### Requirement: Distribution is reused from the cache

The action SHALL keep the Maven distribution in the GitHub Actions cache of the calling repository, keyed by Maven version. The action SHALL save a downloaded distribution to the cache after its checksum is verified, and SHALL NOT wait for the end of the job. When the cache holds the requested version, the action SHALL use it and SHALL NOT make a network request for the Maven distribution.

#### Scenario: Cache hit
- **GIVEN** an earlier job in the same repository saved Maven 3.9.14 to the cache
- **WHEN** a job calls `setup-izg-maven` for 3.9.14
- **THEN** the action SHALL install Maven from the cache, and the job log SHALL show no download of the Maven distribution

#### Scenario: Different version requested
- **GIVEN** the cache holds Maven 3.9.14 only
- **WHEN** a job calls `setup-izg-maven` for another version
- **THEN** the action SHALL NOT use the cached 3.9.14 distribution

### Requirement: Download on a cache miss

When the cache does not hold the requested version, the action SHALL download the distribution from an Apache Software Foundation host, and SHALL NOT download it from Maven Central (`repo.maven.apache.org` or `repo1.maven.org`). The action SHALL retry a download that fails, including on HTTP 429, before it fails the job.

#### Scenario: First job in a repository
- **GIVEN** the cache does not hold the requested version
- **WHEN** a job calls `setup-izg-maven`
- **THEN** the action SHALL download the distribution from an Apache host and install it, and the distribution SHALL be available to later jobs from the cache

#### Scenario: Job fails after the Maven setup
- **GIVEN** the cache does not hold the requested version
- **WHEN** the action downloads and verifies the distribution, and a later step of the job fails
- **THEN** the distribution SHALL be available to later jobs from the cache

#### Scenario: One rate-limited response
- **GIVEN** the cache does not hold the requested version
- **WHEN** the first download attempt returns HTTP 429 and a later attempt succeeds
- **THEN** the action SHALL complete successfully

#### Scenario: All attempts fail
- **GIVEN** the cache does not hold the requested version
- **WHEN** every download attempt fails
- **THEN** the action SHALL fail the job with an error that names the URL, and nothing SHALL be saved to the cache

### Requirement: Checksum verification

The action SHALL verify a downloaded distribution against the SHA-512 checksum that Apache publishes for that release, before it installs the distribution. On a mismatch the action SHALL fail the job, and the distribution SHALL NOT be installed or saved to the cache.

#### Scenario: Checksum matches
- **WHEN** the downloaded distribution matches the published SHA-512 checksum
- **THEN** the action SHALL install it

#### Scenario: Checksum does not match
- **WHEN** the downloaded distribution does not match the published SHA-512 checksum
- **THEN** the action SHALL fail the job, `mvn` from that distribution SHALL NOT be on `PATH`, and the distribution SHALL NOT be saved to the cache
