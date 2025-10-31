### Custom Plush Suits
-----
To create your own custom animatronic suits, first you need to register the animatronic suit through the `SUIT_REGISTRY` like so!
You also need an animatronic suit model, check the "example_suit_bbmodel" file in the add-on example for a template animatronic suit for ENDO-01, however if you're creating a custom ENDO then the proportions can be adjusted to fit the endo! And make sure you don't leave out the ear groups, even if your animatronic suit wont have moving ears like Bonnie's, the game will crash if you exclude the group

```java
    // The registry for suits
    public static final DeferredRegister<AnimatronicSuit> SUITS =
            DeferredRegister.create(FFPRegistries.SUIT_REGISTRY, "your mod ID here");

    // Here's where you register your suits, set your clean, damaged, and withered textures here!
    public static final Supplier<AnimatronicSuit> EXAMPLE_SUIT = SUITS.register("example_suit", () ->
            new AnimatronicSuit(ResourceLocation.tryBuild(MODID, "textures/model/example_suit_clean.png"),
                    ResourceLocation.tryBuild(MODID, "textures/model/example_suit_damaged.png"),
                    ResourceLocation.tryBuild(MODID, "textures/model/example_suit_withered.png")));
```

And now you can create your plush suit items using the suit registry, if you need help with registering items, then check the [Neoforge docs](https://docs.neoforged.net/docs/1.21.1/items/)

First make a custom PlushSuitItem class that implements IPlushSuit, the main thing here is the `getModel()` method, if you need help with setting up model layers, then go read the [Neoforge docs](https://docs.neoforged.net/docs/1.21.4/entities/renderer#registering-a-layer-definition) for help, or look in the example add-ons `ExampleModelLayers` class

```java
public class ExampleSuitItem extends PlushSuitItem implements IPlushSuit {
    public ExampleSuitItem(Supplier<AnimatronicSuit> animatronicSuit, Holder<ArmorMaterial> material, Type type, Properties properties) {
        super(animatronicSuit, material, type, properties);
    }

    // Now here's where you register your model
    @Override
    public Function<EntityModelSet, Object> getModel() {
        return set -> new ExampleSuitModel<>(set.bakeLayer(ExampleModelLayers.EXAMPLE_SUIT));
    }
}
```

Once you have your plush suit item class, you can now register your suit item pieces like you would regular armor

```java
    // Example registries for suit head
    public static final DeferredItem<Item> EXAMPLE_SUIT_HEAD = register("example_suit_head", () ->
            new ExampleSuitItem(ExampleSuitRegistry.EXAMPLE_SUIT, ExampleArmorMaterials.EXAMPLE_SUIT,
                    ArmorItem.Type.HELMET, new Item.Properties()));
```
### Custom Catalog Tabs
-----

### Custom Catalog Shops
-----