## 1. Creating the File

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

## 2a. Modifying the Skill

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

## 2b. Modifying Experience Sources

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
