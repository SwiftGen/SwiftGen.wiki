To integrate SwiftGen directly in an Xcode project, and make it generate the files every time you build your project, you can simply add a "Run Script Phase" to your Xcode projet.

## Adding SwiftGen as a Run Script Phase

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

### Fixing looping and/or cancelled build issues

When adding SwiftGen as a build phase in your project, sometimes builds can cancel because Xcode doesn't like source code changes happening mid-build. It can also cause issues with `IBDesignable` views triggering looping builds when opening storyboards.

If you are experiencing these issues, you can use the rather unknown feature of specifying which input files the script is using and if there are output files being modified by the script. This makes Xcode skip the build phase if the input files have remained unchanged since the last build. See the example below for how to set such a build phase up for string generation.

![String gen build phase with input/output files](https://cloud.githubusercontent.com/assets/1496135/11437451/229b07da-94ee-11e5-9c12-cd7521367804.png)