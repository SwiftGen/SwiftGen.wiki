# Instructions for releasing a new version to CocoaPods and Homebrew

## Update the version of SwiftGen

* Create a `release/*` branch (starting from `develop`)
* Make sure the `CHANGELOG` is up-to-date, remove empty sections and change the Develop title to the version number.
* Run `bundle exec rake changelog:links` to add links to the dependencies Changelogs.
* Update `SwiftGenKit.podspec` and `SwiftGen.podspec` to specify the latest version number.
* Update the version numbers in `Resources/SwiftGen-Info.plist` and `Resources/SwiftGenKit-Info.plist`
* Commit and push these changes.

## Pull Request

 - Create a PR to merge `release/*` into `master`
 - Review it (we could actually point the PR first to `develop`, review it, then change the target branch to `master` after that, but if you do so, make sure to re-trigger the CI after the target branch change)
 - Once it's all green and Danger is happy, merge the PR _without deleting the branch, indeed_
 - Publish the release (see below)

## Publish a new release

 - Run `git checkout master && git pull` on your mac to fetch the latest code merged by the release/* PR
 - run `bundle exec rake release:new` to do the release from what has just been merged on master

`rake release:new` will release to GitHub, CocoaPods and Homebrew.

_You'll need a file called `.apitoken` at the root of the directory containing your GitHub API Token_

This task will:

* run `release:check_versions`, which checks that all versions in podspecs and CHANGELOG match
* run `release:tests`, to run the unit tests
* run `release:github`, to create a ZIP with the precompiled binary and upload it to attach to a new GitHub release
* run `release:cocoapods`, to push `SwiftGen.podspec` on CocoaPods's trunk
* run `release:homebrew`, to push a new Homebrew release branch and prepare a Pull Request to submit it

_Note: If one of the command fails, you can restart a release to GitHub, CocoaPods and/or Homebrew individually using the various `rake release:*` tasks_

## Reset the CHANGELOG on develop

Once the release is done on GitHub + CocoaPods + Homebrew:

 - merge `release/*` into develop (then you can delete the `release/*` branch)
 - run `bundle exec rake changelog:reset` on `develop`
