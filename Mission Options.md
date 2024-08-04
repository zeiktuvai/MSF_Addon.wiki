**ACE End Mission Menu Option**  
Upon activation of a trigger, an ace self interaction option will be added to allow players to end the mission when they choose.  Any unit with the `Game Master` or `Commander/Leader` box checked will get this option.

For this to work, a trigger for the mission end parameters should be configured and given a variable name.  Instead of syncing it to a scenario module, enter the name of the trigger into the `Attributes > Mission Support Foundation > MSF Settings > End Trigger Name` box so that the system knows what trigger to go by.

**GM Actions Menu Option**  
Adds special actions to the GM unit to add QOL features to gameplay. Avaliable GM Actions:  
- Reveal all enemies on map only to GM.  
- Spawn an ACE Arsenal crate that can be interacted with to remove it when done.  

**Persist Vehicle Customizations**  
Any vehicle that is customized (in the garage) and linked to a respawn will keep its customizations on respawn.

**Add units to Zeus**  
Add all spawned units to every zeus module placed in the mission.  

**Disable Trigger Height Limit**  
All triggers that spawn units (Patrol, Fortify, Wave Defense and Supply) are limited to 50m height to prevent mass trigger activiation as aircraft zoom past.  Enabling this removes that limit.  

## Multiplayer Options

**Respawn on Player**  
This sets each player on the given side to be a respawn point for players to respawn on.  

**Join near Players**
This makes any player that joins after the mission starts to spawn near other players of the same side instead of at the start point for that unit.

## Player Preferences

These options are typically user configurable and do not need any configuration from the mission maker unless you want to force players into a specific setting.

**Disable ACE Medical Unconciousness**  
This setting allows the Unconciousness system from ACE Medical to be enabled or disabled.  This works by running code when disabled that instantly kills the player when they fall unconcious instead of allowing them to wait to be revived or bleed out.