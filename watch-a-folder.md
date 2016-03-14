To use SwiftGen we recommend that you [[use a Script Build Phase|Integrate-SwiftGen-in-an-xcodeproj]] to make sure your generated files are always in sync with your sources.

But as an alternative, you might be interested in watching a specific directory instead, and invoke `swiftgen` when files in this watched directory change. That prevents you to have to trigger a build to make your constants up-to-date after adding new files or strings for example.

If you're interested in such a solution, we recommend to use [kicker](https://github.com/alloy/kicker) which is a very handy and fully-configurable tool to watch files and folders and automatically execute custom commands and recipes when files are added, removed or modified.