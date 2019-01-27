Setting up the development environment

## Get the source code

* [Git-repo](https://github.com/ruleant/getback_gps) (prefered for developers)
* [Tar](https://github.com/ruleant/getback_gps/tarball/master)
* [Zip](https://github.com/ruleant/getback_gps/zipball/master)

## Build dependencies

* [Android SDK](https://developer.android.com/sdk/index.html) (API 28) -> Check the [system requirements](https://developer.android.com/sdk/index.html)
* Android Build tools (v28.0.3)
* Java (OpenJDK 8 or Oracle JDK 8)
* for the Vagrant-based build environment :
  * [Vagrant](https://www.vagrantup.com/) (>= v2.0)
  * [VirtualBox](https://www.virtualbox.org/) (>= v5.2)
  * [Ansible](https://www.ansible.com/) (v1.8)
* [Maven](https://maven.apache.org) (>= v3.1.1) or [Gradle](http://www.gradle.org/) (v4.6), with Android for Gradle plugin (v3.2.1)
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

## Deploy Android SDK to local maven repo

**Only required when building with Maven!**

_This step only needs to be done once when installing the Android SDK for the first time, or when updating the SDK to a newer version._

Due to license issues, the Android API is not available in the central Maven repository. One of the solutions is to install the required Android API to your local Maven repo (usually located in `~/.m2/repository`).

This script will install a tool to deploy the SDK and deploy the required version to the local Maven repo : 

`.utility/deploy-sdk-to-m2-repo.sh`

- The required Android SDK (see [build dependencies](#build-dependencies) for the correct version) should be installed before running this script.
- `ANDROID_HOME` should be defined and point to the location of the Android SDK folder.

## Setup the Vagrant build environment

### Create/start the Vagrant box

In the root of the getback\_gps project :

```
vagrant up
```

The first time 'vagrant up' is started, the vagrant box is created. This can take several minutes, depending on your speed of your internet connection and the speed of your machine.

Every other time, 'vagrant up' launches the already provisioned Virtual box.

### Connect to the Vagrant box

After starting the Vagrant box (with 'vagrant up'), you can login to the Vagrant VirtualBox. From the root of the getback\_gps project :

```
23:12 $ vagrant ssh
Welcome to Ubuntu 16.04.5 LTS (GNU/Linux 4.4.0-141-generic x86_64)

vagrant@ubuntu-xenial:~$ cd /vagrant/
vagrant@ubuntu-xenial:/vagrant$
```

The getback\_gps project folder is mounted in /vagrant folder inside the Vagrant Virtualbox.

## Build and test the code

build and test : `mvn clean test` or `./gradlew clean assemble`

build and test with code coverage : `mvn clean cobertura:cobertura`

build, test and deploy to an Android device : `mvn clean install android:deploy` or `./gradlew installDebug`

build, test and deploy to an Android device and run the app : `mvn clean install android:deploy android:run`

To disable Unit tests in maven, run with `-DskipTests=true`

## Enable debug mode for an android device

### Lookup vendor id and product id

```
ubuntu@ubuntu-xenial:~$ lsusb
Bus 001 Device 002: ID 18d1:4ee2 Google Inc. Nexus 4 (debug)
```

In this example, _vendor id_ is '18d1', _product id_ is '4ee2'.

### Add vendor id and product id to udev rules

in _provisioning/files/51-android.rules_

```
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="4ee2", GROUP="plugdev"
```

and run `vagrant provision` to install the _51-android.rules_ file to _/etc/udev/rules.d/_

### Add vendor id and product id to vagrant setup

To make the android device available in the vagrant environment : 

in _Vagrantfile_

```
  config.vm.provider "virtualbox" do |v|
    v.customize ["modifyvm", :id, "--usb", "on"]
    v.customize ["modifyvm", :id, "--usbxhci", "on"]
    v.customize ['usbfilter', 'add', '0', '--target', :id, '--name', 'Google Inc. Nexus 4 (debug)', '--vendorid', '0x18d1', '--productid', '0x4ee2']
  end

```
### Enable PTP transfer mode

On the Android device, enable Debug mode and PTP transfer mode.

### Debugging adb connections

https://stackoverflow.com/questions/25614067/android-studio-recognizes-physical-device-as-null