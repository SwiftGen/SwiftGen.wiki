## Deprecated context variables in SwiftGen 4.2 ##

The following Stencil context variables have been renamed or replaced in SwiftGen 4.2.
They will no longer be available after the next major release of SwiftGen 5.0.

**If you wrote custom templates for SwiftGen, we advise you to migrate your template to use to these new context variables** instead of the old one so that they'll continue to work in 4.2 but also in the upcoming 5.0.

### Colors ###

- `enumName`: replaced by `param.enumName`, and the template is now responsible for providing a default value.

### Fonts ###

- `enumName`: replaced by `param.enumName`, and the template is now responsible for providing a default value.

### Images ###

- `enumName`: replaced by `param.enumName`, and the template is now responsible for providing a default value.
- `images`: replaced by `catalogs`, which is an array of structures for each asset catalog instead of a plain array of images.

### Storyboards ###

- `extraImports`: replaced by `modules`.
- `sceneEnumName`: replaced by `param.sceneEnumName`, and the template is now responsible for providing a default value.
- `segueEnumName`: replaced by `param.segueEnumName`, and the template is now responsible for providing a default value.
- `isBaseViewController`: removed. You can replace it with a test for `baseType == "ViewController"`.

### Strings ###

- `enumName`: replaced by `param.enumName`, and the template is now responsible for providing a default value.
- `strings` and `structuredStrings`: `structuredStrings` will be renamed to `strings`.
- for each `string`:
	- `params` will become a simple array with just the types of each parameter (what used to be `params.types`).
	- The other parameter arrays will disappear: `names`, `typednames`, `count`, `declarations` — they now can be reconstructed using template tags now that Stencil has become more powerful.
	- **Note:** The `params` replacement will only be available starting from SwiftGen 5.0. We recommend that, for now, you update your templates to only use the `params.types` variable, and later simply rename it to `params`.