# Introduction
The Group BFT system adds markers that show the approximate positions of player groups. It can be configured to show only groups of the same side, or also groups of friendly sides. This will keep track of if players make new groups, change groups, or even change sides.

Group markers will also display the callsign of the group, and will update if the callsign is changed.

The position for a groups marker is determined by calculating the [centroid](https://en.wikipedia.org/wiki/Centroid) of its members; the central position of all positions.

The [marker type](https://community.bistudio.com/wiki/Arma_3:_CfgMarkers) will change depending on what kind of vehicle the group leader is in, for example, if the leader is in a tank, it will use an Armour marker.

# Configuration
Group BFT is activated in [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf). It's JIP compatible.

The function has 3 parameters:

0. Update Delay (Number)
1. Max Unit Distance (Number) - Max distance group members can be from the leader for the centroid calculation
2. Friendly Side Markers (Bool)

# Usage during mission
You know Group BFT is active if you look on the map and see markers showing the approximate position of player groups on the same side.

This will run for the entire mission unless disabled.

## Disabling Group BFT
Group BFT can be disabled mid-mission if so desired by calling the function [VMF_fnc_disableGroupMarkers](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/bftGroup/fnc_disableGroupMarkers.sqf).

It can be executed locally to individual players, or remoteExecuted globally.

# Removing Group BFT
If you don't want Group BFT in your mission it can be removed by deleting the following lines from [initPlayerLocal.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/initPlayerLocal.sqf):

<img width="819" height="111" alt="image" src="https://github.com/user-attachments/assets/3b7b6562-8949-4f8f-a86a-042209b26a27" />


