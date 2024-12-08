# `PupManager`
This is a class that manages all of its currently registered PupTypes. Inside, it contains a lot of generic functions that allow you to access specific information within. 
## Lists
* `GetPupTypeList` - Returns a list of all registered `PupType`.
* `GetPupTypeListName` - Returns a list of all registered `PupType` in `SlugcatStats.Name` form.
* `GetPupTypeListString` - Returns a list of all registered `PupType` in `String` form.
## Getters
* `GetPupType` - Returns the appropriate `PupType` based on the name given.
* `TryGetPupType` - Returns `false` if it can't find the `PupType`. Otherwise, It'll return `true` and outputs the `PupType` found.
* `GetPupTypeFromString` - Returns the appropriate `PupType` based on the string given.
* `TryGetPupTypeFromString` - If the given string contains a name from a `PupType`, it will return `true` and output sthe `PupType` found.
# `PupStateEx`
This class is what you'll be using to access the pups individually assigned `PupType`, located in `PlayerState`. There are a few other variables, but those aren't as important. There are a few functions that you can use to access this.

**NOTE: `pupType` can be null! Build your code accordingly.**
* `PupState` - there are two of these, one in `Player` and one in `PlayerState`. This will grant you access to the pups assigned `PupType`.
* `PupType` - Not to confuse this for the class, this function will skip ahead and return you the pups assigned `PupType`. Used to make code look short and clean.
# `PupType`
This class holds a lot of the important information that this mod will use. It also has a few modules, which you can assign and use to augment how your pup functions.
## Modules
* `RegionModifier` && `CampaignModifier` - They both modify the pups spawn weight based on where they are / what story mode campaign they're in. They both have two tags: `Exclusive` - which prevents all other pups from spawning, and `Unique` - which allows your pup to spawn in only the region/campaign it was set to.
* `AdultModule` - This allows pups to become an adult. You must input your own `SlugcatStats.Name` that's unique from your `PupType`. This is where you can input your own `adultChance`, which is a 0-100 percent chance that a pup will be an adult. 
## Variables
* `customSpawnWeight` && `customAdultChance` - These are both variables that allow you to block the user from customizing.
* `foodToHibernate` && `maxFood` - These are both present in `PupType` and `AdultModule`. This allows you to customize the food of your pups.
There are more variables, but they aren't that important.