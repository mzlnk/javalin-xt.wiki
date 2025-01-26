javalin-xt provides support for defining endpoints in a declarative way using annotations as it can be done in e.g. Spring or Micronaut. It is only a declarative syntax sugar on top of native Javalin routing. Such defined endpoints are evaluated in compile time to create custom adapters which are used during endpoint registration. Therefore, there is no use of reflection in runtime.

## Defining an endpoint

To define an endpoint, create a component that implements a marker interface `io.mzlnk.javalin.xt.routing.Endpoint`:

```kotlin
class SampleEndpoint : Endpoint {

    // endpoint handlers here

}
```

The next step is to define method which will be a handler for given endpoint. The method must be annotated with one of available annotations representing HTTP methods:
- `@Get`
- `@Post`
- `@Put`
- `@Delete`
- `@Patch`

Example:
```kotlin
class SampleEndpoint : Endpoint {

    @Get
    fun handleGet() {
        // ...
    }

}
```

## Registering an endpoint

Once you created an endpoint component, you need to register it in your Javalin app via extension function `Javalin.register(endpoint: Endpoint)`:

```
val app = Javalin.create { config ->
    // ...
}

app.register(SampleEndpoint())
```

## Customizing an endpoint handler
javalin-xt provides plenty of additional annotations to customize endpoint handlers to e.g. retrieve additional information from HTTP request.

### Request path

In order to define an endpoint handler that is invoked on specific HTTP endpoint path, you can use `@Path` annotation where you can specify exact path for the endpoint handler.

```kotlin
@Get
@Path("/path1/path2")
fun handleGet() {
    // ...
}
```

Additionally, you can annotate whole Endpoint component with `@Path` annotation, so each defined endpoint handler inside will contain such a path as a suffix path.

```kotlin
@Path("/parent")
class SampleEndpoint : Endpoint {

    @Get
    @Path("/child1")
    fun handleGet() {
        // handle GET /parent/child1
    }
 
    @Post
    fun handlePost() {
        // handle POST /parent
    }

}
```

### Path variables

In order to inject path variable from incoming HTTP request, define in endpoint handler method additional `String` parameter annotated with `@PathVariable` annotation.

```kotlin
@Get
@Path("/users/{userId}")
fun handleGet(@PathVariable("userId") userId: String) {
    // ...
}
```

### Query parameter

In order to inject a query parameter from incoming HTTP request, define in endpoint handler method additional `String` parameter annotated with `@QueryParameter` annotation.

```kotlin
@Get
fun handleGet(@QueryParameter("param1") param1: String, @QueryParameter("param2") param2: String) {
    // ...
}
```

If you expect the query parameter to be missing in some cases, use nullable `String?` parameter type.

```kotlin
@Get
fun handleGet(@QueryParameter("param1") param1: String?) {
    // ...
}
```

### Header

In order to inject a header from incoming HTTP request, define in endpoint handler method additional `String` parameter annotated with `@Header` annotation.

```kotlin
@Get
fun handleGet(@Header("header1") header: String, @Header("header2") header2: String) {
    // ...
}
```

If you expect the header to be missing in some cases, use nullable `String?` parameter type.

```kotlin
@Get
fun handleGet(@Header("header1") header1: String?) {
    // ...
}
```

### Request body

In order to inject body from incoming HTTP request, define in endpoint handler method additional parameter annotated with `@Body` annotation with proper type. Currently, there is only `String` type supported which injects the body in string format.

```kotlin
@Post
fun handlePost(@Body body: String) {
    // ...
}
```

### Javalin HTTP context

There is also possiblity to inject original native Javalin `Context` into the endpoint handler in order to e.g. return a response body. To do so, just add `Context` method parameter.

```kotlin
@Get
fun handleGet(context: Context) {
    // ...
}
```
