# Development Version and Branch Handling

This document describes the branching strategy, version numbering, and CI/CD pipeline flows used in this project.

## Branches

The project follows [GitFlow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) for branching and release management.

| Branch Pattern | Purpose |
|---------------|---------|
| **develop** | Main development branch — contains the latest development sources of the current active version |
| **feature/JNG-NUMBER_short_summary** | Feature branches based on `develop` — contain new feature work for the active version |
| **(release/)X.Y.Z** | Release branches (the `release/` prefix is reserved for CI) |
| **bugfix/JNG-NUMBER_short_summary** | Bug fixes based on release branches — must be applied to both release and newer development branches |
| **support/JNG-NUMBER_short_summary** | Support branches based on release branches — for minor changes to a previous release |
| **hotfix/JNG-NUMBER_short_summary** | Hotfixes applied to both release and master branches |
| **master** | Contains the latest released sources of the active version |

### Branch Flow

The following diagram illustrates how branches are created, merged, and interact with each other over the course of development and releases:

```mermaid
gitGraph
    commit id: "initial"
    branch develop
    checkout develop
    commit id: "dev-start"
    branch feature/JNG-2
    commit id: "JNG-2 work"
    checkout develop
    branch feature/JNG-1
    commit id: "JNG-1 work"
    commit id: "JNG-1 more"
    checkout develop
    merge feature/JNG-1 id: "merge JNG-1"
    merge feature/JNG-2 id: "merge JNG-2"
    branch feature/JNG-3
    commit id: "JNG-3 work"
    checkout develop
    merge feature/JNG-3 id: "merge JNG-3"
    branch release/1.0-beta1
    commit id: "release prep"
    branch bugfix/JNG-4
    commit id: "JNG-4 fix"
    checkout release/1.0-beta1
    merge bugfix/JNG-4 id: "merge bugfix"
    checkout develop
    merge release/1.0-beta1 id: "merge release to dev"
    checkout master
    merge release/1.0-beta1 id: "release 1.0-beta1"
```

## Version Numbers

Version numbers follow **semantic versioning** with specific rules for each branch type:

| Branch Type | Version Rule |
|------------|--------------|
| **feature/** | Do **not** change version numbers |
| **develop** | 2nd number incremented when a release branch starts |
| **bugfix/** | Do **not** change version numbers (applied during pre-release testing) |
| **support/** | 3rd number incremented when started — merged back to release branch for updates |
| **hotfix/** | 4th number incremented when started (applied to both release and master) |

## GitHub Action Flows

The CI/CD pipeline consists of four interconnected GitHub Actions workflows. Each workflow triggers automatically based on branch events or is invoked by another workflow.

### Pipeline Overview

```mermaid
flowchart TD
    subgraph Triggers
        PUSH[Push to develop]
        PR[PR to develop / master / release]
        TAG[Push merge-pr/* tag]
        MASTER[Push to master]
        MANUAL[Manual trigger with version]
    end

    BUILD[build.yml]
    MERGE[merge-pr-tagged.yml]
    CREATE[create-release-on-master.yml]
    RELEASE[release.yml]

    PUSH --> BUILD
    PR --> BUILD
    BUILD -->|"creates merge-pr/* tag<br/>(on increment/release PRs)"| MERGE
    TAG --> MERGE
    MERGE -->|"merges to master<br/>(release version)"| CREATE
    MERGE -->|"squashes to develop<br/>(non-release)"| BUILD
    MASTER --> CREATE
    MANUAL --> RELEASE
    RELEASE -->|"creates PR to master"| BUILD
    RELEASE -->|"creates PR to develop"| BUILD
```

### build.yml

Runs on pushes to `develop` and pull requests to `develop`, `master`, `increment/*`, and `release/*` branches.

```mermaid
flowchart TD
    START["Push on develop<br/>or PR on develop / master / release"]
    CHECK{Branch type?}
    VER_REL["Set version from pom.xml<br/>(without -SNAPSHOT)"]
    VER_DEV["Set version:<br/>major.minor.qualifier.date_commitId_branch"]
    BUILD[Build and deploy to Nexus]
    TAG["Create git tag v&lt;version&gt;"]
    MERGE_TAG{"increment/* or<br/>release/* branch?"}
    CREATE_MERGE["Create merge-pr/&lt;version&gt; tag"]
    TRIGGER_MERGE["Triggers merge-pr-tagged.yml"]
    DEV_CHECK{"develop branch?"}
    CHANGELOG[Build change log]
    GH_RELEASE["Create GitHub prerelease<br/>with change log"]

    START --> CHECK
    CHECK -->|"master, release/*"| VER_REL
    CHECK -->|"develop, increment/*"| VER_DEV
    VER_REL --> BUILD
    VER_DEV --> BUILD
    BUILD --> TAG
    TAG --> MERGE_TAG
    MERGE_TAG -->|Yes| CREATE_MERGE
    CREATE_MERGE --> TRIGGER_MERGE
    MERGE_TAG -->|No| DEV_CHECK
    TAG --> DEV_CHECK
    DEV_CHECK -->|Yes| CHANGELOG
    CHANGELOG --> GH_RELEASE
```

### merge-pr-tagged.yml

Triggered when a `merge-pr/*` tag is pushed. Determines whether the PR should be merged to master (release) or squashed to develop (non-release).

```mermaid
flowchart TD
    START["Push on merge-pr/* tag"]
    GET["Extract version from tag name"]
    CHECK{Version format?}
    MERGE["Merge PR to master"]
    TRIGGER_MASTER["Triggers create-release-on-master.yml"]
    SQUASH["Squash PR to develop"]
    TRIGGER_BUILD["Triggers build.yml"]
    DELETE["Delete merge-pr/&lt;version&gt; tag"]

    START --> GET
    GET --> CHECK
    CHECK -->|"major.minor.qualifier"| MERGE
    MERGE --> TRIGGER_MASTER
    MERGE --> DELETE
    CHECK -->|"other format"| SQUASH
    SQUASH --> TRIGGER_BUILD
    SQUASH --> DELETE
```

### create-release-on-master.yml

Triggered when code is pushed to `master` (typically after a merge from a release branch).

```mermaid
flowchart TD
    START["Push on master"]
    VERSION["Get version from tag"]
    CHANGELOG["Build change log"]
    RELEASE["Create GitHub release (latest)<br/>with change log"]

    START --> VERSION --> CHANGELOG --> RELEASE
```

### release.yml

Manually triggered with a version parameter. Creates pull requests for both the release and the next development version.

```mermaid
flowchart TD
    START["Manual trigger with version"]
    CHECK{Version param?}
    AUTO["Set release version<br/>from pom.xml (no -SNAPSHOT)"]
    GIVEN["Set release version<br/>to given version"]
    NEXT["Set next version =<br/>release qualifier + 1"]
    PR_MASTER["Create PR on master<br/>with release version"]
    PR_DEVELOP["Create PR on develop<br/>with next version"]
    BUILD1["Triggers build.yml"]
    BUILD2["Triggers build.yml"]

    START --> CHECK
    CHECK -->|"'auto'"| AUTO
    CHECK -->|"specific version"| GIVEN
    AUTO --> NEXT
    GIVEN --> NEXT
    NEXT --> PR_MASTER
    NEXT --> PR_DEVELOP
    PR_MASTER --> BUILD1
    PR_DEVELOP --> BUILD2
```

## Development Rules

> **Important:** There is no commit without a ticket number. Every pull request and commit must include a `JNG-xxx` JIRA reference.

For issue tracking, this project uses [JIRA](https://blackbelt.atlassian.net/jira/dashboards).
