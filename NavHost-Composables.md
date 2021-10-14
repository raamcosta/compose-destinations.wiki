Compose Destinations has two "NavHost-like" Composables that you can use as a base for all your screens.
Usually, they'll be the top-most Composable (except your theme).

### Destinations.NavHost

It internally calls the Compose Navigation `NavHost` but it automatically adds all `@Destination` annotated Composables to the navigation graph. It uses all generated `Destination` objects to get the correct `navArguments`, `deepLinks`, `route` for each. When a destination gets navigated to, it calls the corresponding generated `Content` method which prepares the navigation arguments and calls your annotated Composable.
Most times, calling it is as simple as:

```kotlin
Destinations.NavHost()
```

If you need to get a hold of the `NavController`, you can use `Destinations.rememberNavController` and pass the result to `Destinations.NavHost`. 
This is a convenience method that will call `rememberAnimatedNavController` if you're using Accompanist Navigation-Animation and the normal `rememberNavController` if you are not.


### Destinations.Scaffold

[Compose Material](https://developer.android.com/jetpack/androidx/releases/compose-material) dependency is required to use this.
It is a wrapper to the Compose Material Version, but it will also call `Destinations.NavHost` in its builder block. 

```kotlin
Destinations.Scaffold(
    topBar = { destination ->
        MyTopBar(destination = destination)
    },
    bottomBar = { destination ->
        MyBottomBar(destination = destination)
    }
)
```

All Composable parameters will receive the current `Destination` which easily allows you to make TopBar, BottomBar, FloatingActionButton and DrawerContent depend on the current screen (as seen in the example).

If you have Accompanist Navigation-Animation and/or Accompanist Material, both `Destinations.Scaffold` and `Destinations.NavHost` will have some additional parameters. Read more about it at [Styles and Animations](https://github.com/raamcosta/compose-destinations/wiki/Styles-and-Animations) section.