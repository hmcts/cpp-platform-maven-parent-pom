# Change Log
All notable changes to this project will be documented in this file, which follows the guidelines
on [Keep a CHANGELOG](http://keepachangelog.com/). This project adheres to
[Semantic Versioning](http://semver.org/).

## [Unreleased]

## [25.104.7-M1] - 2026-12-04
### Fixed
- Update `require-latest-versions-enforcer-rule` to 25.104.1, its first Java 25 release. The latest-version enforcer
  rules (MoJ interfaces, core domain, service parent pom) now compare only with releases on the same major (Java)
  version, so a release on the other Java line no longer counts as the latest
  ([PEG-3754](https://hmcts.atlassian.net/browse/PEG-3754))

## [25.104.6] - 2026-11-26
### Added
- Plugin management for `com.sun.xml.ws:jaxws-maven-plugin` 4.0.5, which generates Jakarta XML Web Services 4 code for
  WildFly 40. The `org.codehaus.mojo:jaxws-maven-plugin` 2.5 entry generates javax code and is kept for now so nothing
  that still uses it loses its managed version ([PEG-3749](https://hmcts.atlassian.net/browse/PEG-3749))

## [25.104.5] - 2026-10-02
### Removed
- The `cpp.parent-pom.version` property, and this project's own `.ci-hooks/fixup-versions` script. The hook did one thing: copy this pom's `<version>` into that property. Nothing read it — it is referenced by no pom in the estate — and the hook was not firing anyway, so the value had drifted to `25.104.0-M1-SNAPSHOT` while the project moved on to `25.104.5`. A plausible-looking but stale version in the properties block is worse than no property; `${project.version}` already gives a pom its own version and cannot go stale.

### Note
- The hook machinery itself is unchanged and still inherited by every project built on this pom: the `ci.hook.fixup-versions.skip` property, the `ci-hook-fixup-versions` profile and the `exec-maven-plugin` execution all remain. `cpp-platform-libraries` still uses them. Removing only this project's `.ci-hooks/fixup-versions` script stops the profile activating here.

## [25.104.4] - 2026-09-14
### Changed
- `liquibase-postgres-compatibility` now takes its version from `framework-libraries-bom` (reachable here via `platform-libraries-bom` → `event-store-bom` → `framework-bom`). Removed the `liquibase.postgres.compatibility.version` property added in 25.104.3 — pinning a framework-libraries artifact here duplicated version management and would have required releasing this project on every framework-libraries release.

## [25.104.3] - 2026-09-14
### Added
- `liquibase-postgres-compatibility` 25.104.2 is now shaded into every context's Liquibase jar by the `liquibase-jar` profile. It restores Liquibase 4's handling of the MySQL-only `afterColumn` hint, which Liquibase 5.0.3 sets unconditionally — aborting every migration on PostgreSQL with *"addAfterColumn is not allowed on postgresql"*. Existing changesets are untouched, so DATABASECHANGELOG checksums are unchanged.

### Changed
- Added the Shade `ServicesResourceTransformer` to the `liquibase-jar` profile. Several shaded jars provide the same `META-INF/services` files; without the transformer the last jar in wins and the others' registrations are lost silently. This is what allows the compatibility change to be discovered at all, and it makes the existing Liquibase service registrations robust too.

## [25.104.2] - 2026-09-10
### Changed
- Updated the parent `maven-super-pom` to 25.104.1 to take the shared version properties from it

### Removed
- Local declarations of `liquibase.version` and 20 Maven plugin version properties, now inherited

## [25.104.0] - 2026-09-08
First official (non-milestone) release of the Java 25 / WildFly 40 / Jakarta EE 11 line,
consolidating milestones `25.104.0-M1` to `25.104.0-M3`.

### Changed
- Updated parent `maven-super-pom` to the released `25.104.0`
- Java compiler source/target/release: `21` → `25`
- `enforcer.java.version.range`: `[21,)` → `[25,)`
- `java.se.version`: `21` → `25`
- `java.ee.version`: `10` → `11`
- `javaee-api.version`: `10.0.0` → `11.0.0` (Jakarta EE 11)
- Bumped `plugins.jacoco.version` `0.8.12` → `0.8.14` for Java 25 class-file support (JaCoCo 0.8.12 cannot read class files produced by JDK 25).
- Bumped `plugins.maven.shade.version` `3.1.1` → `3.6.0`. shade 3.1.1 calls `project.setFile()` after writing `dependency-reduced-pom.xml`, causing Maven 3.9 to re-run the lifecycle with `basedir=target/`; the second `clean` deletes the file before the second `jar` execution reads it (`dependency-reduced-pom.xml isn't a file`) — hitting every context using the Liquibase fat-jar profile. 3.6.0 no longer calls `project.setFile()` in the package phase, so the context-level `createDependencyReducedPom=false` workarounds can be removed now that this is published.

### Fixed
- Removed the dead `<useLatestCommittedRevision>` entry from the `buildnumber-maven-plugin` config (unknown parameter — the real name is `useLastCommittedRevision`, and the value was the default `false`), eliminating the `[WARNING] Parameter 'useLatestCommittedRevision' is unknown for plugin 'buildnumber-maven-plugin'` build warning.

## [21.0.0-SNAPSHOT] - 2026-04-14
### Changed
- Bumped version to `21.0.0-SNAPSHOT` for Java 21 / WildFly 34 migration
- Updated parent `cp-maven-parent-pom` to `21.0.0-SNAPSHOT`
- Java compiler source/target/release: `17` → `21`
- `enforcer.java.version.range`: `[17,)` → `[21,)`
- `java.se.version`: `17` → `21`
- `java.ee.version`: `8` → `10`
- `javaee-api.version`: `8.0.1` → `10.0.0` (Jakarta EE 10)
- `plugins.jacoco.version`: `0.8.8` → `0.8.12`
- `jakarta.xml.bind-api.version`: `2.3.2` → `4.0.0`

## [17.10.13] - 2025-09-09
### Changed
- Remove distribution management from pom.xml and prepare for public repo migration
- Enable secrets scanning through github PR workflow action

## [17.10.11] - 2024-10-21
### Changed
- service parent pom enforcer rule now checks for latest major and minor versions and ignores patch version

## [17.10.10] - 2024-08-02
### Added
- Provide capability to configure jgitflow develop branch name through 'jgitflow.maven.developBranchName' property

## [17.10.9] - 2024-07-16
### Added
- Add enforcer rules to verify core domain and service parent pom are on latest release version

## [17.10.8] - 2024-07-01
### Added
- Moved camunda version and its associated plugin dependencies here, so they can be seen by plugin dependency management
  - cpp.camunda.version: 7.17.0
  - org.mapstruct.version: 1.5.5.Final
  - lombok.mapstruct.binding.version: 0.2.0
  - org.projectlombok.version: 1.18.26

## [17.10.7] - 2024-06-20
- Remove duplicate jgitflow maven property

## [17.10.6] - 2024-06-20
- Remove duplicate jgitflow maven plugin

## [17.10.5] - 2024-06-20
- Add sonar-maven-plugin to lock version

## [17.10.4] - 2024-06-17
- Add jgitflow maven plugin

## [17.10.3] - 2023-08-02
- Update surefire and failsafe plugin versions to 3.1.2 (junit5)

## [17.10.1] - 2023-07-06
### Changed
- Remove command line arguments from surefire plugin in order to fix jacoco coverage generation issue

## [17.0.0] - 2023-05-23
### Changed
- Update to Java 17
- Update to Jee 8.0
- Update maven compiler to 3.8.0
- Force maven to use Java 17+ compiler
- Upgrade Liquibase version to 4.10.0
- Update plugins.jaxb2.version to 0.15.2
- Update maven.enforcer.plugin to 3.0.0-M3
- Update require-latest-versions-enforcer-rule.plugin to 17.0.0
- Update maven surefire plugin to 2.22.2
- Update maven jacoco plugin to 0.8.4
### Added
- Added `--illegal-access=permit` to maven surefire plugin
- Added `--illegal-access=permit` to maven failsafe plugin
- Add 'javaee-api.version' property of 8.0.1

## [8.0.1] - 2021-10-11
### Changed
- Downgrade liquibase to 3.5.3 to match the version in the framework

## [8.0.0] - 2021-10-05
### Changed
- Update to framework 8.0.0 as the final Java 8 version of the framework
- Bump version to 8 to match framework 8 version   
- Update maven-super-pom to 2.0.0

## [2.5.7] - 2019-06-24
### Changed
- Update plugins.require-latest-versions-enforcer-rule.version to version 1.2.0, to fix enforcer not checking all framework plugins issue

## [2.5.6] - 2018-06-20
### Changed
- Reverted:
    maven-enforcer-plugin: 3.0.0-M2 -> 3.0.0-M1
  due to failure to process parent-pom plugins

## [2.5.5] - 2018-06-19
### Changed
- Liquibase updated to latest version:
    liquibase-core: 3.5.2 -> 3.6.1
    liquibase-maven-plugin: 3.5.3 -> 3.6.1

- Plugins updated to latest version:
    maven-javadoc-plugin: 3.0.0 -> 3.0.1
    maven-surefire-plugin: 2.21.0 -> 2.22.0
    maven-failsafe-plugin: 2.21.0 -> 2.22.0
    maven-wagon-plugin: 3.0.0 -> 3.1.0
    dependency-check-maven-plugin: 3.1.2 -> 3.2.1
    maven-scm-plugin: 1.9.5 -> 1.10.0
    maven-war-plugin: 3.2.0 -> 3.2.2
    maven-enforcer-plugin: 3.0.0-M1 -> 3.0.0-M2
    maven-dependency-plugin: 3.1.0 -> 3.1.1
    jaxb2-maven-plugin: 0.13.3 -> 0.14.0
    maven-resources-plugin: 3.0.2 -> 3.1.0
    maven-site-plugin: 3.7 -> 3.7.1
    pitest-maven-plugin: 1.3.2 -> 1.4.0

## [2.5.4] - 2018-04-18

### Added
- GPG Signature capability (maven-gpg-plugin, pgp-maven-plugin)
- JAR Signature capabiilty (maven-jarsigner-plugin)

### Changed
- Plugins updated to latest versions
    maven-clean-plugin: 3.0.0 -> 3.1.0
    maven-dependency-version: 3.0.2 -> 3.1.0
    maven-jar-plugin: 3.0.2 -> 3.1.0
    maven-shade-plugin: 3.1.0 -> 3.1.1
    maven-surefire-plugin / maven-failsafe-plugin:  2.20.1 -> 2.21.0
    dependency-check-maven plugin: 3.1.0 -> 3.1.2
    jacoco-maven-plugin: 0.8.0 -> 0.8.1
    pitest-maven-plugin: 1.3.1 -> 1.3.2

## [2.5.3] - 2018-04-18 [YANKED]

### Changed
- testing GPG signing process

## [2.5.2] - 2018-04-18 [YANKED]

### Changed
- testing GPG signing process

## [2.5.1] - 2018-04-18 [YANKED]

### Changed
- testing GPG signing process

## [2.5.0] - 2018-04-18 [YANKED]

### Changed
- testing GPG signing process

## [2.4.1] - 2018-01-22

### Fixed
- Reinstated liquibase.core.version property

## [2.4.0] - 2018-01-18

### Fixed
- Make JGitFlow's pushReleases a normal maven property so it can be overidden on the command line.
  This allows us to disable the pushReleases functionality in test environments
- Automatically add site descriptor if present in usual location
- Fixup default site descriptor so menus are generated correctly

### Changed
- Minimum Maven version set to 3.3.9
- Plugins updated to latest versions
    maven-site-plugin: 3.6 -> 3.7
    maven-wagon-plugin: 2.12 -> 3.0.0 (used to upload site)
    maven-war-plugin 3.1.0 -> 3.2.0 (bug fix)
    maven-versions-plugin: 2.4 -> 2.5
    maven-javadoc-plugin: 3.0.0-M1 -> 3.0.0
    pitest-maven plugin: 1.2.4 -> 1.3.1
    wildfly-maven-plugin: 1.2.0.Final -> 1.2.1.Final
    org.jvnet.jaxb2.maven2:maven-jaxb2-plugin: 0.13.2 -> 0.13.3
    dependency-check-maven: 2.1.1 -> 3.0.2 (this brings it in line with existing implementation)

### Removed
- liquibase.core.version was not used

## [v2.1.0]

### Changed
- Optional hook capability: fixup-versions, defaults to disabled.
  Used to fixate a property with the pom's version, used in inherited poms to import BOMs
  Normally only set in the release build. Requires xmlstarlet tool.
