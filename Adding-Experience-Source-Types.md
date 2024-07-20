Although Poscard's Skills has 12 experience source types, modders can add custom ones. Here's a step-by-step guide on how to do that:

## 1. Add Poscard's Skills as a dependency

Open the build.gradle file

Add the following to repositories section

    maven {
        url "https://www.cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }

Add the following to dependencies section

    implementation fg.deobf("curse.maven:poscardsskills-mod_id:version_id")

## 2. Create Your Experience Source Class

You should have a class that looks like this

    public class YourExperienceSource implements ExperienceSource {

        YourExperienceSource(... ) {

            // constructor
        }

        // this one's mandatory
        public static YourExperienceSource fromJsonObject(ResourceLocation location, JsonObject object) {

            // some code
        }

        public static void handlePlayer(Player player) {

            // some code that will give the player xp if the conditions are met
        }    

    }

You can look at the mod source code to get a better idea.

## 3. Attach Your Experience Source to an Event

You need to fire your handlePlayer(Player player) method after an event. You can also use mixins if you want.

    @Mod.EventBusSubscriber
    public class YourModsEvents {

        @SubscribeEvent
        static void onForgeEvent(SomeForgeEvent event) {
    
            Player player = event.getPlayer();

            // some code if necessary

            YourExperienceSource.handlePlayer(player);
        }

    }

## 4. Register Your Experience Source

Add the following code to your main class.

    @Mod(YourMod.ID)
    public class YourMod {

        public static final String ID = "yourmod";

        public YourMod() {

            // mod initializer code

            PoscardsSkills.getXPSourceHandler()
                    .registerType(new ResourceLocation(ID, "your_source"), YourExperienceSource::fromJsonObject, YourExperienceSource.class);
        }

    }

There you have it. Now you can use your experience source type as shown below. There's still another step though.

    {
      "type": "yourmod:your_source",
      "some argument": "some argument",
      "xp": 100
    }

## 5. Add a Translation Key

This one is for rare drops. You want to add a translation key that looks like the example below.

    "rare_drop.yourmod.your_source": "while ..."

When you get a rare drop by that experience source, this message will appear in the chat.

"**RARE DROP!** You found 1x Brilliant Shard while ..."