# [VMF_fnc_teamMarkers](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/bftTeam/fnc_teamMarkers.sqf)
Initialises the Team BFT system.

The Team BFT shows the position of members of other units in the same group as the player.

Position markers change colour depending on what [team](https://community.bistudio.com/wiki/assignTeam) the player is assigned to.

# Execution & Locality
The function can be called using _**call**_, _**spawn**_, or _**remoteExec**_.

The function is **local** to each player, and should be executed individually by each player that needs the system.

In the mission template Team BFT is activated in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf). It's JIP compatible.

# Syntax

`[updateDelay] spawn VMF_fnc_teamMarkers;`

## Parameters
* updateDelay: Number (Optional, default 3) - Time between marker updates in seconds.

# Disabling Team BFT
Team BFT can be disabled mid-mission if so desired by calling the function [VMF_fnc_disableTeamMarkers](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/bftTeam/fnc_disableTeamMarkers.sqf).

It can be executed locally to individual players, or remoteExecuted globally.

# Removing Team BFT
If you don't want Team BFT in your mission it can be removed by deleting the following line from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf):

<img width="260" height="22" alt="image" src="https://github.com/user-attachments/assets/0d803edc-72a6-4b6b-9310-883c76031109" />



