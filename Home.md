Welcome to the PupBase wiki!
This mod is intended for programmers with some experience modding for Rainworld.

# How to register a new PupType
To start using this mod, you need to create a new PupType. This can be done by using the function Register, in `PupManager`. This will require you to create a new `PupType`. You should do this while your mod is initializing.

You'll need to input your mod name and a `SlugcatStats.Name`. You should register your own names because PupBase won't. 
Here's a list of optional arguments that you can add to your PupType.
* `spawnWeight` - Sets how frequently your pup will spawn over others. It does not increase the base spawn rate. The higher it is, the more common it'll be, and vice versa. Its default value is 100.
* `foodToHibernate` - The minimum required food this type of pup needs to hibernate.
* `maxFood` - The maximum food this type of pup can store.
* `hideInMenu` - Should this pup not be shown in the menu? Primarily intended for pups that use pre-existing campaigns.
* `allowSpawningInArena` - Intended for those who use a custom campaign, and wish to prevent users from allowing this pup from spawning in Arena.
* `disableCustomSpawnWeight` - Intended for those who use a custom campaign, and wish to prevent users from modifying its spawn weight.
* `spawnModifiersList` - Allows you to modify your own Spawn Weight based on the region the newly spawned pup is in, and what campaign this takes place in. To use this, you'll have to make a list of `SpawnModifiers`.

If you've done things correctly, your new PupType will show up in the mods Registry. If it does, congrats! Now you can use this mod to distinguish between other types of pups.

# Using the mod
For the most part, you'll likely be checking if a pup is of your type. However, there may be other circumstances where you'll need to do more than that. This mod has some resources here to help you.
## `PupManager`
This is a class that manages all of its currently registered PupTypes. Inside, it contains a lot of generic functions that allow you to access specific information within. 
### Lists
* `GetPupTypeList` - Returns a list of all registered `PupTypes`
* `GetPupTypeListName` - Returns a list of all registered `PupTypes` in `SlugcatStats.Name` form.
* `GetPupTypeListString` - Returns a list of all registered `PupTypes` in `String` form.
### Getters
* `GetPupType` - Returns the appropriate `PupType` based on the name given.
* `TryGetPupType` - Returns `false` if it can't find the `PupType`. Otherwise, It'll return `true`. Can also output the `PupType` found.
* `TryGetPupTypeFromString` - If the given string contains a PupTypes name, it will return `true` and output the `PupType` found.
### Misc
* `Register` - Registers a PupType to PupManager.
* `GenerateType` - Generates a new PupType based on the creature given.
## `PupStateEx`
This class is what you'll be using to access the pups assigned `PupType`, located in `PlayerState`. There are a few functions that you can use to access this.
* `PupState` - there are two of these, one in `Player` and one in `PlayerState`. This will grant you access to the pups `PupType`.
* `PupType` - Not to confuse this for the class, this function will skip ahead and return you the pups assigned `PupType`. Used to make code look cleaner. But aside from that, it's not necessary.
## `PupType`
Although this class was designed to contain stats, it does have a few functions of its own.
* `CalculateWeight` - Primarily used in the process of generating PupTypes. It calculates its true spawn weight based on what region it's in, and what campaign it's in, using all of the spawn modifiers listed in `PupType`.
* `SpawnModifiersToString` - lists all spawn modifiers in string form.
### `SpawnModifiers`
This special class allows you to change how frequently your pups will spawn based on what region or campaign it's in.
* `str` - Can represent either the region ID or the name of the campaign the pup is in.
* `type` - 0 = Campaign, 1 = Region.
* `multiplier` - How much this modifier will multiply its spawn weight.
* `exclusive` - A tag used to make this specific campaign/region only allow your kind of pup. If another PupType has this exclusive tag in the same region as this is used in, they'll both spawn.
* `unique` - Make this kind of pup only spawn in this campaign/region.
# Misc
Other bits of info that you should probably know.
* You should set your pups' stats in the `SlugcatStats` Constructor.
* The point in which the pup has its PupType generated is in `Player.NPCStats`
* `PupManager` blacklists certain IDs, which you can modify.