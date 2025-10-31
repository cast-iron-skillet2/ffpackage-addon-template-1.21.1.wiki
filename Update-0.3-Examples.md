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
To help make the process more familiar to anyone with prior modding experience, making a custom catalog tab is very similar to making a custom creative tab, the main difference being you're putting shops in your tab instead of items, so lets get started!

```java
    // The registry for catalog tabs
    public static final DeferredRegister<CatalogTab> CATALOG_TABS =
            DeferredRegister.create(FFPRegistries.CATALOG_TABS, FFPExample.MODID);

    public static final Supplier<CatalogTab> EXAMPLE_TAB = CATALOG_TABS.register("example_tab", () -> CatalogTab.builder()
            .displayName(Component.literal("Example Tab"))
            .icon(() -> new ItemStack(Any item))
            // You can add custom tab sprites! Use the base mod tab sprite as a base :)
            //.tabSprite(ResourceLocation.tryBuild(MODID, "catalog/catalog_tab_unselected"), ResourceLocation.tryBuild(MODID, "catalog/catalog_tab_selected"))
            .tabShops(output -> {
                output.accept(FFPCatalogShops.BUDGET_TECH); // Base mod shops can be added to custom tabs too
                output.accept(ExampleCatalogShops.EXAMPLE_SHOP);
            }).build());
```

And make sure you fully register your tab registry class like so!

```java
    public ExampleMod(IEventBus modEventBus, ModContainer modContainer) {
        ExampleCatalogTabs.CATALOG_TABS.register(modEventBus);
    }
```

### Custom Catalog Shops
-----

Registering custom shops is similar to registering custom tabs, though adding items to your shop is a very different process!
To get started, lets create the registry class for your shops!

```java
    // The registry for catalog shops
    public static final DeferredRegister<CatalogTabShop> CATALOG_SHOPS =
            DeferredRegister.create(FFPRegistries.TAB_SHOPS, FFPExample.MODID);

    public static final Supplier<CatalogTabShop> EXAMPLE_SHOP = register("example_shop", (builder) -> builder
            .title(Component.literal("Example Shop"))
            // You can add custom tab sprites! Use the base mod tab sprite as a base :)
            //.tabSprite(ResourceLocation.tryBuild(MODID, "catalog/catalog_shop_blue_unselected"), ResourceLocation.tryBuild(MODID, "catalog/catalog_shop_blue_selected"))
            .shopItems((arr) -> {
                arr.add(PurchaseSys.createItem(ExampleItemRegistry.BAG_FREDDY_HEAD, 1, "Example shop item"));
                arr.add(PurchaseSys.createItem(ExampleItemRegistry.BAG_FREDDY_TORSO, 2, 4, "Example shop item that gives 4 items"));
                arr.add(PurchaseSys.createItem(ExampleItemRegistry.BAG_FREDDY_LEGS, 3, "Example shop item"));
                arr.add(PurchaseSys.createItem(ExampleItemRegistry.BAG_FREDDY_FEET, 4, "Example shop item"));
                arr.add(PurchaseSys.createItem(FFPItemRegistry.RUBY, 5, "Example existing item"));
            })
            .build());

    // Just to make it easier
    public static Supplier<CatalogTabShop> register(String id, Consumer<CatalogTabShop.Builder> consumer) {
        return CATALOG_SHOPS.register(id, () -> {
            var builder = CatalogTabShop.builder(id);
            consumer.accept(builder);
            return builder.build();
        });
    }
```

Now, properly register it like so and you should be finished!

```java
    public ExampleMod(IEventBus modEventBus, ModContainer modContainer) {
        ExampleCatalogShops.CATALOG_SHOPS.register(modEventBus);
    }
```