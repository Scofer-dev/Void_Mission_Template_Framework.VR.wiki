# Introduction
The Safe Start system makes players immune to damage at mission start, and stops them doing various actions such as shooting, throwing grenades, and being damaged by WebKnights Melee.

While this is active players also have access to their limited Personal Arsenal so they can alter loadout before the mission starts.

# Configuration
Safe Start is activated in [initPlayerServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerServer.sqf). It's JIP compatible, checking if Safe Start has been disabled before enabling it for a player.


# Usage during mission
You know Safe Start is active if you see this in the bottom left corner after loading into the mission:

<img width="229" height="41" alt="Capture" src="https://github.com/user-attachments/assets/34287d39-f753-4dbb-b5f0-38235b6130ed" />

## Disabling Safe Start

There are two ways to disable Safe Start during the mission.

The first is via the **Mission Start** Zeus module. It can be found in the **Void Mission Framework** module category in Zeus. You simply place the module, enter a hint message, and hit ok.

The second way is by calling the function [VMF_fnc_missionStart](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/adminMenu/fnc_missionStart.sqf) directly.

Doing either of these flips the following three values which you can use to automate things in your mission:
* **VMF_missionLive** to _true_
* **VMF_safeStartEnabled** to _false_
* **VMF_disableArsenal** to _true_

# Removing Safe Start
If you don't want the Safe Start system in your mission it can be removed by deleting the following lines from [initPlayerServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerServer.sqf):
<img width="476" height="68" alt="image" src="https://github.com/user-attachments/assets/d7e42a8e-178b-4635-abe4-2d388ec4d6cd" />

Optionally you can also remove the following lines from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf) to remove the Mission Start Zeus module:
<img width="281" height="146" alt="image" src="https://github.com/user-attachments/assets/e182a9f0-5ffa-49aa-bdeb-da27f17f0fd0" />


