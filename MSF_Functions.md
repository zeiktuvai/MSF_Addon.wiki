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

### **MSF_Logi_fnc_UpdateLogiPoints
Updates the available logistics points for the mission.

### **Parameters**
`Points` **int**  
Points to add/subtract

`Subtract` **int**  
`0` for addition; `1` for subtraction

### **Returns**
Nothing

### **Example**
```cpp
[5, 0] call MSF_Logi_fnc_UpdateLogiPoints;
```