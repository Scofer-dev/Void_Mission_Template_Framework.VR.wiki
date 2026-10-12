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