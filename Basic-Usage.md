The most basic usage involves just using the @Route `annotation`
```kotlin
@Route
@Composable
fun HomeScreen(viewModel: ViewModel) {
 // content
}
```
This will allow using `Routes.HomeScreen` this in your `NavHost`
```kotlin
NavHost(navController, startDestination = Routes.HomeScreen.route) {
  homeScreen {
    HomeScreen(hiltViewModel)
  }
}
```

## Passing Arguments
In case you have a screen that requires some data to be passed you can use the `args` property. After the build is complete, you will be able to use two things: Use `RouteAction` to navigate to that route in secure manner i.e by providing all necessary arguments and easily obtaining these arguments later on.

```kotlin
@Route(args = [RouteArg("id")]
@Composable
fun DetailsScreen(viewModel: ViewModel) {
 // obtains the arguments
 val args = LocalDetaislsScreenArgs.current
 // content
}
```
Alternatively, you can obtain these arguments in your `viewModel` using `savedStateHandle`
```
class ViewModel(savedStateHandle) {
 val args = DetailsScreenArgsFactory.fromSavedStateHandle(savedStateHandle)
}
```
And you can use `RouteActions` or `NavController` extensions to navigate to this screen
```kotlin
navController.navigate(RouteActions.toDetailsScreen(id = "my-custom-id")

// or

navController.navigateToDetailsScreen(id = "my-custom-id")
```