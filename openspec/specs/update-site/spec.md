# Update Site Specification

## Purpose

The update site module (`site/`) assembles all aggregated upstream P2 repositories into a single Eclipse P2 update site, organized into installable feature categories defined in `category.xml`.

## Architecture

The `site/` module uses `eclipse-repository` packaging and the `tycho-p2-repository-plugin` with `includeAllDependencies=true` to pull all resolved features from the parent POM's repository declarations. The `category.xml` file defines four categories: `designer-development`, `runtime-development`, `development-tools`, and `epsilon-runtime`. Each `<feature>` element maps an Eclipse feature ID to one of these categories.

## Requirements

### Requirement: Feature categorization

Each included Eclipse feature SHALL be assigned to exactly one category in `site/category.xml`.

#### Scenario: Installing designer features
- **GIVEN** the update site is built and published
- **WHEN** a user browses the update site in Eclipse under the "JUDO Designer Features" category
- **THEN** they see all designer-development features (ESM, UI, JQL IDE, JCL IDE, Expression, Measure, Tatami ESM-to-UI)

#### Scenario: Installing runtime features
- **GIVEN** the update site is built and published
- **WHEN** a user browses the update site in Eclipse under the "JUDO Runtime Features" category
- **THEN** they see all runtime-development features (ASM, PSM, RDBMS, Liquibase, Query, Keycloak, Script, Expression ASM)

### Requirement: All dependencies included

The `tycho-p2-repository-plugin` SHALL be configured with `includeAllDependencies=true` so the assembled repository is self-contained.

#### Scenario: Offline installation
- **GIVEN** the P2 repository has been assembled with `includeAllDependencies=true`
- **WHEN** an Eclipse user points at the update site as the sole installation source
- **THEN** all transitive dependencies of the listed features are available and the installation succeeds without requiring additional P2 repositories

### Requirement: Category definitions

The update site SHALL define four top-level categories with descriptive labels.

#### Scenario: Verifying category structure
- **GIVEN** the `site/category.xml` file exists
- **WHEN** the category definitions are parsed
- **THEN** the following categories are present:
  - `designer-development` — "JUDO Designer Features (Essential features for Designer development)"
  - `runtime-development` — "JUDO Runtime Features (Not required for Designer development)"
  - `development-tools` — "Development tools for JUDO metamodels"
  - `epsilon-runtime` — "Epsilon Runtime"

### Requirement: Adding a new feature

When a new upstream feature is added, it SHALL be registered in `site/category.xml` under the appropriate category.

#### Scenario: Registering a new designer feature
- **GIVEN** a new P2 repository has been declared in the parent POM for component `judo-meta-newmodel`
- **WHEN** a `<feature id="hu.blackbelt.judo.meta.newmodel.feature"><category name="designer-development"/></feature>` element is added to `site/category.xml`
- **THEN** the feature appears in the "JUDO Designer Features" category when the update site is built
