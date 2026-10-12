# Introduction
Various features have been added to the framework that focus on presentation to improve the cinematic and ambiance of a mission.



# Widescreen
Displays a cinematic widescreen effect for players with an optional title card in the bottom right corner. Should be spawned locally to each player that should see it.

Can be used to good effect in the Event System [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/wiki/Event-System#configuration) function.

## Example
The function has 1 parameter:

	["Fire for Effect"] spawn VMF_fnc_widescreen;

