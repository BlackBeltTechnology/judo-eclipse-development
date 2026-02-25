# Contributing to JUDO Eclipse Development

Thank you for your interest in contributing! This guide covers everything you need to set up your development environment and submit changes.

## Development Environment

### Required Tools

| Tool | Version | Notes |
|------|---------|-------|
| **JDK** | 21 | [Azul Zulu](https://www.azul.com/downloads/?version=java-21-lts&package=jdk) distribution recommended |
| **Maven** | 3.8.x+ | Use the included `./mvnw` wrapper — no separate install needed |

Verify your Java installation:

```bash
java -version
# Expected: openjdk version "21.x.x" ... Zulu ...
```

Verify Maven (via wrapper):

```bash
./mvnw -version
# Expected: Apache Maven 3.9.x ...
```

### Project Structure

This is a **packaging-only project** — it contains no Java source code. It aggregates upstream JUDO P2 repositories into a single Eclipse update site using Maven with Eclipse Tycho.

```mermaid
graph TD
    POM["pom.xml<br/>(upstream P2 repo references)"]
    SITE["site/<br/>(eclipse-repository module)"]
    CAT["site/category.xml<br/>(feature categories)"]

    POM --> SITE
    CAT --> SITE
    SITE --> P2["Aggregated P2<br/>Update Site"]
```

When adding a new JUDO component:
1. Add its P2 repository reference in the parent `pom.xml` (using the `mvn:` URL scheme)
2. Register its features in `site/category.xml` under the appropriate category

## Submitting an Issue

Before opening a new issue, search the [issue tracker](https://github.com/BlackBeltTechnology/judo-eclipse-development/issues) — the problem may already be reported or resolved.

To help us reproduce and fix the bug quickly, please include:

- Output of `java -version` and `mvn -version`
- Relevant `pom.xml` or `.flattened-pom.xml` excerpts
- A minimal use-case that demonstrates the failure

> **Important:** We require a minimal reproduction to triage bugs efficiently. While we understand extracting the essential code from a larger project can be difficult, isolating the problem is critical for an effective fix.

File new issues via the [issue form](https://github.com/BlackBeltTechnology/judo-eclipse-development/issues/new/choose).

## Submitting a Pull Request

This project follows [GitHub's standard forking model](https://guides.github.com/activities/forking/). Fork the repository, make your changes, and submit a pull request.

For details on the CI/CD pipeline that validates pull requests, see the [CI Flow documentation](.github/CIFLOW.md).

## Build Commands

```bash
# Run tests only
./mvnw clean test

# Full build (assembles the P2 update site)
./mvnw clean install
```

## Git Workflow

This project uses **GitFlow** branching. All commits must reference a JIRA ticket number in `JNG-xxx` format. See [CI Flow](.github/CIFLOW.md) for the complete branching and release strategy.
