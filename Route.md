`@Route` annotation is the core element of the Safe Routes. It allows you to describe your destination and then use generated code to make navigation code easier and safer and without boilerplate code. `@Route` annotation supports the following properties

## `name`
`name` represents the name of your route which will be used in the generated code. This value is optional and by default the name of your composable function will be used

### Usage
```kotlin
@Route
@Composable
fun HomeScreen() {
}
```

## Arguments
Using the `args` property you can specify what arguments your composable route should take. It is done using @RouteArg annotations

## `deepLinks`
If your route should support deep-link
