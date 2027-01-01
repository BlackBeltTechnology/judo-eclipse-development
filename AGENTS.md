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
- **JaCoCo 0.8.16** — Code coverage (configured but no source code in this repo)
- **SonarQube** — Code quality analysis (via `sonar-maven-plugin 3.9.1`)
- **Lombok 1.18.48** — Boilerplate reduction (configured in plugin management)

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

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
