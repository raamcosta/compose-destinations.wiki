Deep links to screen Composables are supported with Compose Destinations.

You can define deep links to a destination like this:

```kotlin
@Destination(
  route = "user",
  deepLinks = [
    DeepLink(
      uriPattern = "https://myapp.com/user/{id}"
    )
  ]
)
@Composable
fun UserScreen(
  navigator: DestinationsNavigator,
  id: Int
)
```

You can also use the placeholder suffix `FULL_ROUTE_PLACEHOLDER` in your `uriPattern`. In the code generation process, it will be replaced with the full route of the destination which contains all the destination arguments. So, for example, this would result in the same `uriPattern` as the above example:

```kotlin
@Destination(
  route = "user",
  deepLinks = [
    DeepLink(
      uriPattern = "https://myapp.com/$FULL_ROUTE_PLACEHOLDER"
    )
  ]
)
@Composable
fun UserScreen(
  navigator: DestinationsNavigator,
  id: Int
)
```

Besides `uriPattern`, `DeepLink` class has other ways of defining it like `action` and `mimetype`. You can read more in [official documentation](https://developer.android.com/jetpack/compose/navigation#deeplinks).

Note that your screens with deep links cannot declare mandatory Parcelable/Serializable navigation arguments, since there wouldn't be a way to pass them from outside the app. There is a compile-time check for this.
