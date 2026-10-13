# [VMF_fnc_addRadio](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/acre/fnc_addRadio.sqf)
Adds a radio to the players inventory if they don't have a radio they are allowed to have.

# Execution & Locality
This function can be called using _**call**_, _**spawn**_, or _**remoteExec**_.

This function **must** be executed wherever the player is local.

# Syntax
[radioClassname,unitTypes] call VMF_fnc_addRadio;

## Parameters
* radioClassname: String (Optional, default "ACRE_PRC343") - The classname of the radio, can be found on the [ACRE Wiki](https://acre2.idi-systems.com/wiki/class-names#radios).
* unitTypes: Array of Strings (Optional, default []) - Classnames of unit types that can receive the radio. If empty works for anyone.

# Examples
By default this is included in the Administration section of the templates [briefing.sqf](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/briefing.sqf), allowing players to click the links to add a PRC343 radio to their inventory, or a PRC148 radio if they are an Officer or Squad Leader unit. The function should be called locally to the player that needs the radio.

Add PRC-343 radio to player that called function if they don't already have one.

	["ACRE_PRC343"] call VMF_fnc_addRadio;

Add PRC-148 radio to player that called function if they have the unit type B_officer_F or B_Soldier_SL_F and don't already have one.

	["ACRE_PRC148",["B_officer_F","B_Soldier_SL_F"]] call VMF_fnc_addRadio;

Add PRC-343 radio to all players if they don't already have one.

	["ACRE_PRC343"] remoteExec ["VMF_fnc_addRadio",0];