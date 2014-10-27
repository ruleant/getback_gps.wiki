## Set release version

* In AndroidManifest.xml :

`android:versionCode="10"` (= X*1000 + Y*10 + Z, where version is vX.Y.Z)

`android:versionName="0.1"` (remove "-dev")

* In pom.xml

`<version>0.1</version>` (remove "-dev")

* In ChangeLog

`v0.1 (released on 13Dec2013)` (add release date)

* In README.md
  - `release-v0.4-blue.svg` (increment version)
  - update features

* In index.html (gh-pages branch)
  - `release-v0.4-blue.svg` (increment version)
  - update features

## Merge code to release branch

* `git checkout release`
* `git merge master`

## Disable debugging (if not done previously)

* In AndroidManifest.xml :

`<application android:debuggable="false">`

* In pom.xml

     `<plugin>
        <artifactId>android-maven-plugin</artifactId>
        <configuration>
          <release>true</release>
        </configuration>
     </plugin>`

## Create tag

`git tag v0.1` or use [github interface](https://github.com/ruleant/getback_gps/releases/new) (vX.Y is the version/tag name)

Remember to create the tag with the release branch as base.

## Update Release notes on F-Droid

[F-droid data repo](https://gitlab.com/fdroid/fdroiddata/blob/master/metadata/com.github.ruleant.getback_gps.txt)
- features
- languages

## Set next development version (in master)

`git checkout master`

* In AndroidManifest.xml :

`android:versionCode="20"` (= X*1000 + Y*10 + Z, where version is vX.Y.Z)

`android:versionName="0.2-dev"` (increment version)

* In pom.xml

`<version>0.2-dev</version>` (increment version)

* Add to ChangeLog :

`v0.2 (not released yet)`
