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
* `start` - If true (default is false), marks this destination as the start of its navigation graph. In this case, since this would belong to the "profile" navigation graph (as defined in the `navGraph`), when navigating to that nested navigation graph, this screen would be shown.
Each navigation graph needs one and only one start destination. A compile-time check is in place to ensure this.
* `navGraph` - By default it will be "root". All destinations that do not specify other with this argument, will belong to the "root" navigation graph. In the case of the example, the destination would belong to the "profile" navigation graph which will be nested in the "root" one. All other destinations with the same `navGraph` argument would also belong to it. You can read more about nested navigation graphs [here](https://github.com/raamcosta/compose-destinations/wiki/Navigation#nested-navigation-graphs).
* `navArgsDelegate` - a way to delegate the navigation arguments to some other data class. Read more [here](https://github.com/raamcosta/compose-destinations/wiki/Destination-arguments#navigation-arguments-class-delegate)
* `deepLinks` - define deep links to this destination. Read more [here](https://github.com/raamcosta/compose-destinations/wiki/Deep-Links)
* `style` - class that defines the style the destination is shown in. Read more [here](https://github.com/raamcosta/compose-destinations/wiki/Styles-and-Animations)

## Generated Destination object

TODO