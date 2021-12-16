To navigate to a destination you need a `NavController` or a `DestinationsNavigator`. Both are valid arguments for an annotated Composable.
Then you can:

```kotlin
navigator.navigate(GreetingScreenDestination)

// OR using NavController.navigateTo extension function

navController.navigateTo(GreetingScreenDestination)
```

Or if the destination has navigation arguments:

```kotlin
//all arguments will be available in the invoke function, including the default values
navigator.navigate(ProfileScreenDestination(id = 1))
```

It is good practice to not depend directly on `NavController` on your Composeables. You can opt to use `DestinationsNavigator` instead, which is an interface wrapper of `NavController`. Making use of this dependency inversion principle allows you to easily pass an empty implementation (one is available already `EmptyDestinationsNavigator`) for previews or testing.

> `DestinationsNavigator` interface contains the main methods used to navigate that you would use with `NavController`. That said, there are missing APIs, for example, navigating with URI. This seemed rare enough that we did not want to complicate `Destinations Navigator`, but, if you have a use case you consider "common" and there is no way to do it with `DestinationsNavigator`, please open an issue so we can consider adding it. In the meantime, you can always use `NavController`, so you are always covered.


**Avoiding duplicate navigation**

If you dig around official Compose Samples, you will see this pattern of checking the state of the current `NavBackStackEntry` and only navigating if it is `RESUMED`. By default, `DestinationsNavigator` will avoid duplicate navigation calls by using this same pattern under the hood. If for any reason, you do want to allow the user to navigate multiple times (adding the Composable to the stack multiple times), you can pass the appropriate boolean to the `navigate` call:

```kotlin
navigator.navigate(ProfileScreenDestination(id = 1), onlyIfResumed = false)
```