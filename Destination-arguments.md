One of the best reasons to use Compose Destinations is how easily you can set up your navigation code. It removes the boilerplate code around normal Compose Navigation and uses type-safe constructs to pass arguments.

In Compose world (even if using vanilla Compose Navigation component) there are typically two types of parameters a screen composable can have:

- [Navigation arguments](#navigation-arguments)
- [Anything passed from NavGraphBuilder level](#non-navigation-parameters)

## Navigation arguments

To declare navigation arguments you can just add them to the Composable function:

```kotlin
@Destination
@Composable
fun ProfileScreen(
    id: Int // <- this will be a mandatory navigation argument!
)
```

Only arguments of type `String`, `Boolean`, `Int`, `Float`, `Long`, `Parcelable`, `Serializable` and `Enums` will be considered navigation arguments. <br/>
If some of the arguments are not mandatory, i.e they may not be sent when navigating to this screen, you can mark them as nullable or define default values for them.

> Note that only `String` navigation arguments can be nullable when using Compose Navigation (which we also use internally, so we inherit this limitation)
> `Parcelable`, `Serializable` and `Enums` can also be nullable since they use String type internally.

```kotlin
@Destination
@Composable
fun ProfileScreen(
    id: Int = -1, // <- optional navigation argument. If it is not sent by previous screen, -1 will be received here
    name: String? // <- optional navigation argument. It will be null if not sent by previous screen
)
```

Navigation arguments' default values must be resolvable from the generated `Destination` class, so you cannot use private values as default for navigation arguments. 

> We implemented the default value feature "by hand", there is nothing in KSP at the moment that has this out of the box. Unit tests were added to make sure this works as expected, but please report an issue if you find a use case where it doesn't meet what's described here.

### Navigation arguments class delegate

The above approach is simple and works great if you intend to use the navigation arguments inside the screen Composable. However, if you do not, for example, if you use a ViewModel for that screen and it is the one that will actually use the navigation arguments, it would be awkward to have to declare them in the Composable function.

So in these cases, you can declare a specific data class with the navigation arguments and set it in the annotation. This class needs to have a public constructor where the navigation arguments are defined.

> All the information above, regarding defining navigation arguments in the Composable itself, is also valid when defining the arguments this way. The difference is just that now we will get the arguments info from the constructor parameters and before we would get them from the Composable function parameters.

```kotlin
data class ProfileScreenNavArgs(
    val id: Long,
    val groupName: String?
)
```

Then in the `@Destination`:

```kotlin
@Destination(
    navArgsDelegate = ProfileScreenNavArgs::class
)
fun ProfileScreen() { /*...*/ }
```

Note that we can also still receive the arguments in the Composable too if we declare a parameter of the `navArgsDelegate` class, but you cannot define any other argument of navigation type (you should not need to anyway). A compile-time check is in place to make sure this is respected.

When using this feature, you'll notice that the generated Destination's `argsFrom` methods will will return the delegate navigation arguments class:

```kotlin
override fun argsFrom(navBackStackEntry: NavBackStackEntry): ProfileScreenNavArgs {
    //...
}

override fun argsFrom(savedStateHandle: SavedStateHandle): ProfileScreenNavArgs {
    //...
}
```

You can use the second one to get the arguments in the ViewModel from the `SavedStateHandle`.

## Non-navigation parameters

Besides things that the previous screen can pass to the next one, Composable destinations can also make use of certain components usually passed in from the NavHost call level (even when using vanilla Compose Navigation).
Compose Destinations supports some of these out of the box:

- `NavController` (or `NavHostController`) - If part of the Composable function parameters, Compose Destinations will pass in the `NavController` used in the `DestinationsNavHost`.

- `DestinationsNavigator` - This is an interface wrapper around `NavController` useful for inverting the dependency in the `NavController`. This enables your Composable to be testable and previewable since you can just pass an empty implementation (one is available out of the box `EmptyDestinationsNavigator`). Read more in the [navigation section](https://github.com/raamcosta/compose-destinations/wiki/Navigating)

- `NavBackStackEntry` - the back stack entry correspondent to the destination composable. You should avoid depending on this directly.

- `ResultBackNavigator` / `ResultRecipient` - needed for sending results back from a destination to the previous one. Read more [here](https://github.com/raamcosta/compose-destinations/wiki/Navigating#navigating-back-with-a-result)

Even though most screen Composables will only need their navigation arguments and some of the components mentioned above, if you have a scenario where you need to pass something else, you can manually call screen Composables.

The `DestinationsNavHost` call has a `manualComposableCallsBuilder` which can be used to manually call some `Destination` Composables:

```kotlin
// Just as an example of something you might want to send to some destinations
val scaffoldState = rememberScaffoldState()

DestinationsNavHost(
    navGraph = NavGraphs.root
) {
    composable(SomeScreenDestination) { //this: DestinationScope<SomeScreenDestination.NavArgs>
        SomeScreen(
            arg1 = navArgs.arg1, // navArgs is a lazily evaluated `SomeScreenDestination.NavArgs` instance, field of `DestinationScope`
            navigator = destinationsNavigator, // destinationsNavigator is a `DestinationsNavigator` (also lazily evaluated)
            backStackEntry = navBackStackEntry, // navBackStackEntry is a `DestinationScope` field
            scaffoldState = scaffoldState,
            resultBackNavigator = resultBackNavigator(), // needed if "SomeScreen" needs to send argument back to previous screen
            resultRecipient = resultRecipient(), // needed if "SomeScreen" needs to receive results from a forward screen
        )
    }
}
```

Notice you don't need to manually call all destinations. The `NavHost` will be filled with all destinations and nested navigation graphs of `NavGraphs.root`. This feature makes sure you have all control you need in some less common cases.
When some destination gets navigated to, if you are manually calling it here in the `DestinationsNavHost` then the library will call your composable function with the navigation arguments (if the destination has navigation arguments). If you are not, the library will call your annotated Composable instead.

If you're using animations, you might want to use `animatedComposable` or `bottomSheetComposable` if you need the `AnimatedVisibilityScope` or the `ColumnScope` receivers respectively. These scopes are given by the respective Accompanist library. If you don't need them, you can still use `composable` function like in the example above.