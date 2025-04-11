KorGE-Fleks is using a slightly expanded version of Fleks Components. Components need to be poolable to avoid garbage collection and cloneable for the SnapshotSerializerSystem. Thus, KorGE-Fleks Components are derived from `PoolableComponent`.

## Properties in Components

All provided components in KorGe-Fleks contain only basic property types like:

- PoolableString
- Number (Int, Float, Double)
- Enum class (like Easing from KorGE)
- Entity (Int value class)
- Collections of above types in MutableLists and MutableMaps are also supported

For simplicity all properties are independent of any KorGE-specific complex classes. Components do not contain any KorGE-related complex objects like `Views`, `Image`, `Camera`, etc.

Also basic types from KorGE were taken over like the Easing enum class for the TweenAnimationSystem.

## Data objects for PoolableComponents 

### PoolableString
Strings are saved in a StringPool and only references are used in components to avoid GC on the same strings which are going out of scope frequently.

How to create a PoolableString:

- Use extention `"...".toPoolableString()` on a String to create a new PoolableString conveniently.
- Create PoolableString by calling `StringPool("...")` with the String as argument.

### PoolableData

Own data classes which are used in PoolableComponents need to implement `PoolableData<T>` interface.

Make sure to call `clone` and `free` functions in the clone and reset functions of your components.

## Rules

There are some rules that needs to be followed when writing or extending Components for KorGE-Fleks:
- Add only primitive types and mutable collections of primitive types
- Add primitive types as `var`, so they can be reset by the Component Pools
- Add only _mutable_ types of collections and as `val`, they will be cleared and reused by the Component Pools
- Own data classes which are used as properties needs to implement PoolableData interface
- Do not use Strings. Instead use PoolableString objects.

By following these rules all components will be easily serializable and poolable in KorGE-Fleks.

## Live Template for Poolable Component

For saving some time to write `Component` classes and also to make that process less error prone it is possible to use live templates in Intellij IDEA. Just open in Intellij _Settings -> Live Templates_. In the list choose `Kotlin` and press the `+` button at the top of the list box. Fill in below mentioned fields:

- Abbreviation: `flekscomponent`
- Description: `creates a new Component data class for a Korge-fleks game`
- Template text:

```kotlin
import com.github.quillraven.fleks.*
import korlibs.korge.fleks.utils.componentPool.*
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable

/**
 * This component is used to ...
 *
 * Author's hint: When adding new properties to the component, make sure to initialize them in the
 *                [reset] function and copy them in the [clone] function.
 */
@Serializable @SerialName("$FLEKS_COMPONENT$")
class $FLEKS_COMPONENT$ private constructor(
    var answer: Int = 42
) : PoolableComponent<$FLEKS_COMPONENT$>() {
    override fun type() = $FLEKS_COMPONENT$Component

    companion object {
        val $FLEKS_COMPONENT$Component = componentTypeOf<$FLEKS_COMPONENT$>()

        fun World.$FLEKS_COMPONENT$Component(config: $FLEKS_COMPONENT$.() -> Unit ): $FLEKS_COMPONENT$ =
            getPoolable($FLEKS_COMPONENT$Component).apply { config() }

        fun InjectableConfiguration.add$FLEKS_COMPONENT$ComponentPool(preAllocate: Int = 0) {
            addPool($FLEKS_COMPONENT$Component, preAllocate) { $FLEKS_COMPONENT$() }
        }
    }

    override fun World.clone(): $FLEKS_COMPONENT$ =
        getPoolable($FLEKS_COMPONENT$Component).apply {
            answer = this@$FLEKS_COMPONENT$.answer
        }

    override fun reset() {
        answer = 42
    }
}
```

Then click on `Define` and choose _Kotlin_ from the drop-down menu. Finally press the `Apply` button to save the changes.
