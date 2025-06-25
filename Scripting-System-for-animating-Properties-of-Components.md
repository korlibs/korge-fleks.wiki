Korge-fleks implements a scripting system which is used to statically animate entities. That is done by manipulating specific properties of their components. A so called TweenSequenceComponent contains a list of _tweens_ (i.e. _actions_) which define an animation script.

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

## Live Template

For saving some time to write Tween classes (derived from TweenBase and TweenListBase) and also to make that process less error prone it is possible to use live templates in Intellij IDEA. Just open in Intellij Settings -> Live Templates. In the list choose Kotlin and press the + button at the top of the list box. Fill in below mentioned fields:

### TweenBase

- Abbreviation: flekstween
- Description: Creates a new Tween Component class for the TweenSequenceSystem in Korge-fleks
- Edit Variables...: Add Expression `decapitalize(DATA)` to variable `LOWER_DATA`
- Template text:

``` kotlin
import com.github.quillraven.fleks.*
import korlibs.korge.fleks.utils.*
import korlibs.math.interpolation.*
import kotlinx.serialization.SerialName
import kotlinx.serialization.Serializable


/**
 * This Tween is used to animate ...
 */
@Serializable @SerialName("$DATA$")
class $DATA$ private constructor(
    var value: Int? = 42,

    override var target: Entity = Entity.NONE,
    override var delay: Float? = null,
    override var duration: Float? = null,
    @Serializable(with = EasingAsString::class) override var easing: Easing? = null
) : TweenBase, Poolable<$DATA$> {
    // Init an existing data instance with data from another one
    override fun init(from: $DATA$) {
        value = from.value

        target = from.target
        delay = from.delay
        duration = from.duration
        easing = from.easing
        // Hint: it is not needed to copy "easing" property by creating new one like below:
        // easing = Easing.ALL[easing::class.toString().substringAfter('$')]
    }

    // Cleanup data instance manually
    // This is used for data instances when they are a value property of a component
    override fun cleanup() {
        value = null

        target = Entity.NONE
        delay = null
        duration = null
        easing = null
    }

    // Clone a new data instance from the pool
    override fun clone(): $DATA$ = pool.alloc().apply { init(from = this@$DATA$ ) }

    // Cleanup the tween data instance manually
    override fun free() {
        cleanup()
        pool.free(this)
    }

    companion object {
        // Use this function to create a new instance of data as value property inside a component
        fun static$DATA$(config: $DATA$.() -> Unit ): $DATA$ =
            $DATA$().apply(config)

        // Use this function to get a new instance of a tween from the pool and add it to the tweens list of a component or sub-list
        fun TweenListBase.$LOWER_DATA$(config: $DATA$.() -> Unit ) { tweens.add(pool.alloc().apply(config)) }

        private val pool = Pool(AppConfig.POOL_PREALLOCATE, "$DATA$") { $DATA$() }
    }
}
```

### TweenListBase

TBD