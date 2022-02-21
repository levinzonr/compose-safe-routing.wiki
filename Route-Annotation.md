`@Route` annotation is the core element of the Safe Routes. It allows you to describe your destination and then use generated code to make navigation code easier and safer and without boilerplate code. `@Route` annotation supports the following properties

- `name` represents the name of your route which will be used in the generated code. This value is optional and by default, the name of your composable function will be used
- `args` - this property you can specify what arguments your composable route should take. It is done using @RouteArg annotations
- `deepLinks` - allows you to specify the deeplinks using `RouteDeeplink` annotation
- `transition` - this property allows you to specify the transition when navigating in and out of this `composable` 
