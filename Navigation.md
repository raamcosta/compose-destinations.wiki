One of the best reasons to use Compose Destinations is how easily you can set up your navigation code. It removes the boilerplate code around normal Compose Navigation and uses type-safe constructs to pass arguments.

This page's goal is to show all details around navigation.

### Defining navigation arguments

To declare navigation arguments you can just add them to the Composable function:

```kotlin
@Destination
@Composable
fun ProfileScreen(
    id: Int // <- this will be a navigation argument!
)
```

Only arguments of type `String`, `Boolean`, `Int`, `Float`, `Long` will be considered navigation arguments. <br/>
Besides these types, Compose Destinations is able to provide `NavController` (or `NavHostController`), `DestinationsNavigator`, `NavBackStackEntry` and `ScaffoldState` to your annotated Composables.

If some of the arguments are not mandatory, i.e they may not be sent when navigating to this screen, you can mark them as nullable or define default values for them.

```kotlin
@Destination
@Composable
fun ProfileScreen(
    id: Int = -1, // <- optional navigation argument. If it is not sent by previous screen, -1 will be received here
    name: String? // <- optional navigation argument. It will be null if not sent by previous screen
)
```

Navigation arguments' default values must be resolvable from the generated `Destination` class since the code written after the "`=`" will be copied into it as is. Unfortunately, KSP doesn't provide a way to get default values, but we do have ideas about possible more viable solutions since this is clearly not ideal.
For now, this means you won't be able to use a constant or a function call as the default value of a nav argument. However, if the parameter type is not a navigation argument type, then everything is valid since it won't be considered a navigation argument of the destination.
  For example:
```kotlin
@Destination(start = true)
@Composable
fun GreetingScreen(
    navigator: DestinationsNavigator,
    coroutineScope: CoroutineScope = rememberCoroutineScope() //valid because CoroutineScope is not a navigation argument type
)

@Destination
@Composable
fun UserScreen(
    navigator: DestinationsNavigator,
    id: Int = getDefaultUserId() //not valid because Int is a navigation argument type so we need to resolve the default value in the generated classes
)

//As a temporary workaround, you could define the argument as nullable
@Destination
@Composable
fun UserScreen(
  navigator: DestinationsNavigator,
  id: Int?
) {
  //then here do:
  val actualId = id ?: getDefaultUserId()
}
```

### Navigating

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

It is good practice to not depend directly on `NavController` on your Composeables. You can opt to use `DestinationsNavigator` instead, which is an interface wrapper of `NavController`. Making use of this dependency inversion principle allows you to easily pass an empty implementation (one is available already `EmptyDestinationsNavigator`) for previews or testing. <br/>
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