## Creating the Skill File

You need your own data pack or mod to create your own skill. [Simple tutorial on creating data packs, Credits to CRAIY.](https://youtu.be/5GNwW5S0n0s?si=-mO90lFccrzikQ4q)

**(Optional)** Learning JSON format might also help you. [A tutorial I found, Credits to Web Dev Simplified.](https://youtu.be/iiADhChRriM?si=x5-7frTRqz4rMVq1)

Suppose your data pack is named `yourpack` and your skill is named `yourskill`. The key or identifier of your skill will be `yourpack:yourskill`. This will be useful later on. You need to create 2 directories inside your mod or data pack: `poscardsmods/skills`. Create another file named `yourskill.json` inside this directory. This will be your skill file. 

The structure of your pack should look like this:

> data
> > yourpack
> > > poscardsmods
> > > > skills
> > > > > yourskill.json

## Display

A skill has an icon (item) and a background (texture file). They are defined in our skill file as shown.

    {
      "icon": "minecraft:wooden_hoe",
      "background": "minecraft:block/deepslate_bricks"

       ...
    }

Make sure the arguments for icon and background are valid. `minecraft` is the mod id, `wooden_hoe` is an item name, `block/deepslate_bricks` is a texture file name.

## Attributes

Skills provide attribute buffs to players. The higher the level, the stronger the attribute buff is. Each skill has **one** attribute and an amount.
The attribute and the amount are defined in our skill file as shown.

    {
       ...

      "attribute": "generic.attack_damage",
      "amount": "0.1"
    }

If a player has _yourskill_ level 20, they will have _+2 Attack Damage_. The buff is multiplied by the level.

Here is a list of attributes provided by Vanilla, Forge and Poscard's Skills that may help you.
* `minecraft:generic.max_health`
* `minecraft:generic.follow_range` (this one is for mobs)
* `minecraft:generic.knockback_resistance`
* `minecraft:generic.movement_speed`
* `minecraft:generic.flying_speed`
* `minecraft:generic.attack_damage` 
* `minecraft:generic.attack_knockback` 
* `minecraft:generic.attack_speed` 
* `minecraft:generic.armor` 
* `minecraft:generic.armor_toughness` 
* `minecraft:generic.luck` (this does not do anything)  
* `minecraft:zombie.spawn_reinforcements_chance` (this one is for zombies)
* `minecraft:horse.jump_strength` (this one is for horses)
* `forge:swim_speed`
* `forge:name_tag_distance`
* `forge:entity_gravity`
* `forge:reach_distance`
* `forge:attack_range`
* `forge:step_height_addition`
* `poscardsskills:player.chest_luck`
* `poscardsskills:player.wisdom`

## Rewards (optional but recommended)

Rewards can either be an item or game experience. They have a set of integers representing levels they can be claimed at, an item or game experience. 3 examples are shown below.


    {
       ...

      "rewards": [
        {
          "at": [25],
          "itemStack":
          {
            "item": "minecraft:diamond",
            "count": 1
          }
        },
        {
          "from": 30,
          "to": 50,
          "itemStack":
          {
            "item": "minecraft:firework_rocket",
            "count": 2
            "nbt": {
              "Fireworks": {
                "Flight": 3
              }
            }
          }
        },
        {
          "at": [5, 11, 19],
          "xp": 100
        }
      ]
    }

_yourskill_ has 100 game xp as reward at levels 5, 11 and 19; a diamond at level 25; 2 fireworks at every level between 30 and 50 (inclusive). `at` takes an array of integers, `from` and `to` only take one integer and work as an interval. You can also add NBT to item rewards as shown in the second example.

## Skill Recipes (optional but recommended)

Skills can also have custom recipes as their reward. Skill recipes have 1 or 2 inputs and 1 output. 2 example skill recipes are shown below.

    {
       ...

      "recipes": [
        {
          "at": 22,
          "input1": {
            "item": "minecraft:diamond",
            "count": 1
          },
          "input2": {
            "item": "minecraft:emerald",
            "count": 3
          },
          "output": {
            "item": "poscardsskills:brilliant_shard",
            "count": 1
          }
        },
        {
          "at": 33,
          "input1": {
            "item": "poscardsskills:jasper_bricks",
            "count": 1
          },
          "output": {
            "item": "poscardsskills:jasper_brick_stairs",
            "count": 1
          }
        }
      ]
    }

`at` determines the level this recipe will be unlocked at, `input1` and `input2` are the inputs, `output` is the output. A skill recipe does not heve to have `input2`. Both inputs and the output take items with a count as an argument. Item tags are not supported for now.

## Item Requisites (optional)

Poscard's Skills allows users to lock items behind certain skill levels, meaning that players cannot use that item if they aren't some level in some skill. Built-in skills do not use this feature, but custom skills can use it. Item requisites also accept item tags. 2 Examples of item requisites are shown below.


    {
       ...

      "locked_items": [
        {
          "at": 30,
          "item": "minecraft:diamond_sword"
        },
        {
          "at": 35,
          "tag": "minecraft:shovels"
        }
      ]
    }

Players have to have _yourskill_ level 30 to use a diamond sword and _yourskill_ level 35 to use shovels. Keep in mind that the key for item requisites is `locked_items` and `at` takes only 1 integer as an argument.

## Putting It Together

Now that we added everything to our skill, it is time to put it together. Our skill file should look like this.

    {
      "icon": "minecraft:wooden_hoe",
      "background": "minecraft:block/deepslate_bricks",
      "attribute": "generic.attack_damage",
      "amount": "0.1",
      "rewards": [
        {
          "at": [25],
          "itemStack":
          {
            "item": "minecraft:diamond",
            "count": 1
          }
        },
        {
          "from": 30,
          "to": 50,
          "itemStack":
          {
            "item": "minecraft:firework_rocket",
            "count": 2
            "nbt": {
              "Fireworks": {
                "Flight": 3
              }
            }
          }
        },
        {
          "at": [5, 11, 19],
          "xp": 100
        }
      ],
      "recipes": [
        {
          "at": 22,
          "input1": {
            "item": "minecraft:diamond",
            "count": 1
          },
          "input2": {
            "item": "minecraft:emerald",
            "count": 3
          },
          "output": {
            "item": "poscardsskills:brilliant_shard",
            "count": 1
          }
        },
        {
          "at": 33,
          "input1": {
            "item": "poscardsskills:jasper_bricks",
            "count": 1
          },
          "output": {
            "item": "poscardsskills:jasper_brick_stairs",
            "count": 1
          }
        }
      ],
      "locked_items": [
        {
          "at": 30,
          "item": "minecraft:diamond_sword"
        },
        {
          "at": 35,
          "tag": "minecraft:shovels"
        }
      ] 
    }

Well done! Now you have your own skill.