# P2 Aggregation Specification

## Purpose

The P2 aggregation capability manages the declaration and resolution of upstream JUDO component P2 repositories in the parent POM, enabling Maven Tycho to pull all required Eclipse features into the build.

## Architecture

The parent `pom.xml` declares upstream P2 repositories using Tycho's `mvn:` URL scheme (e.g., `mvn:hu.blackbelt.judo.meta:hu.blackbelt.judo.meta.asm.site:${judo-meta-asm-version}:zip`). Each repository is versioned via a `<properties>` entry following the `<component>-version` naming pattern. The `flatten-maven-plugin` resolves the CI-friendly `${revision}` property at build time.

## Requirements

### Requirement: Upstream repository declaration

Each upstream JUDO component SHALL be declared as a `<repository>` entry in the parent `pom.xml` with `<layout>p2</layout>` and a `mvn:` URL referencing the component's P2 site artifact.

#### Scenario: Adding a new metamodel component
- **GIVEN** a new JUDO metamodel (e.g., `judo-meta-newmodel`) publishes a P2 site artifact
- **WHEN** a developer adds a `<repository>` entry with `<url>mvn:hu.blackbelt.judo.meta:hu.blackbelt.judo.meta.newmodel.site:${judo-meta-newmodel-version}:zip</url>` and `<layout>p2</layout>`
- **THEN** the Tycho build resolves the P2 repository and its features become available for inclusion in the update site

### Requirement: Version property management

Each upstream component version SHALL be declared as a `<properties>` entry in the parent POM following the pattern `<component-name>-version` with Tycho's timestamped qualifier format.

#### Scenario: Updating a component version
- **GIVEN** an upstream component `judo-meta-esm` has a new build `1.2.0.20260202_144251_87ad4b26_develop`
- **WHEN** the `judo-meta-esm-version` property is updated to the new version string
- **THEN** the build resolves the updated P2 repository with the new features

### Requirement: CI-friendly versioning

The project version SHALL use the `${revision}` property (default `1.0.0-SNAPSHOT`) and the `flatten-maven-plugin` SHALL resolve it during the `process-resources` phase.

#### Scenario: Building with a custom revision
- **GIVEN** the default `${revision}` is `1.0.0-SNAPSHOT`
- **WHEN** a build is triggered with `-Drevision=2.0.0`
- **THEN** the flattened POM contains version `2.0.0` and all module POMs inherit the overridden version

### Requirement: Multi-platform target environments

The Tycho target platform configuration SHALL declare environments for Linux (x86_64, aarch64), Windows (x86_64), and macOS (x86_64, aarch64).

#### Scenario: Cross-platform resolution
- **GIVEN** the target platform declares five OS/architecture combinations
- **WHEN** the build runs on any supported platform
- **THEN** the P2 repository is assembled with installable units compatible with all declared target environments
