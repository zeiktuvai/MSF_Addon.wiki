# Getting Started

1. After installing the mod, Add this line `#include "\z\msf\addons\client\MissionConfig.hpp"` to your misisons `description.ext` and then add this line `[player] call MSF_fnc_Init;` to your InitPlayerLocal.sqf in the mission folder. (If you do not have them currently you can copy the example ones on GitHub or create them yourself.)

2. It is highly recommended to configure Multiplayer options for the loadout system and respawns work correctly.  A conveinient menu option has been added to do that for you, just navigate to `Attributes > Mission Support Foundation` and select `Configure Multiplayer`.

> One other thing of interest is that for some odd reason, when playing multiplayer `respawnOnStart` is enabled.  To fix this so you don't have to respawn when starting the mission, add the line `respawnOnStart = -1;` to your `description.ext`.

After this is complete, you can configure general settings in `Attributes > Mission Support Foundation > MSF Settings`.  Additional options can be configured in supported objects attributes dialog.

![MSF_Settings](https://raw.githubusercontent.com/zeiktuvai/TFY_Arma3/Dev/img/MSF_Settings.png)