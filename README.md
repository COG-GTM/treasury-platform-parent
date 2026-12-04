# treasury-platform-parent

Shared build and runtime platform for the treasury services fleet:

| Repo | Role |
|------|------|
| `treasury-platform-parent` (this repo) | Maven parent + BOM, `treasury-starter` |
| `treasury-accounts` | Accounts, transactions, account controls |
| `treasury-payments` | ACH origination with dual-control approval |
| `treasury-balances` | Balance positions, history and alerts |
| `treasury-statements` | Statement generation and downloads |

## What's in here

- **Parent POM / BOM** (`pom.xml`): pins Spring Boot, Java level and shared third-party versions. Every service
  uses `com.harborline.treasury:treasury-platform-parent` as its `<parent>`.
- **`treasury-starter`**: auto-configured platform defaults every service gets by adding one dependency:
  - `X-Correlation-Id` propagation into responses and the logging MDC
  - the shared API error envelope (400 / 404 / 409 semantics)
  - baseline HTTP security: `TREASURY_VIEWER` for reads, `TREASURY_OPERATOR` for state changes, HTTP Basic
  - `treasury.platform.*` configuration properties

## Versions

- Spring Boot 2.7.18, Java 11, Maven 3.9 (wrapper included)

## Prerequisites

- A JDK 11 or newer (built and tested with 11 and 21): either `JAVA_HOME` set to the JDK directory, or
  `JAVA_HOME` unset with `java` and `javac` on `PATH` (an invalid `JAVA_HOME` makes `./mvnw` fail). On Ubuntu:
  `sudo apt-get install -y openjdk-11-jdk-headless`.
- Maven itself is not needed: `./mvnw` downloads Maven 3.9.9 on first run (needs network access).

## Build

```bash
./mvnw -B verify          # build and test
./mvnw -B install         # install to ~/.m2 so services can resolve it locally
```

Services' CI checks out this repo and runs `./mvnw install -DskipTests` before building, at the ref named in
the service's `.platform-ref` file (defaults to `main`).

## Local credentials

Development-only in-memory users (override via `treasury.platform.security.*`):

| User | Password | Roles |
|------|----------|-------|
| `treasury-operator` | `operator-local` | operator, viewer |
| `treasury-viewer` | `viewer-local` | viewer |
