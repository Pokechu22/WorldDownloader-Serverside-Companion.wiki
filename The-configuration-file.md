The main way to use this plugin is to set the values you want in your configuration file.  After editing the configuration, you can reload it by running the command `/wdl reload`.

Note that ops and users with certain permissions can download regardless of the values in the configuration file.

## The default configuration

[This](https://github.com/Pokechu22/WorldDownloader-Serverside-Companion/blob/master/src/main/resources/config.yml) is the default configuration used, and also contains documentation on what each value means.

```yml
# WorldDownloader Serverside Companion configuration file.
# 
# There are permissions that override each of these settings, by the name
# of "wdl.overrideXXX".  They are given to ops by default.

wdl:
  # Mode used for WDL-specific logging.  Valid options are 'none' (disables
  # WDL-specific log files), 'individual' (files dated as vanilla minecraft
  # does, per server-start and day), and 'combined' (only 1 log file, which
  # contains all of the data).  Regardless of this setting, the plugin logs
  # to the global server log.  Plugin-specific logs are found in the server
  # logs folder, subfolder 'WDL'.
  logMode: individual
  
  # Whether the client can use features of WDL that are from newer versions
  # than this plugin is aware of (essentially, this provides a default that
  # is used with unrecognized features).
  canDoNewThings: true
  
  # Whether players are allowed to download the world in general.  If false
  # they aren't allowed (the mod is fully disabled).
  canDownloadInGeneral: true
  
  # The distance from a player that WDL can save chunks.  Use this to limit
  # the area a player can download.  If set to -1, the value for the server
  # in the server config ("view-distance") is used.  HOWEVER, this does not
  # apply when a player is allowed to cache chunks.  When the below setting
  # is set to true, this value is ignored!  (In which case the server value
  # ("view-distance") is used.)
  saveRadius: -1
  
  # Whether a player can cache chunks as they move.  In essence, this means
  # that if the value is true, the player can download the entire map while
  # moving about, but if false, the player will only save the nearby chunks
  # when they stop download.  This doesn't really stop a player from saving
  # the entire map (they could still combine the parts if they wanted), but
  # it will be far harder for a player to do so.  IMPORTANT: If this is set
  # to true, the saveRadius setting is IGNORED!
  canCacheChunks: true
  
  # Whether or not a player can save entities in the map.  This controls if
  # a player can save the location, appearance, inventory contents, and any
  # other information about an animal, monster, or other thing.
  canSaveEntities: true
  
  # Whether a player can save all tile entities as they move about the map.
  # Tile entities (officially, "Block Entities") store additional meta-data
  # for blocks, such as sign text, chest items, and banner patterns.  There
  # are two types that matter to WDL: Ones that have their data sent to the
  # client automatically (such as signs and banners) and ones that need the
  # player to manually open them (containers, such as chests).  For the 2nd
  # group, the setting "wdl.canSaveContainers" must also be true for saving
  # to be allowed. 
  canSaveTileEntities: true
  
  # Whether a player can save containers that require opening to save their
  # contents, such as chests.  For this setting to be meaningful, the value
  # of "wdl.canSaveTileEntities" must be true.  
  canSaveContainers: true
  
  # Whether entity tracking ranges should be sent to the player.  These are
  # obtained from spigot's settings if spigot is installed.  WDL needs this
  # data to correctly identify wheter an entity just went out of a player's
  # range or if it was killed.  If the value is set to false, or the server
  # doesn't use spigot, WDL uses Minecraft's default values.  (These ranges
  # are set in spigot.yml.  Look for entity-tracking-range in the per-world
  # settings.)  If the player cannot save entities, this data is ignored.
  sendEntityRanges: true

  # Per-world configuration goes here.  If a value isn't specified in world
  # world configuration, it uses the default values above.  World names are
  # based off of the folder name.
  per-world: 
  # Example is below.
  #
  #  someMinigameWorld: 
  #    canDownloadInGeneral: false
```

## Per-world configuration

You can use this plugin to adjust values for a single world.  For instance, it can be used to deny downloading in the hub world but allow it in all other worlds, or deny downloading in all worlds but one.

To use per-world configuration, first set the values you want for all unspecified worlds in the main configuration.  Then, for each world you want to edit, put the world's name under the `per-world` key, and then put the world's information below.  You don't need to specify every property; the default ones will be used if unspecified.

Note that for the name depends on the dimension; if in the end, add `_the_end` to the name of the world; if in the nether, add `_nether` to the end of the name.  Basically, it's the same name you would see in the server folder itself.

### Examples

#### Allow downloading in all worlds but `hub`

```yml
wdl: 
  # Regular config, with all values set to true.
  logMode: individual
  canDoNewThings: true
  canDownloadInGeneral: true
  saveRadius: -1
  canCacheChunks: true
  canSaveEntities: true
  canSaveTileEntities: true
  canSaveContainers: true
  sendEntityRanges: true

  # This is the important part:
  per-world: 
    hub: 
      canDownloadInGeneral: false
```

#### Don't allow downloading in any worlds except for `survival`

```yml
wdl: 
  # Regular config, with all canDownloadInGeneral set to false
  # and everything else set to true.  You could set everything else
  # to false, but it wouldn't make a difference (if canDownloadInGeneral
  # is false, all other values are treated as if false); and if
  # everything else were false it would require overriding each value.
  logMode: individual
  canDoNewThings: true
  canDownloadInGeneral: false
  saveRadius: -1
  canCacheChunks: true
  canSaveEntities: true
  canSaveTileEntities: true
  canSaveContainers: true
  sendEntityRanges: true

  # This is the important part:
  per-world: 
    survival_world:
      canDownloadInGeneral: true
    # Required to allow saving the nether and the end -- not done automatically!
    survival_world_nether:
      canDownloadInGeneral: true
    survival_world_the_end:
      canDownloadInGeneral: true
```