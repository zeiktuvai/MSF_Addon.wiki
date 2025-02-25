## Intel System

The intel system is designed to allow players to "discover" locations on the map as they interact with civilians, object, friendly military units or dead enemies.  Each item is added as a provider to the intel system and contains information about that intel item that can then be retrieved by consumers.

**Intel Level**
The intel level starts at level 1 and goes to level 4; each intel item has a level associated with it.  Most automatically added intel items (through other MSF modules) are intel level 1.

## Modules

### Intel Item/Location
This sets up an area as an intel item, and can include: Location, Map Marker, Task, Diary Entry.

### Set Item Task State
Linked to an `Intel Item/Location` mod this can set the state of the task created by the intel item when the synced trigger is activated.

### Intel Providers
Sync this to units/objects that will act as intel providers to pull data from the intel system.

### Set Intel Level
This module will set the intel level once activated by the synced trigger.

## Functions

### MSF_Intel_fnc_SetIntelLevel
```cpp
[2] call MSF_Intel_fnc_SetIntelLevel;
```

Sets the intel level programmatically.

#### Parameters

| Type |  |
| --- | :---: |
| **Int** | Intel level from 1-4 |

#### Returns
Nothing

### MSF_Intel_fnc_GetGatheredIntelCount
```cpp
[] call MSF_Intel_fnc_GetGatheredIntelCount;
```

Gets the current count of discovered intel items for scripting or display purposes.

#### Parameters
None

#### Returns

|  Type |  |
| --- | :---: |
| **Int**  | Count of gathered intel items |