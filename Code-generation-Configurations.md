## Generated files package name

If you want the generated files to be placed in a specific package name, you can configure it like this:

```kotlin
ksp {
    arg("compose-destinations.codeGenPackageName", "your.preferred.packagename")
}
```

## Disabling NavGraphs generation

You can disable the `NavGraphs` generated object like this:

```kotlin
ksp {
    arg("compose-destinations.generateNavGraphs", "false")
}
```

This will make `start` and `navGraph` parameters of the `@Destination` annotation ignored in the code generating process since these are hints only used in the generating of the `NavGraphs` object. KSP task will log some warnings about this.
If you do this, you will have more control over the navigation graphs of your app. Read more about when you might want to do this [here](https://github.com/raamcosta/compose-destinations/wiki/Defining-your-navigation-graphs#manually-defining-navigation-graphs).