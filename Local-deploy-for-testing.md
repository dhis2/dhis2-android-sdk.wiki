# Local deploy for testing

The DHIS2 Android SDK is a library that you normally use by publishing it to Maven (refer to the release process page for details). However, during development, you might want to test the SDK within an app without going through the full Maven publication process, which can be time-consuming. To simplify this, you can publish the SDK to your local Maven repository and use it directly from there in your application.

## Deploy to Maven Local

The recommended first step (not mandatory) is to change the version name of the SDK to something that can be easily identified. Take into account that the consumer might search for this version name in Maven Central, Maven Snapshots and Maven Local, so it is better if this name is unique across all of them.

For example, for a fix about event download we could set (file `gradle/libs.versions.toml`).
```
[versions]
dhis2AndroidSdkVersion = "1.10.1-EVENTDOWNLOAD"
```

Then, execute the gradle command to run the local publication:
```
./gradlew publishToMavenLocal
```

You can verify your local Maven repository to check the newly created version. In Linux, this repository is usually located in `~/.m2/repository/`, which means `~/.m2/repository/org/hisp/dhis/android-core` for the DHIS2 Android SDK.

## Consume a local library

Applications consuming a local library must declare the `mavenLocal()` dependency in their gradle file. In case the application has multiple modules, the dependency must be declared in all the modules that consume the library.

For example, the DHIS2 Android capture app is organized in a good number of modules and most of them depend on the SDK. So, the dependency to Maven Local must be added to them.

The Maven Local dependency must be added in the `repositories` section of the gradle file:
```
repositories {
    ...
    mavenLocal()
    ...
}
```
Finally, the SDK version number must be updated in the `dependencies` section of the Gradle file or the version catalog.

Gradle file:
```
dependencies {
    ...
    implementation("org.hisp.dhis:android-core:1.10.1-EVENTDOWNLOAD")
}
```

Version catalog:
```
[versions]
...
dhis2sdk = "1.10.1-EVENTDOWNLOAD"

```