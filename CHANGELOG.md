# Changelog

All notable changes are documented in this file. The project uses
[Semantic Versioning](https://semver.org).

## 0.10.1

### Changed detection

- `overpas-style`: `FileStructure` reports a class, interface, object, companion object or enum
  body with members that does not start with exactly one blank line after `{`. No blank line and
  two or more blank lines are both reported, also when the header has a multi-line supertype list.
  Empty bodies, enum entries and anonymous objects pass. The rule has no option for this check. To
  keep the old behavior, add one blank line after `{` in the reported bodies, or set
  `FileStructure: active: false` in your config, which also turns off the other layout checks.

### Changed messages

- `overpas-style`: `FileStructure` has a new finding message: "The class body of `<name>` must
  start with exactly one blank line." The rule description now states the blank line requirement.

## 0.10.0

### Added rules

- `overpas-architecture`: `ConcreteCollaborator` reports a constructor parameter whose type is a
  class that implements a project interface, also through a superclass. The message names the
  interfaces to use instead. A project interface is an interface in the sources under analysis,
  or an interface whose package starts with the same `rootPackageDepth` (2) segments as the
  package of the checked file. Data classes, value classes, enums and objects as parameter types
  pass. `areDataClassesIgnored` (`true`) skips the constructors of data classes. The rule is
  active by default, excludes the test sources and needs type resolution, so the plain `detekt`
  task skips it. To turn it off, set `ConcreteCollaborator: active: false` in your config.
- `overpas-architecture`: `ConstructedCollaborator` reports a property initializer, a property
  delegate or an `init` block with a constructor call that takes a constructor parameter of the
  class, once for each property or block. A call that also takes a local value or a lambda
  parameter passes. Data classes, value classes and the classes of `excludedPackages` (`kotlin`,
  `kotlinx`, `java`, `javax`, `android`, `androidx`, with subpackages) pass. The rule is inactive
  by default, excludes the test sources and needs type resolution.
- `overpas-architecture`: `HardcodedUrl` reports a string with `http://` or `https://`, in any
  case, in a file whose package has none of the `allowedPackageSegments` (`di`). A URL that starts
  with one of the `allowedUrlPrefixes` (`http://schemas.android.com/`, `http://www.w3.org/`)
  passes in any package. The rule is inactive by default, excludes the test sources and the
  Gradle scripts, and does not need type resolution.
- `overpas-architecture`: `ProvidesInsteadOfInject` reports a DI provider whose body is one
  constructor call of a project class, when each argument is a parameter of the provider. The
  message proposes `@Inject` on the class, and `@Binds` when the provider returns a supertype. A
  provider of a library class passes. `providerAnnotations` (`Provides`) marks a provider, and
  `rootPackageDepth` (2) defines a project class as in `ConcreteCollaborator`. The rule is for
  Dagger, Hilt, Metro, kotlin-inject and other frameworks with JSR-330 `@Inject` and Dagger-style
  `@Provides` and `@Binds`. It is active by default and needs type resolution. To turn it off,
  set `ProvidesInsteadOfInject: active: false` in your config.
- `overpas-architecture`: `StoreTypeLeak` reports the nested `Intent`, `Action`, `Message`,
  `State` and `Label` types of an MVIKotlin-style store when they are used too far from the store.
  The rule finds them in imports and qualified names and reports each once in a file. The store
  package and its `allowedSubpackages` (none) can use all the types. The component package, which
  is the store package or its parent, can also use `componentTypes` (`Intent`, `State`, `Label`).
  The `uiPackage` (`ui`) subpackage of the component package can also use `uiTypes` (`State`,
  `Label`). `storeSuffix` (`Store`) and `storeTypes` select the checked types. The rule does not
  resolve star imports. It is inactive by default, excludes the test sources and does not need
  type resolution.
- `overpas-style`: `CollaboratorNameMismatch` reports a constructor property whose name does not
  contain the last word of its type name, such as `payments: PaymentGateway`. The check ignores
  case. Parameters without `val` or `var`, class delegates, function types, type parameters and
  the types of `excludedPackages` (`kotlin`, `kotlinx`, `java`, `javax`, `dagger`, with
  subpackages) pass. `areDataClassesIgnored` (`true`) skips the constructors of data classes. The
  rule is inactive by default, excludes the test sources and needs type resolution.
- `overpas-style`: `ConversionNameMismatch` reports a `toX` or an `asX` function whose explicit
  return type does not contain `X`, such as `toInvoice(): Receipt`. The check ignores case, and
  qualifiers and type arguments count, so `toPage(): Result<Page>` passes. A plural name is
  checked like its singular, and a type parameter as the return type passes. `ignoredSuffixes`
  (`OrNull`, `OrThrow`, `OrDefault`, `OrElse`, `OrEmpty`) are removed from the name before the
  check. The conversions of `ignoredReceiverTypes` (`String`, `Boolean`, `Byte`, `Short`, `Int`,
  `Long`, `Float`, `Double`, `Char`) pass. The rule is inactive by default and does not need type
  resolution.
- `overpas-style`: `RepeatedLazyValue` reports a parameter or a property of the `Lazy` type whose
  `value` is read more than once, as `x.value` or `this.x.value`. The rule counts the reads in the
  class of a constructor parameter or a member property, in the function of a function parameter
  and in the block of a local value. A nested declaration of the same name hides the value. The
  rule has no options, is active by default and does not need type resolution. To turn it off,
  set `RepeatedLazyValue: active: false` in your config.

## 0.9.0

### Added rules

- `overpas-architecture`: `WeightedComplexity` reports a class, a file or a function whose
  weighted complexity is above a limit. The score is a weighted sum of the properties, functions
  and calls: each call adds 1, plus `nestWeight` (0.25) for each enclosing block or lambda and
  `chainWeight` (0.1) for each earlier call in its receiver chain. A function with `n` value
  parameters multiplies its score by `max(1, √n)`. The README gives the full formula. The finding
  shows the score, the limit, the bucket and the largest parts. Each score has a normal, a test
  and a composable bucket with its own limit:
  - class: `classLimit` 100, `testClassLimit` 550, `composableClassLimit` 5
  - file: `fileLimit` 150, `testFileLimit` 600, `composableFileLimit` 300
  - function: `functionLimit` 70, `testFunctionLimit` 90, `composableFunctionLimit` 300

  Files that match `testSourcePatterns` use the test limits. Functions and getters with one of
  the `composableAnnotations` use the composable limits. The calculation options are
  `nestWeight`, `chainWeight`, `minFunctionScore`, `arePropertyTypeArgumentsCounted` and
  `nestedClassScore`. The rule does not need type resolution. It is active in the default config
  of the rule set jar. To turn it off, set `WeightedComplexity: active: false` in your config.

## 0.8.0

### Added rules

- `overpas-architecture`: `CatchWithoutResultType` reports a named function with a `try` and a
  `catch` when the function does not return `kotlin.Result` or a custom result type: an enum, a
  sealed interface or a sealed class. All other return types are violations, such as nullable
  types, a type parameter, `Unit`, collections and a subclass of a sealed type. A `catch` that
  throws again is also a violation. A `try` inside a lambda or an anonymous function counts for
  the enclosing named function, and a local function has its own check. The rule does not check
  `try`/`finally` without a `catch`, `runCatching`, Flow `catch`, or a `try` outside a named
  function. The rule has no options, is inactive by default and needs type resolution, so the
  plain `detekt` task skips it.

## 0.7.1

### Distribution

- Each rule set jar contains a default config (`config/config.yml`) that lists every rule with
  the default values of its options. To use it, set `buildUponDefaultConfig = true` in the
  `detekt` block, and put only your changes in the project detekt config. With the default
  config, these rules are inactive and all other rules are active:
  - `overpas-compose`: `AnimatedContentTargetIgnored`, `CallerModifierNotFirst`,
    `FalseStabilityPromise`, `LowLevelUiPrimitive`, `ModifierChainWrapping`,
    `MutableCollectionInMutableState`, `RequestFocusInComposition`, `ReturnInComposable`
  - `overpas-gradle`: `ApiDependency`, `GradleDeclarationOrder`
  - `overpas-style`: `TypeCast`
  - `overpas-testing`: `ComplexAssertion`, `ExceptionMessageAssertion`, `HelperFunctionInTest`,
    `IncorrectUnitTestFormat`, `MisplacedAssertion`, `MissingSubjectUnderTest`,
    `MultipleAssertions`, `PreviewInTest`

  Without `buildUponDefaultConfig = true`, detekt does not use the default config, and the rules
  work as before.

## 0.7.0

### Added rules

- `overpas-style`: `SetupWithoutApply` reports a local `val` or `var` that a constructor call
  creates when the statements right after it use the object by its name, such as `obj.prop = 1`
  or `obj.doSmth()`. Configure the object in an `apply` block instead. A method call whose result
  goes into a variable, such as `val request = builder.build()`, ends the uses. Set `minUseCount`
  to change the minimum count of the uses, `2` by default.

## 0.6.1

### Changed options and defaults

- `overpas-style`: `ForwardedParameter` has the new `areOverloadsIgnored` option, `true` by
  default. To keep the old behavior, set it to `false`.

### Changed detection

- `overpas-style`: `ForwardedParameter` no longer reports a parameter that a function passes to
  an overload of itself, such as `save(user)` in `save(user, onSaved)`. A call to a function of the
  same name on another receiver, such as `delegate.save(user)`, is still reported. To keep the old
  behavior, set `areOverloadsIgnored` to `false`.

## 0.6.0

### Added rules

- `overpas-coroutines`: `TryInCoroutineFunction` reports a `try`, with `catch` or `finally`, in a
  function that uses coroutines. A function uses coroutines when it is a suspend function, takes a
  suspend lambda or a coroutine scope, or calls a function that does. Handle the errors with
  `Flow.catch`, `onCompletion`, `CoroutineExceptionHandler`, a result type or `use` instead. Set
  `scopeTypes` to change the coroutine scope types. The rule needs type resolution, so configure it
  in the config of the type resolution tasks.

## 0.5.0

### Added rules

- `overpas-compose`: `PresentationEntityPassedDown` reports a composable function that passes a
  presentation entity, such as a component, a view model, a presenter or a store, to a function or
  a constructor in the same file. Keep the entity in the entrypoint composable of the screen and
  pass state values and callbacks, such as method references, instead. Set `entitySuffixes` and
  `entityTypes` to change which types are entities, `excludedTypes` to exclude types and
  `composableAnnotations` to change the annotations of composable functions. The rule needs type
  resolution, so configure it in the config of the type resolution tasks.

## 0.4.0

### Added rules

- `overpas-architecture`: `LowCohesion` reports a class or an object that has unrelated groups of
  members. A group is a set of properties and the functions that use them. Split the class along the
  groups. Set `allowedComponents` to allow more groups, `minFunctions` to skip small classes,
  `ignoredFunctions` to exclude functions from the groups and `areDataClassesIgnored` to check data
  classes. The rule needs type resolution, so configure it in the config of the type resolution
  tasks.

## 0.3.0

### Added rules

- `overpas-architecture`: `HiddenAbstraction` reports a class, an interface, an object or the top
  level of a file that has more helper functions than entry points. Put the helpers behind a new
  abstraction, or move them to the types that they use. The rule needs type resolution, so configure
  it in the config of the type resolution tasks.

## 0.2.0

### Added rules

- `overpas-compose`: `LowLevelUiPrimitive` reports imports and fully qualified names of low-level
  UI primitives in UI code: colors, typography, dimensions, shapes, drawing, custom layouts and
  animation specs. Use design system components and tokens instead. Set `forbiddenImports` and
  `allowedImports` to change the list of primitives, and the standard `includes` option to check
  only feature code.

## 0.1.1

### Changed options and defaults

- `overpas-coroutines`: `SharingInFunction` no longer treats `stateInComponent` as a sharing call by
  default. Add it to `sharingCalls` to keep the old behavior.
- `overpas-gradle`: `GradleDeclarationOrder` no longer treats `ultron` aliases as test libraries by
  default. Add `ultron` to `testLibraries` to keep the old behavior.

### Changed messages

- `overpas-testing`: `MultipleAssertions` findings now suggest one expected value or one assertion
  call that groups the related checks.

### Distribution

- The rule set jars are available only as assets of the GitHub releases. The repository no longer
  has a `releases/` folder.

## 0.1.0

First release.

### Added rules

- `overpas-architecture`: NonInjectedDependency, RepeatedCollaboratorType.
- `overpas-compose`: AnimatedContentTargetIgnored, CallerModifierNotFirst, FalseStabilityPromise,
  ModifierChainWrapping, MutableCollectionInMutableState, RequestFocusInComposition,
  ReturnInComposable.
- `overpas-coroutines`: LaunchInInitializer, RunBlockingOutsideMain, SharingInFunction,
  StoredCoroutineScope.
- `overpas-gradle`: ApiDependency, GradleDeclarationOrder.
- `overpas-style`: ExpressionBodyOnNewLine, FileStructure, ForwardedParameter, LinearContainsCheck,
  MutableVariable, RedundantFunctionName, SubjectlessWhenOnOneValue, TypeCast.
- `overpas-testing`: ComplexAssertion, ExceptionMessageAssertion, HelperFunctionInTest,
  IncorrectUnitTestFormat, MisplacedAssertion, MissingSubjectUnderTest, MultipleAssertions,
  PreviewInTest.
