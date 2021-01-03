## Set release version

* In _AndroidManifest.xml_

`android:versionCode="10"` (= X*1000 + Y*10 + Z, where version is vX.Y.Z)

`android:versionName="0.1"` (remove "-dev")

* In _ChangeLog_

`v0.1 (released on 13Dec2013)` (add release date)

* In _README.md_
  - `release-v0.4-blue.svg` (increment version)

## Add release notes, update features and available languages

* In _fastlane/metadata/android/en-US/changelogs/VersionCode.txt_ (max. 500 bytes)
  - release notes (summarized Changelog, see below [Release notes on Github](https://github.com/ruleant/getback_gps/wiki/Releasing#create-release-notes))

* In _fastlane/metadata/android/en-US/full_description.txt_
  - update features
  - update languages

* In _README.md_
  - update features

## Create release commit

`git commit -m 'release vX.Y'`

## Merge code to release branch

* `git checkout release`
* `git merge master`

## Disable debugging (if not done previously)

* In AndroidManifest.xml :

`<application android:debuggable="false">`

## Create tag

`git tag v0.1` or use [github interface](https://github.com/ruleant/getback_gps/releases/new) (vX.Y is the version/tag name)

Remember to create the tag with the release branch as base.

```
git push
git push --tags
```

## Create release notes

Modify release tag https://github.com/ruleant/getback_gps/tags

- Add title : `GetBack GPS v0.7`
- Add notes : 
```
- list new features and solved bugs
- ...
- added languages : ...
- improved/completed languages : ...

Check [Changelog](https://github.com/ruleant/getback_gps/blob/master/ChangeLog) for a detailed list of changes.

Get it on [F-droid](https://f-droid.org/packages/com.github.ruleant.getback_gps/)!
```
(use this also in the fastlane release notes in _fastlane/metadata/android/en-US/changelogs/VersionCode.txt_)

## Update website

* In _index.html_ (gh-pages branch)
  - `release-v0.4-blue.svg` (increment version)
  - update features

## Set next development version (in master)

`git checkout master`

* In AndroidManifest.xml :

`android:versionCode="20"` (= X*1000 + Y*10 + Z, where version is vX.Y.Z)

`android:versionName="0.2-dev"` (increment version)

* Add to ChangeLog :

`v0.2 (not released yet)`


## Create commit

`git commit -m 'start preparing vX.Y+1'`