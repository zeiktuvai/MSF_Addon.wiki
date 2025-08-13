# Logistics System

The logistics system encompasses serveral different functions and modules to support players and add logistics capabilities to your missions.

## Systems

### Resupply

Adds a `Supply Depot` that can be interacted with to provide supplies to players.  The depot can provide several supply crate types:

- Rearm crate [See Rearm](#logistics---rearm)
- Medical crate (ACE Advanced Med crate)
- Ordinance crate (Launcher ammo and grenades)
- Food Crate (For ACE Rations)

In addition to crates, the system can provide pre-filled backpacks for players.  Upon interaction, it will drop the players current backpack to the ground and place a new backpack with items on the player.

- Combat Medic Backpack (ACE Medical items)
- Ammo Bearer Pack (Collection of mags for all players equipped weapons)

Finally, the system can also allo for calling in para-drops of supply vehicles.  Upon interaction, an "item" is added to the players inventory that enables an ACE interaction option to call down a para-drop.  When selected, a green arrow will appear which will allow the player to select where to drop the vehicle upon pressing space. The following vehicle types can be called down:

- Ambulance
- Ammo/Resupply truck

See [Logistics System Sequence Diagram](https://github.com/zeiktuvai/MSF_Addon/blob/Dev/notes/Logi_System.md) for technical details.

### Inventory Generation

This system generates inventory for all synced containers (vehicles and supply boxes). It works by using a weighted system of categories (Weapon Mags, Medical, Grenades, etc.) that can be set per container object (Vehicle, Supply Box, etc.).  

It works in one of two ways:  

- It can use an exact number to generate items.
- It can fill the container to %80 of it's max capacity.

The type of items it can generate are:

- General supplies (Earplugs, cableties, toolkit, etc.)
- Weapon Magazines (Gets compatible magazines for all players primary/secondary weapons as the magazine pool)
- Grenades
- Launcher Ammo
- Weapon Attachments
- ACE Medical Supplies
- ACE Food Items

When weighting a category, they higher the number it is the higher the chance of it being picked.  A %0 chance disables that category from spawning in all synced items for this module.

### Drone Inventory

The drone inventory system allows you to add UAV/UGVs to your missions in a shared inventory that can be launched by *Drone Operator* classes in the mission.

## Modules

### Logistics - Inventory Generation

Inventory Generation system module (see above).

### Logistics - Rearm

This module sets up the synced object as a player rearm point.  Upon interaction, it will add primary and handgun mags compatible with the players currently equipped weapons.

### Logistics - Points

Adds or Subtracts logistics points when triggered.

### Drones - Inventory

This module takes any drones synced to it (directly or via layers) and adds them to the inventory thus removing them from the mission.

### Drones - UAV Spawn Point

This module serves as a spawn point for UAVs. In order for the system to spawn a UAV, at least one of these modules must be present.

### Drones - UGV Spawn Point

This module serves as a spawn point for UGVs. In order for the system to spawn a UGV, at least one of these modules must be present.
