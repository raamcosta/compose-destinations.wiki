To navigate to a destination you need a `NavController` or a `DestinationsNavigator`. Both are valid arguments for an annotated Composable.
Then you can:

```kotlin
navigator.navigate(GreetingScreenDestination)
```

Or if the destination has navigation arguments:

```kotlin
//all arguments will be available in the withArgs function, including the default values
navigator.navigate(ProfileScreenDestination.withArgs(id = 1))
```

It is good practice to not depend directly on `NavController` on your Composeables. You can opt to use `DestinationsNavigator` instead, which is an interface wrapper of `NavController`. Making use of this dependency inversion principle allows you to easily pass an empty implementation (one is available already `EmptyDestinationsNavigator`) for previews or testing.

`DestinationsNavigator` interface contains the main methods used to navigate that you would use with `NavController`. That said, there are missing APIs, for example, navigating with URI. This seemed rare enough that we did not want to complicate `Destinations Navigator`, but, if you have a use case you consider "common" and there is no way to do it with `DestinationsNavigator`, please open an issue so we can consider adding it. In the meantime, you can always use `NavController`, so you are always covered.


#### Avoiding duplicate navigation

If you dig around official Compose Samples, you will see this pattern of checking the state of the current `NavBackStackEntry` and only navigating if it is `RESUMED`. By default, `DestinationsNavigator` will avoid duplicate navigation calls by using this same pattern under the hood. If for any reason, you do want to allow the user to navigate multiple times (adding the Composable to the stack multiple times), you can pass the appropriate boolean to the `navigate` call:

```kotlin
navigator.navigate(ProfileScreenDestination.withArgs(id = 1), onlyIfResumed = false)
```

### (Nested) Navigation Graphs

By default, all annotated Composables will belong to the "root" navigation graph. `Destinations` object contains the instance of this root `NavGraph`. Here is what this class looks like:

```kotlin
data class NavGraph(
    override val route: String,
    override val startDestination: Destination,
    override val destinations: Map<String, Destination>, // [route] -> Destination
    override val nestedNavGraphs: List<NavGraph> = emptyList()
): NavGraphSpec
```

You can access this instance and all its properties with `Destinations.NavGraphs.root`.

If you want some screens to be part of a different nested navigation graph, you can use the `navGraph` argument of `@Destination` annotation:

```kotlin
@Destination(
    navGraph = "settings",
    start = true
)
@Composable
fun SettingsScreen() { /*...*/ }
```
All annotated Composables with the same "navGraph" argument will then belong to this navigation graph. You can access its properties with `Destinations.NavGraphs.[yourNavGraphName]`. You can navigate to the graph itself with `destinationsNavigator.navigate(Destinations.NavGraphs.[yourNavGraphName])`. 

Each navigation graph needs one and only one start destination. A compile check is in place to enforce this. You can define that with the "start" argument (as seen in the above example).