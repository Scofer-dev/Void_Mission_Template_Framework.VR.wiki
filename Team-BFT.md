# Introduction
The Team BFT system adds markers that show the approximate positions of players in your groups.

The markers will change colour depending on what [team](https://community.bistudio.com/wiki/assignTeam) the player is assigned to.

# Configuration
Group BFT is activated in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf). It's JIP compatible.

The function has 1 parameters:

0. Update Delay (Number)

# Usage during mission
You know Team BFT is active if you look on the map and see markers showing the position of players in your group.

This will run for the entire mission unless disabled.

## Disabling Team BFT
Team BFT can be disabled mid-mission if so desired by calling the function [VMF_fnc_disableTeamMarkers](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/bftTeam/fnc_disableTeamMarkers.sqf).

It can be executed locally to individual players, or remoteExecuted globally.

# Removing Team BFT
If you don't want Team BFT in your mission it can be removed by deleting the following line from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf):

<img width="260" height="22" alt="image" src="https://github.com/user-attachments/assets/0d803edc-72a6-4b6b-9310-883c76031109" />



