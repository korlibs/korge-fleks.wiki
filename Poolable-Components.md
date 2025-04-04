KorGE-Fleks is using a slightly expanded version of Fleks Components. Components need to be poolable to avoid garbage collection and cloneable for the SnapshotSerializerSystem. Thus, KorGE-Fleks Components are derived from `PoolableComponent`.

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
