When a upgrading Android SDK, several files should be updated and committed to git repo.

In every build environment, the newest Android SDK needs to be installed and deployed to maven repo.

## Files to change when upgrading Android SDK

- .travis.yml

```
android:
   components:
     - android-28
     - build-tools-28.0.3
```

- build.gradle

```
android {
    compileSdkVersion 28
    buildToolsVersion "28.0.3"

    defaultConfig {
[..]
        targetSdkVersion 28
    }
[..]
}
```

- provisioning/playbook.yml

```
    android_packages:
      - "tools"
      - "platform-tools"
      - "build-tools;28.0.3"
      - "platforms;android-28"
```

- [wiki page with dependencies](Development#build-dependencies)

## Upgrade Android SDK

* Using interactive Android SDK manager

`android update sdk`

* or directly from command line

`${ANDROID\_HOME}/tools/bin/sdkmanager "build-tools;28.0.3" "platforms;android-28"`