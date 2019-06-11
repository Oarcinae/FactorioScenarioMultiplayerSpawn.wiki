## Map Generation Settings
The best experience is typically low frequency, large and rich resources. Anything close to the default rail world preset often works.

~~Keep in mind there is a bug with `--map-settings` which means you can't change evolution or pollution options when launching from the command line. https://forums.factorio.com/viewtopic.php?f=182&t=67813~~
This has been fixed in 0.17.48!

## Configuration

Look in config.lua for some controls over the different modules.  
Not all configurations have been fully tested so modify at your own risk.

Resource & terrain map configuration should be done at launch or using --map-gen-settings.
Use the examples in the example folder if you want my take on map/resource/enemy gen.

## Important Settings

### Welcome Messages
These settings you'll definitely want to change. Customize them to whatever text you want.
WELCOME_MSG_TITLE
WELCOME_MSG
SERVER_MSG
SCENARIO_INFO_MSG
CONTACT_MSG


### ENABLE_VANILLA_SPAWNS
This changes the default spawn method. If this is FALSE, you spawn in a random location with a small fixed set of resources. If this is TRUE, a set of starting points is created at the start of the game and then players are assigned to normal "vanilla" style starting areas.
This settings has one of the biggest effects on the game feel. It also has a lot of other dependent settings like number of vanilla spawns generated and other things.

### FRONTIER_ROCKET_SILO_MODE
If this is TRUE, rocket silos are only allowed in certain areas of the map. Depending on the settings, they may already be built and players will not be able to build their own.

### SILO_ISLANDS_MODE
If this is TRUE, the island map gen preset is used. This only works with ENABLE_VANILLA_SPAWNS and FRONTIER_ROCKET_SILO_MODE enabled. The end result is every starting area gets it's own island, and rocket silos are only allowed on certain islands.
(This was known as "Boogaloo Islands" when I initially launched this.

### Soft Mods
I have several "soft mods" that are nice to have features that are commonly found as stand-alone mods. These can be enabled
ENABLE_UNDECORATOR
ENABLE_TAGS
ENABLE_LONGREACH
ENABLE_AUTOFILL
ENABLE_LOADERS

### ENABLE_REGROWTH
This tracks all the map chunks, and every hour, unused chunks will be deleted. Unused means no player activity, no player buildings, no pollution. This helps keep map size down.

### ENABLE_ABANDONED_BASE_REMOVAL
Highly recommended feature for any public server. All players that leave within 15 minutes of starting have their starting area deleted (assuming no other players are using it.). Helps stop randoms filling up map area.

### LOCK_GOODIES_UNTIL_ROCKET_LAUNCH
This locks power armor MK2, atomic bombs, artillery and speed/prod module 3s behind the first rocket launch. (Feature still WIP.)

## Other Settings
You can tweak a ton of other things like the starting resources, distances, starting items, rocket silo positions, player list GUI, shared spawns, buddy spawns, soft mod settings, etc.
