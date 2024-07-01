Welcome to the PupBase wiki!
This mod is intended for programmers with some experience modding for Rainworld.

# How to register a new PupType
To start using this mod, you need to create a new PupType. This can be done by using the function Register, in `PupManager`. This will require you to create a new `PupType`. You should do this while your mod is initializing.

You'll need to input your mod name and a `SlugcatStats.Name`. You should register your own names because PupBase won't. 
Here's a list of optional arguments that you can add to your PupType.
* Spawn Weight - Sets how frequently your pup will spawn over others. It does not increase the base spawn rate. The higher it is, the more common it'll be, and vice versa. Its default value is 100.
* Food to Hibernate - The minimum required food this type of pup needs to hibernate.
* Max Food - The maximum food this type of pup can store.
* Hide in Menu - Should this pup not be shown in the menu? Primarily intended for pups that use pre-existing campaigns.
* Spawn Modifiers - Allows you to modify your own Spawn Weight based on the region the newly spawned pup is in, and what campaign this takes place in. To use this, you'll have to make a list of `SpawnModifiers`.

