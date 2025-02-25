## Destroy Buildings

The destroy buildings module (Found under `Systems > MSF Modules`) can be used to destroy buildings in an area and place fires in those buildings.

Using the destruction chance, each building in the modules area is either damaged or not.  If Fires are enabled, the fire chance is used to determine if that building should have a fire spawned in it. (Suggest very low percentage as a lot of fires can tank players PCs due to the smoke).

## Random Patrol Modules

This module will create one or two infantry patrols in the module area, based on the configuration of the module.  Infantry patrols can be configured to despawn on player exit, then respawn when players enter the area again ensuring that patrols will always be present in an area.

The Infantry patrol module must be at least 100x100 to function, and the vehicle patrol must be 500x500 or larger to function.

## Area Fortification Module

This module fortifies an area with defenses based on the module configuration.  The following types of defenses can be spawned:
- Building Defenders
- Static Vehicles
- Static Armor
- Turrets
- Air units

This module has an activation area 400x400 larger than the area of the module.

## Logistics Module

This module can spawn supplies and vehicles for players to use. It can spawn dead infantry along with enemy infantry for the spawned compositions to have some legitimacy to them.  The following types can be spawned:
- Supplies and Ammo
- Vehicle ammo crates
- Medical Supplies
- Weapons Caches
- Unmanned and damaged vehicles/armor
- Random selection from the above options.

## Wave Module

This module generates waves of enemy units when players enter the area.  The number of waves and interval between waves can be configured; the following types of units can be spawned.
- Infantry
- Vehicles
- Armor
- Air units

## Unit Class Configuration Module

This module can be used to override the classes used to spawn units.  To do so, place a module and set the side that it will affect (East, West, Independent).  Then in each block enter an array of classes for the spawn system to use (i.e. `["Jeep1", "Jeep2"]`).

The following spawn types can be configured:

Groups: classes from `CfgGroups`, these are used to spawn patrols and fortify buildings.
Vehicles: These classes are used when spawning vehicles.
Armor: These classes are used when spawning Armor.
Air: These classes are used when spawning Heli's.
Turrets: These classes are used for spawning static turrets.
Units: These classes are used to fill vehicles and for logistics location spawns.
Patrol Vehicles: These classes are used exclusively for spawning vehicle patrols.

## Better Show/Hide Module

Does the same thing as the BI Module except it will hide the synced units on mission start and show them when players enter the trigger area.  Then will hide the synced objects again when players leave the area.