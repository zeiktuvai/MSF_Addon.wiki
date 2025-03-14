# Functions
Below is a listing of public MSF Functions that can be called and used inside your missions.

## Intel System

### **MSF_Intel_fnc_SetIntelLevel**
Sets the intel level programmatically.

### **Parameters**
`Level` **Int**  
 Intel level from 1-4

### **Returns**
Nothing

### **Example**
```cpp
[2] call MSF_Intel_fnc_SetIntelLevel;
```
---

### MSF_Intel_fnc_GetGatheredIntelCount
Gets the current count of discovered intel items for scripting or display purposes.

### **Parameters**
None

### **Returns**
`Count` **Int**  
Count of gathered intel items

### **Example**
```cpp
[] call MSF_Intel_fnc_GetGatheredIntelCount;
```

## Logistics System

### **MSF_Logi_fnc_UpdateLogiPoints**
Updates the available logistics points for the mission.

### **Parameters**
`Points` **int**  
Points to add/subtract

`Subtract` **int** [0]  
`0` for addition; `1` for subtraction

### **Returns**
Nothing

### **Example**
```cpp
[5, 0] call MSF_Logi_fnc_UpdateLogiPoints;
```
---

### **MSF_Logi_fnc_RearmUnit**
Adds primary and handgun mags to the unit as configured in addon options.

### **Parameters**
`Unit` **object**  
Unit to rearm

### **Returns**
Nothing

### **Example**
```cpp
[player] call MSF_Logi_fnc_RearmUnit;
```
---

### **MSF_Logi_fnc_GenerateInventory**
Adds an amount of randomly selected inventory items based on weights to a vehicle or container. This function uses a pre-defined list of items for Launcher Ammo, Grenades, Medical and Food.  

For magazines and weapon attachments, it gets a list of all players weapons and retrieves all compatibal magazines and attachments.

### **Parameters**
`Object` **object**  
Object to add items to

`Clear` **bool** [true]  
Clear the container before filling

`Count` **int** [25]  
Count of items to add to container

`Fill` **bool** [false]  
If true, `count` is ignored and the container is filled to %90 capacity

`Weights` **array** [[1,1,1,1,1,1]]  
Array of weights from 0..1 (the closer to 1 the more likely it is to be picked) in the format of:  
`[Primary/Hgun Magazines, Launcher Ammo, Grenades, Weapon Attachments, Medical, Food]`

### **Returns**
Nothing

### **Example**
```cpp
[player] call MSF_Logi_fnc_RearmUnit;
```