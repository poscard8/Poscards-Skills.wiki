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

You can look at `SkillData` and `SkillInstance` classes in the source code to see how additional rewards are utilized.