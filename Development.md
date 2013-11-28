Setting up the development environment

## Get the code

* [Git-repo](https://github.com/ruleant/getback_gps)
* [Tar](https://github.com/ruleant/getback_gps/tarball/master)
* [Zip](https://github.com/ruleant/getback_gps/zipball/master)

## Build requirements

* [Android SDK](https://developer.android.com/sdk/index.html) (API 19)
* [Maven](https://maven.apache.org) (>= 3.1.1)
* jUnit
* Mockito
* used libraries
    * Crouton

## Build and test the code

build and test : `mvn clean test`

build and test with code coverage : `mvn clean test covertura:cobertura`

build, test and deploy to an Android device : `mvn clean install android:deploy`

build, test and deploy to an Android device and run the app : `mvn clean install android:deploy android:run`
