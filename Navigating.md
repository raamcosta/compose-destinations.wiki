To navigate to a destination you need a `NavController` or a `DestinationsNavigator`. Both are valid arguments for annotated Composables and will be provided by the library at runtime.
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

//OR

navController.navigateTo(ProfileScreenDestination(id = 1))
```

**Note** that `DestinationsNavigator` is meant only for navigating from one screen to another. If you need some kind of "top-level" navigation (example: Bottom navigation bar, App drawer, etc) you should use the same `NavController` instance you pass to `DestinationsNavHost`.

#### Reason for DestinationsNavigator vs NavController
It is good practice to not depend directly on `NavController` on your Composeables. You can opt to use `DestinationsNavigator` instead, which is an interface wrapper of `NavController`. Making use of this dependency inversion principle allows you to easily pass an empty implementation (one is available already `EmptyDestinationsNavigator`) for previews or testing.

> `DestinationsNavigator` interface contains the main methods used to navigate that you would use with `NavController`. That said, there are missing APIs, for example, navigating with URI. This seemed rare enough that we did not want to complicate `Destinations Navigator`, but, if you have a use case you consider "common" and there is no way to do it with `DestinationsNavigator`, please open an issue so we can consider adding it. In the meantime, you can always fallback to `NavController`, so you are always covered.


#### Avoiding duplicate navigation

If you dig around official Compose Samples, you will see this pattern of checking the state of the current `NavBackStackEntry` and only navigating if it is `RESUMED`. `DestinationsNavigator` can avoid duplicate navigation calls by using this same pattern under the hood if you simply pass `onlyIfResumed = true` to the navigate call like this:

```kotlin
navigator.navigate(ProfileScreenDestination(id = 1), onlyIfResumed = true)
```

### Navigating back with a result

Since version `1.2.0-beta`, you can send results back in a type-safe and simple way.
Let's see how:

1. Add a `ResultBackNavigator` parameter to the screen that will send results back:

```kotlin
@Destination(style = AppDialog::class)
@Composable
fun GoToProfileConfirmation(
    resultNavigator: ResultBackNavigator<Boolean>
) { //...
```

> Notice:
> - `ResultBackNavigator` has a type argument that is corresponding to the type of result you want to send back.
> - The above example is a Dialog. Modal destinations (dialogs, bottom sheet) are good examples of screens that want to send a result to precious screens.

2. When the screen is done, call `navigateBack` function passing in the result:

```kotlin
resultNavigator.navigateBack(result = true)
```

This will finish the current screen (same as calling `navigateUp` on normal navigator) and pass `true` to the previous screen.

3. Get a result back from such a Destination:

```kotlin
@Composable
fun GreetingScreen(
    navigator: DestinationsNavigator,
    resultRecipient: ResultRecipient<GoToProfileConfirmationDestination, Boolean>
) {
    resultRecipient.onResult { confirmed ->
        // Do whatever with the result received!
        // Think of it like a button click, usually you want to call
        // a view model method here or navigate somewhere
    }

    // Navigate normally to the other screen, example:

    Button(
        onClick = {
            navigator.navigate(GoToProfileConfirmationDestination)
        }
    ) { //...
}
```

Notice the type arguments of `ResultRecipient`. The first is the `Destination` that is going to send results to the recipient and the second is the type of result the recipient is expected. </br>
The `onResult` listener will be called every time the `GoToProfileConfirmation` (in this case) calls `navigateBack` on its `ResultBackNavigator` and receives the result sent through that call.

**Limitations enforced at compile time:**

1. Screens can have at most one `ResultBackNavigator` argument.
2. Screens can have at most one `ResultRecipient` per `Destination` type. This means you can have multiple recipients only if they are related to different Destinations.
3. Result type must be one of String, Boolean, Float, Int, Long, Serializable, or Parcelable. They can be nullable but in the case of Serializables and Parcelables, they cannot contain type arguments.
4. For every `ResultRecipient` of a result type `R`, the corresponding destination must also have a `ResultBackNavigator` of that same `R` type.
