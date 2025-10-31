### Overview
-----
Welcome to the FFPackage add-on wiki, this wiki will help you with the FFPackage add-on implementation so you can make your own add-on for the Fazbear Franchise Package Mod! So, lets get started. First, you have to add [Veil](https://github.com/FoundryMC/Veil/wiki), [Refraction](https://github.com/Clockwork-Interactive/RefractionAPI-MC), and FFP as mod dependencies, I recommend doing this through [Modrinth's maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) repository, or you can look in the example add-on to see how dependencies are added there.

### Custom Plush Suits
-----
To create your own custom animatronic suits, first you need to register the animatronic suit through the `SUIT_REGISTRY` like so!
You also need an animatronic suit model, check the "example_suit_bbmodel" file in the add-on example for a template animatronic suit for ENDO-01, however if you're creating a custom ENDO then the proportions can be adjusted to fit the endo! And make sure you don't leave out the ear groups, even if your animatronic suit wont have moving ears like Bonnie's, the game will crash if you exclude the group

```java
// The registry for suits
    public static final DeferredRegister<AnimatronicSuit> SUITS =
            DeferredRegister.create(FFPRegistries.SUIT_REGISTRY, "your mod ID here");

    // Here's where you register your suits, first you define the model like so, and then you register
    // the normal, damaged, and withered textures, for the withering system the suits have
    public static final Supplier<AnimatronicSuit> EXAMPLE_SUIT = SUITS.register("example_suit", () ->
            new AnimatronicSuit(new ExampleSuitModel<>(ExampleSuitModel.createBodyLayer().bakeRoot()),
                    FFPExample.resource("textures/model/example_suit.png"), FFPExample.resource("textures/model/example_suit_damaged.png"), FFPExample.resource("textures/model/example_suit_withered.png")));
```

And now you can create your plush suit items using the suit registry, if you need help with registering items, then check the [Neoforge docs](https://docs.neoforged.net/docs/1.21.1/items/)

```java
    // Example registries for suit head
    public static final DeferredItem<Item> EXAMPLE_SUIT_HEAD = register("example_suit_head", () ->
            new PlushSuitItem(ExampleSuitRegistry.EXAMPLE_SUIT, "Your armor materials here",
                    ArmorItem.Type.HELMET, new Item.Properties()));
```

And that's it for now in terms of add-on implementation, but you can also do stuff like creating custom ENDO's by making your entity extend the `Endo01` class, or custom arcade machines by looking at the GUI code for the Midnight Motorist arcade machine, the possibilities are limitless! So have fun!