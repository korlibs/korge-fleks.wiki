Korge-fleks implements a scripting system which is used to statically animate entities. That is done my manipulating specific properties of their components. A so called TweenSequenceComponent contains a list of _actions_ which define an animation script.

Involved systems are:

## TweenSequenceSystem

tbd

## TweenAnimationSystem

tbd

Involved components:

## TweenPropertyComponent

tbd

## TweenSequenceComponent

tbd

## Tween Data classes

Tween data classes needs to implement the `TweenBase` interface.

tbd

### Live Template

For saving some time to write Tween Component classes and also to make that process less error prone it is possible to use live templates in Intellij IDEA. Just open in Intellij Settings -> Live Templates. In the list choose Kotlin and press the + button at the top of the list box. Fill in below mentioned fields:

Abbreviation: flekstween
Description: Creates a new Tween Component class for the TweenSequenceSystem in Korge-fleks
Template text:

```
import com.github.quillraven.fleks.*
import korlibs.korge.fleks.components.TweenSequence.TweenBase
import korlibs.korge.fleks.utils.*
import korlibs.math.interpolation.*
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable


@Serializable @SerialName("$DATA$")
class $DATA$ private constructor(
    var value: ...

    override var entity: Entity = Entity.NONE,    // not used
    override var delay: Float? = null,
    override var duration: Float? = null,
    @Serializable(with = EasingAsString::class) override var easing: Easing? = null  // not used
) : TweenBase {
    // Init an existing component data instance with data from another component
    // This is used for component instances when they are part (val property) of another component
    fun init(from: $DATA$) {
        value = ...
        entity = from.entity
        delay = from.delay
        duration = from.duration
        easing = from.easing
        // Hint: it is not needed to copy "easing" property by creating new one like below:
        // easing = Easing.ALL[easing::class.toString().substringAfter('$')]
    }

    // Cleanup the component data instance manually
    // This is used for component instances when they are part (val property) of another component
    override fun free() {
        value = ...
        entity = Entity.NONE
        delay = null
        duration = null
        easing = null

        pool.free(this)
    }

    companion object {
        // Use this function to create a new instance of component data as val inside another component
        fun static$DATA$(config: $DATA$.() -> Unit ): $DATA$ =
            $DATA$().apply(config)

        // Use this function to get a new instance of a component from the pool and add it to an entity
        fun $DATA$(config: $DATA$.() -> Unit ): $DATA$ =
            pool.alloc().apply(config)

        private val pool = Pool(preallocate = 0) { $DATA$() }
    }
}
```
