# Migration Guides

This page will list and redirect you to the proper Migration Guides for major SwiftGen upgrades

## Migrating from SwiftGen 4.x to SwiftGen 5.0

All the migration guides for SwiftGen 5.0 are in the `Documentation/MigrationGuide.md` files of each repository.

| Migration Guide | Target Audience | Abstract |
|-----------------|-----------------|---------|
| [SwiftGen Main Migration Guide](https://github.com/SwiftGen/SwiftGen/blob/master/Documentation/MigrationGuide.md#swiftgen-50-migration-guide) | All users of SwiftGen | Changes in command line invocation and global changes overview |
| [templates 2.0 Migration Guide](https://github.com/SwiftGen/templates/blob/master/Documentation/MigrationGuide.md#templates-20-migration-guide) | Users of SwiftGen's bundled templates (`-t <name>` option) | Some templates have been renamed/removed/merged |
| [SwiftGenKit 2.0 Migration Guide](https://github.com/SwiftGen/SwiftGenKit/blob/master/Documentation/MigrationGuide.md#swiftgenkit-20-swiftgen-50) | Template writers | Changes in names of variables provided by SwiftGenKit to your templates |
| [StencilSwiftKit 2.0 Migration Guide](https://github.com/SwiftGen/StencilSwiftKit/blob/master/Documentation/MigrationGuide.md#stencilswiftkit-20-swiftgen-50) | Template writers | 2 small changes in Stencil filters |

## Migrating from SwiftGen 4.x to SwiftGen 4.2 — in preparation for 5.0

If you're still using SwiftGen 4.x, you should at least consider follow the [[Swift 4.2 Migration Guide|4.2-Migration-Guide]] to prepare your migration to SwiftGen 5.0 smoothly, by getting rid of deprecated variables in your contexts.