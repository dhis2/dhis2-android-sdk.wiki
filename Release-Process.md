# Release Process

## Context

This project is published to Maven. There are two types of publications:

- **SNAPSHOT**: this kind of versions are used during the development stage. The version name must contain the suffix `-SNAPSHOT`. The same version can be published multiple times and the last publication overrides the previous ones. From the consumer point of view, importing a dependency with the version name `<version>-SNAPSHOT` will import the most recent publication, although specific publications can be imported using the whole form, such as `<version>-20240111.113617-1`.

  The list of snapshots can be checked in the [Maven snapshot repository](https://oss.sonatype.org/content/repositories/snapshots/org/hisp/dhis/android-core/).

- **RELEASE**: these are the production releases. They can't be overridden and must be signed. 

  The list of releases can be checked in the [Maven release repository](https://repo1.maven.org/maven2/org/hisp/dhis/android-core/), which has a nicer UI in [this page](https://central.sonatype.com/artifact/org.hisp.dhis/android-core).

## Version definition
The SDK version is defined in the Gradle version catalog **always using the _-SNAPSHOT_ suffix**. This suffix is removed dynamically using a Gradle input parameter: `./gradlew publishToSonatype -PremoveSnapshotSuffix`. This parameter is processed in the root Gradle script to strip the suffix out.

## Release process

### Snapshots
Snapshot versions are automatically published on every push to `develop`. This publication is triggered by Jenkins (defined in the Jenkinsfile).

Additionally, they can be manually published using a github action (Actions -> release.yml). If the action is trigger on a branch other than `master` or `main`, it will publish a snapshot version.

### Releases
Release versions are manually published using a github action (Actions -> release.yml). Release publications can only be published from `main` or `master` branch. 

Typically, the release process in Maven involves multiple steps:

1. Publish to the staging repository (the dashboard can be accessed [here](https://oss.sonatype.org/#welcome)).
2. Close the repository.
3. Release the repository.

There is plugin that allows to close and release the repository from code, so there is no need to access the dashboard. This plugin is used in the github action so triggering the action is enough to publish the repository.

The publication might take some time to be available in Maven, usually around 20 minutes.