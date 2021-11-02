The first step when using Compose Destinations is to mark the Composables you want to navigate to as "Destinations".
This will trigger the annotation processor to generate a `Destination` object with all needed information to include the Composable in the navigation graph.

## Destination annotation

To mark a Composable as a destination, you can use the `@Destination` annotation:

```kotlin
@Destination
@Composable
fun WelcomeScreen() {
    //...
}
```

As is, this will create an entry in the navigation graph with no navigation arguments (check how you declare those [here](https://github.com/raamcosta/compose-destinations/wiki/Destination-arguments#navigation-arguments)), with route "welcome_screen".

There are a lot of ways to configure this destination.
Lets start with an example where all those are used:

```kotlin
@Destination(
    route = "profile/main",
    start = true,
    navGraph = "profile",
    navArgsDelegate = ProfileScreenNavArgs::class,
    deepLinks = [DeepLink(uriPattern = "https://destinationssample.com/$FULL_ROUTE_PLACEHOLDER")],
    style = ProfileScreenTransitions::class
)
@Composable
fun ProfileScreen() {
    //...
}
```

* `route` - This is a way to override the default route for this destination (which would be "profile_screen" in this case)
* `start` - If true (default is false), marks this destination as the start of its navigation graph. In this case, since this would belong to the "profile" navigation graph (as defined in the `navGraph`) when navigating to that nested navigation graph, this screen would be shown.
Each navigation graph needs one and only one start destination. A compile-time check is in place to ensure this.
* `navGraph` - By default it will be "root". All destinations that do not specify other with this argument, will belong to the "root" navigation graph. In the case of the example, the destination would belong to the "profile" navigation graph which will be nested in the "root" one. All other destinations with the same `navGraph` argument would also belong to it. You can read more about nested navigation graphs [here](https://github.com/raamcosta/compose-destinations/wiki/Navigation#nested-navigation-graphs).
* `navArgsDelegate` - a way to delegate the navigation arguments to some other data class. Read more [here](https://github.com/raamcosta/compose-destinations/wiki/Destination-arguments#navigation-arguments-class-delegate)
* `deepLinks` - define deep links to this destination. Read more [here](https://github.com/raamcosta/compose-destinations/wiki/Deep-Links)
* `style` - class that defines the style the destination is shown in. Read more [here](https://github.com/raamcosta/compose-destinations/wiki/Styles-and-Animations)

## Generated Destination object

Each annotated Composable will generate a `Destination` object. These objects will automatically be used when `DestinationsNavHost` is called.
Here is an example:

```kotlin
@OptIn(ExperimentalAnimationApi::class)
object ProfileScreenDestination : Destination {
         
    operator fun invoke(
        id: Long = DEFAULT_ID,
        groupName: String? = DEFAULT_GROUP,
    ): Routed {
        var route = route
        if (groupName != null) {
            route = route.replace("{groupName}", groupName)
        }
        
        return object : Routed {
            override val route = route
                .replace("{id}", id.toString())

        }
    }
    
    override val route = "profile_screen?id={id}?groupName={groupName}"
    
    override val arguments get() = listOf(
        navArgument("id") {
            type = NavType.LongType
            defaultValue = DEFAULT_ID
        },
        navArgument("groupName") {
            type = NavType.StringType
            nullable = true
            defaultValue = DEFAULT_GROUP
        }
    )

    override val deepLinks get() = listOf(
        navDeepLink {
            uriPattern = "https://destinationssample.com/profile_screen?id={id}?groupName={groupName}"
        }
    )

    override val style = ProfileTransitions

    @Composable
    override fun Content(
        navController: NavHostController,
        navBackStackEntry: NavBackStackEntry,
        dependenciesContainerBuilder: @Composable DependenciesContainerBuilder.() -> Unit
    ) {
        val container = DestinationDependenciesContainer().apply { dependenciesContainerBuilder() }
        val animatedVisibilityScope = container.get<AnimatedVisibilityScope>()
        animatedVisibilityScope.ProfileScreen(
            uiState = container.get<ProfileUiState>(), 
            uiEvents = container.get<ProfileUiEvents>()
        )
    }
                    
    fun argsFrom(navBackStackEntry: NavBackStackEntry): ProfileScreenNavArgs {
        return ProfileScreenNavArgs(
            id = navBackStackEntry.arguments?.getLong("id") ?: DEFAULT_ID,
            groupName = navBackStackEntry.arguments?.getString("groupName") ?: DEFAULT_GROUP,
        )
    }
                
    fun argsFrom(savedStateHandle: SavedStateHandle): ProfileScreenNavArgs {
        return ProfileScreenNavArgs(
            id = savedStateHandle.get<Long>("id") ?: DEFAULT_ID,
            groupName = savedStateHandle.get<String>("groupName") ?: DEFAULT_GROUP,
        )
    }
}
```

You can invoke these `Destinations` to create a valid `Routed` object you can then pass to the navigators. Read more about navigation [here](https://github.com/raamcosta/compose-destinations/wiki/Navigation).
Another reason to interact with `Destinations` is when using the `argsFrom` methods. These are only generated if `navArgsDelegate` is set in the annotation. Read about it [here](https://github.com/raamcosta/compose-destinations/wiki/Destination-arguments#navigation-arguments-class-delegate)

The other methods from `Destination` interface are needed to build the navigation graph when calling `DestinationsNavHost`, but usually, there are no reasons to call them in your code.

You can get the `Destination` correspondent to a certain `NavBackStackEntry` with the `navDestination` extension property.

Besides, `Destination` is a sealed interface, which possibilities for your logic to make sure is applied to all subclasses.
A nice use is to make some extension functions/properties, like this:

```kotlin
@get:StringRes
val Destination.title
    get(): Int {
        return when (this) {
            GreetingScreenDestination -> R.string.greeting_screen
            ProfileScreenDestination -> R.string.profile_screen
            SettingsDestination -> R.string.settings_screen
            FeedDestination -> R.string.feed_screen
            ThemeSettingsDestination -> R.string.theme_settings_screen
        }
    }
```