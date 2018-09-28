# Instructions for releasing a new version to CocoaPods and Homebrew

## Update the version of SwiftGen

* Make sure the `CHANGELOG` is up-to-date and tagged with the version number.
* Run `bundle exec rake changelog:links` to add links to the dependencies Changelogs.
* Update `SwiftGenKit.podspec` and `SwiftGen.podspec` to specify the latest version number.
* Update the version numbers in `Sources/SwiftGen/Info.plist` and `Sources/SwiftGenKit/Info.plist`
* Commit, tag and push these changes.

## Publish a new release

Use `rake release:new` to release to GitHub, CocoaPods and Homebrew.

_You'll need a file called `.apitoken` at the root of the directory containing your GitHub API Token_

This task will:

* run `release:check_versions`, which checks that all versions in podspecs and CHANGELOG match
* run `release:tests`, to run the unit tests
* run `release:github`, to create a ZIP with the precompiled binary and upload it to attach to a new GitHub release
* run `release:cocoapods`, to push `SwiftGen.podspec` on CocoaPods's trunk
* run `release:homebrew`, to push a new Homebrew release branch and prepare a Pull Request to submit it

_Note: If one of the command fails, you can restart a release to GitHub, CocoaPods and/or Homebrew individually using the various `rake release:*` tasks_