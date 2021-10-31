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
    id: Int // <- this will be a navigation argument!
)
```

Only arguments of type `String`, `Boolean`, `Int`, `Float`, `Long` will be considered navigation arguments. <br/>
If some of the arguments are not mandatory, i.e they may not be sent when navigating to this screen, you can mark them as nullable or define default values for them.

> Note that only String navigation arguments can be nullable when using Compose Navigation (which we also use internally, so we inherit this limitation)

```kotlin
@Destination
@Composable
fun ProfileScreen(
    id: Int = -1, // <- optional navigation argument. If it is not sent by previous screen, -1 will be received here
    name: String? // <- optional navigation argument. It will be null if not sent by previous screen
)
```

Navigation arguments' default values must be resolvable from the generated `Destination` class, so you cannot use private symbols as default values for navigation arguments. 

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
fun ProfileScreen(
    navArgs: ProfileScreenNavArgs
) { /*...*/ }
```

Note that we can also still receive the arguments in the Composable declaring them via the delegate class, but you cannot define any other argument of navigation type (you should not need to anyway). A compile-time check is in place to make sure this is respected.

When using this feature, you'll notice that the generated Destination will have two additional methods:

```kotlin
fun argsFrom(navBackStackEntry: NavBackStackEntry): ProfileScreenNavArgs {
    //...
}

fun argsFrom(savedStateHandle: SavedStateHandle): ProfileScreenNavArgs {
    //...
}
```

You can use the second one to get the arguments in the ViewModel from the `SavedStateHandle`.

## Non-navigation parameters

Besides things that the previous screen can send to the next one, destination Composables can also make use of certain components usually
passed in from the NavHost call level (even when using vanilla Compose Navigation).
Compose Destinations supports some of these out of the box:

- NavController (or NavHostController) - If part of the Composable function parameters, Compose Destinations will pass in the `NavController` used in the `DestinationsNavHost`.

- DestinationsNavigator - This is an interface wrapper around `NavController` useful for inverting the dependency in the `NavController`. This enables your Composable to be previewable and testable since you can just pass an empty implementation (one use available out of the box `EmptyDestinationsNavigator`). Read more in the [navigation section](https://github.com/raamcosta/compose-destinations/wiki/Navigation)

- `NavBackStackEntry` - the back stack entry correspondent to the destination composable. You should avoid depending on this directly.

Besides these, you can also contribute to a dependency container that is made available to your screen Composables, via the `dependenciesContainerBuilder` parameter of the `DestinationsNavHost` call. This way, whatever your case is, you can be sure that you can pass everything you need down to your screen Composables.

In the sample app, we use this to pass an interface wrapper of `DrawerState` with two methods `open` and `close`. Like with `DestinationsNavigator`, using an interface keeps your Composable testable and previewable, but you can choose to use `ScaffoldState` or `DrawerState` directly. Here is how it works:

```kotlin
val drawerController = remember(scaffoldState) { DrawerControllerImpl(scaffoldState.drawerState) } //example of a component you want to pass down

DestinationsNavHost(
    //...
    dependenciesContainerBuilder = { navBackStackEntry ->
        // dependency that will be available to all compose destinations
        dependency<DrawerController>(drawerController)

        if (navBackStackEntry.navDestination is ProfileScreenDestination) {
            // dependency available in 'ProfileScreen' Destination
            val vm = hiltViewModel<ProfileScreenViewModel>()
            dependency(vm)
        }
    }
)
```

The `dependenciesContainerBuilder` lambda has a receiver `DependenciesContainerBuilder` which has the `dependency` method. You can call it to add an instance to the container that will be used by the destination correspondent to `navBackStackEntry`. 

> You can use `navDestination` extension property to get the `Destination` which the `NavBackStackEntry` corresponds to. 

Each dependency is linked with its class and that is the class that your Composable can depend on. The class type is reified in the dependency function, but you can explicitly choose one of its superclasses as we did in the above example for `DrawerController` (vs `DrawerControllerImpl`). So for example, with the above code, the `ProfileScreen` Composable can now be:

```kotlin
@Destination
@Composable
fun ProfileScreen(
    drawerController: DrawerController,
    viewModel: ProfileScreenViewModel
) { /*...*/ }
``` 

### Opinionated approach about ViewModels

As you might have noticed, we can even use this builder lambda to prepare a ViewModel for each destination, since the lambda is a `@Composable`. If you do that, it's good practice to have your ViewModel implement some sort of `UiEvents` and `UiState` interface.
This way we can replace the ViewModel code above with this:

```kotlin
        if (navBackStackEntry.navDestination is ProfileScreenDestination) {
            // dependency available in 'ProfileScreen' Destination
            val vm = hiltViewModel<ProfileScreenViewModel>()
            dependency<ProfileUiEvents>(vm)
            dependency<ProfileUiState>(vm)
        }
```

And then the `ProfileScreen` Composable can be:

```kotlin
@Destination
@Composable
fun ProfileScreen(
    uiState: ProfileUiState,
    uiEvents: ProfileUiEvents
) {
    Button(onClick = { uiEvents.onButtonCliked() } )
    //...
    Text(text = uiState.someTextState)
}
```

With normal Compose Navitation, you usually pass lambdas for each "ui event" and a specific class for the "ui state". In my opinion, this approach:

- Is less verbose at the Composable level. Even though it can be *slightly* more verbose at the ViewModel level, the verbosity is wellcome (see my last point). Besides, with this, you don't even need the typical boilerplate:

SomeViewModel.kt
```kotlin
private val _someState = MutableStateHolder("whatever")
val someState: ImmutableStateHolder = _someState
```
Since the UI will not be dealing with the ViewModel direcly, you can just:

```kotlin
override val someState: MutableStateHolder("whatever") // overriding 'someState' from UiState interface where it is declared in its immutable form
```

- Is less tied to any specific class (regarding the state class)
- Is just as testable and previewable
- There is a very clear contract in the ViewModel. You can open these interfaces where you can clearly see both events coming from the UI and the state going _to_ it.