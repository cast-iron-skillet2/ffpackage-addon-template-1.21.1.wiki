### Overview
-----
Welcome to the FFPackage add-on wiki, this wiki will help you with the FFPackage add-on implementation so you can make your own add-on for the Fazbear Franchise Package Mod! So, lets get started. First, you have to add [Veil](https://github.com/FoundryMC/Veil/wiki), [Refraction](https://github.com/Clockwork-Interactive/RefractionAPI-MC), and FFP as mod dependencies, I recommend doing this through [Modrinth's maven](https://support.modrinth.com/en/articles/8801191-modrinth-maven) repository, or you can look in the example add-on to see how dependencies are added there.

### Custom Plush Suits
-----
To create your own custom animatronic suits, first you need to register the animatronic suit through the `SUIT_REGISTRY` like so

```java
// The registry for suits
    public static final DeferredRegister<AnimatronicSuit> SUITS =
            DeferredRegister.create(FFPRegistries.SUIT_REGISTRY, FFPExample.MODID);

    // Here's where you register your suits, first you define the model like so, and then you register
    // the normal, damaged, and withered textures, for the withering system the suits have
    public static final Supplier<AnimatronicSuit> BAG_FREDDY_SUIT = SUITS.register("bag_freddy_suit", () ->
            new AnimatronicSuit(new BAGFreddySuitModel<>(BAGFreddySuitModel.createBodyLayer().bakeRoot()),
                    FFPExample.resource("textures/model/bag_freddy.png"), FFPExample.resource("textures/model/bag_freddy.png"), FFPExample.resource("textures/model/bag_freddy.png")));
```