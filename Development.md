Setting up the development environment

## Get the code

* [Git-repo](https://github.com/ruleant/getback_gps) (prefered for developers)
* [Tar](https://github.com/ruleant/getback_gps/tarball/master)
* [Zip](https://github.com/ruleant/getback_gps/zipball/master)

## Build dependencies

* [Android SDK](https://developer.android.com/sdk/index.html) (API 19)
* [Maven](https://maven.apache.org) (>= v3.1.1)
* jUnit [v3.8.1](http://junit.sourceforge.net/junit3.8.1/) (plugin installed from maven repo during build)
* [Mockito](http://code.google.com/p/mockito/) v1.9.5 (plugin installed from maven repo during build)
* used libraries :
    * [Crouton](https://github.com/keyboardsurfer/Crouton) v1.8.1, Apache 2.0 (installed from maven repo during build)
* optional build tools :
    * cobertura
    * coveralls
    * checkstyle
    * javadoc

## Build and test the code

build and test : `mvn clean test`

build and test with code coverage : `mvn clean test cobertura:cobertura`

build, test and deploy to an Android device : `mvn clean install android:deploy`

build, test and deploy to an Android device and run the app : `mvn clean install android:deploy android:run`
