To integrate SwiftGen directly in an Xcode project, and make it generate the files every time you build your project, you can simply add a "Script Build Phase" to your Xcode projet.

## Adding SwiftGen as a Script Build Phase

You can read [Apple's dedicated documentation which explains how to add a Run Script Phase (with illustrations) here](https://developer.apple.com/library/ios/recipes/xcode_help-project_editor/Articles/AddingaRunScriptBuildPhase.html)

In short, it consists of these steps:

* Select the project in the Project Navigator on the left of your Xcode window
* Select your App Target in the list
* Go in the "Build Phases" tab
* Click on the "+" button on the upper left corner and choose "New Run Script Phase"

Then name the script phase anyway you like, and copy/paste your script, which might look like this:

```
if which swiftgen >/dev/null; then
  swiftgen storyboards "$(PROJECTDIR)" --output "$(PROJECTDIR)/Constants/Storyboards.swift"
  swiftgen images "$(PROJECTDIR)" --output "$(PROJECTDIR)/Constants/Images.swift"
else
  echo "SwiftGen not installed, download it from https://github.com/AliSoftware/SwiftGen"
fi
```

Of course that's just an example. Just put there the lines invoking swiftgen the same way you'd invoke it in your Terminal.
In this script only `swiftgen storyboards` and `swiftgen images` are invoked but you can obviously add others and adjust the parameters and flags of those invocations to fit your needs.