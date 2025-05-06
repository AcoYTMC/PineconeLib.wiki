There is a chance, you could make your own plushie using the mod, so I guess this page will be a tutorial for that.

## ModBlocks
First, you need to register a block, and a sound, using `PineRegistries`.
In order to register a block, create a package called `init` and an interface named `ModBlocks` inside of `init`. Then, add the following line of code to your `ModBlocks` class.
```java
Block CUSTOM_PLUSH = PineRegistries.registerBlock("custom_plush", new PlushBlock(AbstractBlock.Settings.copy(Blocks.LIGHT_GRAY_WOOL).nonOpaque()));
```
Then, add this method underneath that.
```java
static void init() {
    //
}
```

## ModSounds
Second, you should create an interface, named `ModSounds`; then register a sound.
In order to register a sound, use the following piece of code.
```java
SoundEvent CUSTOM_SOUND = PineRegistries.registerSoundEvent("block.mod_id.custom_sound");
```
Then, copy the `init` method from `ModBlocks`
```java
static void init() {
    //
}
```

## Registering the Features
To actually add your features to the game, you need to call the `init` methods that are inside your classes.
This can be done by adding these lines to you `onInitialize` method inside your main class, which can be achieved like so;
```java
public void onInitialize() {
    PineLib.init(MOD_ID);
    
    ModBlocks.init();
    ModSounds.init();
}
```

## Making the Plush Honkable
In order to make your plush honkable, currently, you need to make a `PlushBlockMixin` and inject into the `getSound` method.
The code to do that would look like this:
```java
@Mixin(PlushBlock.class)
public class PlushBlockMixin {
    @Inject(method = "getSound", at = @At("HEAD"), cancellable = true)
    private static void getSound(BlockState state, CallbackInfoReturnable<SoundEvent> cir) {
        if (state.isOf(ModBlocks.CUSTOM_PLUSH)) {
            cir.setReturnValue(ModSounds.CUSTOM_SOUND);
        }
    }
}
```