## [2.2.0]
- Added "Destroy Buildings" module to destroy buildings and add building fires in the module area.

## [2.1.4]
- Updated spawn triggers (Fortify, Patrol, Supply, Wave) to have a configurable height limit.
- moved properties menu in favor of mission config file.

## [2.1.3]
- Added the ability to have a local config file to dictate unit/inventory spawn instead of eden text boxes.
- Added code to use defaults if local config entries are missing instead of returning an empty array.
- Updated units to not have Thermal NVGS.
- Updated night units to actually have silencers on weapons that can have them.
- Updated patrol triggers to get unit spawn classes from config.
- Fixed bug in progress bar action code causing it not to appear in multiplayer.

## [2.1.2]
- Fixed but in SpawnUnitsInSafePosition that caused units to spawn in weird places.

## [2.1.1]
- Fixed a bug in GetUnitClasses that returns an incorrect variable format causing wave spawns not to work.

## [2.1.0]
- Added Vehicle customization persitence.
- Added area infantry patrol to fortify trigger.
- Added spawning air units to fortify trigger.
- Added new trigger to spawn supplies within the trigger area.
- Added new trigger to spawn far enemies that assault the trigger area in waves.
- Updated Triggers to use global zeus variable.
- Fixed bug with SF Diver explosive spec not being able to defuse explosives.
- Fixed bug in damage reduction that incorrectly applied toughness value.
- Fixed bug that caused the interaction progress bar to stay repeatable.
- Fixed bug in Fortify Building Defense causing the wrong trigger to be passed.

## [2.0.1]
- Updated multiplayer config option to remove respawn inventory (which was causing loadout issues).
- Added properties to most placeable objects to create an ACE interaction menu item on an object with a progress timer that executes code on completion.
- Added a mission property and code to apply any vehicle customizations (in the garage) applied to any vehicle linked to a vehicle respawn so that they persist on respawn.

## [2.0.0]
- added all previous loadouts as units under NATO (MSF)
	- Replace all respawnInventory loadouts with new MSF units
    - Added TFAR option to replace unit radios with TFAR radios.
	**Make sure to remove MSF_Config.hpp line from your description ext**
- changed number of base items that spawn in inventory gen
- fixed bug that causes inv gen system to panic in new scenario
- optimized patrol and fortify code to reduce stuttering when playing locally, but spawn as quickly as possible when on a dedicated server.

## [1.6.0]
- Added Area fortification system on a trigger.
    - Spawns infantry in buildings, vehicles, armor and turrets in a trigger area.
    - Makes use of code from ZEN functions and ESS system.
- Updated Winder loadouts to come in line with NATO/Night loadouts.
- Fixed bug in inventory generation system failing to get defined list of items to spawn.

## [1.5.2]
- Added random patrol generator based on trigger area.
- Updated NATO and Night loadouts to have less equipment.

## [1.5.1]
- Updated damage handler script to finally actually work properly on ALL clients.

## [1.5]
- Completely reworked how damage reduction works in game to combat multiplayer troubles.
- Updated structure of mod to allow automatic build and deployment with HEMTT

## [1.4]
- Updated vehicle damage reduction function to take into account locality.
- Updated dialog helper function to work properly in multiplayer.

## [1.2]
- Added infinite fuel attribute and handler
- Updated inventory generation system to not overwrite inventory of vehicle if loading is enable and vehicle is enabled for persistence

## [1.1] - Fixes
- Fixed errors and testing code remnants from inventory generation system.

## [1.0] - Initial Release
- Brought over all functionality from the MSF scripts into the mod.
- Implemented Persistence using object and mission attributes.
- Implemented MSF functions using object and mission attributes.
- Turned the inventory helper script into an inventory generation system built into the mod.