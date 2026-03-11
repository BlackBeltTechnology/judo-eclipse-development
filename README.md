# JUDO Eclipse Development

[![Build Status](https://github.com/BlackBeltTechnology/judo-eclipse-development/actions/workflows/build.yml/badge.svg?branch=develop)](https://github.com/BlackBeltTechnology/judo-eclipse-development/actions/workflows/build.yml)

## Overview

JUDO Eclipse Development is an aggregated Eclipse P2 update site that packages all JUDO metamodel plugins and development tools into a single installable source for Eclipse IDE. Rather than containing any Java source code, this project acts purely as an **aggregation and packaging layer** — it pulls together 30+ upstream JUDO component repositories and exposes them as categorized Eclipse features.

Developers working on the JUDO platform point their Eclipse installation at this update site to get all the metamodel editors, DSL tooling, and runtime support plugins in one step.

## How It Works

The build uses **Maven with Eclipse Tycho** to resolve upstream P2 repositories (declared as `mvn:` URLs in the parent POM) and assemble them into a single Eclipse P2 repository. The `site/category.xml` file defines which features appear in which installation category.

```mermaid
graph TD
    subgraph "Upstream P2 Repositories (~30+)"
        META_ESM[judo-meta-esm]
        META_PSM[judo-meta-psm]
        META_ASM[judo-meta-asm]
        META_UI[judo-meta-ui]
        META_EXPR[judo-meta-expression]
        JQL_IDE[judo-jql-ide-eclipse]
        JCL_IDE[judo-jcl-ide-eclipse]
        TATAMI[judo-tatami-p2]
        EPSILON[epsilon-runtime]
        GENMODEL[emf-genmodel-generator]
        OTHERS[... and more]
    end

    subgraph "This Project"
        POM[pom.xml<br/>Repository References]
        CAT[site/category.xml<br/>Feature Categories]
        SITE[site/ module<br/>eclipse-repository]
    end

    META_ESM --> POM
    META_PSM --> POM
    META_ASM --> POM
    META_UI --> POM
    META_EXPR --> POM
    JQL_IDE --> POM
    JCL_IDE --> POM
    TATAMI --> POM
    EPSILON --> POM
    GENMODEL --> POM
    OTHERS --> POM

    POM --> SITE
    CAT --> SITE
    SITE --> P2[Aggregated P2 Update Site]
```

## Feature Categories

The update site organizes features into four installable categories:

| Category | Description | Key Features |
|----------|-------------|--------------|
| **Designer Development** | Essential features for JUDO Designer development | ESM, UI, JQL/JCL IDE, Expression, Measure metamodels |
| **Runtime Development** | Features for JUDO Runtime (not required for Designer) | ASM, PSM, RDBMS, Liquibase, Keycloak, Script, Query metamodels |
| **Development Tools** | Specialized genmodel tools for JUDO metamodels | EMF Genmodel Generator, JUDO Genmodel Generator |
| **Epsilon Runtime** | Wrapped Epsilon runtime for JUDO model pipeline | Epsilon Runtime feature |

```mermaid
graph LR
    subgraph "Designer Development"
        ESM[ESM Metamodel]
        UI[UI Metamodel]
        JQL[JQL IDE]
        JCL[JCL IDE]
        EXPR_ESM[Expression ESM]
        MEASURE[Measure]
    end

    subgraph "Runtime Development"
        ASM[ASM Metamodel]
        PSM[PSM Metamodel]
        RDBMS[RDBMS Metamodel]
        LIQUI[Liquibase]
        SCRIPT[Script]
        QUERY[Query]
        KEYCLOAK[Keycloak]
        EXPR_ASM[Expression ASM]
    end

    subgraph "Development Tools"
        EMF_GEN[EMF Genmodel Generator]
        JUDO_GEN[JUDO Genmodel Generator]
    end

    subgraph "Epsilon Runtime"
        EPS[Epsilon Runtime]
    end
```

## Modules

| Module | Packaging | Purpose |
|--------|-----------|---------|
| `site/` | `eclipse-repository` | Assembles the aggregated P2 update site from all upstream repositories |

## Build Commands

> **Note:** Always use the Maven wrapper (`./mvnw`) included in the repository.

```bash
# Full build — assembles the P2 update site
./mvnw clean install

# Run tests only
./mvnw clean test

# Build with GPG artifact signing
./mvnw -Psign-artifacts clean install
```

### Build Lifecycle

```mermaid
flowchart LR
    clean[clean] --> validate[validate]
    validate --> compile[process-resources<br/>flatten POM]
    compile --> package[package<br/>assemble P2 repo]
    package --> install[install]

    package -->|"-Psign-artifacts"| sign[Sign Artifacts]
    install -->|"-Prelease-p2-judong"| deploy[Deploy to<br/>Nexus P2]
```

## Prerequisites

- **Java:** JDK 21 (Zulu distribution recommended)
- **Maven:** 3.8.x+ (use the included `./mvnw` wrapper)
- **Eclipse Tycho:** 4.0.13 (managed by the POM, no manual install needed)

## Contributing

Everyone is welcome to contribute! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on setting up your environment, submitting issues, and creating pull requests.

## License

This project is licensed under the [Eclipse Public License 2.0](https://www.eclipse.org/org/documents/epl-2.0/EPL-2.0.txt).
