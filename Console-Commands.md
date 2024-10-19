# the Command
If you use the Dev Console mod, PupBase has a command for that mod that you can use. It's **"spawn_slugNPC"**.

# Arguments
This has multiple arguments that it can take.
## Type
This argument allows you to specify exactly what type of pup you want to spawn. It'll list every puptype available and come with three general types. These are:
* Random - Default behavior. Will randomly choose a valid puptype. If available, it'll use spawnweights.
* Mature - Will only spawn puptypes flagged as "Adults". How it picks the adults is similar to Random.
* Child - Will only spawn puptypes not flagged as "Adults". How it picks the children is similar to Random.
## Prioritize
This argument is made for compatibility with Pups+. If the generated pup happens to create a variant, then that variant will take precedence over anything that PupBase does. Otherwise, it'll overwrite anything Pups+ does.
## ID
Allows you to specify the exact ID that the pup will use. For example: using 0.ID.1000 or 0.ID.1001 will give you Artificers' slugpups.
## Tags
These are miscellaneous tags that are used by the dev console mod. These are:
"Voidsea", "Winter", "Ignorecycle", "TentacleImmune", "Lavasafe", "AlternateForm", "PreCycle", "Night"

# Spawn Weight
Although not important for you to know, it's a system that can affect how puptypes spawn if you use the default command. Certain puptypes may be more likely, less likely, excluded, or exclusive to certain regions. By default, normal pups have a higher chance to spawn in Outskirts than other puptypes.
This system doesn't increase the chances of a pup spawning, only the type of pup being selected.