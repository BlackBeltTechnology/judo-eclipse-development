# JUDO Eclipse Development - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/judo-eclipse-development
**License:** Eclipse Public License 2.0 (EPL-2.0)
**Java Version:** 21 (Zulu distribution)
**Build System:** Maven 3.9.x with Eclipse Tycho 4.0.13

1. Aggregates 30+ upstream JUDO component P2 repositories into a single Eclipse update site
2. Categorizes Eclipse features into four groups: Designer Development, Runtime Development, Development Tools, and Epsilon Runtime
3. Uses Tycho's `mvn:` URL scheme to reference upstream P2 sites as Maven artifacts
4. Supports multi-platform builds targeting Linux (x86_64, aarch64), Windows (x86_64), and macOS (x86_64, aarch64)
5. Contains no Java source code — it is purely an aggregation and packaging project

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
judo-eclipse-development/
├── pom.xml                  # Parent POM: upstream P2 repo references, versions, build config
├── site/                    # Eclipse P2 repository module (eclipse-repository packaging)
│   ├── pom.xml              # Site module POM — assembles the aggregated update site
│   └── category.xml         # Feature categories exposed in the update site
├── .github/                 # GitHub Actions workflow documentation
│   └── CIFLOW.md            # CI/CD pipeline flow documentation
├── .mvn/                    # Maven wrapper configuration
├── openspec/                # OpenSpec workflow artifacts and change tracking
├── mvnw / mvnw.cmd          # Maven wrapper scripts (Linux/macOS and Windows)
├── README.md                # Project overview and quick-start guide
├── CONTRIBUTING.md           # Contributor setup and submission guidelines
└── LICENSE.txt              # EPL-2.0 license text
```

## Core Modules

| Module | Type | Purpose |
|--------|------|---------|
| `site/` | `eclipse-repository` | Assembles the aggregated P2 update site from all upstream repositories using `tycho-p2-repository-plugin` with `includeAllDependencies=true` |

## Aggregated Upstream Components

### Designer Development Features

| Feature | Upstream Repository |
|---------|-------------------|
| ESM Metamodel (+ Designer) | `judo-meta-esm` |
| UI Metamodel | `judo-meta-ui` |
| JQL IDE | `judo-jql-ide-eclipse` |
| JCL IDE | `judo-jcl-ide-eclipse` |
| Expression Metamodel (+ ESM adapter) | `judo-meta-expression`, `judo-meta-expression-esm` |
| Measure Metamodel | `judo-meta-measure` |
| JQL/JCL Metamodels | `judo-meta-jql`, `judo-meta-jcl` |
| Tatami ESM-to-UI | `judo-tatami-p2` |

### Runtime Development Features

| Feature | Upstream Repository |
|---------|-------------------|
| ASM Metamodel | `judo-meta-asm` |
| PSM Metamodel | `judo-meta-psm` |
| RDBMS Metamodel | `judo-meta-rdbms` |
| Liquibase Metamodel | `judo-meta-liquibase` |
| Query Metamodel | `judo-meta-query` |
| Keycloak Metamodel | `judo-meta-keycloak` |
| Script Metamodel (+ ESM adapter, JCL builder) | `judo-meta-script`, `judo-script-codegen` |
| Expression ASM adapter/builder | `judo-meta-expression-asm` |

### Development Tools

| Feature | Upstream Repository |
|---------|-------------------|
| EMF Genmodel Generator | `emf-genmodel-generator` |
| JUDO Genmodel Generator | `judo-genmodel-generator` |

### Epsilon Runtime

| Feature | Upstream Repository |
|---------|-------------------|
| Epsilon Runtime | `epsilon-runtime-eclipse` |

## Technology Stack

### Core Technologies
- **Eclipse Tycho 4.0.13** — Maven plugin for building Eclipse/OSGi bundles and P2 repositories
- **Eclipse P2** — Eclipse provisioning platform for installable software units
- **Maven `mvn:` URL scheme** — Tycho-specific URL format for referencing P2 repositories as Maven artifacts

### Build & Quality
- **Maven 3.9.x** — Build automation (via `./mvnw` wrapper)
- **flatten-maven-plugin 1.3.0** — Resolves CI-friendly `${revision}` property in POMs
- **JaCoCo 0.8.12** — Code coverage (configured but no source code in this repo)
- **SonarQube** — Code quality analysis (via `sonar-maven-plugin 3.9.1`)
- **Lombok 1.18.34** — Boilerplate reduction (configured in plugin management)

### Packaging & Deployment
- **sign-maven-plugin 1.1.0** — GPG artifact signing
- **nexus-staging-maven-plugin** — Maven Central deployment via Sonatype OSSRH
- **wagon-maven-plugin** — P2 repository upload to Nexus via WebDAV

## Build Commands

> **Note:** Always use the Maven wrapper (`./mvnw`).

```bash
# Full build — assembles the P2 update site
./mvnw clean install

# Run tests only
./mvnw clean test

# Build with GPG artifact signing
./mvnw -Psign-artifacts clean install

# Deploy to judong Nexus P2 repository
./mvnw -Prelease-p2-judong clean deploy
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Activates the `site` submodule (active by default unless `skipModules=true`) |
| `sign-artifacts` | Signs built artifacts using GPG via `sign-maven-plugin` |
| `release-dummy` | Deploys to a local `/tmp/` directory for testing the release process |
| `release-judong` | Deploys snapshots/releases to the judong Nexus repository |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH with auto-release |
| `release-p2-judong` | Uploads the assembled P2 repository to the judong Nexus P2 repository via WebDAV |
| `generate-github-asciidoc-diagrams` | Generates PNG diagrams from AsciiDoc/PlantUML sources in `.github/` |
| `update-source-code-license` | Updates EPL-2.0 license headers in source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM — defines all upstream P2 repository references, dependency versions, and build configuration |
| `site/pom.xml` | Site module POM — uses `tycho-p2-repository-plugin` to assemble the update site |
| `site/category.xml` | Defines the four feature categories exposed in the Eclipse update site |
| `.mvn/` | Maven wrapper configuration files |
| `mvnw` / `mvnw.cmd` | Maven wrapper scripts for Linux/macOS and Windows |

## Development Environment

**Required:**
- Java 21 JDK (Zulu distribution recommended)
- Maven 3.8.x+ (or use the included `./mvnw` wrapper)

**Optional:**
- Eclipse IDE (for testing the generated update site)
- GPG key (for `sign-artifacts` profile)
- Nexus credentials (for deployment profiles)

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** `${revision}` property (default `1.0.0-SNAPSHOT`), resolved by `flatten-maven-plugin`
- **Branching Model:** GitFlow — `develop`, `feature/JNG-xxx_*`, `release/*`, `bugfix/*`, `hotfix/*`, `master`
- **Commit Messages:** Must include JIRA ticket number in `JNG-xxx` format
- **CI/CD:** GitHub Actions (see `.github/CIFLOW.md` for detailed pipeline documentation)

## Important Notes

1. **No Java source code** — this repository is purely for aggregation. All metamodel/tool code lives in the upstream repositories
2. **Adding a new component** requires two changes: add its P2 repository URL in `pom.xml` and register its features in `site/category.xml`
3. **Version properties** for upstream components follow the pattern `<component>-version` and use Tycho's timestamped qualifier format (e.g., `1.1.4.20260202_143734_65499fd0_develop`)
4. **The `modules` profile** is active by default — use `-DskipModules=true` to build only the parent POM without the site module
5. **Target platforms** include Linux x86_64/aarch64, Windows x86_64, and macOS x86_64/aarch64
6. **CI-friendly versioning** uses `${revision}` — never hardcode version numbers in module POMs

## Related Documentation

- [README.md](README.md) — Project overview and quick-start
- [CONTRIBUTING.md](CONTRIBUTING.md) — Contribution guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD pipeline documentation
- [LICENSE.txt](LICENSE.txt) — Eclipse Public License 2.0
