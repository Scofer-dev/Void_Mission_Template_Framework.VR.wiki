# [VMF_fnc_safeStartInit](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/safeStart/fnc_safeStartInit.sqf)
The Safe Start system makes players immune to damage at mission start, and stops them doing various actions such as shooting, throwing grenades, and being damaged by WebKnights Melee.

While this is active players also have access to their limited [Personal Arsenal](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/wiki/Safe-Start-Arsenal) so they can alter loadout before the mission starts if it has been enabled.

You know Safe Start is active if you see this in the bottom left corner after loading into the mission:

<img width="229" height="41" alt="Capture" src="https://github.com/user-attachments/assets/34287d39-f753-4dbb-b5f0-38235b6130ed" />

# Execution & Locality
This function can be called using _**call**_, _**spawn**_, or _**remoteExec**_.

The function is **local** to each player, and should be executed individually by each player that needs the system.

In the mission template Safe Start is activated in [initPlayerServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerServer.sqf). It's JIP compatible.

# Syntax
`[] remoteExec ["VMF_fnc_safeStartInit",_playerUnit];`

## Parameters
* N/A

# Disabling Safe Start

There are two ways to disable Safe Start during the mission.

The first is via the **Mission Start** Zeus module. It can be found in the **Void Mission Framework** module category in Zeus. You simply place the module, enter a hint message, and hit ok.

The second way is by calling the function [VMF_fnc_missionStart](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/adminMenu/fnc_missionStart.sqf) directly on the server.

Doing either of these flips the following three values which you can use to automate things in your mission:
* **VMF_missionLive** to _true_
* **VMF_safeStartEnabled** to _false_
* **VMF_disableArsenal** to _true_

When Safe Start is disabled the notification in the bottom left will turn red then fade out.

<img width="229" height="41" alt="Capture" src="https://github.com/user-attachments/assets/5724cb31-db4b-4b31-a773-f668c4dae923" />


# Removing Safe Start
If you don't want the Safe Start system in your mission it can be removed by deleting the following lines from [initPlayerServer.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerServer.sqf):

<img width="537" height="71" alt="image" src="https://github.com/user-attachments/assets/4aa6a4fd-e685-4e66-afdf-f4e32a94d25e" />


