## Inventory Generation System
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