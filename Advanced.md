## Modifying an Existing Skill

### 1. Creating the File

Suppose you're trying to modify the skill `poscardsskills:mining`.

You will need to create a `poscardsskills` directory in your data pack/mod. Your file structure should look like this:

> data
> > yourpack
> > > some files...

> > poscardsskills
> > > poscardsmods
> > > > skills
> > > > > mining.json

> > > > xp_sources
> > > > > mining.json

### 2a. Modifying the Skill

If you're trying to add new rewards, recipes, item requisites to an existing skill, your file should like the one below. This will not change the attribute, icon or background of the skill or remove existing recipes, rewards, etc.

    {
      ...

      "rewards": [
        
        ...  
      ],
      "recipes": [
        
        ...  
      ],
      "locked_items": [
        
        ...  
      ]
    }

However, if you're trying to **overwrite** the skill, you have to add `"replace": true` to your file.

    {
      "replace": true,
      "icon": "...",
      "background": "...",
      "attribute": "...",
      "amount": some number,
      "rewards": [
        
        ...  
      ],
      "recipes": [
        
        ...  
      ],
      "locked_items": [
        
        ...  
      ]
    }

### 2b. Modifying Experience Sources

If you're trying to add new experience sources to an existing skill, your file should look like this:

    {
      "values": [

        ...
      ] 
    }

However, if you're trying to **overwrite** the existing ones, you have to add `"replace": true` to your file.

    {
      "replace": true,
      "values": [

        ...
      ]
    }

## Additional Rewards

There are additional rewards a skill can have. They don't do anything by themselves but they can be utilized by modders. They are added in the skill file as shown below.

    {
      ...

      "additional": [
        {
          "at": 26,
          "key": "some_reward"
        }
      ]
    }

### Translation Key

Additional rewards may also need a translation key that looks like the example below.

    "additional.some_reward" : "Some Reward"

You can look at SkillData and SkillInstance classes in the source code to see how additional rewards are utilized.

## Adding Custom Experience Source Types

Although Poscard's Skills has 12 experience source types, modders can add custom ones. Here's a step-by-step guide on how to do that:

### 1. Add Poscard's Skills as a dependency

Open the `build.gradle` file

Add the following to `repositories` section

    maven {
        url "https://www.cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }

Add the following to `dependencies` section

    implementation fg.deobf("curse.maven:poscardsskills-mod_id:version_id")

### 2. Create Your Experience Source Class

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

### 3. Attach Your Experience Source to an Event

You need to fire your `handlePlayer(Player player)` method after an event. You can also use mixins if you want.

    @Mod.EventBusSubscriber
    public class YourModsEvents {
 
        @SubscribeEvent
        static void onForgeEvent(SomeForgeEvent event) {
        
            Player player = event.getPlayer();

            // some code if necessary

            YourExperienceSource.handlePlayer(player);
        }

    }

### 4. Register Your Experience Source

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

### 5. Add a Translation Key

This one is for rare drops. You want to add a translation key that looks like the example below.

    "rare_drop.yourmod.your_source": "while ..."

When you get a rare drop by that experience source, this message will appear in the chat.

"**RARE DROP!** You found _1x Brilliant Shard_ while ..."