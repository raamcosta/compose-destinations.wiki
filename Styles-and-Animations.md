Compose Destinations allows you to define different styles for your Composable screens. <br/> 
These "styles" describe the way the Composable enters and leaves the screen or how it is shown.

Each destination can have one of these styles:

- [Default](#default-style)
- [Dialog](#dialog-style)
- [BottomSheet](#bottomsheet-style)
- [Animated](#animated-style)

The way you can choose this is by passing the `style` argument to the `@Destination` annotation, example:

```kotlin
@Destination(style = DestinationStyle.Dialog::class)
@Composable
fun SomeScreen() { /*...*/ }
```
The class has to be a subclass of the `sealed interface DestinationStyle`.

### Default Style

As you probably have guessed, this is the style that's going to be applied to all Destinations that don't explicitly use another style.
This usually means that no animation and no other special style is used when navigating to it, but, if you're using Accompanist Navigation-Animation dependency, you will be able to change this default to actually have a custom animation.

### Dialog Style

This style will make your Composable be displayed as a dialog above the previous screen. <br/>
`DestinationStyle.Dialog` is also an interface with a `DialogProperties` field. This enables you to create specific configurations of Dialogs subclassing it with an `object`. Then you can pass that object's class to the style argument, for example:

```kotlin
object NonDismissableDialog : DestinationStyle.Dialog {
    override val properties = DialogProperties(
        dismissOnClickOutside = false,
        dismissOnBackPress = false,
    )
}
```

```kotlin
@Destination(style = NonDismissableDialog::class)
@Composable
fun SomeDialogScreen() { /*...*/ }
```

If you declare the style as `style = DestinationStyle.Dialog::class`, then the default `DialogProperties` will be used.

### BottomSheet Style

This style requires you to add [Accompanist Material](https://github.com/google/accompanist/tree/main/navigation-material) Dependency to your app's gradle file. There is a compile-time check that will throw an error if you don't.
There is currently no support to change parameters for each destination, so the `DestinationStyle.BottomSheet` is a simple object that you can't subclass. Here is how to apply it:

```kotlin
@Destination(style = DestinationStyle.BottomSheet::class)
@Composable
fun ColumnScope.SomeBottomSheetScreen() { /*...*/ }
```

Notice the `ColumnScope` receiver. This is optional if you're using the bottom sheet style and the reason is that the bottom sheet is internally placed inside a Column, so you can potentially do things that are only possible within that type of scope without needing another Column.

Just as if you were working with Accompanist Material directly, you will need to wrap your top-most Composable with a `ModalBottomSheetLayout`. 

```kotlin
val navController = rememberDestinationsNavController()

val bottomSheetNavigator = rememberBottomSheetNavigator()
navController.navigatorProvider += bottomSheetNavigator

ModalBottomSheetLayout(
    bottomSheetNavigator = bottomSheetNavigator,
    //other configuration for you bottom sheet screens, like:
    sheetShape = RoundedCornerShape(16.dp),
) {
    DestinationsNavHost(
        navController = navController,
        //...
    )
}
```

### Animated Style

The animated style enables you to define custom animations for your screen transitions. It requires the [Accompanist Navigation-Animation](https://github.com/google/accompanist/tree/main/navigation-animation) dependency. With this, you can then subclass the generated `AnimatedDestinationStyle` interface with an object class and define the enter and exit transitions with normal animation APIs.

```kotlin
@OptIn(ExperimentalAnimationApi::class)
object ProfileTransitions : AnimatedDestinationStyle {

    override fun AnimatedContentScope<String>.enterTransition(
    //...
```
<details>
  <summary>(expand to see the rest of ProfileTransitions.kt)</summary>

```kotlin
    //...
        initial: Destination?,
        target: Destination?
    ): EnterTransition? {

        return when (initial) {
            GreetingDestination ->
                slideInHorizontally(
                    initialOffsetX = { 1000 },
                    animationSpec = tween(700)
                )
            else -> null
        }
    }

    override fun AnimatedContentScope<String>.exitTransition(
        initial: Destination?,
        target: Destination?
    ): ExitTransition? {
        when (target) {
            GreetingDestination ->
                slideOutHorizontally(
                    targetOffsetX = { -1000 },
                    animationSpec = tween(700)
                )
            else -> null
        }
    }

    override fun AnimatedContentScope<String>.popEnterTransition(
        initial: Destination?,
        target: Destination?
    ): EnterTransition? {

        return when (initial) {
            GreetingDestination ->
                slideInHorizontally(
                    initialOffsetX = { -1000 },
                    animationSpec = tween(700)
                )
            else -> null
        }
    }

    override fun AnimatedContentScope<String>.popExitTransition(
        initial: Destination?,
        target: Destination?
    ): ExitTransition? {

        return when (target) {
            GreetingDestination ->
                slideOutHorizontally(
                    targetOffsetX = { 1000 },
                    animationSpec = tween(700)
                )
            else -> null
        }
    }
}
```
</details>

```kotlin
@Destination(style = ProfileTransitions::class)
@Composable
fun AnimatedVisibilityScope.ProfileScreen() { /*...*/ }
```

(The reason we have to generate `AnimatedDestinationStyle` is that we want to expose `Destination` which also needs to be generated to be sealed with the generated Destinations on your app's module.)

Notice the `AnimatedVisibilityScope` receiver. This scope is available to all "non dialog" and "non bottom sheet" Composables in the nav graph once you have the Accompanist Navigation-Animation dependency.
`DestinationsNavHost` will contain a new parameter to define the default animations. This will make it so that all destinations with no specified style, will actually enter and exit as defined in that parameter. 

```kotlin
DestinationsNavHost(
    // This is equivalent to the default when using Accompanist Navigation-Animation (that's why a pre-built instance is available)
    // but you can also create your instances of DefaultAnimationParams here. 
    defaultAnimationParams = DefaultAnimationParams.ACCOMPANIST_FADING,
)
```

Finally, if you're explicitly passing in the nav controller to `DestinationsNavHost`, then you might want to use `rememberDestinationsNavController()`. Under the hood, it calls the correct function between `rememberAnimatedNavController()` and `rememberNavController()` depending on the case. This way you don't need to worry about which one to use.