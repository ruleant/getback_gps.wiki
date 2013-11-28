Setting up your development environment

## Get the code

* [GitHub](https://github.com/ruleant/getback_gps)

## Build requirements

* Android SDK
* maven3
* used libraries
    * Crouton

## Build and test the code

build and test : `mvn clean test`

build and test with code coverage : `mvn clean test covertura:cobertura`

build, test and deploy to an Android device : `mvn clean install android:deploy`

build, test and deploy to an Android device and run the app : `mvn clean install android:deploy android:run`
