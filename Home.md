[![Build Status](https://travis-ci.org/ruleant/getback_gps.png?branch=master)](https://travis-ci.org/ruleant/getback_gps)
[![Coverage Status](https://coveralls.io/repos/ruleant/getback_gps/badge.png?branch=master)](https://coveralls.io/r/ruleant/getback_gps?branch=master)
[![Translation status](http://hosted.weblate.org/widgets/getback_gps-status-badge.png)](http://hosted.weblate.org/engage/getback_gps/?utm_source=widget)

GetBack GPS is an Open Source Android app for finding your way back to a previously visited location using GPS coordinates.

Imagine visiting a town, going to an event or doing some hiking. When finished, you have to find your car again, or the way to the station, or any other point where you started.
Store a location when you start your trip, and at the end of the day, use the app to find your way back to where you started.

## Screenshots

<img src="https://raw.github.com/wiki/ruleant/getback_gps/screenshots/MainActivity_Dest_portrait.png"
alt="MainActivity, Destination set and using relative direction, portrait (0.1 - 03Dec2013)" width="200px" />
<img src="https://raw.github.com/wiki/ruleant/getback_gps/screenshots/MainActivity_atDest.png"
alt="MainActivity, At destination (0.1.1 - 05Dec2013)" width="200px" />
<img src="https://raw.github.com/wiki/ruleant/getback_gps/screenshots/MainActivity_noDest.png"
alt="MainActivity, no destination set (0.1.1 - 05Dec2013)" width="200px" />

More [screenshots](wiki/Screenshots).

## Features

* determine location based on GPS signal, WiFi or cell phone network :
    * use best/most accurate location provider
    * get location updates automatically (based on a time interval or change of location) or
    * get location on demand (by manually refreshing)
* save a location
* ‘get back’ mode : indicator pointing to a stored location (showing distance and direction)
* indicate current speed and current bearing

## How to get it?

The [latest version](https://f-droid.org/repository/browse/?fdid=com.github.ruleant.getback_gps) is available on [F-Droid](https://f-droid.org/). Install the apk directly from the F-Droid website, or use the [F-Droid app](https://f-droid.org/FDroid.apk) to keep automaticaly up to date with future releases.

If you want to try out the latest development version, you can get the code from the [git repository](https://github.com/ruleant/getback_gps) and [build the current development version](wiki/Development) yourself.

## Bugs and feature requests

Please report bugs and add feature requests in the [issue tracker](https://github.com/ruleant/getback_gps/issues).

Requests for translations to a new language can be made here as well.

## Translation

You can [help translating](http://hosted.weblate.org/projects/getback_gps/strings) the app to your own language.

[![Translation status](http://hosted.weblate.org/widgets/getback_gps-287x66-grey.png)](http://hosted.weblate.org/engage/getback_gps/?utm_source=widget)

Is your language not listed? Follow the instructions on the 'New translation' tab on Weblate or open an issue in the github [issue tracker](https://github.com/ruleant/getback_gps/issues).

## Android permissions and required sensors

### Permissions
* [ACCESS_FINE_LOCATION](https://developer.android.com/reference/android/Manifest.permission.html#ACCESS_FINE_LOCATION) :
Used to get the current location based on a GPS signal, or available WiFi or Cell phone networks.

### Sensors
* Getting a geolocation
 * android.hardware.location (required)
 *  android.hardware.location.network (required)
 * android.hardware.location.gps (required)
* Getting an accurate orientation
 * android.hardware.sensor.compass (used if available)
 * android.hardware.sensor.gyroscope (used if available)

[List of hardware sensors in Android documentation](https://developer.android.com/guide/topics/manifest/uses-feature-element.html#hw-features)

## Credits and acknowledgements

See [Credits](wiki/Credits).

## Contact

Follow us on [Google+](https://plus.google.com/100320805089155566073), [Twitter](https://twitter.com/getback_gps) and [Facebook](http://www.facebook.com/getbackgps).

