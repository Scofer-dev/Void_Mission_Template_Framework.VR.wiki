# Introduction
Various general utility features have been added to the framework to make creating and running missions a little easier.

# Add ACRE Radio
The function [VMF_fnc_addRadio](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/acre/fnc_addRadio.sqf) has been created to automatically add a radio to a players inventory if they don't have a radio they should have.

By default this is included in the Administration section of the templates [briefing.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/briefing.sqf), allowing players to click the links to add a PRC343 radio to their inventory, or a PRC148 radio if they are an Officer or Squad Leader unit. The function should be called locally to the player that needs the radio.

## Examples
The function has 2 parameters:

0. Radio Classname (String) - Classnames can be found on the [ACRE Wiki](https://acre2.idi-systems.com/wiki/class-names#radios)
1. Unit Type Classnames (Array of Strings) - Classnames of units that will be given the radio they call the function. If empty works for anyone.

Add PRC-343 radio to player that called function.

	["ACRE_PRC343"] call VMF_fnc_addRadio;

Add PRC-148 radio to player that called function if they have the unit type B_officer_F or B_Soldier_SL_F

	["ACRE_PRC148",["B_officer_F","B_Soldier_SL_F"]] call VMF_fnc_addRadio;

Add PRC-343 radio to all players

	["ACRE_PRC343"] remoteExec ["VMF_fnc_addRadio",0];

# Vehicle Cleanup
The function [VMF_fnc_deleteVehicle](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/custom/fnc_deleteVehicle.sqf) is a simple function that deletes a vehicle and all its crew. The main intention is for use in vehicle waypoints to delete the vehicle when all waypoints are complete, and as such requires the group leader to be passed to it.

## Example
The function has 1 parameter and should ideally be executed wherever the vehicle is local:

0. Group Leader (Object)

Delete vehicle commanded by unit with the variable name tankCommander

	[tankCommander] call VMF_fnc_deleteVehicle;

Delete vehicle commanded by unit with the variable name vehicleLeader, remoteExecuted to where that unit is local

	[vehicleLeader] remoteExec ["VMF_fnc_deleteVehicle",vehicleLeader];


Code put in the On Activation field of a vehicles final waypoint:

	[this] call VMF_fnc_deleteVehicle

# Zeus Hint
The function [VMF_fnc_zeusHint](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/adminMenu/fnc_zeusHint.sqf) is used to display a hint only to logic entity players, most likely Zeus'. The original inspiration for this was having an easy way to let a Zeus know if a task update with triggered as logic entities do not see tasks. The function can be executed globally and it will only show the hint to logical Zeus'.

## Example
The function has 3 paramters

0. Title (String)
1. Text (String)
2. Duration (Number)

A different hint is displayed depending if the Zeus is in the curator camera or not at the time. If the Zeus is then a more formatted hint with the title and text will be displayed for the duration, otherwise only a simple hint will be shown using the text.

The only place in the framework where this is present by default is [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_missionUpdate.sqf), where it tells the Zeus which event was executed, useful if you're sometimes calling VMF_fnc_missionUpdate events with triggers.

The function can be remoteExecuted globally, and will only display the hint to Zeus.

	["Task Update","Objective Task Completed",5] remoteExec ["VMF_fnc_zeusHint",0];