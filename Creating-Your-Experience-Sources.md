## Creating the Experience Source File

You want to create another directory called `xp_sources` inside `poscardsmods`. Then add your JSON file inside `xp_sources`. Suppose your skill has the key `yourpack:yourskill`. 

Your file structure should look like this:

> data
> > yourpack
> > > poscardsmods
> > > > skills
> > > > > yourskill.json

> > > > xp_sources
> > > > > yourskill.json

This file will define the ways that players can gain _yourskill_ XP.

Open this file and copy-paste the code given below.

    {
      "values": [

      ]
    }

You will put your experience sources in the `values` array.

## Experience Source Types

There are 12 built-in experience source types whose formats are explained below.

### Break Block 

Gain xp by breaking blocks. Placing the same blocks gives the players _debt_ which makes the player unable to gain xp until they break the same blocks again. This exists to prevent quick xp farming.

This type accepts both blocks and tags. Although not recommended, you can pass in `"ALL"` as block or tag argument to make the experience source include all blocks. 2 examples are shown below.

    {
      "type": "poscardsskills:break_block",
      "tag": "minecraft:coal_ores",
      "xp": 8
    }
***
    {
      "type": "poscardsskills:break_block",
      "block": "minecraft:oak_planks",
      "xp": 3
    }

**State Properties**

Some blocks in Minecraft have properties such as direction or age. Properties can be defined in break block experience sources so that the player only gains xp if the property conditions are met. 2 examples of defining properties are shown below.

    {
      "type": "poscardsskills:break_block",
      "block": "minecraft:carrots",
      "properties": "[age=7]",
      "xp": 15
    }
***
    {
      "type": "poscardsskills:break_block",
      "block": "minecraft:cocoa",
      "properties": "![age=0]",
      "xp": 18
    }

The format is the same with `/setblock` and `/fill` commands. You can also add `!` at the beginning to invert the condition.

### Brew Potion

Gain xp by brewing potions using the brewing stand. This type includes all potions so adding just one to your skill is enough. An example is shown below.

    {
      "type": "poscardsskills:brew_potion",
      "xp": 50
    }

The earned xp is multiplied by the amount of ingredients used in the potion. Suppose you are making a Splash potion of Speed II `Ingredients: nether wart, sugar, glowstone dust, gunpowder. A total of 4`. You'll gain `50 x 4 = 200` xp.

### Consume Item, Craft Item, Smelt Item, Fish

These are 4 different types that work with items and share the same format.
* **Consume Item:** Gain xp by consuming items. 
* **Craft Item:** Gain xp by crafting items. You need to pass the crafting result as the item argument, not the ingredients.
* **Smelt Item:** Gain xp by consuming items. You need to pass the smelting result as the item argument, not the ingredient.
* **Fish:** Gain xp by fishing.

These types both accept items and item tags. You can even pass in `"ALL"` as item or tag argument to make the experience source include all items. One example for each is shown below. **These all share the same format.**

    {
      "type": "poscardsskills:consume_item",
      "item": "minecraft:golden_apple",
      "xp": 100
    }
***
    {
      "type": "poscardsskills:craft_item",
      "tag": "minecraft:wooden_stairs",
      "xp": 10
    }
***
    {
      "type": "poscardsskills:smelt_item",
      "item": "minecraft:iron_ingot",
      "xp": 80
    }
***
    {
      "type": "poscardsskills:fish",
      "item": "ALL",
      "xp": 15
    }

### Enchant Item

Gain xp by enchanting items at an enchanting table. This type includes all items so adding just one to your skill is enough. An example is shown below.

    {
      "type": "poscardsskills:enchant_item",
      "xp": 30
    }

The earned xp is multiplied by the levels required at the enchanting table. Suppose you have 15 bookshelves around your enchanting table and chose the enchantments at the bottom `requires 30 levels`. You will gain `30 x 30 = 900` xp.

### Kill Entity

Gain xp by killing entities. This type both accepts entities and entity tags. Although not recommended, you can pass in `"ALL"` as entity or tag argument to make the experience source include all entities. 2 examples are shown below.

    {
      "type": "poscardsskills:kill_entity",
      "tag": "poscardsskills:common_enemies",
      "xp": 50
    }
***
    {
      "type": "poscardsskills:kill_entity",
      "entity": "minecraft:enderman",
      "xp": 150
    }

### Open Chest

Gain xp by opening loot chests. This type takes either a (loot table) file location or `"ALL"` as an argument. You can find loot table files at vanilla data directory. An example is shown below.

    {
      "type": "poscardsskills:open_chest",
      "lootTable": "minecraft:chests/village/village_armorer",
      "xp": 75
    }

### Unlock Advancement

Gain xp by unlocking advancements. This type takes either an (advancement) file location or `"ALL"` as an argument. You can find advancement files at vanilla data directory. An example is shown below.

    {
      "type": "poscardsskills:unlock_advancement",
      "advancement": "minecraft:husbandry/throw_trident",
      "xp": 1500
    }

### Use Anvil

Gain xp by enchanting items via anvil. This type includes all items so adding just one for your skill is enough. An example is shown below.

    {
      "type": "poscardsskills:use_anvil",
      "xp": 100
    }

The earned xp is multiplied by the enchantment value of the second input. In most anvil uses, the player will gain 2 to 5 times the defined xp, so a total of `200-500` xp.

### Visit Structure

Gain xp by visit structures. Players cannot gain xp by visiting structures they have already visited. This is to prevent quick xp farming. 

The type both accepts structures and structure tags. You can also pass in `"ALL"` as structure or tag argument. 2 examples are shown below.

    {
      "type": "poscardsskills:visit_structure",
      "structure": "minecraft:ocean_monument",
      "xp": 2800
    }
***
    {
      "type": "poscardsskills:visit_structure",
      "tag": "minecraft:ocean_ruin",
      "xp": 300
    }

## Putting It Together

Now that you know the format of experience sources, it's time to add them to our experience source file. An example file is shown below.

    {
      "values": [
        {
          "type": "poscardsskills:break_block",
          "tag": "minecraft:coal_ores",
          "xp": 8
        },
        {
          "type": "poscardsskills:fish",
          "item": "ALL",
          "xp": 15
        },
        {
          "type": "poscardsskills:open_chest", 
          "lootTable": "minecraft:chests/village/village_armorer",
          "xp": 75
        },
        {
          "type": "poscardsskills:visit_structure",
          "tag": "minecraft:ocean_ruin",
          "xp": 300
        }
      ]
    }

Keep in mind that there's no limit on how many experience sources a skill can have.