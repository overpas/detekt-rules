# detekt-rules

[![Build](https://github.com/overpas/detekt-rules/actions/workflows/build.yml/badge.svg)](https://github.com/overpas/detekt-rules/actions/workflows/build.yml)

Opinionated [detekt](https://detekt.dev) rules for Kotlin, Compose, coroutines, Gradle and tests.

| Module | Rule set id | Jar |
|---|---|---|
| `rules:architecture` | `overpas-architecture` | `detekt-rules-architecture-<version>.jar` |
| `rules:compose` | `overpas-compose` | `detekt-rules-compose-<version>.jar` |
| `rules:coroutines` | `overpas-coroutines` | `detekt-rules-coroutines-<version>.jar` |
| `rules:gradle` | `overpas-gradle` | `detekt-rules-gradle-<version>.jar` |
| `rules:style` | `overpas-style` | `detekt-rules-style-<version>.jar` |
| `rules:testing` | `overpas-testing` | `detekt-rules-testing-<version>.jar` |

## Build

```shell
./gradlew build      # compile, test, detekt
./gradlew koverVerify
./gradlew ruleJars   # collects the versioned jars into build/releases/<version>/
```

## Use in a project

Download the jars of a release from [GitHub Releases](https://github.com/overpas/detekt-rules/releases) into the project, e.g. `config/detekt/plugins/`, add them to the detekt plugins and set `buildUponDefaultConfig = true`:

```kotlin
dependencies {
    detektPlugins(fileTree(rootProject.layout.projectDirectory.dir("config/detekt/plugins")) { include("*.jar") })
}

detekt {
    buildUponDefaultConfig = true
}
```

Each jar contains a default config (`config/config.yml`). Without `buildUponDefaultConfig = true`,
detekt does not use it. Put only the changes to the default config in the project detekt config,
e.g. to activate a rule that is inactive by default:

```yaml
overpas-testing:
  MultipleAssertions:
    active: true
```

[Rules](#rules) lists the options of each rule. Some rules need type resolution, and their
descriptions say so. The plain `detekt` task skips these rules and does not report it. Run the
detekt tasks with type resolution, e.g. `./gradlew detektMain detektTest`.

## Troubleshooting

To upgrade, delete the old jars in the same change, so that two versions are never on the plugin
classpath. Stop the Gradle daemon (`./gradlew --stop`) after a jar change, because the daemon might cache
the old plugin classes.

## Rules

Every rule also takes the standard detekt
options `active`, `severity`, `excludes` and `includes`. In the default config, the rules that are
marked "Inactive by default" are inactive. All other rules are active.

### `overpas-architecture`

#### `CatchWithoutResultType`

A function with a `try` and a `catch` must return `kotlin.Result` or a custom result type: an enum, a sealed interface or a sealed class. An unexpected exception must fail fast. Inactive by default. Needs type resolution, so the plain `detekt` task skips it.

The rule reports the named function around the `catch`, once for each function. A `try` inside a lambda or an anonymous function counts for the enclosing named function. A local function has its own check. All other return types are violations: nullable types, a type parameter, `Unit`, collections and a subclass of a sealed type. A `catch` that throws again is also a violation. The rule does not check `try`/`finally` without a `catch`, `runCatching`, Flow `catch`, or a `try` outside a named function, for example in a property getter.

No options.

Fails:

```kotlin
fun decode(bytes: ByteArray): String? {
    return try {
        reader.read(bytes)
    } catch (_: ReaderException) {
        null
    } finally {
        reader.reset()
    }
}

fun <T> await(task: Task<T>): T {
    return try {
        task.get()
    } catch (e: ExecutionException) {
        throw e.cause ?: e
    }
}
```

Passes:

```kotlin
fun <T> await(task: Task<T>): Result<T> {
    return try {
        Result.success(task.get())
    } catch (e: ExecutionException) {
        Result.failure(e.cause ?: e)
    }
}

fun parse(text: String): ParseResult {
    val payload = text.takeIf(String::isNotEmpty)?.let { data ->
        try {
            decode(data)
        } catch (_: IllegalArgumentException) {
            null
        }
    }
    return payload?.let(ParseResult::Success) ?: ParseResult.Invalid
}

fun load(): Data {
    try {
        return reader.read()
    } finally {
        reader.close()
    }
}
```

#### `ConcreteCollaborator`

A constructor must take a collaborator through its interface. A class that implements a project interface ties the constructor to one implementation. Needs type resolution, so the plain `detekt` task skips it.

The rule reports a constructor parameter whose type is a class that implements a project interface, also through a superclass. A project interface is an interface in the sources under analysis, or an interface whose package starts with the same `rootPackageDepth` segments as the package of the checked file. Data classes, value classes, enums and objects as parameter types pass. The default config excludes the test sources.

| Option | Default | Description |
|---|---|---|
| `rootPackageDepth` | `2` | Number of the first package segments that a project interface shares with the checked file |
| `areDataClassesIgnored` | `true` | Ignore the constructors of data classes |

Fails:

```kotlin
interface PaymentGateway
class CardPaymentGateway : PaymentGateway
class Checkout(private val gateway: CardPaymentGateway)
```

Passes:

```kotlin
interface PaymentGateway
class Checkout(private val gateway: PaymentGateway)
```

#### `ConstructedCollaborator`

A class must not build a collaborator from its constructor parameters in a property initializer or in an init block. Inject the collaborator instead. Inactive by default. Needs type resolution, so the plain `detekt` task skips it.

The rule reports a property initializer, a property delegate or an `init` block with a constructor call that takes a constructor parameter of the class, once for each property or block. A call that also takes a local value or a lambda parameter passes, because it builds one value for each item. Data classes, value classes and the classes of the excluded packages pass. The default config excludes the test sources.

| Option | Default | Description |
|---|---|---|
| `excludedPackages` | `['kotlin', 'kotlinx', 'java', 'javax', 'android', 'androidx']` | Packages of the classes that a class can build from its constructor parameters, with subpackages |

Fails:

```kotlin
class ReportScheduler(jobRunner: JobRunner) {
    private val queue = RetryingJobQueue(jobRunner)
}

class ReportScheduler(jobRunner: JobRunner) {
    private val queue by lazy { RetryingJobQueue(jobRunner) }
}
```

Passes:

```kotlin
class ReportScheduler(private val queue: JobQueue)

class Parts(names: List<String>, cost: Cost) {
    private val parts = names.map { Part(it, cost) }
}
```

#### `HardcodedUrl`

Production code must not hardcode an HTTP or HTTPS URL outside the DI packages. Supply the URL through DI, a build property or a resource. Inactive by default.

The rule reports a string with `http://` or `https://`, in any case, in a file whose package has no allowed segment. A URL that starts with an allowed prefix, such as an XML namespace, passes in any package. Add the URLs that are fixed by a protocol, such as OAuth scopes or loopback redirects, to `allowedUrlPrefixes`. The default config excludes the test sources and the Gradle scripts.

| Option | Default | Description |
|---|---|---|
| `allowedPackageSegments` | `['di']` | Names of the package segments where a URL can be hardcoded |
| `allowedUrlPrefixes` | `['http://schemas.android.com/', 'http://www.w3.org/']` | Prefixes of the URLs that can be hardcoded in any package, such as XML namespaces |

Fails:

```kotlin
package com.example.shop

class OrderApi(private val http: HttpTransport) {
    suspend fun orders() = http.get("https://api.example.com/v1/orders")
}
```

Passes:

```kotlin
package com.example.shop.di

object ShopUrls {
    const val ORDERS = "https://api.example.com/v1/orders"
}
```

#### `HiddenAbstraction`

A class, an interface, an object or a file must not have more helper functions than entry points. Many helper functions that call each other show a hidden abstraction. Put the helpers behind a new abstraction, or move them to the types that they use. Needs type resolution, so the plain `detekt` task skips it.

The rule checks each class, interface and object, and the top level of each file. A helper is a function that other code in the same scope calls, also from a nested class. A public helper is also a helper. An entry point is an override, a function without a body, or a function that no code in the scope calls. A companion object counts with its class. A local function counts with the class or the file that contains it. A nested class has its own count. The rule does not count a private or local function that no code calls, for example a preview.

No options.

Fails:

```kotlin
class Checkout(private val cart: Cart) {
    fun total(): Int =
        subtotal() + tax()

    private fun subtotal(): Int =
        cart.items.sumOf { it.price }

    private fun tax(): Int =
        subtotal() / 10
}

fun receipt(order: Order): String =
    header(order) + lines(order)

fun header(order: Order): String =
    "Order ${order.id}"

fun lines(order: Order): String =
    order.items.joinToString("\n")
```

Passes:

```kotlin
class Checkout(private val cart: Cart) {
    fun total(): Int =
        cart.subtotal() + cart.tax()
}

class Cart(private val items: List<Item>) {
    fun subtotal(): Int =
        items.sumOf { it.price }

    fun tax(): Int =
        subtotal() / 10
}
```

#### `LowCohesion`

A class must not contain unrelated groups of members. Each group of properties and the functions that use them is a separate responsibility. Split the class along the groups. Needs type resolution, so the plain `detekt` task skips it.

The rule uses the LCOM4 metric. It links two members of a class or an object when a function or a property accessor uses the other member, and then counts the groups of linked members. A property delegate links like an accessor. Constructors, `init` blocks and property initializers do not link members, because they usually touch all the state. A function that uses no member and that no member uses is not in a group. Companion objects are checked on their own. The rule does not check interfaces, enums, annotation classes, object expressions and classes with interface delegation.

| Option | Default | Description |
|---|---|---|
| `allowedComponents` | `1` | Maximum number of unrelated groups of members in a class |
| `minFunctions` | `3` | Minimum number of functions in the groups before the rule checks a class |
| `ignoredFunctions` | `['equals', 'hashCode', 'toString']` | Names of the functions that do not link the members of a class |
| `areDataClassesIgnored` | `true` | Ignore data classes |

Fails:

```kotlin
class OrderScreen(private val cart: Cart, private val analytics: Analytics) {
    fun total(): Int =
        cart.prices.sum()

    fun count(): Int =
        cart.prices.size

    fun track(event: String) =
        analytics.log(event)
}
```

Passes:

```kotlin
class OrderScreen(private val cart: Cart, private val analytics: Analytics) {
    fun total(): Int =
        cart.prices.sum()

    fun count(): Int =
        cart.prices.size

    fun checkout() =
        analytics.log("total ${total()}")
}
```

#### `NonInjectedDependency`

A DI provider constructs only the dependency it provides. Inject every other dependency as a parameter of the provider.

| Option | Default | Description |
|---|---|---|
| `providerAnnotations` | `['Provides', 'Binds']` | Short names of the annotations that mark a DI provider |

Fails:

```kotlin
object Providers {
    @Provides
    fun repository(): Repository =
        DefaultRepository(api = HttpApi())
}

object Providers {
    @Provides
    fun service(settings: Settings): Service =
        HttpClient(settings).service
}
```

Passes:

```kotlin
object Providers {
    @Provides
    fun repository(api: Api): Repository =
        DefaultRepository(api = api)
}
```

#### `ProvidesInsteadOfInject`

A DI provider must not only pass its parameters to the constructor of a project class. Put `@Inject` on the class, and bind it to its interface with `@Binds`. Needs type resolution, so the plain `detekt` task skips it.

The rule is for the DI frameworks that support the JSR-330 `@Inject` annotation and the Dagger-style `@Provides` and `@Binds` annotations, for example Dagger, Hilt, Metro and kotlin-inject.

The rule reports a provider whose body is one constructor call, when each argument of the call is a parameter of the provider. When the provider returns a supertype of the class, the message proposes `@Binds`. A project class is a class in the sources under analysis, or a class whose package starts with the same `rootPackageDepth` segments as the package of the checked file. A provider of a library class passes, because the library class cannot get `@Inject`.

| Option | Default | Description |
|---|---|---|
| `providerAnnotations` | `['Provides']` | Short names of the annotations that mark a DI provider |
| `rootPackageDepth` | `2` | Number of the first package segments that a project class shares with the checked file |

Fails:

```kotlin
@Module
object OrderModule {
    @Provides
    fun orderRepository(api: OrderApi): OrderRepository = HttpOrderRepository(api)
}
```

Passes:

```kotlin
class HttpOrderRepository @Inject constructor(private val api: OrderApi) : OrderRepository

@Module
interface OrderModule {
    @Binds
    fun orderRepository(repository: HttpOrderRepository): OrderRepository
}

@Module
object ClientModule {
    @Provides
    fun client(engine: HttpClientEngine): HttpClient = HttpClient(engine)
}
```

#### `RepeatedCollaboratorType`

A constructor must not take more than one collaborator of the same type. A group of same-type collaborators tends to grow, so the class does not scale. Put the group behind one abstraction. Needs type resolution, so the plain `detekt` task skips it.

| Option | Default | Description |
|---|---|---|
| `excludedTypes` | `['kotlin.Boolean', 'kotlin.Char', 'kotlin.Number', 'kotlin.UByte', 'kotlin.UShort', 'kotlin.UInt', 'kotlin.ULong', 'kotlin.CharSequence', 'kotlin.collections.Iterable', 'kotlin.collections.Map', 'kotlin.Array', 'kotlin.BooleanArray', 'kotlin.CharArray', 'kotlin.ByteArray', 'kotlin.ShortArray', 'kotlin.IntArray', 'kotlin.LongArray', 'kotlin.FloatArray', 'kotlin.DoubleArray', 'kotlin.sequences.Sequence', 'kotlin.Function', 'kotlin.Enum', 'kotlin.time.Duration', 'kotlin.time.Instant', 'kotlin.uuid.Uuid', 'kotlin.coroutines.CoroutineContext', 'kotlinx.coroutines.CoroutineDispatcher']` | Fully qualified names of the types that a constructor can take more than once, with their subtypes |
| `ignoredSupertypes` | `['kotlin.Any', 'kotlin.Comparable', 'java.io.Serializable']` | Fully qualified names of the supertypes that do not make two type arguments related |
| `areDataClassesIgnored` | `true` | Ignore the constructors of data classes |

Fails:

```kotlin
interface Repository
class Interactor(private val users: Repository, private val orders: Repository)

interface Entity
class User : Entity
class Order : Entity
interface Store<T>
class Interactor(users: Store<User>, orders: Store<Order>)
```

Passes:

```kotlin
interface Users
interface Orders
class Interactor(users: Users, orders: Orders)

class Account
data class Transfer(val from: Account, val to: Account)
```

#### `StoreTypeLeak`

The nested types of a store must stay near the store. Intent, Action and Message stay in the package of the store and its allowed subpackages. The component can also use Intent, State and Label, and the UI can use State and Label. Inactive by default.

The rule is for the MVIKotlin store layout, where a store declares its `Intent`, `Action`, `Message`, `State` and `Label` as nested types.

A store is a type whose name ends with `storeSuffix`. The rule finds its nested types in imports and in qualified names, such as `CheckoutStore.Message` or `com.example.cart.checkout.CheckoutStore.Message`, and reports each of them once in a file. The rule does not resolve star imports: a store that is not imported by name counts as a store in the package of the file. The store package and its `allowedSubpackages` can use all the nested types. The component package is the store package or its parent. The UI is in the `uiPackage` subpackage of the component package. The default config excludes the test sources. Add `**/di/**` to `excludes` when the DI bindings use all the types.

| Option | Default | Description |
|---|---|---|
| `storeSuffix` | `'Store'` | Suffix of the names of the store types |
| `storeTypes` | `['Intent', 'Action', 'Message', 'State', 'Label']` | Names of the nested types of a store that the rule checks |
| `allowedSubpackages` | `[]` | Subpackages of the store package that can use all the nested types of the store |
| `componentTypes` | `['Intent', 'State', 'Label']` | Nested types of a store that the component package can also use |
| `uiPackage` | `'ui'` | Name of the subpackage of the component package that holds the UI |
| `uiTypes` | `['State', 'Label']` | Nested types of a store that the UI package can also use |

Fails:

```kotlin
package com.example.cart.totals

import com.example.cart.checkout.CheckoutStore.Message

class TotalsLoader(private val dispatch: (Message) -> Unit)

package com.example.cart.ui

import com.example.cart.checkout.CheckoutStore.Intent

fun CartUi(onIntent: (Intent) -> Unit)
```

Passes:

```kotlin
package com.example.cart.checkout

class CheckoutExecutor(private val dispatch: (CheckoutStore.Message) -> Unit)

package com.example.cart

import com.example.cart.checkout.CheckoutStore

class CartComponent(private val store: CheckoutStore) {
    fun onPayClick() = store.accept(CheckoutStore.Intent.OnPayClick)
}
```

#### `WeightedComplexity`

A class or a file must not be too complex. The rule adds a weight for each property, function and call, and more for nested and chained calls and for many parameters. Split the class or the file into smaller parts.

The rule uses a weighted sum of the members, similar to the WMC metric:

```
w(call)  = 1 + nestWeight · nest + chainWeight · chain
F(fun)   = max(1, √n) · (minFunctionScore + Σ w)
P(prop)  = T(type) + Σ w
S(class) = Σ P + Σ F + Σ S(inner class) + nestedClassScore for each nested class
S(file)  = Σ P + Σ F of all members of all classes and of the top level
```

With the defaults: `w(call) = 1 + 0.25 · nest + 0.1 · chain`, `F(fun) = max(1, √n) · (1 + Σ w)` and each nested class adds 1.

- A call is a function or constructor call, an infix call, an operator (`+`, `==`, `..`, `in`, `[]`, `!`, `++`, `+=` and the others) and also `&&`, `||` and `?:`. `=`, `!!`, `as`, `is` and `::` references are not calls.
- `nest` is the number of `if`, `else`, `when` entry, loop, `try`, `catch`, `finally` and lambda bodies around the call. Conditions and `when` subjects stay on the outer level. `else if` adds no level.
- `chain` is the number of calls and index accesses before the call in the same receiver chain. Properties in the chain do not count.
- `n` is the number of value parameters. Receivers and context parameters do not count. Secondary constructors and `init` blocks are functions.
- `T` is the number of type nodes: `String` is 1, `Map<String, List<Int>>` is 4, a function type `(A, B) -> C` is 4. A property without a written type and an abstract property are 1. With `arePropertyTypeArgumentsCounted: false`, each type is 1. The `val` and `var` parameters of a primary constructor are properties.
- A nested class, a companion object and a nested object have their own score and add `nestedClassScore` to the parent. An inner class adds its full score to the parent. The calls in an object expression count for the enclosing function, one level deeper.
- Functions and property getters with a composable annotation do not add to the normal score. They add to a separate composable score, with its own limits. Files that match `testSourcePatterns` use the test limits for the normal score.

The rule reports each class and each file over a limit. The message shows the score, the limit, the bucket and the 3 largest parts. The rule also reports each function over a function limit, at the function name, with its score `F(fun)`, the limit, the bucket, the number of parameters and the number of calls. A function is a member function, a top-level or extension function or a secondary constructor. Local functions, lambdas and the functions of an object expression count only for the enclosing function. The default config excludes `**/build/**` and `**/generated/**`.

| Option | Default | Description |
|---|---|---|
| `classLimit` | `100` | Maximum weighted complexity of a class |
| `fileLimit` | `150` | Maximum weighted complexity of a file |
| `testClassLimit` | `550` | Maximum weighted complexity of a class in the test sources |
| `testFileLimit` | `600` | Maximum weighted complexity of a file in the test sources |
| `composableClassLimit` | `5` | Maximum weighted complexity of the composable functions and getters of a class |
| `composableFileLimit` | `300` | Maximum weighted complexity of the composable functions and getters of a file |
| `functionLimit` | `70` | Maximum weighted complexity of a function |
| `testFunctionLimit` | `90` | Maximum weighted complexity of a function in the test sources |
| `composableFunctionLimit` | `300` | Maximum weighted complexity of a composable function |
| `nestWeight` | `0.25` | Weight that a call gets for each level of nesting |
| `chainWeight` | `0.1` | Weight that a call gets for each earlier call in its chain |
| `minFunctionScore` | `1.0` | Score of a function without calls and with at most one parameter |
| `arePropertyTypeArgumentsCounted` | `true` | Count the type arguments and the parts of a function type in a property type. If `false`, each type is 1 |
| `nestedClassScore` | `1.0` | Score that a nested class that is not inner adds to its parent class |
| `testSourcePatterns` | `['**/src/test/**', '**/src/*Test/**']` | Path patterns of the test sources, which use the test limits |
| `composableAnnotations` | `['Composable']` | Annotations that put a function or a property getter in the composable bucket |

Fails with `classLimit: 5`:

```kotlin
class Names {
    fun initials(names: List<String>): String =
        names.map { it.first() }.filter { it.isUpperCase() }.joinToString("")
}
```

The score is 6.8: `map` 1.0, `filter` 1.1, `joinToString` 1.2, `first` and `isUpperCase` 1.25 each in a lambda, plus 1 for the function.

Passes with `classLimit: 5`:

```kotlin
class Names {
    fun initials(names: List<String>): String =
        names.map(String::first).joinToString("")
}
```

The score is 3.1: `map` 1.0, `joinToString` 1.1, plus 1 for the function.

### `overpas-compose`

#### `AnimatedContentTargetIgnored`

The outgoing and the incoming content are composed together. Content that ignores the target of its lambda shows the newest state in both. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `contentSwitchCalls` | `['AnimatedContent', 'Crossfade']` | Names of the calls whose content lambda receives the target state |

Fails:

```kotlin
@Composable
fun Screen(selectedId: String) {
    AnimatedContent(targetState = selectedId) {
        Destination(selectedId)
    }
}
```

Passes:

```kotlin
@Composable
fun Screen(selectedId: String) {
    AnimatedContent(targetState = selectedId) { targetId ->
        Destination(targetId)
    }
}
```

#### `CallerModifierNotFirst`

The caller owns the placement of a composable. Start the root modifier chain with the modifier parameter, then add the intrinsic modifiers. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `composableAnnotations` | `['Composable']` | Short names of the annotations that mark a composable function |
| `modifierName` | `'modifier'` | Name of the modifier parameter |

Fails:

```kotlin
@Composable
fun Avatar(url: String, modifier: Modifier = Modifier) {
    Image(
        modifier = Modifier
            .clip(CircleShape)
            .then(modifier),
    )
}
```

Passes:

```kotlin
@Composable
fun Avatar(url: String, modifier: Modifier = Modifier) {
    Image(
        modifier = modifier
            .clip(CircleShape)
            .size(48.dp),
    )
}
```

#### `FalseStabilityPromise`

A false stability promise lets Compose skip a recomposition and show stale UI. An immutable class has only read-only properties. A stable class changes only through snapshot state. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `immutableAnnotations` | `['Immutable']` | Short names of the annotations that promise immutability |
| `stableAnnotations` | `['Stable']` | Short names of the annotations that promise stability |
| `collectionTypes` | `['MutableList', 'MutableSet', 'MutableMap', 'MutableCollection', 'ArrayList', 'HashSet', 'HashMap', 'LinkedHashSet', 'LinkedHashMap']` | Short names of the mutable collection types |
| `collectionFactories` | `['mutableListOf', 'mutableSetOf', 'mutableMapOf', 'arrayListOf', 'hashSetOf', 'hashMapOf', 'linkedSetOf', 'linkedMapOf', 'toMutableList', 'toMutableSet', 'toMutableMap', 'ArrayList', 'HashSet', 'HashMap', 'LinkedHashSet', 'LinkedHashMap']` | Names of the calls that create a mutable collection |

Fails:

```kotlin
@Immutable
class State(var name: String)

@Stable
class State {
    var name = ""
}
```

Passes:

```kotlin
@Immutable
data class State(val name: String, val items: List<Item>)

@Stable
class State {
    var name by mutableStateOf("")
}
```

#### `LowLevelUiPrimitive`

UI code combines design system components and does not build their look from low-level primitives: colors, typography, dimensions, shapes, drawing, custom layouts or animation specs. Put the look in the design system. Inactive by default.

The rule checks imports and fully qualified names in code. To check only the UI of features, set the standard `includes` option, e.g. `includes: ['**/feature/**']`.

| Option | Default | Description |
|---|---|---|
| `forbiddenImports` | `['androidx.compose.ui.graphics.*', 'androidx.compose.ui.draw.*', 'androidx.compose.foundation.Canvas', 'androidx.compose.foundation.background', 'androidx.compose.foundation.border', 'androidx.compose.foundation.shape.*', 'androidx.compose.ui.text.TextStyle', 'androidx.compose.ui.text.font.*', 'androidx.compose.ui.text.style.*', 'androidx.compose.ui.unit.dp', 'androidx.compose.ui.unit.sp', 'androidx.compose.ui.unit.em', 'androidx.compose.ui.layout.*', 'androidx.compose.animation.core.*', 'androidx.compose.animation.fade*', 'androidx.compose.animation.slide*', 'androidx.compose.animation.expand*', 'androidx.compose.animation.shrink*', 'androidx.compose.animation.scale*']` | Patterns of the fully qualified names that are low-level UI primitives, `*` matches any characters |
| `allowedImports` | `['androidx.compose.ui.graphics.vector.ImageVector', 'androidx.compose.ui.graphics.painter.Painter']` | Patterns of the fully qualified names that are allowed although they match `forbiddenImports` |

Fails:

```kotlin
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.unit.sp

@Composable
fun Title(text: String) {
    Text(
        text = text,
        style = TextStyle(fontSize = 24.sp, color = Color.Red),
    )
}
```

Passes:

```kotlin
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Text

@Composable
fun Title(text: String) {
    Text(
        text = text,
        style = MaterialTheme.typography.headlineMedium,
    )
}
```

#### `ModifierChainWrapping`

A long modifier chain on one line is hard to scan. Put each call of the chain on a new line. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `chainStarts` | `['Modifier', 'modifier']` | Names of the expressions that start a modifier chain |
| `minCallCount` | `3` | Minimum number of calls in a chain that must be one per line |

Fails:

```kotlin
val modifier = Modifier.fillMaxWidth().padding(8.dp).clip(CircleShape)

val modifier = modifier.fillMaxWidth()
    .padding(8.dp)
    .clip(CircleShape)
```

Passes:

```kotlin
val modifier = Modifier
    .fillMaxWidth()
    .padding(8.dp)
    .clip(CircleShape)

val modifier = Modifier.fillMaxWidth().padding(8.dp)
```

#### `MutableCollectionInMutableState`

Compose does not see an in-place change of a mutable collection in a MutableState. Use mutableStateListOf or mutableStateMapOf, or put a read-only collection in the state. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `stateFactories` | `['mutableStateOf']` | Names of the calls that create a MutableState |
| `collectionFactories` | `['mutableListOf', 'mutableSetOf', 'mutableMapOf', 'arrayListOf', 'hashSetOf', 'hashMapOf', 'linkedSetOf', 'linkedMapOf', 'toMutableList', 'toMutableSet', 'toMutableMap', 'ArrayList', 'HashSet', 'HashMap', 'LinkedHashSet', 'LinkedHashMap']` | Names of the calls that create a mutable collection |
| `collectionTypes` | `['MutableList', 'MutableSet', 'MutableMap', 'MutableCollection', 'ArrayList', 'HashSet', 'HashMap', 'LinkedHashSet', 'LinkedHashMap']` | Short names of the mutable collection types |

Fails:

```kotlin
val items = mutableStateOf(mutableListOf<Item>())

val items = mutableStateOf<MutableList<Item>>(source)
```

Passes:

```kotlin
val items = mutableStateListOf<Item>()

val items = mutableStateOf(listOf<Item>())
```

#### `PresentationEntityPassedDown`

A presentation entity, such as a component, a view model, a presenter or a store, must stay in the entrypoint composable of a screen. Give state values and callbacks to the other composables. Needs type resolution, so the plain `detekt` task skips it.

The rule checks the calls in composable functions. An argument is a finding when its type is a presentation entity and the called function or constructor is in the same file. A function in another file, such as the entrypoint of another screen or a library composable, can take the entity. A type is a presentation entity when its name or the name of one of its supertypes ends with an entity suffix, or when it is a subtype of an entity type. Method references and lambdas that call the entity are not findings.

| Option | Default | Description |
|---|---|---|
| `composableAnnotations` | `['Composable']` | Short names of the annotations that mark a composable function |
| `entitySuffixes` | `['Component', 'ViewModel', 'Presenter', 'StateHolder', 'Store', 'ScreenModel']` | Suffixes of the names of the presentation entity types, also checked on their supertypes |
| `entityTypes` | `['androidx.lifecycle.ViewModel', 'com.arkivanov.decompose.ComponentContext', 'com.arkivanov.mvikotlin.core.store.Store', 'cafe.adriel.voyager.core.model.ScreenModel']` | Fully qualified names of the presentation entity types, with their subtypes |
| `excludedTypes` | `['java.awt.Component', 'androidx.compose.runtime.saveable.SaveableStateHolder', 'androidx.lifecycle.ViewModelStore', 'androidx.datastore.core.DataStore']` | Fully qualified names of the types that are not presentation entities, with their subtypes |

Fails:

```kotlin
@Composable
fun ProfileScreen(viewModel: ProfileViewModel = viewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    ProfileContent(state = state, viewModel = viewModel)
}

@Composable
fun AccountsUi(component: AccountsComponent, modifier: Modifier = Modifier) {
    val state by component.state.collectAsStateWithLifecycle()
    AccountsContent(state = state, component = component, modifier = modifier)
}
```

Passes:

```kotlin
@Composable
fun ProfileScreen(viewModel: ProfileViewModel = viewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    ProfileContent(state = state, onSave = viewModel::onSave)
}

@Composable
fun AccountsUi(component: AccountsComponent, modifier: Modifier = Modifier) {
    val state by component.state.collectAsStateWithLifecycle()
    AccountsContent(state = state, onAccountClick = component::onAccountClick, onClear = component::onClear, modifier = modifier)
}

@Composable
fun RootUi(component: RootComponent) {
    when (val child = component.child) {
        is Child.Accounts -> AccountsUi(component = child.component)
    }
}
```

#### `RequestFocusInComposition`

A focus request in the composable body runs on each recomposition. Request the focus from LaunchedEffect or from an event callback. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `composableAnnotations` | `['Composable']` | Short names of the annotations that mark a composable function |
| `effectCalls` | `['LaunchedEffect', 'DisposableEffect', 'SideEffect']` | Names of the composable calls whose trailing lambda is not composable content |

Fails:

```kotlin
@Composable
fun Screen(requester: FocusRequester) {
    requester.requestFocus()
    Button(modifier = Modifier.focusRequester(requester))
}
```

Passes:

```kotlin
@Composable
fun Screen(requester: FocusRequester) {
    LaunchedEffect(requester) {
        requester.requestFocus()
    }
    Button(modifier = Modifier.focusRequester(requester))
}
```

#### `ReturnInComposable`

A composable function that returns Unit must not contain return statements. Use if or when instead. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `composableAnnotations` | `['Composable']` | Short names of the annotations that mark a composable function |

Fails:

```kotlin
@Composable
fun Screen(state: State) {
    if (state.isLoading) return
    Content(state)
}
```

Passes:

```kotlin
@Composable
fun Screen(state: State) {
    if (state.isLoading) {
        Loader()
    } else {
        Content(state)
    }
}
```

### `overpas-coroutines`

#### `LaunchInInitializer`

A constructor can register a callback, but it must not launch a coroutine. Launch the work from an explicit start point or a lifecycle callback.

| Option | Default | Description |
|---|---|---|
| `launchCalls` | `['launch', 'async', 'launchIn']` | Names of the calls that launch a coroutine |

Fails:

```kotlin
class Presenter(scope: CoroutineScope) {
    init {
        scope.launch { load() }
    }
}

class Loader(scope: CoroutineScope) {
    private val data = scope.async { load() }
}
```

Passes:

```kotlin
class Presenter(private val scope: CoroutineScope) {
    fun start() {
        scope.launch { load() }
    }
}

class Presenter(scope: CoroutineScope, button: Button) {
    init {
        button.setOnClickListener {
            scope.launch { load() }
        }
    }
}
```

#### `RunBlockingOutsideMain`

runBlocking blocks a thread and hides the cancellation. Use it only at a true blocking edge such as main. Use suspend functions or runTest instead.

| Option | Default | Description |
|---|---|---|
| `allowedFunctions` | `['main']` | Names of the top-level functions that can call runBlocking |

Fails:

```kotlin
fun load(): Data =
    runBlocking {
        repository.load()
    }

class App {
    fun main() {
        runBlocking { run() }
    }
}
```

Passes:

```kotlin
suspend fun load(): Data =
    repository.load()

fun main() {
    runBlocking {
        run()
    }
}
```

#### `SharingInFunction`

Each call of a function or a getter starts one more sharing coroutine. Expose stateIn and shareIn as one shared property.

| Option | Default | Description |
|---|---|---|
| `sharingCalls` | `['stateIn', 'shareIn']` | Names of the calls that start a sharing coroutine |

Fails:

```kotlin
class Holder(private val scope: CoroutineScope, private val flow: Flow<Int>) {
    fun state(): StateFlow<Int> =
        flow.stateIn(scope, SharingStarted.Eagerly, 0)
}

class Holder(private val scope: CoroutineScope, private val flow: Flow<Int>) {
    val events: SharedFlow<Int>
        get() = flow.shareIn(scope, SharingStarted.Eagerly)
}
```

Passes:

```kotlin
class Holder(scope: CoroutineScope, flow: Flow<Int>) {
    val state: StateFlow<Int> = flow.stateIn(scope, SharingStarted.Eagerly, 0)
}
```

#### `StoredCoroutineScope`

A stored CoroutineScope hides who owns the work, and a cancelled scope silently drops later launches. Expose suspend functions and let the lifecycle owner launch them.

| Option | Default | Description |
|---|---|---|
| `scopeTypes` | `['CoroutineScope']` | Short names of the coroutine scope types |
| `scopeFactories` | `['CoroutineScope', 'MainScope']` | Names of the calls that create a coroutine scope |
| `allowedClasses` | `[]` | Short names of the classes that own a coroutine scope as lifecycle infrastructure |

Fails:

```kotlin
class Repository(private val scope: CoroutineScope)

class Repository {
    private val scope = CoroutineScope(Dispatchers.Default)
}
```

Passes:

```kotlin
class Repository(private val api: Api) {
    suspend fun load(): Data =
        api.load()
}

fun run() {
    val scope = CoroutineScope(Dispatchers.Default)
    scope.launch { work() }
}
```

#### `TryInCoroutineFunction`

try, catch and finally are not idiomatic error handling in coroutine code. Use the coroutine and Kotlin error handling tools, such as Flow.catch, onCompletion, CoroutineExceptionHandler, a result type or use. A function uses coroutines when it is a suspend function, takes a suspend lambda or a coroutine scope, or calls a function that does. Needs type resolution, so the plain `detekt` task skips it.

| Option | Default | Description |
|---|---|---|
| `scopeTypes` | `['kotlinx.coroutines.CoroutineScope']` | Fully qualified names of the coroutine scope types, with their subtypes |

Fails:

```kotlin
suspend fun load(): Data =
    try {
        api.load()
    } catch (e: IOException) {
        Data.Empty
    }

class Presenter(private val scope: CoroutineScope) {
    fun start() {
        scope.launch {
            try {
                repository.load()
            } finally {
                hideProgress()
            }
        }
    }
}
```

Passes:

```kotlin
fun data(): Flow<Data> =
    flow { emit(api.load()) }
        .catch { emit(Data.Empty) }

class Presenter(private val scope: CoroutineScope) {
    private val errors = CoroutineExceptionHandler { _, error -> showError(error) }

    fun start() {
        scope.launch(errors) {
            repository.load()
        }
    }
}

suspend fun copy(source: Source, sink: Sink) {
    source.use { sink.write(it.read()) }
}
```

### `overpas-gradle`

#### `ApiDependency`

An api() dependency leaks into every consumer. Only a dependency the script exports to the iOS framework needs it. Inactive by default.

No options.

Fails:

```kotlin
dependencies {
    api(libs.kotlinx.datetime)
}

dependencies {
    commonMainApi(projects.core.model)
}
```

Passes:

```kotlin
dependencies {
    implementation(libs.kotlinx.datetime)
}

kotlin {
    iosArm64().binaries.framework {
        export(projects.core.model)
    }
    sourceSets {
        commonMain.dependencies {
            api(projects.core.model)
        }
    }
}
```

#### `GradleDeclarationOrder`

Plugins, source set dependency blocks and dependencies of a build script are sorted, so a reader finds a declaration at once. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `testLibraries` | `['androidx.compose.ui.test', 'androidx.espresso', 'androidx.test', 'compose.ui.test', 'detekt.test', 'junit', 'kotlin.test', 'kotlinx.coroutines.test', 'robolectric']` | Version catalog aliases, after `libs.`, of the libraries only tests use |

Fails:

```kotlin
plugins {
    alias(libs.plugins.kotlin.serialization)
    id("library-convention")
}

dependencies {
    implementation(libs.kotlin.test)
    implementation(libs.kotlinx.datetime)
    implementation(projects.core.model)
}
```

Passes:

```kotlin
plugins {
    id("library-convention")
    alias(libs.plugins.kotlin.serialization)
}

dependencies {
    implementation(projects.core.model)
    implementation(libs.kotlinx.datetime)
    implementation(libs.kotlin.test)
}
```

### `overpas-style`

#### `CollaboratorNameMismatch`

The name of a constructor property must contain the last word of the name of its type. `gateway: PaymentGateway` tells what the property is, `payments: PaymentGateway` does not. Inactive by default. Needs type resolution, so the plain `detekt` task skips it.

The name does not have to end with the full type name, and the check ignores case. Constructor parameters without `val` or `var`, the delegates of a class delegation, such as `delegate` in `by delegate`, function types, type parameters and the types of the excluded packages pass. The default config excludes the test sources.

| Option | Default | Description |
|---|---|---|
| `excludedPackages` | `['kotlin', 'kotlinx', 'java', 'javax', 'dagger']` | Packages of the types that a property can have under any name, with subpackages |
| `areDataClassesIgnored` | `true` | Ignore the constructors of data classes |

Fails:

```kotlin
class Checkout(private val payments: PaymentGateway)

class Billing(private val invoices: InvoiceArchiveRepository)
```

Passes:

```kotlin
class Checkout(private val gateway: PaymentGateway)

class Catalog(private val cachedPriceDb: PriceDb)
```

#### `ConversionNameMismatch`

The return type of a `toX` or an `asX` function must contain `X` in its name. `toInvoice(): Receipt` promises an invoice but gives a receipt. Inactive by default.

The rule checks the explicit return type only. The check ignores case, and the qualifiers and type arguments count, so `toStoreState(): CartStore.State` and `toPage(): Result<Page>` pass. A plural name is checked like its singular, so `toInvoices(): List<Invoice>` and `toCategories(): List<Category>` pass. A return type that is a type parameter of the function passes. The conversions of the ignored receiver types, such as `String.toTitleCase(): String`, pass.

| Option | Default | Description |
|---|---|---|
| `ignoredSuffixes` | `['OrNull', 'OrThrow', 'OrDefault', 'OrElse', 'OrEmpty']` | Suffixes of a conversion name that the return type does not have to contain |
| `ignoredReceiverTypes` | `['String', 'Boolean', 'Byte', 'Short', 'Int', 'Long', 'Float', 'Double', 'Char']` | Short names of the receiver types whose conversions the rule does not check |

Fails:

```kotlin
fun Order.toInvoice(): Receipt?

fun Voucher.asDiscount(): Coupon

fun Order.toInvoices(): List<Receipt>
```

Passes:

```kotlin
fun Order.toReceipt(): Receipt?

fun Order.toReceipts(): List<Receipt>

fun Price.toIntOrNull(): Int?

fun String.toTitleCase(): String
```

#### `ExpressionBodyOnNewLine`

An expression body on the signature line is hard to scan. Put a newline after `=`.

No options.

Fails:

```kotlin
fun answer(): Int = 42

fun sign(value: Int): String = when {
    value < 0 -> "-"
    else -> "+"
}
```

Passes:

```kotlin
fun answer(): Int =
    42

fun sum(
    first: Int,
    second: Int,
): Int =
    first + second
```

#### `FileStructure`

A file must follow the project layout: constants, properties, one interface, one class and functions. Many classes are allowed only when all of them extend the file interface. Class and interface bodies must follow the member order too. A class, interface, object or enum body with members must start with exactly one blank line after `{`, so no blank line and two or more blank lines are both reported.

No options.

Fails:

```kotlin
fun emptyBox(): Box =
    Box(0)

class Box(override val size: Int) : Container

interface Container {
    val size: Int
}

const val LIMIT = 1
```

Passes:

```kotlin
const val LIMIT = 1

interface Container {

    val size: Int
}

class Box(override val size: Int) : Container

fun emptyBox(): Box =
    Box(0)
```

#### `ForwardedParameter`

A function must not pass its own parameter to another function. Pass a primitive or an object that the function creates, or call the function on the parameter. Consider refactoring with an extension function, or even removing the function.

| Option | Default | Description |
|---|---|---|
| `allowedTypes` | `['Int', 'Long', 'Short', 'Byte', 'Float', 'Double', 'Boolean', 'Char', 'String', 'UInt', 'ULong', 'UShort', 'UByte']` | Short names of the parameter types that a function can pass on |
| `composableAnnotations` | `['Composable']` | Short names of the annotations that mark a composable function |
| `areOverloadsIgnored` | `true` | Ignore the calls to an overload of the function |
| `allowedCalls` | `['with', 'run', 'let', 'also', 'apply', 'takeIf', 'takeUnless', 'contract', 'callsInPlace', 'returns', 'returnsNotNull', 'implies', 'require', 'requireNotNull', 'check', 'checkNotNull', 'error', 'assert', 'listOf', 'listOfNotNull', 'mutableListOf', 'setOf', 'mutableSetOf', 'mapOf', 'mutableMapOf', 'arrayOf', 'sequenceOf', 'zip', 'plus', 'minus', 'contains', 'containsAll', 'containsKey', 'containsValue', 'indexOf', 'lastIndexOf', 'getOrElse', 'getOrDefault', 'getOrPut', 'union', 'intersect', 'subtract', 'add', 'addAll', 'remove', 'removeAll', 'retainAll', 'put', 'putAll', 'joinTo', 'toCollection']` | Names of the stdlib calls that can take a parameter |

Fails:

```kotlin
fun save(user: User) {
    repository.store(user)
}

fun listen(onEvent: (Event) -> Unit) {
    bus.subscribe(onEvent)
}
```

Passes:

```kotlin
fun save(user: User) {
    user.store()
}

fun load(id: Int, name: String?) {
    fetch(id, name)
}

fun save(user: User, onSaved: () -> Unit) {
    save(user)
    onSaved()
}
```

#### `LinearContainsCheck`

A membership check on a list or an array runs in linear time. A Set or a Map finds a value in constant time.

| Option | Default | Description |
|---|---|---|
| `linearTypes` | `['List', 'MutableList', 'ArrayList', 'LinkedList', 'Array']` | Short names of the types that do not find a value by a hash |
| `linearFactories` | `['listOf', 'listOfNotNull', 'mutableListOf', 'arrayListOf', 'emptyList', 'buildList', 'arrayOf', 'emptyArray', 'arrayOfNulls', 'asList', 'toList', 'toMutableList', 'toTypedArray']` | Names of the calls that return a list or an array |

Fails:

```kotlin
fun known(id: Int): Boolean =
    id in listOf(1, 2, 3)

class Cache(private val ids: List<Int>) {
    fun holds(id: Int): Boolean =
        ids.contains(id)
}
```

Passes:

```kotlin
fun known(id: Int): Boolean =
    id in setOf(1, 2, 3)

class Cache(private val ids: Set<Int>) {
    fun holds(id: Int): Boolean =
        ids.contains(id)
}
```

#### `MutableVariable`

A mutable variable makes the state hard to follow. Use val instead.

| Option | Default | Description |
|---|---|---|
| `composableAnnotations` | `['Composable']` | Short names of the annotations that mark a composable function |

Fails:

```kotlin
fun count(): Int {
    var total = 0
    total += 1
    return total
}

class Counter {
    var value = 0
}
```

Passes:

```kotlin
fun count(): Int {
    val total = 0
    return total + 1
}

@Composable
fun Dropdown() {
    var expanded by remember { mutableStateOf(false) }
    Menu(expanded) { expanded = it }
}
```

#### `RedundantFunctionName`

A function name must not repeat the subject that the name of its class already gives. In `UserRepository`, `get` is enough and `getUser` is redundant.

| Option | Default | Description |
|---|---|---|
| `ignoredWords` | `['And', 'At', 'By', 'For', 'From', 'In', 'Of', 'On', 'Or', 'To', 'With']` | Words that a function name can repeat from the class name |

Fails:

```kotlin
interface UserRepository {
    fun getUser(id: String): User
    fun getUsers(): List<User>
}

interface OrderService {
    fun cancelOrder(id: String)
}
```

Passes:

```kotlin
interface UserRepository {
    fun get(id: String): User
    fun getAll(): List<User>
}
```

#### `RepeatedLazyValue`

The `value` of a `Lazy` must be read only once. Delegate a property to the `Lazy` with `by`, or keep the value in one private property.

The rule checks parameters and properties of the `Lazy` type. It counts `x.value` and `this.x.value` in the class of a constructor parameter or a member property, in the function of a function parameter and in the block of a local value. A nested class, function or block that declares the same name hides the value, so its reads do not count.

No options.

Fails:

```kotlin
class ThemeRepository(private val preferences: Lazy<Preferences>) {
    fun accent() = preferences.value.getString("accent")
    fun fontScale() = preferences.value.getFloat("font_scale")
}
```

Passes:

```kotlin
class ThemeRepository(lazyPreferences: Lazy<Preferences>) {
    private val preferences by lazyPreferences
    fun accent() = preferences.getString("accent")
    fun fontScale() = preferences.getFloat("font_scale")
}
```

#### `SetupWithoutApply`

Many uses of a new object right after its creation repeat its name. Configure the object in an apply block instead.

The rule checks a local `val` or `var` that a constructor call creates. A use is a property assignment or a method call on the object, as a separate statement. The rule counts the uses that directly follow the creation. A method call whose result goes into a variable, for example `val request = builder.build()`, is not a use and ends the count.

| Option | Default | Description |
|---|---|---|
| `minUseCount` | `2` | Minimum count of the consecutive uses of the object after its creation |

Fails:

```kotlin
fun create(): SomeObject {
    val obj = SomeObject()
    obj.prop1 = true
    obj.prop2 = "prop2"
    obj.doSmth()
    return obj
}
```

Passes:

```kotlin
fun create(): SomeObject =
    SomeObject().apply {
        prop1 = true
        prop2 = "prop2"
        doSmth()
    }

fun request(): Request {
    val builder = Builder().apply {
        setName("name")
        setAge(1)
    }
    val request = builder.build()
    return request
}
```

#### `SubjectlessWhenOnOneValue`

A subjectless when that tests one value in each branch hides the classified value. Use when with a subject instead.

No options.

Fails:

```kotlin
fun label(event: Event): String =
    when {
        event is Event.Message -> "message"
        event is Event.Empty -> "empty"
        else -> "other"
    }
```

Passes:

```kotlin
fun label(event: Event): String =
    when (event) {
        is Event.Message -> "message"
        is Event.Empty -> "empty"
        else -> "other"
    }
```

#### `TypeCast`

A type cast skips the compiler type check. Use a smart cast or a typed API instead. Inactive by default.

No options.

Fails:

```kotlin
fun name(value: Any): String =
    value as String

fun name(value: Any): String? =
    value as? String
```

Passes:

```kotlin
fun length(value: Any): Int =
    if (value is String) value.length else 0
```

### `overpas-testing`

#### `ComplexAssertion`

A call or an object creation must not be embedded into an assertion. An assertion accepts variables and literals only. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `testAnnotations` | `['Test']` | Short names of the annotations that mark a unit test |
| `assertionPrefixes` | `['assert', 'verify', 'fail']` | Name prefixes of the calls that count as an assertion |

Fails:

```kotlin
@Test
fun `a test`() {
    val actual = sut.compute()

    assertEquals(expected, actual.toList())
}

@Test
fun `a test`() {
    val actual = sut.parse("5")

    assertEquals(Amount(5), actual)
}
```

Passes:

```kotlin
@Test
fun `a test`() {
    val expected = Amount(5)

    val actual = sut.parse("5")

    assertEquals(expected, actual)
}
```

#### `ExceptionMessageAssertion`

A unit test must not read the message of an exception. An exception message is not a contract. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `testAnnotations` | `['Test']` | Short names of the annotations that mark a unit test |
| `exceptionAccessors` | `['message', 'localizedMessage', 'stackTraceToString']` | Names of the exception accessors that a unit test must not read |

Fails:

```kotlin
@Test
fun `a test`() {
    val error = assertFails { sut.decode() }

    assertEquals("broken", error.message)
}
```

Passes:

```kotlin
@Test
fun `a test`() {
    val error = assertFails { sut.decode() }

    assertIs<IllegalStateException>(error)
}
```

#### `HelperFunctionInTest`

A test class and its file must hold no helper functions, only test lifecycle functions. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `testAnnotations` | `['Test']` | Short names of the annotations that mark a test |
| `lifecycleAnnotations` | `['Test', 'BeforeTest', 'AfterTest', 'Before', 'After', 'BeforeClass', 'AfterClass', 'BeforeEach', 'AfterEach', 'BeforeAll', 'AfterAll']` | Short names of the annotations that mark an allowed test lifecycle function |

Fails:

```kotlin
class StoreTest {
    private val sut = Store()

    @Test
    fun `a test`() {
        val input = input()

        val actual = sut.compute(input)

        assertEquals(2, actual)
    }

    private fun input(): Int = 1
}
```

Passes:

```kotlin
class StoreTest {
    private val sut = Store()

    @BeforeTest
    fun setUp() {
        sut.init()
    }

    @Test
    fun `a test`() {
        val actual = sut.compute()

        assertEquals(2, actual)
    }
}
```

#### `IncorrectUnitTestFormat`

A unit test body must be separated by empty lines into an optional arrange block, an act block and a final assert block. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `testAnnotations` | `['Test']` | Short names of the annotations that mark a unit test |
| `assertionPrefixes` | `['assert', 'verify', 'fail']` | Name prefixes of the calls that count as an assertion |

Fails:

```kotlin
@Test
fun `a test`() {
    val actual = sut.compute()
    assertEquals(2, actual)
}

@Test
fun `a test`() {
    sut.push(1)

    sut.push(2)

    val actual = sut.peek()

    assertEquals(2, actual)
}
```

Passes:

```kotlin
@Test
fun `a test`() {
    val actual = sut.compute()

    assertEquals(2, actual)
}

@Test
fun `a test`() = runTest {
    val actual = sut.load()

    assertNull(actual)
}
```

#### `MisplacedAssertion`

An assertion is only allowed in the final assert block of a unit test body. No other call is allowed in that block. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `testAnnotations` | `['Test']` | Short names of the annotations that mark a unit test |
| `assertionPrefixes` | `['assert', 'verify', 'fail']` | Name prefixes of the calls that count as an assertion |

Fails:

```kotlin
@Test
fun `a test`() {
    val actual = sut.compute()
    assertNotNull(actual)

    assertEquals(2, actual)
}

@Test
fun `a test`() {
    sut.save(note)

    val actual = sut.read()
    assertEquals(note, actual)
}
```

Passes:

```kotlin
@Test
fun `a test`() {
    sut.save(note)

    val actual = sut.read()

    assertEquals(note, actual)
}
```

#### `MissingSubjectUnderTest`

The subject of a unit test must be named after the configured subject name, and the act block must use it. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `testAnnotations` | `['Test']` | Short names of the annotations that mark a unit test |
| `assertionPrefixes` | `['assert', 'verify', 'fail']` | Name prefixes of the calls that count as an assertion |
| `subjectName` | `'sut'` | Name of the subject under test |

Fails:

```kotlin
@Test
fun `a test`() {
    val input = 1

    val actual = validator.validate(input)

    assertEquals(2, actual)
}

@Test
fun `a test`() {
    val sut = Validator()

    val actual = compute()

    assertEquals(2, actual)
}
```

Passes:

```kotlin
@Test
fun `a test`() {
    val input = 1

    val actual = sut.validate(input)

    assertEquals(2, actual)
}

@Test
fun `a test`() {
    val sut = String::reversed

    val actual = "abc".sut()

    assertEquals("cba", actual)
}
```

#### `MultipleAssertions`

The final assert block of a unit test must contain exactly one assertion. Compare the result with one expected value, or group the related checks in one assertion call. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `testAnnotations` | `['Test']` | Short names of the annotations that mark a unit test |
| `assertionPrefixes` | `['assert', 'verify', 'fail']` | Name prefixes of the calls that count as an assertion |

Fails:

```kotlin
@Test
fun `a test`() {
    val actual = sut.compute()

    assertNotNull(actual)
    assertEquals(2, actual)
}
```

Passes:

```kotlin
@Test
fun `a test`() {
    val expected = Point(1, 2)

    val actual = sut.compute()

    assertEquals(expected, actual)
}

@Test
fun `a test`() {
    val actual = sut.compute()

    assertAll(
        { assertEquals(1, actual.x) },
        { assertEquals(2, actual.y) },
    )
}
```

#### `PreviewInTest`

A preview class or function shows sample data for the IDE and can change at any time. Tests must use fakes that they own. Inactive by default.

| Option | Default | Description |
|---|---|---|
| `namePattern` | `'[Pp]review'` | Regex that the name of a forbidden class or function contains |

Fails:

```kotlin
class ProfileScreenTest {
    private val repository = PreviewProfileRepository()
    private val state = previewState()
}
```

Passes:

```kotlin
class ProfileScreenTest {
    private val repository = FakeProfileRepository()
}
```
