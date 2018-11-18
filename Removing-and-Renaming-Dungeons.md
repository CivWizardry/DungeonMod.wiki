DungeonMod was not designed with renaming and deleting dungeons in mind, but it's structure is simple enough that you can do it manually without risk. It doesn't store the names of dungeons in the server files or elsewhere, so as long as you get every occourance, it should work transparently.

**These instructions should be preformed on a server that is not running. PREFORM THESE INSTRUCTIONS ON A LIVE SERVER AT YOUR OWN RISK**

1. CREATE A BACKUP OF THE ENTIRE SERVER FOLDER
2. Replace/remove any occourances of the old name in the config file with the new name.
3. Rename the folder in the root server directory named `dungeon_[OLDNAME]` to `dungeon_[NEWNAME]`

Players inside the dungeon will be automatically moved to the renamed version through the magic of bukkit, however beware of interactions between other plugins that keep track of worlds, such as prisonpearl.