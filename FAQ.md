The [tutorial](./Tutorial.md) is the best starting point to learn how to make mods for Meme Mayhem. It only covers the very basics though and you may still have many questions about how to turn your idea into a functioning mod. Here we have collected some commonly asked questions from the community. If you can't find your answer here, feel free to ask with [github issues](../issues).

## My mod is not loaded correctly or something is messed up.

This is usually caused by errors in the mod script. Check our [troubleshooting](./Troubleshooting) guide to identify the source of the error. If you are not able to fix the issue yourself, you can create a github issue and attach the `Player.log` file and your entire mod folder in a zip for us to take a look.

## How to set the character's initial attributes/perks?

The tutorial has demonstrated how to set the character's initial emojis and relics. Setting other attributes/perks is very similar. For example:

```lua
attributes = {
    start_gold = 1234,
},
perks = {
    "energy_on_ultimate",
    "heal_on_ultimate",
    "energy_on_start",
},
```

The above gives the character an initial gold of 1234 and 3 perks to start with.

For more character data examples, check out the game's character data published here: https://github.com/MemeMayhem/ModExamples/tree/main/References/CharacterData

## How to modify the character's attributes with perks/relics?

You can use the `modify_attributes` field on perks/relics to modify character attributes. For example:

```lua
modify_attributes = {
    attack = 100,
},
```

The above gives the character +100 attack when the perk/relic is applied.

For more perk/relic data examples, check out the game's perk/relic data here: [PerkData](https://github.com/MemeMayhem/ModExamples/blob/main/References/PerkData.lua.txt) and [RelicData](https://github.com/MemeMayhem/ModExamples/blob/main/References/RelicData.lua.txt).

## How to modify the character's attributes during battle?

Character's attributes can be modified temporarily (resets after battle) or permanently (persists after battle) when you modify them in battle. The mod APIs are different. For example:

```lua
combat_unit:RegisterOnCombatStartCallback(name, function (level, target)
    -- Modify the max health for the current battle.
    combat_unit:ModifyAttribute("health_maximum", 1000, false)
end)
combat_unit:RegisterOnCombatEndCallback(name, function (level, target)
    -- Modify the max health that persists.
    combat_unit.run_instance:ModifySavedPerkDataAttributes("health_maximum", 100)
end)
```

The above code for perks/relics gives the character +1000 temporary max health when battle starts, and +100 permanent max health when battle ends.

## How to implement a perk/relic like flex_quest/Hit the Gym?

You need to use a custom attribute as the counter and modify/track the counter in event callback functions. An example can be found in https://github.com/MemeMayhem/ModExamples/tree/main/Medium-PerkQuest.
