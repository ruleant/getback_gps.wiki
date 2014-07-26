Setting up the development environment

## Get the source code

* [Git-repo](https://github.com/ruleant/getback_gps) (prefered for developers)
* [Tar](https://github.com/ruleant/getback_gps/tarball/master)
* [Zip](https://github.com/ruleant/getback_gps/zipball/master)

## Build dependencies

* [Android SDK](https://developer.android.com/sdk/index.html) (API 19) (-> Check the OS and Java [requirements](https://developer.android.com/sdk/index.html))
* Android Build tools (20.0.0)
* Java (OpenJDK 7 or Oracle JDK 8)
* [Maven](https://maven.apache.org) (>= v3.1.1) or [Gradle](http://www.gradle.org/) (1.10)
* [jUnit](http://junit.org) v4.8.2 (plugin installed from maven repo during build)
* [Robolectric](http://robolectric.org/) v2.2 (plugin installed from maven repo during build)
* [Mockito](http://code.google.com/p/mockito/) v1.9.5 (plugin installed from maven repo during build)
* used libraries :
    * [Crouton](https://github.com/keyboardsurfer/Crouton) v1.8.1, Apache 2.0 (installed from maven repo during build)
* optional build tools :
    * cobertura-maven-plugin v2.5.2 (>= v2.6 throws an error in combination with Robolectric, see issue [#144](https://github.com/ruleant/getback_gps/issues/144))
    * coveralls
    * checkstyle
    * javadoc

## Build and test the code

build and test : `mvn clean test` or `./gradlew clean check`

build and test with code coverage : `mvn clean cobertura:cobertura`

build, test and deploy to an Android device : `mvn clean install android:deploy`

build, test and deploy to an Android device and run the app : `mvn clean install android:deploy android:run`
