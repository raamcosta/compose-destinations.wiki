🚧 (being updated to new version of the library)

Welcome to our wikis. Here you can find complete information and examples of how to use the library in the best way for your case.

If you feel that some area is not explicit enough or if you find a bug, please open an issue.

- [Destinations](https://github.com/raamcosta/compose-destinations/wiki/Defining-Destinations)
	- annotation (route, start, briefly others)
	- Generated Destination object
	- Sealed Destination
	- NavBackStackEntry to Destination extension function

- [DestinationsNavHost](https://github.com/raamcosta/compose-destinations/wiki/DestinationsNavHost)
	- navGraph
	- start destination
	- rememberDestinationsNavController

- [Destination arguments](https://github.com/raamcosta/compose-destinations/wiki/Destination-arguments)
	- Nav arg types
		- delegate
		- argsFrom NavBackStackEntry
		- argsFrom SavedStateHandle
	- NavController
	- NavBackStackEntry
	- DestinationsNavigator
	- DependenciesContainerBuilder

- [Navigating](https://github.com/raamcosta/compose-destinations/wiki/Navigation)
	- invoke safe route builder
	- DestinationsNavigator vs NavController (navigateTo extension)

- [NavGraphs](https://github.com/raamcosta/compose-destinations/wiki/Navigation#nested-navigation-graphs)
	- Object with all of them
	- Root
	- Nested

- [Styles & Animations](https://github.com/raamcosta/compose-destinations/wiki/Styles-and-Animations)
	- BottomSheet for specific destination
		- Required Accompanist Material
		- Required modal layout at top level
		- ColumnScope receiver
	- Navigation animations
		- Required Accompanist Navigation-Animation
		- Custom animation per destination
		- AnimatedVisibilityScope receiver
		- Default animations
	- Dialog for specific destination

- [Deep Links](https://github.com/raamcosta/compose-destinations/wiki/Deep-Links)

- Future work