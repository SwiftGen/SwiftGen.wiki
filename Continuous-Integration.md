SwiftGen can be used in continous integration, for example to check that the generated files are kept up-to-date by the developers. 

Here is an example workflow using the *images* features of SwiftGen:

* The developer adds or removes an image from *Images.xcassets*
* The developer runs
  `swiftgen images Images.xcassets --output ImageCatalog.swift`
* The developer commits his changes and pushes them to the remote server
* The continuous integration tool runs the same `swiftgen` command. If the generated file changed, it means the developer forgot to update it after changing the *Images.xcassets* file: **return a failure**

With a sample CircleCI configuration:

```yaml
dependencies:
  pre:
    - brew update
    - brew install swiftgen
test:
  override:
    - check_generated_files.sh
```
    
Where *check_generated_files.sh* is:

```bash
#!/bin/sh

swiftgen images Images.xcassets --output ImageCatalog.swift
changes=$(git status --porcelain DerivedSources/ImageCatalog.swift | wc -l)
exit $changes
```

The file will run `swiftgen`, check if the file changed and exit with an error code if the file changed.
