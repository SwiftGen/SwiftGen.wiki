## Deprecated context variables in SwiftGen 4.2 ##

The following Stencil context variables have been renamed or replaced in SwiftGen 4.2.
They will no longer be available after the next major release of SwiftGen 5.0.

**If you wrote custom templates for SwiftGen, we advise you to migrate your template to use to these new context variables** instead of the old one so that they'll continue to work in 4.2 but also in the upcoming 5.0.

### Colors ###

- `enumName`: replaced by `param.enumName`, and the template is now responsible for providing a default value.
- `rgb` and `rgba` (for each color): can be composed from the other components.

### Fonts ###

- `enumName`: replaced by `param.enumName`, and the template is now responsible for providing a default value.
- `fontName` (for each font): has been replaced by the `name` property.

### Images ###

- `enumName`: replaced by `param.enumName`, and the template is now responsible for providing a default value.
- `images`: replaced by `catalogs`, which is an array of structures for each asset catalog instead of a plain array of images.

### Storyboards ###

- `extraImports`: replaced by `modules`.
- `isBaseViewController` (for each scene): removed. You can replace it with a test for `baseType == "ViewController"`.
- `sceneEnumName`: replaced by `param.sceneEnumName`, and the template is now responsible for providing a default value.
- `segueEnumName`: replaced by `param.segueEnumName`, and the template is now responsible for providing a default value.

### Strings ###

- `enumName`: replaced by `param.enumName`, and the template is now responsible for providing a default value.
- `strings` and `structuredStrings`: replaced by `tables` array, where each table has a structured `strings` property.
- `tableName`: replaced by `tables` array, where each table has a `name` property.
- for each `string`:
	- `params` structure with the `names`, `typednames`, `types`, `count` and `declarations` arrays: removed.
	- These have been replaced by `types` which is an array of types. The previous variables
 can now be reconstructed using template tags now that Stencil has become more powerful.