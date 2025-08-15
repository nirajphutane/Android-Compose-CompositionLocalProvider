# 📌 CompositionLocalProvider

🟢 In Compose, we often use the state hoisting pattern to pass data from a parent composable down to child composables, and use callbacks for child-to-parent communication. However, this pattern forces every intermediate composable in the hierarchy to accept and forward the data and callbacks — even if those composables don’t actually use or depend on them.

🟢 This is known as the prop-drilling problem — passing parameters through multiple layers just to reach a deeper child. It leads to two main issues:
  
  1. Unnecessary coupling and boilerplate – Components in the middle are burdened with parameters they don’t need.
	
  2. Maintenance risks – Deep hierarchies become harder to maintain, and there’s a chance the data or callback flow could be accidentally altered, breaking the communication chain.

🟢 CompositionLocal solves this problem by allowing values to be implicitly provided to all composables in the composition without explicitly passing them through every function parameter. With CompositionLocal, you define a key, provide a value at a certain point in the hierarchy, and any descendant composable can access it directly. This reduces boilerplate, keeps APIs cleaner, and avoids “prop-drilling” through unrelated composables.

🟢 Both the current composable that provides the value and its descendant composables can access it. If the provided value is a mutable type (such as MutableState), both the provider and descendants can update it, and changes will be reflected wherever it’s read. Value resolution happens according to the composition tree, and updates automatically trigger recomposition for composables that read the value.

🟢 This concept is very similar to InheritedWidget in Flutter, where data flows from top to bottom through the widget tree. However, unlike Flutter, Jetpack Compose does not pass values via a BuildContext-like mechanism. Instead, it resolves values directly from the composition tree at runtime, which is part of the Compose runtime’s own state management system.

🟢 CompositionLocal has two main types:

1. Static - staticCompositionLocal
 
2. Dynamic - compositionLocal

🟢 staticCompositionLocal (Static):
  - A staticCompositionLocalOf does not track which composables read its value. When the provided value changes, Compose does not automatically recompose the composables that depend on it.
  - If the value provided to a staticCompositionLocalOf changes, Compose will recompose the entire child hierarchy under the CompositionLocalProvider. This is because Compose cannot determine which specific composables are affected by the change.
  - Since the entire child hierarchy is recomposed, it can lead to unnecessary recompositions of composables that do not depend on the changed value. This can result in performance overhead, especially in deep or complex UI trees.
  - staticCompositionLocalOf is best suited for values that are rarely changed and are widely applicable across many composables.

Example:
```
@Composable
fun MyScreen() {
    Log.d("CompositionLocalProvider", "MyScreen")
    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Demo: staticCompositionLocalOf")
        StaticCompositionLocal()
    }
}

val LocalCountStatic = staticCompositionLocalOf { 0 }
var countStatic by mutableIntStateOf(1)

@Composable
fun StaticCompositionLocal() {
    Log.d("CompositionLocalProvider", "StaticCompositionLocal")
    Column(
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Default Count: ${LocalCountStatic.current}")
        CompositionLocalProvider(LocalCountStatic provides countStatic) {
            Column(
                verticalArrangement = Arrangement.Center,
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                GrantParent()
                Button(onClick = { countStatic++ }) {
                    Text(text = "Increment by 1+")
                }
            }
        }
    }
}

@Composable
fun GrantParent() {
    Log.d("CompositionLocalProvider -> LocalStatic", "GrantParent")
    Parent()
}

@Composable
fun Parent() {
    Log.d("CompositionLocalProvider -> LocalStatic", "Parent")
    Child()
}

@Composable
fun Child() {
    Log.d("CompositionLocalProvider -> LocalStatic", "Child")
    GrantChild()
}

@Composable
fun GrantChild() {
    Log.d("CompositionLocalProvider -> LocalStatic", "GrandChild")
    Text(text = "Current Count: ${LocalCountStatic.current}")
}
```

Logs:
```
MyScreen
StaticCompositionLocal
GrantParent
Parent
Child
GrandChild

StaticCompositionLocal
GrantParent
Parent
Child
GrandChild

StaticCompositionLocal
GrantParent
Parent
Child
GrandChild

...
```

🟢 compositionLocal (Dynamic):
  - A dynamic CompositionLocal is aware of recomposition. 
  - A compositionLocalOf does track which composables read its value. When the provided value changes, Compose automatically recomposes only the composables that depend on it.
  - When a dynamic CompositionLocal’s value updates, Compose identifies which composables read that local, marks only those as dirty, and recomposes them with the new value, while composables not reading it are not recomposed.
  - compositionLocalOf is best suited for values that are frequently changed and are not necessarily used by all composables in the hierarchy.

Example:
```
@Composable
fun MyScreen() {
    Log.d("CompositionLocalProvider", "MyScreen")
    Column(
        modifier = Modifier.fillMaxSize(),
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Demo: compositionLocalOf")
        DynamicCompositionLocal()
    }
}

val LocalCount = compositionLocalOf { 0 }
var countDynamic by mutableIntStateOf(1)

@Composable
fun DynamicCompositionLocal() {
    Log.d("CompositionLocalProvider", "DynamicCompositionLocal")
    Column(
        verticalArrangement = Arrangement.Center,
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        Text(text = "Default Count: ${LocalCount.current}")
        CompositionLocalProvider(LocalCount provides countDynamic) {
            Column(
                verticalArrangement = Arrangement.Center,
                horizontalAlignment = Alignment.CenterHorizontally
            ) {
                GrantParent()
                Button(onClick = { countDynamic++ }) {
                    Text(text = "Increment by 1+")
                }
            }
        }
    }
}

@Composable
fun GrantParent() {
    Log.d("CompositionLocalProvider -> LocalDynamic", "GrantParent")
    Parent()
}

@Composable
fun Parent() {
    Log.d("CompositionLocalProvider -> LocalDynamic", "Parent")
    Child()
}

@Composable
fun Child() {
    Log.d("CompositionLocalProvider -> LocalDynamic", "Child")
    GrantChild()
}

@Composable
fun GrantChild() {
    Log.d("CompositionLocalProvider -> LocalDynamic", "GrandChild")
    Text(text = "Current Count: ${LocalCount.current}")
}
```

Logs:
```
MyScreen
DynamicCompositionLocal
GrantParent
Parent
Child
GrandChild

DynamicCompositionLocal
GrandChild

DynamicCompositionLocal
GrandChild

...
```

🟢 When the value of a CompositionLocal (either compositionLocalOf or staticCompositionLocalOf) is read outside a CompositionLocalProvider, the default value defined at creation is returned. When it is read inside a CompositionLocalProvider, the value provided by that CompositionLocalProvider for the current scope is returned.

---

### 🌐 Sources:
 - https://developer.android.com/develop/ui/compose/compositionlocal
 - https://developer.android.com/reference/kotlin/androidx/compose/runtime/package-summary#staticCompositionLocalOf(kotlin.Function0)
 - https://developer.android.com/reference/kotlin/androidx/compose/runtime/package-summary#compositionLocalOf(androidx.compose.runtime.SnapshotMutationPolicy,kotlin.Function0)
 - https://developer.android.com/develop/ui/compose/compositionlocalhttps://stackoverflow.com/questions/78509134/how-to-observe-the-effect-of-staticcompositionlocalof
