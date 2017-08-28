To integrate SwiftGen directly in an Xcode project, and make it generate the files every time you build your project, you can simply add a "Run Script Phase" to your Xcode project.

## Adding SwiftGen as a Run Script Phase

You can read [Apple's dedicated documentation which explains how to add a Run Script Phase (with illustrations) here](https://developer.apple.com/library/ios/recipes/xcode_help-project_editor/Articles/AddingaRunScriptBuildPhase.html)

In short, it consists of these steps:

* Select the project in the Project Navigator on the left of your Xcode window
* Select your App Target in the list
* Go in the "Build Phases" tab
* Click on the "+" button on the upper left corner and choose "New Run Script Phase"

Then name the script phase anyway you like, and copy/paste your script, which might look like this:

```sh
if which swiftgen >/dev/null; then
  swiftgen storyboards -t swift3 "$PROJECT_DIR" --output "$PROJECT_DIR/Constants/Storyboards.swift"
  swiftgen xcassets -t swift3 "$PROJECT_DIR/Assets.xcassets" --output "$PROJECT_DIR/Constants/Images.swift"
else
  echo "warning: SwiftGen not installed, download it from https://github.com/SwiftGen/SwiftGen"
fi
```

Of course that's just an example. Just put there the lines invoking swiftgen the same way you'd invoke it in your Terminal.
In this script only `swiftgen storyboards` and `swiftgen xcassets` are invoked but you can obviously add others and adjust the parameters and flags of those invocations to fit your needs.

### Fixing looping and/or cancelled build issues due to `IBDesignable`

When adding SwiftGen as a build phase in your project, sometimes builds can cancel because Xcode doesn't like source code changes happening mid-build. It can also cause issues with `IBDesignable` views triggering looping builds when opening storyboards.

To avoid this, be sure to use `--output` to specify the output file to write (instead of a `> output-file.swift` redirection for example), as this option doesn't re-write the file to disk if the content is not modified.

Typically don't use:
```sh
swiftgen storyboards "$PROJECT_DIR" > "$PROJECT_DIR/Constants/Storyboards.swift"
```

But use:
```sh
swiftgen storyboards "$PROJECT_DIR" --output "$PROJECT_DIR/Constants/Storyboards.swift"
```