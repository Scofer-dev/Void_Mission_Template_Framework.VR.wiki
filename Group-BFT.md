# [VMF_fnc_groupMarkers](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/bftGroup/fnc_groupMarkers.sqf)
Initialises the Group BFT system.

The Group BFT shows the approximate positions of player groups. It can be configured to show only groups of the same side, or also groups of friendly sides. It will keep track of if players make new groups, change groups, change group callsigns, or change sides.

The position for a groups marker is determined by calculating the [centroid](https://en.wikipedia.org/wiki/Centroid) of its members; the central position of all positions.

The [marker type](https://community.bistudio.com/wiki/Arma_3:_CfgMarkers) will change depending on what kind of vehicle the group leader is in, for example, if the leader is in a tank, it will use an Armour marker.

# Execution & Locality
This function can be executed using _**call**_, _**spawn**_, or _**remoteExec**_.

The function is **local** to each player, and should be executed individually by each player that needs the system.

In the mission template Group BFT is activated in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf). It's JIP compatible.

# Syntax

`[updateDelay,maxUnitDistance,friendlySides] spawn VMF_fnc_groupMarkers;`

## Parameters
* updateDelay: Number (Optional, default 3) - Time between marker updates in seconds.
* maxUnitDistance: Number (Optional, default 100) - Maximum distance group members can be from the leader to be included in centroid calculation.
* friendlySides: Bool (Optional, default false) - Display markers for player groups on friendly sides that aren't their own.

# Disabling Group BFT
Group BFT can be disabled mid-mission if so desired by calling the function [VMF_fnc_disableGroupMarkers](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/bftGroup/fnc_disableGroupMarkers.sqf).

It can be executed locally to individual players, or remoteExecuted globally.

# Removing Group BFT
If you don't want Group BFT in your mission it can be removed by deleting the following lines from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf):

<img width="819" height="111" alt="image" src="https://github.com/user-attachments/assets/3b7b6562-8949-4f8f-a86a-042209b26a27" />


