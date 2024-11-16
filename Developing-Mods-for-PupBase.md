Welcome to the PupBase wiki!
This mod is intended for programmers with some experience modding for Rainworld.

# How to register a new PupType
To start using this mod, you need to create a new PupType. This can be done by using the function `Register`, in `PupManager`. You should do this during `OnModsInit`.
When making your own PupType, You'll need to input your mod name and a `SlugcatStats.Name`. You should register your own names because PupBase won't. 
Here's a list of optional arguments that you can add to your PupType. Additionally, from here you can set the PupTypes' `spawnWeight`. You wont be able to modify that anywhere else except when making a new `PupType`.

If you've done things correctly, your new PupType will show up in the mods Registry. If it does, congrats! Now you can use this mod to distinguish between other types of pups.

Here's an example:
```
PupManager.Register(new PupType(Plugin.MOD_NAME, MoreSlugcatsEnums.SlugcatStatsName.Slugpup) { regionModifiers = [new("SU", 1.2f)], adultModule = new PupType.AdultModule(SlugpupNames.SlugpupAdult) });
```

# Using the mod
For the most part, you'll likely be checking if a pup is of your type. However, there may be other circumstances where you'll need to do more than that. This mod has some methods to help you.
## `PupManager`
This is a class that manages all of its currently registered PupTypes. Inside, it contains a lot of generic functions that allow you to access specific information within. 
### Lists
* `GetPupTypeList` - Returns a list of all registered `PupType`.
* `GetPupTypeListName` - Returns a list of all registered `PupType` in `SlugcatStats.Name` form.
* `GetPupTypeListString` - Returns a list of all registered `PupType` in `String` form.
### Getters
* `GetPupType` - Returns the appropriate `PupType` based on the name given.
* `TryGetPupType` - Returns `false` if it can't find the `PupType`. Otherwise, It'll return `true` and outputs the `PupType` found.
* `GetPupTypeFromString` - Returns the appropriate `PupType` based on the string given.
* `TryGetPupTypeFromString` - If the given string contains a name from a `PupType`, it will return `true` and output sthe `PupType` found.
## `PupStateEx`
This class is what you'll be using to access the pups individually assigned `PupType`, located in `PlayerState`. There are a few other variables, but those aren't as important. There are a few functions that you can use to access this.

**NOTE: `pupType` can be null! Build your code accordingly.**
* `PupState` - there are two of these, one in `Player` and one in `PlayerState`. This will grant you access to the pups assigned `PupType`.
* `PupType` - Not to confuse this for the class, this function will skip ahead and return you the pups assigned `PupType`. Used to make code look short and clean.
## `PupType`
This class holds a lot of the important information that this mod will use. It also has a few modules, which you can assign and use to augment how your pup functions.
### Modules
* `RegionModifier` && `CampaignModifier` - They both modify the pups spawn weight based on where they are / what story mode campaign they're in. They both have two tags: `Exclusive` - which prevents all other pups from spawning, and `Unique` - which allows your pup to spawn in only the region/campaign it was set to.
* `AdultModule` - This allows pups to become an adult. You must input your own `SlugcatStats.Name` that's unique from your `PupType`. This is where you can input your own `adultChance`, which is a 0-100 percent chance that a pup will be an adult. 
### Variables
* `customSpawnWeight` && `customAdultChance` - These are both variables that allow you to block the user from customizing.
* `foodToHibernate` && `maxFood` - These are both present in `PupType` and `AdultModule`. This allows you to customize the food of your pups.
There are more variables, but they aren't that important.
# Misc
Other bits of info that you should know.
* You should set your pups' stats in the `SlugcatStats` Constructor.
* The point in which the pup has its PupType generated is in `Player.NPCStats`, before the stats are created.
* `PupManager` blacklists certain IDs, which is something modders can modify.
* If you want to see what PupBase is doing, you can go to `Rain World\BepInEx\LogOutput.log`. If you want to see even more info, enable the debug setting in the remix menu.

If you wish to modify your pup's stats or personality, I highly recommend IL hooking NPCStats. Here's some example code I use.
```
ILCursor statsCurs = new ILCursor(il);
statsCurs.GotoNext(MoveType.After, (Instruction x) => x.MatchStfld<Player.NPCStats>("EyeColor"));
statsCurs.Emit(OpCodes.Ldarg_0);
statsCurs.Emit(OpCodes.Ldarg_1);
statsCurs.EmitDelegate(delegate (Player.NPCStats self, Player player)
{
    if (player.PupType().name == StalkerNames.Stalkerpup)
    {
        //insert pup stats

        AbstractCreature.Personality personality = player.abstractCreature.personality;
        //insert personality stats

        Mathf.Pow(Random.value, 0.25f));
    }
});
```