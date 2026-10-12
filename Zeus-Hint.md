The function [VMF_fnc_zeusHint](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/adminMenu/fnc_zeusHint.sqf) is used to display a hint only to logic entity players, most likely Zeus'. The original inspiration for this was having an easy way to let a Zeus know if a task update with triggered as logic entities do not see tasks. The function can be executed globally and it will only show the hint to logical Zeus'.

The only place in the framework where this is present by default is [VMF_fnc_missionUpdate](https://github.com/Scofer-dev/Void_Mission_Template_Framework.VR/blob/main/eventSystem/fnc_missionUpdate.sqf), where it tells the Zeus which event was executed, useful if you're sometimes calling VMF_fnc_missionUpdate events with triggers.

# Parameters
The function has 3 paramters

0. Title (String)
1. Text (String)
2. Duration (Number)

A different hint is displayed depending if the Zeus is in the curator camera or not at the time.

If the Zeus is in the curator camera then an advanced hint with the title and text will be displayed for the duration, otherwise only a regular hint will be shown using the text.

# Example

The function can be remoteExecuted globally, and will only display the hint to Zeus.

	["Task Update","Objective Task Completed",5] remoteExec ["VMF_fnc_zeusHint",0];