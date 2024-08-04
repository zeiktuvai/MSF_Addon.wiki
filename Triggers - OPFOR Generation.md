## Unit Configuration

> Note that in v2.1.3 the MSF Properties window was removed in favor of MissionClassesConfig.hpp.

Units and inventory are pre-configured in the mod, however it can be overriden by placing a MissionClassesConfig.hpp file in the root of your scenario folder.  An example of this file can be found on GitHub [here](https://github.com/zeiktuvai/MSF_Addon/blob/v2.1.4/SetupFiles/MissionClassesConfig.hpp).

> **Trigger Height Limit**
> In v2.1.4 a height limit check box was added to `MSF Settings` in the `Attirbutes` menu.  Now by default all spawn triggers are height limited to 50 meters to prevent air units from zooming past and activating a bunch of triggers putting strain on players PC's.  
> Checking this box, removes that height limit (If you had a mission designed more for air units or something).

## Random Patrol Generator

This tool can generate a patrol with a number of waypoints across a defined area.  To configure, place a `Trigger MSF Patrol` down and size it to the area you want to be patrolled (Really small areas of less than 100m and areas larger than 3000m may yeild unexpected results).

In the attributes of that trigger, scroll to the bottom and you have a few options. They are:
- Add created patrols to Zeus.
- Set the patrol behavior.
- Set the patrol combat mode.
- Set the patrol speed.
- Spawn two groups instead of one.
- Number of waypoints (4-10).
- Side of spawned patrol.
- Enable Infantry Patrols.
- List of groups to pick from for spawn (Array: ["Group","Group"] Open config viewer, go to `+CfgGroups' and navigate to the group you want to spawn, only paste the name of the group.  Not the whole path).
- Despawn patrol when players leave area.
- Enable Vehicle patrol mode. (Trigger will only do Infantry or Vehicle, not both).
- List of Vehicle classes to pick from (Array: ["Car1","Car2"]).

When enabled with a proper group, the patrol will spawn when a player enters the trigger area.  If you make the trigger repeatable and set it to despawn on leave, you can have the patrol despawn and respawn when players re-enter the area.

## Area Fortification

This tool generates units to fortify a trigger area.  The following types can be generated:
- Building Defenders
- Static Vehicles
- Static Armor
- Turrets
- Air unitss

Class types for spawning are located in Attributes > Mission Support Foundation > MSF Properties.

## Supply Areas

This tool is used to define an area to spawn random supplies inside.  This trigger allows for the spawning of:
- Supplies and Ammo
- Vehicle ammo crates
- Fuel canisters

## Wave spawns

This tool generates waves of enemy units when the trigger is activated.  Can set number of waves and interval between.
- Infantry
- Vehicles
- Armor
- Air units