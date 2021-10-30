Compose Destinations has a "NavHost-like" Composable that you can use as a base for all your screens.

It internally calls the Compose Navigation `NavHost` but automatically adds all `@Destination` annotated Composables to the navigation graph. It uses all generated `Destination` objects to get the correct `navArguments`, `deepLinks`, and `route` for each. When a destination gets navigated to, it calls the corresponding generated `Content` method which prepares the navigation arguments and calls your annotated Composable.
Most times, using it is as simple as:

```kotlin
DestinationsNavHost()
```

If you need to get a hold of the `NavController`, you can use `rememberDestinationsNavController` and pass the result to `DestinationsNavHost`. 
This is a convenience method that calls `rememberAnimatedNavController` if you're using Accompanist Navigation-Animation and the normal `rememberNavController` if you are not.

If you have Accompanist Navigation-Animation, `DestinationsNavHost` will have one additional parameter to control the default animations for all screen transitions. Read more about it at [Styles and Animations](https://github.com/raamcosta/compose-destinations/wiki/Styles-and-Animations) section.