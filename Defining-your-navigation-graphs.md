# 🚧 

## Nested Navigation Graphs

By default, all annotated Composables will belong to the "root" navigation graph. `NavGraphs` object contains the instance of this root `NavGraph`. Here is what this class looks like:

```kotlin
data class NavGraph(
    override val route: String,
    override val startDestination: Destination,
    override val destinations: Map<String, Destination>, // [route] -> Destination
    override val nestedNavGraphs: List<NavGraph> = emptyList()
): NavGraphSpec
```

You can access this instance and all its properties with `NavGraphs.root`.

If you want some screens to be part of a different nested navigation graph, you can use the `navGraph` argument of `@Destination` annotation:

```kotlin
@Destination(
    navGraph = "settings",
    start = true
)
@Composable
fun SettingsScreen() { /*...*/ }
```
All annotated Composables with the same "navGraph" argument will then belong to this navigation graph. You can access its properties with `NavGraphs.[yourNavGraphName]`. You can navigate to the graph itself with `destinationsNavigator.navigate(NavGraphs.[yourNavGraphName])`. 

Each navigation graph needs one and only one start destination. A compile check is in place to enforce this. You can define that with the "start" argument (as seen in the above example).