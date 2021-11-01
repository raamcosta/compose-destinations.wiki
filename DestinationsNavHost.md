Compose Destinations has a "NavHost-like" Composable that you can use as a base for all your screens.

It internally calls the Compose Navigation `NavHost` but automatically adds all `@Destination` annotated Composables to the navigation graph. It uses all generated `Destination` objects to get the correct `navArguments`, `deepLinks`, and `route` for each. When a destination gets navigated to, it calls the corresponding generated `Content` method which prepares the navigation arguments and calls your annotated Composable.

Most times, using it is as simple as:

```kotlin
DestinationsNavHost()
```

However, you can opt to override some defaults:

- `modifier: Modifier` - modifier applied to this Composable. It affects the screen Composable.

- `startDestination: Destination`: used to override the start destination set by `@Destination` start parameter at runtime. If you have some condition upon which you want to start on some other screen, then pass it explicitly with this parameter.

- `dependenciesContainerBuilder: @Composable DependenciesContainerBuilder.(NavBackStackEntry) -> Unit`: this is a builder type lambda that lets you add specific dependencies to all or specific Destinations of your navigation graph. More about it on [Destination arguments](https://github.com/raamcosta/compose-destinations/wiki/Destination-arguments#non-navigation-parameters).

- `navController: NavHostController`: If you need to get a hold of the `NavController`, you can use `rememberDestinationsNavController` and pass the result to `DestinationsNavHost`. 
This is a convenience method that calls `rememberAnimatedNavController` if you're using Accompanist Navigation-Animation and the normal `rememberNavController` if you are not.

If you have Accompanist Navigation-Animation, `DestinationsNavHost` will have one additional parameter to control the default animations for all screen transitions. Read more about it at [Styles and Animations](https://github.com/raamcosta/compose-destinations/wiki/Styles-and-Animations) section.