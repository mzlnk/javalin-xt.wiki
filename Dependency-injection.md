**javalin-xt** provides a simple and lightweight dependency injection (DI) framework that allows you to define modules and
singletons and access them from the DI context.

## General concepts

### No reflection

Dependency injection provided by javalin-xt does not use reflection to inject components. Instead, it scans all the 
necessary classes for annotations and generates the necessary code at compile time via annotation processing. Therefore,
during application startup, javalin-xt loads the generated classes using Service Provider Interface (SPI) mechanism that
is way faster than scanning classes using reflection.

### Enforced framework separation

javalin-xt DI by default enforces separation between business logic and framework code via the use of modules.
Therefore, it is e.g. not possible to define components by using `@Singleton` annotation on the component class itself.

---

## Defining modules and singletons

To add a component to the DI context, you need to define a separate class with no-args constructor and annotate it with
`@Module`. Then inside the class you can define singleton definitions via methods annotated with `@Singleton`:

```kotlin
package com.example

import io.javalin.xt.context.Module
import io.javalin.xt.context.Singleton

class ComponentA
class ComponentB(val componentA: ComponentA)

@Module
class SampleModule {

    @Singleton
    fun componentA(): ComponentA = ComponentA()

    @Singleton
    fun componentB(componentA: ComponentA): ComponentB = ComponentB(componentA)

}
```

## Accessing DI context

Once you have defined your modules and singletons, you can access them via regular Javalin `app` instance using
dedicated extension field `context`. It holds all information about DI context and provides several method to manage singletons:

| Method | Description |
|--------|-------------|
| `fun size(): Int` | Returns number of singletons registered in the context | 
| `fun <T : Any> findInstance(type: Class<T>): T?` | Returns an instance of the specified type from the context or null if not found |
| `fun <T : Any> findInstance(type: TypeReference<T>): T?` | Returns an instance of the specified type from the context or null if not found |
| `fun <T : Any> getInstance(type: Class<T>): T` | Returns an instance of the specified type from the context or throw exception if not found |
| `fun <T : Any> getInstance(type: TypeReference<T>): T` | Returns an instance of the specified type from the context or throw exception if not found |

**Example:**

```kotlin
fun main(args: Array<String>) {
    val app = Javalin.create { config ->
            config.enableIoC()
        }
        
    app.start(8080)

    val componentA = app.context.getInstance(ComponentA::class.java)
    val componentB = app.context.getInstance(ComponentB::class.java)
}
```

**Note:**

The `app` instance is still a regular Javalin instance, so you can use it as you would normally do (e.g. defining
routes, handlers etc.). The only difference is that now you can also access your components from DI context.

## Supported injections

### Injecting plain components

javalin-xt DI provides support for injecting plain components (without generic types) by:

- given type
- super type
- interface implemented by the given component

It applied to both dependency injection and accessing components from the DI context using JavalinContext `app.context`

**Examples:**

Using dependency injection:

```kotlin
interface TypeA
open class ComponentA : TypeA
class ComponentA1 : ComponentA()

@Module
class SampleModule {

    @Singleton
    fun componentA1(): ComponentA1 = ComponentA1()

    // Injecting component A1 as defined by given type
    @Singleton
    fun componentB(componentA1: ComponentA1): ComponentB { 
        // ...
    }

    // Injecting component A1 as defined by super type
    @Singleton
    fun componentC(componentA1: ComponentA): ComponentC { 
        // ...
    }

    // Injecting component A1 as defined by implemented interface
    @Singleton
    fun componentD(typeA: TypeA): ComponentD { 
        // ...
    }

}
```

Accessing components from DI context:

```kotlin
val componentA1 = app.context.getInstance(ComponentA1::class.java)
val componentA = app.context.getInstance(ComponentA::class.java)
val typeA = app.context.getInstance(TypeA::class.java)
```

### Injecting components with generic types

javalin-xt DI also provides support for injecting components with generic types. To prevent type erasure, in some cases
you need to use dedicated `TypeReference` object to define the generic type (similarly to how it is done in Jackson
library).

It applies to both dependency injection and accessing components from the DI context using JavalinContext `app.context`

**Examples:**

Using dependency injection:

```kotlin
class ComponentA<T>

@Module
class SampleModule {

    @Singleton
    fun componentA(): ComponentA<String> = ComponentA()

    // Injecting component A
    @Singleton
    fun componentB(componentA: ComponentA<String>): ComponentB { 
        // ...
    }

}
```

Accessing components from DI context:

```kotlin
val componentA = app.context.getInstance(object : TypeReference<ComponentA<String>>() {})
```

### Injecting list of components of the same type

javalin-xt DI supports injection of list of all components of the same type. To do this, you need to define
dependency/access instance from DI context using `List` type (the only collection type supported at the moment).

**Examples:**

Using dependency injection:

```kotlin
class ComponentA

@Module
class SampleModule {

    @Singleton
    fun componentA1(): ComponentA = ComponentA()

    @Singleton
    fun componentA2(): ComponentA = ComponentA()

    // Injecting components A1 and A2:
    @Singleton
    fun componentB(components: List<ComponentA>): ComponentB { 
        // ...
    }
}
```

Accessing components from DI context:

```kotlin
val components = app.context.getInstance(object : TypeReference<List<ComponentA>>() {})
```

**Note:**

When injecting/accessing list of components:

- the list of components defined one by one are returned first
- if there are no such components defined, then the explictly defined list of components is returned
- if there are no matching components at all, an empty list is returned

```kotlin
class ComponentA
class ComponentB

@Module
class SampleModule {

    @Singleton
    fun componentA1(): ComponentA = ComponentA()

    @Singleton
    fun componentA2(): ComponentA = ComponentA()

    @Singleton
    fun componentsA3A4(): List<ComponentA> = listOf(ComponentA(), ComponentA())

    // Injecting components A1 and A2 as defined one by one
    @Singleton
    fun componentC(components: List<ComponentA>): ComponentC { 
        // ...
    }

    // Injecting an empty list as no components of type ComponentB are defined
    @Singleton
    fun componentD(components: List<ComponentB>): ComponentD { 
        // ...
    }

}
``` 

### Injecting application properties

javalin-xt DI provides support for injecting application properties when defining singletons via `@Property` annotation.

Supported values are the same as supported ones in application properties itself:
- `String`
- `Integer`
- `Long`
- `Float`
- `Double`
- `Boolean`
- `List<String>`
- `List<Integer>`
- `List<Long>`
- `List<Float>`
- `List<Double>`
- `List<Boolean>`

**Example:**

```kotlin
@Singleton
fun component(@Property("property1.property2") property: String): Component = Component(property)
```

It is also possible to inject application property that might not exist. To do so, define injected type as nullable:

```kotlin
@Singleton
fun component(@Property("property1.property2") property: String?): Component = Component(property ?: "defaultValue")
```


## Conditional singletons

javalin-xt provides support for defining singletons conditionally based on e.g. application property value.

Currently supported conditions:
- based on application property

### Conditional on application property

To define singleton to be created conditionally based on application property value, you need to provide `@Conditional.OnProperty` annotation to your singleton definition method.

**Example:**
```kotlin
@Singleton
@Conditional.OnProperty(property = "property1.property2", havingValue = "123")
fun component(): Component = Component()
```

Property value provided via `havingValue` argument represents application property value string representation. It supports all application property types:

| Type          | Example                       |
|---------------|-------------------------------|
|`String`       |`havingValue = "abc"`          |
|`Integer`      |`havingValue = "12"`           |
|`Long`         |`havingValue = "765"`          |
|`Double`       |`havingValue = "12.5"`         |
|`Float`        |`havingValue = "45.5"`         |
|`Boolean`      |`havingValue = "true"`         |
|`List<String>` |`havingValue = "[abc, def]"`   |
|`List<Integer>`|`havingValue = "[12, 34]"`     |
|`List<Long>`   |`havingValue = "[12, 34]"`     |
|`List<Double>` |`havingValue = "[12.5, 34.5]"` |
|`List<Float>`  |`havingValue = "[12.5, 34.5]"` |
|`List<Boolean>`|`havingValue = "[true, false]"`|