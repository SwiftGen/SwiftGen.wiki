# Instructions for Homebrew update

## Update the version of SwiftGen

* Make sure the `CHANGELOG` is up-to-date
* Update `GenumKit.podspec` and `SwiftGen.podspec` to specify the latest version number
* Run `pod update` on the project so it updated the `GenumKit.framework`'s version with the one specified in the `GenumKit.podspec` file

Then the process to push a new version to Homebrew is detailed in [this page in Homebrew](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/How-To-Open-a-Homebrew-Pull-Request-(and-get-it-merged).md), but summary follows:

## Update Homebrew

* `git pull` the Homebrew repo in `/usr/local` to ensure we are up-to-date
* `git checkout -b swiftgen-x.y.z origin/master`

## Update the Formula

_See also [Homebrew's Formula Cookbook](https://github.com/Homebrew/homebrew/blob/master/share/doc/homebrew/Formula-Cookbook.md#test-the-formula)_

* Tag the SwiftGen repo with version `x.y.z`
* Run `curl -L https://github.com/AliSoftware/SwiftGen/archive/x.y.z.tar.gz | shasum -a 256` to get the SHA256 checksum
* `HOMEBREW_EDITOR=subl brew edit swiftgen`
* Update `url` and `sha256` entries in `/usr/local/Library/Formula/swiftgen.rb`

## Check the installation

* `brew audit --strict swiftgen`
* `brew install --debug --verbose swiftgen`
* `brew test swiftgen`

## Push

* `git add …/swiftgen.rb`
* `git commit -m "swiftgen x.y.z"`
* `git push -u AliSoftware swiftgen-x.y.z`
* [Open a PR](https://github.com/AliSoftware/homebrew)